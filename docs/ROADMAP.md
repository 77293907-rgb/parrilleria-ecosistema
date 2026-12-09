# ROADMAP — Ecosistema Parrillería

> **Rol de este documento:** mapa maestro de los 4 Bloques de ejecución. No contiene micro-metas detalladas (eso vive en `metas.md`, un bloque a la vez); aquí se fija el orden, las dependencias duras entre bloques y el criterio de cierre de cada uno, para que cualquier agente que entre en frío sepa dónde está parado el proyecto sin leer `docs/ARQUITECTURA.md` completo.

---

## 1. Estructura del Monorepo (fija, 100% TypeScript)

```
parrilleria-ecosistema/
├── supabase/
│   ├── migrations/            # SQL ordenado y versionado
│   ├── seed/
│   └── schema_snapshot.sql    # exportado al cerrar Estructura 1
├── packages/
│   └── shared/                # DTOs, tipos generados de Supabase, esquemas Zod
├── apps/
│   ├── api/                   # Backend API NestJS + TS + Swagger/OpenAPI
│   ├── desktop-pos/           # Bloque 2: POS/KDS/Caja (Electron/Tauri + React + SQLite offline)
│   ├── mobile-owner/          # Bloque 3: App Móvil del Dueño (React Native Expo)
│   └── web/                   # Bloque 4: Web Pública, Reservas y QR (Next.js App Router + Tailwind)
├── docs/
│   ├── ARQUITECTURA.md
│   └── ROADMAP.md             # este archivo
├── metas.md                   # plan vivo del bloque EN EJECUCIÓN (solo uno a la vez)
├── bitacora.md
├── AGENTS.md
└── GEMINI.md
```

---

## 2. Los 4 Bloques

### Bloque 1 — Núcleo de Datos y Backend
**Cubre:** Estructura 0 (DevOps/Observabilidad) + Estructura 1 (Supabase) + `packages/shared` + Estructura 2 (Backend API Unificado).

- **Depende de:** nada — es la base de todo el ecosistema.
- **Bloquea a:** Bloques 2, 3 y 4 (ninguno puede integrar contra un backend o un esquema que no existe).
- **Entregables clave:** monorepo + CI básico; proyectos Supabase `staging`/`production` con las 25 tablas de los 7 Dominios, RLS, Realtime y Storage configurados; `supabase/schema_snapshot.sql` y tipos TS exportados; `packages/shared` con DTOs y validaciones Zod; Backend API con Auth (JWT + revocación), Mesas/PIN QR anti-fuerza-bruta, Comandas idempotentes + stock atómico + alerta S/700, Reservas con hold, Caja + propinas separadas, Adapters sandbox de Pagos QR y SUNAT.
- **Criterio de cierre (igual a Fase 1 de `docs/ARQUITECTURA.md` §6, parte backend):** se puede abrir caja, asignar mesa, tomar comanda con término de cocción, despachar en parrilla, cobrar con QR sandbox y emitir boleta electrónica, todo vía Swagger/Postman contra `staging`, con correlativos de factura y comandas sin duplicados verificados, incluso simulando reintentos (idempotencia).
- **Plan detallado:** ver `metas.md` (Tramos 1A–1D) mientras este bloque esté activo.

### Bloque 2 — App de Escritorio (POS Salón, Parrilla y Caja)
**Cubre:** Estructura 4 completa, incluyendo el módulo de Resiliencia Offline (SQLite + cola de sincronización).

- **Depende de:** Bloque 1 cerrado (API estable en `staging`, `schema_snapshot.sql` y tipos de `packages/shared` disponibles para consumo sin acceso directo a Supabase).
- **Bloquea a:** nada directamente, pero es el primer cliente real que valida el contrato de la API en condiciones de uso diario.
- **Entregables clave:** mapa "cancha" de mesas en 2D con Realtime, toma de comandas, KDS por estación, caja con arqueo y propinas separadas, cobro QR Yape/Plin, emisión de boleta/factura, y cola offline con `idempotency_key` para comandas/cobros en efectivo.
- **Criterio de cierre:** operación de un turno completo simulado (apertura de caja → mesa → comanda → parrilla → cobro mixto → comprobante) funcionando incluso con un corte de red simulado durante la comanda, sin duplicar nada al reconectar.

### Bloque 3 — App Móvil del Dueño
**Cubre:** Estructura 5 completa.

- **Depende de:** Bloque 1 cerrado (endpoints de métricas, auditoría y alertas del Backend API; no depende de que el Bloque 2 esté terminado, solo de que existan datos de prueba generados por el seed o por pruebas del Bloque 1/2).
- **Bloquea a:** nada.
- **Entregables clave:** selector multi-negocio/multi-sede, dashboard ejecutivo en tiempo real (ventas, costo, margen, ticket promedio, ocupación), monitor de caja y feed de alertas críticas (anulaciones, descuentos altos, stock bajo) vía push.
- **Criterio de cierre (igual a Fase 2 de `docs/ARQUITECTURA.md` §6):** el dueño ve en su celular las ventas y anulaciones del POS en vivo.

### Bloque 4 — Web Pública, Reservas y QR
**Cubre:** Estructura 3 completa, incluyendo el bot conversacional (Fase 3 / opcional).

- **Depende de:** Bloque 1 cerrado (endpoints de `products`, `reservations`, `qr/validate`, `blog_posts`). No depende de los Bloques 2 ni 3.
- **Bloquea a:** nada.
- **Entregables clave:** landing + blog de curiosidades (SSR/ISR), carta pública sincronizada en vivo, reservas con pre-orden y bloqueo temporal de 10 min, auto-pedido QR en mesa con PIN de 4 dígitos y seguimiento en vivo del plato, bot conversacional opcional.
- **Criterio de cierre (igual a Fase 3 de `docs/ARQUITECTURA.md` §6):** un cliente reserva mesa desde la web o escanea el QR en salón con PIN y su pedido aparece en el POS.

---

## 3. Orden de ejecución recomendado

```
Bloque 1 (obligatorio primero)
   │
   ├──► Bloque 2 (POS) ──► usado a diario, valida el contrato de API bajo carga real
   │
   ├──► Bloque 3 (App Dueño) ──► puede arrancar en paralelo al Bloque 2, solo necesita el backend y datos semilla
   │
   └──► Bloque 4 (Web/QR) ──► puede arrancar en paralelo a los Bloques 2 y 3, solo necesita el backend
```

Los Bloques 2, 3 y 4 son independientes entre sí una vez cerrado el Bloque 1; pueden desarrollarse en paralelo por distintos agentes/equipos. El orden secuencial sugerido por `docs/ARQUITECTURA.md` §6 (Fase 1 → 2 → 3) es el orden de **prioridad de negocio** (primero vender, luego controlar, luego captar clientes), no una dependencia técnica estricta.

---

## 4. Estado actual

- **Bloque activo:** Bloque 1 (ver `metas.md` para el detalle tramo a tramo).
- **Bloques 2, 3, 4:** sin iniciar — no crear `metas.md` para ellos hasta que el Bloque 1 esté `[HECHO]` en su totalidad y verificado contra `staging`.
