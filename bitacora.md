# Bitácora de Relevos

## Formato de entrada
- **Fecha / Agente:** YYYY-MM-DD | Nombre del agente
- **Meta(s):** M-XX
- **Cambios:** resumen breve de archivos creados/modificados
- **Verificación:** comando o prueba ejecutada
- **Siguiente paso:** qué queda listo para el próximo turno

---## Entrada

- **Fecha / Agente:** 2026-12-08 | Claude Desktop (Arquitecto Principal, Filesystem MCP)
- **Meta(s):** Planificación maestra — sin meta de código ejecutada (sesión de arquitectura)
- **Cambios:**
  - Creado `docs/ROADMAP.md`: mapa de los 4 Bloques (Núcleo Datos+Backend, POS Escritorio, App Móvil Dueño, Web Pública/QR), estructura fija del monorepo, dependencias entre bloques y criterios de cierre.
  - Creado `metas.md`: plan detallado del Bloque 1 en 19 micro-metas repartidas en 4 tramos (1A DevOps, 1B Supabase manual, 1C packages/shared, 1D Backend API), cada una con ejecutor asignado, referencia a `docs/ARQUITECTURA.md`, archivos a tocar (máx. 1–2) y criterio de aceptación verificable.
- **Verificación:** ninguna (sesión sin terminal; Filesystem MCP solo escribió los 3 archivos en disco, no se ejecutó ningún comando).
- **Siguiente paso:** el usuario debe revisar `docs/ROADMAP.md` y `metas.md`, correr el `git commit` sugerido abajo, y luego abrir una nueva sesión para iniciar **M-01 (Tramo 1A)** con OpenCode/Codex Free — o, si prefiere arrancar por Supabase, delegar **M-04/M-05 `[MANUAL - NEON]`** a Usuario + Gemini Neon.

---
## Entrada

- **Fecha / Agente:** 2026-12-09 | Claude Desktop (Filesystem MCP, sin terminal)
- **Meta(s):** M-01 (Tramo 1A)
- **Cambios:**
  - Creados los directorios `supabase/migrations`, `supabase/seed`, `packages/shared`, `apps/api`, `apps/desktop-pos`, `apps/mobile-owner`, `apps/web`.
  - Añadido `.gitkeep` en `supabase/migrations` y `supabase/seed`.
  - Creado `package.json` raíz con `"private": true` y `"workspaces": ["packages/*", "apps/*"]` (npm workspaces, sin turbo/pnpm).
  - Creado `package.json` mínimo (`name` + `private: true` + script `echo: "echo ok"`) en cada uno de los 5 workspaces: `packages/shared`, `apps/api`, `apps/desktop-pos`, `apps/mobile-owner`, `apps/web`.
  - No se instaló ninguna dependencia ni framework.
  - Marcada M-01 como `[EN_VERIFICACION]` en `metas.md`.
- **Verificación:** ninguna ejecutada (sesión sin terminal, solo Filesystem MCP). Queda pendiente que el usuario corra el comando indicado abajo.
- **Siguiente paso:** el usuario debe correr `npm install && npm run echo --workspaces --if-present` desde la raíz del repo. Si lista "ok" 5 veces (uno por workspace) sin error, marcar M-01 como `[HECHO]` en `metas.md` y continuar con M-02 (`.gitignore` raíz) en la próxima sesión.

---## Entrada

- **Fecha / Agente:** 2026-12-09 | Usuario (verificación)
- **Meta(s):** M-01 (Tramo 1A)
- **Cambios:** ninguno adicional — solo verificación del trabajo ya escrito por Claude Desktop en la entrada anterior.
- **Verificación:** usuario ejecutó `npm install && npm run echo --workspaces --if-present` desde la raíz; los 5 workspaces (`packages/shared`, `apps/api`, `apps/desktop-pos`, `apps/mobile-owner`, `apps/web`) fueron reconocidos sin error.
- **Siguiente paso:** M-01 queda `[HECHO]`. Continuar con M-02 (Tramo 1A): `.gitignore` raíz.

---## Entrada

