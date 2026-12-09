# Arquitectura y Plan Maestro de Desarrollo: Ecosistema Integral para Parrillería

> **Estado del documento:** Consolidado para desarrollo (v1.1)  
> **Propósito:** Documento rector de arquitectura, base de datos, contratos de integración y plan de trabajo para el equipo de desarrollo.  
> **Enfoque:** Software escalable, seguro, multi-negocio (*multi-tenant*), desplegable en producción y diseñado con estándares profesionales de industria.  
> **Cambios en esta versión:** Se incorporan correcciones de seguridad, concurrencia y resiliencia operativa identificadas en la revisión técnica: control de correlativos de facturación sin condición de carrera, idempotencia de comandas/pagos, operación offline del POS, endurecimiento de PIN de mesa QR, estrategia explícita de RLS/claves de Supabase, revocación de sesiones JWT y una capa de DevOps/observabilidad previa a producción.

---

## 1. Visión General del Ecosistema

El sistema resuelve la operación integral de un restaurante parrillero de carnes de res, preparado desde el día 1 para escalar a múltiples negocios y sedes bajo un mismo dueño. Se compone de **una única fuente de verdad (PostgreSQL en Supabase)**, **un Backend API unificado** y **tres aplicaciones cliente**:

1. **Web Pública & Módulo QR en Mesa:** Carta dinámica en vivo, blog de curiosidades gastronómicas, reservas con pre-órdenes, auto-pedido en mesa mediante sesión única anti-abuso (QR + PIN) y asistente conversacional (Fase 3).
2. **App de Escritorio (POS Salón, Parrilla y Caja):** Mapa interactivo de mesas tipo "cancha" en 2D, gestión de comandas con términos de cocción, pantalla KDS para Parrilla/Barra, arqueo de caja, cobros con QR (Yape/Plin vía pasarela) y facturación electrónica (SUNAT).
3. **App Móvil del Dueño:** Panel ejecutivo multi-negocio con métricas en tiempo real (ventas, costos, margen bruto, estado de caja) y alertas críticas (anulaciones, stock bajo de cortes).

---

## 2. Arquitectura de Conexión entre Aplicaciones

Todas las aplicaciones comparten la misma base de datos PostgreSQL alojada en **Supabase**, pero **ninguna ejecuta lógica crítica de dinero o seguridad directamente desde el frontend**. Se utiliza un **modelo híbrido**:

```text
┌──────────────────────┐   ┌──────────────────────────┐   ┌──────────────────────┐
│   WEB PÚBLICA & QR   │   │  APP ESCRITORIO (POS)    │   │   APP MÓVIL DUEÑO    │
│ (Next.js / React)    │   │ (Electron / Tauri + Web) │   │ (React Native/Flutter)│
└──────────┬───────────┘   └────────────┬─────────────┘   └──────────┬───────────┘
           │                            │                            │
           │ HTTPS REST (JSON + JWT)    │ HTTPS REST (JSON + JWT)    │ HTTPS REST (JSON + JWT)
           ▼                            ▼                            ▼
┌────────────────────────────────────────────────────────────────────────────────┐
│                        BACKEND API UNIFICADO (El Cerebro)                      │
│  • Autenticación JWT (Access + Refresh) & Control de Roles (RBAC)              │
│  • Lógica de negocio: validación PIN QR, stock, cálculo de totales, auditoría  │
│  • Patrón Adapter: Facturación Electrónica (SUNAT) y Pasarela de Pagos (QR)    │
└───────────────────┬───────────────────────────────────────┬────────────────────┘
                    │ Conexión segura (Connection Pool)     │ Webhooks / HTTPS
                    ▼                                       ▼
┌───────────────────────────────────────────┐   ┌────────────────────────────────┐
│          SUPABASE (Nube Única)            │   │     SERVICIOS EXTERNOS         │
│  1. PostgreSQL 16 (25 tablas, ACID)       │   │  • Pasarela Pagos (MercadoPago │
│  2. Supabase Realtime (WebSockets)  ◄─────┼───┼───  / Culqi / Izipay) -> Yape  │
│  3. Supabase Storage (Fotos, XML, PDF)    │   │  • Facturador SUNAT (NubeFact  │
└───────────────────────────────────────────┘   │     / Greenter Sandbox)        │
                                                └────────────────────────────────┘
```

### ¿Cómo fluye la comunicación exactamente?
1. **Operaciones de Escritura y Reglas Críticas (Frontend → Backend API → PostgreSQL):**
   * Crear pedidos, validar el PIN de una mesa QR, abrir/cerrar caja, emitir boletas/facturas, anular comandas o confirmar reservas siempre pasan por el **Backend API**.
   * El Backend valida el token JWT, verifica el rol del usuario en `user_tenant_roles`, ejecuta transacciones SQL (`BEGIN ... COMMIT`) y registra cambios sensibles en `audit_logs`.
2. **Actualizaciones en Tiempo Real (Supabase Realtime → Apps):**
   * El mapa de mesas ("cancha") en el POS, la pantalla del parrillero (KDS) y las alertas en la app del dueño se suscriben vía WebSockets a **Supabase Realtime** sobre las tablas `tables`, `orders`, `order_items` y `cash_registers`.
   * Cuando un cliente confirma un pedido por QR o el parrillero marca un corte como `ready`, todas las pantallas suscritas se actualizan en milisegundos sin recargar.
3. **Archivos Estáticos y Comprobantes (Supabase Storage):**
   * Las fotos de cortes, portadas del blog y los archivos XML/PDF/CDR de SUNAT se almacenan en buckets de Supabase Storage, guardando únicamente la URL en PostgreSQL.
4. **Pagos QR y Facturación (Backend API ↔ Servicios Externos):**
   * Al elegir pago con Yape/Plin, el Backend solicita un QR dinámico a la pasarela (en modo *sandbox*), devuelve el `qr_payload` al POS y espera un **Webhook** de confirmación para marcar el pago como `completed`. El endpoint de webhook valida la firma HMAC, **rechaza mensajes fuera de una ventana de tolerancia de tiempo (anti-replay)** y es idempotente: recibir el mismo evento dos veces no debe duplicar el pago (se verifica `gateway_tx_id` antes de insertar).
   * Al emitir comprobante, el Backend invoca un **Adapter** desacoplado hacia el proveedor SUNAT y guarda la respuesta y enlaces en `invoices`.

