# How to Add a New Entity Type

```markdown
# How to Add a New Entity Type

This guide walks a contributor through adding a new first-class entity type (or
subtype) to the Venezuela Ayuda HUB without touching any existing functionality.
The platform uses **registry-as-code**: the adapter file is the registration —
there is no database type-registry table, no code-generation step, and no
framework plugin to configure.

The complete worked example is **collection centers** (`centros de acopio`). The
physical table (`collection_centers`) and an internal write path (`buildCenterRow`
in `src/lib/internalWrite.mjs`) exist today. The ACL adapter at
`packages/acl/adapters/coleccion.ts` and the canonical `public_collection_centers`
view aligned to the outbound ACL pattern are what a contributor following this
guide would create — they represent the **north-star target state** for this type.
Do not assume all code shown below already exists; the worked example shows what
to write, not what is already merged.

---

## Guiding principle: start small

Maintainer steering decision SD1 is "start small". A new type needs exactly four
artifacts:

1. An **adapter file** in `packages/acl/adapters/{type}.ts`
2. A **dispatcher case** in `packages/acl/index.ts`
3. A **database migration**: a physical table (or a subtype column) plus a
   `public_{type}` view that strips all PII
4. A **CODEOWNERS entry** for the new paths

That is the entire extension surface. No other file in the core needs to change.

---

## Step 1 — Declare the type in `packages/canonical/`

`packages/canonical/index.mjs` is the single source of truth for every enum and
constant shared across apps and packages (currently living at
`src/lib/canonical.mjs`, moving to `packages/canonical/` in MVP increment 1).

For a **subtype** of an existing type, add a new array export — for example:

```js
// packages/canonical/index.mjs
export const CENTER_NEEDS = ["centro-de-acopio", "voluntarios"];
```

For a **new top-level type** that needs no subtype discriminator, no enum
constant is required at this step. The type name itself (`coleccion`) becomes
the string literal used in the dispatcher.

**Collection centers example.** The `collection_centers` table already carries a
`needs` column (`text[]`) and a boolean `verified`. The only canonical constant
needed (`CENTER_NEEDS`) can be added in the same PR as the adapter. The type
name string is `'coleccion'` (chosen to avoid colliding with the existing
`colectas` wire-type name).

---

## Step 2 — Write the adapter in `packages/acl/adapters/{type}.ts`

The adapter is the ACL boundary. It receives the raw partner payload for this
type and returns a typed `TypeRow` ready to pass to `ingest_reports`. It must:

- Validate every required field and return `{ ok: false, error }` on failure
- Strip or route any PII field (phone → `phone_private`, raw contact →
  `contact` for centers, which are organizational and public per the view)
- Apply field-length clamps from `packages/canonical/` `LIMITS`
- Stamp `dedup_key` via `fuzzyKey()` when the type involves person names
- **Never** accept `source`, `ingested_at`, or partner-trust fields from the
  raw payload; these are stamped by the dispatcher / the ingest RPC, not by the
  adapter

### Architectural note: `external_id` and write-path compatibility

> **Warning — read before adding a type to the external API path.**
>
> The real `buildRow()` dispatcher in `src/lib/ingest.mjs` unconditionally
> checks for `external_id` before the type switch and returns an error if it is
> missing. This check exists because all four current external-facing tables use
> an `ON CONFLICT (source, external_id) DO UPDATE` upsert; without
> `external_id`, idempotency is undefined.
>
> `collection_centers` has **no `external_id` column**. It was intentionally
> kept off the external partner API (`INGEST_TABLES` in `ingest.mjs` does not
> include `collection_centers`). Instead, `buildCenterRow()` in
> `internalWrite.mjs` performs a simple `INSERT` via the `ingest_reports` RPC's
> `collection_centers` branch (migration 0018), which bypasses the upsert path.
>
> If your new type also lacks `external_id` and you want it on the external API
> path, you must **modify the `external_id` required-check logic in `buildRow()`
> itself** — not just write the adapter. This is a deliberate architectural
> decision that belongs in its own migration PR, not in a per-adapter choice.
> **[RATIFY]** Recommended default: add `external_id` for any partner-managed
> entity type; omit only for user-submitted, one-shot records that are not
> idempotently re-pushable.

```typescript
// packages/acl/adapters/coleccion.ts
import { clean } from "../index.js";
import { CENTER_NEEDS, LIMITS } from "@venezuela-ayuda/canonical";

