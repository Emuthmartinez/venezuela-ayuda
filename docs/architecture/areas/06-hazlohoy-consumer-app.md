# Area 06 — hazlohoy Consumer App

**Status:** MVP target — first-step PR not yet merged.
**Folder:** `apps/hazlohoy/` (does not exist yet; created by the first-step PR)
**Area owner:** UI / citizen-facing contributors
**North-star metric:** resolution rate — the fraction of reported needs matched to a confirmed outcome (safe, found, supplied).

---

## 1. Purpose and Scope

hazlohoy is the citizen-facing frontend of venezuela-ayuda. It is the interface most disaster-affected users reach first: the page that lets someone report a missing family member, request aid, or check in as safe. It is also the surface diaspora users search when trying to locate a person back home.

Under the target architecture, hazlohoy is a **registered API consumer** — nothing more. It authenticates to the hub using the fixed partner key `VA_PARTNER_ID` (`"11111111-1111-4111-8111-111111111111"`, declared in `src/lib/canonical.mjs`) and talks exclusively to `POST /api/v1/reports` and `GET /api/v1/*`. The current wire format for partner authentication is `x-api-key: VA_PARTNER_KEY` (read at `src/app/api/v1/reports/route.ts:130`). hazlohoy has zero awareness of Supabase, zero imports from `apps/hub/`, and zero privileged routing. If hazlohoy needs a capability that does not yet exist on the public API surface, that capability is added to `apps/hub/src/app/api/v1/` — not as an internal shortcut.

This area **owns end-user findability** — the citizen journey from "I need to find someone" through "I can see their last known status." The two problems unique to this area that no other area owns:

1. **Search latency on slow connections.** Disaster-affected users in Venezuela typically reach hazlohoy on 2G/3G mobile or intermittent WiFi. Every render path must be evaluated for payload size and time-to-first-byte.
2. **No-account flows.** The primary happy path — report a missing person, check in as safe, search for someone — must complete without any authentication requirement. Form submissions go through `POST /api/v1/reports` bearing the `VA_PARTNER_ID` key (server-side only; the key never reaches the browser). The key is injected at build time as `VA_PARTNER_KEY` in `.env.local`.

These two constraints shape every design decision below.

---

## 2. Where It Lives

**Target location:** `apps/hazlohoy/` (Turborepo workspace)

```
apps/hazlohoy/
├── src/
│   ├── app/                      # Next.js App Router pages
│   │   ├── page.tsx              # landing / home
│   │   ├── a-salvo/page.tsx      # "I am safe" check-in form
│   │   ├── buscar/page.tsx       # person search
│   │   ├── mapa/page.tsx         # map of markers
│   │   ├── necesito-ayuda/page.tsx
│   │   ├── puedo-ayudar/page.tsx
│   │   ├── persona/[id]/page.tsx # individual entity timeline page
│   │   └── ...
│   ├── components/               # UI components (moved from src/components/)
│   └── lib/
│       ├── api.ts                # ALL data fetching: fetch() to /api/v1/* with VA_PARTNER_KEY
│       └── people.ts             # mergePeople() + MergedPerson, PersonSourceLink types
├── .env.local.example            # NEXT_PUBLIC_HUB_URL, VA_PARTNER_KEY
└── package.json                  # workspace: "hazlohoy"
```

**Current location (today, before first-step PR):** the citizen pages live directly in `src/app/` of the single Next.js root. The relevant citizen pages are `a-salvo/`, `buscar/`, `mapa/`, `necesito-ayuda/`, `puedo-ayudar/`, and `persona/`. See Section 4 for the full per-page disposition table. Moving them is a file-move with import rewiring — no schema change, no API change.

**Packages imported (allowed):**
- `packages/canonical/` — enums (`HELP_CATEGORIES`, `OFFER_CATEGORIES`, `URGENCY`, `SEVERITY`, `CHECKIN_STATUS`), `LIMITS`, `VA_PARTNER_ID`, `VA_SOURCE`, `fuzzyKey`
- Standard browser/Node globals; no `packages/acl/` or `packages/permissions/` (those are server-side only)

**Packages never imported:**
- `apps/hub/` internals (`src/lib/data.ts`, `src/lib/ingest.mjs`, `src/lib/supabase/`, any `@/lib/*`)
- Supabase JS client (the hub is the Supabase boundary; hazlohoy never holds a Supabase key)

---

## 3. Contract with Other Areas

hazlohoy exposes **no contract to other areas** — it is a leaf consumer. Its inbound contract is:

