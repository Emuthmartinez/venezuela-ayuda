# Arquitectura — Venezuela Ayuda HUB

> Versión en inglés: [ARCHITECTURE.md](./ARCHITECTURE.md)
>
> **Estado:** Arquitectura objetivo canónica, junio 2026. Reemplaza todas las propuestas previas.
> **Licencia:** MIT — decisión tomada. Pendiente: crear el archivo `LICENSE` en la raíz del repositorio (bloqueador de cualquier afirmación de código abierto).

Venezuela Ayuda es una plataforma humanitaria centralizada y de código abierto que consolida reportes de crisis provenientes de múltiples fuentes (ONGs, gobierno, voluntarios, ciudadanos) en un único HUB canónico con rastreo completo de procedencia, control de acceso basado en roles y una pista de auditoría inalterable. La estrella norte de la plataforma es la **tasa de resolución**: ¿con qué frecuencia un reporte lleva a un resultado humano concreto y verificable de forma independiente?

---

## Visión general por capas

```mermaid
graph TD
    subgraph consumers["Consumidores (pares, iguales)"]
        HLH[apps/hazlohoy<br/>UI ciudadana]
        EXT[Socio externo<br/>ONG / cliente API gov]
    end

    subgraph hub["apps/hub — Núcleo de la Plataforma"]
        API["/api/v1/*<br/>superficie HTTP versionada"]
        ACL["packages/acl<br/>buildRow() + adaptadores"]
        PERM["packages/permissions<br/>RBAC + auth de socios"]
        CAN["packages/canonical<br/>enums + fuzzyKey"]
        INGEST["RPC ingest_reports<br/>(mutación atómica + auditoría)"]
        AUDIT["audit_log<br/>semilla de eventos inmutable"]
        VIEWS["vistas public_*<br/>cortafuegos PII (ACL saliente)"]
    end

    subgraph db["Supabase / Postgres"]
        T1[checkins]
        T2[help_requests]
        T3[help_offers]
        T4[damaged_reports]
        AP[api_partners]
        AL[audit_log]
    end

    HLH -- "Bearer VA_PARTNER_KEY" --> API
    EXT -- "Bearer partner_key" --> API
    API -- "checkPartnerKey()" --> PERM
    API -- "buildRow(raw, source)" --> ACL
    ACL -- "CanonicalRow" --> INGEST
    INGEST -- "upsert atómico + auditoría" --> T1
    INGEST --> T2
    INGEST --> T3
    INGEST --> T4
    INGEST --> AL
    API -- "SELECT FROM" --> VIEWS
    VIEWS -- "filtra PII" --> T1
    VIEWS --> T2
    VIEWS --> T3
    VIEWS --> T4
    PERM -- "búsqueda key_hash" --> AP
    ACL --> CAN
    PERM --> CAN
```

La capa de Confianza y Seguridad (Área 05) opera dentro de `packages/acl/` (juzgamiento) y `packages/permissions/` (redes de confianza de socios) — no es un servicio separado en el MVP.

---

## Áreas de la plataforma

| # | Área | Paquete / carpeta | Contrato expuesto |
|---|------|-------------------|-------------------|
| 01 | [Contrato Canónico](./docs/architecture/areas/01-canonical-contract.md) | `packages/canonical/` | Enums, `LIMITS`, `VA_PARTNER_ID`, `fuzzyKey()` |
| 02 | [ACL + Ingesta](./docs/architecture/areas/02-acl-ingest.md) | `packages/acl/` + `apps/hub/src/app/api/v1/reports/` | `buildRow(raw, source): CanonicalRow` |
| 03 | [Trazabilidad de Eventos](./docs/architecture/areas/03-event-traceability.md) | `apps/hub/supabase/migrations/` + futuro `packages/event-log/` | `audit_log` (MVP) → `entity_event_log` (norte) |
| 04 | [Permisos + Auth de Socios](./docs/architecture/areas/04-permissions-partner-auth.md) | `packages/permissions/` + migraciones RBAC | `checkPartnerKey()`, `getUserPermissions()`, `user_permissions()` SQL |
| 05 | [Confianza y Seguridad](./docs/architecture/areas/05-trust-and-safety.md) | `packages/acl/` (juzgamiento) + `packages/permissions/` (redes) | Ponderación de confianza de proveedor × confianza de evento × corroboración |
| 06 | [App Consumidora hazlohoy](./docs/architecture/areas/06-hazlohoy-consumer-app.md) | `apps/hazlohoy/` | Ninguno — consumidor hoja; datos solo por `fetch('/api/v1/*')` |
| 07 | [API de Consumidores Externos](./docs/architecture/areas/07-external-consumer-api.md) | `apps/hub/src/app/api/v1/` | `POST /reports`, `GET /reports`, `GET /reports/{id}/history`, `GET /dedup`, `GET /desaparecidos` |
| 08 | [Grafo de Conocimiento + Mapeo LLM](./docs/architecture/areas/08-knowledge-graph-llm-mapping.md) | `packages/acl/` + `packages/canonical/` + migraciones | `attributes JSONB` + etapa de normalización LLM + grafo de entidades (nodos + bordes con procedencia/confianza) + `pgvector` |