export interface ColeccionRow {
  name:                  string;
  country:               string;
  state:                 string | null;
  city:                  string | null;
  address:               string | null;
  latitude:              number | null;
  longitude:             number | null;
  resources:             string | null;
  organizers:            string | null;
  contact:               string | null;   // PUBLIC for centers (organizational)
  website:               string | null;
  can_ship_to_venezuela: boolean | null;
  volunteers_count:      number | null;
  needs_volunteers:      boolean | null;
  needs:                 string[];
  // NOTE: in internalWrite.mjs today, `source` carries a domain value
  // ('user' | 'seed') meaning the origin of the center submission, not
  // partner attribution. On the external path, `source` means the partner key
  // (non-spoofable, stamped by the dispatcher). These are two different uses of
  // the same column name; document clearly which semantics apply for your type.
  source:                string;
}

export function buildColeccionRow(
  raw: unknown,
  source: string
): { ok: true; table: "collection_centers"; row: ColeccionRow }
  | { ok: false; error: string } {

  if (!raw || typeof raw !== "object") return { ok: false, error: "payload inválido" };
  const r = raw as Record<string, unknown>;

  const name = clean(r.name, LIMITS.name);
  if (!name) return { ok: false, error: "name requerido" };

  const country = clean(r.country, 80);
  if (!country) return { ok: false, error: "country requerido" };

  const needs = Array.isArray(r.needs)
    ? (r.needs as unknown[]).filter(
        (n): n is string => typeof n === "string" && CENTER_NEEDS.includes(n)
      )
    : [];

  return {
    ok: true,
    table: "collection_centers",
    row: {
      name,
      country,
      state:                 clean(r.state, 80),
      city:                  clean(r.city, LIMITS.city),
      address:               clean(r.address, 200),
      latitude:              typeof r.latitude === "number" ? r.latitude : null,
      longitude:             typeof r.longitude === "number" ? r.longitude : null,
      resources:             clean(r.resources, 300),
      organizers:            clean(r.organizers, 200),
      contact:               clean(r.contact, LIMITS.phone),   // PUBLIC — centers are orgs
      website:               clean(r.website, LIMITS.source_url),
      can_ship_to_venezuela: typeof r.can_ship_to_venezuela === "boolean"
                               ? r.can_ship_to_venezuela : null,
      volunteers_count:      typeof r.volunteers_count === "number"
                               ? r.volunteers_count : null,
      needs_volunteers:      Boolean(r.needs_volunteers),
      needs,
      source,   // non-spoofable on external path: stamped from partner key
    },
  };
}
```

**Critical notes for this type:**

- `contact` is intentionally **public** for collection centers — an
  organizational phone or email, not a private individual's. Compare
  `public_help_offers`, which strips `contact` entirely. Your adapter must
  reason about this per type.
- `collection_centers` does **not** have an `external_id` column today. The
  internal RPC branch (migration 0018) performs a simple `INSERT` rather than
  an `ON CONFLICT (source, external_id) DO UPDATE` upsert. Partner organizations
  cannot idempotently re-push the same center record. See the architectural note
  above on `external_id` before adding any type to the external path.
- `dedup_key` is **omitted** for collection centers because they are
  organizational entities, not persons. Only add `dedup_key` (via `fuzzyKey()`)
  for person-bearing types (`checkins`, `damaged_reports`). See the fuzzyKey
  false-positive safety note in the threat section below.

---

## Step 3 — Register the adapter in the dispatcher

`packages/acl/index.ts` (currently `src/lib/ingest.mjs`, migrating to the
package in MVP increment 1) owns the `buildRow()` dispatcher. Add a single case.

**Return contract:** `buildRow()` returns `{ ok: true, table, row }` on success
or `{ ok: false, error }` on failure. It does **not** throw for unknown types
(the `default` branch returns `{ ok: false, error }`); it throws `ValidationError`
only for internal invariant violations. Each adapter must respect this contract.

```typescript
// packages/acl/index.ts  (excerpt)
import { buildColeccionRow } from "./adapters/coleccion.js";

