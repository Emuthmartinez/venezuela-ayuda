# Area 07 — External Consumer API

```markdown
# Area 07 — External Consumer API

**Path:** `apps/hub/src/app/api/v1/`
**Status:** MVP live. Three gaps must close before partner-facing promotion: per-key rate limiting on write path, authenticated dedup proxy, desaparecidos ACL wrap.

---

## Purpose and scope

Area 07 is the versioned HTTP surface that every consumer — hazlohoy, NGO partners, government agencies — talks to. It is the only sanctioned path in or out of the platform. No consumer ever touches a physical table, a Supabase REST endpoint directly, or an internal package from `apps/hub/src/`. If a capability a consumer needs does not exist here, it is added here, not as an internal shortcut.

This area owns:

- **API versioning** — the `/api/v1/` prefix and the policy for introducing `/api/v2/`
- **OpenAPI contract** — `public/openapi.yaml` + the Scalar docs UI at `/docs`
- **Per-key rate limiting** — writing and reading are both subject to partner-scoped limits, not just IP limits
- **The authenticated dedup proxy** — `GET /api/v1/dedup` forwards to the FastAPI dedup service server-side; the browser never touches the FastAPI endpoint directly
- **Named humanitarian endpoints** — `GET /api/v1/desaparecidos` wrapping `src/lib/data.ts` with source stamping and provenance; `GET /api/v1/hospitalizados` (read-only, from `public_hospitalizados` view only, blocked on issue #75)
- **The Azure proxy exclusion** — `feat/originalcat-api-hospitalizados` must never merge; its 7 catch-all routes bypass all hub auth, ACL, and audit

This area does **not** own the ingest validation logic (`buildRow` — that is Area 02), the permission model (`checkPartnerKey` — that is Area 04), or the database schema (Area 03). It consumes those as stable contracts.

---

## Where it lives

```
apps/hub/src/app/api/v1/
├── reports/
│   ├── route.ts             # POST (ingest) + GET (collection read) — live
│   └── [id]/
│       ├── route.ts         # GET single + PATCH — live
│       └── history/
│           └── route.ts     # GET audit trail projection — live
├── dedup/
│   └── route.ts             # GET ?q={name} — NEW: authenticated proxy to FastAPI
└── desaparecidos/
    └── route.ts             # GET — NEW: ACL-wrapped named humanitarian endpoint
```

Supporting files (not in this folder but owned by this area):

- `public/openapi.yaml` — machine-readable contract, currently covers the `reports` resource; needs extension for `dedup` and `desaparecidos`
- `apps/hub/src/middleware.ts` — per-key rate limiting (to be added; today rate limiting in `src/lib/rateLimit.ts` is IP-scoped on GET, source-scoped on POST)

---

## Contract this area exposes to other areas

```
Base URL: https://hub.venezuela-ayuda.org/api/v1/

