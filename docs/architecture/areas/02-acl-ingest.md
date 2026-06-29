# Area 02 — ACL + Ingest

**Platform area:** ACL + Ingest
**Ownership packages:** `packages/acl/` · `apps/hub/src/app/api/v1/reports/`
**Depends on:** [Area 01 — Canonical Contract](./01-canonical-contract.md) · [Area 04 — Permissions + Partner Auth](./04-permissions-partner-auth.md) · [Area 03 — Event Traceability](./03-event-traceability.md)
**Consumed by:** [Area 06 — hazlohoy Consumer App](./06-hazlohoy-consumer-app.md) · [Area 07 — External Consumer API](./07-external-consumer-api.md)

---

## 1. Purpose and Scope

Area 02 is the **single write gate** for the platform. Every row that reaches the database — whether posted by an NGO, by hazlohoy, by an internal admin form, or in the future by a WhatsApp channel — must pass through this area. Nothing writes to the physical tables except through the ingest contract defined here.

The area has two halves:

| Half | Direction | What it does |
|---|---|---|
| **Inbound ACL** — `buildRow()` | External → canonical | Validates raw partner payloads, stamps provenance, clamps soft fields, routes to the correct physical table |
| **Outbound ACL** — `public_*` views | Canonical → consumers | Strips PII (phone, contact, biometric vectors) from every read path |

The ingest pipeline itself (`ingest_reports` RPC) is the atomic membrane: it upserts data and appends an `audit_log` entry in a single Postgres transaction per table, so a write never exists without its provenance record.

---

## 2. Where It Lives

```
packages/acl/                     ← inbound anti-corruption layer (target state)
  index.ts                        ← buildRow() dispatcher + "how to add a type" JSDoc
  adapters/
    missing_person.ts             ← wire type: missing_person / checkin (shared table: checkins)
    help_request.ts               ← wire type: help_request  → help_requests table
    help_offer.ts                 ← wire type: help_offer    → help_offers table
    damaged_building.ts           ← wire type: damaged_building → damaged_reports table
    collection_center.ts          ← north-star: new type adapter (coleccion)

apps/hub/src/app/api/v1/
  reports/
    route.ts                      ← POST ingest + GET read (today: src/app/api/v1/reports/route.ts)
    [id]/route.ts                 ← PATCH single-resource update
    [id]/history/route.ts         ← public audit trail

apps/hub/supabase/migrations/
  0015_api_partners.sql           ← partner registry + unique (source, external_id) indexes
  0016_audit_log.sql              ← audit_log table + ingest_reports / patch_report RPCs
  0018_internal_writes_centers_delete.sql  ← collection_centers in RPC allowlist; internal writes
```

**Today** `buildRow()` lives at `src/lib/ingest.mjs` in the single Next.js app. The MVP increment moves it to `packages/acl/index.ts` with per-type adapter files — no logic change, just physical relocation and a clean split.

**Note on type/table naming:** the live wire types in `ingest.mjs` use English identifiers (`missing_person`, `checkin`, `help_request`, `help_offer`, `damaged_building`) and the physical tables are `checkins`, `help_requests`, `help_offers`, `damaged_reports`. The canonical spec §3.1 introduces Spanish-named types (`desaparecido`, `hospitalizado`, etc.) as a future target state, but that renaming requires an explicit migration + switch-case transition. Until that migration ships, all adapter files and switch cases use the English wire-type names shown here.

---

## 3. The Contract This Area Exposes to Other Areas

```typescript
// packages/acl/index.ts
export function buildRow(
  raw: unknown,
  source: string
): { ok: true; table: string; row: Record<string, unknown> } | { ok: false; error: string }
// Returns { ok: false, error } (never throws) if:
//   - raw.external_id is absent or blank (REQUIRED — request is rejected)
//   - raw.type is unknown
//   - required type-specific fields are missing
//   - lat/lng are present but outside the Venezuela bounding box
//     AND the type requires coordinates (help_request → hard-error)
// Callers MUST check result.ok before using result.table / result.row.
// Stamps (non-overridable from body):
//   - source  ← from partner key, passed in by the route handler
//   - ingested_at ← server clock (set by RPC, not by buildRow)
//   - dedup_key ← fuzzyKey(name) from packages/canonical/dedup.mjs
// Clamps (soft fields, no rejection):
//   - lat/lng out of VE bounding box → null (bulk-push tolerance)
//   - text fields over LIMITS[field] → truncated
// Routes:
//   - contact (string) → phone_private (never in public_* views)
//   (there is no email_private column — only phone_private and contact)
```

`buildRow` is the only function external callers (the route handler, admin batch tools) invoke. The per-type adapters are internal to the package — callers should not import them directly.