export function buildRow(
  raw: unknown,
  source: string
): { ok: true; table: string; row: Record<string, unknown> }
  | { ok: false; error: string } {

  if (!raw || typeof raw !== "object") return { ok: false, error: "reporte inválido" };
  const r = raw as Record<string, unknown>;

  // NOTE: the existing dispatcher in ingest.mjs checks external_id before
  // this switch for all types on the external ingest path. If your type does
  // not have an external_id column, you must condition that check per type
  // before adding a case here. See Step 2 architectural note.

  switch (r.type) {
    case "missing_person":
    case "checkin":          return buildCheckinRow(r, source);
    case "help_request":     return buildHelpRequestRow(r, source);
    case "help_offer":       return buildHelpOfferRow(r, source);
    case "damaged_building": return buildDamagedBuildingRow(r, source);
    // ── ADD YOUR TYPE HERE ────────────────────────────────────────────────────
    case "coleccion":        return buildColeccionRow(r, source);
    // ─────────────────────────────────────────────────────────────────────────
    default:
      return { ok: false, error: `type desconocido: ${String(r.type)}` };
  }
}
```

The `switch` is intentionally kept here rather than in a registry object so that
TypeScript's exhaustiveness checking can flag a missing `default` if you remove
the fallthrough. The adapter-per-file structure gives each type clear ownership
without a plugin abstraction (SD1).

### Registering in `INGEST_TABLES` (external API path only)

The constant `INGEST_TABLES` in `src/lib/ingest.mjs` (moving to
`packages/acl/index.ts`) is the allowlist that gates which tables are accepted
in the external batch ingest route. Currently:

```js
const INGEST_TABLES = ["checkins", "help_requests", "help_offers", "damaged_reports"];
```

`collection_centers` is **not** in this list and is not available via
`POST /api/v1/reports`. If your new type should accept external partner writes,
add it to `INGEST_TABLES` in the same PR as your dispatcher case. If it should
be internal-write-only (like collection centers today), do not add it.

---

## Step 4 — Write the migration

A new type needs three SQL objects: a **physical table**, a **`public_*` view**
that strips PII, and — for external-API-facing types — an **update to the
`ingest_reports` allowlist**.

### 4a. Physical table

```sql
-- supabase/migrations/NNNN_collection_centers.sql
-- (already shipped as 0014_collection_centers.sql)

create table if not exists collection_centers (
  id            uuid primary key default gen_random_uuid(),
  name          text not null,
  country       text not null,
  state         text,
  city          text,
  address       text,
  latitude      double precision,
  longitude     double precision,
  location      geography(Point, 4326) generated always as (
                  case
                    when latitude is not null and longitude is not null
                    then st_setsrid(st_makepoint(longitude, latitude), 4326)::geography
                    else null
                  end
                ) stored,
  description   text,
  resources     text,
  organizers    text,
  contact       text,          -- PUBLIC for centers (organizational contact)
  website       text,
  can_ship_to_venezuela boolean,
  volunteers_count      integer,
  needs_volunteers      boolean,
  needs         text[] not null default '{}',
  verified      boolean not null default false,
  hidden        boolean not null default false,
  manage_token  text,          -- private; lets the submitter manage their entry
  source        text,
  ingested_at   timestamptz not null default now(),
  created_at    timestamptz not null default now()
);

