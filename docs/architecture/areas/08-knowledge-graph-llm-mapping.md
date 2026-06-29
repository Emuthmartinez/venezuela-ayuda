# Area 08 — Knowledge Graph & LLM-Assisted Entity Mapping

**Platform area:** Knowledge Graph & LLM-Assisted Entity Mapping
**Ownership packages:** `packages/acl/` (LLM normalize stage) · `packages/canonical/` (attributes + registry) · `apps/hub/supabase/migrations/` (graph + vector)
**Depends on:** [Area 01 — Canonical Contract](./01-canonical-contract.md) · [Area 02 — ACL + Ingest](./02-acl-ingest.md) · [Area 03 — Event Traceability](./03-event-traceability.md) · [Area 05 — Trust & Safety](./05-trust-and-safety.md)
**Status:** north-star area — the seeds exist today (the diagram's "normalization — mcp server? skill?" box, the associations model), but the mechanisms below are increments, not yet built.

## Purpose

Make it cheap to absorb **new kinds of information as the crisis evolves**, and have that
information **map itself** — via LLMs — into everything already in the hub, so the platform reads
less like a fixed-schema database and more like a **living knowledge graph** (a "dynamic wiki" that
graphs people, places, needs, and events together). The hard constraint: in a life-safety
humanitarian context the LLM **proposes**, a human **confirms** — automation never silently merges
identities or invents canonical structure.

This area is the answer to "how do we keep moving smoothly through chaos without a schema change
every time a new type of report appears."

## The five mechanisms

1. **Hybrid schema — typed core + flexible `attributes JSONB`.** Every entity keeps its stable,
   indexed, contract columns (Area 01) **and** gains an `attributes JSONB` bag for emergent,
   long-tail metadata. New metadata lands with **zero migration**. This is the "start small"
   principle (Area 01) applied to *fields*, not just types.
2. **Schema crystallization (field promotion).** When an `attributes` key proves common/important
   across entities, a maintainer **promotes** it to a typed column via an additive migration. The
   schema grows *from the data*, not from a committee up front.
3. **LLM normalization/mapping stage** in the ingest capability pipeline (Area 02 — this is the
   diagram's "normalization — mcp server? skill?"). Unstructured input (a WhatsApp message, a social
   post, a news report) → an LLM **extracts** entities + attributes + relationships, **maps** them to
   existing types/fields, or **proposes** new ones, and attaches a **confidence score** and the raw
   source as provenance. This stage runs *before* `buildRow()`; its output is still validated by the
   ACL adapters, never trusted blindly.
4. **Knowledge graph = entities (nodes) + typed, provenanced, confidence-weighted associations
   (edges).** The longitudinal-entity model (Area 03) already produces edges
   (`person ↔ hospital ↔ camp ↔ need`). This area elevates them to a first-class projection so you can
   query *"everything connected to person X."* Each edge carries `source`, `confidence`, and
   `stamped_at`. MVP = an `entity_associations` table; north-star = a graph view / queryable graph.
5. **Semantic layer (`pgvector`).** Entity + text embeddings power semantic similarity → LLM-assisted
   dedup/linking, relationship suggestion, and search. This is the connective tissue that lets the
   graph *self-assemble* and lets new data find what it relates to.

## The contract this area exposes

- An **entity-proposal** envelope: `{ proposed_type?, proposed_attributes, proposed_edges[], confidence, provenance }` emitted by the LLM stage, consumed by the review queue (Area 05).
- An **`attributes` read/write contract**: typed core fields are authoritative; `attributes` is additive and never overrides a typed field.
- A **graph query surface**: "neighbors of entity X", "path between X and Y", "entities semantically near Z" — all returning provenance + confidence, all subject to the permission model (Area 04) and the timeline-exposure limits (Area 05).

## MVP → increment → north-star

| Stage | What | Schema |
|-------|------|--------|
| **MVP (today)** | The `audit_log` before/after JSONB already stores arbitrary shape; associations are implicit in the data. The "normalization MCP/skill" box is named in the source diagram. | none |
| **Increment 1** | Add `attributes JSONB` to entities; add `entity_associations` (typed, provenanced, confidence-weighted edges). New metadata + edges land with no migration. | additive |
| **Increment 2** | LLM normalize stage in `packages/acl/` for unstructured inputs → entity-proposal envelope → review queue (Area 05). Confidence-gated: high-confidence + high-provider-trust auto-commits; mixed/low → human review. | none |
| **Increment 3** | `pgvector` embeddings on entities/text; semantic dedup + relationship suggestion; field-promotion tooling (crystallize hot `attributes` → typed columns). | additive |
| **North star** | A queryable knowledge graph + "dynamic wiki" review UI: contributors and the LLM propose types/fields/edges; CODEOWNERS ratify; structure becomes canonical. | additive |

## Key decisions

- **LLM proposes, human confirms.** No auto-commit of identity merges or new canonical types in a
  life-safety context. Reuses the exact confidence/trust mechanism from Areas 03/05
  (`provider_trust × event_confidence × corroboration`). **[RATIFY]** the auto-commit confidence
  threshold (recommended default: auto only for `cédula`-grade keys; everything else → review).
- **`attributes` is a sink, not a bypass.** Emergent metadata lives in `attributes`; it never
  shadows a typed contract field, and it is subject to the same `public_*` PII firewall (Area 05) —
  an LLM must not write contact/biometric data into an unfiltered `attributes` key.
- **Edges are provenanced and confidence-weighted**, exactly like entity claims — a wrong edge
  (e.g. linking a person to the wrong camp) is reviewable and reversible via the event log (Area 03).
- **Registry-as-code stays.** LLM-proposed new types still land as an adapter file + migration +
  CODEOWNER approval (the [how-to-add-a-type](../how-to-add-a-type.md) process) — the LLM accelerates
  the proposal, it does not replace the editorial gate.

## Risks this area must handle

- **False-positive merges are life-safety bugs** — an LLM linking two different people routes the
  wrong family to the wrong hospital. Conservative auto-merge; human-confirm by default.
- **Prompt injection / poisoned input** — a malicious provider could craft input to make the LLM
  propose harmful structure or edges. Treat LLM input as untrusted; the ACL + review queue are the
  containment.
- **PII leakage into `attributes`** — emergent fields must pass the same outbound PII firewall as
  typed fields; default-deny unknown `attributes` keys in `public_*` views.
- **Cost / latency** — the LLM stage is async and best-effort; the strict typed hot path (Area 02)
  must never block on it.

## Good first work

- Add `attributes JSONB` + an `entity_associations` table (additive migration) and expose a read-only
  "neighbors of entity X" query — the graph proof-of-concept with zero LLM dependency.
- Prototype the LLM normalize stage as an MCP server/skill behind a feature flag that **only writes to
  the review queue** (never to canonical tables), so the confidence-gating is provable before any
  auto-commit path exists.

## Resumen (ES)

Esta área hace barato absorber **nuevos tipos de información** a medida que evoluciona la crisis y
que esa información **se mapee sola** —vía LLMs— hacia todo lo que ya existe en el HUB, de modo que la
plataforma se comporte como un **grafo de conocimiento vivo** (un "wiki dinámico"). Cinco mecanismos:
(1) esquema híbrido —columnas tipadas + un saco `attributes JSONB` para metadatos emergentes sin
migración; (2) cristalización del esquema —promover claves frecuentes a columnas tipadas; (3) etapa de
**normalización por LLM** en el ingest (la caja "normalization — mcp server? skill?" del diagrama) que
extrae/mapea/propone entidades, atributos y relaciones con un puntaje de **confianza**; (4) el **grafo**
= entidades (nodos) + asociaciones tipadas, con procedencia y confianza (los bordes
`persona ↔ hospital ↔ campamento ↔ necesidad` ya existen en el Área 03); (5) capa **semántica** con
`pgvector` para enlace/dedup/búsqueda. **Restricción no negociable:** el LLM **propone**, un humano
**confirma** —nunca fusiona identidades ni crea tipos canónicos automáticamente en un contexto de
vida o muerte. Reutiliza el mecanismo de confianza de las Áreas 03/05.