```typescript
// The canonical row shape (for downstream consumers — Area 03 and the RPC)
interface CanonicalRow {
  table:          string          // target physical table
  source:         string          // non-spoofable, from api_partners
  external_id:    string          // REQUIRED — absent input is rejected, not defaulted
  dedup_key?:     string          // fuzzyKey of name (checkins, damaged_reports)
  phone_private?: string          // routed from contact (string field)
  // ...type-specific columns
}
```

---

## 4. How an Ingest Write Flows

```mermaid
sequenceDiagram
    participant C as Partner / hazlohoy
    participant R as route.ts<br/>(apps/hub/api/v1/reports)
    participant P as packages/permissions<br/>checkPartnerKey()
    participant A as packages/acl<br/>buildRow()
    participant RPC as ingest_reports<br/>(Supabase RPC, service_role)
    participant DB as Postgres
    participant AL as audit_log

    C->>R: POST /api/v1/reports<br/>x-api-key: {key}<br/>body: [{type, external_id, ...}, ...]
    R->>P: authenticatePartner(x-api-key header)
    P-->>R: Partner {source, scopes}
    R->>R: check hasScope(partner, "write")
    R->>R: check batch size ≤ 200 / body ≤ 512 KB
    loop for each record in batch
        R->>A: buildRow(raw, partner.source)
        A-->>R: { ok: true, table, row } | { ok: false, error }
    end
    R->>RPC: ingest_reports(rows[], partner_id, request_meta)
    RPC->>DB: UPSERT ON CONFLICT (source, external_id)
    RPC->>AL: INSERT audit_log (CREATE action, before=null, after=row)
    RPC-->>R: [{report_id, external_id, status}]
    R-->>C: 200 {results: [{external_id, status, report_id}]}
```

**Authentication note:** the ingest route reads the partner key from the `x-api-key` request header (see `route.ts` line 130: `req.headers.get("x-api-key")`). There is no Bearer token. The GET endpoint is explicitly open — no API key is required for reads (see route.ts comments lines 25–26).

The route uses `Promise.allSettled` grouped by target table, so a batch spanning multiple types gets partial-success semantics: rows that succeed return `status: "upserted"` even if other rows in the same batch fail. A `503` is returned only when every write fails.

**Note on spec vs. live atomicity:** the canonical spec §5 describes full-batch atomicity (the entire batch rolls back if any row fails). The live implementation uses per-table atomic RPC calls plus `Promise.allSettled` at the route layer, giving partial-success semantics. This document reflects the real behavior; the spec should be updated to match.

---

## 5. MVP State (Today)

The ingest subsystem already works. The delta between today and the target architecture is primarily **a refactor (file move + split) and a handful of security gap fixes**, not a rewrite.

### What exists in `src/lib/ingest.mjs` today

- `buildRow(report, source)` — returns `{ ok: true, table, row }` or `{ ok: false, error }` — it never throws
- Monolithic switch over 5 type cases: `missing_person`, `checkin`, `help_request`, `help_offer`, `damaged_building`
- `external_id` is **required**: line 55 returns `err("external_id requerido")` immediately if absent
- Source stamped from partner key (non-spoofable since 0015)
- `dedup_key` stamped via `fuzzyKey(name)` (from `scripts/dedup-lib.mjs`, currently duplicated to `src/lib/dedup.ts`)
- `coords()` clamps lat/lng to Venezuela bounding box (`lat ∈ [0, 16], lng ∈ [−74, −59]`) — silently nulls out-of-range rather than rejecting
- `help_request` is the one type that **hard-errors** on missing or invalid coordinates
- `clean()` strips control characters, collapses whitespace, slices to `LIMITS[field]`
- Contact field: flat `report.contact` string is routed to `phone_private` (a private column). There is no `email_private` column in any migration.

### What exists in `ingest_reports` RPC (migrations 0016–0018)

- Atomic per table: mutation + `audit_log` INSERT in one transaction per table call
- Upsert on `UNIQUE(source, external_id)` partial index on the 4 core tables
- Simple `INSERT` for `collection_centers` (no `external_id`, no upsert)
- Dynamic SQL via `quote_ident` / `%I` and `jsonb_populate_record` — no hardcoded column lists
- `EXECUTE` granted only to `service_role`, revoked from all public roles
- Allowed-tables whitelist hardcoded in `v_allowed` (migration 0018)

### What exists in `POST /api/v1/reports` route (`src/app/api/v1/reports/route.ts`)

- Partner authenticated via `x-api-key` header (not Bearer token)
- `MAX_BATCH = 200` records, `MAX_BODY_BYTES = 512 KB`
- Content-Type enforcement (415 on wrong type)
- Per-partner rate limiting via `rateLimit.ts` — Postgres-primary (`rate_limit_hit` RPC, migration 0022), in-memory fallback
- Intra-batch dedup by last-wins on `external_id` (if two rows share an `external_id` in one batch, the last wins silently)
- Returns `{results: [{external_id, status, report_id}]}` — `503` only if all writes fail

