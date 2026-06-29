# Area 03 — Event Traceability

## Purpose and Scope

Every humanitarian fact asserted into the HUB — a person reported missing, a
location update, a merge that links two reports to one individual, a retraction
— must be recoverable in the exact form it existed at any prior moment. This
area owns that guarantee.

Concretely, Area 03 is responsible for:

- The **append-only audit trail** that makes every mutation attributable and
  irreversible.
- The **longitudinal timeline** pattern: one canonical entity with traceable
  events across time, not N disconnected snapshots.
- The **"level of truth" derivation**: replaying the event record to reconstruct
  what was believed to be true about an entity at any past timestamp.
- The **association model**: typed, timestamped, provenanced edges that link
  events across entity boundaries (e.g. a missing-person report linked to a
  hospital admission).
- The **north-star increment**: `entity_event_log`, a first-class per-entity
  event ledger that will eventually replace `audit_log` as the primary
  traceability store.

Area 03 does **not** own the ingest pipeline, the ACL translation, or the RBAC
permission model. It is a purely downstream record of what Area 02 (ACL +
Ingest) wrote and what Area 04 (Permissions + Partner Auth) authorized. It
receives, not decides.

> **Note on spec vs. real column names.** The canonical spec (§6.2) uses
> placeholder column names (`id`, `old_data`, `new_data`, `changed_at`,
> `changed_by`). Those are spec placeholders. This document uses the
> authoritative column names from the live migration `0016_audit_log.sql`
> (`seq`, `before`, `after`, `occurred_at`, `partner_id`). When the spec and
> the migration diverge, the migration is ground truth.

---

## Worked Example: The Longitudinal Timeline

The canonical example that illustrates why this area exists:

> **Day 0** — Provider A (checkin on the hazlohoy citizen app) reports María
> Rodríguez, ID 12.345.678, as missing in Caracas.  
> **Day 2** — Provider B (NGO partner, source=`hospitalizado-api`) reports a
> patient "M. Rodríguez" admitted to Hospital 789 with traumatic injuries.  
> **Day 4** — A volunteer flags that María needs supply XYZ at Hospital 789.  
> **Day 7** — A relief coordinator marks her as relocated to Refugee Camp 123.

Without longitudinal traceability, these are **four disconnected data points**
in four potential rows across multiple sources. With it, they are **one entity**
(UUID `abc-123`) with a traceable event chain: `ingested` → `merged` →
`updated` (need) → `updated` (location). The "level of truth" at Day 3 is "at
Hospital 789, unresolved need" — recoverable by replaying events up to that
timestamp.

This is not optional complexity. A wrong identity merge here is a life-safety
bug: relief goes to the wrong person, or a real missing person is marked as
found. The audit trail is the mechanism for catching and reversing such errors.

---

## Where It Lives

```
MVP (today):
supabase/migrations/0016_audit_log.sql          ← live, append-only seed
supabase/migrations/0018_internal_writes_centers_delete.sql  ← adds DELETE action + collection_centers
supabase/migrations/0019_revoke_truncate_hardening.sql       ← revokes TRUNCATE; full revoke on audit_log for public roles
apps/hub/src/app/api/v1/reports/[id]/history/  ← public projection endpoint
apps/hub/src/lib/audit.mjs                      ← PII projection layer

Increment (target):
packages/event-log/                             ← new shared package
  ├── index.ts                                  ← query helpers, replay utilities
  ├── types.ts                                  ← EventType enum, EventRow types
  └── package.json

Migration:
supabase/migrations/XXXXXX_entity_event_log.sql
```

The `packages/event-log/` package does not exist yet. Until it does, all
traceability logic lives in `apps/hub/` migrations and route handlers. Creating
the package is the north-star increment trigger.

---

## Contract Exposed to Other Areas

### MVP (live today)

**Table: `audit_log`** — schema from migration `0016_audit_log.sql` (as written
in the real DDL; no CHECK constraint on `action`):