---

## MVP frente a Norte Estrella

### MVP — sistema actual re-expresado (sin reescrituras de esquema)

El MVP **no es una reescritura** — es el sistema funcionando de hoy, reorganizado con seams de propiedad claros y dos cambios aditivos.

**Incremento 1 — Extracción de paquetes + apps/hazlohoy (sin cambio de esquema)**

- Mover `src/lib/canonical.mjs` → `packages/canonical/index.mjs`
- Mover `buildRow()` + cada caso del switch → `packages/acl/index.ts` + `packages/acl/adapters/{checkin,help_request,help_offer,damaged_report,collection_center}.ts`
- Mover la UI de hazlohoy → `apps/hazlohoy/`; conectar las llamadas API a `/api/v1/reports` con la clave `VA_PARTNER_ID`
- Consolidar la duplicación de `fuzzyKey`: mover `scripts/dedup-lib.mjs` → `packages/canonical/dedup.mjs`, eliminar `src/lib/dedup.ts`
- Corregir el bug de desbordamiento LRU en `apiAuth.mjs`: reemplazar `cache.clear()` por un bucle que desaloja el 10 % más antiguo

**Incremento 2 — RBAC + consentimiento (solo migraciones aditivas)**

- Fusionar PR #97 (arreglando la errata) → tablas `permissions`, `roles`, `role_permissions`, `user_roles` + función SQL `user_permissions()`
- Agregar la redacción de campos de PR #103 como migración aditiva sobre #97
- Fusionar PR #110 (barrera de consentimiento para reconocimiento facial) → columna `fr_consent`, `shouldIndexForFR()` — **bloqueador P0 antes de cualquier despliegue público**
- Verificar la cobertura de limitación de velocidad por clave y extenderla a la nueva ruta `/api/v1/dedup` (la limitación de velocidad dual-backend ya existe vía `rateLimit.ts` — Postgres-primario + respaldo en memoria; la ruta de dedup es nueva y debe ser cubierta al agregarse)

**Incremento 3 — Brechas de seguridad (sin cambio de esquema)**

- Agregar ruta proxy `/api/v1/dedup`; eliminar las llamadas directas del navegador a FastAPI en `dedupeApi.ts`
- Envolver el pull de `data.ts` para desaparecidos en un adaptador ACL equivalente a `buildRow` con sello de fuente `source='desaparecidos-api'`
- Agregar archivo `LICENSE` (MIT — decisión tomada)

### Norte Estrella (incrementos nombrados, sin compromiso de fecha)

- **`entity_event_log`**: libro de eventos por entidad, reemplazando `audit_log` como almacén primario de trazabilidad — contrato definido en el [Área 03](./docs/architecture/areas/03-event-traceability.md)
- **Columnas `entity_type` + `entity_subtype`**: capa delgada sobre las tablas físicas que habilita consultas por tipo sin reescritura de esquema
- **Tipo centros de acopio**: nuevo adaptador ACL externo + acceso de escritura para socios + pista de auditoría completa — decisión de mantenimiento ya establecida
- **Edge Functions de ingesta programada**: APIs externas ingeridas a través del mismo pipeline de ingesta que los reportes de socios
- **Réplica de lectura multi-región**: para la latencia de la diáspora **[RATIFY]** — jurisdicción de alojamiento pendiente de revisión legal
- **Esquema OpenAPI**: contrato legible por máquina para integraciones de socios

---

## Modelo de entidad

### Tipos actuales (MVP — estos 5, re-expresados)

| tipo wire | tabla física | vista public_* | campo subtipo | adaptador ACL |
|-----------|-------------|----------------|---------------|---------------|
| missing_person / checkin | checkins | public_checkins | status (CHECKIN_STATUS) | packages/acl/adapters/checkin.ts |
| help_request | help_requests | public_help_requests | — | packages/acl/adapters/help_request.ts |
| help_offer | help_offers | public_help_offers | category (OFFER_CATEGORIES) | packages/acl/adapters/help_offer.ts |
| damaged_building | damaged_reports | public_damaged_reports | — | packages/acl/adapters/damaged_report.ts |
| (interno) | collection_centers | public_collection_centers | — | packages/acl/adapters/collection_center.ts |

