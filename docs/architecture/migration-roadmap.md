# Migration Roadmap — Today → North Star

How venezuela-ayuda moves from a single Next.js app to the [target architecture](./README.md)
**as small additive steps** — file moves and additive migrations, never a rewrite or a flag day.
Each milestone names what ships, which [area](./areas/) it belongs to, its dependencies, the
relevant PRs/issues (see [disposition](./pr-issue-disposition.md)), and an exit criterion.

> **Hard blockers — do not deploy publicly until these land:**
> - **M5 / PR #110** — FR biometric consent gate (`frIndexPerson` must check `fr_consent`). P0.
> - **M8** — an `MIT LICENSE` file at the repo root (open-source claim is invalid without it).
> - Never open/merge the Azure transparent-proxy branch `feat/originalcat-api-hospitalizados`.

## Dependency map

```mermaid
graph LR
    M1["M1 · Monorepo + hazlohoy folder<br/>Areas 01, 06"] --> M2["M2 · ACL adapters<br/>Area 02"]
    M1 --> M4["M4 · RBAC #97/#103<br/>Area 04"]
    M2 --> M3["M3 · Inbound hardening<br/>Areas 02, 07"]
    M4 --> M5["M5 · FR consent #110 (P0)<br/>Area 05"]
    M2 --> M6["M6 · entity_event_log + dedup proxy<br/>Areas 03, 07"]
    M2 --> M7["M7 · collection-centers + new domains<br/>Area 02"]
    M5 --> M8["M8 · Trust & Safety + governance<br/>Area 05, Repo"]
    M3 --> M8
    M6 --> NS["★ North star · Knowledge graph + LLM mapping<br/>Area 08"]
    M7 --> NS
    M8 --> NS
```

## Milestones

### M1 — Monorepo + `apps/hazlohoy/` (the first-step PR) · Areas 01, 06
**Ships:** a Turborepo/workspace config; the existing app moved to `apps/hub/`; the citizen UI
extracted to `apps/hazlohoy/`; `canonical.mjs` + `scripts/dedup-lib.mjs` consolidated into
`packages/canonical/` (delete the `src/lib/dedup.ts` drift). hazlohoy imports `packages/canonical`
and calls `POST/GET /api/v1/*` as a registered partner via `VA_PARTNER_ID` — no internal imports.
**Depends on:** nothing. **Schema:** none (pure file moves). **PRs/issues:** —.
**Exit:** both apps build under the workspace; hazlohoy reaches the API only over HTTP with `VA_PARTNER_ID`; no `apps/hazlohoy/**` import resolves into `apps/hub/`.

### M2 — Extract `buildRow()` → `packages/acl/` adapters · Area 02
**Ships:** `buildRow()` moved to `packages/acl/` with one adapter file per type
(`adapters/missing-person.ts`, `help-request.ts`, `help-offer.ts`, `damaged-building.ts`), plus a
test asserting an unknown type is rejected. The ingest RPC + `audit_log` stamping stay unchanged.
**Depends on:** M1. **Schema:** none. **PRs/issues:** #109 (report-record storage refactor — Adapt onto adapters).
**Exit:** every write still flows through one `buildRow()` entry point; adapters match the live `switch(type)` cases; tests green.

### M3 — Inbound request hardening on all routes · Areas 02, 07
**Ships:** the settled security PRs — Content-Type-before-rate-limit + streaming body caps on
`POST`/`PATCH /reports`, `classify`, `fr/check-duplicate`, `client-error`; CSP exact-host; PII-read fix.
Wire the existing `rateLimit()` to each new route as it is added.
**Depends on:** M2. **Schema:** none. **PRs/issues:** **Adopt** #119, #122, #124, #125, #117, #116, #115; **Adapt** #126, #118, #114, #104, #106.
**Exit:** no route accepts an oversized/mistyped body; rate-limit is checked after content validation everywhere.

### M4 — RBAC foundation · Area 04
**Ships:** **#97** RBAC schema (`permissions`/`roles`/`role_permissions`/`user_roles` + `user_permissions()`), with the migration typo fixed; **#103** field-level redaction layered as an additive migration on top; **close #96**. Move partner auth into `packages/permissions/` and **fix the `apiAuth.mjs` LRU `cache.clear()` overflow bug** (evict oldest 10%). Add `fr_vector`/`fr_consent` to `FORBIDDEN_FIELDS`.
**Depends on:** M1. **Schema:** additive (RBAC tables). **PRs/issues:** **Adapt** #97, #103; **Drop** #96; closes #31.
**Exit:** `/admin` routes authorize via `user_permissions()`; partner scopes and human roles resolve through one principal model; LRU no longer flushes wholesale.