```sql
audit_log (
  seq            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  occurred_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  partner_id     UUID REFERENCES api_partners(id) ON DELETE SET NULL,
  source         TEXT,                  -- snapshot of partner source at write time
  action         TEXT NOT NULL,         -- 'CREATE' | 'UPDATE' (migration 0016)
                                        -- 'DELETE' added by migration 0018
                                        -- no CHECK constraint; text column
  resource_table TEXT NOT NULL,         -- 'checkins' | 'help_requests' | 'collection_centers' | ...
  resource_id    UUID NOT NULL,         -- FK to the affected row
  external_id    TEXT,                  -- partner's own ID, for trace-back
  before         JSONB,                 -- null on CREATE; full row snapshot (PII-internal)
  after          JSONB,                 -- null on DELETE; full row snapshot (PII-internal)
  request_id     TEXT,                  -- for correlation with HTTP logs
  ip             TEXT,                  -- service_role only
  user_agent     TEXT                   -- service_role only
)
```

Action values by RPC:
- `ingest_reports` (migrations 0016, 0018) → writes `'CREATE'`
- `patch_report` (migrations 0016, 0018) → writes `'UPDATE'`
- `delete_report` (migration 0018) → writes `'DELETE'`

There is no `CHECK` constraint on `action`. The column is `TEXT NOT NULL` — the
comment in migration 0018 explicitly notes this was intentional so `'DELETE'`
could be introduced without altering constraints.

Access rules enforced structurally in Postgres (not just by policy):

- `REVOKE UPDATE, DELETE ON audit_log FROM anon, authenticated` (migration
  0016) — immutability is a DB constraint, not an application convention.
- `REVOKE ALL ON TABLE audit_log FROM anon, authenticated` (migration 0019) —
  belt-and-suspenders; the history endpoint reads via `service_role`.
- `REVOKE TRUNCATE ON ALL TABLES IN SCHEMA public FROM anon, authenticated`
  (migration 0019) — closes the RLS gap where TRUNCATE bypasses row-level
  policies.
- `REVOKE EXECUTE ON FUNCTION ingest_reports, patch_report FROM PUBLIC` —
  only `service_role` can write into the audit chain.
- `seq GENERATED ALWAYS AS IDENTITY` — the ordering column cannot be forged
  or replayed out of order.

**Public projection** — `GET /api/v1/reports/:id/history`
(`apps/hub/src/app/api/v1/reports/[id]/history/route.ts`):

The `audit.mjs` layer (`apps/hub/src/lib/audit.mjs`) filters every
`before`/`after` snapshot through `FORBIDDEN_FIELDS` before exposure:

```js
// FORBIDDEN_FIELDS = [phone_private, contact, manage_token,
//                     risk_answers, ip, user_agent]
// Only VIEW_COLUMNS fields surface in public history diffs
```

No PII ever leaves the internal audit trail into the public API.

**Level-of-truth queries** (available today without new infrastructure).

Important: always include `resource_table` in the filter to avoid cross-joining
entity types that may share a UUID across tables in future migrations.

```sql
-- 1. Full event chain for an entity (chronological)
SELECT seq, occurred_at, source, action, after
FROM   audit_log
WHERE  resource_id    = '<entity_uuid>'::uuid
  AND  resource_table = '<table_name>'       -- e.g. 'checkins'
ORDER  BY seq ASC;

-- 2. State as of a given timestamp (level of truth at Day 3)
SELECT after
FROM   audit_log
WHERE  resource_id    = '<entity_uuid>'::uuid
  AND  resource_table = '<table_name>'
  AND  occurred_at   <= '2026-06-27T00:00:00Z'::timestamptz
ORDER  BY seq DESC
LIMIT  1;
```

This returns the most recent `after` snapshot for the entity up to the given
timestamp. Replaying the full chain returns the complete belief history.

### North Star: `entity_event_log`

Defined contract (migration not yet written):

```sql
entity_event_log (
  id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  entity_id    UUID NOT NULL,
  entity_type  TEXT NOT NULL,
  -- 'checkin' | 'desaparecido' | 'hospitalizado' | 'colecta' | 'coleccion'
  -- Note: 'oferta' is a wire-type subtype of 'checkin'; it shares the 'checkin'
  -- entity_type value in this table (maps to the checkins physical table).
  -- If oferta requires independent event-type tracking, a future migration
  -- can add it; document that decision explicitly when entity_event_log lands.
  event_type   TEXT NOT NULL,
  -- 'ingested' | 'updated' | 'merged' | 'split' | 'retracted' | 'resolved'
  -- | 'association_added' | 'association_removed'
  -- | 'confidence_upgraded' | 'confidence_downgraded' | 'human_reviewed'
  payload      JSONB NOT NULL,   -- event-specific fields (not full row snapshot)
  actor        TEXT NOT NULL,    -- partner source string OR user ID
  stamped_at   TIMESTAMPTZ NOT NULL DEFAULT now(),

  CONSTRAINT entity_event_log_entity_type_check
    CHECK (entity_type IN (
      'checkin','desaparecido','hospitalizado','colecta','coleccion'
    )),
  CONSTRAINT entity_event_log_event_type_check
    CHECK (event_type IN (
      'ingested','updated','merged','split','retracted','resolved',
      'association_added','association_removed','confidence_upgraded',
      'confidence_downgraded','human_reviewed'
    ))
)
```