### ¿Quién usa qué clave de Supabase? (crítico para que RLS no sea solo cosmético)
Como la autenticación de negocio es un **JWT propio** (no Supabase Auth), hay que ser explícitos sobre qué credencial usa cada capa, porque la `service_role_key` **ignora RLS por completo**:

| Cliente | Clave que usa | Qué puede hacer |
| :--- | :--- | :--- |
| Backend API | `SUPABASE_SERVICE_ROLE_KEY` (solo en servidor, nunca en el bundle de ningún frontend) | Lectura/escritura total; es quien aplica las reglas de negocio reales. |
| Web Pública / POS / App Dueño (si leen directo de Postgres/Storage) | `SUPABASE_ANON_KEY` | Solo lo que las políticas RLS permitan explícitamente (catálogo `is_public = true`, `blog_posts` publicados, assets de Storage públicos). **Nunca** escritura directa. |

Con esto, "RLS habilitado" deja de ser una ilusión de seguridad: la `service_role_key` concentra el riesgo en el backend (que sí audita y valida), y la `anon_key` queda acotada por políticas reales para cualquier lectura directa desde el cliente. Adicionalmente, como defensa en profundidad contra un error humano en un query del backend (olvidar el filtro `tenant_id`), se recomienda reforzar con políticas RLS a nivel de Postgres usando una variable de sesión (`SET app.tenant_id = '...'`) incluso en las conexiones que usa el backend.

---

## 3. Esquema de Base de Datos

> **Motor:** PostgreSQL 16+ (alojado en Supabase)  
> **Convenciones globales:**
> * PK como `UUID`. En tablas de alta frecuencia de escritura (`orders`, `order_items`, `payments`, `audit_logs`) usar **UUIDv7** en vez de `gen_random_uuid()` (v4): al ser ordenable por tiempo, evita la fragmentación de índices que sí produce un UUID aleatorio bajo alto volumen de inserciones.
> * Montos monetarios en `NUMERIC(10,2)`. Regla de redondeo fijada: el IGV se calcula y redondea **por línea** (`order_items`), y el total del comprobante es la suma de líneas ya redondeadas — nunca redondear solo el total, para evitar descuadres frente a SUNAT.
> * Fechas en `TIMESTAMPTZ` (UTC).
> * Integridad histórica: `ON DELETE RESTRICT` en tablas transaccionales; nunca se borran ventas, se anulan con `status = 'voided'`.
> * Concurrencia: toda operación que decremente un contador compartido (stock, correlativo de factura) se hace con `UPDATE ... WHERE <condición> RETURNING` atómico o bloqueo explícito (`SELECT ... FOR UPDATE`) — nunca con un `SELECT` seguido de un `UPDATE` separado.
> * Toda escritura iniciada por un cliente que puede reintentar una petición (POS con conexión inestable, formulario web) lleva un `idempotency_key` único para que un reintento no duplique la operación.

### 3.1. Catálogo de Tablas (25 Tablas en 7 Dominios)

#### Dominio A: Multi-Negocio, Seguridad y Auditoría
| Tabla | Columnas y Tipos | Claves y Restricciones |
| :--- | :--- | :--- |
| **`tenants`** | `id` UUID, `business_name` VARCHAR(150), `trade_name` VARCHAR(150), `ruc` VARCHAR(11), `logo_url` TEXT, `currency` CHAR(3), `tax_rate` NUMERIC(5,2), `is_active` BOOLEAN, `created_at` TIMESTAMPTZ | **PK:** `id` · **UQ:** `ruc` · **DEF:** `currency='PEN'`, `tax_rate=18.00` |
| **`branches`** | `id` UUID, `tenant_id` UUID, `name` VARCHAR(100), `address` TEXT, `phone` VARCHAR(20), `opening_time` TIME, `closing_time` TIME, `is_active` BOOLEAN, `created_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `tenant_id → tenants.id` (`RESTRICT`) |
| **`users`** | `id` UUID, `full_name` VARCHAR(120), `email` VARCHAR(150), `password_hash` TEXT, `phone` VARCHAR(20), `is_active` BOOLEAN, `last_login_at` TIMESTAMPTZ, `created_at` TIMESTAMPTZ | **PK:** `id` · **UQ:** `email` |
| **`user_tenant_roles`** | `id` UUID, `user_id` UUID, `tenant_id` UUID, `branch_id` UUID (NULL = todas las sedes), `role` ENUM(`owner`, `admin`, `cashier`, `waiter`, `grill_master`), `is_active` BOOLEAN | **PK:** `id` · **FK:** `user_id`, `tenant_id`, `branch_id` · **UQ:** `(user_id, tenant_id, branch_id)` |
| **`audit_logs`** | `id` UUID, `tenant_id` UUID, `branch_id` UUID, `user_id` UUID, `action` VARCHAR(60), `entity_name` VARCHAR(60), `entity_id` UUID, `old_data` JSONB, `new_data` JSONB, `ip_address` INET, `created_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `tenant_id`, `user_id` · **IDX:** `(tenant_id, created_at DESC)` · **Regla:** `old_data`/`new_data` se arman desde una función de serialización con lista blanca de columnas — nunca un `row_to_json(*)` directo — para excluir siempre `password_hash`, `access_pin`, `webhook_raw` y cualquier dato de tarjeta/pasarela. |

