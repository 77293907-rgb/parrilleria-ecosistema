# Metas — Bloque 1 (Núcleo de Datos y Backend)

> Ver mapa general en `docs/ROADMAP.md`. Este archivo contiene SOLO el Bloque 1, dividido en 4 tramos. Ejecutar **una meta por turno**. Al cerrar una meta: marcarla `[HECHO]` (o `[EN_VERIFICACION]` si el ejecutor es Claude Desktop sin terminal), registrar el relevo en `bitacora.md` y proponer el commit.

---

## Tramo 1A — Estructura 0 (DevOps mínimo y entornos)

- `[HECHO]` **M-01 (Tramo 1A):** Monorepo base (estructura de carpetas).
  - **Ejecutor asignado:** OpenCode/Codex Free
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 0, punto 1; §1 (apps cliente)
  - **Contexto local:** `AGENTS.md`, `docs/ROADMAP.md` (sección "Estructura del Monorepo")
  - **Archivos a tocar:** `package.json` (workspaces raíz), `turbo.json` o `pnpm-workspace.yaml` (según gestor elegido)
  - **Alcance:**
    - Crear los directorios vacíos `supabase/migrations`, `supabase/seed`, `packages/shared`, `apps/api`, `apps/desktop-pos`, `apps/mobile-owner`, `apps/web` con un `.gitkeep` o `README.md` mínimo.
    - Configurar el gestor de monorepo (workspaces de npm/pnpm) apuntando a `packages/*` y `apps/*`.
    - No instalar dependencias de ningún framework todavía (eso es de cada módulo específico).
  - **Criterio de aceptación:** el comando `npm run -ws echo ok` (o equivalente del gestor elegido) lista los 5 workspaces sin error.

- `[HECHO]` **M-02 (Tramo 1A):** `.gitignore` raíz.
  - **Ejecutor asignado:** OpenCode/Codex Free
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 0, punto 1 ("secretos... no hardcodeados ni en el repo")
  - **Contexto local:** `.gitignore` existente (si lo hay)
  - **Archivos a tocar:** `.gitignore`
  - **Alcance:**
    - Excluir `node_modules/`, `dist/`, `build/`, `.env`, `.env.*` (salvo `.env.example`), `*.sqlite`, `*.log`.
    - Excluir artefactos propios de Electron/Tauri y de Expo (`.expo/`, `out/`).
  - **Criterio de aceptación:** `git status` no muestra `node_modules` ni ningún `.env` tras instalar dependencias de prueba.

- `[EN_VERIFICACION]` **M-03 (Tramo 1A):** CI básico (lint + test en cada PR).
  - **Ejecutor asignado:** OpenCode/Codex Free
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 0, punto 2
  - **Contexto local:** `package.json` raíz (de M-01)
  - **Archivos a tocar:** `.github/workflows/ci.yml`
  - **Alcance:**
    - Workflow que corre en `pull_request`: instala dependencias, ejecuta linter y `test` de los workspaces que ya tengan script definido (los que no, se saltan sin fallar el pipeline).
    - Sin paso de despliegue todavía (eso depende de que exista `apps/api` desplegable).
  - **Criterio de aceptación:** el workflow aparece y corre en un PR de prueba (verificación manual del usuario en GitHub Actions).

- `[MANUAL - NEON]` **M-04 (Tramo 1A):** Creación de proyectos Supabase `staging` y `production`.
  - **Ejecutor asignado:** Usuario + Gemini Neon
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 1, punto 1
  - **Contexto local:** ninguno (acción en el panel de Supabase)
  - **Archivos a tocar:** `.env.example` (raíz) con las claves sin valores reales
  - **Alcance:**
    - Crear 2 proyectos Supabase separados (región `sa-east-1` sugerida), uno `staging` y uno `production`.
    - Documentar en `.env.example`: `DATABASE_URL` (pooler 6543 y directa 5432), `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`.
  - **Criterio de aceptación:** ambos proyectos visibles en el dashboard de Supabase; `.env.example` commiteado sin ningún valor real.

---

## Tramo 1B — Estructura 1 (Supabase paso a paso, `[MANUAL - NEON]`)

