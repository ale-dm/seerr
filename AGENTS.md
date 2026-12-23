# Seerr (fork) — instrucciones del proyecto

Fork propio de [Seerr](https://github.com/seerr-team/seerr), el gestor de peticiones de Plex, para añadirle funciones del grupo. Next.js, Express, TypeORM y TypeScript, con pnpm 10 y Node 22. El código sigue el estilo y el inglés del original; nuestras notas y commits, en español.

- `src/`: web. `server/`: API, entidades y trabajos. `seerr-api.yml`: contrato de la API. `cypress/` y `server/test/`: pruebas.
- `fork/`: lo nuestro (guías, estado y cambios). El resto es del original.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga. No escribe código.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR. Si eres tú, salta a [Skills](#skills).

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude.

### Si eres Claude

Para hacer una tarea o elegir la siguiente, carga la skill `tarea` (`/tarea`): trae el orden y la plantilla del encargo.

1. **Gasta poco contexto.** Abre como mucho 2 o 3 ficheros; si hace falta buscar más, que lo haga el `programador`.
2. **Encarga con `delegate_task`**, con `target`: `{ "providerInstanceId": "opencode", "model": "opencode-go/deepseek-v4.1-flash", "options": { "variant": "high" } }`. Una tarea, un encargo; en paralelo solo si son independientes y con `isolation: "worktree"`. No uses subagentes de Claude salvo que el usuario los pida.
3. **El encargo se entiende solo**: el `programador` no ve la conversación. T3 ya lo arranca con su rol (`default_agent` en `opencode.json`), pero en `full-access` no cuentes con los permisos de su cabecera.
4. **Espera el aviso de T3**, sin consultar el estado. Al terminar, lee el diff una vez: entero si toca permisos, peticiones o migraciones; si es enorme, las partes delicadas. No repitas sus pruebas si el CI está verde.
5. **Si hay fallos, una ronda de correcciones** con la lista completa. Si sigue mal, replantea el encargo.
6. Si OpenCode Go falla o se queda sin cuota, dilo y pregunta; no cambies de modelo ni programes tú.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `fork/SIGUIENTES_PASOS.md`: estado y decisiones abiertas. `fork/CHANGELOG.md`: qué hemos cambiado. `fork/planificacion/`: errores, deuda y tareas a mano. `fork/CONTRIBUTING.md`: ramas y PR.
- `../Seerr-NOTAS.md`, fuera del repositorio: estudio previo, ideas propias e issues analizadas.
- `CONTRIBUTING.md` y `docs/`: del proyecto original.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- Cambio de esquema = migración nueva de TypeORM, para SQLite y para PostgreSQL.
- Un endpoint nuevo se añade también a `seerr-api.yml`.
- Los textos van con el sistema de traducción (`pnpm i18n:extract`), nunca escritos en el componente.

## Es un fork

- Trabajamos solo en `ale-dm/seerr`. Con `gh`, siempre `-R ale-dm/seerr`: sin eso, la PR iría al original.
- `develop` es la copia del original y no lleva nada nuestro. Lo nuestro vive en `developer`.
- Para ponerse al día: `git fetch upstream`, rama `chore/upstream-AAAA-MM-DD` desde `developer`, `git merge upstream/develop` y PR a `developer` con merge commit.
- El original no acepta contribuciones hechas por una IA. Si el usuario quiere enviarles algo, lo escribe, lo revisa y lo envía él; antes, lee su `CONTRIBUTING.md`.

## Comprobar

`nice -n 19 pnpm typecheck`, `nice -n 19 pnpm lint` y `nice -n 19 pnpm test`, uno a uno: en esta máquina corre producción. `pnpm build` solo al final de un cambio grande.

## Antes de dar un cambio por terminado

- ¿Funciona con los datos que ya hay en una instalación real?
- ¿Se podrá seguir trayendo lo nuevo del original sin conflictos? Cuanto menos toques, mejor.
- Un test del caso que puede romperlo.
- El cambio, en `fork/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- La instancia real es el contenedor `jellyseerr`, con datos en `/compose/jellyseerr`: no la toques ni la uses para probar.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `develop` ni a `developer`. Nunca un push, una PR, una issue ni un comentario en `seerr-team/seerr`.
