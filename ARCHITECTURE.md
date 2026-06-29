# ARCHITECTURE.md — Venezuela Ayuda HUB

> Venezuela Ayuda's north star: every person-in-crisis report, every aid offer, every missing-person sighting — contributed by any provider, consumed by any frontend — flows through one open-source platform, so that a family searching across three different sites gets one traceable, trustworthy answer, not three conflicting fragments.
>
> **Today** the platform is a single Next.js 16 app with four physical tables, a solid ingest API, and an append-only audit trail. **Target** is a Turborepo monorepo with explicit package seams, a unified permission model, an entity-timeline built on audit_log now and `entity_event_log` later, and a public API consumed equally by hazlohoy and partner NGOs. Every step is additive — no rewrites.

For the parallel Spanish translation, see [ARQUITECTURA.md](./ARQUITECTURA.md).

---

## System diagram

```mermaid
graph TD
    subgraph providers["Providers (push)"]
        NGO["NGO / gov org<br/>(partner key)"]
        SCHED["Scheduled Edge Fn<br/>(north-star ingest)"]
    end

    subgraph consumers["Consumers — peer, equal"]
        HLH["apps/hazlohoy<br/>citizen UI<br/>(VA_PARTNER_ID)"]
        EXT["External partner<br/>NGO / map frontend<br/>(partner key)"]
    end

    subgraph hub["apps/hub — Platform Core"]
        API["/api/v1/*<br/>versioned HTTP surface"]
        INGEST["ingest_reports RPC<br/>atomic upsert + audit<br/>(service_role only)"]
        VIEWS["public_* views<br/>PII firewall — outbound ACL"]
        AUDIT["audit_log<br/>append-only event seed"]
    end

    subgraph pkgs["Shared packages"]
        PERM["packages/permissions<br/>RBAC + partner auth<br/>checkPartnerKey()"]
        ACL["packages/acl<br/>buildRow() + adapters/{type}.ts<br/>inbound ACL translator"]
        CAN["packages/canonical<br/>enums + fuzzyKey<br/>shared contract"]
    end

    subgraph db["Supabase / Postgres"]
        T1["checkins"]
        T2["help_requests"]
        T3["help_offers"]
        T4["damaged_reports"]
        AP["api_partners"]
        AL["audit_log"]
    end

    NGO -- "Bearer partner_key<br/>POST /api/v1/reports" --> API
    SCHED -- "service_role<br/>scheduled ingest" --> INGEST
    HLH -- "Bearer VA_PARTNER_KEY" --> API
    EXT -- "Bearer partner_key" --> API
    API -- "checkPartnerKey()" --> PERM
    API -- "buildRow(raw, source)" --> ACL
    ACL -- "CanonicalRow" --> INGEST
    ACL --> CAN
    PERM --> CAN
    PERM -- "key_hash lookup" --> AP
    INGEST -- "atomic upsert + audit" --> T1
    INGEST --> T2
    INGEST --> T3
    INGEST --> T4
    INGEST --> AL
    API -- "SELECT from public_* views" --> VIEWS
    VIEWS -- "strips phone_private<br/>fr_vector, email_private" --> T1
    VIEWS --> T2
    VIEWS --> T3
    VIEWS --> T4
    HLH -- "GET /api/v1/reports" --> API
    EXT -- "GET /api/v1/reports" --> API
```

---

## As-is → to-be in one line

The existing single-app ingest API and 4-table data model are renamed and re-seamed into a Turborepo monorepo with explicit package ownership, a unified RBAC permission layer, and hazlohoy wired as a peer API consumer — no rewrites, only file moves + additive migrations.

---

## MVP → increment → north-star

### MVP — today's system, re-expressed with clear ownership

No schema rewrites. Every change is a file move or an additive migration.

The hub is a source of truth only if partner organizations push data into it — the first anchor provider and their onboarding incentive are a named **[RATIFY]** dependency before promoting the platform publicly; see the Open Decisions table.

