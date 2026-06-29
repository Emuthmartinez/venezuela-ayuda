# Venezuela Ayuda HUB — Architecture Documentation

**Status:** canonical target, June 2026.
**Root routers:** [ARCHITECTURE.md](../../ARCHITECTURE.md) (EN) · [ARQUITECTURA.md](../../ARQUITECTURA.md) (ES) — this folder is the per-area expansion of those.
**North-star metric:** resolution rate (claimed vs. independently verified — see [STRATEGY.md](../../STRATEGY.md)).

---

## Purpose of this folder

This folder is the authoritative architecture reference for the Venezuela Ayuda HUB. It is written for:

- **New contributors** — read the [reading order](#reading-order-for-new-contributors) below; you can start work in one area without reading everything.
- **Maintainers** — every decision that requires sign-off is marked **[RATIFY]** inline in the relevant area doc.
- **Partner integrators** — start with [07 External Consumer API](./areas/07-external-consumer-api.md).

The HUB is a centralized, open-source humanitarian data platform. Its single responsibility is to be the shared source of truth that every reporting organization pushes into and every consuming frontend reads out of, through one canonical contract behind an anti-corruption layer. hazlohoy, the citizen UI, is a peer consumer of the same public API — not a privileged client.

---

## Mermaid — system-at-a-glance

```mermaid
graph TD
    subgraph consumers["Consumers (peer, equal)"]
        HLH[apps/hazlohoy<br/>citizen UI]
        EXT[External Partner<br/>NGO / gov API client]
    end

    subgraph hub["apps/hub — Platform Core"]
        API["/api/v1/*<br/>versioned HTTP surface"]
        ACL["packages/acl<br/>buildRow() + adapters"]
        PERM["packages/permissions<br/>RBAC + partner auth"]
        CAN["packages/canonical<br/>enums + fuzzyKey"]
        INGEST["ingest_reports RPC<br/>(atomic mutation + audit)"]
        AUDIT["audit_log<br/>append-only event seed"]
        VIEWS["public_* views<br/>PII firewall (outbound ACL)"]
    end

    subgraph db["Supabase / Postgres"]
        T1[checkins]
        T2[help_requests]
        T3[help_offers]
        T4[damaged_reports]
        T5[collection_centers]
        AP[api_partners]
        AL[audit_log]
    end

    HLH -- "Bearer {VA_PARTNER_KEY}" --> API
    EXT -- "Bearer partner_key" --> API
    API -- "checkPartnerKey()" --> PERM
    API -- "buildRow(raw, source)" --> ACL
    ACL -- "CanonicalRow" --> INGEST
    INGEST -- "atomic upsert + audit" --> T1
    INGEST --> T2
    INGEST --> T3
    INGEST --> T4
    INGEST --> AL
    API -- "SELECT from" --> VIEWS
    VIEWS -- "filters PII" --> T1
    VIEWS --> T2
    VIEWS --> T3
    VIEWS --> T4
    PERM -- "key_hash lookup" --> AP
    ACL --> CAN
    PERM --> CAN
```

> **VA_PARTNER_ID** is the partner's UUID row in `api_partners`. **VA_PARTNER_KEY** is the bearer token it holds (the value in the `Authorization` header). These are distinct: the ID identifies the partner record; the key authenticates each request.

---

## Files in this folder

| File | Description |
|------|-------------|
| **README.md** *(this file)* | Bilingual index, system-at-a-glance diagram, reading order, folder map |
| [areas/01-canonical-contract.md](./areas/01-canonical-contract.md) | `packages/canonical/` — shared enums, constants, `fuzzyKey`; the single contract all packages import |
| [areas/02-acl-ingest.md](./areas/02-acl-ingest.md) | `packages/acl/` + ingest RPC — inbound anti-corruption layer, `buildRow()` dispatcher, per-type adapters, outbound `public_*` view firewall |
| [areas/03-event-traceability.md](./areas/03-event-traceability.md) | `audit_log` (MVP) → `entity_event_log` (north-star); level-of-truth derivation; longitudinal entity timeline |
| [areas/04-permissions-partner-auth.md](./areas/04-permissions-partner-auth.md) | RBAC (PR #97 schema), partner key auth (`api_partners`), scope matrix, field redaction (PR #103), LRU cache fix, mutation-scope limits |
| [areas/05-trust-and-safety.md](./areas/05-trust-and-safety.md) | Threat model (state-actor surveillance, traffickers, compromised providers); fuzzy dedup safety; FR biometric consent & retention; rate limiting; incident response |
| [areas/06-hazlohoy-consumer-app.md](./areas/06-hazlohoy-consumer-app.md) | `apps/hazlohoy/` — citizen UI as a peer partner; extraction from hub internals; `VA_PARTNER_ID` / `VA_PARTNER_KEY` auth model |
| [areas/07-external-consumer-api.md](./areas/07-external-consumer-api.md) | `apps/hub/src/app/api/v1/` — versioned HTTP surface; endpoint table; OpenAPI contract; rate limits; Azure proxy branch disposition |
| [areas/08-knowledge-graph-llm-mapping.md](./areas/08-knowledge-graph-llm-mapping.md) | `attributes` JSONB + LLM normalize stage + entity graph (provenanced, confidence-weighted edges) + `pgvector`; new entities/metadata self-map, human-confirmed |
| [current-state-and-gaps.md](./current-state-and-gaps.md) | As-is inventory of all 6 subsystems + concrete gaps to the target |
| [current-state-baseline.md](./current-state-baseline.md) | The previous root `ARCHITECTURE.md` (as-is backend description), preserved verbatim |
| [migration-roadmap.md](./migration-roadmap.md) | M1–M8 + north star; what ships per milestone, dependencies, PR/issue mapping |
| [how-to-add-a-type.md](./how-to-add-a-type.md) | The lightweight extension process, worked end-to-end with collection centers |
| [pr-issue-disposition.md](./pr-issue-disposition.md) | Adopt/Adapt/Defer/Drop for every open PR + issue |

---

## The 8 platform areas

This README documents 8 platform areas. The canonical spec names 6 ownership areas; **Trust & Safety (05)** was added as a cross-cutting area during review (humanitarian safety + threat model), and **Knowledge Graph & LLM Mapping (08)** is the north-star extensibility area. Each spans or extends the others rather than owning a single package.

Each area has one folder or package, one exposed contract, and a **good first work** item that a new contributor can pick up cold.

| # | Area | Package / Folder | Good first work |
|---|------|-----------------|-----------------|
| 01 | Canonical Contract | `packages/canonical/` | Move `src/lib/canonical.mjs` + `scripts/dedup-lib.mjs` into the package; update import paths; delete `src/lib/dedup.ts` |
| 02 | ACL + Ingest | `packages/acl/` + `apps/hub/src/app/api/v1/reports/` | Extract the `help_request` case from `buildRow()` in `src/lib/ingest.mjs` into `packages/acl/adapters/help-request.ts`; add a unit test that rejects unknown types |
| 03 | Event Traceability | `apps/hub/supabase/migrations/` + future `packages/event-log/` | Write `docs/queries/entity-history.sql` — an `audit_log` replay query that reconstructs entity state at any timestamp |
| 04 | Permissions + Partner Auth | `packages/permissions/` + RBAC migrations | (1) Fix the `apiAuth.mjs` LRU overflow bug: replace `cache.clear()` with an eviction loop removing the oldest 10% of entries. (2) Add a provider-source guard to the `patch_report` RPC: reject PATCH if the requesting partner's `source` does not match the row's `source` column (mutation-scope limit). |
| 05 | Trust & Safety | Cross-cutting (no single package) | Document the `fuzzyKey` false-positive analysis gap; draft the FR biometric retention policy for maintainer sign-off **[RATIFY]** |
| 06 | hazlohoy Consumer App | `apps/hazlohoy/` | Create `apps/hazlohoy/` by moving the existing hazlohoy UI source; wire all API calls through `POST /api/v1/reports` with `VA_PARTNER_KEY` (partner row `VA_PARTNER_ID` in `api_partners`) |
| 07 | External Consumer API | `apps/hub/src/app/api/v1/` | Add a server-side proxy route at `GET /api/v1/dedup` inside `apps/hub` that calls the FastAPI dedup service with authenticated server credentials — the current `src/lib/dedupeApi.ts` calls FastAPI directly from the browser, which is a security gap |
| 08 | Knowledge Graph & LLM Mapping | `packages/acl/` + `packages/canonical/` + migrations | Add `attributes JSONB` + an `entity_associations` table and a read-only "neighbors of entity X" query — the graph proof-of-concept with zero LLM dependency |

---

## Key settled decisions (do not relitigate)

These are maintainer steering decisions recorded in the canonical spec. Area docs expand on each one; they are summarised here for orientation.

1. **Start small on types.** No upfront taxonomy, no DB type-registry table. One adapter file per type in `packages/acl/adapters/` is the registration. See [01 Canonical Contract](./areas/01-canonical-contract.md) and [02 ACL + Ingest](./areas/02-acl-ingest.md).

2. **Monorepo now.** `apps/hub/` (existing Next.js 16 app renamed) + `apps/hazlohoy/` (first extraction step) + `packages/{canonical,acl,permissions}/`. Zero schema changes for steps 1–5. See [decisions/monorepo-layout.md](../../ARCHITECTURE.md).

3. **hazlohoy is a peer consumer.** It authenticates as a registered partner via `VA_PARTNER_ID` (UUID in `api_partners`) and calls only `/api/v1/*`. No privileged internal import path. If hazlohoy needs a new capability, the capability is added to the API surface. See [06 hazlohoy Consumer](./areas/06-hazlohoy-consumer-app.md).

4. **Event traceability is a named first-class area.** `audit_log` (migration 0016, append-only, before/after JSONB) is the live seed. `entity_event_log` is the defined north-star increment. Level-of-truth derivation is trust-weighted: `provider_trust × event_confidence × corroboration` → high-confidence claims auto-publish; low/mixed confidence escalates to human review. Confidence is tracked per-claim/per-field. See [03 Event Traceability](./areas/03-event-traceability.md) for the full algorithm.

5. **RBAC: merge PR #97, close PR #96, layer PR #103.** PR #97's 4-table schema (`permissions`, `roles`, `role_permissions`, `user_roles` + `user_permissions()` SQL function) is the structural winner. PR #96 is incompatible. PR #103 field redaction is additive on top. See [04 Permissions + Partner Auth](./areas/04-permissions-partner-auth.md).

6. **FR consent is a P0 blocker.** PR #110 (`shouldIndexForFR` gate + `fr_consent` column) must merge before any public deployment. `frIndexPerson` must never be called without explicit per-record consent. See [05 Trust & Safety](./areas/05-trust-and-safety.md).

7. **Collection centers are a new top-level entity type.** The `collection_centers` table and `public_collection_centers` view already exist (migration 0014). What is missing is an external ingest API path: no partner-facing endpoint, no `external_id`/upsert idempotency, no `dedup_key`. The **[RATIFY]** decision is whether to extend `ingest_reports` RPC to support external-partner writes for collection centers and add `external_id` + upsert idempotency. The new adapter (`packages/acl/adapters/collection-center.ts`) is the MVP step; the required migration is additive (adding an `external_id` column), not a table creation. **[RATIFY: maintainer to confirm whether external partner writes to collection centers are in scope before adapter is authored.]** See [decisions/entity-model.md](./areas/01-canonical-contract.md).

8. **The Azure proxy branch must never merge.** `feat/originalcat-api-hospitalizados` has 7 catch-all routes that bypass all auth, ACL, and audit. See [07 External Consumer API](./areas/07-external-consumer-api.md).

9. **License: MIT.** The LICENSE file is missing from the repository and must be added before any open-source claim. **[RATIFY: confirm MIT is the intended license; default recommendation is MIT.]** See [decisions/mvp-vs-north-star.md](./migration-roadmap.md).

---

## Open human/legal decisions (items marked [RATIFY])

These items appear **[RATIFY]** inline in the relevant area docs and require explicit maintainer or legal sign-off before the recommended default is treated as settled.

| Item | Recommended default | Area doc |
|------|---------------------|----------|
| MIT LICENSE file | Add `LICENSE` with MIT text | [decisions/mvp-vs-north-star.md](./migration-roadmap.md) |
| FR biometric data retention window | Store match-signal only (not raw embedding); deletion endpoint required; 90-day retention pending legal review | [05 Trust & Safety](./areas/05-trust-and-safety.md) |
| `fuzzyKey` false-positive analysis before scale-up | Commission analysis before any auto-merge goes beyond high-confidence cédula keys; wrong identity merge is a life-safety bug | [05 Trust & Safety](./areas/05-trust-and-safety.md) |
| Collection centers external ingest API | Extend `ingest_reports` RPC + add `external_id` column (additive migration); new ACL adapter `packages/acl/adapters/collection-center.ts` | [decisions/entity-model.md](./areas/01-canonical-contract.md) |
| Partner key issuance authority | Named human approver required; no automated issuance | [04 Permissions + Partner Auth](./areas/04-permissions-partner-auth.md) |
| Security disclosure policy | Named maintainer email + 90-day coordinated disclosure window | [05 Trust & Safety](./areas/05-trust-and-safety.md) |
| CLA requirement for external contributors | DCO sign-off (Developer Certificate of Origin) as the minimum; CLA optional | [05 Trust & Safety](./areas/05-trust-and-safety.md) |
| Anchor providers and cold-start incentive | First 1–2 named NGO/gov partners; incentive to be defined by maintainer | [07 External Consumer API](./areas/07-external-consumer-api.md) |

---

## Reading order for new contributors

**If you are contributing to one specific area**, jump directly to that area doc (numbered 01–08 above). Each area doc names its exposed contract, its good-first-work item, and its dependencies — you do not need to read the other areas first.

**If you are orienting to the whole platform for the first time**, read in this order:

1. [STRATEGY.md](../../STRATEGY.md) — the "why": north-star metric (resolution rate, claimed vs. independently verified), who the platform is for, the open-source anti-seizure resilience bet.
2. This file (README.md) — the "what": system overview, areas, settled decisions.
3. [decisions/mvp-vs-north-star.md](./migration-roadmap.md) — the "when": what is built today vs. what is named-but-not-scheduled; migration path step by step.
4. [decisions/monorepo-layout.md](../../ARCHITECTURE.md) — the "where": annotated folder tree, what moves where.
5. [decisions/entity-model.md](./areas/01-canonical-contract.md) — the "what data": six entity types, provenance fields, how to add a new type.
6. [02 ACL + Ingest](./areas/02-acl-ingest.md) — the "how data enters": `buildRow()`, adapters, ingest RPC, outbound PII firewall.
7. [03 Event Traceability](./areas/03-event-traceability.md) — the "how data is traced": `audit_log` today, `entity_event_log` north-star, level-of-truth derivation.
8. [04 Permissions + Partner Auth](./areas/04-permissions-partner-auth.md) — the "who can do what": RBAC + partner scopes.
9. [05 Trust & Safety](./areas/05-trust-and-safety.md) — the "what can go wrong": threat model, humanitarian safety, FR consent.
10. [06 hazlohoy Consumer](./areas/06-hazlohoy-consumer-app.md) and [07 External Consumer API](./areas/07-external-consumer-api.md) — the "how consumers see it".

**Cross-references use relative paths.** Where a real file, table, or endpoint is cited, it is named explicitly (e.g. `src/lib/ingest.mjs`, `supabase/migrations/0016_audit_log.sql`, `POST /api/v1/reports`).

---

## Entity model — quick reference

A single canonical entity has a longitudinal timeline and associations. Example: a person reported missing by provider A on day X → found in hospital 789 on day Y by provider B → needs supply XYZ → in refugee camp 123. This is ONE person entity, traceable event-by-event — not four separate reports. Identity resolution (`dedup_key`, FR, cédula) is the linking core.

| Type | Physical table | `public_*` view | ACL adapter |
|------|---------------|-----------------|-------------|
| `missing_person` | `checkins` | `public_checkins` | `packages/acl/adapters/missing-person.ts` |
| `checkin` | `checkins` (subtype via `status`) | `public_checkins` | `packages/acl/adapters/checkin.ts` |
| `help_request` | `help_requests` | `public_help_requests` | `packages/acl/adapters/help-request.ts` |
| `help_offer` | `help_offers` | `public_help_offers` | `packages/acl/adapters/help-offer.ts` |
| `damaged_building` | `damaged_reports` | `public_damaged_reports` | `packages/acl/adapters/damaged-building.ts` |
| `collection_center` (NEW top-level **[RATIFY]**) | `collection_centers` (existing, migration 0014) | `public_collection_centers` (existing) | `packages/acl/adapters/collection-center.ts` |

These type names are the live wire values handled by `buildRow()` in `src/lib/ingest.mjs`. `INGEST_TABLES = ["checkins", "help_requests", "help_offers", "damaged_reports"]` is the authoritative table list for batch upserts.

How to add a new type: (1) add `packages/acl/adapters/{new-type}.ts`; (2) add a `case` to the `switch(type)` dispatcher in `packages/acl/index.ts`; (3) add the migration (physical table or subtype column + `public_{newtype}` view). No registry table. The adapter file is the registration.

---

## Known gaps addressed in these docs

The following issues surfaced during architecture review are addressed in the area docs. None of them are dropped.

| Gap | Severity | Area doc |
|-----|----------|----------|
| `apiAuth.mjs` `cache.clear()` on overflow — evicts all keys; should evict oldest 10% | Bug | [04 Permissions + Partner Auth](./areas/04-permissions-partner-auth.md) |
| Cross-provider PATCH lets any partner mutate any report — needs provider-source guard on `patch_report` RPC + mutation-scope limits + incident response (key revoke + reversal) | Security | [04 Permissions + Partner Auth](./areas/04-permissions-partner-auth.md) |
| `dedupeApi.ts` calls FastAPI directly from the browser — must become a server-side authenticated proxy route at `GET /api/v1/dedup` inside `apps/hub` | Security | [07 External Consumer API](./areas/07-external-consumer-api.md) + [04 Permissions + Partner Auth](./areas/04-permissions-partner-auth.md) |
| `fuzzyKey` has no false-positive analysis — a wrong identity merge is a life-safety issue | Humanitarian safety | [05 Trust & Safety](./areas/05-trust-and-safety.md) |
| Open read API enables bulk person-movement harvesting; no per-key rate limit beyond key check; build access logging + bulk-fetch detection; consider prohibiting cross-entity timeline joins in the public API | Security | [05 Trust & Safety](./areas/05-trust-and-safety.md) |
| FR biometric data has no retention or deletion policy; hub should store a match-signal, not raw embeddings | Legal / ethical | [05 Trust & Safety](./areas/05-trust-and-safety.md) |
| Threat model not documented: state-actor surveillance, traffickers, malicious or compromised providers; hosting jurisdiction + legal-process posture; open-source as anti-seizure resilience | Security | [05 Trust & Safety](./areas/05-trust-and-safety.md) |
| Adoption / cold-start: the hub is only a source of truth if orgs push — name the first 1–2 anchor providers and their incentive | Strategy | [07 External Consumer API](./areas/07-external-consumer-api.md) |
| Resolution-rate north-star is gameable — distinguish claimed vs. independently verified | Metric integrity | [STRATEGY.md](../../STRATEGY.md) (already addressed) |
| LICENSE file missing — required before open-source claim | Governance | [decisions/mvp-vs-north-star.md](./migration-roadmap.md) |

---

---

# Venezuela Ayuda HUB — Documentación de Arquitectura

**Estado:** objetivo canónico, junio 2026.
**Métrica de norte verdadero:** tasa de resolución (reclamada vs. verificada de forma independiente — ver [STRATEGY.md](../../STRATEGY.md)).

---

## Resumen (ES)

Esta carpeta es la referencia de arquitectura autorizada del HUB Venezuela Ayuda. Está redactada para nuevos colaboradores, mantenedores y socios integradores.

El HUB es una plataforma humanitaria de datos centralizada y de código abierto. Su única responsabilidad es ser la fuente de verdad compartida a la que todas las organizaciones reportan y desde la que todos los frontends consumen, a través de un contrato canónico detrás de una capa anticorrupción. **hazlohoy**, la UI ciudadana, es un consumidor par de la misma API pública — no un cliente privilegiado.

El modelo de entidad central es longitudinal. Ejemplo: una persona reportada como desaparecida por el proveedor A el día X → encontrada en el hospital 789 el día Y por el proveedor B → necesita suministro XYZ → en el campamento de refugiados 123. Esta es UNA entidad persona trazable evento por evento — no cuatro reportes separados. La resolución de identidad (`dedup_key`, reconocimiento facial, cédula) es el núcleo de la vinculación.

### Las 7 áreas de plataforma

Este README documenta 7 áreas. La especificación canónica nombra 6 áreas de propiedad; Confianza y Seguridad (área 05) se añade como séptima área transversal para atender las brechas de seguridad humanitaria identificadas en la revisión de arquitectura.

| # | Área | Carpeta / Paquete |
|---|------|------------------|
| 01 | Contrato Canónico | `packages/canonical/` |
| 02 | ACL + Ingesta | `packages/acl/` + `apps/hub/src/app/api/v1/reports/` |
| 03 | Trazabilidad de Eventos | `apps/hub/supabase/migrations/` + futuro `packages/event-log/` |
| 04 | Permisos + Autenticación de Socios | `packages/permissions/` + migraciones RBAC |
| 05 | Confianza y Seguridad | Transversal |
| 06 | App Consumidora hazlohoy | `apps/hazlohoy/` |
| 07 | API Externa para Consumidores | `apps/hub/src/app/api/v1/` |

### Orden de lectura recomendado

1. [STRATEGY.md](../../STRATEGY.md) — el "por qué"
2. Este archivo — el "qué"
3. [decisions/mvp-vs-north-star.md](./migration-roadmap.md) — el "cuándo"
4. [decisions/monorepo-layout.md](../../ARCHITECTURE.md) — el "dónde"
5. [decisions/entity-model.md](./areas/01-canonical-contract.md) — el "qué datos"
6. Áreas 02 → 07 en orden

### Decisiones clave pendientes de ratificación [RATIFY]

Las siguientes decisiones requieren aprobación explícita del mantenedor o revisión legal antes de ser tratadas como definitivas:

- **Archivo LICENSE:** se recomienda MIT; pendiente de confirmación del mantenedor.
- **Retención de datos biométricos (FR):** se recomienda almacenar solo la señal de coincidencia (no el embedding bruto); ventana de retención de 90 días pendiente de revisión legal.
- **Análisis de falsos positivos en `fuzzyKey`:** requerido antes de cualquier fusión automática de identidades más allá de claves de alta confianza (cédula). Una fusión incorrecta es un error de seguridad vital.
- **Ingesta externa de centros de acopio:** la tabla `collection_centers` y la vista `public_collection_centers` ya existen (migración 0014); la decisión pendiente es si extender `ingest_reports` RPC para escrituras de socios externos y añadir `external_id` + idempotencia de upsert.
- **Autoridad de emisión de claves de socio:** se requiere aprobador humano nombrado; no se admite emisión automatizada.
- **Política de divulgación de seguridad:** correo del mantenedor + ventana de divulgación coordinada de 90 días.
- **Primeros proveedores ancla y su incentivo:** 1–2 ONG o entidades gubernamentales nombradas; incentivo a definir por el mantenedor.
- **`dedupeApi.ts` llama a FastAPI directamente desde el navegador** — debe convertirse en una ruta proxy autenticada en el servidor (`GET /api/v1/dedup` en `apps/hub`).

Para el detalle de cada ítem, ver los documentos de área señalados en la tabla de la sección en inglés.
