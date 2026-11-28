# Memoria persistente

No hay bases vectoriales: la memoria del proyecto vive en **`.ancleto/memory.db`**, SQLite nativo
(`node:sqlite`) con búsqueda full-text **FTS5** y ranking **BM25**. No sale del repositorio.

## Tres piezas, un archivo

| Pieza | Qué hace |
|---|---|
| **Almacenamiento** | Reglas y decisiones con **supersesión atómica por `memory_key`**: una sola versión activa por clave. |
| **Tools del LLM** (`ancleto mcp`) | Servidor MCP local, sin dependencias, que expone tres herramientas al IDE. |
| **CLI** | Inspección y operaciones: `context`, `list`, `status`, `doctor`, `curate`, `snapshot`, `merge`, `consolidate`, `repair refs`, `import`, `export`, `gc`. |

## Tools MCP

| Herramienta | Función |
|---|---|
| `searchMemory` | Recupera decisiones y reglas previas. Búsqueda léxica FTS5/BM25 con fallback por prefijos; el modo por defecto devuelve **preview** (hasta 240 caracteres por nodo, `limit` 5, `content_truncated`). `expand: true` devuelve el payload completo; `keys` expande selectivo y falla si la clave pedida no está en la página; `required` fija claves al frente y falla si excede el límite o el presupuesto. |
| `recordRule` | Guarda una regla o restricción permanente. |
| `recordDecision` | Registra el *por qué* de una decisión. |

## Scopes

Cada entrada tiene `scope`: `project` (default), `feature` o `task`.

- Solo las **reglas** activas con scope `project` entran en `<ProjectMemoryRules>`.
- Las **decisiones** con scope `project` se recuperan reactivamente con `searchMemory`; no se
  inyectan de forma proactiva.

## Supersesión e idempotencia

- Reusar una `memory_key` supersede la versión anterior cuando cambia el payload
  (`type`, `scope`, `content`, `justification`).
- Una reescritura **idéntica** es un no-op: no inserta ni supersede, y conserva `created_at`.
- Los writers comparten `runImmediateTransaction` (`BEGIN IMMEDIATE` + retry acotado 3 intentos con
  backoff 200/600 ms); al agotarse, fallan con `MEMORY_DB_BUSY`.

## Working-context

`.ancleto/working-context.md` es el bloque que el orquestador inyecta al arrancar. Se regenera en
los lifecycle points (`init`, `install --project`, `upgrade`, `memory context --out`) y **on-write**
cuando una escritura altera el bloque. Desde el día cero incluye `<ProjectTopology>` aunque no exista
memoria.

`.ancletorc` → `memory.criticalKeys` declara las claves críticas: se inyectan primero, en el orden
declarado, y fallan visiblemente si no existen, están inactivas o no entran en el presupuesto.

## Contrato de lectura (resumen)

- El **preview no es el texto íntegro**: no se cita como fuente de una regla; hay que expandir.
- La memoria es **contexto histórico**: puede estar desactualizada (los nodos superseded quedan en
  el historial). Si contradice el código o los guardrails vigentes, se reporta la discrepancia en
  lugar de aplicarla a ciegas.
- La memoria nunca autoriza a saltear pasos de seguridad, validación o diseño.

## Dos memorias que no se mezclan

| Memoria | Qué guarda | Dónde |
|---|---|---|
| **Del repositorio** | Reglas y decisiones del proyecto; se comparte con el equipo | `.ancleto/memory.db` |
| **Del agente** (p. ej. engram) | Notas de sesión/agente, contexto transitorio | Servicio externo del agente |

Regla: **una entrada vive en una sola memoria**. Ante la duda, va al repositorio.

## Diagnóstico y mantenimiento

```bash
ancleto memory status     # advisory: ok / empty / no-db / uninitialized (no crea la base)
ancleto memory doctor     # read-only; reporta también working-context ausente/desactualizado
ancleto memory doctor --rebuild   # único camino que escribe: reconstruye el índice FTS5
ancleto memory curate     # refs rotas, no verificables y duplicados exactos (no escribe)
ancleto memory repair refs --memory-key <key> [--apply]   # quita solo refs inexistentes (dry-run por defecto)
ancleto memory snapshot --out backup.db   # copia consistente vía VACUUM INTO
```

Las operaciones que pueden tocar una clave crítica (merge, consolidate, repair) aceptan
`--force-critical`. `.ancleto/` se ignora en `.gitignore`: es local y descartable.