| Step | What | Schema? |
|------|------|---------|
| 1 | Turborepo scaffold: `apps/hub/`, `apps/hazlohoy/`, `packages/{canonical,acl,permissions}/` | No |
| 2 | Move `canonical.mjs` → `packages/canonical/index.mjs`; `dedup-lib.mjs` → `packages/canonical/dedup.mjs`; delete `src/lib/dedup.ts` duplicate | No |
| 3 | Move `buildRow()` switch cases → `packages/acl/adapters/{checkin,missing_person,help_request,help_offer,damaged_building}.ts` | No |
| 4 | Extract hazlohoy UI → `apps/hazlohoy/`; wire all API calls through `POST /api/v1/reports` with `VA_PARTNER_ID` — **this is the first-step PR** | No |
| 5 | Fix `apiAuth.mjs` LRU overflow: replace `cache.clear()` with evict-oldest-10% | No |
| 6 | Merge PR #97 (RBAC, fix typo first) + layer PR #103 field redaction | Yes (additive) |
| 7 | Merge PR #110 FR consent gate (P0 blocker before any public deploy) | Yes (additive) |
| 8 | Add `/api/v1/dedup` proxy route; remove direct `dedupeApi.ts` browser→FastAPI call | No |
| 9 | Wrap `data.ts` desaparecidos pull in ACL adapter, stamp `source='desaparecidos-api'` | No |
| 10 | Add `LICENSE` file | No |

Steps 1–5 and 10 have zero schema changes and ship in one week. Steps 6–7 are additive with no data migration.

### Increment — named next capabilities (no timeline commitment)