| Consumed endpoint | Auth mechanism | Scope required |
|-------------------|---------------|----------------|
| `POST /api/v1/reports` | `x-api-key: VA_PARTNER_KEY` (server-side Next.js Server Action) | `reports:write` |
| `GET /api/v1/reports?type=...` | same key | `reports:read` |
| `GET /api/v1/desaparecidos?q=...` | same key | `reports:read` |
| `GET /api/v1/dedup?q=...` | same key | `dedup:read` (provisioned for future use; not exercised by current citizen pages — see Section 6) |

The `VA_PARTNER_KEY` environment variable is **never exposed to the browser** (`NEXT_PUBLIC_*` prefix is deliberately not used for the key). Server Actions and Route Handlers in `apps/hazlohoy/src/app/` inject the key server-side before forwarding to the hub.

The `api_partners` row for hazlohoy has `source = 'hazlohoy'` and `scopes = ['reports:write', 'reports:read', 'dedup:read']`. The `admin:manage` scope is not granted; hazlohoy cannot list or modify partners. Confirmed by the policy matrix in the canonical spec (Section 7.3). The `dedup:read` scope is cheap and forward-looking; it is provisioned now but not currently exercised by any hazlohoy citizen page.

---

## 4. MVP → Increment → North Star

### MVP: First-Step PR (zero schema changes)

**Goal:** extract the hazlohoy UI into its own workspace and wire all data calls through the public API.

**Per-page disposition table:**