### Outbound ACL: `public_*` views

All read paths use these views exclusively. Fields permanently excluded:

- `phone_private`, `contact`
- `manage_token` (self-service resolution token on `checkins`)
- `risk_answers` (raw questionnaire JSONB on `damaged_reports`)
- `fr_vector` (facial recognition embedding)
- `fr_consent` (internal consent flag)
- `audit_log.old_data`, `audit_log.new_data` (PII-restricted, service_role only)

**Biometric data policy:** the hub stores a match-signal, not raw FR embeddings. `fr_vector` must never be written to or exposed in any public-facing path. **[RATIFY]** Retention window for any stored biometric signal and the deletion endpoint requirement need legal sign-off. Recommended default: 90-day retention window with a `DELETE /api/v1/persons/{id}/fr-signal` endpoint accessible by the data subject or their authorized representative.

---

## 6. MVP Increment — Refactor to `packages/acl/`

**No schema change. No logic change. Pure file move + split.**

| Today | After increment |
|---|---|
| `src/lib/ingest.mjs` — monolithic `buildRow()` with 5 inline cases | `packages/acl/index.ts` — dispatcher only |
| `case 'missing_person'` / `case 'checkin'` | `packages/acl/adapters/missing_person.ts` |
| `case 'help_request'` | `packages/acl/adapters/help_request.ts` |
| `case 'help_offer'` | `packages/acl/adapters/help_offer.ts` |
| `case 'damaged_building'` | `packages/acl/adapters/damaged_building.ts` |
| `scripts/dedup-lib.mjs` (source of truth for `fuzzyKey`) | `packages/canonical/dedup.mjs` (consolidated) |
| `src/lib/dedup.ts` (TS mirror, drift risk) | deleted; replaced by import from `packages/canonical/dedup.mjs` |

**How to add a new entity type (3-step process):**

1. Create `packages/acl/adapters/{newtype}.ts` implementing `buildTypeRow(raw: unknown): { ok: true; row: TypeRow } | { ok: false; error: string }`
2. Add a case to the `switch(raw.type)` dispatcher in `packages/acl/index.ts` calling the adapter
3. Add a migration: a physical table OR a `type`/`subtype` column extension + a `public_{newtype}` view that strips PII

No registry table. No code-generation step. The adapter file is the registration.

---

## 7. Validation Contract: Clamp vs. Reject

The ingest ACL makes a deliberate distinction between **clamp** (tolerate and continue) and **reject** (return `{ ok: false, error }`, 400 to caller):

| Situation | Behavior | Rationale |
|---|---|---|
| `external_id` absent or blank | Reject (400) | Required field; request is rejected immediately |
| lat/lng out of Venezuela bounding box (most types) | Clamp to `null` | Bulk pushes should not abort for one bad coordinate |
| lat/lng missing or invalid for `help_request` | Reject (400) | Aid requests without a location are unfulfillable |
| text field over `LIMITS[field]` | Truncate to limit | Preserve rest of batch |
| Unknown `type` value | Reject (400) | Cannot route to a table without knowing the type |
| Other required field missing | Reject (400) | Missing required fields are unrecoverable |
| `source` in body | Silently drop; re-stamp from key | Spoofing prevention |
| Unknown fields | Silently drop | Forward-compatibility tolerance |

**PATCH semantics are stricter:** `src/lib/patch.mjs` and `PATCH /api/v1/reports/[id]` **reject** invalid enums and coordinates with 400 (no clamping). `IMMUTABLE_FIELDS = [id, source, external_id]` — the original partner attribution is never mutable.

---

## 8. Provenance and Source Stamping

The `source` field on every physical row is the trust anchor of the platform. It must be **non-spoofable**:

```
Route handler receives: x-api-key: {partner_key}
  ↓
authenticatePartner(req.headers.get("x-api-key"))
  ↓ returns api_partners row
  ↓ api_partners.source ← this is the stamp
  ↓
buildRow(raw, partner.source)
  ↓ raw.source is IGNORED; partner.source is used
  ↓
ingest_reports RPC writes: source = partner.source (from function argument)
```

The body is untrusted. `source` flows from the key lookup, through `buildRow`'s argument, directly into the RPC call. A partner cannot write a row attributed to a different partner's `source`.

**Internal writes** (admin forms, server actions) use `VA_PARTNER_ID` / `VA_SOURCE = 'venezuela-ayuda.com'` from `packages/canonical/`, passing through the same RPCs (`ingest_reports` / `patch_report`). Every write — external or internal — produces an `audit_log` entry attributed to a specific partner ID.

---