All write routes require:  Authorization: Bearer {partner_key}
All read routes:           open (no key required) except /dedup
```

> **Scope naming migration note:** the live code (`src/app/api/v1/reports/route.ts` line 138) checks `partner.scopes?.includes("write")` — the live scope values are bare strings (`write`, `read`). The target names in the table below (`reports:write`, `reports:read`, `dedup:read`) are the TO-BE state from the canonical spec section 7.2. Migrating to the namespaced form requires a data migration on `api_partners.scopes[]` when `packages/permissions/` lands. No consumer or `partner_api_keys` row currently stores the namespaced form.

| Method | Path                    | Scope required   | Status       |
|--------|-------------------------|------------------|--------------|
| POST   | /reports                | reports:write    | live         |
| GET    | /reports                | —                | live (see note below) |
| GET    | /reports/{id}           | —                | live         |
| PATCH  | /reports/{id}           | reports:write    | live         |
| GET    | /reports/{id}/history   | —                | live         |
| GET    | /dedup?q={name}         | dedup:read       | missing      |
| GET    | /desaparecidos          | —                | missing      |
| GET    | /partners               | admin:manage     | future       |

> **`GET /reports` open-read note:** **Current state**: open (no key required), consistent with ADR-0001's open-read mandate. The canonical spec section 8 lists `reports:read` as required for `GET /reports` — this is a conflict in the spec. **[RATIFY]** Maintainers must decide: recommend keeping open reads per ADR-0001 and correcting the canonical spec section 8 to reflect this. Do not gate this endpoint without a new ADR; do not change the implementation based on the spec alone until the conflict is resolved.

The only data surface exposed to read endpoints is the `public_*` view stack. No route may `SELECT` from a physical table (`checkins`, `desaparecidos`, `hospitalizados`, `colectas`) directly. This is enforced by Postgres RLS (anon/authenticated roles have no grants on base tables) and must be maintained in every new route.

---

## MVP (today) — what exists

### Reports resource (live, solid)

`src/app/api/v1/reports/route.ts` is the core ingest + read endpoint. Key behaviors:

- **POST** authenticates via `authenticatePartner` from `src/lib/partnerAuth.ts`, which calls `checkPartnerKey` (the in-process LRU in `src/lib/apiAuth.mjs`) backed by the `api_partners` table (migration `0015_api_partners.sql`). Batch limit is `MAX_BATCH = 200` records, `MAX_BODY_BYTES = 512 KB`. Each record passes through `buildRow` from `src/lib/ingest.mjs` — this is the inbound ACL boundary (Area 02). Writes call the `ingest_reports` RPC (`service_role`) which is atomic: upsert + `audit_log` entry in a single transaction. Partial-success semantics: 503 only if all writes fail; per-row results are returned as `{external_id, status, report_id, error?}`.
- **GET** reads from `public_*` views only, via `resolveType` + `VIEW_COLUMNS` whitelist from `src/lib/reports.mjs`. Keyset cursor pagination via `since` (`created_at|id`). Rate-limited at 120 req/min per IP via `rateLimit` (`src/lib/rateLimit.ts`), which is Postgres-primary (migration `0022_rate_limit.sql`) with in-memory fallback.
- **PATCH** (`src/app/api/v1/reports/[id]/route.ts`) applies strict validation via `buildPatch` in `src/lib/patch.mjs` — rejects invalid values (400) rather than clamping. Immutable fields: `id`, `source`, `external_id`. Calls `patch_report` RPC atomically.
- **History** (`src/app/api/v1/reports/[id]/history/route.ts`) reads `audit_log` projected through the `audit.mjs` whitelist; `FORBIDDEN_FIELDS` (phone_private, contact, manage_token, risk_answers, ip, user_agent) are never included.

The OpenAPI spec at `public/openapi.yaml` covers this resource. The Scalar docs UI at `/docs` renders it.

### Authentication header note

The current live API uses `x-api-key` as the header (per `public/openapi.yaml` and `src/lib/partnerAuth.ts`). The target architecture uses `Authorization: Bearer`. This discrepancy is the first thing a new partner sees when integrating — it must be resolved before any public partner promotion. **[RATIFY]** Recommended default: accept both headers during a 60-day transition window; log deprecation warnings for `x-api-key`; update `public/openapi.yaml` to show `Authorization: Bearer` as primary before distributing integration docs.

---

## Increment 1 — close the security gaps (MVP increment 3 from the spec)

### 1a. Fix dedupeApi.ts: add `GET /api/v1/dedup`

**Current state:** `src/lib/dedupeApi.ts` calls the FastAPI dedup service directly from the browser via `NEXT_PUBLIC_DEDUPE_API_URL` (defaulting to `https://venezuela-terremoto-c4gafbfpc0dadpcj.eastus-01.azurewebsites.net`). The comment at line 13 confirms: "All calls go straight from the browser to NEXT_PUBLIC_DEDUPE_API_URL." This exposes the FastAPI endpoint URL to every browser user, bypasses hub auth entirely, and produces no audit trail.

**Target:** a server-side proxy route at `apps/hub/src/app/api/v1/dedup/route.ts`:

```typescript
// GET /api/v1/dedup?q={name}&dataset={slug}
// Scope required: dedup:read (checked via checkPartnerKey)
// Forwards to DEDUPE_API_URL (server-side env var, not NEXT_PUBLIC_)
// Returns: ListGroupsResponse from the FastAPI service
// Rate limit: per partner key, 60 req/min
// Audit: logs each dedup query with partner source + query term to audit_log
```

`dedupeApi.ts` is updated to call `/api/v1/dedup` instead of the FastAPI URL directly. `NEXT_PUBLIC_DEDUPE_API_URL` becomes a server-only env var (`DEDUPE_API_URL`), not exposed to the browser.

**Why this is a life-safety issue, not just a hygiene issue:** dedup results contain cross-referenced missing-persons data including hospital matches and patient conditions. Unauthenticated access to the FastAPI endpoint allows bulk harvesting of person-movement data without audit. See the threat model section below.

### 1b. Wrap desaparecidos: add `GET /api/v1/desaparecidos`