**Nota — patrón de subtipos implícito:** los tipos wire `missing_person` y `checkin` comparten la tabla `checkins` mediante el discriminador de estado (`status=LOOKING_FOR_SOMEONE` forzado en ingesta para `missing_person`). Este es el único subtipo implícito del modelo actual; los demás tipos tienen tablas dedicadas.

**Nota — excepción de procedencia en `collection_centers`:** esta entidad rompe el patrón estándar. No tiene `external_id`, no tiene índice único `(source, external_id)`, no tiene `dedup_key` y no es accesible mediante `POST /api/v1/reports` (solo mediante acciones de servidor internas vía RPC). La ingesta es un INSERT simple, no un upsert idempotente. Además, el campo `contact` **sí** se expone en `public_collection_centers` (a diferencia de todas las demás vistas que lo suprimen). El trabajo norte incluye agregar acceso de escritura externo para socios con idempotencia completa.

### Tablas de retransmisión de privacidad (solo servidor)

Dos tablas adicionales implementan el patrón de contacto sin exposición de PII:

| tabla | FK | rol |
|-------|----|-----|
| `sightings` | `checkins(id)` | El localizador reporta un avistamiento; el sistema notifica al reportante original mediante `manage_token` sin exponer el contacto del localizador |
| `request_responses` | `help_requests(id)` | El voluntario responde a una necesidad; el sistema notifica al solicitante original |

Ambas son tablas solo de servidor: no tienen vista `public_*` y no se exponen en ningún endpoint externo.

### Ejemplo trabajado: entidad longitudinal

Una persona reportada como desaparecida (día X, proveedor A) → encontrada en el hospital 789 (día Y, proveedor B) → necesita suministro XYZ → en campamento de refugiados 123 es **una sola entidad** con una línea de tiempo de eventos trazable, no cuatro reportes separados. La resolución de identidad (dedup / reconocimiento facial / cédula) es el núcleo de enlace.

La resolución de identidad utiliza un enfoque conservador: **sugerir, confirmar por humano** para baja confianza; fusión automática solo para claves de alta confianza (cédula). Una fusión errónea de identidad es un **error de seguridad vital** — no existe análisis de tasa de falsos positivos para `fuzzyKey` en el contexto de personas desaparecidas; este análisis debe preceder a cualquier aumento de escala.

### Campos de procedencia (tablas principales, sellados en la ingesta)

```
source        TEXT NOT NULL   -- de api_partners.source, no falsificable
external_id   TEXT            -- ID propio del socio para el registro
dedup_key     TEXT            -- fuzzyKey(nombre) para dedup entre fuentes
ingested_at   TIMESTAMPTZ     -- sellado por el servidor, no suministrado por el cliente
```

### Cómo agregar un nuevo tipo (proceso de 3 pasos)

1. Agregar un nuevo archivo de adaptador en `packages/acl/adapters/{nuevotipo}.ts` implementando `buildTypeRow(raw): TypeRow`
2. Agregar un caso al despachador `switch(type)` en `packages/acl/index.ts` llamando al nuevo adaptador
3. Agregar la nueva migración: tabla física O columna de subtipo + una vista `public_{nuevotipo}` que elimine los campos PII

No se necesita tabla de registro, no se necesita paso de generación de código. **El archivo de adaptador ES el registro.** Ver `docs/HOW_TO_ADD_A_TYPE.md`.

---

## Capa ACL (Anti-Corruption Layer)

### ACL de entrada: buildRow()

Ubicación: `packages/acl/index.ts`

```typescript
buildRow(raw: unknown, source: string): CanonicalRow
// lanza ValidationError si el tipo es desconocido o faltan campos obligatorios
// sella: source (de la clave de socio), dedup_key (fuzzyKey), ingested_at (servidor)
// enruta: contact.phone → phone_private (nunca en vistas public_*)
// limita: lat/lng al cuadro delimitador de Venezuela
```

Cada adaptador en `packages/acl/adapters/{type}.ts` recibe el payload raw específico del tipo y devuelve una fila tipada. El despachador en `packages/acl/index.ts` enruta por `raw.type`.

### ACL de salida: vistas public_*

