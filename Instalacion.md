# Instalación

## Requisitos

| Requisito | Detalle |
|---|---|
| **Node.js ≥ 24.0.0** | Obligatorio: el motor de memoria usa el módulo nativo `node:sqlite`. |
| **Repomix** | Opcional: se resuelve vía `npx` cuando no está instalado globalmente. |

## Instalar

```bash
# Global (disponible en todos tus proyectos)
npm install -g @ancleto/spec

# O desde la propia CLI
ancleto install

# Acotada a un proyecto (inyecta templates y .opencode/)
ancleto install --project /ruta/repo

# Sin modificar la configuración MCP de tu IDE
ancleto install --no-mcp

# Actualizar conservando tus personalizaciones
ancleto update
```

`init` **no pisa** lo que ya existe: si el repo tiene su propio `AGENTS.md` o `PRODUCT.md`, los
respeta y solo fusiona los bloques `<!-- LOCKED -->` del template. Si existe una carpeta legacy
`openspec/`, `init`, `install --project` y `upgrade` la migran por copia a `aspec/`.

## Hosts soportados

`--agent <nombre>` selecciona el layout nativo a materializar y el pipeline de adaptación de
frontmatter. La instalación es **aditiva y no destructiva**.

| Host (`--agent`) | skills | agents | commands |
|---|---|---|---|
| `opencode` (default) | `.opencode/skills/<n>/SKILL.md` | `.opencode/agents/<n>.md` | `.opencode/commands/<n>.md` |
| `claude` | `.claude/skills/<n>/SKILL.md` | `.claude/agents/<n>.md` | `.claude/commands/<n>.md` |
| `vscode` | `.github/skills/<n>/SKILL.md` | `.github/agents/<n>.agent.md` | `.github/prompts/<n>.prompt.md` |
| `antigravity` | `.agents/skills/<n>/SKILL.md` | `.agents/agents/<n>.md` | como command-skill |
| `cursor` | `.cursor/skills/<n>/SKILL.md` | — | — |
| `roo` | `.roo/skills/<n>/SKILL.md` | — | — |
| `copilot` | — | `.github/prompts/<n>.prompt.md` | `.github/prompts/<n>.prompt.md` |
| `commandcode` | `.commandcode/skills/<n>/SKILL.md` | `.commandcode/agents/<n>.md` | `.commandcode/commands/<n>.md` |

Los assets que un host no soporta no se escriben: el instalador avisa por `stderr` y no aborta.

## Tiers de costo

| Tier | Qué hace |
|---|---|
| `normal` | Modelos balanceados. Es el **default** de `install` sin `--tier`. |
| `minimo` | Modelo pago más económico viable, alta compresión de contexto y exclusión de tests/docs en el discovery. |
| `gratis` | Modelos gratuitos, empaquetado agresivo y límite estricto de tokens. |

El tier se persiste en `.ancletorc` y en `.ancleto-tier`. El `model:` canónico publicado en
`agents/*.md` es `opencode-go/deepseek-v4.1-flash`; `ancleto upgrade` materializa la canónica, un
`install --tier` reescribe los modelos.

## MCP y costo en contexto

El instalador configura por defecto el MCP de memoria propia (`ancleto-memory`) y `caveman`. El MCP
**engram** no se agrega por defecto: sumalo con `--with-engram`.

| MCP | Herramientas | Tokens por request |
|---|---|---|
| `ancleto-memory` | 3 | ~500 |
| caveman | 5 | ~830 |
| engram (solo con `--with-engram`) | 18 | ~4.900 |

Medición real de consumo por sesión (solo opencode): `ancleto stats`.

## Configuración (`.ancletorc`)

```bash
ancleto init --agent opencode --tier normal --lang es
ancleto init --lang auto      # detecta el idioma de tus primeros mensajes
ancleto init --exclude "**/*.test.*,**/*.png,docs"
ancleto init --with-azure     # Azure DevOps en lugar de GitHub por defecto
ancleto init --with-playwright --playwright-browser chrome  # capacidad Playwright (MCP + navegador)
```

- **Idioma**: el contenido de `proposal.md`, `tasks.md` y `specs/` sigue `language` (`auto | es | en | pt`).
  Los keywords (`Requirement`, `Scenario`, `SHALL`, `WHEN`/`THEN`/`AND`) y los nombres de
  archivos/directorios nunca se traducen.
- **Exclusiones del discovery**: se guardan en `.ancletorc` → `discovery.exclude` y se preservan en
  `update`/`upgrade`.

## `.gitignore` recomendado

| Ruta | Recomendación | Por qué |
|---|---|---|
| `aspec/` | **Versionar** | Fuente de verdad: specs e historial de changes. |
| `.ancleto/` | **Ignorar** | Base SQLite local y working-context; cada integrante la regenera. |
| `.ancletorc` | **Decisión del equipo** | Versionarlo alinea agente/tier/discovery. |

> Error común: ignorar `aspec/` junto con `.ancleto/`. La memoria local es descartable; la
> fuente de verdad no.