#### Dominio B: Mapa "Cancha" de Mesas y Sesiones QR Anti-Abuso
| Tabla | Columnas y Tipos | Claves y Restricciones |
| :--- | :--- | :--- |
| **`floor_zones`** | `id` UUID, `branch_id` UUID, `name` VARCHAR(80), `grid_cols` INT, `grid_rows` INT, `display_order` INT, `is_active` BOOLEAN | **PK:** `id` · **FK:** `branch_id → branches.id` (`CASCADE`) |
| **`tables`** | `id` UUID, `zone_id` UUID, `code` VARCHAR(20), `capacity` INT, `pos_x` INT, `pos_y` INT, `width` INT, `height` INT, `shape` ENUM(`rect`, `circle`, `square`), `status` ENUM(`available`, `occupied`, `reserved`, `cleaning`), `qr_static_token` VARCHAR(64), `is_active` BOOLEAN | **PK:** `id` · **FK:** `zone_id → floor_zones.id` · **UQ:** `(zone_id, code)`, `qr_static_token` |
| **`table_sessions`** | `id` UUID, `table_id` UUID, `opened_by_user_id` UUID, `session_token` VARCHAR(64), `access_pin` CHAR(4), `status` ENUM(`active`, `closed`, `expired`), `service_alert_threshold_amount` NUMERIC(10,2), `service_alert_sent` BOOLEAN, `failed_pin_attempts` INT, `locked_until` TIMESTAMPTZ, `expires_at` TIMESTAMPTZ, `created_at` TIMESTAMPTZ, `closed_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `table_id`, `opened_by_user_id` · **UQ:** `session_token` · **IDX PARCIAL:** `UNIQUE (table_id) WHERE status = 'active'` · **DEF:** `failed_pin_attempts=0`, `service_alert_threshold_amount=700.00`, `service_alert_sent=false` · **Regla PIN:** tras 5 intentos fallidos de `access_pin` se setea `locked_until = now() + 5 min` y `/qr/validate` rechaza la sesión hasta esa hora, además de aplicar rate limit por IP/`device_fingerprint` a nivel de gateway. **Regla de monto:** este campo **no bloquea ni exige aprobación** — es puramente informativo. Ver 3.3. |
| **`table_session_devices`** | `id` UUID, `session_id` UUID, `device_fingerprint` VARCHAR(128), `guest_alias` VARCHAR(40), `is_blocked` BOOLEAN, `joined_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `session_id → table_sessions.id` (`CASCADE`) · **UQ:** `(session_id, device_fingerprint)` |

#### Dominio C: Clientes, Reservas y Pre-órdenes
| Tabla | Columnas y Tipos | Claves y Restricciones |
| :--- | :--- | :--- |
| **`customers`** | `id` UUID, `tenant_id` UUID, `full_name` VARCHAR(120), `phone` VARCHAR(20), `email` VARCHAR(150), `doc_type` ENUM(`DNI`, `RUC`, `CE`, `PASSPORT`), `doc_number` VARCHAR(20), `no_show_count` INT, `is_blacklisted` BOOLEAN, `created_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `tenant_id` · **UQ:** `(tenant_id, phone)` |
| **`reservations`** | `id` UUID, `branch_id` UUID, `table_id` UUID, `customer_id` UUID, `reservation_code` VARCHAR(12), `party_size` INT, `reserved_start` TIMESTAMPTZ, `reserved_end` TIMESTAMPTZ, `status` ENUM(`pending_hold`, `confirmed`, `seated`, `completed`, `cancelled`, `no_show`), `hold_expires_at` TIMESTAMPTZ, `source` ENUM(`web_bot`, `web_form`, `pos_manual`), `notes` TEXT, `created_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `branch_id`, `table_id`, `customer_id` · **UQ:** `reservation_code` · **CHECK:** `reserved_end > reserved_start` |
| **`reservation_preorders`** | `id` UUID, `reservation_id` UUID, `product_id` UUID, `quantity` INT, `modifiers_snapshot` JSONB, `notes` VARCHAR(200) | **PK:** `id` · **FK:** `reservation_id` (`CASCADE`), `product_id` (`RESTRICT`) · **CHECK:** `quantity > 0` |

#### Dominio D: Carta de Parrillería, Costos y Modificadores
| Tabla | Columnas y Tipos | Claves y Restricciones |
| :--- | :--- | :--- |
| **`categories`** | `id` UUID, `tenant_id` UUID, `name` VARCHAR(80), `slug` VARCHAR(90), `display_order` INT, `is_public` BOOLEAN, `is_active` BOOLEAN | **PK:** `id` · **FK:** `tenant_id` · **UQ:** `(tenant_id, slug)` |
| **`products`** | `id` UUID, `tenant_id` UUID, `category_id` UUID, `sku` VARCHAR(30), `name` VARCHAR(120), `description` TEXT, `sale_price` NUMERIC(10,2), `cost_price` NUMERIC(10,2), `image_url` TEXT, `prep_station` ENUM(`grill`, `bar`, `kitchen`, `none`), `is_available` BOOLEAN, `is_public` BOOLEAN, `track_stock` BOOLEAN, `stock_qty` INT, `low_stock_alert` INT, `is_active` BOOLEAN | **PK:** `id` · **FK:** `tenant_id`, `category_id` · **UQ:** `(tenant_id, sku)` · **CHECK:** `sale_price >= 0`, `stock_qty >= 0` · **Regla de concurrencia:** el descuento de stock se hace con `UPDATE products SET stock_qty = stock_qty - :cant WHERE id=:id AND stock_qty >= :cant RETURNING stock_qty`; si no retorna fila, el pedido se rechaza por falta de stock — nunca leer el stock y restar en un paso separado. |
| **`modifier_groups`** | `id` UUID, `tenant_id` UUID, `name` VARCHAR(80), `min_select` INT, `max_select` INT, `is_required` BOOLEAN, `is_active` BOOLEAN | **PK:** `id` · **FK:** `tenant_id` · **CHECK:** `max_select >= min_select` |
| **`modifiers`** | `id` UUID, `group_id` UUID, `name` VARCHAR(80), `extra_price` NUMERIC(10,2), `is_available` BOOLEAN, `display_order` INT | **PK:** `id` · **FK:** `group_id → modifier_groups.id` (`CASCADE`) |
| **`product_modifier_groups`** | `product_id` UUID, `modifier_group_id` UUID, `display_order` INT | **PK Compuesta:** `(product_id, modifier_group_id)` · **FK:** `product_id`, `modifier_group_id` |