Las vistas `public_*` son el cortafuegos de PII. Son la **única** superficie de datos expuesta a los endpoints de lectura `/api/v1/`. El acceso directo a las tablas nunca se concede a los roles `anon` o `authenticated` — solo a `service_role` (utilizado por los RPCs de ingesta).

Campos excluidos de todas las vistas `public_*`:

- `phone_private`
- `email_private`
- `fr_vector` (embedding de reconocimiento facial)
- `fr_consent` (flag de consentimiento — solo interno)
- `audit_log.old_data`, `audit_log.new_data` (restringido a PII, solo service_role)

Excepción: `public_collection_centers` expone el campo `contact` (datos organizacionales, no PII individual).

---

## Pipeline de ingesta de eventos

```
POST /api/v1/reports
  └─ checkPartnerKey(cabecera Authorization)       ← packages/permissions/apiAuth.ts
       └─ [para cada registro en el lote, máx. 200]
            └─ buildRow(raw, partner.source)        ← packages/acl/index.ts
                 └─ ingest_reports(rows[])          ← RPC de Supabase (service_role)
                      ├─ INSERT / UPSERT en tabla física (conflicto dedup_key)
                      └─ INSERT en audit_log (acción, old_data, new_data, actor)
```

El RPC `ingest_reports` es atómico: si falla cualquier fila, todo el lote se revierte. El `dedup_key` (fuzzyKey del campo nombre) es el objetivo de conflicto de upsert — la misma persona reportada por múltiples socios se fusiona en una sola fila, con `audit_log` registrando la cadena de procedencia.

---

## Trazabilidad de eventos + Resolución de nivel de verdad

### MVP: audit_log (activo)

Esquema (migración 0016):

```sql
audit_log (
  id          BIGINT GENERATED ALWAYS AS IDENTITY,
  table_name  TEXT NOT NULL,
  record_id   UUID NOT NULL,
  action      TEXT NOT NULL CHECK (action IN ('INSERT','UPDATE','DELETE')),
  old_data    JSONB,          -- restringido a PII: solo service_role
  new_data    JSONB,          -- restringido a PII: solo service_role
  changed_at  TIMESTAMPTZ DEFAULT now(),
  changed_by  TEXT            -- fuente del socio o ID de usuario
)
```

EXECUTE en los RPCs `ingest_reports` y `patch_report` solo se concede a `service_role`. El registro de auditoría es de solo adición — no se concede UPDATE ni DELETE a ningún rol.

### Patrón de consulta de nivel de verdad (disponible hoy)

```sql
SELECT new_data
FROM audit_log
WHERE record_id = $entity_id
  AND changed_at <= $as_of
ORDER BY id DESC
LIMIT 1;
```

### Juzgamiento de nivel de verdad: confianza de proveedor × confianza de evento × corroboración

El nivel de verdad no es un flag binario: es un **juzgamiento ponderado por confianza** sobre los eventos de una entidad. La fórmula operativa:

```
confianza_campo = confianza_proveedor × confianza_evento × factor_corroboración
```

- **Alta confianza** → auto-publicar (encima del umbral configurable)
- **Confianza mixta / baja** → escalar a revisión humana
- La confianza es por campo/por claim, no por entidad completa

Las PATCH entre proveedores permiten a cualquier socio mutar cualquier reporte → los niveles de confianza de proveedor, los límites de alcance de mutación y la respuesta a incidentes (revocación de clave + reversión) son controles obligatorios **[RATIFY]** — pendiente de política operativa documentada.

### Norte Estrella: entity_event_log

Contrato definido (aún no construido):

```sql
entity_event_log (
  id           BIGINT GENERATED ALWAYS AS IDENTITY,
  entity_id    UUID NOT NULL,
  entity_type  TEXT NOT NULL,   -- 'checkin' | 'help_request' | 'help_offer' | 'damaged_building'
  event_type   TEXT NOT NULL,   -- 'ingested' | 'updated' | 'merged' | 'retracted'
  payload      JSONB NOT NULL,
  actor        TEXT NOT NULL,   -- fuente del socio o ID de usuario
  stamped_at   TIMESTAMPTZ DEFAULT now()
)
```

Cuando se construya, `entity_event_log` se convierte en el almacén primario de trazabilidad y `audit_log` se conserva solo para auditoría de mutaciones internas.

---

## Modelo de permisos unificado

### RBAC (esquema PR #97)

```sql
permissions      (id, name, description)
roles            (id, name, description)
role_permissions (role_id, permission_id)
user_roles       (user_id, role_id)
-- Función SQL:
user_permissions(uid uuid) RETURNS SETOF TEXT
```

