# Ancleto (`@ancleto/spec`)

Orquestador de **Spec-Driven Development (SDD)** para IDEs con agentes de IA. No es una web app ni
una API: es un CLI (binarios `ancleto` y `aspec`) que vive dentro de tu IDE y organiza el trabajo en
tres pilares:

| Pilar | Qué hace |
|---|---|
| **Especificar** | Ciclo de *changes* con artifacts (`proposal`, `design`, `tasks`, delta specs) y specs canónicas versionadas en `aspec/`. |
| **Descubrir** | Technical seed del repositorio (mapa topológico + pack Repomix) para que el agente entienda el proyecto sin barrerlo entero. |
| **Recordar** | Memoria persistente local en `.ancleto/memory.db` (SQLite + FTS5): reglas y decisiones del proyecto. |

## Requisitos

- **Node.js ≥ 24.0.0** (obligatorio: el motor de memoria usa `node:sqlite`).
- **Repomix** (opcional): se resuelve vía `npx` si no está instalado globalmente.

## Inicio rápido

```bash
npm install -g @ancleto/spec
cd tu-proyecto
ancleto init          # .ancletorc + aspec/ + AGENTS.md + PRODUCT.md + working-context
ancleto discovery     # genera el mapa y el pack del repositorio
```

Después, dentro del IDE:

```text
/cleto-new  y  /cleto-propose   planificar un feature
/cleto-apply  y  /cleto-verify  implementar y validar
/cleto-archive                  consolidar historial y aprendizajes
```

## Mapa de la wiki

| Página | Para qué |
|---|---|
| [Instalación](Instalacion) | Requisitos, hosts/IDEs, tiers de costo, MCP y `.gitignore`. |
| [Ciclo SDD](Ciclo-SDD) | Changes, artifacts, specs canónicas y comandos `/cleto-*`. |
| [Comandos CLI](Comandos-CLI) | Referencia completa de `ancleto` / `aspec`. |
| [Memoria persistente](Memoria-Persistente) | Motor SQLite+FTS5, tools MCP, scopes y working-context. |
| [Descubrimiento técnico](Descubrimiento-Tecnico) | Seed, frescura (`impact`) y regeneración parcial. |
| [Agentes y skills](Agentes-y-Skills) | Los 10 agentes, 21 skills, 16 commands y adaptación por host. |
| [Desarrollo](Desarrollo) | Tests, lint, CI y convenciones del repositorio. |

## Estructura del repositorio

```text
src/
  cli/              # index.js (entry point y subcomandos), ui.js (wizard/menús TTY)
  core/             # discovery, repomix-tier, tier-models, specs-merge, test-selection
  core/memory/      # database, engine, tools, mcp-server, doctor, working-context
agents/             # 10 subagentes instalables (.md)
commands/           # comandos /cleto-* (.md)
skills/             # skills nativas (SKILL.md + references)
templates/          # AGENTS.md, PRODUCT.md
aspec/              # config.yaml, changes/ (activos), specs/ (canónicas), backlog.md
test/               # suite node --test (*.test.js)
docs/               # technical-discovery/ (seed) + documentación del framework
```

> Versión documentada: **0.44.0** (ver [`package.json`](https://github.com/damianarganaras/spec/blob/main/package.json)). Desde 0.44.0 la automatización vive en la skill `cleto-test` y la capacidad Playwright (`--with-playwright`); el perfil `test` (`--profile`) fue eliminado.
