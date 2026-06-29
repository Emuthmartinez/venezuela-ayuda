# Area 04 — Permissions + Partner Auth

**Status:** MVP baseline documented (June 2026). Covers the unified principal model — partner keys AND human RBAC in one coherent model.

---

## 1. Purpose and Scope

This area owns everything that answers the question "who are you and what are you allowed to do?" for every caller to the hub's API surface. It spans two principal types — machine partners (NGOs, government agencies, hazlohoy itself) and human operators (admins, volunteers, dedup reviewers) — and reconciles them into a single policy matrix.

Concretely, this area owns:

- **Partner key authentication** — hashing, issuance, revocation, and the in-process LRU cache that avoids a Postgres round-trip on every request
- **Scope enforcement** — checking that a partner's `scopes TEXT[]` column allows the operation being requested
- **RBAC for human users** — the four-table schema from PR #97 (`permissions`, `roles`, `role_permissions`, `user_roles`) and the `user_permissions(uid)` SQL function
- **Field-level redaction** — the `field_redactions` overlay from PR #103 that nulls sensitive columns for principals without sufficient privilege
- **Rate limiting** — the durable Postgres-backed limiter and its in-memory fallback
- **Provider-trust tiers** — the `active` / `revoked_at` columns and the mutation-scope limits that constrain what a cross-provider PATCH can touch

What this area does NOT own: the ingest pipeline itself (Area 02), the audit log that records who did what (Area 03), or the public-facing API routing (Area 07). Those areas call into this one; this area does not call into them.

---

## 2. Where It Lives

```
packages/permissions/                     # TARGET — does not exist yet; see §5 MVP increment
├── apiAuth.ts             # partner-key authenticator (LRU cache wrapper — see §7.1 for the overflow fix)
├── userPermissions.ts     # wrapper around user_permissions() SQL function
└── package.json

apps/hub/src/lib/                         # TODAY — real implementation lives here
├── apiAuth.mjs            # pure-JS partner-key auth, node:crypto only — testable with node --test
├── partnerAuth.ts         # wires apiAuth.mjs to Supabase; exposes authenticatePartner()
└── rateLimit.ts           # dual-backend rate limiter (Postgres primary, in-memory fallback)

apps/hub/supabase/migrations/
├── 0015_api_partners.sql                 # api_partners table + VA_PARTNER_ID seed + provenance defaults
├── 0016_audit_log.sql                    # service_role-only RPCs (write-path auth enforcement)
├── 0019_revoke_truncate_hardening.sql    # TRUNCATE revoked from all public roles
├── 0020_super_admin.sql                  # is_super_admin column on admin_emails (two-tier human admin)
├── 0022_rate_limit.sql                   # rate_limit table + rate_limit_hit RPC (durable, cross-instance)
├── {PR #97 migration}                    # NOT YET MERGED: permissions/roles/role_permissions/user_roles + user_permissions()
└── {PR #103 migration}                   # NOT YET MERGED: field_redactions table (additive on top of #97)
```

The target state moves `apiAuth.mjs` and `partnerAuth.ts` into `packages/permissions/apiAuth.ts` (converting to TypeScript with the same testable pure-function design), making all permission logic importable by both `apps/hub/` and future consumers without depending on Next.js internals.

---

## 3. Contract Exposed to Other Areas

```typescript
// packages/permissions/apiAuth.ts (target)

/** Authenticate a raw API key. Returns null for unknown/revoked/inactive keys. Throws on DB error (fail-closed). */
export async function checkPartnerKey(apiKey: string | null): Promise<Partner | null>;

/** Return true if the partner's scopes array includes the requested scope string. */
export function hasScope(partner: Partner, scope: string): boolean;

export type Partner = {
  partnerId: string;   // api_partners.id
  source:    string;   // api_partners.source — stamped on every ingested row, non-spoofable
  scopes:    string[]; // e.g. ['reports:write', 'reports:read', 'dedup:read']
};

// packages/permissions/userPermissions.ts (target)
/** Returns all permission names for a human user via their assigned roles. Wraps user_permissions() SQL function. */
export async function getUserPermissions(userId: string): Promise<string[]>;
```

