# Cómo trabajamos en Seerr (fork)

Esto es para nuestro fork, `ale-dm/seerr`. Para el proyecto original vale su propio [`CONTRIBUTING.md`](../CONTRIBUTING.md).

## Ramas

- **`develop`**: copia del original. No lleva nada nuestro.
- **`developer`**: nuestra rama de trabajo. Todo entra por PR.
- **`feature/`, `fix/`, `docs/`, `chore/`**: una rama por cada cosa, desde `developer`.

Para traer lo nuevo del original: rama `chore/upstream-AAAA-MM-DD`, `git merge upstream/develop` y PR a `developer` con merge commit.

## Commits y pull requests

- [Conventional Commits](https://www.conventionalcommits.org/es/) en español: `feat(web): descripción (#12)`.
- La PR va a `developer` de **nuestro** fork (`gh pr create -R ale-dm/seerr --base developer`), con squash. Di qué cambia, por qué y cómo se ha probado.
- Cambia lo mínimo del original: cuanto más se toque, más cuesta ponerse al día.
- Anota el cambio en [`CHANGELOG.md`](CHANGELOG.md).

## Pruebas

`nice -n 19 pnpm typecheck`, `nice -n 19 pnpm lint` y `nice -n 19 pnpm test`, uno a uno: en esta máquina corre producción. `pnpm build` solo al final de un cambio grande.

## Trabajar con agentes

Las instrucciones están en [`AGENTS.md`](../AGENTS.md). Órdenes: `/tarea`, `/fallo`, `/idea` y `/probar`.
