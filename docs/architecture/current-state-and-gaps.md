# Venezuela Ayuda HUB — Current State and Gaps

> **Audience:** contributors, maintainers, and partner organisations.
> **Date:** 2026-06-28
> **Branch analysed:** `staging` (diverges from `main` at commit `16ea491`)
> **Authoritative spec cross-reference:** [`docs/architecture/`](.) — see the target-architecture spec for the to-be design.

This document is the **as-is inventory and gap analysis** for the HUB. For every subsystem it records what exists today (real files, tables, and endpoints), the maturity of each component, and the concrete gaps that must be closed to reach the target platform. A component-to-platform-area mapping table follows. Human, legal, and access decisions are marked **[RATIFY]** with a recommended default.

---

## Contents

1. [Threat model and data-sensitivity baseline](#1-threat-model-and-data-sensitivity-baseline)
2. [Subsystem 01 — Ingest API](#2-subsystem-01--ingest-api)
3. [Subsystem 02 — Data Model and Entities](#3-subsystem-02--data-model-and-entities)
4. [Subsystem 03 — Dedup, FR, and Moderation](#4-subsystem-03--dedup-fr-and-moderation)
5. [Subsystem 04 — AuthZ, Permissions, and Security](#5-subsystem-04--authz-permissions-and-security)
6. [Subsystem 05 — Consumers and External API](#6-subsystem-05--consumers-and-external-api)
7. [Subsystem 06 — Repo, Infra, and Governance](#7-subsystem-06--repo-infra-and-governance)
8. [Component → Platform Area mapping table](#8-component--platform-area-mapping-table)
9. [Cross-cutting gaps summary](#9-cross-cutting-gaps-summary)
10. [Good-first-work per platform area](#10-good-first-work-per-platform-area)
11. [Resumen (ES)](#11-resumen-es)

---

## 1. Threat model and data-sensitivity baseline

The HUB aggregates location, identity, and movement data for missing, displaced, and vulnerable people after a natural disaster in Venezuela. This data profile attracts adversaries whose interests are directly opposed to the people whose safety the platform is meant to protect.

**Named threat actors:**

| Actor | Goal | Vector |
|---|---|---|
| State surveillance apparatus | Track dissidents, identify internal displacement | Bulk harvest of open read API; legal-process compulsion of hosting provider |
| Traffickers and organised crime | Identify vulnerable individuals and locations | PATCH cross-provider mutation; bulk timeline join on the read API |
| Malicious or compromised provider | Poison canonical data; mass-mark persons as found/safe to suppress searches | Write key abuse; see `desaparecidos-terremoto-api` incident in git log |
| Credential-harvesting attacker | Obtain partner write keys via phishing or repo exposure | Manual key issuance with no expiry; no rotation workflow |

**Mitigations already in place:** `public_*` PII-stripping views; `FORBIDDEN_FIELDS` audit filter; server-only FR boundary; `import 'server-only'` enforcement; CSP; HSTS; CodeQL + gitleaks (PR #106 merged); constant-time admin floor (PR #114 open).

**Open gaps (addressed in subsystems below):** no per-key rate limit on read; no bulk-fetch detection; cross-provider PATCH ownership check absent; biometric retention policy absent; hosting-jurisdiction / legal-process posture undocumented; open-source fork resilience against seizure not codified.

**Hosting jurisdiction and legal-process posture — [RATIFY]**
Recommended default: document the hosting jurisdiction (Vercel/Supabase US regions) and commit to a public transparency-report policy (notify affected parties when legally possible before disclosure). Mirror emergency deployment instructions in `docs/OPEN_SOURCE_FORKING.md` so the platform can be restored on an alternative jurisdiction within hours if the primary host is compelled to shut down. The open-source codebase is itself the anti-seizure resilience mechanism — this must be maintained as an operational priority.

---

## 2. Subsystem 01 — Ingest API

### 2.1 What exists today

| Component | File | Maturity |
|---|---|---|
| POST ingest + GET collection | `src/app/api/v1/reports/route.ts` | solid |
| Single-item GET + PATCH | `src/app/api/v1/reports/[id]/route.ts` | solid |
| Public audit trail | `src/app/api/v1/reports/[id]/history/route.ts` | solid |
| `buildRow()` ingest gate | `src/lib/ingest.mjs` | solid |
| Canonical enum registry | `src/lib/canonical.mjs` | solid |
| API key auth + LRU cache | `src/lib/apiAuth.mjs` | solid (bug: see §2.3) |
| Dual-backend rate limiter | `src/lib/rateLimit.ts` | solid |
| Audit projection | `src/lib/audit.mjs` | solid |
| PATCH validation | `src/lib/patch.mjs` | solid |
| Type→view routing | `src/lib/reports.mjs` | solid |
| Admin batch ingest | `src/lib/batchIngest.mjs` | solid |
| Internal RPC builders | `src/lib/internalWrite.mjs` | solid |
| gpt-4o-mini classification | `src/app/api/classify/route.ts` | partial |
| api_partners migration | `supabase/migrations/0015_api_partners.sql` | solid |
| audit_log migration | `supabase/migrations/0016_audit_log.sql` | solid |
| Rate-limit migration | `supabase/migrations/0022_rate_limit.sql` | solid |
| OpenAPI 3.1.0 spec | `public/openapi.yaml` | solid |
| Hourly dedup cron (paused) | `.github/workflows/ingest.yml` | partial |

**Capabilities present today:**

- Five wire types (`missing_person`, `checkin`, `help_request`, `help_offer`, `damaged_building`) dispatched by `buildRow()` to four physical tables. Clamp-not-reject semantics: unknown enum values are clamped to `other` at write time rather than rejected, making the API forward-compatible.
- Idempotent upsert keyed on `UNIQUE (source, external_id)` partial index. Dedup intra-batch by `external_id` with last-wins semantics.
- Source stamped server-side from `api_partners` row — clients cannot self-declare their own `source`.
- Batch up to 200 reports per POST. `ingest_reports` RPC is atomic per table.
- Rate limiting: 120 req/60s per IP on reads; 120/60s per partner source on writes. Dual-backend: Postgres primary (`rate_limit_hit` RPC, migration `0022`), in-memory fallback.
- `audit_log` appended for every PATCH via `patch_report` RPC (atomic UPDATE + audit). History endpoint projects through `projectHistory()` whitelist — never exposes IP, user-agent, or forensics.
- `batchIngest.mjs` supports JSON, CSV, and SQL; admin-only.
- Classification: `gpt-4o-mini` with `classifyHeuristic.ts` Spanish keyword fallback. Not yet wired to the HUB ingest pipeline (used only by the `/api/classify` route independently).

### 2.2 Maturity summary

The core ingest pipeline is **solid**. It is the most battle-tested subsystem in the repo. The audit log seed (migration `0016`) and the dual-backend rate limiter are both production-ready.

### 2.3 Gaps vs. to-be architecture

**[GAP — HIGH — BUG] apiAuth.mjs LRU cache overflow evicts all entries**
`src/lib/apiAuth.mjs` calls `cache.clear()` when the entry count exceeds the configured maximum. This evicts every cached partner key simultaneously and causes a thundering-herd of DB lookups on the next burst of requests. The correct behaviour is to evict the oldest 10 % of entries.
_Target:_ replace `cache.clear()` with an LRU-aware eviction loop that removes the oldest `Math.ceil(cache.size * 0.1)` entries.

**[GAP — HIGH] No per-key rate limit on read endpoints**
GET `/api/v1/reports` is open (no API key required), rate-limited only by IP. An adversary routing through multiple IPs or using the Vercel CDN stale window can harvest bulk person-movement data with no per-consumer accounting.
_Target:_ access logging per request (log `x-api-key` hash when present; log IP when absent); automated bulk-fetch detection (sliding window on `(key_hash, ?type, hour)` tuple); optionally require a read-scoped key for the collection endpoint once key self-service exists. Prohibit cross-entity timeline joins in the public API response.
**[RATIFY]** Recommended default: log all reads server-side to `audit_log` with `action = 'read'` (not exposed in the public history projection). Require explicit team sign-off before enabling the unauthenticated collection endpoint in production after the first anchor partner integration.

**[GAP — HIGH] Cross-provider PATCH has no ownership check**
`PATCH /api/v1/reports/{id}` (`src/app/api/v1/reports/[id]/route.ts`) validates the patch fields via `buildPatch()` but does not verify that the requesting partner's `source` matches the `source` column of the report being patched. Any active write key can mutate any other partner's report.
_Target:_ add provider-trust tiers. Tier 1 (anchor partners): may patch own records only. Tier 2 (trusted partners): may patch own records and append-only fields on others (e.g. `status`). Super-admins: unrestricted. Add incident-response playbook: key revoke + reversal procedure for a corrupted partner batch.

**[GAP — MEDIUM] Classification not wired to ingest pipeline**
`src/app/api/classify/route.ts` calls `gpt-4o-mini` to classify report type and subtype, but the classification result is not plumbed into the POST ingest path. Reports from external partners must self-declare their type; there is no server-side type validation or auto-classification fallback.
_Target:_ optionally invoke classification inside `buildRow()` when `type` is absent or `other`, storing classifier confidence alongside the canonical row.

**[GAP — MEDIUM] No entity-event-log; audit_log is the only event record**
`audit_log` (migration `0016`) stores PATCH history but is not a longitudinal timeline per entity. The north-star model is `entity_event_log` where a single canonical entity accumulates events from multiple providers over time (e.g. missing person reported → found in hospital → needs supply → in refugee camp = ONE entity with a traceable timeline).
_MVP path:_ `audit_log` as seed; add `entity_id` FK column to existing tables; introduce `entity_event_log` as the timeline table.

**[GAP — LOW] No self-service API key provisioning**
Keys are issued manually by the team (documented in `public/openapi.yaml` SecurityScheme). No key expiry field exists in `api_partners`. A leaked key remains valid until team revocation.
_Target:_ add `expires_at` to `api_partners`; add admin key-management UI; document the revocation procedure (referenced in `docs/OPEN_SOURCE_FORKING.md` checklist item 3 as missing).

---

## 3. Subsystem 02 — Data Model and Entities

### 3.1 What exists today

| Component | File / Migration | Maturity |
|---|---|---|
| Core tables + public views | `supabase/migrations/0001_init.sql` | solid |
| damaged_reports | `supabase/migrations/0005_damaged_reports.sql` | solid |
| sightings (privacy relay) | `supabase/migrations/0009_sightings.sql` | solid |
| request_responses (privacy relay) | `supabase/migrations/0010_request_responses.sql` | solid |
| collection_centers | `supabase/migrations/0014_collection_centers.sql` | partial |
| audit_log + RPCs | `supabase/migrations/0016_audit_log.sql` | solid |
| internal writes + centers delete | `supabase/migrations/0018_internal_writes_centers_delete.sql` | solid |
| TRUNCATE hardening | `supabase/migrations/0019_revoke_truncate_hardening.sql` | solid |
| is_super_admin boolean | `supabase/migrations/0020_super_admin.sql` | solid |
| reviewer_emails + group_locks | `supabase/migrations/202606280002_dedupe_reviewers_and_locks.sql` | solid |
| Canonical enum source of truth | `src/lib/canonical.mjs` | solid |
| TypeScript view interfaces | `src/lib/types.ts` | solid |
| Generated DB types (stale) | `src/types/database.types.gen.ts` | partial |

**Tables and views on staging:**

| Physical table | Public view | Wire types served |
|---|---|---|
| `checkins` | `public_checkins` | `missing_person`, `checkin` |
| `help_requests` | `public_help_requests` | `help_request` |
| `help_offers` | `public_help_offers` | `help_offer` |
| `damaged_reports` | `public_damaged_reports` | `damaged_building` |
| `collection_centers` | `public_collection_centers` (migration 0014) | internal only (no v1 API endpoint yet) |
| `sightings` | _(none)_ | privacy relay — no public view |
| `request_responses` | _(none)_ | privacy relay — no public view |
| `audit_log` | _(projected via API)_ | cross-entity mutation history |
| `group_locks` | — | dedup reviewer lock TTL (180s) |

**Entity model today:** five distinct tables with no shared canonical entity concept. There is no `entity_id` foreign key linking, for example, the `checkins` row for a missing person to later `sightings` rows or a `help_request` for the same individual. Each table is a flat collection of the latest state of a report.

**Worked example of the gap:** a person is reported missing (`checkins` row A), later sighted in a hospital (`sightings` row B referencing A), then submits a supply request (`help_requests` row C), and is placed in a refugee camp (`checkin` row D for status update). Today these are four disconnected rows. The north-star model holds them as one canonical entity with a longitudinal `entity_event_log` timeline, enabling traceable provenance and resolution tracking.

### 3.2 Gaps vs. to-be architecture

**[GAP — HIGH] collection_centers missing provenance columns and v1 API endpoint**
`collection_centers` (migration `0014`) was created with a `public_collection_centers` view (PII-correct: `manage_token` stripped, contact/website exposed as intended for organisations). However, the table has no `source` / `external_id` / `created_by_partner_id` provenance columns, no v1 API endpoint, and no ingest-side ACL adapter. It is invisible to external consumers via the standard API surface. In the to-be model it must become a first-class entity type with its own ACL adapter, v1 endpoint, and audit trail.
_Target:_ add `source TEXT`, `external_id TEXT`, `created_by_partner_id UUID` columns (nullable, additive migration); register `collection_center` type in `TYPE_MAP` (`src/lib/reports.mjs`); add ACL adapter at `packages/acl/adapters/collection_center.ts`.
_North Star increment:_ the ingest-side ACL adapter (`packages/acl/adapters/collection_center.ts`) and the v1 endpoint are North Star work — not MVP blockers. The view itself is present and correct.

**[GAP — HIGH] No canonical entity with longitudinal timeline**
The north-star is a single canonical entity with a traceable event log. Today there is no `entity_id` concept or `entity_event_log` table. The `audit_log` captures mutations but not the semantic events of an entity's lifecycle.
_MVP path (increment):_ add `entity_id UUID` column to `checkins`, `help_requests`, `help_offers`, `damaged_reports` — nullable initially, populated by a dedup merge operation. Introduce `entity_event_log` with columns `(id, entity_id, event_type, source, provider_id, payload JSONB, occurred_at, confidence NUMERIC)`.

**[GAP — HIGH] database.types.gen.ts is stale and hand-maintained**
`src/types/database.types.gen.ts` has not been regenerated since at least migration `0014`. Newer tables (`collection_centers`, `audit_log`, `group_locks`, `reviewer_emails`, `rate_limit`, RBAC tables) are absent or partially hand-added.
_Target:_ add `supabase gen types typescript` step to CI or as a pre-commit hook. Block merges where migrations are present but the generated types file is unchanged.

**[GAP — HIGH] No trust-level / level-of-truth scoring**
The to-be model specifies trust-weighted judging: `provider_trust × event_confidence × corroboration` → auto-publish if high; escalate to human review if mixed/low. No `trust_score`, `confidence`, or `corroboration_count` column exists on any table today. The only trust signal is `verified_at` / `verified_by` on `damaged_reports` (admin action, not provider-weighted).
_Target:_ add `provider_trust NUMERIC DEFAULT 0.5` to `api_partners`; add `confidence NUMERIC` and `corroboration_count INTEGER` to the entity event log; implement the auto-publish / escalate routing in `buildRow()`.

**[GAP — MEDIUM] No registry-as-code ACL adapter per type**
The to-be model prescribes a single adapter file per type in `packages/acl/` (registry-as-code, no DB type-registry table, minimal seed). Today `buildRow()` in `src/lib/ingest.mjs` is the de-facto ACL, but it is a single switch-case in the monolith rather than a composable per-type adapter.
_Target:_ extract each case from the `buildRow()` switch into `packages/acl/adapters/{type}.ts` with a shared `AclAdapter` interface. The monolith imports the adapter by type key; no DB lookup required.

**[GAP — MEDIUM] No type+subtype seed taxonomy co-located with ACL adapters**
`canonical.mjs` defines 5 top-level types and a small set of subtypes. The to-be model starts small (minimal seed, no upfront taxonomy, no DB type-registry table) and grows by adding adapter files. This is already the correct posture — the gap is that the subtype set in `canonical.mjs` is currently the only authoritative source and is not co-located with the per-type ACL adapter.
_Target:_ co-locate subtypes and validation rules with each adapter in `packages/acl/adapters/`.

**[GAP — NORTH STAR] collection_centers missing external_id for cross-source provenance**
The spec's provenance fields (section 3.2) require `external_id TEXT` on all tables for the partner's own record ID. The `collection_centers` table has a `source` column but no `external_id`. This is an additive migration that belongs alongside the ACL adapter introduction, not a current blocker.
_Target (North Star):_ add `external_id TEXT` in a future additive migration paired with the ACL adapter PR.

---

## 4. Subsystem 03 — Dedup, FR, and Moderation

### 4.1 What exists today

| Component | File | Maturity |
|---|---|---|
| fuzzyKey / clusterNames (source of truth) | `scripts/dedup-lib.mjs` | solid |
| TS mirror of fuzzyKey (drift risk) | `src/lib/dedup.ts` | partial |
| External FastAPI dedup client | `src/lib/dedupeApi.ts` | partial |
| FR biometric indexing (server-only) | `src/lib/fr.ts` | solid |
| FR consent gate (PR #110, unmerged) | `src/lib/frConsent.mjs` | missing |
| Dedup reviewer access | `src/lib/reviewer.ts` | solid |
| Cross-source person merge | `src/lib/people.ts` | solid |
| Spanish keyword classifier | `src/lib/classifyHeuristic.ts` | solid |
| Dedup review console | `src/app/deduplicar/page.tsx` | solid |
| Review actions (claim/release/list) | `src/app/deduplicar/actions.ts` | solid |
| Unconditional FR index (BLOCKER) | `src/app/actions.ts` → `submitCheckin` | blocker |
| FR check-duplicate (public) | `src/app/api/fr/check-duplicate/route.ts` | solid |
| FR admin endpoints | `src/app/api/fr/duplicates|reconcile|search/route.ts` | solid |
| Super-admin FR panel | `src/components/admin/FaceRecognition.tsx` | solid |
| Moderation row (no audit) | `src/components/admin/ModerationRow.tsx` | partial |

**dedup-lib.mjs** is the canonical implementation of `fuzzyKey`, `nameConfidence` (Jaro-Winkler scorer), and `clusterNames` (union-find). `src/lib/dedup.ts` mirrors only `fuzzyKey` in TypeScript — a drift risk because the two implementations can diverge silently between updates.

**dedupeApi.ts** calls the external FastAPI dedup service directly from browser context — this is a security and architecture gap (see §4.2).

**FR service:** `fr.ts` enforces `import 'server-only'` so biometric calls never execute client-side. The external service is at `fr-api.reportavnzla.com:8443` via the `FR_BASE` environment variable. Anti-duplicate check at `/api/fr/check-duplicate` is rate-limited at 30 req/min and is the only public-facing FR endpoint.

**Moderation today:** `ModerationRow.tsx` provides hide/unhide and delete actions for admins, but these actions write directly to the database without appending to `audit_log`. There is no moderation queue; moderation decisions are immediate and irreversible without DB intervention.

### 4.2 Gaps vs. to-be architecture

**[GAP — BLOCKER — P0] PR #110 not merged: unconditional biometric indexing — must merge before any public deployment**
`src/app/actions.ts → submitCheckin` calls `frIndexPerson` unconditionally for every registration. No consent gate exists on the current staging branch. `src/lib/frConsent.mjs` (PR #110) introduces `shouldIndexForFR()` checking the `fr_consent` column, but this PR is not merged.
_Impact:_ biometric indexing of persons who did not consent. This is a **P0 BLOCKER before any public deploy**. PR #110 **must merge before any external registration endpoint is enabled**. `frIndexPerson` currently runs unconditionally; this violates biometric consent requirements.
**[RATIFY]** Recommended default: consent must be affirmative opt-in at registration time. `fr_consent = false` by default; indexing only when `fr_consent = true` and the operator has confirmed legal basis under applicable Venezuelan / GDPR / CCPA provisions.

**[GAP — BLOCKER — SECURITY] dedupeApi.ts calls FastAPI directly from the browser**
`src/lib/dedupeApi.ts` is imported in client-side code paths and makes HTTP calls to the external FastAPI service. This exposes the FastAPI service URL and any auth credentials to the browser, bypasses the HUB's server-side auth/audit layer, and may leak PII in request payloads.
_Target:_ replace direct client calls with an authenticated server-side proxy route (`POST /api/v1/dedup`) that validates the caller's admin/reviewer session before forwarding to FastAPI.

**[GAP — LIFE-SAFETY] fuzzyKey has no false-positive analysis**
`fuzzyKey` (Jaro-Winkler over name + cedula + city) merges person clusters. A wrong merge — two distinct individuals collapsed into one entity — is a life-safety error: search results would show the wrong person's location, status, or contacts to family members. No false-positive rate analysis has been performed on the algorithm.
_Target policy:_ auto-merge ONLY when the canonical identifier (cédula number) matches exactly. For name+city soft matches: always surface as a suggestion for human review, never auto-merge. Introduce a `merge_confidence` score per cluster with a configurable threshold. Any auto-merge below the threshold must create an `entity_event_log` entry with `event_type = 'merge_suggested'` and enter the human review queue.

**[GAP — LEGAL] Biometric data has no retention or deletion policy**
The FR service (`fr-api.reportavnzla.com:8443`) stores biometric embeddings externally. There is no documented retention window, no automated deletion on entity resolution, and no `frDeletePerson` call on record archival.
**[RATIFY]** Recommended default: the HUB should store only a **match-signal** (boolean `fr_matched`, matched entity UUID) in the canonical row — not raw embeddings. Raw embeddings should be deleted from the FR service within 90 days of the disaster response phase end date, or earlier upon subject request. A legal review of applicable Venezuelan and international biometric-data law must precede any public deployment. `frDeletePerson` (already implemented in `fr.ts` per PR #29) must be called on entity archival and explicit deletion requests.
**[RATIFY]** Retention window: 90 days post-disaster, subject to legal sign-off.

**[GAP — LEGAL] FR vector retention policy: undefined — required before GDPR compliance claim**
No retention policy for facial-recognition vectors stored by the FR service has been defined. This is not a code problem but a policy blocker: a maintainer and legal decision is required to specify the retention window, the trigger for deletion, and the jurisdiction-specific legal basis before any public-facing GDPR compliance claim can be made.
_Required action:_ maintainer + legal sign-off on: (a) retention window (recommended 90 days post-disaster), (b) the legal basis under Venezuelan data-protection law and GDPR for diaspora users, (c) the process for honouring subject deletion requests.

**[GAP — LEGAL] FR vector deletion endpoint: not implemented**
Data subjects must be able to request deletion of their biometric data. While `frDeletePerson` exists in `fr.ts`, there is no user-facing or partner-facing deletion endpoint, no admin UI flow, and no documented procedure for honouring a deletion request end-to-end.
_Target:_ implement an admin-accessible deletion flow that calls `frDeletePerson` and records the deletion in `audit_log`; document the subject-request procedure in `SECURITY.md`.

**[GAP — MEDIUM] dedup.ts is a TS mirror that can drift from dedup-lib.mjs**
Two implementations of `fuzzyKey` exist: `scripts/dedup-lib.mjs` (source of truth, runs in Node cron) and `src/lib/dedup.ts` (TS mirror, used in server-side Next.js paths). They can diverge silently. The TS mirror only covers `fuzzyKey`, not `nameConfidence` or `clusterNames`.
_Target:_ consolidate into a single `packages/canonical/dedup.mjs` (the council-settled canonical location; not a separate `packages/dedup/` package). `scripts/dedup-lib.mjs` becomes a re-export shim for backward compatibility; `src/lib/dedup.ts` is deleted.

**[GAP — MEDIUM] Moderation actions have no audit trail**
`ModerationRow.tsx` hides, unhides, and deletes records directly. No entry is written to `audit_log`. There is no moderation queue, no second-reviewer requirement for deletions, and no reversal path.
_Target:_ route all moderation actions through an RPC that appends to `audit_log` (action `= 'moderate_hide'` / `'moderate_delete'`). For deletions, implement soft-delete (add `deleted_at`, retain row) with a hard-delete sweep that requires super-admin confirmation after a 48-hour window.

**[GAP — LOW] Classification not wired to dedup/moderation pipeline**
`src/app/api/classify/route.ts` provides type classification but is not called during dedup review or moderation. Misclassified reports reach the review queue without a type-correction mechanism.
_Target:_ add a reclassify action to the dedup review console.

---

## 5. Subsystem 04 — AuthZ, Permissions, and Security

### 5.1 What exists today

| Component | File | Maturity |
|---|---|---|
| Admin session (2 DB round-trips) | `src/lib/admin.ts` | solid |
| Reviewer access | `src/lib/reviewer.ts` | solid |
| API key auth + LRU cache (bug) | `src/lib/apiAuth.mjs` | solid (bug) |
| Partner type + scopes (unused in auth) | `src/lib/partnerAuth.ts` | partial |
| CORS + error shaping | `src/lib/apiPolicy.mjs` | solid |
| IP rate limiter | `src/lib/rateLimit.ts` | solid |
| Audit FORBIDDEN_FIELDS filter | `src/lib/audit.mjs` | solid |
| Service-role Supabase singleton | `src/lib/supabase/server.ts` | solid |
| Cookie-backed session | `src/lib/supabase/auth.ts` | solid |
| CSP middleware | `src/middleware.ts` | solid |
| admin_emails seed | `supabase/migrations/0006_admin_and_moderation.sql` | solid |
| api_partners | `supabase/migrations/0015_api_partners.sql` | solid |
| audit_log (SECURITY DEFINER) | `supabase/migrations/0016_audit_log.sql` | solid |
| is_super_admin | `supabase/migrations/0020_super_admin.sql` | solid |
| login_throttle | `supabase/migrations/0021_login_throttle.sql` | solid |
| rate_limit | `supabase/migrations/0022_rate_limit.sql` | solid |
| reviewer_emails + group_locks | `supabase/migrations/202606280002_dedupe_reviewers_and_locks.sql` | solid |
| RBAC foundation (PR #97, in-flight) | `feat/rbac-foundation:supabase/migrations/202606280003_rbac.sql` | in-flight |
| CodeQL + gitleaks + Dependabot | `.github/workflows/codeql.yml` (PR #106 merged) | solid |

**RBAC state on staging:** migration `202606280003_rbac.sql` (PR #97) is merged. It introduces 4 tables: `permissions`, `roles`, `role_permissions`, `user_roles`, and the `user_permissions(user_id)` SQL function. PR #97 has a `"modupe.review"` typo (should be `"module.review"`) — must be fixed before the RBAC layer is depended upon. PR #103 (depends on #97) adds field redaction by role. PR #96 (incompatible schema, junk scripts in repo root) is **CLOSED**; do not reopen.

**Admin model:** two-tier. `admin_emails` table for standard admins; `is_super_admin` boolean on the same row for elevated access. `admin_emails` is seeded with a hardcoded email in migration `0006` — this email must be rotated before production. `getAdminSession()` makes two sequential DB round-trips; can be collapsed to one.

**Middleware:** `src/middleware.ts` applies CSP and refreshes auth cookies but provides **no auth backstop**. Route protection is enforced only at the handler level. If a handler forgets to call `getAdminSession()`, the route is unprotected.

**Timing attacks:** PR #114 (open) adds a 600 ms constant-time floor on `adminSignUp` and prioritises `x-real-ip` over `x-forwarded-for`. PR #118 (open) adds equivalent protection to reviewer auth. Neither is merged yet.

### 5.2 Gaps vs. to-be architecture

**[GAP — HIGH] RBAC typo in PR #97 must be fixed before RBAC is depended upon**
`feat/rbac-foundation:src/lib/rbac.ts` contains `"modupe.review"` where the permission slug should be `"module.review"`. If production code branches on this string, the reviewer permission check silently fails, granting or denying access incorrectly.
_Action:_ adopt PR #97 fix-typo commit; the PR should be retitled to make the fix explicit. Close PR #96 (already closed — confirm it remains closed).

**[GAP — HIGH] Middleware provides no auth backstop**
`src/middleware.ts` does not enforce authentication for any route prefix. Admin and reviewer routes are protected only if the handler explicitly calls `getAdminSession()` or `isEmailReviewer()`. A new handler added without the guard is silently unprotected.
_Target:_ add matcher-based auth enforcement in middleware for `/admin/*` and `/deduplicar/*` prefixes, returning 401/redirect before the handler executes. Use the existing `src/lib/supabase/auth.ts` cookie session.

**[GAP — HIGH] PR #114 and PR #118 timing protections not merged**
Constant-time floors on admin signup and reviewer auth protect against timing-based email enumeration. Both PRs are open, not yet merged.
_Action:_ merge PR #114 and PR #118 as a priority before public launch.

**[GAP — HIGH] Partner scopes and RBAC are two disconnected auth subsystems**
`api_partners.scopes` (checked in `partnerAuth.ts`) and RBAC `user_roles` / `role_permissions` are independent. There is no bridge: an admin user cannot leverage their RBAC role to obtain a scoped API key, and a partner key cannot inherit RBAC policies. The `partnerAuth.ts` `Partner.scopes` field is populated from the DB but never enforced beyond a binary `write`-scope check.
_Target:_ define the integration point: partner API keys remain the external-auth mechanism; RBAC governs internal admin/reviewer UI. Document this separation explicitly. Add `read` scope to `api_partners.scopes` for future read-only key issuance.

**[GAP — MEDIUM] admin_emails seeded with hardcoded email (migration 0006)**
`supabase/migrations/0006_admin_and_moderation.sql` seeds `admin_emails` with a hardcoded email address. This must be removed or replaced with a `seed-bootstrap-admin.mjs` script (introduced in PR #104) before the repo is treated as fully open-source.
_Target:_ replace hardcoded seed with environment-variable-driven bootstrap; document rotation procedure.

**[GAP — MEDIUM] No automated key rotation or expiry for api_partners**
No `expires_at` column on `api_partners`. Leaked keys remain valid indefinitely. No rotation workflow exists.
_Target:_ add `expires_at TIMESTAMPTZ` (nullable; NULL = never-expiring legacy keys); add `revoked_reason TEXT`; document the key-revocation incident response procedure.

**[GAP — MEDIUM] FR SSRF vector in PR #131 (open)**
PR #131 (`fix/security-fr-ssrf-admin-signup`) addresses a credential leak via redirect-following on the FR-API fetch. This is unmerged.
_Action:_ merge PR #131 before any public deployment of the FR integration.

**[GAP — LOW] /docs page loads Scalar from CDN without SRI**
`src/app/docs/page.tsx` loads Scalar from `cdn.jsdelivr.net` with no `integrity` attribute. A CDN compromise would serve malicious JS under the `terremoto.hazlohoy.org` origin.
_Target:_ pin the Scalar version and add a `integrity="sha384-..."` attribute, or self-host the Scalar bundle.

---

## 6. Subsystem 05 — Consumers and External API

### 6.1 What exists today

| Component | File | Maturity |
|---|---|---|
| GET /api/v1/reports (collection) | `src/app/api/v1/reports/route.ts` | solid |
| GET /api/v1/reports/{id} | `src/app/api/v1/reports/[id]/route.ts` | solid |
| GET /api/v1/reports/{id}/history | `src/app/api/v1/reports/[id]/history/route.ts` | solid |
| POST /api/v1/reports (partner write) | `src/app/api/v1/reports/route.ts` | solid |
| PATCH /api/v1/reports/{id} | `src/app/api/v1/reports/[id]/route.ts` | solid |
| OpenAPI 3.1.0 spec + /docs | `public/openapi.yaml` | solid |
| HTTP cache constants | `src/lib/httpCache.ts` | solid |
| Type routing library | `src/lib/reports.mjs` | solid |
| Server-side data aggregation | `src/lib/data.ts` | solid |
| Partner key authenticator | `src/lib/partnerAuth.ts` | solid |
| FR internal API (/api/fr/*) | `src/app/api/fr/` | partial |
| Consumer SSR pages | `src/app/mapa/page.tsx` et al. | solid |
| Azure transparent proxy (NEVER MERGE) | `feat/originalcat-api-hospitalizados:src/app/api/duplicates/[[...path]]/route.ts` | blocker |

**Capabilities present today:**

- Five v1 endpoints serving all 5 report types. PII firewall via `public_*` views; `VIEW_COLUMNS` whitelist in `reports.mjs` — `SELECT *` never used against raw tables.
- Keyset cursor pagination (`created_at|id` composite cursor) with injection-safe `parseSince` validation (validates `TIMESTAMP_RE` and `UUID_RE` before PostgREST interpolation).
- Vercel Edge CDN caching on all open GET endpoints: `s-maxage=60, stale-while-revalidate=300`. Error responses get no `Cache-Control` to prevent caching of transient failures.
- OpenAPI 3.1.0 spec at `/openapi.yaml`; interactive docs at `/docs` (Scalar renderer, `robots: index: false`).
- `data.ts` (server-only) aggregates data from `public_*` views plus two external sources: Google Sheets hospital CSV (`HOSPITAL_REGISTRY_CSV_URL`) and `desaparecidos-terremoto-api.theempire.tech`. Both are consumed without canonical type-stamping.
- `public_help_offers` has no consumer detail page (`href: ''` in `getMatchingRequests`; no `/oferta/[id]` route).

**Security incident history relevant to this subsystem:** the `desaparecidos-terremoto-api.theempire.tech` source was previously compromised (git log: `"Security: PAUSE auto-sync (compromised source mass-marking people found)"` and `"Ingest hardening: never trust desaparecidos found status"`). The source is still consumed in `data.ts` for search pages. If re-compromised, bad data enters missing-person search results.

### 6.2 CRITICAL CONSTRAINT — Azure transparent-proxy branch MUST NEVER MERGE

**[CONSTRAINT — PERMANENT] feat/originalcat-api-hospitalizados — DO NOT MERGE**

Branch `feat/originalcat-api-hospitalizados` (PR #32, closed but branch on upstream) adds **7 catch-all transparent proxy routes**:

```
/api/duplicates/[[...path]]
/api/exports/[[...path]]
/api/groups/[[...path]]
/api/records/[[...path]]
/api/relationships/[[...path]]
/api/uploads/[[...path]]
/[dataset_slug]/api/[[...path]]
```

Each route forwards all headers (including any auth tokens) and the full request body to the Azure backend at `venezuela-terremoto-c4gafbfpc0dadpcj.eastus-01.azurewebsites.net` with **no authentication enforcement, no ACL translation, no audit log, and no rate limiting at the Next.js layer**. The Azure backend's own auth is the only gate — which is not auditable from this codebase.

This branch **MUST NEVER MERGE** to `staging` or `main`. It must remain permanently unmerged and should be closed/rejected in the PR tracker. Add a `CODEOWNERS` deny entry and a CI check that fails if any of these 7 paths appear in `src/app/api/`. Any new contributor or reviewer encountering this branch should treat it as permanently rejected.

### 6.3 Gaps vs. to-be architecture

**[GAP — HIGH] No /api/desaparecidos external consumer endpoint**
Missing-persons data is accessible via `GET /api/v1/reports?type=missing_person` but the to-be model describes a dedicated `/api/desaparecidos` surface. The `searchMissingPersonsApi` and `getMissingWithPhotos` functions in `data.ts` aggregate from the external `desaparecidos-terremoto-api` source but this aggregated view is not callable by external partners.
_Target:_ introduce `/api/v1/reports?type=missing_person` as the canonical path (already exists); document it explicitly as the missing-persons consumer endpoint in the OpenAPI spec.

**[GAP — HIGH] No read-only API key scope**
GET endpoints are completely open (no key required). The to-be model describes per-endpoint read/write permissions per consumer. No mechanism exists for issuing read-scoped keys.
_Target:_ add `read` to the valid scopes in `api_partners.scopes`; enforce it on the collection GET when a key is presented; add a mode where the collection endpoint requires a (read or write) key to prevent anonymous bulk harvest.

**[GAP — HIGH] No ACL between external data sources and HUB canonical model**
`data.ts` consumes the hospital registry CSV and `desaparecidos` API without normalization, type-stamping, or dedup. These appear in search results but are not canonical HUB reports — they have no `source`, `external_id`, or `entity_id`.
_Target:_ route all external data sources through the HUB ingest pipeline (POST `/api/v1/reports` with a registered partner key for each source). Retire raw consumption in `data.ts` once the sources are ingested canonically.

**[GAP — HIGH] Bulk-harvest and cross-entity timeline joins not prevented**
The open collection endpoint enables bulk harvest of person-movement data with no per-consumer accounting. A consumer can paginate through all `checkins` with `?type=missing_person` and build a location timeline without any access logging.
_Target:_ server-side access logging (`audit_log action='read'`); bulk-fetch detection on `(ip, type, hour)` sliding window; prohibit cross-entity timeline joins in the public API response shape.
**[RATIFY]** Recommended default: log all collection reads server-side before any public launch with anchor partners.

**[GAP — MEDIUM] collection_centers invisible to external consumers via v1 API**
`getCollectionCenters()` and `getAbroadCenters()` in `data.ts` read the `collection_centers` table directly. The `public_collection_centers` view (migration `0014`) exists with correct PII exclusion, but there is no `/api/v1/reports?type=collection_center` endpoint and no registered `collection_center` type in `TYPE_MAP`. External partners cannot query collection centres through the standard API surface.

**[GAP — MEDIUM] Adoption / cold-start risk: the HUB is only a source of truth if organisations push**
The HUB's value is proportional to the completeness of provider coverage. Today there is no documented anchor-partner onboarding plan. If the first 1–2 major humanitarian organisations (Cruz Roja Venezuela, UNHCR, or equivalent) do not commit to pushing data, the platform cannot serve as a canonical source of truth regardless of technical quality.
**[RATIFY]** Recommended action: identify and formally onboard the first 1–2 anchor providers before public launch. Document their incentive (unified dedup, public search, data aggregation) in a partner brief. The team should treat this as a strategic priority, not a technical one.

**[GAP — MEDIUM] Resolution-rate north-star metric is gameable**
Tracking "persons found / total missing" as a platform health metric can be gamed by providers mass-marking persons as resolved without independent verification. The `desaparecidos` source incident is a real example of this attack.
_Target:_ distinguish `claimed_resolved` (provider assertion) from `independently_verified` (corroborated by a second provider or admin review). Expose only `independently_verified` in public dashboards. The ingest hardening commit (`"never trust desaparecidos found status"`) is the correct model — codify this as a policy in `canonical.mjs`.

**[GAP — LOW] public_help_offers has no consumer detail page**
`getMatchingRequests()` returns help offers with `href: ''`. No `/oferta/[id]` SSR route exists. This is an incomplete consumer experience but not a security or data-integrity gap.

---

## 7. Subsystem 06 — Repo, Infra, and Governance

### 7.1 What exists today

| Component | File | Maturity |
|---|---|---|
| CI (lint/typecheck/test) | `.github/workflows/ci.yml` | solid |
| Migration auto-apply | `.github/workflows/apply-migrations.yml` | solid |
| Migration PR check | `.github/workflows/check-migrations.yml` | solid |
| Issue triage | `.github/workflows/issue-triage.yml` | solid |
| Label sync | `.github/workflows/labels.yml` | solid |
| Ingest dedup cron (paused) | `.github/workflows/ingest.yml` | partial |
| Sync terremoto cron (paused) | `.github/workflows/sync-terremoto.yml` | partial |
| CODEOWNERS (7 areas, placeholders) | `.github/CODEOWNERS` | partial |
| PR template | `.github/pull_request_template.md` | solid |
| Issue templates | `.github/ISSUE_TEMPLATE/` | solid |
| Branch strategy docs | `docs/colaboracion/estrategia-de-ramas-y-proteccion.md` | partial |
| Migration governance docs | `docs/colaboracion/gestion-de-migraciones.md` | solid |
| Governance roles + ADR | `docs/colaboracion/gobernanza.md` | solid |
| AI agent harness | `AGENTS.md` + `.claude/settings.json` | solid |
| Structured logging (JSON, PII allow-list) | `src/lib/log.mjs` | solid |
| Security headers + CORS config | `next.config.ts` | solid |
| i18n (ES/EN, next-intl, 18+ namespaces) | `src/i18n/` | solid |
| Supabase local config (PostgreSQL 17) | `supabase/config.toml` | solid |
| CONTRIBUTING.md | `CONTRIBUTING.md` | solid |
| SECURITY.md | `SECURITY.md` | solid |
| Open-source readiness checklist | `docs/OPEN_SOURCE_FORKING.md` | solid |
| **LICENSE** | `LICENSE` | **MISSING** |
| CODE_OF_CONDUCT | `CODE_OF_CONDUCT.md` | missing |
| CHANGELOG | `CHANGELOG.md` | missing |

### 7.2 Gaps vs. to-be architecture

**[GAP — BLOCKER] Turborepo monorepo scaffold does not exist — MVP Step 1**
No `turbo.json`, no `pnpm-workspace.yaml`, and no `apps/` or `packages/` directory layout exists in the repo. The canonical spec defines the monorepo scaffold (`apps/hub/`, `apps/hazlohoy/`, `packages/{canonical,acl,permissions}/`) as MVP increment Step 1 — the highest-priority, zero-schema-change work item and a prerequisite for all package extractions. Without it, contributors cannot work on hazlohoy or the canonical/acl packages independently.
_Target:_ create the Turborepo monorepo scaffold as the first PR: add `turbo.json`, `pnpm-workspace.yaml`, move the existing Next.js app root into `apps/hub/`, and create stub `package.json` files for `apps/hazlohoy/`, `packages/canonical/`, `packages/acl/`, `packages/permissions/`. Zero schema changes required.

**[GAP — BLOCKER] LICENSE file absent**
`LICENSE` does not exist in the repository root. Without it the repo is legally all-rights-reserved by default despite having open collaboration infrastructure. External contributors, deployers, and humanitarian partners are in a legally ambiguous position.
_Target:_ add `LICENSE` (MIT recommended **[RATIFY]** — recommended default: MIT with NOTICE file; the permissive patent grant suits humanitarian forks while retaining attribution requirements). `docs/OPEN_SOURCE_FORKING.md` lists this as item #1.

**[GAP — HIGH] CODEOWNERS team names are all placeholders**
`.github/CODEOWNERS` warns: `REEMPLAZA los @mawmawmaw/equipo-* por los equipos reales de GitHub`. All 7 domain entries use placeholder team names. CODEOWNERS protection is entirely inactive — PRs to `/supabase/migrations/`, `/src/lib/fr.ts`, and `/src/app/admin/` currently receive no mandatory domain review.
_Target:_ create the 7 GitHub teams and replace placeholders. Priority teams: `equipo-db` (owns all migrations), `equipo-fr` (owns `fr.ts`, consent gate, biometric paths), `equipo-admin` (owns admin/ and moderation paths).

**[GAP — HIGH] Branch protection rules are documented but not machine-enforced**
`docs/colaboracion/estrategia-de-ramas-y-proteccion.md` documents required settings (2 approvals for `main`, linear history, no bypass including admins) but these are prose docs — not IaC (Terraform / GitHub CLI). If a maintainer accidentally disables a setting in the GitHub UI, no drift detection exists.
_Target:_ add a `github-settings.yml` (via `probot/settings` or equivalent) or a Terraform module that encodes the branch protection rules as code and is applied in CI.

**[GAP — MEDIUM] npm run build not in CI**
`.github/workflows/ci.yml` runs lint, `tsc --noEmit`, and `node --test` but does not run `next build`. A broken Next.js build passes all CI checks and only fails at Vercel deploy time.
_Target:_ add `npm run build` step to CI (or a build-check job); gate merge on build success.

**[GAP — MEDIUM] No empty-DB migration history replay in CI**
`docs/colaboracion/gestion-de-migraciones.md` explicitly notes that a full-history replay test is "RECOMENDADO, no implementado aún". A migration with a hidden ordering dependency could break a fresh environment (disaster recovery, new dev onboarding).
_Target:_ add a CI job that spins up the local Supabase stack and applies all migrations from scratch; fail if any migration errors.

**[GAP — MEDIUM] Observability alerts not wired**
`src/lib/log.mjs` emits structured JSON logs with PII sanitisation. `docs/observabilidad-logging.md` explicitly defers alert wiring: "pendiente, no se cablea hoy". Errors write to Vercel log output only — no paging, no drain, no Sentry.
_Target:_ configure a Vercel Log Drain to a log-management service; set up P0/P1 alert rules on `log.error` events and on `rate_limit_hit` RPC call volume spikes.

**[GAP — MEDIUM] Governance and contributor docs are Spanish-only**
`docs/colaboracion/gobernanza.md`, `CONTRIBUTING.md`, and channel docs have no English translations. The UI has full EN translation (18+ next-intl namespaces) but contributor docs do not.
_Target:_ translate `CONTRIBUTING.md` and `gobernanza.md` into English; at minimum add an English summary section. International humanitarian organisations need to be able to evaluate the governance model before committing to the platform.

**[GAP — LOW] issue-triage.yml only fires on the default branch (main)**
Auto-labeling is not live until the workflow is promoted from `staging` to `main`. Until then, issues are not automatically triaged.

**[GAP — LOW] Both data-ingestion crons are paused**
`ingest.yml` and `sync-terremoto.yml` crons are commented out with "PAUSADO, reactivar deliberadamente". If operators forget to re-enable them, data freshness degrades silently.

**[GAP — LOW] CODE_OF_CONDUCT.md and CHANGELOG.md absent**
Standard OSS requirements. `docs/OPEN_SOURCE_FORKING.md` does not list CODE_OF_CONDUCT explicitly, but it is required for GitHub's Open Source Community Standards badge and contributor expectations.

---

## 8. Component → Platform Area mapping table

The seven target platform areas are:

| # | Platform Area |
|---|---|
| 01 | Canonical Contract (`packages/canonical/`) |
| 02 | ACL + Ingest (`packages/acl/` + `apps/hub/src/lib/ingest.mjs`) |
| 03 | Event Traceability (`entity_event_log` table + append-only audit) |
| 04 | Permissions + Partner Auth (`packages/permissions/` + `api_partners`) |
| 05 | Trust & Safety (dedup, FR consent, moderation, threat model) |
| 06 | hazlohoy Consumer App (`apps/hazlohoy/`) |
| 07 | External Consumer API (`GET|POST|PATCH /api/v1/reports`) |

| Current Component | File / Migration | Target Platform Area |
|---|---|---|
| `canonical.mjs` enum registry | `src/lib/canonical.mjs` | 01 Canonical Contract |
| `types.ts` view interfaces | `src/lib/types.ts` | 01 Canonical Contract |
| `database.types.gen.ts` (stale) | `src/types/database.types.gen.ts` | 01 Canonical Contract |
| buildRow() ingest gate | `src/lib/ingest.mjs` | 02 ACL + Ingest |
| batchIngest.mjs | `src/lib/batchIngest.mjs` | 02 ACL + Ingest |
| internalWrite.mjs | `src/lib/internalWrite.mjs` | 02 ACL + Ingest |
| ingest_reports RPC | migration `0016` | 02 ACL + Ingest |
| checkins / help_requests / help_offers / damaged_reports tables | migrations `0001`, `0005` | 02 ACL + Ingest |
| public_* PII-stripping views | migration `0001` | 02 ACL + Ingest → 07 External API |
| ingest.yml dedup cron | `.github/workflows/ingest.yml` | 02 ACL + Ingest |
| audit_log table + RPCs | migration `0016` | 03 Event Traceability |
| patch_report RPC | migration `0016` | 03 Event Traceability |
| history endpoint | `src/app/api/v1/reports/[id]/history/route.ts` | 03 Event Traceability |
| audit.mjs projection | `src/lib/audit.mjs` | 03 Event Traceability |
| ModerationRow (no audit — gap) | `src/components/admin/ModerationRow.tsx` | 03 Event Traceability (gap) |
| api_partners table + seed | migration `0015` | 04 Permissions + Partner Auth |
| apiAuth.mjs LRU cache | `src/lib/apiAuth.mjs` | 04 Permissions + Partner Auth |
| partnerAuth.ts | `src/lib/partnerAuth.ts` | 04 Permissions + Partner Auth |
| rateLimit.ts dual-backend | `src/lib/rateLimit.ts` | 04 Permissions + Partner Auth |
| rate_limit migration | migration `0022` | 04 Permissions + Partner Auth |
| admin.ts two-tier model | `src/lib/admin.ts` | 04 Permissions + Partner Auth |
| reviewer.ts | `src/lib/reviewer.ts` | 04 Permissions + Partner Auth |
| RBAC tables (PR #97) | migration `202606280003_rbac.sql` | 04 Permissions + Partner Auth |
| admin_emails + is_super_admin | migrations `0006`, `0020` | 04 Permissions + Partner Auth |
| reviewer_emails + group_locks | migration `202606280002` | 04 Permissions + Partner Auth |
| login_throttle | migration `0021` | 04 Permissions + Partner Auth |
| middleware CSP | `src/middleware.ts` | 04 Permissions + Partner Auth |
| dedup-lib.mjs (fuzzyKey/nameConfidence/clusterNames) | `scripts/dedup-lib.mjs` | 05 Trust & Safety |
| dedup.ts TS mirror | `src/lib/dedup.ts` | 05 Trust & Safety |
| dedupeApi.ts (gap: browser-direct) | `src/lib/dedupeApi.ts` | 05 Trust & Safety |
| fr.ts server-only biometric | `src/lib/fr.ts` | 05 Trust & Safety |
| frConsent.mjs (PR #110, unmerged — P0 BLOCKER) | `src/lib/frConsent.mjs` | 05 Trust & Safety |
| deduplicar review console | `src/app/deduplicar/` | 05 Trust & Safety |
| people.ts cross-source merge | `src/lib/people.ts` | 05 Trust & Safety |
| classifyHeuristic.ts | `src/lib/classifyHeuristic.ts` | 05 Trust & Safety |
| FaceRecognition.tsx admin panel | `src/components/admin/FaceRecognition.tsx` | 05 Trust & Safety |
| classify API route | `src/app/api/classify/route.ts` | 05 Trust & Safety |
| collection_centers (gap: no ACL adapter, no v1 endpoint) | migration `0014` | 05 Trust & Safety → 02 ACL + Ingest |
| sightings + request_responses privacy relay | migrations `0009`, `0010` | 05 Trust & Safety |
| data.ts SSR aggregation | `src/lib/data.ts` | 06 hazlohoy Consumer App |
| Consumer SSR pages (mapa/buscar/galeria etc.) | `src/app/mapa/` et al. | 06 hazlohoy Consumer App |
| i18n next-intl ES/EN | `src/i18n/` | 06 hazlohoy Consumer App |
| GET /api/v1/reports collection + single | `src/app/api/v1/reports/route.ts` | 07 External Consumer API |
| POST /api/v1/reports partner write | `src/app/api/v1/reports/route.ts` | 07 External Consumer API |
| PATCH /api/v1/reports/{id} | `src/app/api/v1/reports/[id]/route.ts` | 07 External Consumer API |
| GET history | `src/app/api/v1/reports/[id]/history/route.ts` | 07 External Consumer API |
| reports.mjs type routing | `src/lib/reports.mjs` | 07 External Consumer API |
| httpCache.ts | `src/lib/httpCache.ts` | 07 External Consumer API |
| openapi.yaml + /docs | `public/openapi.yaml` | 07 External Consumer API |
| CI / migration workflows | `.github/workflows/` | Cross-Cutting |
| CODEOWNERS | `.github/CODEOWNERS` | Cross-Cutting |
| log.mjs structured logging | `src/lib/log.mjs` | Cross-Cutting |
| next.config.ts security headers | `next.config.ts` | Cross-Cutting |
| AGENTS.md + .claude/settings.json | `AGENTS.md` | Cross-Cutting |
| apiPolicy.mjs CORS + error shaping | `src/lib/apiPolicy.mjs` | Cross-Cutting |

---

## 9. Cross-cutting gaps summary

The table below consolidates every gap by severity. **[RATIFY]** markers indicate where human or legal decision is required before the recommended default can be adopted.

| Severity | Gap | Subsystem | RATIFY? |
|---|---|---|---|
| **BLOCKER** | Turborepo monorepo scaffold absent — MVP Step 1, prerequisite for all package extractions | 06 | |
| **BLOCKER** | PR #110 (frConsent.mjs) not merged — unconditional biometric indexing; P0, must merge before any public deploy | 03 | **[RATIFY]** consent model |
| **BLOCKER** | dedupeApi.ts calls FastAPI from browser — security/PII gap | 03 | |
| **BLOCKER** | feat/originalcat-api-hospitalizados — PERMANENT CONSTRAINT: DO NOT MERGE (7 catch-all routes, no auth/ACL/audit) | 05 | |
| **BLOCKER** | LICENSE file absent — repo is legally all-rights-reserved | 06 | **[RATIFY]** MIT |
| **HIGH** | apiAuth.mjs LRU cache.clear()-on-overflow → thundering-herd | 01 | |
| **HIGH** | fuzzyKey: no false-positive analysis; wrong merge = life-safety error | 03 | |
| **HIGH** | FR vector retention policy: undefined — required before any GDPR compliance claim; needs maintainer + legal decision | 03 | **[RATIFY]** retention window |
| **HIGH** | FR vector deletion endpoint: not implemented — subjects must be able to request deletion | 03 | |
| **HIGH** | Biometric data: hub should store match-signal not raw embeddings; no deletion-on-archival flow | 03 | **[RATIFY]** retention window |
| **HIGH** | Cross-provider PATCH: any key mutates any report; no ownership check | 01 + 05 | |
| **HIGH** | Open read API: bulk person-movement harvest; no per-key rate limit; no access logging | 05 + 07 | **[RATIFY]** logging model |
| **HIGH** | No canonical entity + longitudinal timeline (`entity_id` / `entity_event_log`) | 02 | |
| **HIGH** | No trust-level / level-of-truth scoring on ingested data | 02 | |
| **HIGH** | RBAC typo ("modupe.review") in PR #97 — permission check silently fails | 04 | |
| **HIGH** | Middleware provides no auth backstop for admin/reviewer routes | 04 | |
| **HIGH** | PR #114 and PR #118 timing protections not merged | 04 | |
| **HIGH** | Partner scopes and RBAC are disconnected auth subsystems | 04 | |
| **HIGH** | CODEOWNERS team names are all placeholders — domain review inactive | 06 | |
| **HIGH** | Branch protection rules documented but not machine-enforced | 06 | |
| **HIGH** | No ACL between external data sources (hospital CSV, desaparecidos API) and HUB canonical model | 05 + 07 | |
| **HIGH** | No read-only API key scope | 07 | |
| **HIGH** | collection_centers: missing provenance columns (source, external_id, created_by_partner_id) and no v1 API endpoint | 02 + 05 | |
| **MEDIUM** | database.types.gen.ts is stale (newer tables absent) | 02 | |
| **MEDIUM** | Classification not wired to HUB ingest pipeline | 01 | |
| **MEDIUM** | dedup.ts TS mirror can drift from dedup-lib.mjs (target: packages/canonical/dedup.mjs) | 03 | |
| **MEDIUM** | Moderation actions have no audit trail (hide/unhide/delete) | 03 | |
| **MEDIUM** | No ACL adapter per type (registry-as-code not yet extracted) | 02 | |
| **MEDIUM** | admin_emails seeded with hardcoded email (migration 0006) | 04 | |
| **MEDIUM** | No api_partners key expiry or rotation workflow | 04 | |
| **MEDIUM** | PR #131 (FR SSRF) not merged | 04 | |
| **MEDIUM** | npm run build not in CI | 06 | |
| **MEDIUM** | No empty-DB migration history replay in CI | 06 | |
| **MEDIUM** | Observability alerts not wired | 06 | |
| **MEDIUM** | Governance/contributor docs are Spanish-only | 06 | |
| **MEDIUM** | collection_centers invisible to external consumers (no v1 API endpoint, no registered type) | 07 | |
| **MEDIUM** | Adoption / cold-start: no anchor-partner onboarding plan | 07 | **[RATIFY]** partner selection |
| **MEDIUM** | Resolution-rate north-star is gameable (claimed vs. independently verified) | 07 | |
| **LOW** | /docs Scalar CDN without SRI attribute | 04 | |
| **LOW** | public_help_offers has no consumer detail page | 07 | |
| **LOW** | Both data-ingestion crons are paused; no operator reminder | 06 | |
| **LOW** | Issue-triage.yml only fires on main (not yet promoted) | 06 | |
| **LOW** | CODE_OF_CONDUCT.md and CHANGELOG.md absent | 06 | |
| **LOW** | No self-service API key issuance or partner self-registration | 01 + 07 | |
| **NORTH STAR** | collection_centers missing external_id column for cross-source provenance (additive migration, future) | 02 | |

---

## 10. Good-first-work per platform area

Each item is sized for a single contributor working alone, requires no cross-subsystem coordination, and has a clear acceptance criterion.

**01 Canonical Contract**

- `packages/canonical/` scaffolding: move `canonical.mjs` into a new Turborepo package; re-export from `apps/hub` with `export * from '@va/canonical'`. All existing imports continue to work. (Depends on MVP Step 1: monorepo scaffold.)
- Add `supabase gen types typescript` as a `npm run db:types` script and document in CONTRIBUTING.md.

**02 ACL + Ingest**

- Add `expires_at TIMESTAMPTZ` column to `api_partners` (nullable; existing rows remain valid). Migration must be expand-only (nullable column, no backfill required).
- Add `read` scope to the valid scope set in `api_partners.scopes`; document in `public/openapi.yaml` SecurityScheme.

**03 Event Traceability**

- Add `entity_id UUID REFERENCES entities(id) ON DELETE SET NULL` (nullable) to `checkins`, `help_requests`, `help_offers`, `damaged_reports` as a single expand-only migration with a `COMMENT ON COLUMN` explaining the north-star intent. Introduces no breaking change.
- Route `ModerationRow.tsx` hide/unhide actions through an RPC that appends to `audit_log` with `action = 'moderate_hide'` / `'moderate_unhide'`.

**04 Permissions + Partner Auth**

- Fix the `"modupe.review"` typo in `feat/rbac-foundation:src/lib/rbac.ts`; add a test asserting `user_permissions()` returns `"module.review"` for the reviewer role.
- Merge PR #114 (constant-time admin signup floor) and PR #118 (reviewer auth timing).

**05 Trust & Safety**

- Merge PR #110 (frConsent.mjs). Add a `node --test` test that asserts `submitCheckin` does NOT call `frIndexPerson` when `fr_consent` is absent or false.
- Merge PR #131 (FR SSRF fix).

**06 hazlohoy Consumer App**

- Extract hazlohoy source into `apps/hazlohoy/`, rewire imports to use `/api/v1/*` only. This is MVP Step 1 of the monorepo extraction and the prerequisite for all other area-06 work. No schema changes required; the acceptance criterion is that the hazlohoy UI builds and runs pointing at `/api/v1/reports` with the `VA_PARTNER_ID` key.

**07 External Consumer API**

- Add `POST /api/v1/dedup` proxy route (server-side relay to FastAPI, replacing the current direct browser call in `dedupeApi.ts`). The route must validate the caller's admin/reviewer session, forward the request to `FR_BASE`, and log the action to `audit_log`.
- Add `/oferta/[id]` SSR page for `help_offer` detail view (removes the `href: ''` gap in `getMatchingRequests`).

---

## 11. Resumen (ES)

Este documento es el inventario del estado actual de la plataforma Venezuela Ayuda HUB y el análisis de brechas frente a la arquitectura objetivo. Cubre seis subsistemas analizados a partir de los archivos reales del branch `staging`.

**Estado general:** el núcleo de ingesta, el modelo de datos y los cinco endpoints de la API externa están en madurez **sólida**. La vista `public_collection_centers` existe en migración `0014` con exclusión de PII correcta; la brecha pendiente es el adaptador ACL y el endpoint v1, que son trabajo incremental North Star, no bloqueantes. Las brechas críticas se concentran en cuatro áreas:

1. **Andamiaje del monorepo:** no existe `turbo.json` ni la estructura `apps/`+`packages/`. Este es el **Paso 1 del MVP** y un bloqueante para todo trabajo paralelo en los paquetes canónicos, ACL y permisos. Su ausencia es la brecha de prioridad más alta sin connotación de seguridad.

2. **Seguridad y privacidad:** el PR #110 (consentimiento biométrico) es un bloqueante **P0** antes de cualquier despliegue público — `frIndexPerson` se ejecuta incondicionalmente en la rama staging actual. La rama `feat/originalcat-api-hospitalizados` con 7 rutas de proxy transparente hacia Azure **nunca debe fusionarse** (ninguna autenticación, ACL ni auditoría en la capa Next.js). La API de deduplicación es llamada directamente desde el navegador (`dedupeApi.ts`) exponiendo datos potencialmente sensibles. No existe política de retención de vectores biométricos ni endpoint de eliminación — ambos requeridos antes de cualquier afirmación de cumplimiento GDPR, y que necesitan decisión de mantenedores más revisión legal.

3. **Modelo de datos e identidad:** no existe un concepto de entidad canónica con línea de tiempo longitudinal. `collection_centers` carece de columnas de procedencia (`source`, `external_id`), adaptador ACL y endpoint v1 — aunque la vista `public_collection_centers` ya existe. El algoritmo `fuzzyKey` no ha sido analizado para tasas de falsos positivos — una fusión incorrecta de personas distintas es un error de seguridad vital. La ubicación canónica consolidada para `fuzzyKey` es `packages/canonical/dedup.mjs` (no un paquete separado `packages/dedup/`).

4. **Gobernanza y cumplimiento:** el archivo `LICENSE` no existe, lo que deja al repositorio en una posición legalmente ambigua a pesar de tener infraestructura de colaboración abierta. Los nombres de equipos en `CODEOWNERS` son todos marcadores de posición; la protección de dominio no está activa. Las reglas de protección de ramas están documentadas pero no son código ejecutable.

**Decisiones marcadas [RATIFY]:** modelo de consentimiento FR, política de retención biométrica (recomendado: 90 días post-desastre), endpoint de eliminación de vectores FR, licencia MIT, modelo de registro de accesos de lectura, jurisdicción de alojamiento y postura ante requerimientos legales, y plan de incorporación de proveedores ancla.

**Próximos pasos inmediatos (por severidad):**

1. Crear andamiaje del monorepo Turborepo (`turbo.json`, `apps/hub/`, `apps/hazlohoy/`, `packages/{canonical,acl,permissions}/`) — Paso 1 del MVP, cero cambios de esquema.
2. Fusionar PR #110 (consentimiento FR) — bloqueante P0.
3. Agregar archivo `LICENSE` (MIT recomendado).
4. Crear proxy servidor para `dedupeApi.ts` (`POST /api/v1/dedup`) — eliminar llamadas directas desde el navegador.
5. Extraer `apps/hazlohoy/` y reconectar imports a `/api/v1/*` únicamente.
6. Fusionar PR #114 y PR #118 (protección de tiempo constante).
7. Fusionar PR #131 (SSRF en integración FR).
8. Corregir la errata `"modupe.review"` en PR #97.
9. Implementar registro de accesos en los endpoints de lectura.
10. Documentar la política de retención biométrica y endpoint de eliminación FR; obtener aprobación legal (**[RATIFY]**).
11. Crear los 7 equipos de GitHub y reemplazar los marcadores en `CODEOWNERS`.
12. Identificar y formalizar el primer proveedor ancla (**[RATIFY]**).