> **`oferta` entity type:** `oferta` is a wire-type subtype that physically
> lands in the `checkins` table (it shares the `checkin` entity_type adapter).
> For the MVP `entity_event_log` schema, `oferta` events are recorded under
> `entity_type = 'checkin'` with a `payload.subtype = 'oferta'` field. If
> independent event tracking per subtype is later required, add a migration
> rather than expanding the CHECK array speculatively.

> **`resolved` events and gameability.** A `resolved` event from a single
> provider is a **claimed resolution**, not a verified one. The trust-weight
> layer (Area 05) is the gate: before any `resolved` event auto-publishes or
> triggers resolution-rate metrics, it must carry either multi-provider
> corroboration or a `human_reviewed` event from an independent reviewer.
> Distinguish `claimed_resolution` (one actor, no corroboration) from
> `verified_resolution` (corroboration_count ≥ 2 OR human_reviewed = true)
> in the resolution-rate north-star metric. See Area 05 for the trust-weight
> derivation.

When `entity_event_log` is built, it becomes the **primary** traceability
store. `audit_log` is retained for internal mutation auditing (before/after
row snapshots) but is no longer the public history surface.

The `packages/event-log/` package will export:

```typescript
// Replay all events for an entity, in order
replayEntityTimeline(entityId: UUID, asOf?: Date): Promise<EntityEvent[]>

// Derive current state from event chain
deriveEntityState(entityId: UUID, asOf?: Date): Promise<EntityState>

// Record a new event (called only from ingest RPCs, never from application code)
appendEvent(event: NewEntityEvent): Promise<void>
```

---

## MVP State (Today)

### What exists

1. **`audit_log`** (migration `0016_audit_log.sql`, live in production) — the
   seed event store. Every `INSERT`, `UPDATE`, and `DELETE` through
   `ingest_reports`, `patch_report`, and `delete_report` RPCs writes an atomic
   audit entry in the same transaction. No mutation can succeed without a
   corresponding audit row.

2. **`GET /api/v1/reports/:id/history`** — public history endpoint that reads
   `audit_log` ordered by `seq` and projects through the `audit.mjs` PII
   filter. This is the externally visible traceability surface today.

3. **`ingest_reports` RPC** (migrations `0016`, `0018`) — atomic plpgsql
   function: upserts to the entity table, then inserts to `audit_log` in the
   same transaction. `EXECUTE` granted only to `service_role`. As of migration
   0018, also handles `collection_centers` (simple INSERT, no upsert).

4. **`delete_report` RPC** (migration `0018`) — captures the `before` snapshot
   with a `FOR UPDATE` lock, deletes the row, and writes `action='DELETE'` to
   `audit_log` with `after=null`. Enables full row recovery from the `before`
   chain.

5. **Level-of-truth derivation** — the queries above work against `audit_log`
   today with no new infrastructure. See good-first-work Task A below.

### What is missing from MVP

- The `before`/`after` JSONB fields store **full row snapshots**, not
  structured events. This works but is not queryable by event type; you cannot
  ask "show me only merges" without scanning all payloads.
- There is no `entity_type` or `event_type` field in `audit_log` — cross-entity
  timeline queries require knowing which `resource_table` to look in.
- Associations (typed edges between entities) have no representation. The
  sightings table (`supabase/migrations/0009_sightings.sql`) is the closest
  analog but it is not a generic association model.
- Dedup-key match detection is an **offline cron** (`scripts/ingest.mjs
  --dedup`, run via GitHub Actions `ingest.yml`) — it is not in-transaction.
  `merge_suggested` events are emitted post-hoc by the dedup cron, not within
  `ingest_reports`. See the Mermaid diagram note below.

