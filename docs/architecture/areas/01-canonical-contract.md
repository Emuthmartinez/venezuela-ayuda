# Area 01 — Canonical Contract (`packages/canonical/`)

## Purpose and Scope

`packages/canonical/` is the single source of truth for every value that two or more parts of the platform must agree on: domain enums, field-length limits, platform identity constants, and the `fuzzyKey` deduplication algorithm. No application code or package may define its own copy of these values. Disagreement between what `packages/acl/` validates, what the database stores, and what `apps/hazlohoy/` renders to citizens is a data-quality bug; in a missing-persons context it can be a life-safety bug. This package eliminates the class of bugs that arise from drift between copies.

The package is intentionally a leaf node: it has zero runtime dependencies on any other workspace package, no database access, no HTTP calls, and no framework coupling. It must be importable by plain Node scripts (`node --test`), by TypeScript consumers in `apps/hub/`, and by client-side code in `apps/hazlohoy/` without bundler gymnastics.

This document covers what the package exports, where its files currently live, the migration plan to consolidate them, how the type registry works (without a database registry table), the key risks the package must handle, and how to pick up work here cold.

---

## Where It Lives

**Target location:** `packages/canonical/`

**Current state — two files that must become one package:**

| Current path | Role | Status |
|---|---|---|
| `src/lib/canonical.mjs` | All domain enums, `LIMITS`, `VA_PARTNER_ID`, `VA_SOURCE` | Solid, in production |
| `scripts/dedup-lib.mjs` | `fuzzyKey`, `geoCell`, `personKey`, `parseName`, `jaro`, `jaroWinkler`, `nameConfidence`, `clusterNames` | Source of truth for dedup |
| `src/lib/dedup.ts` | TypeScript re-declaration of `fuzzyKey` only | **Drift copy — DELETE after extraction** |

`canonical.mjs` is today imported by `src/lib/ingest.mjs`, `src/lib/patch.mjs`, `src/lib/constants.ts` (which re-exports `LIMITS`), and the test suite at `scripts/canonical.test.mjs`.

`dedup-lib.mjs` is imported by `src/lib/ingest.mjs` (for `fuzzyKey` to stamp `dedup_key` at ingest time) and by the hourly dedup cron at `.github/workflows/ingest.yml` running `scripts/ingest.mjs --dedup`. A separate `scripts/dedup-lib.test.mjs` covers the dedup algorithm directly.

`src/lib/dedup.ts` re-declares `fuzzyKey` verbatim in TypeScript because `.mjs` cannot be imported into the typed Next.js build without extra config. Its own header comment warns: "keep `fuzzyKey` here in sync with it." That manual sync requirement is eliminated by the extraction. It is consumed by `src/lib/people.ts` (the one consumer in the typed build).

---

## The Contract It Exposes to Other Areas

After extraction, `packages/canonical/` exports exactly this surface — nothing more:

```typescript
// packages/canonical/index.mjs  (the enum + constants surface)
export const VA_PARTNER_ID: string    // "11111111-1111-4111-8111-111111111111"
export const VA_SOURCE: string        // "venezuela-ayuda.com"

export const HELP_CATEGORIES: string[]   // ["medical","food","water","shelter","transportation","electricity","rescue","tools"]
export const OFFER_CATEGORIES: string[]  // ["transportation","food","shelter","medical","supplies","translation"]
export const URGENCY: string[]           // ["LOW","MEDIUM","HIGH","CRITICAL"]
export const SEVERITY: string[]          // ["CRACKS","PARTIAL","COLLAPSE_RISK","COLLAPSED"]
export const CHECKIN_STATUS: string[]    // ["SAFE","NEEDS_HELP","LOOKING_FOR_SOMEONE"]
export const REQUEST_STATUS: string[]    // ["OPEN","IN_PROGRESS","RESOLVED"]

export const LIMITS: {
  name: 80, city: 80, message: 500, description: 800, phone: 30,
  availability: 200, place_name: 120, source_url: 500, photo_url: 500,
  itemName: 40, maxItems: 25, maxQty: 999
}

// packages/canonical/dedup.mjs  (the fuzzy dedup surface)
export function fuzzyKey(name: string): string
export function geoCell(lat: number, lng: number): string
export function personKey(name: string, lat: number, lng: number): string
export function parseName(name: string): { sig: string[], units: string[] }
export function nameConfidence(a: string, b: string): number
export function clusterNames(names: string[]): Map<string, string>
```