### M5 — FR biometric consent (P0) + retention · Area 05
**Ships:** **#110** — `shouldIndexForFR` gate + `fr_consent` column; `frIndexPerson` never runs without explicit consent. A retention/deletion policy: hub stores a **match-signal, not raw embeddings**; purge on `found_at + N days` **[RATIFY N]**.
**Depends on:** M4 (`FORBIDDEN_FIELDS` includes `fr_vector`). **Schema:** additive (`fr_consent`). **PRs/issues:** **Adopt** #110 (P0); addresses #99, #127.
**Exit (deploy gate):** no public deployment occurs until this lands; history/read responses never expose `fr_vector`.

### M6 — Event-log increment + dedup proxy · Areas 03, 07
**Ships:** `entity_event_log` (`entity_id`, `entity_type`, `event_type`, `payload`, `actor`, `stamped_at`) as the per-entity ledger beside `audit_log`; a SQL "level-of-truth" replay query (`docs/queries/entity-history.sql`) reconstructing entity state; an **authenticated server-side dedup proxy** (`/api/v1/dedup`) replacing the browser→FastAPI call.
**Depends on:** M2. **Schema:** additive (`entity_event_log`). **PRs/issues:** #120 (dedupe auth proxy — Adopt); #80 (confidence+provenance — Adapt).
**Exit:** the timeline (missing→hospital→need→camp) is reconstructable for one entity; no browser calls FastAPI directly.

### M7 — Collection centers + new entity domains · Area 02
**Ships:** **collection centers as a new top-level type** (`coleccion`) via the [how-to-add-a-type](./how-to-add-a-type.md) process — adapter + `public_*` view + `(source, external_id)` idempotency + audit. Then the in-flight domains land through the same process: hospital supply/patients (#95, #71, #76–#81), unaccompanied minors (#47, #82), private cédula lookup (#11).
**Depends on:** M2. **Schema:** additive (per-type). **PRs/issues:** **Adapt** #95, #71, #82, #11; addresses #47, #63, #75–#81.
**Exit:** a new type is added without touching the core switch; collection centers carry full provenance.

### M8 — Trust & Safety hardening + governance · Area 05, Repo
**Ships:** the threat-model commitments — open-read-API exposure limits + access logging + bulk-fetch detection; per-key rate limits; cross-provider PATCH containment (trust tiers + `partner.source === report.source` guard + revoke/reversal); private buckets + signed URLs (#94, #70). Governance: the **`MIT LICENSE`** file, CODEOWNERS per area, a named `security@` disclosure contact **[RATIFY]**, and the partner-key issuance approver **[RATIFY]**.
**Depends on:** M3, M5. **PRs/issues:** **Adapt** #94; addresses #30, #70, #100, #101, #102, #111.
**Exit:** `LICENSE` present; bulk enumeration is logged and throttled; a compromised partner key cannot silently mass-mutate.

### ★ North star — Knowledge graph + LLM-assisted entity mapping · Area 08
**Ships (incrementally):** a flexible `attributes JSONB` sink on entities (new metadata with zero migration); the LLM normalization/mapping stage in ingest (extract → map/propose → confidence score); the graph projection over entities + associations; a `pgvector` embeddings layer; field-promotion ("crystallize" hot attributes into typed columns). All LLM output is **confidence-gated and human-reviewed** — propose, never auto-commit.
**Depends on:** M6, M7, M8. **See:** [Area 08](./areas/08-knowledge-graph-llm-mapping.md).
**Exit:** a new kind of information can enter, be auto-mapped, and link into the graph without a schema change — with a human confirming low-confidence merges.

## Resumen (ES)

Hoja de ruta de hoy a la estrella norte en pasos **aditivos** (movimientos de archivos y
migraciones aditivas, nunca una reescritura). **M1** monorepo + `apps/hazlohoy/`; **M2** adaptadores
ACL; **M3** endurecimiento de entrada (PRs de seguridad); **M4** RBAC (#97/#103, descartar #96);
**M5** consentimiento biométrico #110 (**bloqueador P0** antes de cualquier despliegue) + retención;
**M6** `entity_event_log` + proxy de dedup autenticado; **M7** centros de acopio como **nuevo tipo** +
dominios en vuelo (hospital, niños, cédula); **M8** endurecimiento de Trust & Safety + gobernanza
(archivo **`MIT LICENSE`**, CODEOWNERS, contacto de seguridad **[RATIFY]**). Estrella norte: grafo de
conocimiento + mapeo de entidades asistido por LLM ([Área 08](./areas/08-knowledge-graph-llm-mapping.md)),
siempre con revisión humana para baja confianza.