create index if not exists collection_centers_country_idx on collection_centers (country);
alter table collection_centers enable row level security;
```

**Checklist for every new table:**

- [ ] `id uuid primary key default gen_random_uuid()`
- [ ] `source text` — stamped at ingest from the partner key, never from payload
- [ ] `ingested_at timestamptz not null default now()` — server-stamped provenance
  (spec §3.2); never accepted from the partner payload
- [ ] `created_at timestamptz not null default now()`
- [ ] `hidden boolean not null default false` — soft-moderation gate
- [ ] `external_id text` (if the type is partner-managed with upsert idempotency)
- [ ] `dedup_key text` (if person-bearing; computed from `fuzzyKey(name)`)
- [ ] `location geography(Point,4326) GENERATED ALWAYS` (if geolocated)
- [ ] `enable row level security` — RLS deny-all on the base table, then grant
  only on the `public_*` view
- [ ] A `(source, external_id)` UNIQUE index (if using upsert; omit for
  collection-centers-style insert-only types)

### 4b. `public_*` view — the PII firewall

The view is the **only** surface the `/api/v1/` read endpoints and the `anon`
role ever touch. Never grant `SELECT` on the base table to `anon` or
`authenticated`.

```sql
-- Column rules for collection_centers (unique current case: contact IS public)
create or replace view public_collection_centers as
  select id, name, country, state, city, address, latitude, longitude,
         description, resources, organizers,
         contact,          -- INTENTIONALLY INCLUDED: organizational, not personal
         website,
         can_ship_to_venezuela, volunteers_count, needs_volunteers,
         needs, created_at
  from collection_centers
  where verified = true and hidden = false;

grant select on public_collection_centers to anon, authenticated;
revoke insert, update, delete on collection_centers from anon, authenticated;
```

**Fields that must be excluded from every `public_*` view regardless of type:**

| Field | Reason |
|---|---|
| `phone_private` | Personal contact PII |
| `email_private` | Personal contact PII |
| `manage_token` | Lets the holder edit/delete the record |
| `fr_vector` | Biometric embedding — never expose |
| `fr_consent` | Internal consent flag — never expose |
| `risk_answers` | Raw questionnaire data (`damaged_reports`) |
| `contact` on non-org types | Routed to `phone_private` for individuals |

### 4c. Update the RPC allowlist (external-facing types only)

The `ingest_reports`, `patch_report`, and `delete_report` RPCs (defined in
`supabase/migrations/0018_internal_writes_centers_delete.sql`) each have a
`v_allowed` array controlling which tables the RPC will write to. For a new
type on the **external partner API path**, add the new table name:

```sql
-- In your new migration, CREATE OR REPLACE the three RPCs, changing only
-- v_allowed. Keep all other logic identical.
v_allowed constant text[] := array[
  'checkins', 'help_requests', 'help_offers', 'damaged_reports',
  'your_new_table'   -- ← add here for external-API-facing types
];
```

**`collection_centers` is not in `v_allowed` for the external API** — it uses
the internal RPC branch added in migration 0018 (a simple `INSERT`, not the
`ON CONFLICT` upsert path). If your new type is also internal-write-only, do
**not** add it to `v_allowed` — instead invoke `ingest_reports` from a
server-action route that is not part of the partner API surface.

**[RATIFY]** Recommended default: expose new humanitarian entity types via
`POST /api/v1/reports` so partner organizations can push data in. Restrict to
internal-only for types whose data model requires admin verification before any
row is visible (e.g. collection centers default to `verified = false`).

---

## Step 5 — Register CODEOWNERS

Add the new adapter and any new migration to `.github/CODEOWNERS`:

```
# ── Centros de acopio ─────────────────────────────────────────────────────────
/packages/acl/adapters/coleccion.ts             @mawmawmaw/equipo-db @mawmawmaw/equipo-ingesta
/supabase/migrations/NNNN_collection_centers*   @mawmawmaw/equipo-db @mawmawmaw/maintainers
```

Database migrations already fall under the broad rule:
```
/supabase/      @mawmawmaw/equipo-db @mawmawmaw/maintainers
```
but a more specific rule for the new type means the area team is always in the
review loop even if the maintainer team is the default reviewer.

---

## Complete checklist

```
[ ] packages/canonical/index.mjs   — add enum constants if needed
[ ] packages/acl/adapters/{type}.ts — new adapter, buildTypeRow()
[ ] packages/acl/index.ts          — add case to switch(r.type)
[ ] INGEST_TABLES constant in packages/acl/index.ts
      — add table name ONLY if the type accepts external partner writes
[ ] supabase/migrations/NNNN_{type}.sql
      [ ] physical table with standard columns (id, source, ingested_at,
          created_at, hidden, external_id if upsert, dedup_key if person-bearing)
      [ ] public_{type} view — PII stripped, RLS-consistent
      [ ] grant SELECT on view to anon, authenticated
      [ ] revoke INSERT/UPDATE/DELETE on table from anon, authenticated