**Current state:** `src/lib/data.ts` pulls an external "desaparecidos" API at SSR time with no auth proxy, no source stamping, no integrity check, and no audit log entry. The codebase notes that this API was previously compromised. The data flows into the UI without passing through `buildRow` or any ACL adapter.

**Target:** `apps/hub/src/app/api/v1/desaparecidos/route.ts`:

```typescript
// GET /api/v1/desaparecidos?since=&limit=
// No key required (same open-read policy as /reports GET)
// Data source: public_desaparecidos view (Supabase) — not the raw external API directly
// Provenance: every row carries source='desaparecidos-api' stamped at ingest time
// If the external API is the only source, wrap its pull in buildRow-equivalent:
//   source = 'desaparecidos-api', ingested_at = server time, no client-supplied fields trusted
```

The key change is that desaparecidos data must pass through `buildRow` (or the `packages/acl/adapters/desaparecido.ts` adapter) at ingest time before being persisted and served. The raw SSR pull in `data.ts` is retired as the production read path for this data.

**[RATIFY]** The external desaparecidos API provider must be re-verified by maintainers before ingesting at any scale. Recommended default: treat as untrusted third party (provider-trust tier = low) until re-verification is complete; require human review of ingested batches. This is a maintainer call, not an architecture call.

### 1c. Hospitalizados read endpoint — blocked, not to be unblocked via Azure proxy

The Azure branch `feat/originalcat-api-hospitalizados` **must never merge**. Its 7 catch-all proxy routes (`/api/hospitalizados/*`) forward requests directly to an external Azure endpoint with no auth check, no ACL layer, no audit trail. This is architecturally incompatible with the hub's provenance and security model — no incremental fix makes it safe to merge.

The correct path for a hospitalizados read endpoint:

```typescript
// GET /api/v1/hospitalizados (future — blocked on issue #75 resolution)
// Reads from public_hospitalizados view only
// No raw proxy to external systems; all data enters via ingest_reports RPC
// Source stamp: every row ingested with partner source from api_partners.source
```

