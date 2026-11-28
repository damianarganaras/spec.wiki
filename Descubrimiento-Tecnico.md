# Descubrimiento técnico

El *technical seed* es un conjunto de documentos que describe el repositorio para que el agente
responda preguntas de arquitectura, flujos e impacto **sin barrer todo el código**.

Vive en `docs/technical-discovery/`:

| Archivo | Contenido |
|---|---|
| `index.md` | Router: qué leer según la pregunta. |
| `overview.md` | Propósito, componentes y flujos principales. |
| `setup.md` | Instalación, comandos, entorno y tests. |
| `decisions.md` | Reglas, contratos, riesgos y deuda. |
| `integrations.md` | Sistemas externos y dependencias observables. |
| `inventory.md` | Cobertura por directorios/globs. |
| `unknowns.md` | Límites de evidencia: qué no se pudo verificar. |
| `units/` | Catálogo de módulos, agents, skills y commands. |
| `seed-map.json` | Mapeo doc ↔ áreas, usado por la regeneración parcial. |

## Generar el seed

```bash
ancleto discovery --check   # estado + impact + configuración
ancleto discovery           # genera .discovery-map.json, el pack Repomix y el estado
ancleto discovery --compress
ancleto discovery --include <glob> --ignore <glob> --token-budget <n>
```

El empaquetado usa **Repomix** (se resuelve por `PATH` o vía `npx`). En el IDE, la skill
`ancleto-technical-discovery` orquesta la generación del seed a partir del pack.

## Frescura: `discovery --check`

Estados: **`READY`**, **`STALE`**, **`PARTIAL`**, **`MISSING`**. `STALE` además reporta `impact`:

| `impact` | Significado | Qué pasa |
|---|---|---|
| `none` | Sin cambios | El agente trabaja normal. |
| `minor` | Cambios fuera de áreas materiales | El agente trabaja y lo anota en el resumen; no ofrece regenerar. |
| `material` | Cambió un config de runtime, un entry point o apareció un directorio raíz | El agente ofrece regenerar, solo con aprobación explícita. |

Reglas de medición:

- El bump de `version` de primer nivel del `package.json` raíz **no** cuenta como cambio material
  ni de contenido (el resto del archivo sí).
- Son **efímeras** y no afectan la frescura: `.ancleto/`, todo `.ancleto/**`, el
  `.discovery-map.json` raíz, `documentation/**` y `audit logs/**`. `docs/**` y `aspec/**` sí cuentan.
- El estado persistido declara `version: 1` + `ruleVersion: 2` con
  `semantic: { hash, fileHashes }`; `schemaVersion: 2` es el campo del JSON de `--check`.

`--check` es **read-only** y nunca regenera por sí solo.

## Regeneración parcial

`--check` devuelve `affectedDocs`: los documentos cuyas áreas cambiaron. Con un reporte `minor`
aprobado, el seed-writer reescribe **solo esos documentos** usando `seed-map.json`; sin ese archivo
la regeneración es completa.

## Exclusiones

Se declaran en `.ancletorc` → `discovery.exclude` y se preservan en `update`/`upgrade`:

```bash
ancleto init --exclude "**/*.test.*,**/*.png,docs"
```

Los globs se traducen por segmentos (`**/`, `/**`, `**`, `*`, `?`) con anclaje; el `RegExp` se
cachea por string. Excluir reduce el tamaño del pack y estabiliza la detección de cambios. El tier
`minimo` además excluye `test/**`, `docs/**` y `**/*.md` del cuerpo del pack.

> El seed orienta, no reemplaza al código: para un detalle exacto hay que leer el archivo citado.