Consumer import pattern:

```javascript
// Any app or package that needs enums:
import { HELP_CATEGORIES, URGENCY, LIMITS, VA_PARTNER_ID } from "@va/canonical";

// Any app or package that needs dedup:
import { fuzzyKey } from "@va/canonical/dedup";
```

The `scripts/dedup-lib.mjs` path is retained as a re-export shim for backward compatibility with existing scripts that import from that path. It re-exports everything from `packages/canonical/dedup.mjs` and is never changed directly.

**What this package does NOT export:**
- Database clients or Supabase references
- HTTP utilities
- React components or UI metadata (those live in `apps/hub/src/lib/constants.ts` and import from here for their keys)
- The `clean()` text-sanitization function — that belongs in `packages/acl/` because it is ingest-pipeline logic, not a canonical contract

---

## Minimal Type + Subtype Seed and the Registry-as-Code Pattern

### The settled decision: no database type registry

The maintainer decision is explicit: **no registry table in the database, no code-generation step, no plugin system**. The adapter file IS the registration. This honors steering decision SD1 (start small) while creating a clear seam for future extension.

### The five seed types (MVP)

These are the types the platform recognizes today, re-expressed in the target model. They are not stored in a database table — they are implicit in the five adapter files under `packages/acl/adapters/`. The wire `type` values, physical tables, and view names below are the canonical mapping as defined in the spec (section 3.1) and as implemented in `src/lib/ingest.mjs`.

| wire `type` | physical table | `public_*` view | subtype discriminator | ACL adapter |
|---|---|---|---|---|
| `checkin` | `checkins` | `public_checkins` | `status` (CHECKIN_STATUS) | `packages/acl/adapters/checkin.ts` |
| `desaparecido` | `desaparecidos` | `public_desaparecidos` | — | `packages/acl/adapters/desaparecido.ts` |
| `hospitalizado` | `hospitalizados` | `public_hospitalizados` | — | `packages/acl/adapters/hospitalizado.ts` |
| `colecta` | `colectas` | `public_colectas` | — | `packages/acl/adapters/colecta.ts` |
| `oferta` | `checkins` (subtype) | `public_ofertas` | `category` (OFFER_CATEGORIES) | `packages/acl/adapters/oferta.ts` |

`oferta` and `checkin` share the `checkins` table today; `oferta` uses the `category` column as its subtype discriminator. This is the only shared-table pattern in the current model. The target model makes this explicit by giving each wire type its own adapter, even when two types share a physical table.

**`collection_centers` (current state and gap):** The `collection_centers` table and its `public_collection_centers` view are already live (migration 0014). The table is included in the `ingest_reports` RPC allowlist (migration 0018) for internal writes only via `internalWrite.mjs` using a simple INSERT path — not the upsert path used by the four core tables. The gap is specific: `collection_centers` has no `external_id` column, no `(source, external_id)` unique index, no `dedup_key`, and is excluded from the external partner ingest API. It is therefore not reachable via `POST /api/v1/reports`. The north-star increment (see below) addresses these gaps and introduces a proper ACL adapter. See [Area 02 — ACL + Ingest](./02-acl-ingest.md) for the adapter contract.

### How to add a new entity type (3-step process)

This is the authoritative process. No step is optional.

**Step 1 — Write the adapter file.**
Create `packages/acl/adapters/{newtype}.ts` implementing:

```typescript
export function buildNewtypeRow(raw: unknown, source: string): NewtypeRow
// Must: stamp source, stamp dedup_key via fuzzyKey(raw.name), stamp ingested_at
// Must: route raw.contact.phone → phone_private (never in public_* views)
// Must: clamp lat/lng to VE bounding box; null if invalid (do not reject)
// Must: clamp all text fields to the lengths defined in LIMITS
// Must: return { ok: false, error: string } for missing required fields
```

**Step 2 — Register the adapter in the dispatcher.**
Add one `case` to the `switch(type)` block in `packages/acl/index.ts`:

```typescript
case "newtype":
  return buildNewtypeRow(raw, source);
```

The dispatcher throws `ValidationError` if `type` is unrecognized. That error propagates to the HTTP layer as a 400 with a structured body.