- **Fecha / Agente:** 2026-12-09 | Claude Desktop (Filesystem MCP, sin terminal)
- **Meta(s):** M-02 (Tramo 1A)
- **Cambios:**
  - Actualizado `.gitignore` raíz: agregadas las exclusiones que faltaban (`out/`, `*.log`) y una sección "Electron / Tauri" (`release/`, `src-tauri/target/`) para los artefactos de build de `apps/desktop-pos`. Ya existían `node_modules/`, `.env`, `.env.*` con excepción `!.env.example`, `dist/`, `build/`, `.next/`, `.expo/`, `*.sqlite`, `*.db`, `.DS_Store`.
  - Marcada M-02 como `[EN_VERIFICACION]` en `metas.md`.
- **Verificación:** ninguna ejecutada (sesión sin terminal, solo Filesystem MCP). Queda pendiente que el usuario corra el comando indicado abajo.
- **Siguiente paso:** el usuario debe instalar dependencias de prueba en algún workspace (ej. `npm install -w apps/api --save-dev typescript` o similar) y correr `git status` desde la raíz. Si `node_modules`, `.env`, `dist`, `build`, `out`, `*.log` no aparecen listados como "untracked", marcar M-02 como `[HECHO]` en `metas.md` y continuar con M-03 (CI básico) en la próxima sesión.

---## Entrada

- **Fecha / Agente:** 2026-12-09 | Usuario (verificación)
- **Meta(s):** M-02 (Tramo 1A)
- **Cambios:** ninguno adicional — solo verificación del trabajo ya escrito por Claude Desktop en la entrada anterior.
- **Verificación:** usuario instaló una dependencia de prueba en `apps/api` y corrió `git status` desde la raíz; `node_modules`, `.env`, `dist`, `build`, `out` y archivos `.log` no aparecen como untracked.
- **Siguiente paso:** M-02 queda `[HECHO]`. Continuar con M-03 (Tramo 1A): CI básico (lint + test en cada PR).

---
## Entrada

- **Fecha / Agente:** 2026-12-09 | Claude Desktop (Filesystem MCP, sin terminal)
- **Meta(s):** M-03 (Tramo 1A)
- **Cambios:**
  - Creado `.github/workflows/ci.yml`: workflow `CI` que corre en `pull_request` (Node 20, caché npm, `concurrency` para cancelar corridas obsoletas, permisos mínimos `contents: read`). Pasos: `actions/checkout@v4` → `actions/setup-node@v4` → `npm ci` → `npm run lint --workspaces --if-present` → `npm test --workspaces --if-present`. Los workspaces sin script `lint`/`test` se saltan sin fallar. Sin paso de despliegue.
  - Marcada M-03 como `[EN_VERIFICACION]` en `metas.md` (única línea modificada; metas anteriores intactas).
  - No se tocó `package.json` ni se instaló ninguna dependencia. Hoy ningún workspace define `lint` ni `test`, así que el pipeline pasará en verde sin ejecutar nada real; el linter concreto se añadirá en las metas de cada módulo.
- **Verificación:** ninguna ejecutada (sesión sin terminal, solo Filesystem MCP). Queda pendiente la verificación manual del usuario en GitHub Actions.
- **Siguiente paso:** el usuario debe subir el workflow, abrir un PR de prueba y confirmar que el job "Lint y test" corre en verde en la pestaña Actions. Si es así, marcar M-03 como `[HECHO]`. La siguiente meta (M-04) es `[MANUAL - NEON]`: los agentes de código deben detenerse ahí.

---

## Entrada

- **Fecha / Agente:** 2026-12-09 | Usuario (verificación)
- **Meta(s):** M-03 (Tramo 1A)
- **Cambios:** ninguno adicional — solo verificación del trabajo ya escrito por Claude Desktop en la entrada anterior. Marcada M-03 como `[HECHO]` en `metas.md`.
- **Verificación:** usuario creó el repo en GitHub, subió `main` y `test/ci-m03`, y abrió un PR de prueba; el workflow CI (job "Lint y test") apareció y corrió en GitHub Actions.
- **Siguiente paso:** M-03 queda `[HECHO]`. Cierra el Tramo 1A de código. M-04 es `[MANUAL - NEON]` (proyectos Supabase `staging` y `production`): los agentes de código deben detenerse ahí; la ejecuta el usuario con Gemini Neon. Commit sugerido para este cierre: `docs: M-03 verificada y marcada HECHO`.

---