---

## Increment: `entity_event_log`

The increment adds a purpose-built table alongside `audit_log`, not replacing
it. Migration steps:

1. Create `entity_event_log` table (schema above) in a new migration.
2. Add an `appendEntityEvent()` call inside `ingest_reports` and
   `patch_report` RPCs — fired after the successful upsert, in the same
   transaction.
3. Create `packages/event-log/` with `replayEntityTimeline`,
   `deriveEntityState`, and the `EventType` enum.
4. Switch `GET /api/v1/reports/:id/history` to read from `entity_event_log`
   when available, falling back to `audit_log` for records pre-dating the
   migration.
5. Add a `GET /api/v1/entities/:id/timeline` route (new, cross-type) that
   queries `entity_event_log` by `entity_id` regardless of `entity_type` —
   this is the longitudinal timeline API that does not exist today. This
   route is internal-only at launch (see Key Decision 4).

**No streaming.** This increment does not introduce Kafka, Postgres logical
replication, or any async fan-out. All writes are synchronous within the RPC
transaction. Streaming is a future scaling concern.

---

## North Star

- `entity_event_log` is the sole traceability store; `audit_log` is demoted to
  internal forensic log.
- Association model: an `entity_associations` table with `(from_entity_id,
  from_entity_type, to_entity_id, to_entity_type, association_type, actor,
  stamped_at)` enables typed, timestamped, provenanced edges — the data model
  behind the longitudinal timeline worked example above.
- Level-of-truth derivation moves from raw JSONB replay to structured event
  projection: `deriveEntityState` becomes a typed function with domain semantics
  (e.g. a `resolved` event with verified corroboration supersedes all prior
  `updated` events on the `status` field).
- In-transaction dedup detection inside `ingest_reports`, replacing the offline
  cron model for `merge_suggested` emission.
- Integration with the Trust & Safety area (Area 05): `confidence_upgraded` /
  `confidence_downgraded` events feed the trust-weight scoring loop.
  `resolved` events require Area 05 corroboration signal before auto-publish.

---

## Key Decisions

### 1. `audit_log` stays as MVP seed, `entity_event_log` is the named increment

The current `audit_log` (migration `0016`) already provides append-only
before/after JSONB snapshots with a `GENERATED ALWAYS` sequence — structurally
immutable and attributable. It is live and proven. Replacing it now with a
full event-sourcing rewrite would be a flag-day migration with no benefit over
the additive increment.

The increment is **named and contracted** (schema above) so that parallel work
can proceed without blocking on implementation. This honors steering decision
SD3 (event traceability is a named first-class area).

### 2. Append-only is a structural constraint, not a policy

`REVOKE UPDATE, DELETE ON audit_log FROM anon, authenticated` is in migration
`0016` DDL. `REVOKE ALL ON TABLE audit_log FROM anon, authenticated` is in
migration `0019`. `REVOKE TRUNCATE ON ALL TABLES IN SCHEMA public` also lives in
`0019`, closing the RLS gap where TRUNCATE bypasses row-level policies. A
Postgres policy can be bypassed by a sufficiently privileged call; a `REVOKE`
cannot. This distinction matters in an open-source codebase where enforcement
must survive forks and configuration changes. The same principle will apply to
`entity_event_log` when it is created.

### 3. Auto-merge on fuzzyKey is conservative by design

The `dedup_key` (`fuzzyKey(name)`) stamped at ingest is the primary dedup
signal. A wrong identity merge in a missing-persons context is a life-safety
bug. The traceability layer must record **suggested merge** events, not
automatic merge facts. The rule:

- `dedup_key` match alone: emit `merge_suggested` event, route to human review.
- `dedup_key` match + matching cédula (national ID): auto-emit `merged` event
  (high-confidence key).
- All other cases: require human confirmation before a `merged` event is written.

This is enforced at the event-write level, not at the application level, so
that it cannot be bypassed by a new code path.

**[RATIFY]** Recommended default: conservative (human confirmation required
for all merges without a high-confidence key). Maintainer or a future council
review can lower the threshold once a false-positive rate analysis on a
representative Venezuelan-name sample is completed and documented.

### 4. Cross-entity timeline queries are internal-only at the API surface