- `entity_type` + `entity_subtype` thin columns on all 4 physical tables (additive migration, no rewrite)
- `collection_centers` as a new top-level entity type with its own ACL adapter and partner ingest path — the `collection_centers` table and `public_collection_centers` view already exist (migration 0014); what is missing is the external ingest ACL adapter (`packages/acl/adapters/collection_center.ts`) and the partner-facing API path. **Maintainer decision: collection centers are a new top-level type, not a subtype of checkins.**
- Harden the existing Postgres-backed rate limiter (`rateLimit.ts`, migration 0022): add per-partner-key read quotas and bulk-fetch anomaly detection. The current limiter uses per-IP on GET and per-source on POST but has no per-key read-volume ceiling.
- `GET /api/v1/reports?type=missing_person` as a named, ACL-wrapped endpoint replacing the raw SSR pull
- OpenAPI 3.1 schema in `public/openapi.yaml` (stub exists; needs versioned contract)
- Access logging + bulk-fetch detection on `GET /api/v1/reports` (bulk person-movement harvesting risk — see [Trust & Safety](#trust--safety-highlights))

### North star — post-increment, named but not scheduled

- `entity_event_log` table: per-entity event ledger with defined contract (`entity_id`, `entity_type`, `event_type`, `payload`, `actor`, `stamped_at`); replaces `audit_log` as primary traceability store
- Scheduled Edge Functions: external APIs (desaparecidos, hospitalizados CSV) ingested through the same ingest pipeline as partner reports
- Multi-region Supabase read replica for diaspora latency
- Trust-weighted confidence scoring: `provider_trust × event_confidence × corroboration` → auto-publish high confidence; escalate low/mixed to human review queue
- Webhooks / push delivery to partner consumers (currently polling only)

---

## The eight platform areas

Each area owns one folder or package, exposes one contract, and has a good-first-work item a new contributor can start cold.

| # | Area | Scope | Folder / Package | Good first work | Doc |
|---|------|-------|-----------------|-----------------|-----|
| 01 | **Canonical Contract** | Single source of truth for all shared enums, constants, limits, and the `fuzzyKey` dedup algorithm | `packages/canonical/` | Move `canonical.mjs` + `dedup-lib.mjs` into the package, update all import paths, delete `src/lib/dedup.ts` — zero logic change | [./areas/01-canonical-contract.md](./docs/architecture/areas/01-canonical-contract.md) |
| 02 | **ACL + Ingest** | Inbound anti-corruption layer: `buildRow()` dispatcher + one adapter per entity type; all writes to the database must pass through here; owns the `ingest_reports` RPC call and `audit_log` stamping | `packages/acl/` + `apps/hub/src/app/api/v1/reports/` | Extract the `help_request` case from `buildRow()` into `packages/acl/adapters/help_request.ts` and add a unit test asserting `buildRow` rejects unknown type | [./areas/02-acl-ingest.md](./docs/architecture/areas/02-acl-ingest.md) |
| 03 | **Event Traceability** | Append-only record of every mutation and its before/after state; level-of-truth derivation query; MVP = `audit_log` (live, migration 0016); north-star = `entity_event_log` per-entity ledger | `apps/hub/supabase/migrations/` + future `packages/event-log/` | Write `docs/queries/entity-history.sql` that replays `audit_log` for a given `record_id` to reconstruct state history — level-of-truth proof of concept with zero new infrastructure | [./areas/03-event-traceability.md](./docs/architecture/areas/03-event-traceability.md) |
| 04 | **Permissions + Partner Auth** | Unified RBAC (PR #97 schema) and partner key authentication; owns `user_permissions()` SQL function, role assignment, partner key issuance, scope checking, and the fixed LRU cache | `packages/permissions/` + RBAC migrations | Fix the `apiAuth.mjs` LRU overflow bug: replace `cache.clear()` with an eviction loop removing the oldest 10% — 8-line fix, measurable impact under burst traffic | [./areas/04-permissions-partner-auth.md](./docs/architecture/areas/04-permissions-partner-auth.md) |
| 05 | **Trust & Safety** | Privacy by default (PII never in public views), biometric consent gate, provider-trust tiers, mutation-scope limits, threat model (state-actor surveillance, traffickers, malicious/compromised providers), incident response | Cross-cutting: `apps/hub/src/lib/fr.ts` + `packages/permissions/` + view layer | Document the named threat model and hosting jurisdiction posture in `docs/architecture/areas/05-trust-and-safety.md` — no code change, but a P0 gap today | [./areas/05-trust-and-safety.md](./docs/architecture/areas/05-trust-and-safety.md) |
| 06 | **hazlohoy Consumer App** | Citizen-facing frontend; authenticates as a registered partner via `VA_PARTNER_ID`; calls only public `/api/v1/*` routes; zero direct database access; zero internal package imports from `apps/hub/` | `apps/hazlohoy/` | Create `apps/hazlohoy/` by moving the existing hazlohoy UI source, add `package.json` declaring it as a workspace, replace all `src/lib` imports with `packages/canonical` imports | [./areas/06-hazlohoy-consumer-app.md](./docs/architecture/areas/06-hazlohoy-consumer-app.md) |
| 07 | **External Consumer API** | Versioned HTTP surface (`/api/v1/*`) consumed by hazlohoy and partner frontends; OpenAPI, per-key rate limiting, the authenticated dedup proxy, `GET /api/v1/desaparecidos` | `apps/hub/src/app/api/v1/` | Add `GET /api/v1/dedup` as a server-side proxy to the FastAPI dedup service (replaces the browser→FastAPI call in `src/lib/dedupeApi.ts`) | [./areas/07-external-consumer-api.md](./docs/architecture/areas/07-external-consumer-api.md) |
| 08 | **Knowledge Graph & LLM Mapping** | Flexible `attributes` JSONB + an LLM normalize stage + an entity graph (nodes + provenanced, confidence-weighted edges) + `pgvector`; new entities/metadata map themselves, confidence-gated by human review | `packages/acl/` + `packages/canonical/` + migrations | Add `attributes JSONB` + an `entity_associations` table and a read-only "neighbors of entity X" query — the graph PoC with no LLM dependency | [./areas/08-knowledge-graph-llm-mapping.md](./docs/architecture/areas/08-knowledge-graph-llm-mapping.md) |

> **Note on area count:** the canonical design names 6 ownership areas; **Trust & Safety (05)** was added as a cross-cutting area during review (it spans `packages/permissions/`, the view layer, and `apps/hub/src/lib/fr.ts`), and **Knowledge Graph & LLM Mapping (08)** is the north-star extensibility area — **eight areas total**.

---

## Supporting documents

| Document | Purpose |
|----------|---------|
| [./current-state-and-gaps.md](./docs/architecture/current-state-and-gaps.md) | Subsystem-by-subsystem as-is map: real file paths, maturity ratings, gaps vs. target |
| [./pr-issue-disposition.md](./docs/architecture/pr-issue-disposition.md) | Disposition table for every open PR and issue (merge / close / block / defer) |
| [./migration-roadmap.md](./docs/architecture/migration-roadmap.md) | Sequenced step-by-step migration from today's single-app to the target monorepo |
| [./how-to-add-a-type.md](./docs/architecture/how-to-add-a-type.md) | 3-step process: new adapter file → dispatcher case → migration + public view |
| [../../STRATEGY.md](./STRATEGY.md) | North-star metrics, target audience, tracks, and what we are explicitly not building |
| [../../docs/adr/0001-canonical-contract.md](./docs/adr/0001-feat-data-exchange-api.md) | ADR for the versioned ingest/exchange API |
| [../../docs/explicacion/ingesta-api-hub-central.md](./docs/explicacion/ingesta-api-hub-central.md) | Narrative explanation of the ingest pipeline for new contributors |

---

## Settled decisions (authoritative — do not relitigate)

These decisions are fixed by maintainer steering or by council resolution. PRs and issues that conflict with them will be closed with a pointer to this document.

**SD1 — Start small on types.** A minimal `type`+`subtype` seed with one adapter file per type. No upfront taxonomy, no database type-registry table. The adapter file IS the registration. Adding a new type takes three steps: (1) new file in `packages/acl/adapters/{newtype}.ts`; (2) new case in the dispatcher at `packages/acl/index.ts`; (3) migration adding a table or subtype column plus a `public_{newtype}` view. See [./how-to-add-a-type.md](./docs/architecture/how-to-add-a-type.md).

**SD2 — hazlohoy gets its own folder immediately.** `apps/hazlohoy/` in the same monorepo, extracted on day one. A virtual import-path boundary is not enough — the physical move is the work.

**SD3 — Event traceability is a named first-class platform area.** `audit_log` is the live MVP seed. `entity_event_log` is the north-star increment with a defined contract, not a vague future idea.

**SD4 — Decomposed ownership areas.** Six packages/folders with explicit seams and CODEOWNERS. Contributors work in one area without colliding with others.

**SD5 — hazlohoy is a peer consumer, not an internal subsystem.** It authenticates via `VA_PARTNER_ID` in `api_partners`. It calls the same `/api/v1/*` surface as any external partner. If hazlohoy needs a capability that the API does not expose, that capability is added to the API — never as an internal import path or privileged route.

**License — MIT.** The project is licensed under MIT, which allows partners and forks to use, modify, and redistribute the codebase, including in proprietary deployments, while requiring attribution and a NOTICE file for modifications. The `LICENSE` file must be added to the repository root as part of MVP step 10 (it is currently missing — see open decisions below).

**Governance — maintainer team + per-area CODEOWNERS.** PR review requires area CODEOWNER sign-off. The branch model (`feat/* → staging → main`) is documented in [docs/colaboracion/estrategia-de-ramas-y-proteccion.md](./docs/colaboracion/estrategia-de-ramas-y-proteccion.md). Security disclosures go to the maintainer team email **[RATIFY: name the security contact before the repo goes public; recommended default: a `SECURITY.md` with a GitHub private vulnerability reporting link]**.

**North-star metric — resolution rate.** The primary human-outcome metric is the percentage of help requests reaching `RESOLVED` status and the percentage of missing-person reports with `checkins.found_at` set. Track claimed and independently verified resolutions separately — a partner can mark a report resolved unilaterally, making the raw count gameable and able to divert effort from real open cases. The schema needs a `resolution_source` field distinguishing `self_reported` (partner who owns the record), `corroborated` (second partner confirms), and `verified` (admin or second-source confirmation). **[RATIFY: define `resolution_source` enum and the corroboration threshold before publishing the resolution-rate dashboard]**. See [STRATEGY.md](./STRATEGY.md).

**PR dispositions — RBAC.**
- Merge PR #97 after fixing the typo in the migration. Adds `permissions`, `roles`, `role_permissions`, `user_roles` tables + `user_permissions()` SQL function.
- Layer PR #103 field-level redaction as an additive migration on top of PR #97.
- Close PR #96 — its flat-permission schema is incompatible with role composition.

**PR disposition — FR consent.** Merge PR #110 (`shouldIndexForFR` gate + `fr_consent` column) as a P0 blocker before any public deployment. `frIndexPerson` must never be called without explicit user consent. The `fr_vector` column is excluded from all `public_*` views.

**Branch veto — Azure transparent proxy.** The branch `feat/originalcat-api-hospitalizados` must never merge. Its 7 catch-all proxy routes bypass all HUB auth, ACL, and audit logging. The rejection reason is documented in the PR.

**Worked example — longitudinal entity timeline.** A person reported missing (day X, provider A) → found in hospital 789 (day Y, provider B) → needs supply XYZ → in refugee camp 123 is ONE entity with a traceable event timeline, not four separate reports. Identity resolution (dedup via `fuzzyKey` / cédula / FR) is the linking core. This is the canonical worked example used throughout all area docs.

---

## Trust & safety highlights

These are not optional non-functionals. They are preconditions for the platform being safe to operate.

**Biometric data.** `fr_vector` embeddings are excluded from all `public_*` views. Consent (`fr_consent` column, PR #110) is required before any `frIndexPerson` call. The hub stores a match-signal, not raw embeddings in the consumer-facing layer. **[RATIFY: biometric data retention window and deletion endpoint — recommended default: 90-day retention with a `DELETE /api/v1/me/fr` endpoint that calls `frDeletePerson`; requires legal sign-off under Venezuelan data protection law and GDPR for diaspora users before any public claim of compliance]**.

**Threat model.** Named threats the platform is designed against: (1) state-actor surveillance using the open read API to harvest person-movement data at scale; (2) traffickers exploiting missing-person timelines; (3) malicious or compromised partner organizations injecting false data or bulk-querying sensitive cross-entity timelines. Mitigations: `public_*` views never expose PII; per-key rate limiting (increment); access logging + bulk-fetch detection on `GET /api/v1/reports` (increment); prohibit cross-entity timeline joins in the public API (increment). **[RATIFY: hosting jurisdiction and legal-process posture — recommended default: document the primary hosting region and the maintainer team's policy on legal process requests (comply / notify user / contest) in `SECURITY.md` before public launch]**.

**Identity resolution safety.** The `fuzzyKey` algorithm has no documented false-positive rate. In a missing-persons context, a wrong identity merge is a life-safety error: two different people merged as duplicates can misdirect a family, waste responder effort, or expose someone's location to the wrong party. Auto-merge must be conservative: suggest only for low-confidence keys; auto-apply only for high-confidence keys (exact cédula match). Human confirmation is required before any auto-merge below the high-confidence threshold. **[RATIFY: false-positive analysis of `fuzzyKey` before scale-up — recommended default: commission a precision/recall analysis on a sample of 1,000 real records before enabling auto-merge in production]**.

**Cross-provider mutation.** The `PATCH /api/v1/reports/:id` route currently allows any partner with a valid key to mutate any report regardless of source. This means a compromised partner key can overwrite records created by another organization. Required controls (increment): provider-trust tiers in `api_partners` (trust_level column), mutation-scope limits (partners can only PATCH their own-source records unless they hold an elevated trust tier). The incident response runbook (key revocation + reversal of corrupted records using `audit_log.old_data` snapshots) must exist before any third-party partner is granted `reports:write` scope, not at general availability. Document it in `SECURITY.md`. **[RATIFY: mutation-scope limit policy — recommended default: partners may only PATCH records where `source = api_partners.source` for their key; `admin:manage` scope required for cross-source mutation]**.

**Open read API exposure.** `GET /api/v1/reports` with keyset pagination allows bulk harvest of person-movement data. The existing Postgres-backed rate limiter (`rateLimit.ts`, migration 0022) covers per-IP on GET (120 req/min) and per-source on POST (120 req/min), but there is no per-key read-volume ceiling and no bulk-fetch detection. Access logging and bulk-fetch anomaly detection must be added before the API is promoted as an open partner platform. Cross-entity timeline joins (e.g., all events for a given person across tables) must be prohibited in the public API surface or require an elevated scope.

---

## Open decisions requiring human or legal sign-off [RATIFY]

These decisions are recorded here because they cannot be resolved by architecture alone. They require a named human or legal decision. Each is marked with its recommended default.

| Decision | Recommended default | Who must decide |
|----------|-------------------|-----------------|
| MIT `LICENSE` file | Add to repo root as part of MVP step 10 | Maintainer team (file is missing today — legal blocker for open-source claim) |
| Biometric data retention window | 90 days; deletion endpoint `DELETE /api/v1/me/fr` calls `frDeletePerson` | Maintainer team + legal review under Venezuelan data protection law and GDPR |
| Security disclosure policy and contact | `SECURITY.md` with GitHub private vulnerability reporting; named maintainer team email | Maintainer team — must be in place before repo goes public |
| CLA requirement for external contributors | No CLA for MIT contributions; DCO sign-off via `git commit -s` | Maintainer team — must be decided before first external PR is accepted |
| Partner key issuance authority | Named human approver required; no automated key issuance | Maintainer team — access-control decision, not an architecture decision |
| Anchor provider / cold-start incentive | Name first 1–2 NGO or gov partners and their data-sharing incentive | Maintainer team (strategy decision; the hub is only a source of truth if orgs push into it) |
| desaparecidos API re-verification | Do not consume until provider is re-verified; wrap in ACL adapter at minimum | Maintainer team — the API was previously compromised; continuing to consume it is a maintainer call |
| hazlohoy deployment target | Separate Vercel project from `apps/hub/`; `VA_PARTNER_KEY` as a build secret | Maintainer team — affects CORS configuration and key storage |
| Hosting jurisdiction + legal-process posture | Document primary region and legal-process response policy in `SECURITY.md` | Maintainer team + legal counsel |
| `fuzzyKey` false-positive analysis before scale-up | Commission precision/recall analysis on 1,000 real records before auto-merge in production | Maintainer team — life-safety precondition for identity resolution at scale |
| Mutation-scope limits for cross-provider PATCH | Partners may only PATCH own-source records; `admin:manage` required for cross-source | Maintainer team — define trust tiers in `api_partners` schema |
| `resolution_source` enum and corroboration threshold | `self_reported` / `corroborated` / `verified`; corroboration requires second-partner confirmation | Maintainer team — required before publishing the resolution-rate dashboard |

---

## Monorepo layout (target)

```
venezuela-ayuda/
├── turbo.json
├── package.json                          # pnpm workspaces root
├── LICENSE                               # MIT (MISSING TODAY — add in MVP step 10)
│
├── apps/
│   ├── hub/                              # Platform core (existing Next.js 16 app, renamed)
│   │   ├── src/app/api/v1/
│   │   │   ├── reports/route.ts          # POST ingest + GET read (solid, src/app/api/v1/reports/route.ts)
│   │   │   ├── dedup/route.ts            # NEW: authenticated proxy to FastAPI
│   │   │   └── partners/route.ts         # Partner management (admin:manage scope)
│   │   ├── src/middleware.ts             # Per-key rate limiting (increment)
│   │   └── supabase/migrations/          # All SQL migrations (0001–current)
│   │
│   └── hazlohoy/                         # Peer consumer — citizen UI (FIRST STEP)
│       ├── src/lib/api.ts                # Calls /api/v1/* with VA_PARTNER_KEY
│       └── .env.local.example            # NEXT_PUBLIC_HUB_URL + VA_PARTNER_KEY
│
└── packages/
    ├── canonical/                        # Shared contract
    │   ├── index.mjs                     # HELP_CATEGORIES, OFFER_CATEGORIES, URGENCY,
    │   │                                 # SEVERITY, CHECKIN_STATUS, LIMITS,
    │   │                                 # VA_PARTNER_ID, VA_SOURCE
    │   └── dedup.mjs                     # fuzzyKey() — moved from scripts/dedup-lib.mjs
    │
    ├── acl/                              # Inbound ACL
    │   ├── index.ts                      # buildRow() dispatcher
    │   └── adapters/
    │       ├── checkin.ts
    │       ├── missing_person.ts
    │       ├── help_request.ts
    │       ├── help_offer.ts
    │       └── damaged_building.ts
    │
    └── permissions/                      # RBAC + partner auth
        ├── apiAuth.ts                    # LRU cache for key_hash lookup (overflow fixed)
        │                                 # re-exported as .ts (TypeScript migration from apiAuth.mjs)
        └── userPermissions.ts            # Wrapper for user_permissions() SQL function
```

---

## Current-state → target delta

The wire types and physical tables below are as they exist in the codebase (`src/lib/ingest.mjs`, `src/lib/reports.mjs`). The five wire type discriminators route to four physical tables.

| Wire type | Physical table | Public view | ACL adapter (target) |
|-----------|---------------|-------------|----------------------|
| `checkin` | `checkins` | `public_checkins` | `packages/acl/adapters/checkin.ts` |
| `missing_person` | `checkins` (status=LOOKING_FOR_SOMEONE) | `public_checkins` | `packages/acl/adapters/missing_person.ts` |
| `help_request` | `help_requests` | `public_help_requests` | `packages/acl/adapters/help_request.ts` |
| `help_offer` | `help_offers` | `public_help_offers` | `packages/acl/adapters/help_offer.ts` |
| `damaged_building` | `damaged_reports` | `public_damaged_reports` | `packages/acl/adapters/damaged_building.ts` |

| Subsystem | Current file(s) | Target location | Change type |
|-----------|-----------------|----------------|-------------|
| Repo layout | Single Next.js app at root | Turborepo: `apps/hub/` + `apps/hazlohoy/` + `packages/` | File move, no logic |
| Canonical enums | `src/lib/canonical.mjs` | `packages/canonical/index.mjs` | File move |
| `fuzzyKey` (source of truth) | `scripts/dedup-lib.mjs` | `packages/canonical/dedup.mjs` | File move |
| `fuzzyKey` (TS duplicate) | `src/lib/dedup.ts` | Deleted | Delete |
| `buildRow()` | `src/lib/ingest.mjs` | `packages/acl/index.ts` + `adapters/` | File move + split |
| hazlohoy | Imports `hub` internals directly | `apps/hazlohoy/`, calls `/api/v1/*` only | Extract + rewire |
| RBAC | None (PR #96/#97/#103 competing) | PR #97 4-table schema + PR #103 redaction | Additive migration |
| FR consent | Unconditional `frIndexPerson` | Gated by `shouldIndexForFR` + `fr_consent` column (PR #110) | Additive migration + code gate |
| Dedup API | `dedupeApi.ts` browser → FastAPI directly | Browser → `/api/v1/dedup` → FastAPI | New proxy route |
| desaparecidos pull | Raw SSR, no provenance | ACL-wrapped, `source='desaparecidos-api'` | Code change in `data.ts` |
| `apiAuth` LRU | `cache.clear()` on overflow (bug) in `src/lib/apiAuth.mjs` | Evict oldest 10%; re-exported as `packages/permissions/apiAuth.ts` (TypeScript migration) | 8-line fix + file move |
| Rate limiter | `rateLimit.ts` (migration 0022): per-IP on GET, per-source on POST | Same foundation + per-key read quotas + bulk-fetch detection | Hardening, no rewrite |
| Event traceability | `audit_log` (migration 0016) | `audit_log` now; `entity_event_log` as named north-star | Future migration |
| External consumer API | `GET /api/v1/reports`, `GET /api/v1/reports/:id`, `GET /api/v1/reports/:id/history`, `PATCH /api/v1/reports/:id` | Same routes + `/api/v1/dedup` proxy + per-key rate limiting | New route + hardening |
| `LICENSE` | Missing | `LICENSE` (MIT) at repo root | New file |

---

## Resumen (ES)

Venezuela Ayuda HUB centraliza los datos de respuesta al terremoto: proveedores (ONGs, agencias, sitios ciudadanos) envían reportes a través de una API canónica con una capa anti-corrupción (`buildRow()`), y consumidores —incluyendo nuestra propia app hazlohoy— los leen a través de las mismas rutas públicas `/api/v1/*`. El objetivo es un monorepo Turborepo con paquetes compartidos (`packages/canonical`, `packages/acl`, `packages/permissions`), RBAC unificado (PR #97), trazabilidad de eventos por entidad (`audit_log` hoy, `entity_event_log` en el norte-estrella), y un modelo de confianza que pondera proveedor × confianza del evento × corroboración para derivar verdad canónica. Los cinco tipos de reporte en el protocolo (`missing_person`, `checkin`, `help_request`, `help_offer`, `damaged_building`) se enrutan a cuatro tablas físicas (`checkins`, `help_requests`, `help_offers`, `damaged_reports`). Todo cambio es aditivo — sin reescrituras. Véase [ARQUITECTURA.md](./ARQUITECTURA.md) para la traducción paralela completa en español **[TODO: traducción pendiente — el archivo aún no ha sido redactado]**.