#### Dominio E: Comandas y Flujo en Parrilla / Barra
| Tabla | Columnas y Tipos | Claves y Restricciones |
| :--- | :--- | :--- |
| **`orders`** | `id` UUID, `branch_id` UUID, `daily_number` INT, `table_id` UUID, `table_session_id` UUID, `reservation_id` UUID, `waiter_id` UUID, `customer_id` UUID, `order_type` ENUM(`dine_in`, `takeaway`, `preorder`), `source` ENUM(`pos`, `table_qr`, `web_bot`), `status` ENUM(`pending_approval`, `open`, `in_progress`, `ready`, `paid`, `voided`), `subtotal` NUMERIC(10,2), `discount_amount` NUMERIC(10,2), `tax_amount` NUMERIC(10,2), `total_amount` NUMERIC(10,2), `void_reason` TEXT, `idempotency_key` VARCHAR(64), `version` INT, `created_at` TIMESTAMPTZ, `closed_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `branch_id`, `table_id`, `table_session_id`, `reservation_id`, `waiter_id`, `customer_id` · **IDX:** `(branch_id, status, created_at DESC)` · **UQ:** `idempotency_key` · **DEF:** `version=1` (se incrementa en cada `UPDATE` para bloqueo optimista: ediciones concurrentes sobre la misma comanda desde dos dispositivos detectan conflicto en vez de pisarse silenciosamente) |
| **`order_items`** | `id` UUID, `order_id` UUID, `product_id` UUID, `ordered_by_device_id` UUID, `product_name_snapshot` VARCHAR(120), `quantity` INT, `unit_price_snapshot` NUMERIC(10,2), `unit_cost_snapshot` NUMERIC(10,2), `line_total` NUMERIC(10,2), `prep_station` ENUM(`grill`, `bar`, `kitchen`, `none`), `station_status` ENUM(`pending_approval`, `queued`, `cooking`, `ready`, `served`, `voided`), `notes` VARCHAR(250), `sent_to_station_at` TIMESTAMPTZ, `ready_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `order_id` (`CASCADE`), `product_id` (`RESTRICT`), `ordered_by_device_id` (`SET NULL`) |
| **`order_item_modifiers`** | `id` UUID, `order_item_id` UUID, `modifier_id` UUID, `group_name_snapshot` VARCHAR(80), `modifier_name_snapshot` VARCHAR(80), `extra_price_snapshot` NUMERIC(10,2) | **PK:** `id` · **FK:** `order_item_id` (`CASCADE`), `modifier_id` (`RESTRICT`) |

#### Dominio F: Caja, Pagos QR / Yape y Facturación Electrónica
| Tabla | Columnas y Tipos | Claves y Restricciones |
| :--- | :--- | :--- |
| **`cash_registers`** | `id` UUID, `branch_id` UUID, `opened_by_user_id` UUID, `closed_by_user_id` UUID, `opened_at` TIMESTAMPTZ, `closed_at` TIMESTAMPTZ, `opening_amount` NUMERIC(10,2), `expected_cash` NUMERIC(10,2), `counted_cash` NUMERIC(10,2), `discrepancy` NUMERIC(10,2), `tips_total` NUMERIC(10,2), `status` ENUM(`open`, `closed`), `notes` TEXT | **PK:** `id` · **FK:** `branch_id`, `opened_by_user_id`, `closed_by_user_id` · **IDX PARCIAL:** `UNIQUE (branch_id) WHERE status = 'open'` · **DEF:** `tips_total=0` · **Regla:** `expected_cash`/`counted_cash`/`discrepancy` reflejan **solo ventas**; `tips_total` se calcula aparte como `SUM(payments.tip_amount)` del turno y no participa en el arqueo de venta ni en ningún reporte de ingresos del negocio — ver 3.3. |
| **`payments`** | `id` UUID, `order_id` UUID, `cash_register_id` UUID, `received_by_user_id` UUID, `method` ENUM(`cash`, `yape_qr`, `plin_qr`, `card`, `transfer`), `amount` NUMERIC(10,2), `tip_amount` NUMERIC(10,2), `status` ENUM(`pending`, `completed`, `failed`, `refunded`), `gateway_provider` VARCHAR(40), `gateway_tx_id` VARCHAR(100), `qr_payload` TEXT, `qr_expires_at` TIMESTAMPTZ, `webhook_raw` JSONB, `idempotency_key` VARCHAR(64), `paid_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `order_id` (`RESTRICT`), `cash_register_id` (`RESTRICT`), `received_by_user_id` · **UQ:** `gateway_tx_id`, `idempotency_key` · **IDX:** `(status, paid_at DESC)` para reconciliación diaria · **DEF:** `tip_amount=0` · **Regla:** `amount` es el pago de la cuenta (lo que sí va a `orders.total_amount` e `invoices`); `tip_amount` es la propina, un campo aparte que nunca se suma al monto facturado ni paga IGV. |
| **`invoices`** | `id` UUID, `order_id` UUID, `tenant_id` UUID, `branch_id` UUID, `related_invoice_id` UUID, `document_type` ENUM(`boleta`, `factura`, `nota_credito`), `series` VARCHAR(4), `correlative` INT, `customer_doc_type` ENUM(`DNI`, `RUC`, `CE`, `NONE`), `customer_doc_number` VARCHAR(15), `customer_name` VARCHAR(150), `customer_address` TEXT, `subtotal` NUMERIC(10,2), `igv_amount` NUMERIC(10,2), `total_amount` NUMERIC(10,2), `sunat_status` ENUM(`pending`, `accepted`, `rejected`, `voided`), `xml_url` TEXT, `pdf_url` TEXT, `cdr_url` TEXT, `provider_response` JSONB, `issued_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `order_id`, `tenant_id`, `branch_id`, `related_invoice_id` · **UQ:** `(tenant_id, document_type, series, correlative)` · **IDX:** `(tenant_id, sunat_status)` para la cola de reintento ante SUNAT |
| **`invoice_series_counters`** | `tenant_id` UUID, `branch_id` UUID, `document_type` ENUM(`boleta`, `factura`, `nota_credito`), `series` VARCHAR(4), `last_correlative` INT | **PK Compuesta:** `(tenant_id, document_type, series)` · **Uso:** el correlativo **nunca** se calcula con `MAX(correlative)+1` sobre `invoices` (condición de carrera entre dos cajas emitiendo a la vez). Se obtiene con `UPDATE invoice_series_counters SET last_correlative = last_correlative + 1 WHERE tenant_id=... AND document_type=... AND series=... RETURNING last_correlative` dentro de la misma transacción que crea el `invoice`, garantizando correlativos sin huecos ni duplicados. |