The `entity_event_log` table has no per-key rate limit beyond the partner key
check. A `GET /api/v1/entities/:id/timeline` endpoint that joins across entity
types enables an adversary to reconstruct a person's movement history across
multiple relief providers by querying association events. This is a surveillance
risk in a context where state actors and traffickers are named threat actors
(see Threat Model below).

Rule: the public external API (Area 07) **never** exposes cross-entity timeline
joins. The `/timeline` route is internal-only (service-role or admin scope).
Partners may read single-entity history (`/reports/:id/history`) but not
cross-entity chains. Access logging and bulk-fetch detection (more than N
timeline queries per partner key per hour) must be implemented before any
timeline endpoint is exposed, even internally.

**[RATIFY]** Recommended default: cross-entity timeline is admin-scope only
until access logging + bulk-fetch detection is implemented. Maintainer sign-off
required before any relaxation.

### 5. Biometric events are match-signals, not raw embeddings

When the FR subsystem (Area 05 / dedup-fr) emits a face-match event that
contributes to an identity merge, the `entity_event_log` records a
`confidence_upgraded` event with `payload: { signal: "fr_match", score: 0.94 }`.
It does **not** store the embedding vector. The raw embedding lives in the FR
external service and is governed by FR data retention policy.

**[RATIFY]** The hub's event log must never store raw biometric vectors.
Recommended default: match-signal only in `entity_event_log`. Legal sign-off
required on the FR data retention window at the external service before any
public deployment of the FR feature.

### 6. `mutation_scope` on `api_partners` is a P0 gate before second partner onboarding

Cross-provider PATCH lets any partner with a write-scope key mutate any report
regardless of the original `source`. The `audit_log` captures the `before`
state so mutations are recoverable, but detection relies on human audit review.
Adding `mutation_scope TEXT DEFAULT 'own'` to `api_partners` (partner may only
patch rows where `source = partner.source` unless granted `mutation_scope='any'`
by a super-admin) is not a deferred "at scale" item — it is a prerequisite gate
before a **second** partner key is ever issued.