### Modelo de alcance de socios (api_partners)

```sql
api_partners (
  id          UUID PRIMARY KEY,
  name        TEXT,
  key_hash    TEXT UNIQUE,   -- sha256 de la clave API, nunca en claro
  source      TEXT UNIQUE,   -- sellado en cada fila que ingesta este socio
  scopes      TEXT[],        -- ej. ['reports:write', 'reports:read', 'dedup:read']
  active      BOOLEAN,
  revoked_at  TIMESTAMPTZ
)
```

### Matriz de política (ejemplo concreto)

| Actor | reports:write | reports:read | dedup:read | admin:manage |
|-------|--------------|-------------|------------|--------------|
| hazlohoy (VA_PARTNER_ID) | sí | sí | sí | no |
| Socio ONG | sí | solo su fuente | sí | no |
| Usuario admin (RBAC rol=admin) | sí | sí | sí | sí |
| Voluntario (RBAC rol=volunteer) | no | solo public_* | no | no |
| anon / no autenticado | no | no | no | no |

### Redacción a nivel de campo (capa PR #103)

Migración aditiva sobre PR #97: una tabla `field_redactions` mapea (rol, nombre_tabla, nombre_campo) → redactado, aplicado en la capa de vistas. Los socios sin alcance `admin` ven null en los campos redactados.

---

## Superficie de API de consumidores externos

URL base: `https://hub.venezuela-ayuda.org/api/v1/`

Todas las rutas requieren: `Authorization: Bearer {partner_key}`

| Método | Ruta | Descripción | Alcance requerido |
|--------|------|-------------|-------------------|
| POST | /reports | Ingesta por lote (máx. 200 registros) | reports:write |
| GET | /reports | Lectura filtrada (solo vistas public_*) | reports:read |
| GET | /reports/{id}/history | Historial de auditoría público de una entidad (proyección de audit_log, sin PII) | ninguno (público) |
| GET | /dedup?q={nombre} | Proxy autenticado al servicio FastAPI de dedup | dedup:read |
| GET | /desaparecidos | Endpoint humanitario nombrado (envuelto en ACL) | reports:read |
| GET | /partners (admin) | Gestión del registro de socios | admin:manage |

**hazlohoy** es un socio registrado con `source='hazlohoy'` y `VA_PARTNER_ID`. Llama exactamente a esta superficie de API. Sin rutas de importación internas, sin acceso a la base de datos, sin ruta privilegiada. Si hazlohoy necesita una capacidad que no existe en esta superficie de API, la capacidad se agrega a la superficie de API — no como un atajo interno.

**Advertencia de seguridad crítica:** La rama `feat/originalcat-api-hospitalizados` (Azure transparent proxy) **NUNCA debe fusionarse** — sus 7 rutas catch-all omiten completamente la autenticación, el ACL y la auditoría del HUB.

---

## Estructura de repositorio + ruta de migración

### Diseño objetivo del monorepo

