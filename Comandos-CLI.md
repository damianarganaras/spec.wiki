# Comandos CLI

Entry point: `src/cli/index.js` (bins `ancleto` y `aspec`). También se puede ejecutar sin instalar:

```bash
node src/cli/index.js <comando>
```

## Instalación y actualización

```bash
ancleto init [--agent <nombre>] [--tier <nivel>] [--lang <codigo>] [--exclude <globs>]
             [--with-azure] [--with-playwright] [--playwright-browser <b>] [--no-mcp]
             # Configura el proyecto (interactivo en TTY)

ancleto install [--project <dir>] [--tier <nivel>] [--agent <nombre>] [--lang <codigo>]
                [--exclude <globs>] [--no-mcp] [--with-engram]
                [--with-playwright|--no-playwright] [--playwright-browser <b>]
                # Instala agentes, skills y templates

ancleto update [--project <dir>] [--global]
             # Alias de install: re-instala sobre lo existente

ancleto upgrade
             # Re-aplica templates y skills respetando tus personalizaciones
```

## Descubrimiento

```bash
ancleto discovery [--compress] [--include <glob>] [--ignore <glob>] [--token-budget <n>]
             # Empaqueta el repo con Repomix según tu tier

ancleto discovery --check
             # Estado del technical seed: READY / STALE / PARTIAL / MISSING + impact
```

## SDD y specs

```bash
ancleto specs check [--change <nombre>] [--json]
             # Valida los keywords canónicos en aspec/specs y en los deltas de un change

ancleto specs merge --change <slug> [--dry-run] [--json]
             # Aplica el delta del change a la spec canónica (fail-closed)
```

## Juez semántico (advisory)

```bash
ancleto judge [--json] [--require] [--dry-run] [--timeout <ms>]
             # Señal semántica vía el binario externo jev-spec (pin jev-spec@0.4.1)
```

Es **opt-in y advisory**: solo corre con `judge.enabled: true` en `.ancletorc`; sin eso reporta
`skipped` y sale 0. Nunca es gate de `check`, `specs merge` ni del archive. La credencial se lee solo
de `TYPESAFE_AI_API_KEY`. `--dry-run` imprime el comando sin ejecutar el binario.

## Memoria

```bash
ancleto memory context [--scope <project|feature|task>] [--out <archivo>]
ancleto memory list [--type rule|decision] [--scope ...] [--all] [--json]
ancleto memory status [--json]
             # Estado advisory: ok / empty / no-db / uninitialized (read-only, no crea la base)
ancleto memory doctor [--rebuild]
ancleto memory curate [--json] [--strict]
ancleto memory snapshot --out <archivo.db> [--force] [--json]
ancleto memory merge --target <key> --sources <k1,k2,...> [--dry-run] [--force-critical] [--json]
ancleto memory consolidate [--dry-run] [--apply] [--force-critical] [--json]
ancleto memory repair refs --memory-key <key> [--apply] [--force-critical] [--json]
             # Remueve solo las refs inexistentes de un nodo (dry-run por defecto)
ancleto memory export [--out <archivo>]
ancleto memory import <archivo> [--dry-run] [--json]
ancleto memory gc [--dry-run] [--days N]
ancleto mcp
             # Servidor MCP de memoria propia (stdio); lo consume tu IDE
```

Ver [Memoria persistente](Memoria-Persistente) para el contrato de cada operación.

## Proyectos

```bash
ancleto projects [list] [--json]
ancleto projects scan <raíz> [--dry-run] [--json]
ancleto projects prune [--dry-run] [--json]
ancleto projects info [ruta] [--json]
ancleto projects update [--all] [--json]
```

El registro es local (`~/.config/ancleto/projects.json`; `ANCLETO_PROJECTS_FILE` lo redirige) y no
viaja con el repositorio.

## Diagnóstico

```bash
ancleto check     # Integridad de la instalación (faltantes / huérfanos / MCP / tier)
ancleto doctor    # Entorno: Node, node:sqlite, opencode.json
ancleto affected [--cwd <dir>] [--json] [--tests] <archivo...>
                  # Affected-set por el grafo de imports; --tests agrega el plan de tests a correr
ancleto stats [--all] [--limit N] [--since YYYY-MM-DD] [--session <id>] [--json]
                  # Tokens/costo por sesión de opencode (rollup de subagentes)
ancleto stats failures [--class env|check|tool|unknown] [--tool <t,...>] [--json]
                  # Fallos de tool parts de opencode clasificados
```

`check` y `doctor` son **advisory**: sus hallazgos (deriva de versión, MCP no parseable, comandos
rotos, tier huérfano) no cambian el exit code salvo en los casos de error real.

## Portabilidad

```bash
ancleto export [--tar <archivo>]
             # Bundle portable + manifest.json, sin rutas ni secretos

ancleto import <bundle> [--repair]
ancleto import --repair
             # Restaura el bundle regenerando el MCP local; --repair solo arregla
             # entradas con command inexistente
```

El bundle nunca incluye credenciales, `service.json`, configuración global ni `memory.db`.

## Ayuda

`ancleto --help` y `ancleto <subcomando> --help` / `-h` imprimen el uso. En los subcomandos que
mutan estado, `--help` sale con exit 0 y **no escribe nada**.
