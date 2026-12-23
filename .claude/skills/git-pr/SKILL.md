---
name: git-pr
description: Ramas, commits y pull requests de Seerr (fork). Cárgala solo cuando la tarea sea crear una rama, hacer commit, push o abrir, actualizar o mergear una PR. No hagas commit ni push si no te lo han pedido.
---

Resumen operativo de `fork/CONTRIBUTING.md`; si hay duda, manda ese fichero.

## Rama

`git status` limpio y `git fetch origin && git switch -c feature/<issue>-<tema> origin/developer` (o `fix/`, `refactor/`, `docs/`). Siempre desde `origin/developer`: la local puede ir por detrás. Si hay cambios que no son tuyos, para y avisa.

## Commit y PR

- Conventional Commits en español: `feat(web): descripción (#12)`. Tipo en minúscula, sin punto final. El título de la PR es el commit final.
- Antes: lo que dice «Comprobar» en `AGENTS.md`, y `git diff origin/developer --stat` solo con lo tuyo.
- El asistente de commits del original pide un terminal y falla con agentes. Pasa antes `npx lint-staged` y `echo "<mensaje>" | npx commitlint`, y haz el commit con `HUSKY=0 git commit`.
- PR a `developer` que diga qué cambia, por qué y cómo se ha probado, con `Closes #<n>`. Ábrela con `gh pr create -R ale-dm/seerr --base developer`.

## Merge

`feature → developer`: squash con `gh pr merge -R ale-dm/seerr <n> --squash`, cuando las pruebas de «Comprobar» hayan pasado. Después, borra la rama remota. A `develop` no se sube nada nuestro. Nunca `git push upstream`.