- `[MANUAL - NEON]` **M-05 (Tramo 1B):** Enums y tablas — Dominios A–G + `refresh_tokens` + `order_daily_counters`.
  - **Ejecutor asignado:** Usuario + Gemini Neon
  - **Referencia doc:** `docs/ARQUITECTURA.md` §3.1 completo (Dominios A–G) + correcciones del Tramo 1B del prompt de sesión (JWT revocable, UUIDv7, `order_daily_counters`)
  - **Contexto local:** ninguno adicional — esta es la meta fuente, no requiere leer código previo
  - **Archivos a tocar:** `supabase/migrations/0001_schema_base.sql`
  - **Alcance:**
    - `CREATE TYPE` de los 15 ENUM del esquema y `CREATE TABLE` de las 25 tablas de los Dominios A–G, con PK en UUID (UUIDv7 en `orders`, `order_items`, `payments`, `audit_logs` mediante función SQL compatible con Supabase o generación controlada en `apps/api` — decidir y documentar la elección en el propio archivo de migración como comentario).
    - Agregar `token_version` INT en `users` (DEF 0) y tabla `refresh_tokens` (`id`, `user_id`, `token_hash`, `issued_at`, `expires_at`, `revoked_at`) para revocación/rotación real de JWT.
    - Agregar tabla `order_daily_counters` (`branch_id`, `business_date`, `last_daily_number`) — PK compuesta `(branch_id, business_date)` — para obtener `orders.daily_number` con `UPDATE ... RETURNING` atómico, análogo a `invoice_series_counters`.
  - **Criterio de aceptación:** `SELECT count(*) FROM information_schema.tables WHERE table_schema='public';` devuelve 27 (25 + `refresh_tokens` + `order_daily_counters`) en `staging`.

- `[MANUAL - NEON]` **M-06 (Tramo 1B):** Índices parciales, constraints y triggers.
  - **Ejecutor asignado:** Usuario + Gemini Neon
  - **Referencia doc:** `docs/ARQUITECTURA.md` §3.1 (notas "IDX", "IDX PARCIAL", "CHECK" de cada tabla) + §3 convenciones globales
  - **Contexto local:** `supabase/migrations/0001_schema_base.sql`
  - **Archivos a tocar:** `supabase/migrations/0002_indexes_triggers.sql`
  - **Alcance:**
    - Índices parciales: `UNIQUE (table_id) WHERE status='active'` en `table_sessions`, `UNIQUE (branch_id) WHERE status='open'` en `cash_registers`.
    - Todos los `CHECK` listados (`reserved_end > reserved_start`, `sale_price >= 0`, `stock_qty >= 0`, `quantity > 0`, `max_select >= min_select`).
    - Trigger genérico `set_updated_at` donde la tabla tenga esa columna (`bot_conversations`).
  - **Criterio de aceptación:** intentar insertar una segunda `table_session` activa para la misma mesa falla por violación de índice único parcial (prueba manual vía SQL editor de Supabase).

- `[MANUAL - NEON]` **M-07 (Tramo 1B):** Políticas RLS por rol/clave.
  - **Ejecutor asignado:** Usuario + Gemini Neon
  - **Referencia doc:** `docs/ARQUITECTURA.md` §2 ("¿Quién usa qué clave de Supabase?") + §4 Estructura 1, punto 3
  - **Contexto local:** `supabase/migrations/0001_schema_base.sql`
  - **Archivos a tocar:** `supabase/migrations/0003_rls_policies.sql`
  - **Alcance:**
    - Habilitar RLS en las 27 tablas.
    - Políticas de lectura pública solo con `anon_key` en `categories`, `products WHERE is_public=true`, `blog_posts WHERE status='published'`.
    - Ninguna política de escritura para `anon_key` en ninguna tabla (toda escritura pasa por `service_role_key` desde `apps/api`).
  - **Criterio de aceptación:** una consulta de prueba con el `anon_key` puede leer `products` públicos pero un `INSERT` con esa misma clave es rechazado por RLS.

- `[MANUAL - NEON]` **M-08 (Tramo 1B):** Realtime + buckets de Storage.
  - **Ejecutor asignado:** Usuario + Gemini Neon
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 1, punto 3 (Realtime y Storage)
  - **Contexto local:** ninguno adicional
  - **Archivos a tocar:** `supabase/migrations/0004_realtime_publication.sql` (si aplica vía SQL) + nota en `docs/ROADMAP.md` si la configuración de Storage se hace solo por dashboard
  - **Alcance:**
    - Activar replicación Realtime en `tables`, `orders`, `order_items`, `table_sessions`, `cash_registers`.
    - Crear buckets `menu-images` (público), `blog-images` (público), `invoices-files` (privado, URLs firmadas).
  - **Criterio de aceptación:** suscribirse por WebSocket a `orders` desde el panel de pruebas de Supabase y ver un evento al hacer un `UPDATE` manual de prueba.

