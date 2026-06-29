# PR & Issue Disposition — Venezuela Ayuda HUB

Classification of every open pull request and issue against the [target architecture](./README.md). Generated as part of the architecture baseline; **Adopt** = conforms, take as-is · **Adapt** = good, needs changes to conform · **Defer** = valid but depends on foundation / not now · **Drop** = does not conform / superseded / unsafe.

**Scope:** 28 open PRs + 16 open issues = 44 items.  **Adopt 19 · Adapt 24 · Defer 0 · Drop 1**.

## Headline calls

- **RBAC:** Adapt **#97** (foundation; fix migration typo) + Adapt **#103** (layer field-redaction on top); **Drop #96** (incompatible schema, no role composition).
- **Biometric consent:** Adopt **#110** — a **P0 blocker before any public deploy** (`frIndexPerson` must check consent).
- **Never merge:** the Azure transparent-proxy branch `feat/originalcat-api-hospitalizados` (7 catch-all routes bypass auth/ACL/audit) — not an open PR; flagged so it is never opened/merged.
- **Security hardening PRs** (#114–#126, #104, #106, #94, #116) generally **Adopt/Adapt** — they advance named blind-spots (rate-limit ordering, body-size caps, private storage, PII leaks).

## Summary

| # | Type | Title | Area | Disposition |
|---|------|-------|------|-------------|
| 75 | ISSUE | [Coord] Definir contrato versionado para pacientes hospitaliza | 01 Canonical Contract | **Adapt** |
| 119 | PR | fix(security): validate Content-Type before rate-limit and cap | 02 ACL + Ingest | **Adopt** |
| 47 | ISSUE | [feat] Registro de salvaguarda de niños no acompañados: seguim | 02 ACL + Ingest | **Adapt** |
| 63 | ISSUE | feat: ingesta multi-canal de pacientes hospitalizados con tran | 02 ACL + Ingest | **Adapt** |
| 71 | PR | feat(intake): implementa ingesta multi-canal de pacientes hosp | 02 ACL + Ingest | **Adapt** |
| 76 | ISSUE | [P0] Definir contrato HUB para estado de insumos hospitalarios | 02 ACL + Ingest | **Adapt** |
| 82 | PR | Feat: CRUD Niños menores sin acompañamiento | 02 ACL + Ingest | **Adapt** |
| 95 | PR | feat(db+api): hospital supply hub — schema, POC model, API, si | 02 ACL + Ingest | **Adapt** |
| 116 | PR | fix(api): cierra fuga de PII en lecturas públicas (verified_by | 03 Event Traceability | **Adopt** |
| 80 | ISSUE | [P0] Extender contrato de insumos con confianza y provenance p | 03 Event Traceability | **Adapt** |
| 100 | ISSUE | [P3] No sembrar el bootstrap super-admin con email hardcodeado | 04 Permissions + Partner Auth | **Adopt** |
| 111 | ISSUE | [P2] Endurecer adminSignUp contra side-channel de timing (exis | 04 Permissions + Partner Auth | **Adopt** |
| 114 | PR | fix(security): harden adminSignUp timing oracle + throttle IP  | 04 Permissions + Partner Auth | **Adopt** |
| 118 | PR | fix(security): add login_guard rate-limit and timing floor to  | 04 Permissions + Partner Auth | **Adopt** |
| 31 | ISSUE | RBAC completo: permisos atómicos → roles → usuarios (+ guía) | 04 Permissions + Partner Auth | **Adapt** |
| 78 | ISSUE | [P0] Modelar POCs hospitalarios, autorización y auditoría | 04 Permissions + Partner Auth | **Adapt** |
| 97 | PR | feat(rbac): permissions, roles, user_roles tables + RBAC libra | 04 Permissions + Partner Auth | **Adapt** |
| 103 | PR | feat(rbac): migrate /admin routes to RBAC permissions library | 04 Permissions + Partner Auth | **Adapt** |
| 109 | PR | Refactor report record storage (manage-token hardening: hash c | 04 Permissions + Partner Auth | **Adapt** |
| 126 | PR | fix(security): endurecer adminSignUp contra side-channel de ti | 04 Permissions + Partner Auth | **Adapt** |
| 96 | PR | feat: implementar sistema RBAC (Fixes #31) | 04 Permissions + Partner Auth | **Drop** |
| 99 | ISSUE | [P2] Consentimiento explícito antes de indexar fotos en recono | 05 Trust & Safety | **Adopt** |
| 110 | PR | feat(fr): require explicit consent before biometric indexing | 05 Trust & Safety | **Adopt** |
| 120 | PR | feat(dedupe): proxy review API auth server-side + close review | 05 Trust & Safety | **Adopt** |
| 11 | PR | feat(cedula): private national ID lookup and dedup signal | 05 Trust & Safety | **Adapt** |
| 70 | ISSUE | [P1] Mover a buckets privados + URLs firmados | 05 Trust & Safety | **Adapt** |
| 81 | ISSUE | [P1] Flujo de revisión para señales anónimas/sociales de hospi | 05 Trust & Safety | **Adapt** |
| 94 | PR | feat(storage): private bucket + signed URLs for photos | 05 Trust & Safety | **Adapt** |
| 127 | PR | docs(fr): revisión de seguridad FR — hold pendiente confirmaci | 05 Trust & Safety | **Adapt** |
| 106 | PR | security (#30): tooling + privacidad de coordenadas (B3) + enu | 05 Trust & Safety (Cross-Cutting/Repo for GitHub tooling) | **Adapt** |
| 101 | ISSUE | [P3] Validar Content-Type y tamaño antes del rate-limit en POS | 07 External Consumer API | **Adopt** |
| 122 | PR | fix(security): move Content-Type before rate-limit and stream- | 07 External Consumer API | **Adopt** |
| 77 | ISSUE | [P1] Exponer API HUB para mapa y adaptadores de insumos hospit | 07 External Consumer API | **Adapt** |
| 124 | PR | fix(security): Content-Type check + stream-cap body in classif | Cross-Cutting | **Adopt** |
| 125 | PR | fix(security): Content-Type before rate-limit + stream-cap bod | Cross-Cutting | **Adopt** |
| 98 | PR | chore(security): Dependabot + minimum-privilege workflow permi | Cross-Cutting/Repo | **Adopt** |
| 104 | PR | fix(security): P3 hardening — remotePatterns, rate-limit order | Cross-Cutting/Repo | **Adopt** |
| 115 | PR | fix(security): cap classify OpenAI completion to max_tokens=20 | Cross-Cutting/Repo | **Adopt** |
| 117 | PR | fix(security): use exact Supabase host in CSP img-src and conn | Cross-Cutting/Repo | **Adopt** |
| 121 | PR | docs: recommend attaching a GIF for frontend PRs | Cross-Cutting/Repo | **Adopt** |
| 123 | PR | docs: enlazar README con CONTRIBUTING y flujo staging | Cross-Cutting/Repo | **Adopt** |
| 30 | ISSUE | 🔒 Auditoría y endurecimiento de seguridad del repositorio | Cross-Cutting/Repo | **Adapt** |
| 102 | ISSUE | [P3] Restringir images.remotePatterns al host exacto Supabase  | Cross-Cutting/Repo | **Adapt** |
| 112 | PR | Agregar Devcontainer para onboarding mas rapido para devs | Cross-Cutting/Repo | **Adapt** |

## Detail by area

### 01 Canonical Contract

- **ISSUE #75 — Adapt** · [Coord] Definir contrato versionado para pacientes hospitalizados (#63/#71)
  - _Rationale:_ The coordination need is real and urgent — an explicit, documented contract for `hospitalizado` data is required before any adapter (photo/OCR, external) writes real data, and the safety requirements enumerated in the issue (no PII in public views, provenance from API key not body, fuzzy-dedup only to human review, withdrawal/tombstone path) are exactly right. However, the central question the issue poses — "first-cl
  - _Required changes:_ 1. Close the open question in the issue by documenting that the settled architecture chooses route 2 — `hospitalizado` as a versioned subtype within `POST /api/v1/reports`, not a parallel resource. Reference this in the issue comment and link to the architecture spec. 2. Redirect PR #71 (or a replacement PR): drop the 

### 02 ACL + Ingest

- **PR #119 — Adopt** · fix(security): validate Content-Type before rate-limit and cap body via stream
  - _Rationale:_ Both fixes are correct, minimal, and directly harden the POST /api/v1/reports ingest endpoint in ways the target architecture requires. Moving the 415 Content-Type check before rateLimit() prevents rate-limit budget burn on malformed requests — aligning with the principle that cheap rejection must happen before expensive checks. Replacing the client-controlled content-length header check with a genuine streaming byte
- **ISSUE #47 — Adapt** · [feat] Registro de salvaguarda de niños no acompañados: seguimiento de custodia + API para frontend (solo-nombre público)
  - _Rationale:_ The proposal is architecturally well-aligned: the unaccompanied-minor safeguarding registry is exactly the longitudinal-timeline + associations entity model the architecture mandates (one child entity, traceable event-by-event across custody changes). The solo-nombre public surface maps cleanly onto the public_* outbound ACL pattern (a new public_menores view). Ingestion from three external sources correctly targets 
  - _Required changes:_ 1. Register as a canonical entity type via the three-step process: add packages/acl/adapters/menor.ts implementing buildTypeRow(), add a case to the switch(type) dispatcher in packages/acl/index.ts, and add an additive migration with a physical table (or subtype column on checkins) plus a public_menores view that proje
- **ISSUE #63 — Adapt** · feat: ingesta multi-canal de pacientes hospitalizados con transcripción LLM y deduplicación inteligente
  - _Rationale:_ The problem this issue addresses is real and architecturally aligned with the target model: multi-channel hospitalized-patient intake (Telegram, WhatsApp, web form, files), LLM extraction with confidence scoring, and a human-review dedup queue are all first-class capabilities in the spec. The `hospitalizados` table and its ACL adapter slot (`packages/acl/adapters/hospitalizado.ts`) are already part of the target layo
  - _Required changes:_ 1. Drop the parallel API namespace: replace `/api/intake/*` and `/api/patients` with `POST /api/v1/reports` using `type=hospitalizado`. All channel adapters (Telegram, WhatsApp, web form, file upload) become external-partner normalisers that submit conformant payloads to the existing ingest surface, authenticated via `
- **PR #71 — Adapt** · feat(intake): implementa ingesta multi-canal de pacientes hospitalizados
  - _Rationale:_ The PR is well-constructed: partner-key auth with source-from-key (never body), service-role-only RPCs with audit payloads that strip PII, async 202 fast-path via after(), public views that omit CI/raw_input/notes, and a conservative dedup decision (auto-merge only on exact_ci score=1.0; fuzzy-name+hospital at 0.85 routes to human_review). The conflict-gate (detectMergeConflicts checking CI clash, age spread, hospita
  - _Required changes:_ 1. Reconcile the new tables with the existing `hospitalizados` physical table: either (a) make the `hospitalized_patients` migration an ALTER + extension of the existing table (adding `pending_intake`, `dedup_pending`, and the RPCs as purely additive), or (b) justify the new table as a deliberate rename with a single m
- **ISSUE #76 — Adapt** · [P0] Definir contrato HUB para estado de insumos hospitalarios
  - _Rationale:_ The problem statement is fully aligned with the target architecture: hospital supply status is a new first-class entity type that needs its own provenance fields, freshness timestamps, confidence/review-status flag, and a PII-safe public_* view — exactly what the 3-step "how to add a type" process is designed for. The requirements (category-level semaphore, itemized needs, POC-gated confirmed writes, public projectio
  - _Required changes:_ 1. Add a packages/acl/adapters/hospital_supply.ts adapter implementing buildTypeRow(raw): HospitalSupplyRow that stamps source from the partner key (non-spoofable), applies provenance fields (sourceRecordId, ingested_at, dedup_key if applicable), and routes internal fields (notes_internal, poc contact) away from the pu
- **PR #82 — Adapt** · Feat: CRUD Niños menores sin acompañamiento
  - _Rationale:_ The PR correctly introduces `unaccompanied_child` as the 6th canonical entity type, follows the additive-migration-only constraint (migrations 0023–0025, 0030), implements a longitudinal custody event chain (child_custody_events, append-only) consistent with the entity-timeline north-star, enforces strict child-protection data minimization (public view exposes name only), routes all writes through the audited `ingest
  - _Required changes:_ 1. Extract the `unaccompanied_child` switch case from `src/lib/ingest.mjs` into `packages/acl/adapters/unaccompanied_child.ts` (or `.mjs`) per the adapter-per-file governance decision. Register it in `packages/acl/index.ts` with a JSDoc 'how to add a type' comment. 2. Move the new `CHILD_STATUS`, `CHILD_GENDER`, `CHILD
- **PR #95 — Adapt** · feat(db+api): hospital supply hub — schema, POC model, API, signal review (#76 #77 #78 #80 #81)
  - _Rationale:_ The PR is substantively well-engineered: RLS is enabled on every new table with writes revoked from anon/authenticated (service_role only), public views strip internal fields (notes_internal, contact_private, raw_text), audit_log is stamped on every write, authenticatePartner + rateLimit are applied consistently, and poc_can_write_hospital is an atomic SQL gate with execute revoked from public. The signal review queu
  - _Required changes:_ 1. Add a hospitalSupply ACL adapter at packages/acl/adapters/hospitalSupply.ts (or src/lib/ingest-adapters/hospitalSupply.ts pre-monorepo) that maps the supply write payload to a canonical row; register it in the switch(type) dispatcher in packages/acl/index.ts. The direct Supabase client upsert in the POST handler mus

### 03 Event Traceability

- **PR #116 — Adopt** · fix(api): cierra fuga de PII en lecturas públicas (verified_by) + endurece /history
  - _Rationale:_ This PR closes two concrete security holes that are explicitly named in the target architecture blind spots: (1) a P0 PII leak — admin email `verified_by` was selectable by anyone with the public anon key directly via PostgREST, confirmed against the live DB; (2) a P1 projection bug — `/history` derived the view-column whitelist from the first row's `resource_table`, meaning a mixed-table audit trail (or a trail seed
- **ISSUE #80 — Adapt** · [P0] Extender contrato de insumos con confianza y provenance para señales sociales/anonimas
  - _Rationale:_ Issue #80 is the validated source for the architecture's "Level of Truth" concept: the canonical spec explicitly cites it as the validation point for the trust-weighted confidence model (provider-trust × event-confidence × corroboration → auto-publish high / escalate low). The core requirements — differentiating confirmed state from unverified signal, per-claim confidence fields, provenance stamping, and a safe publi
  - _Required changes:_ 1. Schema (additive migration on all 4 physical tables — do NOT create a separate table): add columns confidence_level TEXT CHECK (IN ('confirmed','probable','signal','anonymous')), confidence_score NUMERIC(4,3), confidence_reasons JSONB, review_status TEXT CHECK (IN ('auto_published','pending_review','confirmed','retr

### 04 Permissions + Partner Auth

- **ISSUE #100 — Adopt** · [P3] No sembrar el bootstrap super-admin con email hardcodeado en migraciones
  - _Rationale:_ A hardcoded personal email in three versioned, public SQL migrations (`0006_admin_and_moderation.sql`, `0020_super_admin.sql`, `202606280002_dedupe_reviewers_and_locks.sql`) grants super-admin privileges — the ability to create/remove admins, issue API keys, and initiate bulk ingestion — to whoever controls that inbox. This directly undermines the RBAC foundation that the settled decisions require (PR #97: permission
  - _Required changes:_ 1. Write an idempotent bootstrap script (e.g. `supabase/seed/bootstrap-admin.sql` or a Node/Deno script invoked in CI/deploy) that reads the super-admin email from an environment variable or Supabase secret (e.g. `BOOTSTRAP_SUPER_ADMIN_EMAIL`) and upserts into both `admin_emails` (existing) and `user_roles` (PR #97, fo
- **ISSUE #111 — Adopt** · [P2] Endurecer adminSignUp contra side-channel de timing (existencia de cuenta)
  - _Rationale:_ This is the named follow-up to PR #106, which closed the message-oracle on adminSignUp but left a timing side-channel: the existing-account path skips the bcrypt verification cost, making response latency distinguishable from the non-existing-account path. In the platform's explicit threat model (state actors, traffickers, compromised providers), a timing oracle that reveals which emails are registered as admins is a
  - _Required changes:_ Two concrete changes required to close the issue: 1. adminSignUp timing equalization (src/app/admin/actions.ts lines 86-115): when isEmailAdmin() returns false, perform a constant-cost dummy bcrypt comparison (e.g. bcrypt.compare(password, DUMMY_HASH) where DUMMY_HASH is a precomputed hash stored as a module-level cons
- **PR #114 — Adopt** · fix(security): harden adminSignUp timing oracle + throttle IP derivation
  - _Rationale:_ Both changes are narrowly scoped, correct, and directly strengthen the auth perimeter called out in the threat-model blind spots. (1) The constant-time floor in adminSignUp (600 ms deadline applied on every exit path) closes the timing-oracle that lets an attacker enumerate whether an email is registered — a real enumeration risk given that the hub stores missing-persons data. The implementation is sound: the deadlin
- **PR #118 — Adopt** · fix(security): add login_guard rate-limit and timing floor to reviewer auth
  - _Rationale:_ This PR closes two concrete, exploitable security gaps in `src/app/deduplicar/actions.ts`: (1) `reviewerSignIn` and `reviewerSignUp` had no brute-force protection despite the durable `login_guard` / `login_record_failure` / `login_clear` RPC trio already existing in migration 0021 and already wired to the parallel `/admin` auth paths; (2) `reviewerSignUp` had a timing side-channel that leaked reviewer allowlist membe
- **ISSUE #31 — Adapt** · RBAC completo: permisos atómicos → roles → usuarios (+ guía)
  - _Rationale:_ The issue's intent and 4-table data model (permissions / roles / role_permissions / user_roles) align exactly with the council-settled structural winner (PR #97 schema). Replacing the ad-hoc `admin_emails` / `reviewer_emails` allowlists with a normalized role system is precisely what the target architecture mandates for this area. The issue belongs in platform area 04 (Permissions + Partner Auth), which is the explic
  - _Required changes:_ 1. Align the DDL to PR #97's exact schema: use serial/UUID `id` PKs on `permissions` and `roles`, use `user_id UUID` (not `user_email TEXT`) as the join key in `user_roles`, and preserve the `user_permissions(uid uuid) RETURNS SETOF TEXT` SQL function — the issue's string-keyed `key PK` variant is a different schema th
- **ISSUE #78 — Adapt** · [P0] Modelar POCs hospitalarios, autorización y auditoría
  - _Rationale:_ Issue #78 is directionally correct and architecturally consistent: its four pillars (POC model, roles/scopes, revocation/expiry, audit trail) all land inside settled platform decisions. The RBAC requirements (scoped write to assigned hospitals, restricted read, review role) are exactly what PR #97's four-table schema — permissions/roles/role_permissions/user_roles + user_permissions() SQL function — is designed to su
  - _Required changes:_ 1. Mark this issue as depending on PR #97 (RBAC foundation) and PR #103 (field-level redaction); it must not be implemented before both land. 2. Express the POC-to-hospital assignment through PR #97's user_roles schema: define a scoped role (e.g. role='hospital_poc', with a resource_id column or a separate hospital_poc
- **PR #97 — Adapt** · feat(rbac): permissions, roles, user_roles tables + RBAC library
  - _Rationale:_ This is the structural winner for the RBAC foundation, as confirmed by the settled maintainer decisions and council verdict. The four-table normalized schema (permissions / roles / role_permissions / user_roles) plus the user_permissions() SQL function is the only design that supports role composition and scoped partner permissions in the same model. The migration is correctly additive (admin_emails stays live), all 
  - _Required changes:_ Fix the typo `modupe.review` → `dedup.review` consistently across all four touched surfaces: (1) supabase/migrations/202606280003_rbac.sql — the insert into permissions seed row, the role_permissions seed WHERE clauses for admin and super_admin, and the reviewer role clause; (2) src/lib/rbac.ts — the Permission union t
- **PR #103 — Adapt** · feat(rbac): migrate /admin routes to RBAC permissions library
  - _Rationale:_ This PR is the correct second layer of the RBAC rollout: it wires src/lib/admin.ts, src/lib/reviewer.ts, and the admin Server Actions through the rbac.ts library (hasPermission / requirePermission / getSession), replaces the raw admin_emails table queries with RBAC-backed checks, and adds the /admin/roles management UI (grant/revoke roles, super-admin only). The approach aligns exactly with the settled decision: "mer
  - _Required changes:_ 1. Gate on PR #97: PR #103 must not merge until PR #97 (feat/rbac-foundation) has merged with the typo fix applied to migration 0029. The branch should rebase on the merged #97 commit. 2. Remove duplicate files: src/lib/rbac.ts and docs/rbac.md already exist after #97 merges — drop them from this PR's diff to eliminate
- **PR #109 — Adapt** · Refactor report record storage (manage-token hardening: hash column + fragment/cookie transport)
  - _Rationale:_ The security direction is correct and the migration is exemplary: additive-only, idempotent backfill, no drops, and the new `manage_token_hash` column is correctly applied to `collection_centers` (a new top-level entity type in the target architecture). Fragment transport + HttpOnly path-scoped cookie + `timingSafeEqual` is the right model for managing reporter PII access without leaking tokens to server logs or refe
  - _Required changes:_ 1. Add a backward-compat bridge for `?t=` links: the server page (or a middleware redirect) should detect `searchParams.t`, set the cookie (or issue a 307 to the clean URL with `#t=`), and serve the page normally. This bridge must remain for at least one release cycle and must be documented in the PR body. 2. Stop writ
- **PR #126 — Adapt** · fix(security): endurecer adminSignUp contra side-channel de timing
  - _Rationale:_ The PR closes two real security gaps in the admin authentication surface: (1) a timing oracle on adminSignUp — an attacker could distinguish "email not in allowlist" from "email in allowlist" by measuring response latency, since the unauthorized path previously returned immediately while the authorized path performed bcrypt + network I/O; the fix adds a constant-cost dummy signInWithPassword on the unauthorized branc
  - _Required changes:_ Add logWarn and logError to the deps object passed to _adminSignUpLogic in src/app/admin/actions.ts (import them from the existing logger module, or from wherever the current actions.ts already imports them, and thread them in: `{ isSupabaseConfigured, clientKey, getServerSupabase, getAuthClient, isEmailAdmin, redirect
- **PR #96 — Drop** · feat: implementar sistema RBAC (Fixes #31)
  - _Rationale:_ The settled maintainer decision is unambiguous: adopt PR #97 (with typo fix), layer PR #103 on top, and close PR #96. This PR is superseded by that decision. Beyond the explicit directive, the PR has four structural problems that make it unsafe to merge regardless: (1) it ships four throwaway diagnostic scripts (check_68.mjs, check_my_prs.mjs, check_prs.mjs, fetch_closed_prs.mjs) into the repo root — these have no pl

### 05 Trust & Safety

- **ISSUE #99 — Adopt** · [P2] Consentimiento explícito antes de indexar fotos en reconocimiento facial (#30)
  - _Rationale:_ Issue #99 identifies the exact unconditional-biometric-indexing gap (`frIndexPerson` called on every check-in at `src/app/actions.ts:150` with no consent gate) that the target architecture designates as a **non-negotiable P0 blocker** before any public deployment. The settled maintainer decision is explicit: "frIndexPerson must never be called without explicit consent." The acceptance criteria in #99 (consent gate, L
  - _Required changes:_ No changes to the issue scope are needed. One gap to note: the issue calls for "registrar la base legal" (document the legal basis for biometric processing) — the architecture marks this as [RATIFY], requiring legal sign-off on retention window and cross-border transfer constraints before any public deployment. This is
- **PR #110 — Adopt** · feat(fr): require explicit consent before biometric indexing
  - _Rationale:_ This PR is explicitly named a P0 blocker in the settled decisions ("frIndexPerson must never be called without explicit consent") and is confirmed non-negotiable by the council (council_agreements item 4, key_decisions "FR biometric consent gate"). It delivers every required layer: DB migration adding fr_consent BOOLEAN NOT NULL DEFAULT false to checkins, shouldIndexForFR() gate in src/lib/frConsent.mjs blocking inde
  - _Required changes:_ 1. Correct the GitHub label from P2 to P0 to match the blueprint's explicit classification (minor housekeeping, not a code change). 2. Add a [RATIFY] comment block in src/lib/frConsent.mjs or a companion ADR noting that biometric data retention window, deletion SLA, and cross-border transfer posture require legal sign-
- **PR #120 — Adopt** · feat(dedupe): proxy review API auth server-side + close review-loop parity
  - _Rationale:_ This PR directly closes the named blind spot in the target architecture spec: dedupeApi.ts was calling the FastAPI dedupe service directly from the browser, exposing the API credential and bypassing auth. The new `/api/dedupe/[...path]/route.ts` server-side proxy correctly gates on `getReviewer()` (fail-closed: 401 before any credential is injected or upstream call is made), injects `DEDUPE_API_KEY`/`DEDUPE_API_TOKEN
- **PR #11 — Adapt** · feat(cedula): private national ID lookup and dedup signal
  - _Rationale:_ The core pattern is architecturally correct and directly implements the settled cédula-as-high-confidence-dedup-key decision: HMAC-SHA256 hash stored server-side only, plaintext excluded from public_checkins view, `server-only` import guard preventing browser-side PII exposure, rate-limited family search (5/60 s per key) addressing the bulk-harvest concern, additive migration honoring SD1, and duplicate detection ret
  - _Required changes:_ 1. AUDIT LOG: Every cedulaHash probe (both the form-submit duplicate check and the searchCheckinByCedula action) must write a row to audit_log (event_type='cedula_lookup', actor=source/session key, result=found|not_found, no plaintext in payload). This is mandatory for bulk-fetch detection and the state-actor/trafficke
- **ISSUE #70 — Adapt** · [P1] Mover a buckets privados + URLs firmados
  - _Rationale:_ The issue correctly identifies a real security gap: checkin photos are uploaded to a fully public Supabase Storage bucket (`checkin-photos`) and served via `getPublicUrl()` in `src/app/actions.ts:80`. This means any photo of a missing or injured person is reachable by anyone with the predictable path `{id}.{ext}` — bypassing the public_* view PII firewall that governs all other data exposure. The architecture spec na
  - _Required changes:_ 1. Make the `checkin-photos` Supabase Storage bucket private (remove public read policy). 2. Replace `getPublicUrl()` in `src/app/actions.ts:80` and any other callers with `createSignedUrl()` (short TTL, e.g. 1 hour) served from an authenticated route — never expose signed URLs to unauthenticated callers. 3. Fix the FR
- **ISSUE #81 — Adapt** · [P1] Flujo de revisión para señales anónimas/sociales de hospitales
  - _Rationale:_ Issue #81 implements the human-review tier of the settled "Level of Truth" judging system — exactly what the architecture mandates for low/medium-confidence signals (provider-trust × event-confidence × corroboration → escalate mixed/low to human review). The acceptance criteria align well: no anonymous/social signal auto-promotes to confirmed state; audit trail is required; the map may consume unconfirmed signals wit
  - _Required changes:_ 1. Anchor the review queue to the ingest pipeline: low/medium-confidence hospital signals must still enter via buildRow() / ingest_reports RPC and be written to hospitalizados with a confidence_tier column (values: 'unverified' | 'pending_review' | 'confirmed' | 'retracted') — not into a separate review table. The revi
- **PR #94 — Adapt** · feat(storage): private bucket + signed URLs for photos
  - _Rationale:_ The PR is architecturally sound and security-positive: it moves checkin-photos to a private bucket with server-side signed URL generation, correctly guards the signing path with `"server-only"` (preventing the class of browser-direct-API bug flagged for dedupeApi.ts), handles the legacy-public-URL transition period gracefully, and ships unit-tested pure utilities. The additive DB migration strips full public URLs to 
  - _Required changes:_ 1. Add an `audit_log` INSERT inside `signedPhotoUrl` / `signedPhotoUrls` (entity_type, entity_id, actor=service-role, event='photo_url_signed', stamped_at) so photo-access events are traceable — consistent with Area 03 Event Traceability and the access-logging blind spot. 2. Add a `[RATIFY]` comment in `storage.ts` abo
- **PR #127 — Adapt** · docs(fr): revisión de seguridad FR — hold pendiente confirmación HUB
  - _Rationale:_ This PR documents 10 concrete security findings in the FR integration (`check-duplicate`, `duplicates`, `reconcile`, `search` routes) and correctly holds all code changes pending HUB team sign-off. The findings align directly with the architecture's named blind spots: unauthenticated `check-duplicate` leaking PII (person_name, image_url, last_seen_location) maps to the "open read API enables bulk person-movement harv
  - _Required changes:_ 1. Add cross-links to the architecture docs: reference docs/adr/0001-feat-data-exchange-api.md and the future docs/areas/05-trust-safety.md once it exists. 2. Mark the three privacy-decision hold items (findings 1, 3, and the biometric indexing scope) with **[RATIFY]** and the recommended defaults (e.g., default: redac

### 05 Trust & Safety (Cross-Cutting/Repo for GitHub tooling)

- **PR #106 — Adapt** · security (#30): tooling + privacidad de coordenadas (B3) + enumeración adminSignUp (B5)
  - _Rationale:_ PR #106 delivers five tightly related security hardening items that all conform to the target architecture's direction: (1) GitHub tooling (Dependabot weekly, pinned-SHA CodeQL + Gitleaks CI) — correct repo hygiene, no conflicts; (2) B3 coordinate fuzzing — rounds person lat/lng to 3 d.p. in the public views (SQL migration), the PATCH route response, and the /history audit projection, directly closing the "bulk perso
  - _Required changes:_ Move `roundCoord`, `fuzzPersonCoords`, `PERSON_COORD_TABLES`, `COORD_FIELDS`, and `COORD_DP` out of `src/lib/reports.mjs` into `packages/acl/` (or a dedicated `packages/privacy/` utility) when the Turborepo monorepo layout is established, so `apps/hazlohoy/` can consume the same coordinate-fuzzing logic without importi

### 07 External Consumer API

- **ISSUE #101 — Adopt** · [P3] Validar Content-Type y tamaño antes del rate-limit en POST /api/v1/reports (#30)
  - _Rationale:_ The issue correctly identifies a real ordering bug in `src/app/api/v1/reports/route.ts` (lines 144→153→161): `rateLimit()` fires before the 415 Content-Type check and the 413 size guard, so malformed requests consume the partner's legitimate rate-limit budget. It also correctly identifies that the size guard relies on the spoofable `content-length` header rather than actual stream consumption. Both problems are calle
  - _Required changes:_ 1. Reorder the handler so Content-Type validation (415) and the stream-size guard (413) execute before `rateLimit()` is called — malformed or oversized requests should be rejected before any budget is charged. 2. Replace the `content-length`-header-based size check with a real stream-read limit (e.g. read up to MAX_BOD
- **PR #122 — Adopt** · fix(security): move Content-Type before rate-limit and stream-cap body in PATCH /reports/{id}
  - _Rationale:_ This PR fixes two concrete inbound-validation gaps on the PATCH /api/v1/reports/{id} handler, mirroring the fixes already applied to the POST handler by PR #119. (1) Content-Type validation is correctly moved before rate-limit consumption — wrong-media-type requests are cheap to reject and must not burn a partner's write budget. (2) The old body-size guard trusted the client-controlled content-length header, which an
- **ISSUE #77 — Adapt** · [P1] Exponer API HUB para mapa y adaptadores de insumos hospitalarios
  - _Rationale:_ The requirements in this issue — authenticated write, staged-observation write, public read, and restricted audit/history — map cleanly onto the existing target architecture's four-endpoint surface (`POST /api/v1/reports`, `GET /api/v1/reports`, `GET /api/v1/reports/:id/history`) plus the `hospitalizados` physical table and `public_hospitalizados` view that already exist in the 5-type MVP baseline. The idempotency re
  - _Required changes:_ 1. Route both write paths through `POST /api/v1/reports` with `type: "hospitalizado"`, not a new endpoint. Confirmed-state writes from `mapa-emergencia-rescate` use a partner key with `reports:write` scope and a high-trust tier (source stamped from the key). Adapter observations from `hogar-medical-intake-adapters` use

### Cross-Cutting

- **PR #124 — Adopt** · fix(security): Content-Type check + stream-cap body in classify and fr/check-duplicate
  - _Rationale:_ This PR directly addresses two of the architecture's named blind spots: (1) the lack of abuse-prevention beyond the partner-key check on POST routes, and (2) the need to harden the FR surface ahead of the P0 consent gate (PR #110). The `readBodyUpTo` helper in `src/lib/bodyStream.mjs` is correctly implemented — it streams byte-by-byte up to a per-route cap (16 KB for free text, 256 KB for a base64 face crop), release
- **PR #125 — Adopt** · fix(security): Content-Type before rate-limit + stream-cap body in client-error
  - _Rationale:_ Both changes address real security gaps that the architecture blueprint explicitly flags. Moving the Content-Type check before the rate-limit gate prevents malformed requests from burning a caller's rate-limit budget — a logical ordering fix with no downside. Replacing the `Content-Length`-header cap with a genuine streaming read (`readBodyUpTo`) closes a well-known body-size bypass: `content-length` is client-contro

### Cross-Cutting/Repo

- **PR #98 — Adopt** · chore(security): Dependabot + minimum-privilege workflow permissions
  - _Rationale:_ Pure supply-chain and CI hardening with no conflicts against any settled maintainer decision. Adding `permissions: {}` to the three Supabase-secret-only workflows (`apply-migrations.yml`, `check-migrations.yml`, `ingest.yml`) directly limits the blast radius of a compromised or malicious third-party Action — exactly the threat model surface the architecture spec names ("malicious/compromised providers"). Dependabot f
- **PR #104 — Adopt** · fix(security): P3 hardening — remotePatterns, rate-limit ordering, bootstrap script
  - _Rationale:_ All five changes are additive security hardening with no architectural conflicts. (1) next.config.ts: pins remotePatterns to the exact env-var hostname, eliminating SSRF-style image-optimization abuse from any *.supabase.co project — strictly better than the wildcard. (2) reports/route.ts: reorders Content-Type + content-length checks before the partner rate-limit window, so malformed/oversized requests do not consum
- **PR #115 — Adopt** · fix(security): cap classify OpenAI completion to max_tokens=200
  - _Rationale:_ Single-line, zero-risk cost-control hardening on the `/api/classify` route. The fixed JSON schema the endpoint requests (category + urgency + keywords + location) can never exceed ~50 tokens; a 200-token cap is a conservative but safe ceiling that prevents runaway OpenAI billing if rate limiting is ever bypassed or exhausted. The route already has layered defenses (20 req/60 s rate limit, 1 000-char input slice, outp
- **PR #117 — Adopt** · fix(security): use exact Supabase host in CSP img-src and connect-src
  - _Rationale:_ This PR tightens the Content Security Policy in `src/lib/csp.mjs` by replacing the wildcard `*.supabase.co` in `img-src` and `connect-src` with the exact project hostname resolved from `NEXT_PUBLIC_SUPABASE_URL` at call time. It mirrors the same over-broad surface already fixed for `remotePatterns` in PR #104, and directly supports the threat-model principle (named in the architecture spec's blind spots) of minimizin
- **PR #121 — Adopt** · docs: recommend attaching a GIF for frontend PRs
  - _Rationale:_ Pure contributor-workflow documentation: adds a GIF-attachment recommendation (explicitly non-blocking) to .github/pull_request_template.md and AGENTS.md. No code, schema, ACL, auth, or architecture changes. Fully consistent with existing branch-strategy and contribution docs. Does not touch any of the 7 platform areas and has no dependency on any foundational architecture work. The soft "recommended, not a hard gate
- **PR #123 — Adopt** · docs: enlazar README con CONTRIBUTING y flujo staging
  - _Rationale:_ Pure documentation change that closes a discoverability gap in README.md. It correctly documents the settled branch strategy (issue → staging → QA → main, external contributors fork + PR against staging never main), links to the already-existing CONTRIBUTING.md and SECURITY.md, and adds a security-disclosure contact path — all consistent with the maintainer governance decisions and docs/colaboracion/estrategia-de-ram
- **ISSUE #30 — Adapt** · 🔒 Auditoría y endurecimiento de seguridad del repositorio
  - _Rationale:_ The issue is a comprehensive security-hardening epic that directly addresses every named blind spot and threat in the target architecture: RLS policy audit, secrets hygiene, auth/authorization bypass risks, per-key rate limiting, security headers, dependency scanning, CI/CD privilege hardening, PII minimization, biometric data lifecycle, and a SECURITY.md governance file. The checklist is well-scoped and conforms to 
  - _Required changes:_ 1. Add an explicit checklist item in section 3 or a new section: 'Verify RBAC is implemented via PR #97 schema (permissions/roles/role_permissions/user_roles + user_permissions() SQL function); do not introduce a parallel permission model.' 2. Expand the rate-limiting item in section 4 to specify per-partner-key granul
- **ISSUE #102 — Adapt** · [P3] Restringir images.remotePatterns al host exacto Supabase (#30)
  - _Rationale:_ The fix is directionally correct and aligns with the platform's security-hardening posture. The wildcard `*.supabase.co` in `next.config.ts:19` lets Next.js proxy/optimize images from any Supabase project, which unnecessarily expands the SSRF surface. Pinning to the exact project-ref hostname is a cheap, low-risk hardening step. However, the issue itself identifies a sequencing dependency: issue #70 (P1 — private buc
  - _Required changes:_ 1. Derive the project-ref hostname from an existing env var instead of a string literal — parse `NEXT_PUBLIC_SUPABASE_URL` (already required by the app) to extract the `<project-ref>.supabase.co` hostname, e.g.: `const supabaseHost = new URL(process.env.NEXT_PUBLIC_SUPABASE_URL!).hostname;` then use `hostname: supabase
- **PR #112 — Adapt** · Agregar Devcontainer para onboarding mas rapido para devs
  - _Rationale:_ The PR is well-crafted contributor tooling: a Dockerfile pinned to Node 22, multi-arch Supabase CLI installation, idempotent init-dev.sh that polls supabase status and upserts .env.local, and a README section in Spanish. It does not touch any functional code, schema, auth, or ACL. The quality bar is high and the intent is fully aligned with the project. The blocker is timing and layout: the settled architecture decis
  - _Required changes:_ 1. Rebase on (or land after) the monorepo scaffold that introduces apps/hub/ and apps/hazlohoy/. 2. In devcontainer.json, change postCreateCommand to `npm install` at repo root (Turborepo workspace install) — no change needed here if package.json workspaces are configured correctly. 3. In scripts/init-dev.sh, update SU

## Resumen (ES)

Disposición de los 44 PRs/issues abiertos frente a la arquitectura objetivo: **Adopt 19 · Adapt 24 · Defer 0 · Drop 1**. Decisiones clave: adoptar **#97**+**#103** para RBAC y **descartar #96**; **#110** (consentimiento biométrico) es bloqueador **P0** antes de cualquier despliegue público; la rama proxy de Azure `feat/originalcat-api-hospitalizados` **nunca debe fusionarse**. Ver la tabla y el detalle por área arriba.