[ ] supabase/migrations/NNNN_{type}_rpc.sql (only for external-API-facing types)
      [ ] CREATE OR REPLACE ingest_reports — update v_allowed
      [ ] CREATE OR REPLACE patch_report   — update v_allowed
      [ ] CREATE OR REPLACE delete_report  — update v_allowed
[ ] .github/CODEOWNERS             — add adapter + migration paths
[ ] Unit test for the adapter      — assert required field rejection,
                                     PII routing, unknown-type rejection
[ ] docs/architecture/areas/02-acl-ingest.md — update the type table
```

---

## Safety notes

### fuzzyKey and identity merging

`fuzzyKey()` (defined in `scripts/dedup-lib.mjs`, moving to
`packages/canonical/dedup.mjs`) is the dedup key for person-bearing types. The
false-positive rate of the algorithm has not been formally analyzed. A wrong
identity merge — two different people collapsed into one record — is a
**life-safety bug** in a missing-persons context.

**Policy for new person-bearing types:**

- High-confidence keys (exact `cédula` match, stable institutional ID) → auto-merge
  is acceptable
- `fuzzyKey` name similarity alone → **suggest to human reviewer, never
  auto-merge**
- Any automated merge must be logged in `audit_log` with `partner_id` (the
  actor), `resource_table`, `resource_id`, `before` and `after` JSONB snapshots,
  and the specific signal that triggered the merge, so a reviewer can reverse it.
  (The real `audit_log` columns are `partner_id`, `source`, `action`,
  `resource_table`, `resource_id`, `external_id`, `before`, `after`,
  `request_id`, `ip`, `user_agent` — from migration 0016.)

Collection centers are not person-bearing and do not use `dedup_key`. This
section applies only if your new type stores a person's name.

### Biometric data

If the new type stores facial recognition embeddings (`fr_vector`) or other
biometric data:

- `fr_consent` must be set before any biometric API call (PR #110, P0 blocker —
  not yet merged as of the time of this document)
- **[RATIFY]** Recommended default: store only a match-signal (boolean or
  confidence score), not the raw embedding, in the hub database. Raw embeddings
  belong in the FR service, not in Postgres
- A retention window and a deletion endpoint must be specified before the type
  is deployed **[RATIFY]**: recommended default is 90 days post-resolution
  (e.g. missing person marked found), subject to legal sign-off under Venezuelan
  data protection law and GDPR for diaspora users

### State-actor surveillance and trafficker threat model

The HUB handles data about missing persons, displaced populations, and people in
medical or shelter facilities. Named threat actors in the platform threat model
include **state-actor surveillance** (Venezuelan security forces or affiliated
actors using the API to track dissidents, activists, or opposition figures) and
**human traffickers** (harvesting location, movement, and vulnerability data on
displaced people and unaccompanied minors).

This threat model has direct implications for any new type you add:

- Any type that records a **person's location over time** (check-ins, hospital
  assignments, refugee camp placements, custody chains) creates a movement
  profile that is high-value surveillance data under either threat actor.
- Fields that expose person-movement data must **never** appear in a `public_*`
  view, even in aggregated form.
- Cross-entity timeline joins — linking a person's events across multiple entity
  types via the public API — should be explicitly prohibited in the API contract
  for public consumers; partners with a legitimate need must negotiate a specific
  scope.
- The open-source codebase is an anti-seizure control: if the hub is taken
  offline under legal or political pressure, a fork can be stood up from the
  public repo. New types should not introduce proprietary dependencies or
  cloud-vendor lock-in that would undermine this resilience.

### Cross-provider mutation scope

The `PATCH /api/v1/reports/:id` route allows any authenticated partner to mutate
any report, regardless of which partner originally ingested it. For sensitive new
types (person location, custody status, medical state):

- Consider whether a `mutation_scope` restriction should be added to the adapter
  (e.g. only the originating source may patch certain fields)
- Document which fields are `IMMUTABLE_FIELDS` in your adapter — `id`, `source`,
  and `external_id` are always immutable; consider adding `ingested_at` and any
  field that affects identity resolution
- If a partner key is compromised and used for unauthorized mutations, the
  incident response procedure is: revoke the key in `api_partners`, then replay
  `audit_log` (filtering on `partner_id` = compromised source) to identify and
  reverse affected rows

### Bulk-read exposure

New entity types added to `GET /api/v1/reports` are immediately readable by any
partner with `reports:read` scope. For types that contain movement data
(locations over time, custody chains, hospital assignments):

- Cross-entity timeline joins via the public API enable bulk harvesting of
  person-movement data — a direct enablement vector for state-actor surveillance
  and trafficker targeting. This is not an abstract privacy concern; it is the
  specific threat the platform is designed to mitigate.
- Add `source` filtering so partners can only read back their own submissions by
  default, unless they hold a broader scope.
- **[RATIFY]** Recommended default: `reports:read` scope returns only the
  requesting partner's own rows. Cross-partner read access should require a
  separate elevated scope (proposed: `reports:read:all`) that must be added to
  Area 04 (Permissions + Partner Auth) scope table before it is granted to any
  partner. Do not use the proposed `reports:read:all` scope name in production
  until it has a corresponding entry in the Area 04 scope table and has been
  reviewed by the maintainer team.

---

## What does NOT need to change

The following are **not** touched when adding a new type:

- The four existing physical tables (`checkins`, `help_requests`, `help_offers`,
  `damaged_reports`) — additive migrations only, never alter existing tables
- `packages/canonical/index.mjs` enums for existing types — only add new ones
- `packages/permissions/` — partner scopes and RBAC are type-agnostic
- `audit_log` schema — all types share the same append-only log automatically
  via the RPCs; its column structure is fixed (migration 0016)
- `apps/hazlohoy/` — hazlohoy is a peer consumer via the API; it needs no
  changes unless it wants to display the new type in its UI

---

## Resumen (ES)

Este documento describe el proceso para agregar un nuevo tipo de entidad (o
subtipo) al HUB sin modificar el núcleo existente. El principio central es
**registry-as-code**: el archivo adaptador es el registro — no hay tabla de tipos
en la base de datos ni paso de generación de código.

Los cuatro artefactos requeridos son:

1. **Adaptador** en `packages/acl/adapters/{tipo}.ts` — valida el payload crudo
   del socio, enruta los campos PII, y devuelve una fila canónica tipada
2. **Caso en el dispatcher** `packages/acl/index.ts` — un `case` en el
   `switch(r.type)` que llama al adaptador
3. **Migración SQL** — tabla física con las columnas estándar de proveniencia
   (`source`, `ingested_at`, `created_at`, `hidden`, `external_id` si aplica),
   vista `public_{tipo}` que elimina todo PII, y — solo para tipos accesibles
   vía la API externa — actualización del array `v_allowed` en las tres RPC
   (`ingest_reports`, `patch_report`, `delete_report`) y del array `INGEST_TABLES`
4. **CODEOWNERS** — registro de los nuevos paths del adaptador y la migración

El ejemplo completo es **centros de acopio** (`collection_centers`): la tabla
física ya existe en `supabase/migrations/0014_collection_centers.sql` y hay
soporte de escritura interna en la migración 0018, pero `collection_centers`
**no está en la ruta de escritura externa** (`POST /api/v1/reports`). El archivo
adaptador `packages/acl/adapters/coleccion.ts` y la vista
`public_collection_centers` alineada con el patrón ACL de salida son lo que un
contribuidor crearía siguiendo esta guía — representan el estado objetivo
(north-star). La vista expone el contacto organizacional (único caso actual donde
`contact` es público), a diferencia de `public_help_offers` que lo elimina.

Las notas de seguridad cubren: análisis de falsos positivos de `fuzzyKey` antes
de cualquier fusión automática de registros de personas (con referencia a las
columnas reales de `audit_log`: `partner_id`, `resource_table`, `resource_id`,
`before`, `after`); consentimiento biométrico (PR #110, bloqueador P0); el
modelo de amenazas nombrado — **vigilancia estatal** y **traficantes de
personas** como actores que pueden abusar de datos de movimiento y ubicación —;
alcance de mutación entre proveedores; y riesgo de cosecha masiva de datos vía
la API pública, con la propuesta de un scope `reports:read:all` que requiere
aprobación en el Área 04.