**Step 3 — Write the migration.**
Add a migration file under `apps/hub/supabase/migrations/`:
- Either a new physical table (for a truly new entity class) or a new `entity_subtype` column value (for a variant of an existing type)
- A `public_{newtype}` view that strips all PII fields (at minimum: `phone_private`, `email_private`, `fr_vector`, `fr_consent`)
- Extend the `v_allowed` array in `ingest_reports`, `patch_report`, and `delete_report` RPCs to include the new table name

No registry table in the database. No code-generation step. No pull request to a central type registry. When a contributor's adapter file exists, the type is registered.

The `docs/HOW_TO_ADD_A_TYPE.md` file (target: created as part of the MVP increment 1 PR) is the human-readable version of this 3-step process for new contributors.

---

## MVP → Increment → North Star

### MVP (today's system, re-expressed — no schema changes)

The MVP for this area is a pure file move. Logic does not change. The contract does not change. The only change is where the files live.

**What to do:**

1. Create `packages/canonical/` with `package.json` declaring `"name": "@va/canonical"` and `"type": "module"`.
2. Move `src/lib/canonical.mjs` → `packages/canonical/index.mjs`. No logic change.
3. Move `scripts/dedup-lib.mjs` → `packages/canonical/dedup.mjs`. No logic change.
4. Replace `scripts/dedup-lib.mjs` with a one-line re-export shim:
   ```javascript
   export * from "@va/canonical/dedup.mjs";
   ```
5. Delete `src/lib/dedup.ts`. Update the one consumer (`src/lib/people.ts`) to import from `@va/canonical/dedup` instead.
6. Update all import paths in `apps/hub/` from `../../src/lib/canonical.mjs` and `../../scripts/dedup-lib.mjs` to `@va/canonical` and `@va/canonical/dedup`.
7. Verify `scripts/canonical.test.mjs` and `scripts/dedup-lib.test.mjs` both pass without modification.

This is the lowest-risk PR in the entire migration: zero logic change, zero schema change, all risk is in import path updates. Run `pnpm test` before and after to confirm all tests still pass.

### Increment (post-MVP, first named extension)

- Verify `REQUEST_STATUS` consumption across downstream consumers: the constant already exists in `canonical.mjs` today and is exported. Run a grep to identify any consumers that reference request status values as string literals rather than importing `REQUEST_STATUS`, and fix those gaps.
- Add the `collection_centers` ACL adapter (`packages/acl/adapters/colecta.ts` for the `colecta` wire type) with the missing provenance fields (`external_id`, `dedup_key`) as optional initially. This is the north-star step for making collection centers reachable via the external API.
- When the `entity_type + entity_subtype` additive columns land on the physical tables, add `ENTITY_TYPES` and `ENTITY_SUBTYPES` constants here so the database enum and application code stay in sync.

### North Star

- If/when an OpenAPI schema is generated, the enum arrays in `packages/canonical/` are the authoritative source for the `enum:` values in the spec. A build step (not runtime) reads from this package and emits `public/openapi.yaml`. This eliminates the current manual maintenance of `public/openapi.yaml`.
- `fuzzyKey` v2 with geo-discrimination: today the ingest pipeline uses `fuzzyKey(name)` without the geo dimension, meaning two people named "Juan Pérez" in Caracas and Maracaibo share a `dedup_key` and could collide. The `personKey(name, lat, lng)` function in `dedup-lib.mjs` already solves this. Moving to `personKey` at ingest time is a north-star increment (it requires a backfill migration of existing `dedup_key` values).

---

## Key Decisions and Rationale

### Decision 1: Registry-as-code, not a database registry table

The type registry is the set of adapter files in `packages/acl/adapters/`. There is no `entity_types` table in Postgres, no migration required to add a type, and no admin UI for type management. Adding a type is a code deploy.

**Rationale:** A database registry introduces a bootstrapping problem (the type must exist in the DB before any record of that type can be ingested), a testing problem (test environments must seed the registry), and a governance problem (who can add to the registry without a code review?). The adapter-per-file pattern gives clear ownership, is diff-reviewable in a PR, and is sufficient for the platform's current scale and contributor count. This is steering decision SD1 and is not subject to re-litigation.

### Decision 2: One canonical package, two files within it

Enums/constants (`index.mjs`) and dedup algorithms (`dedup.mjs`) are separated within the package because they have different consumers and different change cadences. The enum surface changes when the domain model changes (rare, requires review). The dedup algorithms change when false-positive analysis reveals tuning opportunities (more frequent, requires careful testing). Keeping them in separate files within the same package lets consumers import only what they need and lets reviewers scope their attention appropriately.