This endpoint is blocked on the contested hospital hub data model (issue #75, P0, UNRESOLVED). It must not ship until that architectural decision lands and a proper ingest path exists.

---

## Increment 2 — per-key rate limiting

**Current gap:** the existing rate limiter (`src/lib/rateLimit.ts`, migration `0022`) applies 120 req/min per IP on GET and 120 req/min per `source` (partner identity) on POST. There is no per-key ceiling on write volume independent of IP. A compromised partner key with multiple egress IPs can flood the ingest pipeline above the per-source limit.

**Target:** add a per-key rate limit in `apps/hub/src/middleware.ts` that applies before the route handler:

- Write routes: 1 000 records/hour per `key_hash` (configurable via env `PARTNER_WRITE_LIMIT_PER_HOUR`)
- Read routes: 600 req/min per `key_hash` for authenticated callers; existing IP limit for open reads
- The limit is enforced via the existing `rate_limit_hit` Postgres RPC so it is consistent across serverless instances

**[RATIFY]** Default thresholds above are suggested starting points. Recommended default: start conservative (1 000 writes/hour), monitor actual partner usage for 30 days, adjust before public promotion.

---

## Increment 3 — API versioning policy and OpenAPI completeness

**Versioning policy:** the `/api/v1/` prefix signals the stable contract. Breaking changes (new required fields, removed response fields, changed enum values) require a new version prefix (`/api/v2/`). Additive changes (new optional fields, new endpoints) are non-breaking and do not require a version bump. This policy must be documented in `public/openapi.yaml` and in `docs/architecture/decisions/api-versioning.md`.

**OpenAPI gaps to close in `public/openapi.yaml`:**

- `GET /api/v1/dedup` — missing entirely
- `GET /api/v1/desaparecidos` — missing entirely
- `Authorization: Bearer` — not yet the canonical auth scheme (currently `x-api-key`)
- Error field in partial-success batch POST response (`{external_id, status, report_id, error?}`) — `error` is undocumented

---

## North star

- **`GET /api/v1/partners`** (admin-only) — machine-accessible partner registry management (create key, revoke key, view scope). Requires `admin:manage` scope. Replaces the admin UI panel at `/admin/colaboradores` for programmatic key management.

- **`GET /api/v1/entities/{id}/timeline`** — longitudinal entity timeline (requires `entity_event_log` from Area 03). Returns the full event chain for a single entity across all providers. Bulk cross-entity timeline joins must be prohibited in the public API — this endpoint is strictly per-entity.

- **`GET /api/v1/collection-centers`** — new named endpoint for the `coleccion` entity type (maintainer decision, synthesis north-star). Requires `packages/acl/adapters/coleccion.ts` + `public_coleccion` view + audit trail. The existing `collection_centers` table (migration `0014`) is internal-only today; it has no `external_id` column, no partner ingest path, and `buildCenterRow` in `src/lib/internalWrite.mjs` handles it without external key support. The north-star adds full partner-ingest support (`external_id`, idempotent upsert, ACL-wrapped read). Contact fields are public; location data requires the same ACL wrapper as `public_reports`.

- **`DELETE /api/v1/persons/{id}/fr-vector`** — FR vector deletion endpoint for consent withdrawal. **[RATIFY]** The hub must store only a match-signal (not raw embeddings); the retention window requires legal sign-off before biometric capabilities are surfaced to external partners. This endpoint is a prerequisite for any GDPR compliance claim and must ship before FR consent PR #110 is considered closed from an API-surface perspective. Until this endpoint exists, the platform cannot honor a user's right to erasure for biometric data.

- **Resolution-rate metric integrity:** the `GET /api/v1/reports/{id}` response shape must distinguish `claimed_resolved` (partner self-reported) from `verified_resolved` (corroborated by a second independent provider or an admin verification action). The current response exposes only the current `status` field; a `resolution_confidence` field or a separate `status_history` array must be designed before resolution rate is used as a public north-star metric exposed through this API. A partner that submitted a report cannot be the sole verifier of its resolution — this makes the metric gameable and misleads donors, government agencies, and diaspora communities relying on the hub.

- **Webhooks / push delivery** — deferred (ADR-0001: "Webhooks salientes — por ahora los socios hacen polling de public_*"). Partners poll; push delivery is a north-star increment once partner adoption justifies the infrastructure.

- **OpenAPI 3.1 server-side validation** — currently the spec is documentation-only; `buildRow` is the actual runtime validator. Aligning them closes the gap where a valid OpenAPI request is rejected by `buildRow` or vice versa.

---

## Key decisions and rationale

### No privileged internal path for hazlohoy

hazlohoy authenticates as a registered partner with `source='hazlohoy'` and `VA_PARTNER_ID` (defined in `src/lib/canonical.mjs`, moving to `packages/canonical/index.mjs`). It calls the same routes as any NGO partner. If hazlohoy needs a capability, that capability is added to `/api/v1/` — not as a direct database import or internal package reference. This is Steering Decision 5 and is non-negotiable.

### Azure proxy branch is permanently closed

`feat/originalcat-api-hospitalizados` proposes 7 catch-all routes of the form `GET /api/hospitalizados/:path*` that forward all requests to an external Azure endpoint. This bypasses: partner key authentication, `buildRow` validation, `public_*` view PII filtering, `audit_log` write attribution, and rate limiting. The branch is incompatible with the platform's security model and must be closed with a documented rejection reason in the PR.

### desaparecidos source must be re-verified before scale-up

The external API was previously compromised. Continuing to ingest from it is a maintainer decision. The ACL wrap (source stamp + `buildRow` equivalent) is the minimum technical fix; the trust decision is human. **[RATIFY]** Recommended default: pause automated ingestion from the external desaparecidos API until a named maintainer or partner org confirms the source is trustworthy and the provider has been re-onboarded as a formal `api_partners` record.

### dedup proxy is a life-safety boundary

The FastAPI dedup service at `venezuela-terremoto-c4gafbfpc0dadpcj.eastus-01.azurewebsites.net` contains cross-referenced missing-persons data including hospital patient matches and patient conditions. Exposing this endpoint URL in browser code enables unauthenticated bulk harvesting of person-movement data. The proxy route must require `dedup:read` scope and must log every query with partner source and query term.

Auto-merge decisions from the dedup service must be treated conservatively: auto-merge is only acceptable for high-confidence keys (cédula exact match); all fuzzy-key matches must go to human confirmation in the dedup review console (`/deduplicar`). A wrong identity merge in a missing-persons context is a life-safety error — it can result in a person's case being closed while they are still missing.

### Open read API and bulk-harvest mitigation

`GET /api/v1/reports` is intentionally open (no key required), consistent with ADR-0001 and the maximum-reach mandate. However, the combination of open reads, keyset pagination, and no per-session audit creates a risk: a sophisticated actor can reconstruct a complete timeline of person movements by paging through the full collection over time. Required mitigations:

1. Per-IP rate limit (120 req/min, already live via `rateLimit.ts`)
2. Any future `GET /api/v1/entities/{id}/timeline` is per-entity only; cross-entity timeline joins are prohibited
3. Access logging for open reads must record client IP + user-agent + query parameters (currently `requestMeta` in `src/lib/partnerAuth.ts` does this for authenticated writes; it needs extension to open reads)
4. Bulk-fetch detection: if a single IP pages through more than a configurable threshold of pages for `missing_person` or `desaparecido` type in a rolling window, flag for human review

---

## Risks and blind spots this area must handle

### State-actor surveillance and trafficker threat model

Venezuela-ayuda data includes person locations, missing-persons reports, and hospital assignments. State actors and human traffickers are realistic adversaries for this platform. Mitigations in this area:

- `/api/v1/dedup` must require `dedup:read` scope — it must not be open like `GET /api/v1/reports`
- Bulk-fetch detection on open reads (see above)
- Hosting jurisdiction and legal-process posture must be documented **[RATIFY]** — recommended default: document publicly that the platform will not respond to legal process from jurisdictions without rule-of-law guarantees; open-source code as anti-seizure resilience (see also `docs/OPEN_SOURCE_FORKING.md`)

### Adoption / cold-start risk

The hub becomes a source of truth only when anchor providers push data through this API surface. **[RATIFY]** Before publicly promoting this API, name the first 1-2 partner organizations and their onboarding incentive (e.g., data visibility to diaspora networks, government matching, reciprocal data access). Without committed data providers, promoting the partner API is premature and misleads potential consumers about hub data coverage. The dedup/trust/timeline machinery in this area produces nothing if no partner pushes data; adoption is a prerequisite for the technical architecture to deliver value.

### Cross-provider PATCH and mutation-scope limits

`PATCH /api/v1/reports/{id}` validates that `source`, `external_id`, and `id` are immutable. However, any partner with `reports:write` scope can currently patch any report, not just records they originally ingested. A compromised or malicious partner can mutate another partner's data. Required additions:

- Partners can only PATCH records where `source = their own source` — enforced in the `patch_report` RPC (migration `0016_audit_log.sql`), not just in application code
- Provider-trust tiers: high-trust providers (verified NGO with MOU, government registry) can propose mutations to other providers' records; those proposals enter a pending review queue rather than a direct write
- Incident response: `revoked_at` in `api_partners` (migration `0015`) enables key revocation; a documented reversal procedure (replay `audit_log` to undo a compromised partner's mutations) must exist before any partner with write scope is onboarded externally

### apiAuth LRU overflow bug

`src/lib/apiAuth.mjs` uses `cache.clear()` when the LRU cap (10 000 entries) is reached. This drops all cached keys at once, causing a thundering-herd of Postgres re-queries on the next burst of requests. The fix is to evict the oldest 10% of entries (approximately 1 000) instead of clearing everything. Until fixed, a burst of unique partner keys can degrade auth latency for all partners simultaneously.

### Read-only CDN cache and stale data

`GET /api/v1/reports` sets `PUBLIC_CDN_CACHE` headers (from `src/lib/httpCache.ts`). Stale CDN responses can mask recently updated records for the duration of the cache TTL. In a crisis context, a person who has been found appearing as "still missing" for several minutes is a safety concern. **[RATIFY]** Recommended default: CDN TTL ≤ 30 seconds for `missing_person` and `desaparecido` types; longer TTL (≤ 5 minutes) is acceptable for `damaged_building` and `help_offer`.

---

## Dependencies on other areas

| Area | What this area consumes |
|------|-------------------------|
| **01 Canonical Contract** (`packages/canonical/`) | `VA_PARTNER_ID`, `VA_SOURCE`, `LIMITS.MAX_BATCH`, enum sets used in OpenAPI schema |
| **02 ACL + Ingest** (`packages/acl/`) | `buildRow(raw, source)` for all write routes; `buildPatch` for PATCH; `INGEST_TABLES` constant; `adapters/desaparecido.ts` and `adapters/coleccion.ts` for ACL wrap |
| **03 Event Traceability** (migrations + `audit_log`) | `audit_log` for history endpoint; future `entity_event_log` for timeline endpoint |
| **04 Permissions + Partner Auth** (`packages/permissions/`) | `checkPartnerKey`, `hasScope`, `authenticatePartner`, `requestMeta`; `api_partners` table for scope checks |
| **05 Trust & Safety** | Provider-trust tier for mutation-scope limits; incident response for key revocation and reversal |
| **06 hazlohoy Consumer App** | hazlohoy is the primary integration test of this API surface; any regression here breaks the citizen UI |

---

## Good-first-work pickup tasks

**Task A — named desaparecidos endpoint (no schema change, ~2 hours):**
Add `GET /api/v1/desaparecidos` in `apps/hub/src/app/api/v1/desaparecidos/route.ts`. Read from `public_desaparecidos` (Supabase) — not the external API. Return rows with `source='desaparecidos-api'` stamped at ingest. Add the endpoint to `public/openapi.yaml`. This establishes the contract and removes the raw external API pull from the SSR layer, satisfying the minimum safety requirement while leaving the ingest-path migration as a follow-on.

**Task B — authenticated dedup proxy (no schema change, ~4 hours):**
Create `apps/hub/src/app/api/v1/dedup/route.ts` as a server-side proxy. Move `NEXT_PUBLIC_DEDUPE_API_URL` to server-only `DEDUPE_API_URL`. Update `src/lib/dedupeApi.ts` to call `/api/v1/dedup` instead of the FastAPI URL. Wire `checkPartnerKey` with `dedup:read` scope. Log query term + partner source to `audit_log`. This is the prerequisite for dedup being a safely partner-accessible capability and closes the browser-to-FastAPI gap.

**Task C — apiAuth LRU overflow fix (no schema change, ~1 hour including tests):**
In `src/lib/apiAuth.mjs`, replace `cache.clear()` with an eviction loop that removes the 10% oldest entries by iterating the `Map` in insertion order. Add a unit test asserting that after inserting 10 001 entries, the cache contains exactly 9 000 entries and the oldest 10% are absent. This is the highest effort-to-impact ratio fix in the entire codebase.

---

## Resumen (ES)

El **Área 07 — API externa para consumidores** es la única superficie HTTP versionada a través de la cual hazlohoy y los socios externos (ONGs, gobierno) acceden a los datos del hub. Ningún consumidor toca tablas físicas, vistas de Supabase REST ni rutas internas directamente.

**Qué existe hoy (MVP vivo):**
- `POST /api/v1/reports` — ingesta autenticada por API key, validada por `buildRow`, atómica con `audit_log`
- `GET /api/v1/reports` — lectura abierta, solo vistas `public_*`, sin PII
- `PATCH /api/v1/reports/{id}` y `GET /api/v1/reports/{id}/history` — mutación auditada e historial proyectado sin PII
- OpenAPI 3.1 en `public/openapi.yaml` + UI Scalar en `/docs`

**Nota sobre nombres de scopes:** el código vivo usa strings sin prefijo (`write`, `read`). Los nombres con prefijo (`reports:write`, `reports:read`, `dedup:read`) son el estado objetivo que requiere una migración de datos en `api_partners.scopes[]` cuando llegue `packages/permissions/`.

**Tres brechas que deben cerrarse antes de la promoción a socios externos:**
1. `dedupeApi.ts` llama al servicio FastAPI directamente desde el navegador — requiere una ruta proxy autenticada en `/api/v1/dedup` con scope `dedup:read`
2. La lectura de desaparecidos es un pull crudo de una API externa previamente comprometida sin sello de fuente ni auditoría — requiere una ruta `/api/v1/desaparecidos` que lea de `public_desaparecidos` y envuelva la ingesta en el ACL adapter correspondiente
3. No hay límite de tasa por clave de partner en escritura — requiere middleware en `apps/hub/src/middleware.ts`

**Prohibición permanente:** la rama `feat/originalcat-api-hospitalizados` no puede fusionarse jamás. Sus 7 rutas catch-all omiten completamente autenticación, ACL y auditoría.

**Decisiones clave:** hazlohoy es un socio más (Decisión de Dirección 5); las fusiones automáticas de dedup solo se permiten con alta confianza (cédula exacta); la fuente de desaparecidos requiere re-verificación humana **[RATIFY]** antes de ingesta a escala; los endpoints de lectura abierta deben incluir detección de cosecha masiva de datos de personas; la métrica de tasa de resolución debe distinguir `claimed_resolved` de `verified_resolved` antes de usarse como norte público.

**Elementos del norte estrella (norte-norte):** `GET /api/v1/collection-centers` (tipo `coleccion`, decisión de mantenedores); `DELETE /api/v1/persons/{id}/fr-vector` (eliminación de datos biométricos, P0 antes de cualquier reclamación GDPR); integridad de la métrica de resolución **[RATIFY]**.
