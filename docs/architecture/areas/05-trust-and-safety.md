# Area 05 — Trust & Safety

## Purpose & Scope

Trust & Safety is the cross-cutting platform layer that keeps vulnerable people safe while their data passes through a system operated by multiple untrusted third-party providers in a hostile political environment. Every other area depends on this one: data cannot be ingested (Area 02), traced (Area 03), or consumed (Area 07) safely without the controls defined here.

The scope of this area is deliberately broader than a typical application security layer. It covers:

- **Privacy-by-default** — PII never reaches the public API or public views, at rest or in transit
- **Biometric / FR consent** — explicit consent gate before any face-vector indexing, plus deletion
- **Retention & deletion** — what the hub keeps, for how long, and how it is purged
- **Confidence-driven moderation** — a scoring pipeline that routes unverified claims to human review rather than auto-publishing
- **Threat model** — who the adversaries are and what architectural mitigations apply
- **Open-read-API containment** — limiting bulk person-movement harvesting from the public GET endpoint
- **Cross-provider PATCH containment** — preventing any partner from mutating another partner's records
- **fuzzyKey life-safety** — conservative identity merge policy because a false positive is a life-safety bug

Area 05 does not own the RBAC permission tables (those live in `packages/permissions/` and are implemented in PR #97 + PR #103). It consumes them.

---

## Where It Lives

```
apps/hub/
  src/
    lib/
      apiAuth.mjs              # Partner key auth, LRU cache, scope enforcement
      fr.ts                    # Biometric index / delete — server-only
      frConsent.mjs            # Consent gate logic (PR #110, not yet merged)
      dedupeApi.ts             # [GAP] Direct browser→FastAPI call — must be proxied
      rateLimit.ts             # Dual-backend rate limiter (Postgres RPC + in-memory)
    app/
      api/
        v1/
          reports/
            route.ts           # GET (open, public) · POST (write scope)
            [id]/route.ts      # PATCH — cross-partner ownership gap lives here
        fr/                    # /check-duplicate (public) · /duplicates · /reconcile · /search (admin)
  middleware.ts                # CSP on all routes; session refresh for /admin + /deduplicar only
                               # [GAP] no auth enforcement for API routes; per-key rate limiting
                               #        cannot be placed here (runs before API route handlers,
                               #        no access to api_partners table or parsed keys)
  supabase/
    migrations/
      0015_api_partners.sql    # api_partners table: scopes TEXT[]
      0016_audit_log.sql       # Append-only audit; action = CREATE | UPDATE | HIDE
packages/
  permissions/                 # RBAC: permissions, roles, role_permissions, user_roles
  acl/                         # Outbound field redaction (PR #103)
```

---

## Contract to Other Areas

| Caller area | What Trust & Safety provides |
|---|---|
| [02 — ACL Ingest](./02-acl-ingest.md) | `shouldIndexForFR()` consent check before `frIndexPerson`; `buildRow()` must pass audit trail fields; POST /v1/reports `reports:write` scope enforcement |
| [03 — Event Traceability](./03-event-traceability.md) | `fr_consent` column on `checkins`; PII field list (`phone_private`, `email_private`, `fr_vector`) excluded from `public_*` views; `audit_log` as tamper-evidence store for FR events |
| [04 — Permissions + Partner Auth](./04-permissions-partner-auth.md) | Conservative fuzzyKey merge policy; `/api/v1/dedup` proxy mandate (blocks browser-FastAPI gap); human-confirm gate for low-confidence merges; partner source ownership enforcement in PATCH |
| [06 — hazlohoy Consumer App](./06-hazlohoy-consumer-app.md) | Rate-limit middleware contract; access log schema; bulk-fetch detection |
| [07 — External Consumer API](./07-external-consumer-api.md) | Prohibition on cross-entity timeline joins in public API; signed URL surface; per-key rate limiting at the API route layer |

---

## Threat Model

The system operates in an environment where adversaries have both the motive and the means to abuse it.

**Named adversary classes:**

1. **State-actor surveillance** — Venezuelan intelligence services or aligned actors scraping the open read API to build a database of displaced persons and their locations over time. Public cross-entity timeline joins make this trivial at today's rate limits.

2. **Traffickers and criminal networks** — Actors targeting known-vulnerable populations (unaccompanied minors, women in transit) by querying the API for specific names, last-seen locations, or family relationships.

3. **Malicious or compromised providers** — An NGO partner whose API key is stolen, sold, or whose staff goes rogue. Today any partner with a `reports:write` scope can PATCH records submitted by a different provider, because although the write-scope check exists (`partner.scopes?.includes("write")`), there is no `partner.source === report.source` ownership guard in `src/app/api/v1/reports/[id]/route.ts`.

4. **Denial-of-service via dedup flooding** — An attacker bombarding the public FR check-duplicate endpoint or the open GET /v1/reports endpoint to exhaust Postgres rate-limit RPC slots or the in-memory fallback.

**Architectural mitigations:**

| Threat | Mitigation | Status |
|---|---|---|
| State scraping | Per-key rate limit (API route layer) + bulk-fetch detection + cross-entity join prohibition | **Gap — not yet built** |
| Trafficker targeting | PII excluded from `public_*` views; signed URLs for photos | Done (PR #94, PR #103) |
| Compromised provider | Source ownership check in PATCH + provider trust tiers + key revoke | **Gap — ownership check missing** |
| DoS via dedup | FR check-duplicate 30/min/IP; POST rate limited; in-memory fallback | Partial |
| Legal seizure | Open-source code (MIT) means no single binary to seize; DB data at hosting jurisdiction risk | See hosting decision below |

**Hosting jurisdiction [RATIFY]:** The current Supabase project's hosting region determines which legal system can compel data disclosure. The recommended default is a jurisdiction with strong data-protection posture and no treaty obligations to Venezuela (e.g., EU-West or US with appropriate DPA). The maintainer team must ratify the exact region and document a legal-process response protocol.

**Open-source as anti-seizure resilience:** Because the codebase is MIT (LICENSE file still missing — must be added before the open-source claim is made), any fork can continue operating if this deployment is seized or taken down. This is a feature, not an accident.

---

## Privacy-by-Default

The core invariant: **no PII field ever appears in a `public_*` view, a CDN-cached response, or an unauthenticated API response.**

### PII firewall

The following columns are stripped at the database view layer (enforced in Supabase migrations, not in application code):

- `phone_private` — contact number
- `email_private` — email address
- `fr_vector` — raw face embedding (not stored if hub follows the match-signal architecture)
- `fr_consent` — biometric consent flag (internal, not exposed)

`audit_log.before` and `audit_log.after` contain full row snapshots (including PII fields). Access to `audit_log` is restricted to `service_role` only (`0016_audit_log.sql` explicitly REVOKEs SELECT from public and all other roles). Application code never exposes audit log contents via any API route.

### Photo storage

Private Supabase Storage bucket with signed URLs (PR #94). Public bucket URLs are no longer used. Signed URLs have a configurable expiry; the recommended default is 1 hour for display contexts and 15 minutes for download contexts. **[RATIFY]**: expiry windows should be ratified by the maintainer team based on UX requirements.

```mermaid
graph LR
    A[Client request] --> B[GET /api/v1/reports]
    B --> C{authenticated?}
    C -- no --> D[public_reports view<br/>no PII, no photo URL]
    C -- yes, partner --> E[service_role query<br/>signed URL generated<br/>TTL = 1h]
    D --> F[CDN cache 60s]
    E --> G[no-cache header]
```

---

## Biometric / FR Consent

FR is strictly assistive: matches always require human verification. No automated action is taken on a face match alone.

### Consent gate (PR #110 — P0 blocker)

`src/lib/frConsent.mjs` exports `shouldIndexForFR(consent, status)`. This function is the sole gate before `frIndexPerson` is called. Its logic:

- Returns `true` only when `consent === '1'` AND `status` is NOT in `THIRD_PARTY_PHOTO_STATUSES`
- 10 unit tests live in `scripts/fr-consent.test.mjs`

The `fr_consent` boolean column must exist on the `checkins` table before PR #110 merges. Any deploy to production before this PR merges is a P0 violation — the platform would index biometrics without explicit consent.

### Hub stores match-signal, not raw embeddings

**Architectural decision:** The hub must not persist raw face vectors (`fr_vector`). The FR-API at `https://fr-api.reportavnzla.com:8443` owns the embedding store. The hub stores only:
- A boolean `fr_indexed` flag — whether the person has been indexed **(Increment: not in current migrations; target column on `checkins`)**
- Match results as `fr_match_id` references — not the embedding itself **(Increment: target column on `checkins`)**

`frIndexPerson` in `src/lib/fr.ts` POSTs only `external_id`, `image_url`, `source`, `person_name`, and `last_seen_location` to the FR-API. The FR-API returns a match signal; the hub records the signal, not the vector. This architectural boundary limits exposure if the hub database is compromised.

### Deletion (`frDeletePerson`)

`frDeletePerson` was added in PR #110 (not yet merged). It must be callable:
1. When a person record is deleted from the hub
2. When consent is withdrawn (`fr_consent` toggled to `false` or `'0'`)
3. On explicit request from the subject or their legal guardian

The deletion call is best-effort (same pattern as `frIndexPerson`) but must be logged to `audit_log`. Because `audit_log.action` currently allows `CREATE | UPDATE | HIDE`, the migration accompanying PR #110 must add `FR_DELETE` to the allowed action set (or use a separate `fr_event_log` table as an alternative). Whichever is chosen, the chosen value must be explicit in the migration and this decision treated as a required companion migration to PR #110.

### Retention window **[RATIFY]**

The hub has no documented retention window for FR index entries at the external FR-API. Recommended default: **90 days after the last status update on the associated record, or until deletion is explicitly requested, whichever comes first.** This must be ratified by legal counsel familiar with Venezuelan diaspora data-protection obligations and the jurisdiction of the hosting environment.

```mermaid
sequenceDiagram
    participant NGO as NGO / Provider
    participant HUB as Hub (POST /v1/reports)
    participant DB as Supabase DB
    participant FR as FR-API (external)

    NGO->>HUB: POST with photo_url + consent=1
    HUB->>HUB: shouldIndexForFR(consent, status)
    alt consent granted + eligible status
        HUB->>FR: frIndexPerson(external_id, image_url, ...)
        FR-->>HUB: 200 OK (match-signal only)
        HUB->>DB: INSERT checkin (fr_indexed=true, NO fr_vector)
    else consent not granted
        HUB->>DB: INSERT checkin (fr_indexed=false)
    end
    DB-->>NGO: 201 Created
```

---

## Confidence-Driven Review Queue

Issue #80 tracks the implementation of a per-claim moderation pipeline. Today there are no pipeline stages between record receipt and storage — data goes directly to the database as submitted.

### Scoring model

Each claim (a field value asserted by a provider) receives a confidence score computed as:

```
claim_confidence = provider_trust × event_confidence × corroboration_factor
```

- `provider_trust` — a value in `[0.0, 1.0]` derived from the `api_partners` trust tier (see cross-provider section below). A new, unverified partner starts at `0.3`.
- `event_confidence` — based on recency, internal consistency, and whether the submitting user was a witness vs. relaying hearsay.
- `corroboration_factor` — multiplier `>1.0` when multiple independent providers report the same fact; `1.0` for single-source.

**Critical note on `provider_trust` scoring:** `provider_trust` must distinguish between provider-self-reported resolution and independently corroborated resolution. A provider that reports its own cases as resolved raises its own trust score, which is gameable. The moderation queue is the enforcement mechanism: cases where the resolving report and the originating report come from the same provider source must be escalated to human review regardless of score, rather than auto-published. This directly ties to the resolution-rate north-star KPI — the hub measures verified resolution, not claimed resolution.

To illustrate: consider a person reported missing (day X, provider A) → found in hospital 789 (day Y, provider B) → needs supply XYZ → in refugee camp 123. The corroboration factor is high because provider B independently confirms a fact initiated by provider A. If provider A were instead the only source for all four events, the corroboration factor is `1.0` and the auto-publish threshold should not be reached for resolution-changing events. The review queue catches exactly this case.

### Routing

| Score range | Disposition | Who acts |
|---|---|---|
| `≥ 0.85` | Auto-publish to `public_reports` view | None — system |
| `0.50 – 0.84` | Held in `moderation_queue` | Human reviewer |
| `< 0.50` | Flagged, not published | Senior reviewer or case manager |

Today's `hidden` boolean on records (toggled by admin hide/unhide with no audit trail) is the primitive that gates visibility. The moderation queue replaces this with a structured state machine with full audit trail entries per transition.

Per-field granularity: a single report may have some fields auto-published (e.g., `last_seen_location` from a high-trust verified provider) and others held for review (e.g., `status` from an unverified new partner).

---

## Open-Read-API Exposure Limits

`GET /api/v1/reports` (`src/app/api/v1/reports/route.ts`) is fully open — no authentication required. Current protections are IP-only rate limiting at 120 requests/minute via `rateLimit.ts`, with a dual-backend (Postgres RPC primary, in-memory fallback).

### Gaps

1. **No per-key rate limit** — authenticated partners are not rate-limited separately from anonymous traffic. A partner could use their key to bypass the IP bucket by rotating IPs.
2. **No bulk-fetch detection** — sequential page-through of all records is indistinguishable from a legitimate single request at current limits.
3. **No access logging** — who fetched which records is not recorded anywhere.
4. **Cross-entity timeline joins** — a consumer can join `desaparecidos` → `checkins` → `collection_centers` via the API to reconstruct a person's full movement timeline over time. This is the highest-risk harvesting vector for state actors.

### Mitigations (Increment)

- Add `access_log` table: `(id BIGINT, partner_id UUID NULLABLE, ip TEXT, path TEXT, query_fingerprint TEXT, fetched_at TIMESTAMPTZ)` — written on every GET /v1/reports response via `service_role`.
- Per-key rate limiting must be implemented at the API route handler layer (inside `src/app/api/v1/reports/route.ts` or a shared `withPartnerAuth` wrapper) — **not** in `middleware.ts`, which runs before API route handlers and has no access to the `api_partners` table or parsed API keys.
- Bulk-fetch detection: flag requests that page through more than N result pages within a rolling window (N = **[RATIFY]**, recommended default: 5 pages = 500 records in 60 seconds).
- Prohibit cross-entity timeline joins in the public API: the `GET /api/v1/reports` response must not include fields that allow trivial re-linkage across entity types without authentication.

---

## Cross-Provider PATCH Containment

`PATCH /api/v1/reports/:id` (`src/app/api/v1/reports/[id]/route.ts`) currently allows any authenticated partner to mutate any other partner's report. The `IMMUTABLE_FIELDS` guard protects `id`, `source`, and `external_id`. The write-scope check at line 162 already enforces `partner.scopes?.includes("write")` and returns `403` if the scope is absent. The gap is not in scope enforcement — **it is in source ownership enforcement**: any partner holding a `reports:write` key can PATCH records submitted by a different provider, because there is no `partner.source === report.source` guard anywhere in the handler.

To make the life-safety stakes concrete: a person reported missing (day X, provider A) → found in hospital 789 (day Y, provider B). A compromised provider C key could PATCH that same record to change `status` to "no encontrado", erasing the hospital finding. The audit log preserves the history, but the public view immediately reflects the attacker's mutation.

### Trust tier model

Introduce a `trust_tier` column on `api_partners`:

| Tier | `trust_tier` | Who qualifies | Can PATCH own records | Can PATCH others | Auto-publish threshold |
|---|---|---|---|---|---|
| Verified NGO | `verified` | Established humanitarian orgs, background-checked | Yes | No | 0.75 |
| Standard partner | `standard` | Default for new integrations | Yes, own records only | No | 0.50 |
| Provisional | `provisional` | New, unvetted | Own records only, limited fields | No | 0.30 |
| Revoked | `revoked` | Compromised or terminated | No | No | N/A |

**[RATIFY]**: The tier assignment criteria and the trust score values above are recommended defaults. The maintainer team must ratify the exact thresholds.

### Mutation-scope limits

PATCH authorization must check:
1. `partner.source === report.source` — can only mutate own records **(the missing check today)**
2. `partner.trust_tier !== 'revoked'` — revoked partners are rejected immediately
3. Field-level scope: `provisional` partners may only update `status` and `notes`, not `name`, `last_seen_location`, or photo fields

### Incident response: key revoke + reversal

When a partner key is suspected compromised:

1. Set `api_partners.revoked_at = NOW()` and `active = FALSE` — the LRU cache in `apiAuth.mjs` will reflect this within its TTL (max 60 seconds).
2. Query `audit_log WHERE source = '<partner_source>' AND occurred_at > <compromise_window>` to identify affected records.
3. Apply reversals from `audit_log.before` snapshots — the append-only audit log is the source of truth for reversal.
4. Rotate to a new key via `generateApiKey()` and communicate out-of-band to the legitimate partner contact.

**LRU cache thundering-herd note:** `apiAuth.mjs` line 59: `if (cache.size >= maxEntries) cache.clear()` — when cache hits 10,000 entries it clears entirely, causing a thundering herd of DB lookups. The fix is to evict the oldest 10% instead. This is a security-adjacent bug because a revoked key could be cached as valid immediately after a cache clear re-populates it from a stale DB read (< 5s miss TTL). This should be fixed alongside the ownership-check work.

---

## fuzzyKey False-Positive = Life-Safety

`fuzzyKey` is the primary identity merge signal for the deduplication system. It is computed in two places:
- `scripts/dedup-lib.mjs` — canonical implementation, source of truth
- `src/lib/dedup.ts` — TypeScript mirror; must stay in sync

A false-positive merge (two different people assigned the same `dedup_key`) is a life-safety bug. Consider: a person reported missing (day X, provider A) → found in hospital 789 (day Y, provider B). If a different person named "Carlos García" (same name, different city) is auto-merged into this entity, the family of the real Carlos García receives the hospital record of a stranger — or worse, the hospital record disappears behind the wrong identity. One canonical entity must represent one real person, traceable event-by-event. A wrong merge collapses two people into one and permanently corrupts the event timeline for both.

### Known gaps

1. **No geoCell used at ingest** — the geographic cell hash is not factored into the fuzzyKey at ingest time. Two people named "Carlos García" in different cities (Caracas vs. Medellín) will share a `dedup_key` and appear as duplicates.
2. **No false-positive rate analysis** — there is no data on the false-positive rate in production. For a dataset of Venezuelan names (high name collision due to limited given-name diversity), this rate may be significant.
3. **No dual-copy sync check** — there is no test asserting that `dedup-lib.mjs` and `dedup.ts` produce identical output for the same inputs.

### Conservative merge policy

```
┌─────────────────────────────────────────────────────────┐
│              MERGE CONFIDENCE CLASSIFICATION            │
├───────────────────┬─────────────────────────────────────┤
│ HIGH CONFIDENCE   │ AUTO-MERGE permitted                 │
│                   │ - Cédula de identidad matches        │
│                   │ - Pasaporte number matches           │
│                   │ - Government-issued ID (any)         │
├───────────────────┼─────────────────────────────────────┤
│ MEDIUM CONFIDENCE │ SUGGEST + human-confirm required     │
│                   │ - fuzzyKey match (name + DOB)        │
│                   │ - FR face match (assistive only)     │
│                   │ - Phone or email match               │
├───────────────────┼─────────────────────────────────────┤
│ LOW CONFIDENCE    │ FLAG for senior review               │
│                   │ - Name-only fuzzyKey match           │
│                   │ - Single-source unverified match     │
└───────────────────┴─────────────────────────────────────┘
```

To illustrate why this matters: if "Carlos García" (Caracas, DOB 1985) and "Carlos García" (Medellín, DOB 1985) auto-merge on fuzzyKey alone, the missing-persons record for the Caracas Carlos now shows check-in events from Medellín. A family searching for the Caracas Carlos may be directed to the wrong hospital. The conservative policy — human-confirm for name+DOB matches — catches this before data is surfaced to consumers.

The public dedup proxy route (`/api/v1/dedup`, not yet built) must enforce this classification before returning merge suggestions to any consumer. The existing `src/lib/dedupeApi.ts` path (direct browser→Azure FastAPI) bypasses all of this logic and must be replaced.

---

## MVP (Today)

| # | Item | File / migration | Blocking |
|---|---|---|---|
| 1 | Merge PR #110 (`shouldIndexForFR` + `frDeletePerson` + `fr_consent` column + companion migration for `FR_DELETE` audit action) | `src/lib/frConsent.mjs`, `src/lib/fr.ts`, new migration | **P0 — no public deploy without this** |
| 2 | Add `LICENSE` file (MIT) | repo root | Before open-source claim |
| 3 | Add `partner.source === report.source` ownership guard in PATCH handler | `src/app/api/v1/reports/[id]/route.ts` | P1 |
| 4 | Fix LRU cache eviction in `apiAuth.mjs` (evict oldest 10%, not `cache.clear()`) | `src/lib/apiAuth.mjs` line 59 | P1 |
| 5 | Per-key rate limiting at the API route handler layer (`src/app/api/v1/reports/route.ts` or a shared `withPartnerAuth` wrapper — **not** `middleware.ts`) | `src/app/api/v1/reports/route.ts` | P1 |
| 6 | Add `/api/v1/dedup` server-side proxy route; deprecate `dedupeApi.ts` browser calls | `src/app/api/v1/dedup/route.ts` (new) | P1 |
| 7 | Block `feat/originalcat-api-hospitalizados` from ever merging | Branch protection rule + CODEOWNERS note | P0 |

---

## Increment

- Moderation queue (issue #80): `moderation_queue` table with state machine + per-field confidence scoring; replace `hidden` boolean with structured transitions; enforce cross-provider corroboration check before auto-publish
- `access_log` table + bulk-fetch detection at the API route handler layer
- `trust_tier` on `api_partners` + PATCH field-level scope enforcement per tier
- FR retention policy enforcement: scheduled job to call `frDeletePerson` for records past the retention window
- geoCell integration into fuzzyKey at ingest time
- `dedup-lib.mjs` ↔ `dedup.ts` parity test in CI
- False-positive rate analysis on historical dedup_key collisions
- Anchor-provider onboarding: identify first 1-2 humanitarian organizations to push live data; define the incentive structure (data reciprocity, visibility to diaspora, co-branding) **[RATIFY]** — the trust and PATCH containment model is moot without active providers

---

## North-Star

- Real-time threat dashboard: anomalous-access alerts surfaced to the ops team within minutes of detection
- Automated incident response: on key compromise detection, auto-revoke + auto-reverse within the affected window, with human confirmation gate before reversals are applied
- Subject data rights portal: persons (or their legal guardians) can submit deletion/correction requests that flow through a verified workflow with audit trail
- Multi-region active-active deployment with per-region data residency controls, so data about persons in Colombia does not leave Colombian jurisdiction
- Privacy impact assessment (PIA) published and updated on each schema change affecting PII fields

---

## Key Decisions

| Decision | Rationale |
|---|---|
| Hub stores match-signal, not raw embeddings | Limits blast radius of DB compromise; FR-API owns the biometric store; hub only needs the match result |
| FR is always assistive, never automated | Biometric false positives in a missing-persons context can cause life-safety harm; human review is mandatory at every merge |
| Append-only `audit_log` with DB-level revoke of UPDATE/DELETE | Ensures tamper evidence cannot be undone by application-level code, even compromised service_role sessions |
| `shouldIndexForFR` as the sole consent gate | Single authoritative function with unit tests; cannot be bypassed by calling `frIndexPerson` directly without passing the check first |
| Open-source (MIT) as an anti-seizure mechanism | A single codebase that can be forked and redeployed eliminates a single point of seizure; does not protect data, only the platform's continued operation |
| Conservative auto-merge (high-confidence keys only) | Given Venezuela's name-collision profile, auto-merging on fuzzyKey alone would produce unacceptable false-positive rates for a life-safety application |
| Per-key rate limiting at the API route layer, not middleware | `middleware.ts` runs before route handlers and has no access to `api_partners` or parsed keys; the enforcement point must be inside the handler or a shared wrapper |

---

## Risks & Blind Spots

| Risk | Severity | Mitigation |
|---|---|---|
| State actor bulk-harvests open GET endpoint today | **Critical** | Per-key rate limit + bulk-fetch detection at API route layer (not yet built) |
| `dedupeApi.ts` browser→FastAPI bypasses all hub auth | **High** | `/api/v1/dedup` proxy route (not yet built) |
| Any partner with `reports:write` scope can mutate any other partner's record | **High** | `partner.source === report.source` ownership guard in PATCH handler (not yet built) |
| LRU `cache.clear()` causes thundering herd on overflow | **Medium** | Fix eviction to oldest-10% |
| FR retention policy undefined — legal exposure | **High** | Legal sign-off required [RATIFY] |
| Missing LICENSE file — MIT claim not legally valid | **Medium** | Add LICENSE file before any open-source communication |
| `hidden` boolean has no audit trail — admin abuse undetectable | **Medium** | Moderation queue with structured state transitions (Increment) |
| fuzzyKey no geoCell — same-name persons in different cities collide | **High** | geoCell at ingest + human-confirm for name-only keys |
| Hosting jurisdiction not documented | **High** | Ratify region + legal-process response protocol [RATIFY] |
| Resolution-rate KPI gameable by self-reporting providers | **Medium** | Moderation queue must enforce cross-provider corroboration check; distinguish claimed vs. independently verified resolution |
| No anchor providers pushing live data — hub has no source of truth | **High** | Identify first 1-2 anchor orgs + incentive structure [RATIFY] |
| `audit_log.action` set (`CREATE\|UPDATE\|HIDE`) does not include an FR deletion value | **Medium** | PR #110 companion migration must add `FR_DELETE` or define an alternative logging path before merge |

---

## Good First Work

**Task: Add `partner.source === report.source` ownership guard in the PATCH handler**

File: `src/app/api/v1/reports/[id]/route.ts`

The write-scope check already exists and is enforced (`partner.scopes?.includes("write")` at line 162). The `authenticate()` call returns the partner object including `source`. The record probe resolves the physical table and reads the row — the row's `source` field is in `IMMUTABLE_FIELDS`, so it is always present and reliable.

The missing piece is a single ownership check after the row is resolved:

```typescript
if (partner.source !== resolvedRow.source) {
  return NextResponse.json(
    errorBody("No autorizado para modificar registros de otro socio.", requestId),
    { status: 403, headers: rid }
  );
}
```

This is a ~5-line change in a single file with no schema migration required. It closes the cross-provider mutation gap immediately and unblocks the trust-tier work in the Increment phase.

---

## Dependencies on Other Areas

| Area | Dependency |
|---|---|
| [01 — Canonical Contract](./01-canonical-contract.md) | Monorepo structure; `service_role` as sole DB write authority; RLS deny-all baseline |
| [02 — ACL Ingest](./02-acl-ingest.md) | `buildRow()` must call `shouldIndexForFR()` before invoking `frIndexPerson`; ingest pipeline owns the `fr_consent` field on the incoming payload; dedup merge policy enforced at the `/api/v1/dedup` proxy layer |
| [03 — Event Traceability](./03-event-traceability.md) | `fr_consent` and `fr_indexed` columns on `checkins` (Increment); `public_*` view exclusion list for PII fields |
| [04 — Permissions + Partner Auth](./04-permissions-partner-auth.md) | Partner `source` field from `authenticatePartner()`; `trust_tier` from `api_partners`; key revoke runbook |
| [06 — hazlohoy Consumer App](./06-hazlohoy-consumer-app.md) | Rate-limit middleware API (`rateLimit()` from `src/lib/rateLimit.ts`); access log schema; bulk-fetch detection |
| [07 — External Consumer API](./07-external-consumer-api.md) | `audit_log` as incident-response source of truth; threat alert schema |

---

## Resumen (ES)

El área 05 — Confianza y Seguridad es la capa transversal que protege a las personas vulnerables cuyos datos circulan por el sistema.

**Privacidad por defecto:** Los campos PII (`phone_private`, `email_private`, `fr_vector`) jamás aparecen en vistas públicas ni en respuestas de la API sin autenticación. Las fotos usan URLs firmadas con expiración (PR #94). El `audit_log` es de solo escritura y está restringido a `service_role`.

**Biometría / consentimiento FR (P0):** El PR #110 implementa `shouldIndexForFR()`, la única puerta de consentimiento antes de indexar un rostro. El hub almacena solo la señal de coincidencia, nunca el vector crudo. `frDeletePerson` permite borrar del índice externo cuando se revoca el consentimiento. La migración acompañante de PR #110 debe añadir `FR_DELETE` al conjunto de valores permitidos en `audit_log.action` (actualmente `CREATE | UPDATE | HIDE`). La ventana de retención requiere aprobación legal **[RATIFY]**.

**Cola de moderación (issue #80):** El puntaje de confianza = confianza del proveedor × confianza del evento × corroboración. Puntaje ≥ 0.85 → auto-publicación; 0.50–0.84 → revisión humana; < 0.50 → revisión senior. La puntuación de confianza del proveedor debe distinguir resoluciones auto-reportadas de resoluciones corroboradas de forma independiente, para que el KPI de tasa de resolución no sea manipulable.

**Modelo de amenazas:** vigilancia estatal, redes de tráfico de personas, y proveedores comprometidos. El código abierto (MIT) actúa como resiliencia ante incautaciones. La jurisdicción de hospedaje requiere ratificación **[RATIFY]**. La estrategia de proveedores ancla (primeras 1-2 organizaciones) también requiere ratificación **[RATIFY]**.

**Brechas críticas hoy:** (1) GET /v1/reports sin límite por clave — cosecha masiva posible; (2) `dedupeApi.ts` llama directamente al FastAPI desde el navegador, sin pasar por auth del hub; (3) verificación de escritura por `reports:write` existe, pero falta la guarda de propiedad `partner.source === report.source` — cualquier socio puede modificar registros ajenos; (4) cache LRU vacía completo al desbordarse, causando efecto manada. El límite de velocidad por clave debe implementarse en la capa de los route handlers de la API, no en `middleware.ts`.

**Tarea de inicio recomendada:** Añadir la guarda `partner.source === report.source` en el handler PATCH (`src/app/api/v1/reports/[id]/route.ts`) — ~5 líneas, sin migración, cierra la brecha de mutación cruzada inmediatamente.
