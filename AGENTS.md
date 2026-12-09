# Reglas del Repositorio — Ecosistema Parrillería

## Flujo de trabajo obligatorio
1. Al iniciar cualquier sesión, lee únicamente `AGENTS.md`, las últimas 3 entradas de `bitacora.md` y la meta activa en `metas.md`.
2. Ejecuta **solo una meta** por turno (o el bloque indicado explícitamente por el usuario). No avances a la siguiente sin validación.
3. Al cerrar una meta, actualiza su estado en `metas.md` a `[HECHO]`, registra el relevo en `bitacora.md` (archivos tocados, decisiones y verificación ejecutada) y propón el mensaje de commit.

## Reglas para Proyecto Parrillería y Agentes con MCP
1. **Fuente de verdad por sección:** Nunca leas `docs/ARQUITECTURA.md` completo en una meta de código. Lee únicamente las secciones citadas en la meta activa y consulta `supabase/schema_snapshot.sql` o el MCP de Supabase.
2. **Compuerta `[MANUAL - NEON]`:** Las metas con esta etiqueta son ejecutadas exclusivamente por el usuario junto a Gemini Neon (infraestructura, Supabase, secretos, credenciales sandbox). Los agentes de código deben DETENERSE al llegar a ellas.
3. **Disciplina de MCP:**
   - Usa Supabase MCP únicamente en `staging` y en modo lectura/inspección (esquema, tipos, verificación de seed). Prohibido ejecutar DDL destructivo o tocar `production` vía MCP.
   - Si una meta requiere una nueva columna o índice en la BD, NO alteres Supabase directamente: crea el archivo SQL propuesto en `supabase/migrations/` y marca la meta como `[MANUAL - NEON]` para revisión y aplicación.
   - Invoca solo los MCP declarados en el campo `MCP permitido` de la meta activa.
4. **Seguridad y contratos estrictos:**
   - Ningún frontend (`web`, `desktop-pos`, `mobile-owner`) puede usar `SUPABASE_SERVICE_ROLE_KEY` ni escribir directamente en tablas transaccionales.
   - Todos los DTOs compartidos deben importarse desde `packages/shared/`.
   - Nunca subas archivos `.env`, llaves privadas ni tokens al repositorio.
5. **Relevo en frío (sesiones con cuota limitada):**
   - Si una meta ya está `[EN_PROGRESO]`, lee primero `bitacora.md` (últimas 3 entradas) y los archivos listados en la meta para continuar sin reescribir trabajo válido.
   - Si trabajas solo con Filesystem MCP (sin acceso a terminal), al terminar de escribir los archivos marca la meta como `[EN_VERIFICACION]`, escribe la entrada en `bitacora.md` e indica al usuario el comando exacto que debe correr para pasarla a `[HECHO]`.
   - Antes de cerrar una sesión que esté por agotar mensajes, deja los archivos en estado compilable y anota en `bitacora.md` exactamente qué archivo o función quedó pendiente.