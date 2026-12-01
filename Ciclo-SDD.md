# Ciclo SDD

## Changes vs. specs canónicas

- **`aspec/changes/<name>/`** — un *change* es una unidad de trabajo con artifacts. Mientras está
  activo vive ahí; al cerrarse se mueve a `aspec/changes/archive/YYYY-MM-DD-<name>/`.
- **`aspec/specs/<capability>/spec.md`** — las specs canónicas son la fuente de verdad del
  comportamiento ya implementado.

Un change puede ser **funcional** (lleva delta de specs) o de **conformidad** (cita un Requirement
existente y no lleva delta).

## Artifacts de un change

| Archivo | Contenido |
|---|---|
| `proposal.md` | Qué se quiere y por qué; alcance y criterios. |
| `design.md` | Decisiones técnicas y alternativas. |
| `tasks.md` | Plan de implementación paso a paso, con tracking. |
| `specs/<capability>/spec.md` | Delta con `ADDED` / `MODIFIED` / `REMOVED` / `RENAMED Requirements`. |

Los keywords y nombres de archivos son literales en inglés; el contenido va en el idioma configurado.

## Ciclo

```text
/cleto-new  →  /cleto-propose  →  /cleto-apply  →  /cleto-verify  →  /cleto-archive
```

1. **`/cleto-new`** — inicia el change y recupera memoria previa.
2. **`/cleto-propose`** — genera proposal, tasks y delta specs.
3. **`/cleto-apply`** — implementa las tasks y actualiza el tracking.
4. **`/cleto-verify`** — verifica completitud, corre tests y contrasta con los artifacts.
5. **`/cleto-archive`** — sincroniza el delta a las specs canónicas, promueve decisiones aprobadas
   a la memoria y mueve el change al archivo.

## Comandos disponibles en el IDE

| Comando | Para qué sirve |
|---|---|
| `/cleto-new` | Iniciar la especificación de un feature. |
| `/cleto-propose` | Proponer diseño técnico, tasks y specs. |
| `/cleto-ff` | Fast-forward: crear artifacts de una sola pasada. |
| `/cleto-apply` | Aplicar el código del change. |
| `/cleto-verify` | Verificar reglas, tests y memoria antes de cerrar. |
| `/cleto-archive` | Archivar el change y registrar aprendizajes. |
| `/cleto-bulk-archive` | Archivar varios changes juntos. |
| `/cleto-continue` | Retomar un change con artifacts pendientes. |
| `/cleto-update` | Actualizar artifacts cuando cambia una definición. |
| `/cleto-sync` | Sincronizar specs con el estado del repositorio. |
| `/cleto-review` | Revisar duplicación, redundancia, mala ubicación y código muerto. |
| `/cleto-security` | Auditoría de seguridad del proyecto o de un change. |
| `/cleto-explore` | Explorar un problema sin comprometerse a implementar. |
| `/cleto-recall` | Recuperar memoria del proyecto antes de empezar. |
| `/cleto-onboard` | Recorrer el ciclo completo en modo tutorial. |
| `/cleto-transplant` | Mudar el proyecto entre máquinas (export/import). |

Para test automation usá la skill `/cleto-test` (fases plan / generate / heal / coverage), que detecta la herramienta declarada por el proyecto (Playwright cuando está habilitado, o Selenium, Cypress, etc.).

## Reglas del ciclo

- **Conformidad sin delta**: si el change no tiene `specs/` y su `proposal.md` cita un
  `spec:<capability>#<requirement>` que resuelve contra una spec canónica, se archiva como
  conformidad sin tocar `aspec/specs/`. Sin cita resoluble, el archive se rechaza.
- **Merge determinístico**: el sync del archive pasa por `ancleto specs merge --change <slug>`
  (operaciones por título exacto de `### Requirement:`), con `--dry-run`, `--json` y fail-closed.
- **Orden del archive**: merge/sync de specs → preflight read-only de decisiones aprobadas →
  promoción a `.ancleto/memory.db` → move del change → commit.
- **Garantías**: si el proposal declara garantías de efecto sobre estado y no se sostienen bajo el
  modelo real, `/cleto-verify` emite `GUARANTEE NOT SUSTAINED` (CRITICAL) y el archive se bloquea.
- **Backlog**: al cerrar sesión se actualiza `aspec/backlog.md` con lo hecho, lo descartado y lo
  pendiente.
- **Juez semántico**: `ancleto judge` (opt-in con `judge.enabled`) es **advisory** y nunca reemplaza
  al gate del ciclo ni al archive.