```
venezuela-ayuda/                          # raíz git
├── turbo.json                            # configuración de pipeline Turborepo
├── package.json                          # raíz de espacio de trabajo (pnpm workspaces)
├── LICENSE                               # MIT — PENDIENTE DE CREAR
│
├── apps/
│   ├── hub/                              # LA PLATAFORMA (app Next.js 16 existente, renombrada)
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   └── api/
│   │   │   │       └── v1/
│   │   │   │           ├── reports/route.ts        # POST ingesta + GET lectura
│   │   │   │           ├── reports/[id]/route.ts   # GET + PATCH recurso individual
│   │   │   │           ├── reports/[id]/history/route.ts  # GET historial público
│   │   │   │           ├── dedup/route.ts          # NUEVO: proxy autenticado a FastAPI
│   │   │   │           └── partners/route.ts       # gestión de socios (solo admin)
│   │   │   └── middleware.ts             # limitación de velocidad (ya implementada vía rateLimit.ts)
│   │   └── supabase/
│   │       └── migrations/               # todas las migraciones SQL (0001–actual)
│   │
│   └── hazlohoy/                         # CONSUMIDOR PAR (frontend extraído — PRIMER PASO)
│       ├── src/
│       │   └── lib/
│       │       └── api.ts                # llama a /api/v1/* con clave VA_PARTNER_ID
│       └── .env.local.example            # NEXT_PUBLIC_HUB_URL + VA_PARTNER_KEY
│
├── packages/
│   ├── canonical/                        # CONTRATO COMPARTIDO
│   │   ├── index.mjs                     # HELP_CATEGORIES, OFFER_CATEGORIES, URGENCY,
│   │   │                                 # SEVERITY, CHECKIN_STATUS, REQUEST_STATUS,
│   │   │                                 # LIMITS, VA_PARTNER_ID, VA_SOURCE
│   │   └── dedup.mjs                     # fuzzyKey() — movido desde scripts/dedup-lib.mjs
│   │
│   ├── acl/                              # ACL DE ENTRADA (buildRow + adaptadores por tipo)
│   │   ├── index.ts                      # despachador buildRow() + JSDoc "cómo agregar un tipo"
│   │   └── adapters/
│   │       ├── checkin.ts                # tipos wire: missing_person + checkin → checkins
│   │       ├── help_request.ts           # tipo wire: help_request → help_requests
│   │       ├── help_offer.ts             # tipo wire: help_offer → help_offers
│   │       ├── damaged_report.ts         # tipo wire: damaged_building → damaged_reports
│   │       └── collection_center.ts      # interno: collection_centers (INSERT simple)
│   │
│   └── permissions/                      # RBAC + AUTH DE SOCIOS
│       ├── apiAuth.ts                    # caché LRU para búsqueda de key_hash (desbordamiento corregido)
│       └── userPermissions.ts            # wrapper para función SQL user_permissions()
│
├── scripts/
│   └── dedup-lib.mjs                     # re-exporta desde packages/canonical/dedup.mjs
│                                         # (compatibilidad retroactiva para scripts existentes)
└── docs/
    ├── OPEN_SOURCE_FORKING.md
    ├── HOW_TO_ADD_A_TYPE.md              # NUEVO: guía de 3 pasos para nuevos tipos de entidad
    ├── areas/                            # documentación de áreas de la plataforma
    ├── adr/                              # registros de decisiones de arquitectura
    └── ARQUITECTURA.md                   # este archivo
```

### Ruta de migración desde la app Next.js única actual

| Paso | Qué se mueve | ¿Cambio de esquema? | Trabajo necesario |
|------|-------------|---------------------|-------------------|
| 1 | Raíz → `apps/hub/`, agregar turbo.json + pnpm workspaces | No | Primer PR |
| 2 | `src/lib/canonical.mjs` → `packages/canonical/index.mjs` | No | Primer PR |
| 3 | `buildRow()` + casos switch → `packages/acl/adapters/` | No | Segundo PR |
| 4 | hazlohoy UI → `apps/hazlohoy/`, conectar a `/api/v1/` | No | **PRIMER PASO** |
| 5 | `scripts/dedup-lib.mjs` → `packages/canonical/dedup.mjs` | No | Con paso 2 |
| 6 | Fusionar PR #97 (RBAC) + PR #103 (redacción de campos) | Sí (aditivo) | Después del paso 1 |
| 7 | Fusionar PR #110 (consentimiento FR) | Sí (aditivo) | Bloqueador P0 |
| 8 | Agregar ruta proxy `/api/v1/dedup` + cobertura de rate limit | No | Incremento 3 |
| 9 | Envolver `data.ts` de desaparecidos en adaptador ACL | No | Incremento 3 |
| 10 | Crear archivo `LICENSE` (MIT) | No | Incremento 3 |

Los pasos 1–5 no tienen cambios de esquema y pueden publicarse en una semana.

---

## No funcionales

### Privacidad y consentimiento biométrico

