# Desarrollo

## Entorno

- **Node.js 24** (CI usa `node-version: 24`).
- JavaScript ESM (`"type": "module"`) — sin TypeScript ni `tsconfig.json`.
- **Cero dependencias de runtime**: el paquete no debe sumar deps de producción. Las únicas devDeps
  son `eslint` y `globals`.

```bash
npm ci
node src/cli/index.js --help   # ejecutar la CLI sin instalar
```

## Comandos declarados

| Comando | Qué corre |
|---|---|
| `npm run lint` | `eslint src/ test/ scripts/` |
| `npm test` | `node --test "test/*.test.js"` |
| `npm run test:affected` | Corre solo los tests afectados por el diff; cae fail-closed a la suite completa si el plan no está `complete`. |

Para validaciones acotadas, pasar **rutas explícitas** al archivo relevante. Nunca `node --test` sin
acotar: descubre archivos fuera de la suite declarada.

No hay formatter configurado (`not-configured`) ni typecheck (paquete JS).

## CI / publicación

`.github/workflows/publish.yml` se dispara con un tag `v*` (o manual):

1. `npm ci`
2. `npm run lint`
3. `node --test test/*.test.js`
4. `npm publish --access public` (se omite si la versión ya existe)
5. crea el GitHub Release
6. canary no bloqueante del tarball en npm

## Convenciones

- **Commits**: Conventional Commits (`feat(scope):`, `fix(scope):`, `chore(scope):`). No commitear
  directo a ramas protegidas (`main`, `master`).
- **Operaciones destructivas** (borrado de BD, archivos clave, deploys) requieren confirmación
  explícita del usuario.
- **No breaking sin comunicar** en la CLI ni en los contratos de templates/memoria.
- **Secretos**: no copiar valores de `.ancletorc`, `opencode.json`, CI ni Azure; nombrar la variable
  y omitir el valor.

## Cambios en este repositorio

Los cambios con alcance incierto o arquitectura pasan por el flujo spec-driven del propio repo:

1. Crear artifacts en `aspec/changes/<name>/`.
2. Implementar y verificar.
3. Archivar con `/cleto-archive`.
4. Actualizar `aspec/backlog.md` antes de cerrar la sesión.

Archivos sensibles a tener en cuenta:

- `src/cli/index.js` — entry point e instalación/actualización (assets, merge de bloques `LOCKED`,
  MCP, tiers).
- `src/core/memory/*` — SQLite nativo + FTS5 con supersesión atómica por `memory_key`.
- `agents/`, `commands/`, `skills/`, `templates/` — superficie instalable: cambiarlos altera lo que
  reciben todos los proyectos usuarios.
- `.ancletorc` — manifiesto de instalación; no editar a mano durante el discovery.

## Memoria del proyecto

La memoria del repo vive en `.ancleto/memory.db` y se consulta con `searchMemory`; las reglas del
protocolo están en `AGENTS.md`. Antes de revertir una decisión arquitectónica o cambiar contratos de
API/persistencia, recuperar el texto completo de las entradas relacionadas.

> `aspec/` se versiona; `.ancleto/` se ignora.