## 9. Idempotency

Idempotency is enforced at the database layer via a `UNIQUE(source, external_id)` partial index on all four core tables. The `ingest_reports` RPC uses:

```sql
INSERT INTO {table} (...) VALUES (...)
ON CONFLICT (source, external_id)
DO UPDATE SET ...updated fields...
```

Implications:
- A partner re-posting the same `external_id` performs an update, not a duplicate insert
- A partner that omits `external_id` has their request **rejected** — `buildRow` returns `{ ok: false, error: "external_id requerido" }` and the row is never written
- `collection_centers` has no `external_id` column and uses simple `INSERT` — each submission is a new row with no upsert guarantee (see §14 for the gap this creates)
- Intra-batch dedup uses last-wins on `external_id` within a single POST body: if two records share an `external_id`, the last one wins silently

**Cross-partner dedup** (same person reported by different sources with different `external_id` values) is handled by the `dedup_key` (fuzzyKey of name) and the offline dedup cron (`scripts/ingest.mjs --dedup`, `.github/workflows/ingest.yml`). This is deliberately out of scope for the synchronous ingest path.

---

## 10. Batch Limits and Rate Limiting

**Batch limits (hard, enforced in route handler):**

- `MAX_BATCH = 200` records per request
- `MAX_BODY_BYTES = 512 KB` (Content-Length guard)
- Per-table atomic RPC call; cross-table batch uses `Promise.allSettled` for partial-success

**Rate limiting (per partner key):**

- POST: 120 requests/minute per partner `source`, enforced by `rateLimit.ts`
- Primary backend: `rate_limit_hit` Postgres RPC (migration 0022) — global across all serverless instances
- Fallback: in-memory fixed-window buckets per process (used only when DB is unavailable)
- GET: 120 requests/minute per IP (separate limit, no key required)

**Known gap: no per-key burst detection.** The current rate limiter counts requests per minute but does not detect bulk-fetch patterns (e.g., a compromised key iterating through all records in one minute-window via paginated GET). See §14 — Risks.

---

## 11. Entity-Event Entry Point

Each ingest call is the point at which **raw partner data becomes a canonical entity event**. The connection to Area 03 (Event Traceability):

**MVP (today):** every `ingest_reports` call appends a row to `audit_log` with `action='INSERT'` or `action='UPDATE'`, the full before/after JSONB snapshot, and the partner attribution. This is the event seed.

**North star:** when `entity_event_log` is built (Area 03), the ingest path will additionally emit a typed event:

```sql
INSERT INTO entity_event_log (
  entity_id,    -- the UUID from the physical table
  entity_type,  -- 'checkin' | 'help_request' | 'help_offer' | 'damaged_building' | 'collection_center'
  event_type,   -- 'ingested' | 'updated' | 'merged' | 'retracted'
  payload,      -- the CanonicalRow at write time
  actor,        -- partner.source
  stamped_at    -- server clock
)
```

The ingest path is the **only place** `entity_event_log` rows of type `'ingested'` are created. Merge and retraction events come from the dedup and moderation subsystems respectively.

The **longitudinal timeline example**: a person reported missing on day X by provider A → found in hospital 789 on day Y by provider B → needs supply XYZ → located in refugee camp 123. This is ONE canonical entity (`checkins` row, same `dedup_key`), with four `entity_event_log` events each carrying their own `actor` and `stamped_at`. The ingest path creates the first event and each subsequent update event.

**Resolution-rate note:** the hub's north-star metric is resolution rate. However, a partner can self-report a person as resolved and inflate this metric. The ingest path must distinguish **self-reported resolution** (partner updates their own record) from **independently corroborated resolution** (a second partner or a human reviewer confirms the outcome). Only corroborated resolutions count toward the headline metric.

---

## 12. Collection Centers — New Type Adapter

Collection centers (`centros de acopio`) are a **new top-level entity type** — maintainer decision. They differ from the four core report types in two ways:

1. No `external_id` today → no upsert idempotency (each submission creates a new row)
2. `contact` field is **public** (organizational contact, not a private individual) — unlike all other entity types

Target adapter: `packages/acl/adapters/collection_center.ts`

The adapter must:
- Validate required fields: `name`, `org`, `contact`, `city`, `country`
- Stamp `source` from partner key (same as all other types)
- NOT apply phone-routing (`contact → phone_private`) — for collection centers, `contact` is intentionally public
- Produce rows compatible with the existing `collection_centers` table (migration 0014)
- Route to the `public_collection_centers` view for reads (which already exposes `contact`)

**[RATIFY]** Decision needed: Should collection centers gain `external_id` + upsert idempotency to allow partners to sync a canonical list? Recommended default: **yes** — add `external_id` column to `collection_centers` in a new migration and switch from simple `INSERT` to `ON CONFLICT (source, external_id)` upsert. This closes the gap where a partner maintaining a canonical list of aid points cannot update existing entries without admin intervention.