- La columna `fr_consent` es obligatoria antes de cualquier llamada a `frIndexPerson` (PR #110, bloqueador P0)
- Los vectores FR están excluidos de todas las vistas `public_*`
- El HUB debe almacenar una señal de coincidencia, no los embeddings biométricos brutos
- Política de retención de datos biométricos: indefinida — **[RATIFY]** requiere decisión del equipo de mantenimiento + revisión legal bajo la ley venezolana de protección de datos y obligaciones GDPR para usuarios de la diáspora
- Endpoint de eliminación de vectores FR: aún no implementado — necesario antes de cualquier afirmación de cumplimiento

### Privacidad de la API abierta y vigilancia

La API de lectura abierta permite la cosecha masiva de movimientos de personas. Los controles requeridos antes del despliegue público:

- Registro de acceso por clave de socio con detección de obtención masiva
- Limitación de velocidad por clave en todas las rutas `/api/v1/`: ya implementada vía `rateLimit.ts` (Postgres-primario con respaldo en memoria); la nueva ruta `/api/v1/dedup` debe ser cubierta al agregarse
- Considerar la prohibición de joins de línea de tiempo entre entidades en la API pública **[RATIFY]**

### Modelo de amenazas

Amenazas que el diseño debe nombrar explícitamente:

- **Actores estatales** que utilizan el HUB para vigilancia de personas desaparecidas
- **Tratantes de personas** que explotan datos de movimiento o identidad
- **Proveedores maliciosos o comprometidos** que envenenan registros a través de PATCH entre proveedores
- **Clave comprometida** que inunda el pipeline de ingesta

La naturaleza de código abierto del proyecto es una resiliencia anti-incautación: cualquier intento de clausura judicial puede bifurcarse. La jurisdicción de alojamiento y la postura legal frente a procesos judiciales requieren decisión del equipo de mantenimiento **[RATIFY]**.

### Gobernanza de código abierto

- Archivo `LICENSE`: ausente — crear con licencia MIT (decisión tomada); ninguna afirmación de código abierto es válida hasta que se cree
- Política de divulgación de seguridad: sin política aún — requiere un correo electrónico nombrado del equipo de mantenimiento u organización
- Requisito de CLA: indefinido — debe decidirse antes de que se acepte el primer PR externo
- Proceso de revisión de PR: indefinido para contribuyentes públicos

Ver `docs/OPEN_SOURCE_FORKING.md` para la lista de verificación actual.

### Seguridad operacional

- Limitación de velocidad: implementada vía `rateLimit.ts` (Postgres-primario `rate_limit_hit` + respaldo en memoria; GET: 120 req/min por IP, POST: 120 req/min por fuente de socio). La nueva ruta `/api/v1/dedup` debe incluirse en la cobertura al agregarse.
- Rama Azure proxy: `feat/originalcat-api-hospitalizados` **nunca debe fusionarse** (7 rutas catch-all omiten toda autenticación/ACL/auditoría)
- `dedupeApi.ts`: el acceso directo del navegador a FastAPI debe reemplazarse antes de que dedup se exponga a socios

### Seguridad humanitaria

- Tasa de falsos positivos de `fuzzyKey`: no existe análisis; los falsos positivos en el dedup de personas desaparecidas tienen consecuencias de seguridad vital — el análisis debe preceder a cualquier aumento de escala
- La estrella norte de tasa de resolución es manipulable: distinguir entre resuelto reclamado y verificado de forma independiente **[RATIFY]**
- Adopción / arranque en frío: el HUB solo es una fuente de verdad si las organizaciones envían datos. ¿Cuáles son los primeros 1-2 proveedores ancla que se comprometerán a enviar datos? Nombrar candidatos concretos (ej. Cruz Roja Venezuela, UNHCR) e incentivo (acceso exclusivo a métricas agregadas, co-branding) — decisión pendiente de estrategia de mantenimiento. **[RATIFY]**

---

## Delta Actual → Objetivo

| Subsistema | Estado actual | Estado objetivo | Tipo de cambio |
|------------|--------------|-----------------|----------------|
| Diseño de repositorio | App Next.js única en raíz | Monorepo Turborepo: apps/hub + apps/hazlohoy + packages/ | Movimiento de archivos, sin cambio de lógica |
| canonical.mjs | `src/lib/canonical.mjs` en hub | `packages/canonical/index.mjs` (compartido) | Movimiento de archivos |
| buildRow() | `src/lib/ingest.mjs` en hub | `packages/acl/index.ts` + adapters/ | Movimiento de archivos + división |
| fuzzyKey | Dos copias (scripts/ + src/lib/) | Una copia en `packages/canonical/dedup.mjs` | Eliminar duplicado |
| hazlohoy | Importa internos de hub directamente | App independiente, llama solo a `/api/v1/*` | Extracción + recableado |
| RBAC | Sin sistema de roles (PR #96/#97/#103 en competencia) | Esquema de 4 tablas PR #97 + redacción PR #103 | Migración aditiva |
| Consentimiento FR | `frIndexPerson` incondicional (PR #110 sin fusionar) | Controlado por `shouldIndexForFR` + columna `fr_consent` | Migración aditiva + barrera de código |
| API de dedup | Navegador → FastAPI directamente | Navegador → `/api/v1/dedup` → FastAPI | Nueva ruta proxy |
| desaparecidos | Pull SSR sin procesar, sin procedencia | Envuelto en ACL con sello de fuente | Cambio de código en data.ts |
| LRU de apiAuth | `cache.clear()` en desbordamiento (bug) | Desalojar el 10 % más antiguo | Corrección de 8 líneas |
| Limitación de velocidad | Implementada (Postgres-primario + respaldo en memoria) | Extender cobertura a nueva ruta /api/v1/dedup | Extensión mínima |
| Trazabilidad de eventos | audit_log (semilla MVP) | audit_log ahora; entity_event_log como norte nombrado | Migración futura |
| LICENSE | Ausente | Agregado (MIT — decisión tomada) | Nuevo archivo |

---

## Tareas de "buen primer trabajo" por área

| Área | Tarea de inicio en frío |
|------|------------------------|
| 01 Contrato Canónico | Mover `canonical.mjs` y `dedup-lib.mjs` a `packages/canonical/`, actualizar todas las rutas de importación — movimiento puro de archivos, sin cambio de lógica |
| 02 ACL + Ingesta | Extraer el caso `help_request` del `switch(type)` en `src/lib/ingest.mjs` a `packages/acl/adapters/help_request.ts`, agregar una prueba unitaria que afirme que `buildRow` rechaza un tipo desconocido |
| 03 Trazabilidad de Eventos | Escribir una consulta SQL en `docs/queries/entity-history.sql` que reproduzca las entradas de `audit_log` para un `record_id` dado para reconstruir su historial de estado |
| 04 Permisos + Auth de Socios | Corregir el bug de desbordamiento LRU de `apiAuth.mjs`: reemplazar `cache.clear()` con un bucle de desalojo que elimina el 10 % más antiguo de las entradas — 8 líneas de código |
| 05 Confianza y Seguridad | Documentar la tasa de falsos positivos de `fuzzyKey` en `docs/areas/05-trust-and-safety.md` con al menos 20 pares de nombres venezolanos de prueba |
| 06 hazlohoy | Crear `apps/hazlohoy/` moviendo la fuente de UI existente, agregar un `package.json` que lo declare como workspace, reemplazar todas las importaciones directas de `src/lib` con importaciones de `packages/canonical` |
| 07 API de Consumidores Externos | Agregar `GET /api/v1/desaparecidos` como una ruta nombrada que envuelve el pull existente de `data.ts` pero sella `source='desaparecidos-api'` y devuelve solo columnas de la vista `public_checkins` |

---

## Decisiones de diseño clave

Las decisiones de arquitectura formales se rastrean en `docs/adr/`. Las decisiones de dirección del equipo de mantenimiento son:

- **SD1 Empezar pequeño:** un seed mínimo de tipo+subtipo + proceso "cómo agregar un tipo"; sin taxonomía inicial, sin tabla de registro de tipos en la BD (registro-como-código: un archivo de adaptador por tipo)
- **SD2 Monorepo:** Turborepo con apps/hub/, apps/hazlohoy/, packages/{canonical,acl,permissions}/; mantener las tablas físicas existentes (`checkins`, `help_requests`, `help_offers`, `damaged_reports`, `collection_centers`) + audit_log + api_partners + vistas public_* — migraciones aditivas + movimientos de archivos, NO una reescritura
- **SD3 Trazabilidad de eventos como área nombrada:** audit_log es la semilla, entity_event_log es el incremento norte definido
- **SD4 Descomponer áreas de propiedad:** ocho áreas con seams claros, cada una con una carpeta/paquete único, un contrato expuesto y una tarea de "buen primer trabajo"
- **SD5 hazlohoy = consumidor par:** se autentica como socio registrado vía VA_PARTNER_ID; sin ruta de importación interna privilegiada; sin acceso a base de datos

Ver también: `docs/adr/0001-canonical-contract.md`, `docs/colaboracion/estrategia-de-ramas-y-proteccion.md`, `STRATEGY.md`.

---

## Resumen (ES)

Este documento es el router de arquitectura objetivo en español para Venezuela Ayuda HUB. Describe la estructura de monorepo Turborepo (apps/hub, apps/hazlohoy, packages/canonical, packages/acl, packages/permissions), el modelo de entidad longitudinal con trazabilidad de eventos, la capa ACL con buildRow() y adaptadores por tipo, el modelo de permisos RBAC unificado, y la superficie de API de consumidores externos. Las ocho áreas de la plataforma (01 Contrato Canónico, 02 ACL + Ingesta, 03 Trazabilidad de Eventos, 04 Permisos + Auth de Socios, 05 Confianza y Seguridad, 06 hazlohoy, 07 API de Consumidores Externos, 08 Grafo de Conocimiento + Mapeo LLM) tienen seams de propiedad claros y tareas de inicio en frío definidas. Las decisiones que requieren aprobación humana o legal están marcadas inline como **[RATIFY]**. Para la versión en inglés ver [ARCHITECTURE.md](./ARCHITECTURE.md).
