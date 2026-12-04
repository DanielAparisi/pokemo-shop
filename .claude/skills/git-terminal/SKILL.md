---
name: git-terminal
description: >-
  Uso de git y GitHub CLI (gh) desde la terminal, con foco en ramas: crear, cambiar, sincronizar,
  rebase, resolver conflictos, stash, worktrees, limpiar ramas, push seguro, deshacer cambios,
  recuperar trabajo perdido (reflog), etiquetas y pull requests. Úsala siempre que haya que
  ejecutar comandos git o gh, o cuando el usuario pregunte "cómo hago X en git", tenga un
  conflicto, haya perdido cambios o quiera limpiar ramas. Para las reglas de nombres y flujo del
  proyecto, combínala con la skill git-branching-model.
---

# Git desde la terminal (foco en ramas)

Comandos modernos: **`git switch`** para cambiar de rama y **`git restore`** para descartar cambios, en lugar del antiguo `git checkout`, que hace ambas cosas y es fácil de confundir.

## Reglas de seguridad (para Claude y para el usuario)

1. **Mirar antes de tocar**: `git status` y `git branch -vv` antes de cualquier cambio de rama, rebase, reset o borrado.
2. **Comandos destructivos solo con confirmación explícita del usuario**: `reset --hard`, `clean -fd`, `branch -D`, `push --force*`, `rebase` de ramas ya publicadas y compartidas, `stash drop/clear`.
3. **Nunca `push --force` a `main` ni a `develop`.** En ramas propias, siempre `--force-with-lease`, nunca `--force` a secas.
4. **Commit o stash antes de cambiar de rama** si hay cambios sin guardar.
5. **Claude no puede usar comandos interactivos** (`rebase -i`, `add -p`, `add -i`): ver "Sin modo interactivo" más abajo.
6. **No commitear secretos.** Revisar `git diff --staged` antes de cada commit.

## Configuración recomendada (una vez)

```bash
git config --global init.defaultBranch main
git config --global pull.rebase true          # pull = fetch + rebase, sin merges innecesarios
git config --global fetch.prune true          # borra referencias a ramas remotas eliminadas
git config --global rebase.autoStash true     # guarda y restaura cambios locales al hacer rebase
git config --global rebase.autoSquash true    # aplica los commits fixup! automáticamente
git config --global rerere.enabled true       # recuerda cómo resolviste un conflicto
git config --global push.autoSetupRemote true # el primer push crea la rama remota sola
git config --global branch.sort -committerdate
```

## Ver dónde estás

```bash
git status -sb                         # estado corto + rama + adelantado/atrasado
git branch -vv                         # ramas locales, su remota y último commit
git branch -a                          # incluye remotas
git log --oneline --graph --decorate --all -20   # historial en árbol
git log develop..HEAD --oneline        # commits de mi rama que no están en develop
git diff develop...HEAD --stat         # qué cambia mi rama respecto a develop
```

## Crear y cambiar de rama

```bash
git switch develop && git pull                     # partir siempre de develop actualizado
git switch -c feature/catalog-tcgdex-import        # crear y cambiar
git switch -                                       # volver a la rama anterior
git switch -c hotfix/payments-signature main       # crear desde otra rama sin moverte antes
git switch --track origin/feature/x                # traer una rama remota que no tienes
git branch -m nuevo-nombre                         # renombrar la rama actual
```

## Guardar trabajo

```bash
git add ruta/fichero                   # añadir ficheros concretos (mejor que "git add ." a ciegas)
git diff --staged                      # revisar lo que vas a commitear
git commit -m "feat(catalog): importar expansiones desde TCGdex"
git commit --amend --no-edit           # añadir lo olvidado al último commit (solo si NO está publicado)
git commit --fixup <sha>               # corrección para un commit anterior; se aplica al hacer rebase
```

## Mantener la rama al día

```bash
git fetch                              # traer novedades sin tocar tu trabajo
git rebase origin/develop              # reaplicar tus commits encima del develop actual
git push --force-with-lease            # obligatorio tras un rebase de una rama ya subida (solo ramas propias)
```

`--force-with-lease` falla si alguien subió algo a tu rama que tú no tienes: protege contra pisar trabajo ajeno.

Rebase frente a merge: **rebase** para actualizar tu rama de trabajo (historial lineal); **merge** solo para integrar ramas permanentes (`develop` → `main`, `main` → `develop`).

## Resolver conflictos

```bash
git status                             # lista los ficheros en conflicto
# editar cada fichero: quitar <<<<<<< ======= >>>>>>> dejando el resultado correcto
git add fichero-resuelto
git rebase --continue                  # o: git merge --continue
git rebase --abort                     # deshacer el rebase entero y volver al estado anterior
```

Durante un **rebase**, `--ours` es la rama de destino (develop) y `--theirs` son **tus** commits. Es al revés que en un merge.