The new collection center type adapter is a **north-star increment** — it does not exist yet and is not required for the MVP baseline.

---

## 13. Future Non-API Channels

The architecture must support ingest from channels beyond the REST API — owned WhatsApp number, Telegram webhook, SMS, CSV upload — without bypassing the ACL contract.

**The principle:** all channels converge on `buildRow()` before any data reaches the database.

```
WhatsApp/Telegram webhook
  └─ channel adapter (LLM extraction OR structured form)
       └─ buildRow(extracted_payload, source='whatsapp-intake')
            └─ ingest_reports RPC
                 └─ audit_log

CSV / batch upload (admin panel, batchIngest.mjs)
  └─ parseDump(text, format)  ← already exists at src/lib/batchIngest.mjs
       └─ buildRow(row, source)
            └─ ingest_reports RPC
```

PR #71 (`feat/originalcat-api-hospitalizados`) proposed WhatsApp/Telegram webhook intake for hospitalized patients with a separate staging table (`pending_intake`) and async pipeline. That PR **must not merge** in its current form — its 7 catch-all proxy routes bypass all hub auth, ACL, and audit. The pattern of non-API channel intake is valid; the implementation must route through `buildRow()` and `ingest_reports`.

**[RATIFY]** Decision needed: Which non-API channel should be built first? Recommended default: **owned WhatsApp number** (most common channel for Venezuelan diaspora and field workers), implemented as a Next.js API route that receives webhook POSTs from the WhatsApp Business API, extracts structured fields via a heuristic or LLM classifier, and calls `buildRow()` + `ingest_reports`. Source stamp: `whatsapp-intake` (a registered `api_partners` row with limited scopes).

---

## 14. Risks and Blind Spots This Area Must Handle

### R0 — Threat model: adversary landscape

This platform stores the locations, statuses, and movements of displaced and vulnerable people in a post-earthquake crisis. The adversary landscape includes:

- **State actors**: Venezuelan or foreign intelligence services tracking political activists, opposition figures, or displaced populations for surveillance or suppression. The public read API is the primary vector — open pagination lets a state actor reconstruct person-movement patterns.
- **Traffickers**: human traffickers using the platform to identify and locate vulnerable individuals (unaccompanied minors, isolated adults, people in transit). Bulk harvest of location + name + status data is the risk.
- **Malicious or compromised partner organizations**: a partner key that is stolen, sold, or operated by a bad actor. The cross-provider PATCH gap (R2 below) makes this especially dangerous — a compromised key can mutate records it did not create.
- **Hosting jurisdiction**: the hub's Supabase project jurisdiction determines the legal-process exposure (subpoenas, court orders, seizure). This must be documented and a hosting jurisdiction decision must be made. **[RATIFY]**
- **Open-source as seizure resilience**: publishing the hub as open-source means that even if the primary deployment is seized or taken down, the codebase and data export procedures are publicly available and can be redeployed by any partner organization. This is an intentional anti-seizure design choice, not merely a transparency preference.

### R1 — apiAuth.mjs LRU cache.clear()-on-overflow bug

`src/lib/apiAuth.mjs` uses a `Map` with `maxEntries = 10000`. On overflow it calls `cache.clear()` — dropping ALL cached key lookups simultaneously. Under a burst of unique partner keys this causes a thundering-herd of re-queries to Postgres.

**Fix:** evict the oldest 10% of entries instead of clearing the map. The `Map` maintains insertion order; iterate and `delete` the first `Math.ceil(size * 0.1)` entries.

```javascript
// Replace: if (cache.size >= maxEntries) cache.clear()
// With:
if (cache.size >= maxEntries) {
  const evictCount = Math.ceil(maxEntries * 0.1)
  let i = 0
  for (const key of cache.keys()) {
    cache.delete(key)
    if (++i >= evictCount) break
  }
}
```

This is an 8-line change in `src/lib/apiAuth.mjs`. It is the fastest-to-ship item in Area 04 but surfaces here because the overflow behavior degrades the ingest path directly.

### R2 — Cross-provider PATCH allows mutation of any partner's records

`PATCH /api/v1/reports/[id]` authenticates the requesting partner but does not verify that the `record_id` being patched was originally written by that partner (matching `source`). Any partner with `write` scope can mutate any record.

**Required fix:** the `patch_report` RPC (or the route handler) must check `WHERE source = p_source` before applying the update. If the record's `source` does not match the requesting partner's `source`, return 403.

**[RATIFY]** Decision needed: Should partner mutation scope be limited at the DB level (RPC enforces `WHERE source = p_source`) or at the route level? Recommended default: **enforce at RPC level** — the database is the authority and RPC-level enforcement cannot be bypassed by a route handler bug.