#### Dominio G: Web Pública (Curiosidades) y Bot Conversacional
| Tabla | Columnas y Tipos | Claves y Restricciones |
| :--- | :--- | :--- |
| **`blog_posts`** | `id` UUID, `tenant_id` UUID, `author_id` UUID, `title` VARCHAR(180), `slug` VARCHAR(200), `excerpt` VARCHAR(300), `content_markdown` TEXT, `cover_image_url` TEXT, `tag` VARCHAR(50), `status` ENUM(`draft`, `published`, `archived`), `published_at` TIMESTAMPTZ, `created_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `tenant_id`, `author_id` · **UQ:** `(tenant_id, slug)` |
| **`bot_conversations`** | `id` UUID, `tenant_id` UUID, `branch_id` UUID, `customer_id` UUID, `reservation_id` UUID, `session_key` VARCHAR(100), `messages_log` JSONB, `status` ENUM(`active`, `converted`, `abandoned`), `created_at` TIMESTAMPTZ, `updated_at` TIMESTAMPTZ | **PK:** `id` · **FK:** `tenant_id`, `branch_id`, `customer_id`, `reservation_id` |

### 3.2. Diagrama Entidad-Relación (Mermaid)

```mermaid
erDiagram
    TENANTS ||--o{ BRANCHES : "tiene"
    TENANTS ||--o{ USER_TENANT_ROLES : "asigna"
    USERS ||--o{ USER_TENANT_ROLES : "posee"
    BRANCHES ||--o{ USER_TENANT_ROLES : "delimita"
    TENANTS ||--o{ AUDIT_LOGS : "registra"
    USERS ||--o{ AUDIT_LOGS : "ejecuta"

    BRANCHES ||--o{ FLOOR_ZONES : "divide"
    FLOOR_ZONES ||--o{ TABLES : "ubica"
    TABLES ||--o{ TABLE_SESSIONS : "abre"
    USERS ||--o{ TABLE_SESSIONS : "habilita"
    TABLE_SESSIONS ||--o{ TABLE_SESSION_DEVICES : "vincula"

    TENANTS ||--o{ CUSTOMERS : "fideliza"
    BRANCHES ||--o{ RESERVATIONS : "recibe"
    TABLES ||--o{ RESERVATIONS : "asigna"
    CUSTOMERS ||--o{ RESERVATIONS : "solicita"
    RESERVATIONS ||--o{ RESERVATION_PREORDERS : "anticipa"
    PRODUCTS ||--o{ RESERVATION_PREORDERS : "incluye"

    TENANTS ||--o{ CATEGORIES : "organiza"
    CATEGORIES ||--o{ PRODUCTS : "agrupa"
    TENANTS ||--o{ MODIFIER_GROUPS : "define"
    MODIFIER_GROUPS ||--o{ MODIFIERS : "contiene"
    PRODUCTS ||--o{ PRODUCT_MODIFIER_GROUPS : "admite"
    MODIFIER_GROUPS ||--o{ PRODUCT_MODIFIER_GROUPS : "aplica_a"

    BRANCHES ||--o{ ORDERS : "procesa"
    TABLES ||--o{ ORDERS : "genera"
    TABLE_SESSIONS ||--o{ ORDERS : "origina"
    RESERVATIONS ||--o| ORDERS : "convierte"
    ORDERS ||--o{ ORDER_ITEMS : "detalla"
    PRODUCTS ||--o{ ORDER_ITEMS : "vende"
    ORDER_ITEMS ||--o{ ORDER_ITEM_MODIFIERS : "personaliza"
    MODIFIERS ||--o{ ORDER_ITEM_MODIFIERS : "selecciona"

    BRANCHES ||--o{ CASH_REGISTERS : "opera"
    ORDERS ||--o{ PAYMENTS : "cobra"
    CASH_REGISTERS ||--o{ PAYMENTS : "arquea"
    ORDERS ||--o{ INVOICES : "factura"
    INVOICES ||--o| INVOICES : "rectifica"
    TENANTS ||--o{ INVOICE_SERIES_COUNTERS : "controla_correlativo"

    TENANTS ||--o{ BLOG_POSTS : "publica"
    BRANCHES ||--o{ BOT_CONVERSATIONS : "atiende"
    RESERVATIONS ||--o| BOT_CONVERSATIONS : "concreta"
```

### 3.3. Reglas de Negocio Definidas

**1. Propinas: siempre separadas de la venta.**
La propina nunca es parte de `orders.total_amount` ni de `invoices` (no paga IGV ni figura en el comprobante fiscal). Se captura en `payments.tip_amount`, un campo independiente del monto cobrado por la cuenta. En el cierre de caja, `cash_registers.tips_total` se calcula aparte de `expected_cash`/`counted_cash`/`discrepancy`, de modo que el cuadre de ventas del turno nunca se contamina con dinero que es del personal, no del negocio. El ticket impreso y la pantalla de cobro siempre muestran "Consumo" y "Propina" en líneas separadas.

**2. No hay división de cuenta por comensal — se resuelve con pedidos independientes.**
En la práctica de esta parrillería, lo normal es un **pedido compartido** por mesa (ej. 4 platos para repartir entre comensales) o, si el grupo quiere cuentas separadas, simplemente se generan **varios `orders` independientes desde el inicio** para la misma mesa (ya soportado por el modelo actual: `table_id` no es único por `order`, y cada `order` tiene sus propios `payments`). **No se construye** ninguna tabla ni lógica de "split" proporcional de un mismo pedido entre comensales — sería complejidad innecesaria para un caso de uso que ya se resuelve pidiendo por separado.

**3. No existe monto mínimo ni bloqueo por monto — solo una alerta de atención a partir de S/ 700.**
Dado que un corte de parrilla bueno va de S/ 40 a S/ 150+ por plato, es normal y esperado que el consumo de una mesa supere varios cientos de soles sin que eso sea señal de abuso. Por lo tanto:
- El sistema **nunca bloquea ni exige aprobación de un pedido por su monto**: si el cliente puede pagarlo, puede pedirlo.
- `table_sessions.service_alert_threshold_amount` (S/ 700.00 por defecto, configurable por el dueño) es **puramente un disparador de notificación**, no un control de acceso: al superarse, se avisa al área de servicio/anfitrión (vía push en la App del Dueño o en el rol `admin` de turno) para que un encargado se acerque a la mesa y ofrezca una atención más personalizada (anfitrión dedicado, cortesía, verificación de que todo esté bien) — nunca para interrumpir ni condicionar el consumo.
- Esta alerta es independiente de la confirmación de legitimidad del pedido QR (`pending_approval`), que sigue existiendo para que un mesero valide que el pedido autoservicio es real antes de enviarlo a parrilla, sin relación con el monto.

---

## 4. Plan de Trabajo Detallado por Estructura

### Estructura 0: Fundación de DevOps, Entornos y Observabilidad
**Objetivo:** Que desde el primer sprint exista una base operativa segura, no solo código funcional. Esto se hace antes o en paralelo a la Estructura 1, no al final.

1. **Entornos separados:** proyecto de Supabase distinto para `staging` y `production` (nunca probar contra la base real del negocio); variables de entorno y secretos gestionados por entorno (no hardcodeados ni en el repo).
2. **CI/CD:** pipeline que corra linter + pruebas automáticas en cada PR, y despliegue controlado a `staging` antes de `production`.
3. **Backups y recuperación:** habilitar *Point-in-Time Recovery* en Supabase y **probar al menos una restauración real** antes de salir a producción (un backup nunca probado no es un backup confiable).
4. **Observabilidad:** logging estructurado del Backend API, captura de errores (ej. Sentry), monitoreo de uptime del backend y de las integraciones críticas (pasarela de pagos, SUNAT), con alertas si una falla se sostiene más de X minutos.
5. **Rate limiting y protección perimetral:** límite de peticiones por IP/dispositivo en endpoints públicos sensibles (`/qr/validate`, `/reservations/hold`, `/auth/login`) para frenar fuerza bruta y scraping.
6. **Prueba de carga:** simular el tráfico de una noche de viernes/sábado en hora pico contra `staging` antes del lanzamiento real.

---

### Estructura 1: Base de Datos e Infraestructura (Supabase)
**Objetivo:** Levantar la base de datos productiva, habilitar tiempo real y preparar datos semilla para desbloquear al equipo de frontend.

1. **Configuración inicial en Supabase:**
   * Crear proyecto en Supabase (región más cercana, ej. São Paulo `sa-east-1`).
   * Configurar variables de entorno: `DATABASE_URL` (Connection Pooler puerto 6543 para el Backend y conexión directa 5432 para migraciones), `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`.
2. **Despliegue del Esquema (DDL):**
   * Ejecutar migración inicial con todos los `CREATE TYPE ENUM`, `CREATE TABLE`, llaves foráneas e índices parciales (`UNIQUE (table_id) WHERE status = 'active'` y `UNIQUE (branch_id) WHERE status = 'open'`).
   * Configurar triggers automáticos de `updated_at` y recálculo de totales si aplica.
3. **Configuración de Seguridad y Servicios Supabase:**
   * **Row Level Security (RLS):** Habilitar RLS en todas las tablas. Permitir lectura pública controlada **solo con `anon_key`** en `categories`, `products` (donde `is_public = true`) y `blog_posts` (`published`); bloquear toda escritura directa desde el cliente (ningún frontend debe tener nunca la `service_role_key`) para forzar el paso por el Backend API. Ver la sección "¿Quién usa qué clave de Supabase?" en el capítulo 2 para el detalle de esta separación.
   * **Supabase Realtime:** Activar replicación en vivo para `tables`, `orders`, `order_items`, `table_sessions` y `cash_registers`.
   * **Supabase Storage:** Crear buckets `menu-images` (público), `blog-images` (público) e `invoices-files` (privado con URLs firmadas).
4. **Datos Semilla (Seed):**
   * Insertar 1 negocio (`tenants`), 1 sede (`branches`), usuarios de prueba por cada rol, 2 zonas (`Salón Principal`, `Terraza`), 12 mesas con coordenadas `(pos_x, pos_y)`, categorías, cortes de res y grupos de modificadores (*Término de cocción*, *Guarniciones*).

---

### Estructura 2: Backend API Unificado (El Puente)
**Stack sugerido:** Node.js + NestJS (o Express + TypeScript) / FastAPI / Spring Boot.  
**Objetivo:** Centralizar la seguridad, reglas de negocio e integraciones externas.

1. **Módulo de Autenticación y RBAC:**
   * Endpoints `/auth/login`, `/auth/refresh`, `/auth/me`, `/auth/logout` (revoca el refresh token activo).
   * Middleware de autorización que lee `tenant_id`, `branch_id` y `role` desde el JWT para aislar datos entre negocios.
   * Access token de vida corta (10-15 min) + refresh token de vida larga con **rotación** (cada uso de refresh invalida el anterior) y lista de revocación (ej. `token_version` en `users`, incrementable para forzar el cierre de sesión de un usuario dado de baja sin esperar a que expire su token).
   * Contraseñas con **Argon2id** (nunca hashes genéricos o de un solo paso).
2. **Módulo de Mapa de Mesas y Sesiones QR Anti-Abuso:**
   * `POST /tables/:id/open-session`: Solo mesero/cajero. Genera `session_token` único y `access_pin` de 4 dígitos, marca mesa como `occupied`.
   * `POST /qr/validate`: Público. Recibe `qr_static_token` + `access_pin` + `device_fingerprint`. Devuelve token temporal de sesión de mesa. Aplica rate limiting por IP/`device_fingerprint` y bloqueo progresivo (`failed_pin_attempts`/`locked_until` en `table_sessions`) tras intentos fallidos repetidos, dado que un PIN de 4 dígitos solo tiene 10,000 combinaciones.
3. **Módulo de Comandas y Parrilla:**
   * `POST /orders`: Requiere `idempotency_key` (un reintento del POS por falla de red no duplica la comanda), valida y descuenta stock con `UPDATE ... RETURNING` atómico, calcula precios desde PostgreSQL (nunca confía en precios enviados por el front) y congela `*_snapshot`. Usa el `version` de la comanda para bloqueo optimista en ediciones concurrentes. **No existe ningún monto mínimo ni bloqueo por monto:** el pedido siempre se procesa. Tras confirmar el pedido, el backend recalcula el consumo acumulado de la `table_session` y, si supera `service_alert_threshold_amount` (S/ 700 por defecto) y `service_alert_sent` aún es `false`, dispara una notificación push a la App Móvil del Dueño / rol `admin` de turno (no al mesero, para no interrumpir el servicio) y marca `service_alert_sent = true` para no repetir el aviso en el mismo consumo. Un pedido vía `table_qr` sigue entrando en `pending_approval` como paso de confirmación del mesero antes de enviarse a cocina — esto es una validación de legitimidad del pedido, no un control de monto.
   * `PATCH /order-items/:id/status`: Cambia estado (`queued → cooking → ready → served`).
4. **Módulo de Reservas Anti-Abuso:**
   * `POST /reservations/hold`: Bloquea la mesa por 10 minutos (`hold_expires_at`).
   * Tarea programada (*Cron Job* cada 2 minutos): Libera automáticamente reservas `pending_hold` vencidas.
5. **Módulo de Pagos QR y Facturación SUNAT (Patrón Adapter):**
   * Interfaz `PaymentGatewayAdapter` (implementación inicial: Mercado Pago / Culqi Sandbox) + endpoint `POST /webhooks/payments` con validación de firma HMAC, rechazo de eventos fuera de ventana de tiempo (anti-replay) e idempotencia por `gateway_tx_id`.
   * Interfaz `ElectronicInvoicingAdapter` (implementación inicial: NubeFact / Greenter Sandbox) para generar Boleta, Factura y Nota de Crédito, guardando XML/PDF en Supabase Storage.
   * El correlativo se obtiene **siempre** incrementando `invoice_series_counters` dentro de la misma transacción que inserta el `invoice` (ver sección 3.1), nunca con `MAX(correlative)+1`, para que dos cajas emitiendo a la vez no generen duplicados ni huecos.
   * Si el proveedor SUNAT no responde (caída del servicio), el comprobante queda en `sunat_status = 'pending'` y una tarea programada reintenta el envío con backoff — contemplar el régimen de **emisión en contingencia** que permite la normativa peruana para no detener la venta.
6. **Documentación de Contratos:**
   * Exponer Swagger / OpenAPI (`/api/docs`) desde la primera semana para que Web, Escritorio y Móvil integren sin fricción.

---

### Estructura 3: Aplicación Web Pública, Reservas y Sesión QR
**Stack sugerido:** Next.js (App Router) + TypeScript + Tailwind CSS.  
**Objetivo:** Captación de clientes, experiencia digital en salón y reservas sin fricción.

1. **Módulo Presentación y Curiosidades (SEO):**
   * Landing page del restaurante (historia, cortes destacados, horarios, ubicación).
   * Blog de curiosidades conectado a `blog_posts` (renderizado SSR/ISR para velocidad y SEO).
   * Carta digital pública sincronizada en vivo con `products` (muestra "Agotado" automáticamente).
2. **Módulo de Reservas:**
   * Selector de fecha, hora, número de personas y vista simplificada del mapa de mesas disponibles.
   * Paso opcional de pre-orden de platos (`reservation_preorders`).
   * Confirmación con código único (`reservation_code`) y bloqueo temporal de 10 minutos.
3. **Módulo Auto-Pedido QR en Mesa (`/mesa/[qr_static_token]`):**
   * Pantalla de ingreso de PIN de 4 dígitos (sesión tipo banco).
   * Carrito interactivo con selector obligatorio de modificadores (ej. término de cocción antes de agregar al carrito).
   * Seguimiento en vivo del estado de cada plato (*En parrilla*, *Listo*).
4. **Bot Conversacional (Fase 3 - Opcional / Valor Agregado):**
   * Asistente con IA (*Function Calling*) enfocado en dudas gastronómicas y reservas en lenguaje natural, conectado a los mismos endpoints de `/reservations` y `/products`.

---

### Estructura 4: Aplicación de Escritorio (POS Salón, Parrilla y Caja)
**Stack sugerido:** Electron o Tauri envolviendo React + TypeScript (permite impresión directa a ticketeras térmicas y funcionamiento robusto en PC del restaurante).  
**Objetivo:** Operación diaria de alta velocidad para meseros, parrilleros y cajeros.

0. **Módulo de Resiliencia Offline (prioritario — un restaurante no puede dejar de vender porque se cayó el internet):**
   * Base local embebida (SQLite) dentro del propio POS que actúa como cola de salida: comandas nuevas y cobros en efectivo se guardan localmente primero y se sincronizan contra el Backend API en cuanto hay conexión, usando el `idempotency_key` de cada operación para que un reintento no duplique nada.
   * Se definen explícitamente qué operaciones pueden quedar en cola offline (comanda nueva, cobro en efectivo, cambio de estado en KDS) y cuáles requieren conexión obligatoria (pago QR Yape/Plin, emisión de comprobante electrónico en línea — para esto se apoya en el régimen de contingencia SUNAT descrito en la Estructura 2).
   * Indicador visible de estado de conexión y de "operaciones pendientes de sincronizar" para que cajeros y meseros sepan en qué modo están operando.
   * Las suscripciones a Supabase Realtime (mapa de mesas, KDS) deben reconectar con backoff automático y hacer un *resync* periódico de respaldo (poll) para no depender ciegamente del WebSocket en la pantalla de parrilla.

1. **Módulo Mapa Interactivo "Cancha" de Mesas:**
   * Renderizado en grilla 2D usando `grid_cols`, `grid_rows`, `pos_x`, `pos_y`, `width`, `height` y `shape`.
   * Código de colores en tiempo real (Verde: disponible, Rojo: ocupada, Amarillo: reservada, Azul: limpieza) conectado a Supabase Realtime.
   * Editor *drag-and-drop* (solo rol `admin`/`owner`) para reacomodar las mesas cuando cambia la distribución del salón.
   * Panel lateral al hacer clic en una mesa: abrir sesión QR (muestra el PIN de 4 dígitos), aprobar pedidos QR pendientes, ver consumo acumulado o cerrar cuenta.
2. **Módulo Toma de Comandas (POS):**
   * Interfaz táctil rápida por categorías, modal ágil de términos de cocción y guarniciones, envío inmediato a estaciones (`grill`, `bar`, `kitchen`).
3. **Módulo KDS (Pantalla de Parrilla y Barra):**
   * Vista tipo Kanban/Tarjetas filtrada por `prep_station`.
   * Cronómetro por comanda (alerta visual si un corte lleva más de 20 minutos en parrilla) y botón de un toque para pasar de `queued → cooking → ready`.
4. **Módulo Caja, Pagos QR y Facturación SUNAT:**
   * Apertura y cierre de turno (`cash_registers`) con arqueo de efectivo esperado vs. contado.
   * Cobro mixto (ej. parte efectivo + parte Yape QR). Al elegir Yape, muestra el QR dinámico en pantalla y confirma automáticamente al recibir el evento de pago.
   * Captura de propina como paso opcional y separado al cobrar (`payments.tip_amount`), nunca mezclada con el monto de la cuenta: el ticket muestra "Consumo" y "Propina" como líneas distintas, y la propina no entra al comprobante electrónico SUNAT.
   * Emisión de Boleta/Factura (consulta de DNI/RUC) y generación de ticket térmico para imprimir.

---

### Estructura 5: Aplicación Móvil del Dueño
**Stack sugerido:** React Native (Expo) o Flutter.  
**Objetivo:** Control ejecutivo remoto y visibilidad multi-negocio en la palma de la mano.

1. **Selector Multi-Negocio y Multi-Sede:**
   * Al iniciar sesión, lista los negocios asignados en `user_tenant_roles` (inicialmente la parrillería, listo para agregar futuros negocios sin cambiar código).
2. **Dashboard Ejecutivo en Tiempo Real:**
   * KPIs del día vs. ayer: Ventas brutas, Costo estimado, Margen bruto real (usando `unit_cost_snapshot`), Ticket promedio y Ocupación de mesas.
   * Gráficos de ventas por hora y Top 5 cortes más vendidos.
3. **Monitor de Caja y Auditoría:**
   * Estado de caja abierta actual (efectivo acumulado, cobros por Yape/tarjeta).
   * Feed de alertas críticas en vivo: notificaciones push cuando un usuario anula una comanda (`VOID_ORDER`), aplica descuentos altos o un corte llega a `low_stock_alert`.

---

## 5. Contratos de Datos Compartidos (TypeScript)

Todo el equipo de frontend (Web, Escritorio y Móvil) debe consumir estas interfaces exactas para garantizar alineación 1 a 1 con PostgreSQL:

```typescript
export type TableStatus = 'available' | 'occupied' | 'reserved' | 'cleaning';
export type PrepStation = 'grill' | 'bar' | 'kitchen' | 'none';

export interface FloorTableDTO {
  id: string;
  zone_id: string;
  code: string;
  capacity: number;
  pos_x: number;
  pos_y: number;
  width: number;
  height: number;
  shape: 'rect' | 'circle' | 'square';
  status: TableStatus;
}

export interface TableSessionDTO {
  id: string;
  table_id: string;
  session_token: string;
  access_pin: string;
  status: 'active' | 'closed' | 'expired';
  // Umbral puramente informativo: supera -> notifica al área de servicio; nunca bloquea el pedido.
  service_alert_threshold_amount: number;
  service_alert_sent: boolean;
  expires_at: string;
}

export interface ProductCatalogDTO {
  id: string;
  category_id: string;
  sku: string;
  name: string;
  sale_price: number;
  image_url: string | null;
  prep_station: PrepStation;
  is_available: boolean;
  stock_qty: number | null;
  modifier_groups: Array<{
    id: string;
    name: string;
    min_select: number;
    max_select: number;
    is_required: boolean;
    options: Array<{
      id: string;
      name: string;
      extra_price: number;
      is_available: boolean;
    }>;
  }>;
}
```

---

## 6. Hoja de Ruta por Fases (Ejecución Recomendada)

| Fase | Entregables Principales | Criterio de Cierre |
| :--- | :--- | :--- |
| **Fase 1: Cimientos y Operación Core** | Fundación DevOps (entornos, CI/CD, backups probados, observabilidad) · Base de datos en Supabase + Seed · Backend API (Auth con revocación, Mesas con PIN anti-fuerza-bruta, Comandas idempotentes, Caja, correlativo atómico de facturación, Adapters Sandbox) · App Escritorio (Mapa "Cancha", POS con cola offline, KDS, Caja/SUNAT). | Se puede abrir caja, asignar mesa, tomar comanda con término de cocción, despachar en parrilla, cobrar con QR sandbox y emitir boleta electrónica — incluso ante un corte breve de internet en el local, y sin riesgo de comandas duplicadas o correlativos de factura repetidos. |
| **Fase 2: Control Ejecutivo** | App Móvil del Dueño (Dashboard multi-negocio, rentabilidad, alertas de auditoría y stock en tiempo real). | El dueño ve en su celular las ventas y anulaciones del POS en vivo. |
| **Fase 3: Experiencia Cliente** | Web Pública (Carta viva, Blog de curiosidades) · Módulo de Reservas con bloqueo temporal · Auto-pedido QR en mesa con PIN · Bot gastronómico IA. | Un cliente reserva mesa desde la web o escanea el QR en salón con PIN y su pedido aparece en el POS. |