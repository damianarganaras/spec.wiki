# Agentes y skills

## Agentes (10)

| Agente | Rol | Modo |
|---|---|---|
| `orchestrator` | Orquesta la tarea y delega en subagentes. | primary |
| `coder` | Implementa changes aprobados o instrucciones del orquestador. | subagent |
| `spec-writer` | Genera los artifacts del change (proposal, design, tasks, specs). | subagent |
| `tester` | Escribe/actualiza tests y verifica contra los inputs aprobados. | subagent |
| `reviewer` | Revisa correctitud, convenciones y alcance aprobado. | subagent |
| `documenter` | Cierra y archiva changes según el ciclo aspec. | subagent |
| `memory-keeper` | Dueño de la memoria del repo: recuerda al intake y registra al cierre. | subagent |
| `technical-discovery` | Especialista interno de contexto; evita barridos del repositorio. | subagent |
| `technical-seed-writer` | Genera/regenera el technical seed desde un pack Repomix. | subagent |
| `context-resolver` | Resuelve el contexto de intake (Work Item / card) antes del triage. | subagent |

## Superficie instalable

| Asset | Cantidad | Ubicación fuente |
|---|---|---|
| Agentes | 10 | `agents/*.md` |
| Comandos `/cleto-*` | 17 | `commands/*.md` |
| Skills | 22 | `skills/<n>/SKILL.md` |

Además hay `templates/` (`AGENTS.md`, `PRODUCT.md`).

## Skills y commands

- Los **commands** son el atajo del IDE (`/cleto-new`, `/cleto-apply`, …) y describen el ciclo.
- Las **skills** contienen el procedimiento detallado (`ancleto-archive`, `ancleto-verify`,
  `ancleto-technical-discovery`, `triage-clarifier`, …) y las invoca el agente cuando la tarea
  coincide.
- La skill `cleto-test` (`/cleto-test`) es tool-agnostic: detecta la herramienta de test del proyecto
  (Playwright, Selenium, Cypress…) y cubre planificación, generación, healing y cobertura. Playwright
  es un adapter soportado, habilitable como capacidad con `--with-playwright`.

Ver [Ciclo SDD](Ciclo-SDD) para el detalle de cada comando.

## Adaptación por host

Cada host recibe los assets en su layout nativo y con su frontmatter adaptado:

- **opencode** es el host completo: agents, commands y skills, y es el único que escribe `model:`
  al aplicar un tier.
- **claude**, **antigravity** y **commandcode** adaptan el frontmatter (inyectan `name`, mapean
  `tools` a ids verificados y omiten claves sin equivalencia).
- **vscode** y **copilot** materializan agents/commands como prompt files; **cursor** y **roo** solo
  skills.

Una tool sin id verificado se **omite con aviso**; un id inexistente colgaría el subagente.

## Modelos y tiers

- El `model:` **canónico publicado** en `agents/*.md` es `opencode-go/deepseek-v4.1-flash`; es lo que
  materializa `ancleto upgrade`.
- Un `install` **sin `--tier`** selecciona el tier `normal`, no la canónica.
- `minimo` resuelve por cadena contra el catálogo (`src/core/model-catalog.json`); si ningún
  candidato está disponible, aborta sin escribir modelos inventados.
- `gratis` usa únicamente modelos gratuitos.
- El catálogo se refresca a mano con `scripts/refresh-model-catalog.mjs`: ni el runtime ni CI
  descubren modelos ni acceden a la red.

> Un tier aplicado por `install`/`update` reescribe las líneas `model:`; `upgrade` no aplica tier.
> `ancleto check` reporta divergencias de frontmatter y avisos advisory de integridad del catálogo.