- `[MANUAL - NEON]` **M-09 (Tramo 1B):** Seed completo + exportación de `schema_snapshot.sql` y tipos TS.
  - **Ejecutor asignado:** Usuario + Gemini Neon
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 1, punto 4
  - **Contexto local:** `supabase/migrations/*.sql`
  - **Archivos a tocar:** `supabase/seed/0001_seed.sql`, `supabase/schema_snapshot.sql`, `packages/shared/src/supabase-types.ts`
  - **Alcance:**
    - Insertar 1 `tenant`, 1 `branch`, usuarios de prueba por cada rol, 2 `floor_zones`, 12 `tables` con coordenadas, categorías, cortes de res y grupos de modificadores (término de cocción, guarniciones).
    - Exportar el esquema completo de `staging` a `supabase/schema_snapshot.sql` (vía `pg_dump --schema-only` o la herramienta equivalente del MCP de Supabase, solo lectura).
    - Generar y commitear los tipos TypeScript de Supabase en `packages/shared/src/supabase-types.ts` para que el resto de agentes trabajen en local sin volver a tocar el MCP.
  - **Criterio de aceptación:** `supabase/schema_snapshot.sql` existe y contiene las 27 tablas; `SELECT count(*) FROM tables;` devuelve 12 en `staging`.

---

## Tramo 1C — Contratos compartidos (`packages/shared`)

- `[PENDIENTE]` **M-10 (Tramo 1C):** DTOs base desde `docs/ARQUITECTURA.md` §5.
  - **Ejecutor asignado:** OpenCode/Codex Free
  - **Referencia doc:** `docs/ARQUITECTURA.md` §5 (Contratos de Datos Compartidos)
  - **Contexto local:** `packages/shared/src/supabase-types.ts` (de M-09)
  - **Archivos a tocar:** `packages/shared/src/dto/table.dto.ts`, `packages/shared/src/dto/order.dto.ts`
  - **Alcance:**
    - Trasladar literalmente `FloorTableDTO`, `TableSessionDTO`, `ProductCatalogDTO` de §5 a archivos TS tipados, re-exportando los tipos de enum (`TableStatus`, `PrepStation`) desde un único lugar.
    - Agregar los DTO equivalentes aún no listados en §5 pero necesarios para el Backend (p. ej. `OrderDTO`, `OrderItemDTO`) siguiendo exactamente los nombres de columnas de §3.1 (sin inventar campos).
  - **Criterio de aceptación:** `packages/shared` compila (`tsc --noEmit`) sin errores.

- `[PENDIENTE]` **M-11 (Tramo 1C):** Validaciones Zod.
  - **Ejecutor asignado:** OpenCode/Codex Free
  - **Referencia doc:** `docs/ARQUITECTURA.md` §3 (reglas de negocio: `CHECK` de cada tabla, montos, idempotencia)
  - **Contexto local:** `packages/shared/src/dto/*.ts` (de M-10)
  - **Archivos a tocar:** `packages/shared/src/schemas/order.schema.ts`, `packages/shared/src/schemas/auth.schema.ts`
  - **Alcance:**
    - Esquema Zod para el body de `POST /orders` (incluye `idempotency_key` obligatorio, `quantity > 0`).
    - Esquema Zod para `POST /auth/login` y `POST /qr/validate`.
  - **Criterio de aceptación:** un test unitario mínimo confirma que un payload sin `idempotency_key` es rechazado por el esquema.

---

## Tramo 1D — Estructura 2 (Backend API, micro-metas de 1–2 archivos)

- `[PENDIENTE]` **M-12 (Tramo 1D):** Setup NestJS + pooler + Swagger.
  - **Ejecutor asignado:** OpenCode/Codex Free
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 2 (intro + punto 6)
  - **Contexto local:** `supabase/schema_snapshot.sql`, `.env.example`
  - **Archivos a tocar:** `apps/api/src/main.ts`, `apps/api/src/app.module.ts`
  - **Alcance:**
    - Bootstrap de NestJS, conexión a Postgres vía pooler (puerto 6543) usando `DATABASE_URL` de entorno.
    - Montar Swagger/OpenAPI en `/api/docs` desde el día 1.
  - **Criterio de aceptación:** `GET /api/docs` responde 200 localmente contra `staging`.