Additional controls needed:
- **Provider trust tiers**: a partner with higher trust can correct a lower-trust partner's data (maintainer approval required); default is same-source-only mutation
- **Incident response**: key revoke + bulk reversal process for a compromised partner (today there is no bulk-reversal tool)

### R3 — fuzzyKey false-positive rate: a life-safety risk

`fuzzyKey(name)` normalizes, strips stop words, sorts tokens, and prefixes with `mp:`. Two people with similar names (e.g., "José García" and "Jose Garcia") will share a `dedup_key` and be upserted onto the same row.

**No false-positive analysis has been done.** In a missing-persons context, a false positive (two different people merged as one record) can cause:
- A missing person's family to be told their relative has been found when they have not
- A person's location or status to be overwritten by another person's report

This is a **life-safety bug**. Required controls:
- **Conservative auto-merge**: `dedup_key` collision → suggest merge to human review, do not auto-merge unless an additional high-confidence signal confirms identity (e.g., matching cédula number, confirmed FR match, matching phone number)
- **Auto-merge only for high-confidence keys**: cédula (`external_id` matching across two partners for the same national ID), or FR match confirmed by a reviewer
- `dedup_key` should be used for grouping and surfacing candidates, not for automatic identity assertion

This review must happen **before any scale-up** of the ingest pipeline to new providers.

### R4 — Open read API enables bulk person-movement harvesting

`GET /api/v1/reports` is open (no authentication required) and supports keyset pagination. A caller can iterate through all records, combining timeline events across entities, to reconstruct person-movement patterns across Venezuela.

In a humanitarian crisis context, this data could be misused by state actors, traffickers, or malicious partners (see R0 threat model above).

