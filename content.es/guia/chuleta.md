---
title: "Chuleta de órdenes"
weight: 40
bookToc: true
---

# Chuleta de órdenes

Todas las órdenes del curso, agrupadas. Entre `< >` lo que tienes que cambiar.

## Empezar

| Orden | Qué hace |
|---|---|
| `git config --global user.name "<nombre>"` | Tu nombre en los commits (también `user.email`) |
| `git init` | Convierte la carpeta actual en un repositorio |
| `git clone <url> [<carpeta>]` | Copia un repositorio remoto con toda su historia |
| `git help <orden>` · `git <orden> -h` | Ayuda completa · resumen de opciones |

## El día a día

| Orden | Qué hace |
|---|---|
| `git status` · `git status -s` | Qué ha cambiado y en qué zona está (forma larga · corta) |
| `git add <fichero>` · `git add .` · `git add -p` | Prepara cambios (un fichero · todo · trozo a trozo) |
| `git commit -m "<mensaje>"` | Guarda lo preparado como un commit |
| `git diff` · `git diff --staged` | Cambios sin preparar · cambios ya preparados |
| `git rm <fichero>` · `git mv <viejo> <nuevo>` | Borra o renombra y lo prepara a la vez |
| `git rm --cached <fichero>` | Deja de vigilar un fichero sin borrarlo del disco |

## Historia

| Orden | Qué hace |
|---|---|
| `git log --oneline --graph --all` | La historia en dibujo, todas las ramas |
| `git log -p <fichero>` | Cada cambio de un fichero, con su diferencia |
| `git log --author="<nombre>" --since="2 weeks"` | Filtrar por autor y fecha |
| `git log -S "<texto>"` | Commits que añadieron o quitaron ese texto |
| `git show <commit>` | Qué cambió en un commit |
| `git blame <fichero>` | Quién cambió por última vez cada línea |

## Deshacer

| Orden | Qué hace |
|---|---|
| `git restore <fichero>` | Descarta los cambios sin preparar de un fichero ⚠ |
| `git restore --staged <fichero>` | Lo saca del área de preparación (no pierde nada) |
| `git commit --amend` | Rehace el último commit (solo si no lo has subido) |
| `git revert <commit>` | Crea un commit que deshace otro (seguro en ramas compartidas) |
| `git reset --soft HEAD~1` | Deshace el último commit y deja sus cambios preparados |
| `git reset HEAD~1` | Deshace el último commit y deja sus cambios sin preparar |
| `git reset --hard HEAD~1` | Deshace el último commit **y borra sus cambios** ⚠ |
| `git reflog` | Dónde ha estado HEAD: para recuperar lo «perdido» |

## Ramas

| Orden | Qué hace |
|---|---|
| `git branch` · `git branch -a` · `git branch -vv` | Ramas locales · también remotas · con su seguimiento |
| `git switch <rama>` · `git switch -c <rama>` | Cambiar de rama · crearla y cambiar |
| `git merge <rama>` · `git merge --no-ff <rama>` | Fusiona en la actual · siempre con commit de fusión |
| `git merge --abort` | Abandona una fusión con conflictos |
| `git branch -d <rama>` · `-D` | Borra una rama fusionada · aunque no lo esté ⚠ |
| `git rebase <rama>` · `git rebase -i HEAD~<n>` | Reaplica tus commits encima de otra · ordena, une o cambia los últimos n |
| `git cherry-pick <commit>` | Copia un commit a la rama actual |

## Remotos

| Orden | Qué hace |
|---|---|
| `git remote -v` · `git remote add origin <url>` | Ver remotos · añadir uno |
| `git push -u origin <rama>` | Sube una rama nueva y la deja enlazada |
| `git push` · `git pull` · `git fetch` | Subir · traer y fusionar · solo traer |
| `git push --force-with-lease` | Sobrescribe tu rama remota solo si nadie ha subido nada ⚠ |
| `git push origin --delete <rama>` | Borra una rama del remoto |

## Guardar a medias, etiquetas y herramientas

| Orden | Qué hace |
|---|---|
| `git stash` · `git stash pop` · `git stash list` | Guarda cambios en el cajón · los recupera · lista |
| `git tag -a v1.0.0 -m "<mensaje>"` · `git push --tags` | Etiqueta una versión · sube las etiquetas |
| `git bisect start` · `good` · `bad` · `reset` | Busca el commit que rompió algo |
| `git clean -n` · `git clean -fd` | Lista · borra los ficheros sin seguimiento ⚠ |
| `git config --global alias.lg "log --oneline --graph --all"` | Crea el atajo `git lg` |
