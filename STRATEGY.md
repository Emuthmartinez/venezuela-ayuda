---
name: Venezuela Ayuda
last_updated: 2026-06-28
---

# Venezuela Ayuda Strategy

## Target problem

After the June 2026 earthquake, relief data is fragmented across many independent
citizen sites and organizations: a report on one site never reaches another, there
is no shared source of truth, and sensitive personal and biometric data is
duplicated under inconsistent handling. Families searching for missing relatives and
responders coordinating aid can't assemble a complete, trustworthy picture — and
every new effort re-forks the data model instead of adding to a common one.

## Our approach

Be the central, open-source HUB that everyone pushes into and reads out of through
one canonical contract behind an anti-corruption layer — so the platform, not any
single site, owns the shared source of truth and its privacy. We win by making
providers, consumers, and new entity types **additive** (they plug in without forking
the backend), and by treating our own UI, **hazlohoy**, as just another consumer of
the same public APIs. Resilience is part of the bet: because the platform is open
source, anyone can fork and self-host it — a deliberate hedge against a single hub being
seized, censored, or taken offline.

## Who it's for

**Primary:** A Venezuelan affected by the earthquake — a relative searching for a
missing person, or someone who needs help. They're hiring Venezuela Ayuda (through
any frontend) to find their person or get the right help fast, with no account and on
a slow connection.

**Secondary — Provider & consumer organizations:** Relief orgs and citizen-site
builders. They're hiring the HUB to share and consume coordinated, trustworthy data
without rebuilding a backend or re-forking the model.

**Secondary — Open-source contributors:** Volunteer developers. They're hiring the
project to contribute meaningfully inside one bounded area without colliding with
everyone else.

## Key metrics

- **Resolution rate (north-star)** — % of help requests resolved (`help_requests`
  status → `RESOLVED`) and % of missing-person reports marked found (`checkins.found_at`
  set on a `LOOKING_FOR_SOMEONE` record — there is no `FOUND` enum), plus median
  time-to-resolution. Track **claimed vs. independently verified** resolutions
  separately: any partner can mark a report resolved, so an unverified count is gameable
  and can divert effort from real cases. Lagging, but the closest measure of human outcome.
- **Coordination breadth** — active providers pushing in the last 7 days + distinct
  consumer frontends reading the API. Lives in `audit_log` (`partner_id` + `occurred_at`)
  for write activity; consumer reads bypass the audit log and need API-layer analytics.
  "Meaningful coordination" = ≥3 independent providers **and** ≥2 consumer frontends not
  run by the core team — so a single-org pilot doesn't read as success.
- **Truth confidence** — % of entities with a resolved canonical state and a full event
  trace-back. **Contingent on the dedup/resolution engine** (cross-source identity
  resolution); not computable from today's schema until that engine writes a
  canonical-state field. Until then, proxy with "% of entities with ≥1 attributed event."
- **Data freshness** — median age of the latest event per active entity, and ingest
  latency. Lives in event timestamps. Tells us the picture is current enough to act on.
- **Contributor throughput** *(health indicator, not a primary metric)* — "good first
  work" issues picked up and PRs merged per area per week. Lives in GitHub. Watches the
  open-source engine; must not be optimized while resolution rate is flat.

## Tracks

### HUB core: canonical entities, events & derived truth

The data backbone — a minimal `type`+`subtype` entity model with a registry, the
ingest capability pipeline (normalize → dedup → moderate → commit), and a per-entity
event log that derives a traceable "level of truth."

_Why it serves the approach:_ a single canonical source of truth is the whole reason
the hub exists; everything else reads from it.

### Trust & safety

Privacy by default (contacts/PII never public, private storage + signed URLs),
explicit consent before any biometric/FR indexing, moderation, and the
provider-trust + permission model that governs who can read, write, and mutate what —
designed against a named threat model (state-actor surveillance, traffickers, and
malicious or compromised providers), not just accidental exposure. The depth — biometric
custody/retention, open-read-API exposure limits, hosting jurisdiction and legal-process
posture — lives in the Trust & Safety architecture area.

_Why it serves the approach:_ families only use it and partners only push into it if
it is demonstrably safe; in a missing-persons and biometric context, trust is the
product.

### Open APIs + reference consumer (hazlohoy)

The provider ingest channels and the consumer/external API (incl. `/api/desaparecidos`)
that every integrator builds on — with hazlohoy, in its own folder, as the reference
consumer that proves the API is complete.

_Why it serves the approach:_ "everyone pushes in, everyone reads out" only works if
the public contract is good enough to build a real UI on — so we build ours on it.

### Open-source contributability

The monorepo seams (frontend/backend separation, per-area packages), MIT licensing, a
maintainer team with per-area CODEOWNERS, CONTRIBUTING/SECURITY, and the lightweight
"how to add a type" process.

_Why it serves the approach:_ additive contribution without collisions is how a
volunteer-driven hub scales beyond its founders.

## Not working on

- A large upfront taxonomy/ontology — the type/subtype model starts as a minimal seed
  and grows by contribution.
- Owning or privileging the frontend — hazlohoy is just another consumer; no special
  internal path.
- A from-scratch fuzzy/cross-source dedup engine — it builds on existing dedup/FR
  work, it is not a rewrite.
- Heavy infrastructure (distributed rate-limiting, etc.) before a real abuse signal.
- Non-API ingest channels (e.g. an owned WhatsApp number) — north-star, not now.

## Marketing

**One-liner:** The shared, open-source data hub for Venezuela's earthquake response —
every effort pushes in, every frontend reads out, one trustworthy source of truth.

**Key message:** Stop re-forking the data. Push your reports to one canonical hub with
privacy and provenance built in, and read everyone's coordinated data back through an
open API — including the one our own app, hazlohoy, runs on.