### Decision 3: The `dedup.ts` mirror is deleted, not retained

Retaining `src/lib/dedup.ts` alongside `packages/canonical/dedup.mjs` recreates the drift risk that the extraction is meant to eliminate. The solution to the "`.mjs` cannot be imported into the typed Next.js build" problem is to configure the TypeScript build to resolve the workspace package — not to maintain a hand-synced copy. **Delete `src/lib/dedup.ts` in the same PR that creates `packages/canonical/dedup.mjs`.**

### Decision 4: `LIMITS` lives in canonical, not in each consumer

Field length limits must be identical between the ingest validator (`packages/acl/`), the PATCH validator, and the UI input components in `apps/hazlohoy/`. A single source means a limit change is one line in one file and the constraint is enforced uniformly across all layers. This is already the case today; the extraction preserves it.

---

## Risks and Blind Spots This Area Must Handle

### fuzzyKey false-positive rate — life-safety risk

**This is the highest-severity risk in this package.**

`fuzzyKey` is a cheap ingest-time key used for cross-source deduplication of person records. The algorithm strips accents, removes stopwords, sorts tokens, and prefixes with `mp:`. Two people with similar names can collide on the same `dedup_key`. The current implementation has **no documented false-positive rate analysis**.

A false positive in missing-persons dedup means two different people are merged into one record. The first person's found-at update overwrites the second person's status. A family searching for their relative is told the person was found — incorrectly.

**Required response before scale-up:**
- Run `clusterNames` on the full dataset with `nameConfidence >= 0.95` and audit a random sample of proposed merges manually.
- Document the observed false-positive rate.
- Establish the merge policy: **auto-merge only on high-confidence keys (cédula-exact match); suggest + human-confirm for `nameConfidence` between 0.80 and 0.95; reject below 0.80**. The `dedup-lib.mjs` header comment already states this philosophy ("un falso merge borra datos reales y es inaceptable; un merge perdido solo deja un duplicado, que es recuperable") but it is not enforced in the current cron.

The north-star `personKey` (name + geo-cell) reduces the false-positive rate for same-name people in different Venezuelan cities, but does not eliminate it for same-name people in the same city.

### Geo-discrimination gap in ingest

Today `buildRow()` in `src/lib/ingest.mjs` stamps `dedup_key = fuzzyKey(name)` without the geo dimension. `personKey(name, lat, lng)` exists in `dedup-lib.mjs` and uses a 0.3° (~33 km) grid cell to distinguish same-name people in different cities. The gap means two different person reports from Caracas and Maracaibo with the same name share a `dedup_key` and will collide on upsert. This is a known limitation; switching to `personKey` at ingest time requires a `dedup_key` backfill migration and is a named north-star increment, not an MVP change.

### Drift between `dedup.ts` and `dedup-lib.mjs` (current state, pre-extraction)

Until the extraction PR is merged, `src/lib/dedup.ts` and `scripts/dedup-lib.mjs` can drift. Any change to the stopword list or normalization logic in `dedup-lib.mjs` must be manually mirrored to `dedup.ts`. Neither `scripts/canonical.test.mjs` nor `scripts/dedup-lib.test.mjs` cover this cross-file parity. **The extraction PR is the fix; merge it before touching the dedup algorithm.**

### No canonical test for dedup algorithm behavior

`scripts/canonical.test.mjs` tests that the exported enum arrays exist and have the expected values. `scripts/dedup-lib.test.mjs` covers the dedup algorithm. When writing `packages/canonical/dedup.mjs`, ensure both test files pass and add at minimum these cases to the dedup test suite if not already present:
- `fuzzyKey("Juan Pérez") === fuzzyKey("juan perez")` — accent normalization
- `fuzzyKey("Juan A. Pérez") === fuzzyKey("Juan Pérez")` — short-token removal
- `fuzzyKey("Juan") !== fuzzyKey("María")` — basic non-collision
- A false-positive regression test for any known near-collision pairs found in the production dataset audit

### Biometric data retention — FR consent gap **[RATIFY]**