SQL function (PR #97, additive migration):
```sql
CREATE OR REPLACE FUNCTION user_permissions(uid uuid)
  RETURNS SETOF TEXT LANGUAGE sql STABLE AS $$
    SELECT p.name
    FROM permissions p
    JOIN role_permissions rp ON rp.permission_id = p.id
    JOIN user_roles ur ON ur.role_id = rp.role_id
    WHERE ur.user_id = uid;
  $$;
```

Other areas depend on this contract as follows:

| Caller area | What it calls | Why |
|---|---|---|
| Area 02 (ACL + Ingest) | `checkPartnerKey()`, `hasScope(partner, 'reports:write')` | Gate every `POST /api/v1/reports` |
| Area 07 (External Consumer API) | `checkPartnerKey()`, `hasScope()`, `rateLimit()` | All API routes require auth + scope + rate check. **Note:** the `/api/v1/dedup` proxy route does not yet exist — `dedupeApi.ts` currently calls the FastAPI dedup endpoint directly from the browser, bypassing auth entirely. When this proxy route is added (Area 07 work), it must call `checkPartnerKey()` + `hasScope(partner, 'dedup:read')` before forwarding to FastAPI. See §7.8. |
| Area 05 (Trust & Safety — future) | `getUserPermissions()` | Human reviewers need `moderate:write` permission check |
| Area 06 (hazlohoy Consumer App) | Indirect — calls `/api/v1/*`; hub enforces auth transparently | hazlohoy is just another partner |

---

## 4. The Unified Principal Model

There are exactly two kinds of caller. They differ in how they authenticate but are governed by the same underlying policy matrix.

### 4.1 Machine principals — partners

Every machine caller (hazlohoy, NGO integrations, government data feeds) is a row in `api_partners` (`supabase/migrations/0015_api_partners.sql`):

```sql
api_partners (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT NOT NULL,
  source      TEXT NOT NULL UNIQUE,   -- stamped server-side on every row this partner ingests
  key_hash    TEXT UNIQUE,            -- sha256 hex of the bearer token; plaintext NEVER stored
  key_prefix  TEXT,                   -- first 12 chars, shown in admin UI without exposing the key
  scopes      TEXT[] NOT NULL DEFAULT '{write}',
  contact     TEXT,
  active      BOOLEAN NOT NULL DEFAULT true,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  revoked_at  TIMESTAMPTZ
)
```

The `VA_PARTNER_ID` seed (`11111111-1111-4111-8111-111111111111`) is the hub's own fixed partner identity. It is defined once in `0015_api_partners.sql` and re-exported from `packages/canonical/index.mjs` (as `VA_PARTNER_ID`). These two definitions must always agree — update neither without updating the other.

Authentication flow per request:
1. Extract `x-api-key: {key}` request header (used by `src/app/api/v1/reports/route.ts` line 130 and all routes in `src/app/api/v1/`)
2. `hashKey(raw)` → sha256 hex (`src/lib/apiAuth.mjs`, exported as `hashKey`)
3. LRU cache lookup: 60s TTL for hits, 5s for misses, 10,000-entry cap
4. On cache miss: query `api_partners WHERE key_hash = $hash AND active = true AND revoked_at IS NULL`, returning the partner row (`id`, `source`, `scopes`)
5. DB error → throw (fail-closed; as `apiAuth.mjs` lines 32–33 note: "si lanza (error de DB), el error se propaga y NO se cachea")
6. Revocation propagates within ≤ 60s (acceptable for emergency coordination)

### 4.2 Human principals — RBAC (PR #97)

Human operators authenticate via Supabase Auth `signInWithPassword`. Their email is checked against `admin_emails` (`0006_admin_and_moderation.sql`). The `is_super_admin` boolean (`0020_super_admin.sql`) gates two-tier privilege: regular admin = moderation actions; super-admin = key management + batch ingest + admin CRUD.

PR #97 (not yet merged; fix the typo in the migration SQL before merging) adds a proper four-table RBAC structure on top of the existing `admin_emails` two-tier model:

```sql
permissions      (id UUID, name TEXT UNIQUE, description TEXT)
roles            (id UUID, name TEXT UNIQUE, description TEXT)
role_permissions (role_id UUID REFERENCES roles, permission_id UUID REFERENCES permissions)
user_roles       (user_id UUID REFERENCES auth.users, role_id UUID REFERENCES roles)
```

PR #96 proposes a flat permission string directly on the users table. It is **incompatible** with PR #97's schema and does not support role composition or partner scope checking. **Close PR #96 without merging.** All functionality proposed in #96 is a strict subset of what #97 + #103 deliver together.

### 4.3 Field-level redaction (PR #103)

PR #103 adds a `field_redactions` table as an additive migration on top of PR #97's tables:

```sql
field_redactions (
  role        TEXT NOT NULL,   -- matches roles.name
  table_name  TEXT NOT NULL,
  field_name  TEXT NOT NULL,
  PRIMARY KEY (role, table_name, field_name)
)
```

Enforcement is at the view layer: fields listed in `field_redactions` for the caller's role are nulled before the row is returned. Partners without `admin:manage` scope are treated as the `volunteer` role for redaction purposes. This is additive — no existing columns are removed or modified.

### 4.4 Extended policy matrix

The canonical spec defines five principal rows (hazlohoy, NGO partner, Admin user, Volunteer user, anon). The table below adds two codebase-specific principals — dedup reviewer and super-admin — as documented extensions. The `moderate:write` column does not appear in the canonical spec's matrix; the recommended default is shown here but **[RATIFY]** is needed before this scope is issued to any principal.

| Principal | reports:write | reports:read | dedup:read | admin:manage | moderate:write |
|---|---|---|---|---|---|
| hazlohoy (VA_PARTNER_ID) | yes | yes | yes | no | no |
| NGO / gov partner | yes | own `source` only | yes | no | no |
| Admin user (role = admin) | yes | yes | yes | yes | no |
| Volunteer user (role = volunteer) | no | `public_*` views only | no | no | no |
| anon / unauthenticated | no | no | no | no | no |
| Super-admin (`is_super_admin = true`) ¹ | yes | yes | yes | yes | yes |
| Dedup reviewer (`reviewer_emails` table) ¹ | no | dedup groups only | yes | no | no |

¹ Extensions beyond the canonical spec's five rows, specific to this codebase.

A human user and a partner key are the same kind of principal from the audit log's perspective. The `changed_by` column of `audit_log` stores either a partner `source` string or a user UUID — the schema does not distinguish them, and downstream consumers should not need to.

---

## 5. MVP (Today) → Increment → North Star

### MVP today — what exists

- `src/lib/apiAuth.mjs` — partner-key authenticator with LRU cache. **Bug present: line 59 calls `cache.clear()` on overflow.** See §7.1 for the exact fix and its impact.
- `src/lib/partnerAuth.ts` — wires `apiAuth.mjs` to Supabase; exports `authenticatePartner(apiKey: string | null)` and `requestMeta(req, requestId)` for forensic audit context.
- `src/lib/rateLimit.ts` — dual-backend limiter: `rate_limit_hit` Postgres RPC (migration `0022_rate_limit.sql`) as primary; in-memory fixed-window buckets as fallback on DB failure. GET: 120 req/min by IP. POST: 120 req/min by partner source.
- `supabase/migrations/0015_api_partners.sql` — `api_partners` table, `VA_PARTNER_ID` seed row, `(source, external_id)` unique indexes on all four entity tables, provenance defaults.
- `supabase/migrations/0020_super_admin.sql` — `is_super_admin` boolean on `admin_emails`.
- Admin panel at `/admin/colaboradores` — create/revoke partner keys, visible to super-admins only.

Not yet merged (required for MVP baseline):
- **PR #97** — four-table RBAC + `user_permissions()` SQL function. Fix the typo in the migration before merging.
- **PR #103** — `field_redactions` additive migration. Merge after #97.
- **PR #110** — FR consent. **P0 blocker** — `frIndexPerson` must not be called without `fr_consent = true`. This area does not own the FR integration but both the partner key issuance milestone and any public deployment are gated on PR #110 being merged first. See §7.7.

### MVP increment (first two sprints after baseline)

1. **Fix the `cache.clear()` overflow bug** (8 lines — see §8, Task A).
2. **Merge PR #97** (fix typo first) then **merge PR #103** (additive on top).
3. **Close PR #96** with a documented reason.
4. **Extract to `packages/permissions/`** — move `apiAuth.mjs` → `packages/permissions/apiAuth.ts` (TypeScript conversion, zero logic change) and add `packages/permissions/userPermissions.ts`. Update `partnerAuth.ts` imports.
5. **Uniform rate limiting** — apply `rateLimit()` to all `/api/v1/` routes in `apps/hub/src/middleware.ts` keyed on partner `source` for authenticated routes and IP for reads. Today the limit exists but is not applied uniformly.
6. **Document partner key issuance authority** — name the human approver(s) for new `api_partners` rows. **[RATIFY]** Recommended default: at least one named maintainer (not a volunteer or automation script) must approve each new partner registration before a key is issued.

### North-star increments

- **Provider-trust tiers** — add `trust_tier TEXT CHECK (trust_tier IN ('verified', 'provisional', 'suspended'))` to `api_partners`. The `patch_report` RPC gains a `mutation_scope_limit` check: a `provisional` partner cannot mutate rows authored by a different source, and cannot modify `dedup_key` or provenance fields. This closes the cross-provider mutation risk described in §7.2. The trust-tier model is also the enforcement point for the resolution-rate north-star: only corroborated resolution events — confirmed by a second `verified` partner or a human reviewer with `moderate:write` — count as independently verified resolutions. A single partner self-reporting resolution of their own records must be distinguished in the audit log from a cross-provider or human-confirmed event, otherwise the resolution-rate metric is gameable.
- **Incident response tooling** — a `revoke_partner(partner_id TEXT, reason TEXT)` RPC that atomically sets `revoked_at`, writes a `security_event` entry to `audit_log`, and identifies all mutations made by the partner since a given timestamp for potential reversal.
- **`issued_by` / `approved_at` columns on `api_partners`** — lightweight traceability of who authorized each partner key. **[RATIFY]** Recommended default: add these columns in the same migration as PR #97.
- **Scope vocabulary expansion** — when collection centers ship (Area 02 north-star), add `centers:write`. When the external API adds new entity types, add `{type}:read` scopes. No change to the auth mechanism.
- **OpenAPI security scheme** — keep `public/openapi.yaml` accurate as new routes are added. The spec already documents the `x-api-key` header scheme; the work is to extend it for each new route rather than add a new scheme.

---

## 6. Key Decisions

### 6.1 PR #97 wins; PR #96 closes

PR #97's four-table normalized schema is the only design that supports role composition AND reconciles human RBAC with partner scopes in a single policy surface. PR #96's flat permission string on users does not support role inheritance, cannot express per-partner scopes, and is schema-incompatible with #97. **Close PR #96 without merging.**

### 6.2 One principal model, two authentication mechanisms

Partners authenticate with `x-api-key` tokens; humans authenticate with Supabase Auth. The audit log records both as a single `changed_by` string. No code path special-cases one type of principal over the other at the policy layer.

### 6.3 hazlohoy is a partner, not a privileged consumer

hazlohoy authenticates via `VA_PARTNER_ID` exactly like any NGO. It holds `VA_PARTNER_KEY` in its `.env.local.example` and calls `/api/v1/*` over HTTP using the `x-api-key` header. Zero direct database access, zero internal package imports from `apps/hub/`. If hazlohoy needs a new capability, the capability is added to `/api/v1/` — not as an internal shortcut. This is Steering Decision 5 (SD5) and is not negotiable.

### 6.4 Key storage: hash-only, prefix-for-display

The bearer token is generated once by `generateApiKey()` in `src/lib/apiAuth.mjs` (`va_live_<32-bytes-base64url>`), delivered once to the partner, and never stored. Only `sha256(key)` goes into `api_partners.key_hash`. The `key_prefix` (first 12 chars) exists solely to identify the key in the admin UI. Revoked or lost keys cannot be recovered — issue a new one.

### 6.5 Partner key issuance requires a named human

**[RATIFY]** The admin panel at `/admin/colaboradores` mints keys, gated to `is_super_admin = true`. The recommended default is that at least one named maintainer must approve each new `api_partners` row before a key is issued. Automation must never issue keys autonomously. The maintainer team must designate named approvers — this document cannot make that decision.

### 6.6 Fail-closed on DB error during authentication

In `src/lib/apiAuth.mjs`, `createAuthenticator`'s `fetchByHash` is designed to throw on DB error rather than return `null`. As the module comment at lines 32–33 states: "si lanza (error de DB), el error se propaga y NO se cachea". A thrown error propagates without being cached, so a transient DB failure never admits an unknown key. This is the correct security posture for a humanitarian data hub where a false-positive auth has downstream safety consequences.

---

## 7. Risks and Blind Spots

### Threat model

Before the specific risks, naming the adversary classes specific to this area:

1. **State actors or traffickers with a partner key** — a key with `reports:read` scope enables bulk person-movement harvesting across the missing-persons dataset. The bulk-fetch detection (§7.3) and provider-trust tiers (§5 north-star) are the primary technical mitigations.
2. **Malicious or compromised partner** — a partner with `reports:write` can inject false records; with `PATCH` access, it can mutate records authored by other providers. See §7.2.
3. **Compromised super-admin account** — can mint new partner keys silently without a traceable approver. The `issued_by`/`approved_at` columns (§5 north-star) address this.

**Hosting jurisdiction and legal-process posture** are a governance decision **[RATIFY]** — the maintainer team must decide which jurisdiction's law-enforcement requests the hub will comply with. Operating open-source provides some anti-seizure resilience (source can be redeployed), but jurisdiction determines the legal exposure for partner key disclosures.

### 7.1 `cache.clear()` overflow bug — fix before any scale-up

**File:** `src/lib/apiAuth.mjs`, line 59.

```js
// BUG — current code:
if (cache.size >= maxEntries) cache.clear();   // drops ALL 10,000 cached entries

// FIX — evict oldest 10%:
if (cache.size >= maxEntries) {
  let evict = Math.ceil(maxEntries * 0.1);
  for (const key of cache.keys()) {
    if (evict-- <= 0) break;
    cache.delete(key);
  }
}
```

The file's own comment on line 41 describes the `cache.clear()` call as "tope duro: memoria acotada" (hard cap, bounded memory) — the original design intent of bounding memory is correct. What was not considered is the thundering-herd consequence: under a burst of unique invalid API keys (a scanning attack or a partner sending malformed keys), the cache fills to `maxEntries = 10,000` and then `cache.clear()` drops all valid-partner entries simultaneously. Every subsequent request from every legitimate partner then triggers a Postgres round-trip at once. The fix retains 90% of valid entries and is 8 lines with zero interface change. The file's comment on line 41 should be updated alongside the code to describe the new eviction behavior.

### 7.2 Cross-provider PATCH lets any active partner mutate any report

`PATCH /api/v1/reports/:id` validates the patch body strictly (`IMMUTABLE_FIELDS = [id, source, external_id]`) but does not verify that the requesting partner authored the record being patched. A compromised or malicious partner with `reports:write` scope can mutate records authored by any other provider — including missing-persons records, where a wrong mutation has life-safety consequences.

**MVP mitigation:** the audit log already stamps `changed_by = partner.source`; add a log line comparing requester `source` with record `source` to make cross-provider patches visible in monitoring. **North-star fix:** `provisional` trust-tier partners can only PATCH rows where `source = partner.source`.

### 7.3 No bulk-fetch detection or per-key access logging

A partner with `reports:read` scope can paginate through the entire missing-persons dataset. The current rate limit (120 req/min) is too coarse to detect a sustained bulk harvest. Add access logging per partner per entity type per time window and alert on bulk-fetch patterns (> N pages in M minutes from the same `source`). Consider prohibiting cross-entity timeline joins (e.g. correlating `desaparecidos` with `checkins` by `dedup_key`) in the public API until trust tiers are in place.

### 7.4 No incident response path for compromised partner keys

If a key is compromised and used to inject or mutate records, the current tooling allows only `revoked_at` to be set via the admin panel. There is no tooling to identify all mutations made with that key from `audit_log` or to reverse them. The `audit_log` schema already supports this — `changed_by = partner.source` and `old_data JSONB` are present. A `revoke_and_remediate(source TEXT, since TIMESTAMPTZ)` script or RPC should be authored before any high-trust partner is onboarded.

### 7.5 Adoption / anchor providers

The permission model is only meaningful if partner organizations actually push data. The first 1–2 anchor providers must be named, their `api_partners` rows pre-created, and their onboarding incentive articulated (pre-built adapter, co-branding, data access reciprocity). **[RATIFY]** This is a maintainer decision — this area owns the technical onboarding path (key issuance, scope assignment), not the business development decision.

### 7.6 LICENSE file is missing

The hub cannot make an open-source claim without a LICENSE file. Until it is present, the legal status of contributions and forks is undefined. **[RATIFY]** Recommended default: MIT (per canonical maintainer decision in STRATEGY.md). Add the file in the same PR as any other governance change.

### 7.7 Biometric data retention policy is undefined

The FR subsystem stores `fr_vector` embeddings in the `checkins` table. No deletion endpoint exists for persons who withdraw consent, and no retention window has received legal sign-off. **[RATIFY]** Recommended default: the hub should store a match-signal (person_id matched / not matched) rather than raw embeddings after the matching event completes. A deletion endpoint (`removeFrIndex` server action from PR #110) must be wired before any public deployment. Retention window requires legal sign-off under Venezuelan data protection law and any applicable GDPR obligations for diaspora users.

PR #110 (FR consent) is a **P0 blocker**: `frIndexPerson` must not be called without `fr_consent = true`. The partner key issuance and public deployment milestones are both gated on PR #110 being merged. This area does not own the FR integration but it owns the deployment gate.

### 7.8 `dedupeApi.ts` calls FastAPI directly from the browser

`dedupeApi.ts` currently calls the FastAPI dedup endpoint directly from the browser, bypassing all auth, ACL, and audit enforcement. This is a named MVP gap. The `/api/v1/dedup` proxy route does not yet exist. When it is added (Area 07 work), it must call `checkPartnerKey()` + `hasScope(partner, 'dedup:read')` before forwarding to FastAPI, using the same `x-api-key` header scheme as all other `/api/v1/` routes.

---

## 8. Good-First-Work Pickup Tasks

### Task A — Fix `cache.clear()` overflow bug (~30 minutes)

File: `src/lib/apiAuth.mjs`, line 59.
Replace `cache.clear()` with the oldest-10%-eviction loop shown in §7.1. Also update the comment on line 41 ("tope duro: memoria acotada") to describe the new eviction behavior — e.g., "tope duro: evicta el 10% más antiguo para amortiguar ráfagas sin perder el cache completo."
The existing test file `scripts/apiAuth.test.mjs` exercises the cache — add one test case that fills the cache to `maxEntries` and asserts that a previously cached valid entry survives overflow handling. Run with `node --test scripts/apiAuth.test.mjs`. No dependencies on any other area; zero interface change.

### Task B — Merge PR #97 (RBAC foundation)

1. Find the typo in the PR's migration SQL (check the PR diff) and fix it.
2. Apply the migration against a local Supabase stack (`supabase db reset`).
3. Confirm `SELECT user_permissions('<a-real-user-uuid>')` returns an empty set — no rows, not an error.
4. Close PR #96 with the comment: "Superseded by PR #97. The four-table normalized schema supports role composition and partner scope reconciliation in one model. PR #96's flat string approach is schema-incompatible and is a strict subset of what #97 delivers."
5. After #97 is merged, apply PR #103's `field_redactions` migration as a follow-up.

### Task C — Scaffold `packages/permissions/`

Create `packages/permissions/package.json` (workspace package), `packages/permissions/apiAuth.ts` (TypeScript conversion of `src/lib/apiAuth.mjs` — zero logic change, pure file move and type annotation), and `packages/permissions/userPermissions.ts` (wraps the `user_permissions()` SQL function with a typed signature). Update `apps/hub/src/lib/partnerAuth.ts` to import from `packages/permissions/apiAuth` instead of the local `.mjs` file. This delivers the extraction step with no schema change and no behavior change.

---

## 9. Dependencies on Other Areas

| This area depends on | For what |
|---|---|
| [Area 01 — Canonical Contract](./01-canonical-contract.md) (`packages/canonical/`) | `VA_PARTNER_ID` constant must equal the `api_partners` seed row UUID (`11111111-1111-4111-8111-111111111111`); `generateApiKey()` key format documented as canonical |
| [Area 03 — Event Traceability](./03-event-traceability.md) (`audit_log`) | Every authenticated mutation writes `changed_by = partner.source or user_id` to `audit_log`; this area stamps the actor, Area 03 owns the log schema and the append-only guarantee |
| Supabase Auth | Human user authentication (`signInWithPassword`); user UUID is the FK in `user_roles` |

| Other areas depend on this area | For what |
|---|---|
| [Area 02 — ACL + Ingest](./02-acl-ingest.md) | `checkPartnerKey()` gates every `POST /api/v1/reports` before `buildRow()` is called |
| [Area 07 — External Consumer API](./07-external-consumer-api.md) | All routes require `checkPartnerKey()` + `hasScope()` + `rateLimit()`; the pending `/api/v1/dedup` proxy route will also need these (§7.8) |
| Area 05 — Trust & Safety (future) | Human reviewers need `getUserPermissions()` to verify `moderate:write` before accessing the review queue |
| [Area 06 — hazlohoy Consumer App](./06-hazlohoy-consumer-app.md) | Holds `VA_PARTNER_KEY` in `.env.local`; hub enforces auth transparently on every `x-api-key`-authenticated call |

---

## Resumen (ES)

Esta área posee el modelo unificado de identidad y autorización del hub: tanto los socios-máquina (ONGs, agencias de gobierno, la propia app hazlohoy) como los operadores humanos (administradores, voluntarios, revisores de deduplicación) se gobiernan mediante la misma matriz de política.

**Lo que existe hoy:** la tabla `api_partners` (migración `0015_api_partners.sql`) con autenticación por hash SHA-256 usando el encabezado `x-api-key` (no un esquema Bearer), caché LRU en proceso (`src/lib/apiAuth.mjs`), limitador de tasa dual con respaldo en Postgres (`src/lib/rateLimit.ts`, migración `0022_rate_limit.sql`), y acceso de dos niveles para humanos (`admin_emails` + columna `is_super_admin` en `0020_super_admin.sql`).

**Lo que falta y es urgente:** (1) corrección del bug de desbordamiento de caché (`cache.clear()` → evicción del 10% más antiguo, 8 líneas en `src/lib/apiAuth.mjs` línea 59; actualizar también el comentario de la línea 41); (2) fusión de PR #97 (esquema RBAC de cuatro tablas + función SQL `user_permissions()`) previa corrección de la errata en la migración; (3) cierre de PR #96, incompatible con #97; (4) migración `field_redactions` de PR #103 encima de #97; (5) extracción del código de autenticación a `packages/permissions/` para que sea importable por áreas futuras sin depender de Next.js; (6) fusión de PR #110 (consentimiento para reconocimiento facial) — **bloqueador P0** antes de cualquier despliegue público; `frIndexPerson` no debe invocarse sin `fr_consent = true`.

**Modelo de amenazas:** los adversarios específicos de esta área incluyen actores estatales o tratantes de personas que obtengan una key con alcance `reports:read` para recolectar datos masivos de movimiento de personas; socios comprometidos con `reports:write` que inyecten registros falsos o muten reportes ajenos; y cuentas de super-admin comprometidas que emitan keys sin trazabilidad. La jurisdicción de alojamiento y la postura ante requerimientos legales requieren decisión del equipo mantenedor **[RATIFY]**.

**Decisiones que requieren ratificación humana:** (a) quién tiene autoridad para emitir llaves de `api_partners` a nuevas organizaciones — **[RATIFY]** recomendado: al menos un mantenedor con nombre designado; (b) columnas `issued_by` y `approved_at` en `api_partners` para trazabilidad de aprobaciones — **[RATIFY]** recomendado: agregar en el mismo PR de #97; (c) proveedores ancla iniciales (los primeros 1–2 que crearán datos reales) — **[RATIFY]** decisión estratégica del equipo mantenedor; (d) política de retención de datos biométricos (embeddings FR) y ventana de eliminación — **[RATIFY]** requiere validación legal bajo la ley venezolana y GDPR para usuarios de la diáspora; (e) columna `moderate:write` en la matriz de política no está en el spec canónico — **[RATIFY]** antes de emitir este alcance a cualquier principal.