| Page | Disposition | Notes |
|------|-------------|-------|
| `a-salvo/` | **Moves to hazlohoy** | Citizen check-in form |
| `buscar/` | **Moves to hazlohoy** | Citizen person search; uses `mergePeople()` from `src/lib/people.ts` |
| `mapa/` | **Moves to hazlohoy** | Public map of markers |
| `necesito-ayuda/` | **Moves to hazlohoy** | Help request form |
| `puedo-ayudar/` | **Moves to hazlohoy** | Aid offer form |
| `persona/[id]/` | **Moves to hazlohoy** | Individual entity page |
| `solicitud/[id]/` | **Moves to hazlohoy** | Help-request self-management (token-auth flow) |
| `solicitudes/` | **Moves to hazlohoy** | Citizen-facing request listing |
| `ayudar-fuera/` | **Moves to hazlohoy** | Diaspora offer form |
| `postular-centro/` | **Stays in apps/hub/** | Collection-center ingest form; calls hub-internal ingest path directly |
| `edificio/[id]/` | **Stays in apps/hub/** | Building damage report viewer; admin-adjacent |
| `reportar-edificio/` | **Stays in apps/hub/** | Building damage submission form |
| `galeria/` | **Stays in apps/hub/** | Photo gallery with moderation surfaces |
| `deduplicar/` | **Stays in apps/hub/** | Admin dedup reviewer console; calls `dedupeApi.ts` → FastAPI directly |
| `admin/` | **Stays in apps/hub/** | Admin panel |
| `docs/` | **Stays in apps/hub/** | Developer documentation |

The first-step PR must **not** move `/deduplicar`, `/admin`, `/docs`, `/galeria`, `/edificio`, `/reportar-edificio`, or `/postular-centro`. A new contributor should use this table as the authoritative PR scope boundary.

**What changes (for the pages that move):**
1. Create `apps/hazlohoy/` and move the citizen-facing pages listed above as "Moves to hazlohoy."
2. Add `package.json` with `"name": "hazlohoy"` and declare it as a Turborepo workspace.
3. Replace all `@/lib/data.ts` imports (which call Supabase directly) with fetch calls to `GET /api/v1/reports`, `GET /api/v1/desaparecidos` in the new `apps/hazlohoy/src/lib/api.ts`.
4. Replace all `@/lib/canonical.mjs` / `@/lib/constants.ts` imports with imports from `packages/canonical/`.
5. Replace all Server Actions that call `ingest_reports` directly with Server Actions that `POST /api/v1/reports` bearing `x-api-key: VA_PARTNER_KEY`.
6. Move `src/lib/people.ts` (which contains `mergePeople`, `MergedPerson`, `PersonSourceLink`, and related types) to `apps/hazlohoy/src/lib/people.ts`; update its `fuzzyKey` import to come from `packages/canonical/dedup.mjs`.
7. Add `apps/hazlohoy/.env.local.example` documenting `NEXT_PUBLIC_HUB_URL` and `VA_PARTNER_KEY`.

**What does not change:**
- No Supabase migrations
- No API route additions (the existing `GET /api/v1/reports` and `POST /api/v1/reports` already exist in `src/app/api/v1/reports/route.ts`)
- No change to the `api_partners` table — the VA_PARTNER_ID row already exists (seeded in `supabase/migrations/0015_api_partners.sql`)

**Current data path (today) vs. target:**

| Page / action | Today (hub-internal) | After first-step PR (public API) |
|--------------|---------------------|----------------------------------|
| `buscar/page.tsx` — person search | `searchCheckins()` → Supabase `public_checkins` direct | `GET /api/v1/reports?type=checkin&q=...` |
| `buscar/page.tsx` — missing persons | `searchMissingPersonsApi()` in `data.ts` (raw external fetch) | `GET /api/v1/desaparecidos?q=...` (ACL-wrapped; see Area 07) |
| `a-salvo/` — check-in form | Server Action → `ingest_reports` RPC directly | Server Action → `POST /api/v1/reports` with `x-api-key: VA_PARTNER_KEY` |
| `mapa/page.tsx` — map markers | `getMapMarkers()` → multiple Supabase views | `GET /api/v1/reports?type=...` keyset-paginated |
| `puedo-ayudar/` — offer form | Server Action → `ingest_reports` RPC directly | Server Action → `POST /api/v1/reports` |

**Cross-source person merge (`mergePeople`):**
Currently `src/lib/people.ts` groups checkins and desaparecidos results client-side using `fuzzyKey` from `src/lib/dedup.ts`. The file carries rich types: `MergedPerson`, `PersonSourceLink`, `PersonSourceKind`, and internal `Hit`. After the move, `apps/hazlohoy/src/lib/people.ts` (same filename, matching the source) imports `fuzzyKey` from `packages/canonical/dedup.mjs` — same logic, correct package location. See Section 6 for the life-safety implications of this merge path.

**Coordination dependency — anchor ingest partner:** the citizen `buscar/` search experience is only meaningful if at least one partner is actively pushing data into the hub. The first-step PR should be coordinated with (or gated on) at least one confirmed ingest partner row seeded in `api_partners`. **[RATIFY: recommended default — ensure the `desaparecidosterremotovenezuela.com` ingest path is live and producing records before any public hazlohoy launch; otherwise the search page returns empty results and user trust collapses immediately.]**

### Increment: Offline-first and performance hardening

After the first-step PR:

1. **Service Worker / PWA shell.** The `apps/hazlohoy/` deployment gets its own `manifest.ts` and a service worker that caches the home page and the search skeleton so the app is usable while offline. Given 2G/3G usage, this is a reliability improvement, not a polish item.
2. **Streaming SSR on `buscar/`** (`loading.tsx` + React Suspense). The current page `await`s all data sources before rendering. Streaming lets the name-input skeleton appear in ~100ms while results load in parallel.
3. **Image optimization.** Checkin photos use `next/image` with `remotePatterns` pointing only to the hub's storage hostname — this also closes a hostname-pinning gap noted in the security hardening PRs.
4. **Biometric check-duplicate UX.** Once PR #110 (FR consent) merges, `a-salvo/` gains a consent checkbox. The browser calls `/api/fr/check-duplicate` server-side (never calls `fr-api.reportavnzla.com` directly). See Section 6 for retention constraints before this ships.

### North Star

- **Entity timeline page (`/persona/[id]`).** A citizen-facing view of the entity's longitudinal event log — "reported missing day X by provider A → found in hospital Y on day Z by provider B → needs supply W → last known location camp 123." Today there is no entity-level timeline in the hub. This requires the `entity_event_log` north-star increment (Area 03) and a `GET /api/v1/entities/:id/timeline` endpoint (Area 07).
- **Multi-language UI.** The app already uses `next-intl` with `es`/`en` locale files in `src/i18n/`. After extraction, `apps/hazlohoy/` carries those locale files and adds language switching in the nav. Priority locales for diaspora: `en`, `es`, `pt`.
- **Separate Vercel deployment.** **[RATIFY: recommended default = separate Vercel project in the same Vercel org as `apps/hub/`.]** Separating deployments means hazlohoy gets its own preview URLs per PR, independent scaling, and its own edge network caching rules. `NEXT_PUBLIC_HUB_URL` points to the production hub domain. The `VA_PARTNER_KEY` is a Vercel environment secret on the hazlohoy project, not shared with the hub project.

---

## 5. Key Decisions

### hazlohoy authenticates as a peer partner, not as an internal service

Decided by maintainer steering decision SD5. The `api_partners` row for hazlohoy has `source='hazlohoy'` and scopes `['reports:write', 'reports:read', 'dedup:read']`. This makes the seam explicit and testable: if hazlohoy's integration breaks, the same test surface that validates NGO partner integrations will catch it. The `source='hazlohoy'` stamp appears in `audit_log` alongside `source='partner-ngo-xyz'` — there is no privileged exception. hazlohoy's `reports:write` scope is bounded to records with `source='hazlohoy'` only; mutation of records ingested by other partners must require `admin:write` scope, which hazlohoy never holds (see Section 6).

### VA_PARTNER_KEY stays server-side only

The key is injected via Server Actions and Route Handlers in `apps/hazlohoy/`. Citizen browsers never see it. This is enforced by:
- Using `VA_PARTNER_KEY` (no `NEXT_PUBLIC_` prefix) as the environment variable name
- Marking all data-fetching modules with `import 'server-only'` (same pattern as `src/lib/data.ts` today)
- CORS policy in `apiPolicy.mjs` excludes `x-api-key` from `Access-Control-Allow-Headers`, so a browser cannot cross-origin POST the key even if it found it

### No-account flows are first-class

The primary citizen journeys — report, search, check in — must complete with no Supabase Auth session. The hub's `POST /api/v1/reports` accepts the partner key alone; there is no user-auth requirement on write endpoints. This is a deliberate humanitarian design choice: requiring account creation in a disaster context is a barrier that costs lives.

The only session-bearing flows in hazlohoy are the manage-token routes (`/solicitud/:token` for help-request self-management) where the token in the URL substitutes for authentication. These tokens are already implemented as opaque UUIDs in the physical tables.

### Deploy target: separate Vercel project **[RATIFY]**

**[RATIFY: Recommended default = deploy `apps/hazlohoy/` as a separate Vercel project in the same org. VA_PARTNER_KEY as a Vercel environment secret scoped to that project. NEXT_PUBLIC_HUB_URL = `https://hub.venezuela-ayuda.org`.]**

Rationale: independent deployment means hazlohoy can have a production deploy without hub changes and vice versa. Turborepo's remote cache means builds still share artifacts. If the recommendation is overridden to co-deploy on the same Vercel project, the `VA_PARTNER_KEY` must still be a server-only secret and CORS must still treat hazlohoy as an external origin.

---

## 6. Risks and Blind Spots This Area Must Handle

### `dedupeApi.ts` — admin-only tool, not a citizen buscar dependency

`src/lib/dedupeApi.ts` is the admin dedup reviewer console client, used exclusively by the `/deduplicar` admin page. It calls the external FastAPI cluster (`NEXT_PUBLIC_DEDUPE_API_URL`, Azure endpoint) directly from the browser with no hub authentication. It is **not** used by `buscar/page.tsx`; the citizen search page calls `mergePeople()` from `src/lib/people.ts` with local `fuzzyKey`-based grouping. After extraction, `apps/hazlohoy/` must **not** carry `dedupeApi.ts` — it belongs in `apps/hub/` alongside the `/deduplicar` admin console.

The `GET /api/v1/dedup` hub proxy route (planned increment) is not a hard MVP dependency for any current hazlohoy citizen page. Until that route exists and a citizen dedup UX is built in hazlohoy, the `dedup:read` scope in hazlohoy's partner row is provisioned for future use only.

### fuzzyKey in the citizen search path — life-safety risk

`apps/hazlohoy/src/lib/people.ts` must import `fuzzyKey` from `packages/canonical/dedup.mjs` — not redeclare it inline and not import from the old `src/lib/dedup.ts`. The two-copy problem (see dedup-fr-moderation map) is a known drift risk; hazlohoy must not introduce a third copy.

More critically: `mergePeople()` in `buscar/` runs fuzzyKey client-side to visually group person results. A false positive here collapses two different people into one merged search card, misleading a relative searching for a missing family member. **This is a humanitarian-safety consequence.** Auto-merge in the citizen search view is as dangerous as auto-merge at ingest; `mergePeople` must be treated as a "suggest, display as separate cards when confidence is low" pattern, not a silent deduplication — and the fuzzyKey false-positive analysis gap must be resolved before the merged-card display is shipped at scale. See also Area 05 (Trust & Safety) for the confidence policy that governs when a merge can be displayed as definitive.

### Bulk data exposure via open read API

`GET /api/v1/reports` is keyset-paginated and returns all records in `public_*` views. Cross-entity timeline joins (e.g., "list all entities that moved from location A to location B in window T") should not be possible through the public API. This is an Area 07 constraint that hazlohoy must not accidentally work around by implementing client-side joins across paginated results.

### Biometric (FR) check-duplicate surface

The `/api/fr/check-duplicate` route in `apps/hub/` is rate-limited at 30 requests/minute by IP and returns a safe default on failure. hazlohoy's `a-salvo/` form calls this route server-side as part of photo upload. The citizen's photo must never be sent from the browser directly to `fr-api.reportavnzla.com`.

PR #110 (FR consent, P0 blocker) must merge before any deployment that exercises the photo upload path. Until then, the check-in form in hazlohoy must render without the FR duplicate check.

Additionally: the `check-duplicate` route must return a match-signal boolean only — it must not store or index any biometric data unless `fr_consent` is explicitly true for the submitting user. The retention window for FR match signals and any associated embeddings stored by the hub has no deletion endpoint and no GDPR/LOPD compliance review at the time of writing. **[RATIFY: recommended default — the hub stores only a boolean match-signal per submission, never raw embeddings; define a retention window (suggested: 90 days post-resolution) and a deletion endpoint before any FR-enabled hazlohoy feature ships to the public.]**

### Cross-provider PATCH mutation scope

hazlohoy holds `reports:write` scope and will issue PATCHes via Server Actions (e.g., manage-token self-management flows in `/solicitud/:token`). hazlohoy's write scope must be bounded to records with `source='hazlohoy'` only. If a hazlohoy Server Action could PATCH a record originally ingested by an NGO partner, that is a scope boundary violation. Mutation of other partners' records must require `admin:write` scope, which hazlohoy never holds. Incident response for a compromised hazlohoy key (revocation + reversal of hazlohoy-source mutations) must be documented in the hub's key-rotation runbook. Note also: key revocation propagates in ≤ 60 s via the LRU cache, during which all citizen form submissions from hazlohoy will begin returning 401s. The hazlohoy UX must handle 401 responses gracefully with a user-facing error message, not a silent failure.

### Threat model: state actors and traffickers

hazlohoy is the highest-traffic surface and the primary entry point for sensitive humanitarian data. Two threat actors are in scope:

1. **State-actor surveillance.** A person checking in as safe reveals their location and status. The public check-in display intentionally omits exact coordinates (only city-level) and strips `phone_private`. hazlohoy must never add a feature that exposes finer location or contact data to the public view.
2. **Traffickers.** The `buscar/` (person search) page is the most likely abuse surface — bulk harvesting of missing-person data. Per-key rate limiting in the hub (Area 07) is the primary control. hazlohoy must not implement client-side pagination that bypasses the server-enforced cursor.

### Dependency on Area 05 (Trust & Safety)

hazlohoy depends on Area 05 for two policies that govern citizen-facing behavior: (a) the fuzzyKey confidence threshold that determines when a merge in `mergePeople()` can be displayed as a definitive match versus two separate cards, and (b) the PATCH mutation-scope limit (source='hazlohoy' boundary). Until Area 05 documents these policies, hazlohoy must default to the conservative posture: display separate cards for any merge where the fuzzyKey match is not backed by a high-confidence signal such as a cédula match.

---

## 7. Dependencies on Other Areas

| Area | What hazlohoy needs from it |
|------|-----------------------------|
| **01 Canonical Contract** (`packages/canonical/`) | Enums, LIMITS, VA_PARTNER_ID, fuzzyKey — all imports go here after extraction |
| **02 ACL + Ingest** (`packages/acl/` + `POST /api/v1/reports`) | Write path for all citizen form submissions; buildRow runs inside the hub, hazlohoy sends raw form data |
| **04 Permissions + Partner Auth** (`packages/permissions/`) | The `VA_PARTNER_KEY` key hash must match the `api_partners` row; revocation propagates in ≤ 60 s via the LRU cache |
| **05 Trust & Safety** | fuzzyKey confidence policy (when to display a merged card vs. separate cards); PATCH mutation-scope limits for `source='hazlohoy'` records |
| **07 External Consumer API** (`apps/hub/src/app/api/v1/`) | All read endpoints consumed by hazlohoy; the `GET /api/v1/dedup` proxy route is a future dependency for any citizen-facing dedup search UI, but is not required for the MVP citizen pages |

hazlohoy has **no dependency** on Area 03 (Event Traceability) at MVP. The entity timeline page (`/persona/[id]`) is a north-star increment that gates on `entity_event_log` being built.

---

## 8. Good First Work

**Pick up this task cold, zero prior context needed:**

> **PR: Create `apps/hazlohoy/` workspace (first-step PR)**
>
> 1. Create `apps/hazlohoy/` with a minimal `package.json` (name: `"hazlohoy"`, workspace: true, depends on `packages/canonical`).
> 2. Move the citizen pages listed as "Moves to hazlohoy" in the Section 4 disposition table into `apps/hazlohoy/src/app/`. **Do not move** `/deduplicar`, `/admin`, `/docs`, `/galeria`, `/edificio`, `/reportar-edificio`, or `/postular-centro`.
> 3. Move `src/lib/people.ts` (carries `mergePeople`, `MergedPerson`, `PersonSourceLink`, `PersonSourceKind`) to `apps/hazlohoy/src/lib/people.ts`; update its `fuzzyKey` import to `packages/canonical/dedup.mjs`.
> 4. Replace every `import ... from "@/lib/canonical.mjs"` and `import ... from "@/lib/constants"` with `import ... from "@venezuela-ayuda/canonical"`.
> 5. Add `apps/hazlohoy/.env.local.example` with `NEXT_PUBLIC_HUB_URL=http://localhost:3000` and `VA_PARTNER_KEY=<your-api-key>`.
> 6. Open a draft PR; CI should pass because this is a file move with no logic change.
>
> **Definition of done:** `turbo run build --filter=hazlohoy` succeeds; no `@/lib` imports remain in `apps/hazlohoy/src/`; no admin pages are present in `apps/hazlohoy/src/app/`.

This is the first-step PR described in the synthesis (`wf1-synthesis.json` field `first_step`) and spec Section 9, Step 4. It has zero schema changes and teaches the monorepo pattern to a new contributor.

---

## Resumen (ES)

**hazlohoy** es la interfaz ciudadana del hub venezuela-ayuda. En la arquitectura objetivo vive en `apps/hazlohoy/` como un workspace de Turborepo, autenticado con `x-api-key: VA_PARTNER_KEY` (igual que cualquier socio externo) — sin importaciones directas del hub ni acceso a Supabase.

**Dos responsabilidades únicas de esta área:**
- **Latencia en conexiones lentas:** los usuarios en emergencia acceden desde móviles 2G/3G; cada ruta de renderizado debe minimizar tamaño de payload y tiempo de primer byte.
- **Flujos sin cuenta:** reportar, buscar y registrarse como a salvo no debe requerir registro. El `VA_PARTNER_KEY` se inyecta en el servidor; el navegador nunca lo recibe.

**MVP (primer PR):** mover las páginas ciudadanas a `apps/hazlohoy/` (ver tabla de disposición por página en la Sección 4), reemplazar las llamadas directas a Supabase por llamadas a `POST /api/v1/reports` y `GET /api/v1/*`, e importar enums desde `packages/canonical/`. Las páginas `/deduplicar`, `/admin`, `/galeria`, `/edificio`, `/reportar-edificio` y `/postular-centro` permanecen en `apps/hub/`. Cero cambios de esquema.

**Riesgos clave:** `dedupeApi.ts` es una herramienta exclusivamente de administración (consola `/deduplicar`) y no debe moverse a hazlohoy. La fusión de personas en `buscar/` usa `mergePeople()` de `src/lib/people.ts` con `fuzzyKey` — un falso positivo que colapsa dos personas distintas es un error de seguridad humanitaria; debe implementarse como "sugerir, mostrar tarjetas separadas" para coincidencias de baja confianza. PR #110 (consentimiento biométrico) es un bloqueador P0 antes de cualquier deploy con la función de subir foto; la ventana de retención de señales de FR requiere **[RATIFY]** antes de activar esa función.

**Adopción:** el primer PR debe coordinarse con al menos un socio de ingesta confirmado. **[RATIFY: recomendado — confirmar que la ruta de ingesta de `desaparecidosterremotovenezuela.com` esté activa antes de cualquier lanzamiento público de hazlohoy.]**

**Destino de despliegue:** proyecto Vercel separado en la misma organización. **[RATIFY: recomendado por defecto.]**

**Tarea inicial:** crear `apps/hazlohoy/` como workspace, mover las páginas ciudadanas según la tabla de la Sección 4, mover `src/lib/people.ts` a `apps/hazlohoy/src/lib/people.ts`, reemplazar los imports de `@/lib/canonical.mjs` por `@venezuela-ayuda/canonical`. Cero cambios de esquema; el PR puede completarse en un día.