**Required controls:**
- **Per-key rate limit on read paths** (currently only IP-based): a registered key should also have a per-key read limit
- **Bulk-fetch detection**: log access patterns per IP/key; alert when a single caller pages through more than N records per hour
- **[RATIFY]** Consider prohibiting cross-entity timeline joins in the public API (i.e., the public API does not expose a single endpoint that returns a person's full event history across all tables)

### R5 — dedupeApi.ts calls FastAPI directly from the browser

`src/lib/dedupeApi.ts` calls `NEXT_PUBLIC_DEDUPE_API_URL` (the Azure FastAPI dedup service) directly from the browser. This:
- Exposes the internal dedup service URL to anyone who opens DevTools
- Bypasses all hub-level auth, rate limiting, and audit logging on dedup operations
- Breaks the principle that all data operations go through the hub's API surface

**Fix (MVP increment 2):** add `GET /api/v1/dedup?q={name}` as an authenticated server-side proxy route. `dedupeApi.ts` calls this route with a partner key; the route forwards to FastAPI server-side. The FastAPI URL becomes a server-side secret (`DEDUPE_API_URL`, not `NEXT_PUBLIC_`).

### R6 — Biometric data: no retention or deletion policy

The `fr_vector` column (facial recognition embedding) is excluded from all public views. However:
- The hub must store only a **match-signal** (e.g., confirmed-match boolean + match confidence score), not raw FR embeddings
- There is currently no retention window for any stored biometric signal
- There is no deletion endpoint for data subjects to request removal of their biometric data

**[RATIFY]** Retention window and deletion endpoint for biometric match-signals require legal sign-off before any public deployment. Recommended defaults: 90-day retention with automated purge; `DELETE /api/v1/persons/{id}/fr-signal` accessible by the data subject or their authorized representative. The FR processing pipeline (frIndexPerson) must never store raw embeddings — only the match result.

### R7 — Adoption and cold-start: hub is only as good as its anchor data

The hub becomes a source of truth only when partner organizations push data to it. Without anchor providers, the platform has no data and no incentive for other partners to integrate.

**[RATIFY]** Identify the first 1–2 anchor partner organizations and document their onboarding incentive (e.g., access to the aggregated cross-partner view, visibility to diaspora donors, integration with hazlohoy's citizen-facing UI). The onboarding path for anchor providers must be documented before any public launch.

---

## 15. MVP Baseline Checklist

Before any public deployment, the following conditions must all be true:

- [ ] `buildRow()` in `packages/acl/` (or `src/lib/ingest.mjs`) correctly rejects missing `external_id`
- [ ] `POST /api/v1/reports` reads from `x-api-key` header (not Bearer)
- [ ] `GET /api/v1/reports` is correctly open (no auth required)
- [ ] `public_*` views exclude `phone_private`, `contact`, `fr_vector`, `fr_consent`, `manage_token`, `risk_answers`
- [ ] **PR #110 (fr_consent gate) must merge before any public deployment** — `frIndexPerson` must never be called without explicit user consent having been recorded in `fr_consent`
- [ ] apiAuth.mjs LRU overflow fix shipped (evict oldest 10%, not `cache.clear()`)
- [ ] `patch_report` RPC enforces `WHERE source = p_source` (or equivalent route-level guard)
- [ ] No raw FR embeddings stored anywhere in the pipeline
- [ ] LICENSE file (MIT) present in the repository root
- [ ] Anchor provider(s) identified and onboarding path documented **[RATIFY]**

---

## 16. MVP → Increment → North Star

### MVP baseline (today, zero schema changes)

- `buildRow()` exists and works at `src/lib/ingest.mjs`; returns `{ ok, ... }` envelope
- `POST /api/v1/reports` with `x-api-key` partner auth, 200-record batch, atomic-per-table RPC, audit trail
- 5 entity types dispatched to 4 physical tables; `external_id` required for all
- `public_*` views as PII firewall on all reads
- Dual-backend rate limiting (Postgres-primary, in-memory fallback)

### MVP increment 1: ACL package extraction (file move only)

- Move `buildRow()` → `packages/acl/index.ts`
- Extract each switch case → `packages/acl/adapters/{type}.ts` (using current English wire-type names)
- Consolidate `fuzzyKey` → `packages/canonical/dedup.mjs`, delete `src/lib/dedup.ts`
- Fix apiAuth.mjs LRU overflow (evict oldest 10%)

### MVP increment 2: Security gap fixes (no schema change)

- Add `GET /api/v1/dedup` proxy route; update `dedupeApi.ts` to call it; move `DEDUPE_API_URL` to server-only env
- Enforce `WHERE source = p_source` in `patch_report` RPC (partner can only patch own records)
- Add bulk-fetch detection logging to the read path

### North-star increments (named, not scheduled)

- **`collection_centers` adapter** (`packages/acl/adapters/collection_center.ts`) + `external_id` migration for idempotent upserts
- **`entity_event_log` emission** from `ingest_reports` RPC (Area 03 dependency)
- **WhatsApp channel adapter** routing through `buildRow()` + `ingest_reports`
- **Scheduled Edge Functions** for external API ingest (checkins, help requests CSV) through the same pipeline
- **Trust-weighted level-of-truth resolution**: `provider_trust × event_confidence × corroboration` → auto-publish high-confidence; escalate mixed/low-confidence to human review queue
- **Spanish wire-type renaming** (if adopted): migration + switch-case transition plan from English to Spanish type identifiers; adapters renamed to match

---

## 17. Key Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Switch vs. registry vs. plugin system | Keep `switch(type)`, one adapter file per type, no DB registry | Honors SD1 (start small); adapter-per-file gives clear ownership without premature abstraction |
| Clamp vs. reject for soft fields | Clamp (null) for most; reject for `help_request` coordinates and missing `external_id` | Bulk pushes must not abort over one bad geo value; `external_id` absence is always unrecoverable |
| Source stamping: body vs. key | Always from key (`api_partners.source`), body field silently dropped | Non-spoofable attribution is a trust foundation |
| Auth mechanism | `x-api-key` custom header (not Bearer token) | Matches the live implementation in route.ts |
| Idempotency mechanism | `UNIQUE(source, external_id)` partial index + `ON CONFLICT DO UPDATE` | Already exists in migrations 0015/0016; correct semantics without additional infrastructure |
| Batch atomicity | Per-table atomic RPC, `Promise.allSettled` across tables | Full-batch rollback is too strict (one bad row should not block 199 good ones); per-table atomicity preserves audit integrity |
| collection_centers external_id | **[RATIFY]** Add `external_id` and upsert — recommended | Without it, partners cannot sync canonical aid-point lists idempotently |
| Partner mutation scope | **[RATIFY]** `WHERE source = p_source` in RPC — recommended | A partner should not be able to overwrite another partner's attribution |
| Biometric storage | Match-signal only, no raw embeddings | Minimizes harm if DB is compromised; raw embeddings are not needed post-match |
| Open read API | Open (no key required) with IP rate limit | Maximizes data diffusion; bulk-harvest mitigation via detection logging and rate limits |

---

## 18. Dependencies on Other Areas

| Area | Dependency |
|---|---|
| **01 — Canonical Contract** | `fuzzyKey()` for `dedup_key` stamping; `LIMITS` for field truncation; all enum values (`CHECKIN_STATUS`, `HELP_CATEGORIES`, etc.) for validation; `VA_PARTNER_ID` / `VA_SOURCE` for internal write attribution |
| **03 — Event Traceability** | `ingest_reports` RPC feeds `audit_log` (MVP); will feed `entity_event_log` (north star). Area 02 defines *when* events are produced; Area 03 defines what the event ledger looks like |
| **04 — Permissions + Partner Auth** | `authenticatePartner()` must resolve before `buildRow()` is called; `Partner.source` is the source stamp input; `Partner.scopes` gates write access; `x-api-key` header lookup is the auth entry point |
| **07 — External Consumer API** | Area 07 is the HTTP surface that calls into Area 02. The route handler at `apps/hub/src/app/api/v1/reports/route.ts` is the glue between the HTTP contract and `buildRow()` |

---

## 19. Good First Work

**Pickup task A (immediate, no schema change):**

Extract the `help_request` case from `src/lib/ingest.mjs`'s `switch(type)` into `packages/acl/adapters/help_request.ts`. The adapter must export `buildHelpRequestRow(raw: unknown): { ok: true; row: HelpRequestRow } | { ok: false; error: string }` and the dispatcher in `packages/acl/index.ts` calls it via `case 'help_request': return buildHelpRequestRow(raw)`. Add a unit test that asserts:
- `buildRow({ type: 'help_request', external_id: 'r1', category: 'FOOD', description: 'need rice', latitude: 10.5, longitude: -66.9 }, 'test-source')` returns `{ ok: true, table: 'help_requests', row: { source: 'test-source', ... } }`
- `buildRow({ type: 'help_request', external_id: 'r2', category: 'FOOD', description: 'need rice' }, 'x')` returns `{ ok: false }` (missing coordinates)
- `buildRow({ type: 'help_request' }, 'x')` returns `{ ok: false }` (missing `external_id`)

This demonstrates the full adapter pattern (including the ok/error envelope) for the remaining types.

**Pickup task B (fast security win):**

Fix the apiAuth.mjs LRU overflow: replace `cache.clear()` with the 8-line eviction loop described in §14 (R1). The change is in `src/lib/apiAuth.mjs`. No tests need to change; add one test that asserts that after `maxEntries` distinct keys are inserted, the oldest entry has been evicted and the cache size stays at or below `maxEntries`.

---

## Resumen (ES)

Esta área define la **única puerta de escritura** de la plataforma. Todo dato que llega a la base de datos — de un socio NGO, de hazlohoy, de un formulario interno o (en el futuro) de WhatsApp — pasa primero por `buildRow()` en `packages/acl/`.

**`buildRow(report, source)`** es el límite anti-corrupción de entrada. Nunca lanza excepciones: devuelve `{ ok: true, table, row }` si el reporte es válido, o `{ ok: false, error }` si falla la validación. Los campos clave:
- `external_id` es **obligatorio** — la ausencia es rechazo inmediato, no un fallback
- `source` siempre se estampa desde la API key, nunca del body (anti-falsificación)
- El campo `contact` (string plano) se rutea a `phone_private` — no existe `email_private`
- La autenticación usa el header `x-api-key`, no Bearer token
- El endpoint GET es abierto (sin API key requerida)

Los tipos de wire actuales son en inglés (`missing_person`, `checkin`, `help_request`, `help_offer`, `damaged_building`) y las tablas físicas son `checkins`, `help_requests`, `help_offers`, `damaged_reports`. El renombramiento a nombres en español es un incremento futuro, no el estado actual.

La escritura es atómica por tabla mediante el RPC `ingest_reports` (Postgres): la fila y su entrada en `audit_log` se guardan en la misma transacción o no se guardan. El lote completo usa `Promise.allSettled` — semántica de éxito parcial, no rollback total del batch. Nota: la especificación canónica §5 describe atomicidad de batch completo; el comportamiento real es por tabla.

Las **vistas `public_*`** son el muro cortafuegos de PII en la salida: ningún campo privado (`phone_private`, `contact`, `fr_vector`, `fr_consent`) llega a ningún consumidor externo.

Los riesgos críticos de esta área son:
- **Modelo de amenaza** (R0): actores estatales, traficantes, socios comprometidos — el API de lectura abierta es el vector principal de vigilancia masiva
- El bug de `cache.clear()` en apiAuth.mjs — solución: evictar el 10% más antiguo (R1)
- La falta de restricción de PATCH por socio — **[RATIFY]** aplicar `WHERE source = p_source` en el RPC (R2)
- `fuzzyKey` sin análisis de falsos positivos — un merge erróneo de personas es un **error de seguridad vital** (R3)
- Las llamadas directas del navegador a la API FastAPI de dedup — solución: ruta proxy `/api/v1/dedup` (R5)
- Datos biométricos: hub almacena solo señal de match, no embeddings crudos; ventana de retención requiere aprobación legal — **[RATIFY]** (R6)

**P0 blocker pre-deploy:** PR #110 (gate `fr_consent`) debe mergear antes de cualquier despliegue público. `frIndexPerson` nunca debe llamarse sin consentimiento explícito del usuario registrado en `fr_consent`.