- `[PENDIENTE]` **M-13 (Tramo 1D):** Auth JWT + Argon2id + revocación.
  - **Ejecutor asignado:** Claude Desktop (Filesystem MCP)
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 2, punto 1
  - **Contexto local:** `packages/shared/src/schemas/auth.schema.ts`, `supabase/schema_snapshot.sql` (tablas `users`, `refresh_tokens`)
  - **Archivos a tocar:** `apps/api/src/auth/auth.service.ts`, `apps/api/src/auth/auth.controller.ts`
  - **Alcance:**
    - Hash de contraseñas con Argon2id; access token de 10–15 min; refresh token con rotación (cada uso invalida el anterior, se guarda `token_hash` en `refresh_tokens`) y `token_version` en `users` para revocación inmediata.
    - Endpoints `/auth/login`, `/auth/refresh`, `/auth/me`, `/auth/logout`.
  - **Criterio de aceptación:** llamar `/auth/refresh` dos veces con el mismo refresh token: la segunda llamada debe responder 401 (rotación efectiva). Dejar esta verificación anotada para que el usuario la corra vía Swagger/Postman.

- `[PENDIENTE]` **M-14 (Tramo 1D):** Mesas y PIN QR anti-fuerza-bruta.
  - **Ejecutor asignado:** Claude Desktop (Filesystem MCP)
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 2, punto 2
  - **Contexto local:** `supabase/schema_snapshot.sql` (tabla `table_sessions`), `packages/shared/src/dto/table.dto.ts`
  - **Archivos a tocar:** `apps/api/src/tables/tables.service.ts`, `apps/api/src/tables/tables.controller.ts`
  - **Alcance:**
    - `POST /tables/:id/open-session`: solo rol mesero/cajero; genera `session_token` + `access_pin` de 4 dígitos; marca mesa `occupied`.
    - `POST /qr/validate`: público; valida `qr_static_token` + `access_pin` + `device_fingerprint`; aplica bloqueo progresivo (`failed_pin_attempts`, `locked_until = now() + 5 min` tras 5 fallos).
  - **Criterio de aceptación:** 5 intentos fallidos consecutivos de `/qr/validate` sobre la misma sesión devuelven 423/403 y la sexta tampoco pasa aunque el PIN sea correcto, hasta pasado `locked_until`.

- `[PENDIENTE]` **M-15 (Tramo 1D):** Comandas idempotentes + stock atómico + alerta S/700.
  - **Ejecutor asignado:** Claude Desktop (Filesystem MCP)
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 2, punto 3; §3.3 regla 3 (alerta sin bloqueo)
  - **Contexto local:** `supabase/schema_snapshot.sql` (tablas `orders`, `order_items`, `products`, `table_sessions`), `packages/shared/src/schemas/order.schema.ts`
  - **Archivos a tocar:** `apps/api/src/orders/orders.service.ts`, `apps/api/src/orders/orders.controller.ts`
  - **Alcance:**
    - `POST /orders`: exige `idempotency_key`; descuenta stock con `UPDATE products SET stock_qty = stock_qty - :cant WHERE id=:id AND stock_qty >= :cant RETURNING stock_qty` (rechaza si no hay fila); calcula precios desde Postgres, nunca del front; usa `version` para bloqueo optimista.
    - Tras confirmar, recalcula consumo acumulado de la `table_session`; si supera `service_alert_threshold_amount` y `service_alert_sent=false`, dispara notificación (stub de evento, la integración push real es de otro bloque) y marca `service_alert_sent=true`. Nunca bloquea el pedido por monto.
    - `PATCH /order-items/:id/status` para el flujo `queued → cooking → ready → served`.
  - **Criterio de aceptación:** reenviar el mismo `POST /orders` con igual `idempotency_key` no crea una segunda comanda (verificar con `SELECT count(*) FROM orders WHERE idempotency_key = '...'` → debe ser 1).

- `[PENDIENTE]` **M-16 (Tramo 1D):** Reservas + cron hold 10 min.
  - **Ejecutor asignado:** OpenCode/Codex Free
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 2, punto 4
  - **Contexto local:** `supabase/schema_snapshot.sql` (tabla `reservations`)
  - **Archivos a tocar:** `apps/api/src/reservations/reservations.service.ts`, `apps/api/src/reservations/reservations.controller.ts`
  - **Alcance:**
    - `POST /reservations/hold`: crea reserva `pending_hold` con `hold_expires_at = now() + 10 min`.
    - Cron cada 2 minutos que libera (`status='cancelled'` o similar) las reservas `pending_hold` vencidas.
  - **Criterio de aceptación:** una reserva creada con hold queda en `pending_hold`; tras simular el paso del tiempo (o esperar) y correr el cron manualmente, su estado cambia automáticamente.