This package defines the constants that gate FR indexing downstream (the `fr_consent` check flows through `shouldIndexForFR` in `src/lib/frConsent.mjs`, PR #110). However, the platform currently has no retention policy for facial recognition vectors, no deletion endpoint for persons who withdraw consent, and no legal review for cross-border biometric data transfer under Venezuelan data protection law or GDPR obligations for diaspora users. The hub should store a match-signal only — not raw embeddings — and the retention window requires legal sign-off. **[RATIFY]** — recommended default: store match-signal only, delete raw FR vector on consent withdrawal, retention window 90 days without activity. See [Area 02 — ACL + Ingest](./02-acl-ingest.md) and [Area 05 — Trust & Safety](./05-trust-and-safety.md) for the enforcement points.

### Open read API and bulk-fetch threat

The enum values exported by this package define exactly which entity types the hub tracks. This constitutes an intelligence surface: an adversary who knows the platform tracks `desaparecidos`, `hospitalizados`, and location-bearing `checkins` can harvest person-movement data by bulk-polling the public read API. There is currently no per-key rate limit beyond the partner key check, no bulk-fetch detection, and no prohibition on cross-entity timeline joins in the public API. A single compromised partner key can drain the full dataset. This risk must be addressed in [Area 07 — External Consumer API](./07-external-consumer-api.md) with access logging and bulk-fetch circuit breakers. The canonical package is the right place to name this surface area so contributors understand the exposure surface of the type enum.

### Adversary model — state actors and traffickers **[RATIFY]**

The entity types and public enum values defined in this package are not neutral technical artifacts: they map to categories of vulnerable people (missing persons, hospital patients, shelter seekers) that are of direct interest to state-actor surveillance operations and human trafficking networks. A malicious actor who can enumerate entity types, cross-join timelines, or correlate location data across entity types can build movement profiles of displaced people. Open-source publication of the platform code is an anti-seizure resilience measure (the code survives even if a single deployment is taken down), but it also means adversaries can study the data model. The full threat model — including hosting jurisdiction, legal-process posture, and provider compromise scenarios — belongs in [Area 05 — Trust & Safety](./05-trust-and-safety.md). Contributors adding new entity types to this registry should evaluate the surveillance surface of each new type before merging.

### Adoption and cold-start risk **[RATIFY]**

The type seed is only meaningful if providers push data. The platform is the source of truth only if anchor organizations commit to integration. Without at least one or two named providers actively ingesting data, the canonical type definitions are a schema exercise rather than a live humanitarian resource. The strategy for anchor provider recruitment — including named first providers and their integration incentive — requires a maintainer decision. **[RATIFY]** — see STRATEGY.md for the governance model. Contributors should not add new entity types without confirming that at least one provider intends to use the type.

### LIMITS must be validated in integration, not just in unit tests

A LIMIT change (e.g. increasing `name` from 80 to 120 characters) has three consequences: the ingest validator accepts longer strings, the PATCH validator accepts longer strings, and the database `VARCHAR` constraint (if any) must be widened. The `canonical.mjs` change is one line. The database constraint change requires a migration. **Add a CI check that asserts LIMITS values are consistent with the column definitions in the migration files** — or document that the physical columns have no length constraint (relying only on application-layer clamping).

### LICENSE file

The LICENSE file (MIT, per maintainer decision) is currently missing from the repository. This is a blocker for the open-source claim. See the governance section of the root ARCHITECTURE.md for the action item.

---

## Dependencies on Other Areas

`packages/canonical/` has **no dependencies** on any other workspace package. It is the base layer.

Other areas that depend on `packages/canonical/`:

| Area | What it imports | Why |
|---|---|---|
| [Area 02 — ACL + Ingest](./02-acl-ingest.md) | All enums, `LIMITS`, `fuzzyKey` | `buildRow()` validates against enums and clamps to `LIMITS`; stamps `dedup_key` |
| [Area 03 — Event Traceability](./03-event-traceability.md) | `VA_PARTNER_ID`, `VA_SOURCE` | Audit log entries need consistent actor attribution for internal writes |
| [Area 04 — Permissions + Partner Auth](./04-permissions-partner-auth.md) | `VA_PARTNER_ID` | The platform's own partner row in `api_partners` uses this fixed UUID as its primary key seed |
| [Area 06 — hazlohoy Consumer App](./06-hazlohoy-consumer-app.md) | All enums, `LIMITS` | Form validation, UI labels, and category selectors must match what the ingest API accepts |
| [Area 07 — External Consumer API](./07-external-consumer-api.md) | All enums | OpenAPI spec enum values are derived from these arrays |

---

## Good-First-Work Pickup Tasks

These can be started cold by a new contributor without understanding the rest of the system.

### Task A — Extract `packages/canonical/` (first PR, zero risk)

**What:** Move `src/lib/canonical.mjs` → `packages/canonical/index.mjs` and `scripts/dedup-lib.mjs` → `packages/canonical/dedup.mjs`. Delete `src/lib/dedup.ts`. Replace `scripts/dedup-lib.mjs` with a re-export shim. Update all import paths in `apps/hub/`. Verify both `scripts/canonical.test.mjs` and `scripts/dedup-lib.test.mjs` pass.

**Acceptance criteria:**
- `pnpm test` passes with zero changes to test files
- `src/lib/dedup.ts` does not exist in the resulting tree
- `grep -r "from.*src/lib/canonical" apps/ packages/` returns zero results
- `grep -r "from.*scripts/dedup-lib" apps/ packages/` returns zero results

**Estimated scope:** ~40 import path updates across 8–10 files. No logic changes. The contributor does not need to understand dedup algorithms or ingest logic — only how to trace an import.

### Task B — Write fuzzyKey collision audit script

**What:** Write a script at `scripts/audit-dedup-collisions.mjs` that:
1. Reads all relevant rows from the database (using Supabase service role key from `.env.local`)
2. Groups rows by `dedup_key`
3. For each group with more than one distinct `name`, computes `nameConfidence` between all pairs
4. Prints groups where at least one pair has `nameConfidence < 0.80` (potential false positives)

**Why:** This is the false-positive rate analysis that must exist before any scale-up of auto-merging. The script exercises `packages/canonical/dedup.mjs` directly and its output becomes the basis for the merge policy documentation.

**Estimated scope:** ~80 lines of Node script. The contributor needs to understand `fuzzyKey` and `nameConfidence` from `dedup-lib.mjs`, and how to initialize a Supabase client in Node. No HTTP endpoints touched.

---

## Resumen (ES)

`packages/canonical/` es la única fuente de verdad para todos los valores compartidos entre apps y paquetes: los enums de dominio (`HELP_CATEGORIES`, `OFFER_CATEGORIES`, `URGENCY`, `SEVERITY`, `CHECKIN_STATUS`, `REQUEST_STATUS`), los límites de longitud (`LIMITS`), las constantes de identidad de la plataforma (`VA_PARTNER_ID`, `VA_SOURCE`), y el algoritmo de deduplicación `fuzzyKey`.

**Estado actual:** Los archivos están en dos ubicaciones (`src/lib/canonical.mjs` y `scripts/dedup-lib.mjs`) con una copia derivada en TypeScript (`src/lib/dedup.ts`) que puede divergir. La extracción a `packages/canonical/` es el primer PR del MVP — sin cambios de lógica, solo movimiento de archivos.

**Registro de tipos sin tabla de base de datos:** Los cinco tipos actuales del modelo objetivo (`checkin`, `desaparecido`, `hospitalizado`, `colecta`, `oferta`) están implícitos en los cinco archivos adaptadores de `packages/acl/adapters/`. La tabla `collection_centers` ya existe en producción (migración 0014) con su vista `public_collection_centers`, pero carece de `external_id`, `dedup_key` e idempotencia de upsert — su integración completa como tipo externo es un incremento posterior al MVP. Agregar un tipo nuevo requiere tres pasos: (1) escribir el adaptador, (2) agregar un `case` al dispatcher, (3) escribir la migración con tabla/vista. No hay tabla de registro en Postgres, no hay paso de generación de código. El archivo adaptador ES el registro.

**Riesgo principal:** `fuzzyKey` no tiene análisis documentado de tasa de falsos positivos. Un falso positivo en la deduplicación de personas desaparecidas tiene consecuencias de seguridad real para las familias buscando a sus seres queridos. Antes de escalar el auto-merge, se requiere: auditoría de colisiones en producción, política de merge (solo automático con cédula exacta; confirmación humana para confianza media), y tests de regresión. Ver la tarea B en "Good-first-work".

**Otros riesgos críticos:** Los vectores biométricos (reconocimiento facial) no tienen política de retención ni endpoint de eliminación — requiere decisión legal **[RATIFY]**. La API de lectura pública permite cosecha masiva de datos de personas vulnerables sin límite de tasa por clave. Los tipos de entidad exponen una superficie de inteligencia relevante para actores estatales y redes de tráfico humano — ver Área 05. La adopción por proveedores ancla es una decisión estratégica pendiente **[RATIFY]**.