This is an MVP increment 2 item, alongside RBAC (PR #97). It is a schema
addition to `api_partners`, not a breaking change. The incident response
procedure (key revocation + event-chain reversal using `audit_log.before`
snapshots) must also be documented before second-partner onboarding.

**[RATIFY]** Recommended default: restrict PATCH to `source = partner.source`
unless partner holds explicit `mutation_scope='any'`. No second partner key
is issued until this column exists and the policy is enforced in `patch_report`.

---

## Mermaid Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Partner as Partner (source=ngo-a)
    participant API as POST /api/v1/reports
    participant ACL as packages/acl buildRow()
    participant RPC as ingest_reports RPC (service_role)
    participant Table as checkins / desaparecidos / ...
    participant AuditLog as audit_log (MVP)
    participant EventLog as entity_event_log (increment, not yet built)

    Partner->>API: POST batch [{type:desaparecido, name:María, ...}]
    API->>ACL: buildRow(raw, source="ngo-a")
    ACL-->>API: CanonicalRow {dedup_key:"mp:mariarodriguez", ...}
    API->>RPC: ingest_reports([row])
    RPC->>Table: UPSERT ON CONFLICT (source, external_id)
    RPC->>AuditLog: INSERT {action:'CREATE', after:row_snapshot, ...}
    Note over EventLog: entity_event_log does not exist yet (increment)
    RPC-->>API: {report_id: uuid, status: "upserted"}
    API-->>Partner: [{external_id, status:"upserted", report_id}]

    Note over Table,AuditLog: Day 2 — NGO-B reports same person at hospital

    Partner->>API: POST [{type:hospitalizado, name:M. Rodríguez, ...}]
    API->>RPC: ingest_reports([row])
    RPC->>Table: UPSERT (new row, different source)
    RPC->>AuditLog: INSERT {action:'CREATE', ...}
    Note over AuditLog: dedup_key match detection is OFFLINE (ingest.yml cron)
    Note over AuditLog: merge_suggested events are emitted post-hoc by the dedup cron,
    Note over AuditLog: NOT within ingest_reports. In-transaction dedup is a north-star increment.
```

---

## Risks and Blind Spots This Area Must Handle

### Threat Model: Named Actors

Before the operational risks, it is important to name the adversarial actors
this area's controls must hold against:

| Threat actor | Specific risk to traceability | Mitigation in this area |
|---|---|---|
| **State-actor surveillance** | Cross-entity timeline join exposes full movement history of individuals | `/timeline` internal-only; bulk-fetch detection; cross-entity join prohibition in public API (Key Decision 4) |
| **Traffickers / bad actors** | Querying history endpoints at volume to locate vulnerable persons | Per-key rate limit on `/history`; access logging; bulk-fetch alert |
| **Compromised or malicious partner key** | Partner deliberately overwrites correct location data via PATCH to hide a person; relies on audit trail recovery being slow | `mutation_scope='own'` prevents cross-source mutation (Key Decision 6); `before` snapshots enable reversal; key revocation procedure (RBAC, Area 04) |
| **Malicious identity merge** | False `merged` event collapses two real persons into one, causing relief to be delivered to the wrong location | Conservative merge policy (Key Decision 3); `merge_suggested` requires human confirmation for all non-cédula merges |

### 1. `fuzzyKey` false-positive rate is unknown — life-safety risk

`fuzzyKey` (in `scripts/dedup-lib.mjs`, migrating to
`packages/canonical/dedup.mjs`) normalizes accent marks, strips stopwords, and
sorts tokens. It does **not** incorporate geographic cell or national ID. A name
like "Juan García" has a non-trivial collision rate in a Venezuelan population
dataset.

**Required before any scale-up:** a false-positive analysis on a representative
sample of Venezuelan personal names. Until this analysis exists, all
fuzzy-key-based merges must be `merge_suggested` events requiring human
confirmation, never automatic `merged` events. The review console at
`/deduplicar` is the human gate.

### 2. Cross-provider PATCH enables silent mutation of another provider's records

See Key Decision 6 above. Adding `mutation_scope` to `api_partners` is a
**P0 gate before issuance of any second partner key**, not a deferred
"at scale" concern. The `audit_log.before` chain enables reversal; the
`mutation_scope` column prevents unauthorized mutation from occurring in the
first place.

### 3. The public `audit_log` projection does not include `event_type`

Today's `GET /api/v1/reports/:id/history` returns a sequence of before/after
diffs with no semantic label. A consumer cannot distinguish an initial ingest
from a partner update from an admin correction. This limits the utility of the
history endpoint for external partners. The `entity_event_log` increment
resolves this by adding structured `event_type` labels.

### 4. No bulk-fetch detection on the history endpoint

`GET /api/v1/reports/:id/history` is authenticated but has no per-key rate
limit beyond the global 120 req/min by IP. A compromised partner key can
harvest the history of thousands of entity records in minutes, reconstructing
person-movement timelines. This is a surveillance risk targeting state actors
and traffickers.

**Required before any public partner onboarding:** per-key rate limiting on the
history endpoint (separate from the collection read limit), access logging to
`audit_log` or a dedicated access log table, and bulk-fetch detection (alerting
when a single key exceeds N history requests per hour).

### 5. `before`/`after` in `audit_log` contain raw PII

The `audit.mjs` projection layer (`FORBIDDEN_FIELDS` filter) prevents PII from
reaching the public history API. But `audit_log.before`/`after` in the database
contain full row snapshots including `phone_private`, `manage_token`, and
`risk_answers`. Any accidental grant of `SELECT ON audit_log` to a non-service
role would be a PII breach.

Mitigations already in place: `REVOKE ALL ON TABLE audit_log FROM anon,
authenticated` in migration `0019`. Future hardening: column-level `REVOKE
SELECT(before, after) FROM authenticated` as an additional belt-and-suspenders
layer.

### 6. Human merge confirmation path must route through the authenticated proxy

The human merge review console at `/deduplicar` drives `merge_suggested →
merged` confirmations. `dedupeApi.ts` currently calls the FastAPI dedup service
directly from the browser without an authenticated server-side proxy. This means
the merge decision surface is exposed to unauthenticated or under-authenticated
actors, and a `human_reviewed` event could be injected without proper partner
attribution.

**Dependency on Area 07:** the `merge_suggested → merged` confirmation flow
must route through the `/api/v1/dedup` authenticated proxy route (to be
created as part of the `dedupeApi.ts` fix in Area 07) before `merged` events
can be considered authoritative. This is a prerequisite for treating the dedup
review console as a trusted event source.

### 7. Adoption / cold-start dependency

The longitudinal timeline guarantees in this area are only meaningful if data
is actually flowing. A timeline with zero providers writing to it proves
nothing. The value of `entity_event_log` and the accuracy of the
resolution-rate north-star metric are contingent on at least one anchor
provider actively ingesting.

**[RATIFY/strategy]** The identity of the first 1–2 anchor providers and their
incentive to push data to the hub must be decided at the governance level before
any public launch. Cross-reference the anchor-provider decision with Area 02
(ACL + Ingest) governance docs and STRATEGY.md.

---

## Good-First-Work Pickup Tasks

**Task A (zero new infrastructure, demonstrable in one PR):**

Write `docs/architecture/queries/entity-history.sql` — a commented SQL file
with the level-of-truth replay query and an annotated worked example using the
María Rodríguez longitudinal timeline. Include:

```sql
-- 1. Full event chain for an entity (chronological)
-- Always filter by resource_table to avoid cross-joining entity types
-- that may share a UUID across tables in future migrations.
SELECT seq, occurred_at, source, action, after
FROM   audit_log
WHERE  resource_id    = '<entity_uuid>'::uuid
  AND  resource_table = 'checkins'        -- substitute target table
ORDER  BY seq ASC;

-- 2. State as of a given timestamp (level of truth at Day 3)
SELECT after
FROM   audit_log
WHERE  resource_id    = '<entity_uuid>'::uuid
  AND  resource_table = 'checkins'
  AND  occurred_at   <= '2026-06-27T00:00:00Z'::timestamptz
ORDER  BY seq DESC
LIMIT  1;
```

This proves the concept works against live data with no migration, and serves
as the reference for the `deriveEntityState` function in `packages/event-log/`.

**Task B (first migration, additive only):**

Write the `entity_event_log` migration. Use the schema above. Add the table,
the `CHECK` constraints (note: use simple `IN (literal1, literal2, ...)` — no
subqueries; PostgreSQL CHECK constraints cannot contain subqueries),
`REVOKE`/`GRANT` lines mirroring `audit_log` hardening
(`0019_revoke_truncate_hardening.sql`), and an index on
`(entity_id, stamped_at)` for timeline replay. Do not wire it to the RPCs
yet — the schema landing unblocks parallel TypeScript work in
`packages/event-log/`.

**Task C (fix the auto-merge safety gap):**

Add a test in `scripts/dedup-lib.test.mjs` that asserts that two people with
the same common Venezuelan name but different cédulas produce a
`merge_suggested` verdict rather than an automatic `merged` verdict. This test
can be written before the `entity_event_log` increment lands and documents the
required behavior for future implementors.

**Task D (MVP increment 2, P0 gate):**

Add `mutation_scope TEXT NOT NULL DEFAULT 'own'` to `api_partners` in a new
additive migration. Update `patch_report` RPC to reject patches where
`p_source != (SELECT source FROM api_partners WHERE id = p_partner)`
unless `mutation_scope = 'any'`. Write an audit trail entry that records when
a partner attempts an out-of-scope mutation (action `'MUTATION_SCOPE_DENIED'`
or equivalent) for incident response. This task blocks issuance of any second
partner key.

---

## Dependencies on Other Areas

| This area depends on | Dependency |
|----------------------|------------|
| **Area 01 — Canonical Contract** | `packages/canonical/dedup.mjs` provides `fuzzyKey(name)` — the dedup key stamped on every entity at ingest. The canonical enum types (`CHECKIN_STATUS`, `entity_type` values) constrain the `entity_type` CHECK in `entity_event_log`. |
| **Area 02 — ACL + Ingest** | `ingest_reports`, `patch_report`, and `delete_report` RPCs are the only callers of `appendEntityEvent()`. Area 02 owns the write path; Area 03 is a downstream subscriber. Area 03 must not introduce a new write path that bypasses Area 02. The anchor-provider adoption decision also lives in Area 02 governance. |
| **Area 04 — Permissions + Partner Auth** | `actor` field in `entity_event_log` is the `source` string from `api_partners` (stamped by Area 04's auth layer). The human reviewer ID (for `human_reviewed` events) comes from the `reviewer_emails` / RBAC user model. The `mutation_scope` field (Key Decision 6) is an `api_partners` column owned by Area 04. |
| **Area 05 — Trust & Safety** | Confidence-scoring events (`confidence_upgraded`, `confidence_downgraded`) feed the trust-weight derivation. Area 05 reads from `entity_event_log`; Area 03 provides the event log API. Area 05 is also the gate for `resolved` event auto-publish — a claimed resolution from a single actor must not surface as verified until Area 05's corroboration signal clears. |
| **Area 07 — External Consumer API** | The `/api/v1/reports/:id/history` endpoint exposes a projected view of `audit_log`. When `entity_event_log` lands, Area 07 switches to reading from it. Area 03 must maintain backward compatibility on the public projection. Area 07 also owns the `/api/v1/dedup` authenticated proxy fix that is a prerequisite for trustworthy `merged` events from the `/deduplicar` review console. |

---

## Resumen (ES)

El Área 03 — Trazabilidad de Eventos — garantiza que cada hecho humanitario
ingresado al HUB puede recuperarse exactamente tal y como existía en cualquier
momento anterior.

**Hoy (MVP):** la tabla `audit_log` (migración `0016_audit_log.sql`) es el
almacén de eventos semilla: append-only, con snapshots `before`/`after` en
JSONB, inmutable a nivel de base de datos (`REVOKE UPDATE, DELETE` estructural
en 0016; `REVOKE ALL` sobre `audit_log` y `REVOKE TRUNCATE` global en 0019).
Los valores reales de `action` son `'CREATE'` (migraciones 0016/0018),
`'UPDATE'` (0016/0018) y `'DELETE'` (0018, añadido por `delete_report`). No
existe constraint `CHECK` sobre la columna `action` — es `TEXT NOT NULL`.
El endpoint `GET /api/v1/reports/:id/history` expone una proyección pública
filtrada por PII vía `audit.mjs`.

**Ejemplo longitudinal:** María Rodríguez, reportada como desaparecida el Día 0
por el Proveedor A, encontrada en el Hospital 789 el Día 2 por el Proveedor B,
con necesidad de suministro XYZ el Día 4, y reubicada en el Campamento 123 el
Día 7 — debe ser UNA entidad con cadena de eventos trazable, no cuatro reportes
desconectados. Eso es lo que este área garantiza.

**Incremento norte:** `entity_event_log` — una tabla de eventos por entidad con
`entity_id`, `entity_type`, `event_type` (ingested / merged / retracted /
resolved / etc.), `payload` estructurado, `actor` y `stamped_at`. Cuando exista,
será el almacén primario de trazabilidad. La detección de coincidencia de
`dedup_key` es actualmente un cron offline (`ingest.yml`) — los eventos
`merge_suggested` se emiten post-hoc, NO dentro de la transacción de
`ingest_reports`. La detección en-transacción es un incremento norte.

**Actores de amenaza nombrados:** vigilancia estatal (riesgo de reconstruir
historial de movimiento por joins de línea de tiempo cruzada), traficantes
(consultas masivas al historial de entidades), y proveedores comprometidos
(mutación silenciosa de registros ajenos via PATCH). Los controles concretos son:
timeline cruzada solo con permisos de administrador, `mutation_scope='own'`
(P0 antes de emitir una segunda clave de socio), y reversión por cadena `before`.

**Riesgos críticos:**
- La tasa de falsos positivos de `fuzzyKey` es desconocida — una fusión
  incorrecta de identidades es un error de seguridad vital.
- El PATCH cross-proveedor es una puerta de P0 que requiere `mutation_scope`
  en `api_partners` antes de emitir una segunda clave de socio.
- Los eventos `resolved` de un solo actor son resoluciones **reclamadas**, no
  verificadas; el Área 05 es la puerta de corroboración.
- La ruta de confirmación de fusiones en `/deduplicar` debe pasar por el proxy
  autenticado `/api/v1/dedup` (Área 07) antes de que los eventos `merged`
  puedan considerarse autoritativos.
- El valor del timeline longitudinal depende de que al menos un proveedor ancla
  esté ingiriendo datos activamente — decisión **[RATIFY/strategy]** pendiente
  de gobernanza.
- Los datos biométricos (FR) solo se registran como señal de coincidencia
  (`fr_match score`), nunca como vector crudo.

**Tarea inicial:** escribir `docs/architecture/queries/entity-history.sql` con
la consulta de "nivel de verdad" y el ejemplo de María Rodríguez — demuestra el
concepto con infraestructura existente, sin nueva migración.