- `[PENDIENTE]` **M-17 (Tramo 1D):** Caja + propinas.
  - **Ejecutor asignado:** Claude Desktop (Filesystem MCP)
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 4, punto 4 (lógica de negocio); §3.3 regla 1 (propinas separadas)
  - **Contexto local:** `supabase/schema_snapshot.sql` (tablas `cash_registers`, `payments`)
  - **Archivos a tocar:** `apps/api/src/cash/cash.service.ts`, `apps/api/src/cash/cash.controller.ts`
  - **Alcance:**
    - Apertura/cierre de `cash_registers` con índice parcial único por sede abierta; cálculo de `expected_cash`/`counted_cash`/`discrepancy` usando solo `payments.amount` (nunca `tip_amount`).
    - `payments.tip_amount` se registra y suma a `cash_registers.tips_total` en un cálculo aparte, nunca mezclado con el cuadre de venta.
  - **Criterio de aceptación:** cerrar una caja con pagos que incluyan propina muestra `discrepancy` calculado solo sobre `amount`, y `tips_total` como un número separado que coincide con `SUM(payments.tip_amount)` del turno.

- `[PENDIENTE]` **M-18 (Tramo 1D):** Adapter sandbox de Pagos QR (webhook HMAC/idempotente).
  - **Ejecutor asignado:** Claude Desktop (Filesystem MCP)
  - **Referencia doc:** `docs/ARQUITECTURA.md` §2 (flujo de pagos QR), §4 Estructura 2, punto 5 (primera parte)
  - **Contexto local:** `supabase/schema_snapshot.sql` (tabla `payments`)
  - **Archivos a tocar:** `apps/api/src/payments/payment-gateway.adapter.ts`, `apps/api/src/payments/payments.controller.ts`
  - **Alcance:**
    - Interfaz `PaymentGatewayAdapter` con una implementación sandbox (Mercado Pago o Culqi).
    - `POST /webhooks/payments`: valida firma HMAC, rechaza eventos fuera de ventana de tiempo (anti-replay), verifica `gateway_tx_id` antes de insertar (idempotencia real).
  - **Criterio de aceptación:** reenviar el mismo payload de webhook dos veces no duplica el `payment` (verificar con `SELECT count(*) FROM payments WHERE gateway_tx_id='...'` → debe ser 1).

- `[PENDIENTE]` **M-19 (Tramo 1D):** Adapter SUNAT (correlativo atómico + contingencia).
  - **Ejecutor asignado:** Claude Desktop (Filesystem MCP)
  - **Referencia doc:** `docs/ARQUITECTURA.md` §4 Estructura 2, punto 5 (segunda parte); §3.1 tabla `invoice_series_counters`
  - **Contexto local:** `supabase/schema_snapshot.sql` (tablas `invoices`, `invoice_series_counters`)
  - **Archivos a tocar:** `apps/api/src/invoicing/invoicing.adapter.ts`, `apps/api/src/invoicing/invoicing.service.ts`
  - **Alcance:**
    - Interfaz `ElectronicInvoicingAdapter` con implementación sandbox (NubeFact/Greenter).
    - El correlativo se obtiene con `UPDATE invoice_series_counters SET last_correlative = last_correlative + 1 WHERE ... RETURNING last_correlative` dentro de la misma transacción que inserta el `invoice` (nunca `MAX(correlative)+1`).
    - Si SUNAT no responde, el `invoice` queda `sunat_status='pending'` para reintento posterior (contingencia).
  - **Criterio de aceptación:** disparar dos emisiones "simultáneas" (en secuencia rápida) para la misma serie no genera `correlative` repetido ni hueco (verificar con `SELECT correlative FROM invoices ORDER BY issued_at`).

---

## Resumen de conteo por tramo

| Tramo | Metas | Ejecutor principal |
| :--- | :--- | :--- |
| 1A | M-01 a M-04 (4) | OpenCode/Codex Free (3) + Usuario/Neon (1) |
| 1B | M-05 a M-09 (5) | Usuario + Gemini Neon (5) |
| 1C | M-10 a M-11 (2) | OpenCode/Codex Free (2) |
| 1D | M-12 a M-19 (8) | Claude Desktop (5) + OpenCode/Codex Free (3) |
| **Total Bloque 1** | **19 metas** | |