```bash
git restore --theirs ruta/fichero      # quedarse con tu versión (en un rebase)
git diff --name-only --diff-filter=U   # ficheros que aún tienen conflicto
```

## Sin modo interactivo (cómo limpia commits Claude)

`git rebase -i` abre un editor y Claude no puede usarlo. Alternativas:

```bash
# Juntar los commits de la rama en uno solo
git reset --soft $(git merge-base HEAD origin/develop)
git commit -m "feat(catalog): importar expansiones desde TCGdex"

# Aplicar commits fixup! sin abrir editor
GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash origin/develop
```

El usuario sí puede usar `git rebase -i origin/develop` en su terminal para reordenar, renombrar o juntar commits.

## Cambiar de tarea a medias

```bash
git stash push -m "carrito a medias"   # guardar cambios sin commit
git stash push -u -m "..."             # incluye ficheros nuevos sin seguimiento
git stash list
git stash pop                          # recuperar el último y quitarlo de la lista
git stash apply stash@{1}              # recuperar uno concreto sin quitarlo
```

Para trabajar en **dos ramas a la vez** sin stash, usa **worktrees**:

```bash
git worktree add ../pokemo-shop-hotfix -b hotfix/payments-signature main
git worktree list
git worktree remove ../pokemo-shop-hotfix
```

## Subir y abrir PR (GitHub CLI)

```bash
git push                                            # con push.autoSetupRemote crea la rama remota
gh pr create --base develop --title "feat(catalog): importar expansiones desde TCGdex" --body "..."
gh pr status
gh pr checks                                        # estado del CI
gh pr view --web
gh pr merge --squash --delete-branch                # feature → develop (pedir confirmación antes)
```

## Publicar una versión (develop → main)

```bash
gh pr create --base main --head develop --title "release: v0.2.0"
gh pr merge --merge                                 # merge commit, no squash
git switch main && git pull
git tag -a v0.2.0 -m "Fase 2: catálogo"
git push origin v0.2.0
gh release create v0.2.0 --generate-notes
```

## Hotfix

```bash
git switch main && git pull
git switch -c hotfix/payments-signature-check
# ...arreglo + commit...
gh pr create --base main
# tras fusionar: etiquetar el parche (v0.2.1) y llevar main a develop
git switch develop && git pull && git merge main && git push
```

## Limpiar ramas

```bash
git fetch --prune
git branch --merged develop                         # ramas ya fusionadas (seguras de borrar)
git branch -d feature/x                             # borra solo si está fusionada
git push origin --delete feature/x                  # borrar en remoto
git branch -vv | grep ': gone]'                     # ramas cuya remota ya no existe
```

Con **squash merge**, git no detecta la rama como fusionada y `-d` se niega. Comprueba que la PR está fusionada (`gh pr view feature/x`) y entonces usa `-D`, con confirmación.

## Deshacer cosas

| Quiero… | Comando |
|---|---|
| Descartar cambios de un fichero sin commitear | `git restore ruta/fichero` |
| Sacar un fichero del staging | `git restore --staged ruta/fichero` |
| Deshacer el último commit manteniendo los cambios | `git reset --soft HEAD~1` |
| Deshacer un commit **ya publicado** | `git revert <sha>` (crea un commit inverso; no reescribe historial) |
| Cambiar el mensaje del último commit (no publicado) | `git commit --amend -m "..."` |
| Dejar la rama igual que la remota (**pierde cambios locales**) | `git reset --hard origin/<rama>`, solo con confirmación |

## Recuperar trabajo "perdido"

```bash
git reflog                             # todo lo que ha apuntado HEAD, incluidos commits "borrados"
git switch -c rescate <sha-del-reflog> # recuperarlo en una rama nueva
git fsck --lost-found                  # último recurso: objetos sueltos (p. ej. stash borrado)
```

Casi nada se pierde en git si estuvo commiteado o en un stash: el reflog lo guarda unos 90 días.

## Errores frecuentes

| Mensaje | Qué pasa y qué hacer |
|---|---|
| `Your local changes would be overwritten` | Hay cambios sin guardar: commit o `git stash` antes de cambiar de rama |
| `rejected (non-fast-forward)` | El remoto tiene commits que no tienes: `git pull` (rebase). Tras un rebase propio: `--force-with-lease` |
| `stale info` con `--force-with-lease` | Alguien subió a tu rama: `git fetch` y revisar antes de volver a intentar |
| `You are in 'detached HEAD' state` | No estás en una rama: `git switch -c nueva-rama` si quieres conservar lo hecho |
| `The branch is not fully merged` | `-d` protege trabajo no fusionado; comprobar la PR antes de usar `-D` |
| Commit hecho en la rama equivocada | `git switch rama-correcta && git cherry-pick <sha>`, luego quitarlo de la otra con `reset` (si no se publicó) o `revert` |
