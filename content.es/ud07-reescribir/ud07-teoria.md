---
title: "7 · Aprende"
weight: 1
bookToc: true
---

# 7 · Reescribir la historia

## Lo que vas a aprender

- Qué hace `git rebase` y en qué se diferencia de `merge`.
- La **regla de oro** de reescribir la historia.
- Ordenar, unir y corregir commits con el **rebase interactivo**.
- Copiar un commit a otra rama con `cherry-pick`.
- Guardar trabajo a medias con `stash`.
- Recuperar lo «perdido» con `reflog`.

---

## 1. `rebase`: empezar más tarde

Creaste la rama `ruta-bernia` el lunes. El miércoles, `main` tiene dos commits nuevos. Ya sabes ponerte al día con `git merge main`, que crea un commit de fusión. **Rebase** es la otra forma: coge tus commits y los **vuelve a aplicar encima** del final de `main`, como si hubieras creado la rama hoy.

```bash
git switch ruta-bernia
git rebase main
```

```text
Successfully rebased and updated refs/heads/ruta-bernia.
```

```mermaid
flowchart LR
    subgraph antes ["Antes"]
      direction LR
      A1["A"] --> B1["B"] --> C1["C ← main"]
      A1 --> X1["X"] --> Y1["Y ← ruta-bernia"]
    end
    subgraph despues ["Después de git rebase main"]
      direction LR
      A2["A"] --> B2["B"] --> C2["C ← main"] --> X2["X'"] --> Y2["Y' ← ruta-bernia"]
    end
    antes --> despues
```

Fíjate en las comillas: `X'` e `Y'` tienen el mismo contenido que `X` e `Y`, pero son **commits nuevos** con otro hash (su padre ha cambiado). Los originales quedan abandonados.

| | `git merge main` | `git rebase main` |
|---|---|---|
| Historia | Se ve la bifurcación y un commit de fusión | Línea recta |
| Commits existentes | No cambian | Se sustituyen por copias nuevas |
| Conflictos | Se resuelven una vez | Pueden aparecer en cada commit que se reaplica |
| Seguro en ramas compartidas | Sí | **No** |

### Conflictos durante un rebase

Git reaplica tus commits uno a uno. Si uno choca, se para:

```text
CONFLICT (content): Merge conflict in index.html
error: could not apply 7d1e0a2... Añade Bèrnia a la portada
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
```

1. Resuelve el fichero como siempre y `git add`.
2. `git rebase --continue` (no `git commit`).
3. Repite si se para en otro commit.

En cualquier momento, `git rebase --abort` deja todo como antes de empezar.

> [!NOTE]
> Durante un rebase, `HEAD` («ours») es la rama **sobre la que** reaplicas (`main`) y «theirs» es **tu** commit. Es al revés que en un merge, y confunde a todo el mundo al principio.

{{< animacion titulo="Qué hace git rebase main" alto="220" >}}
nodos:
  - {id: a, x: 70, y: 110, t: "A", forma: circulo, c: 1}
  - {id: b, x: 200, y: 55, t: "B", forma: circulo, c: 1}
  - {id: c, x: 330, y: 55, t: "C", forma: circulo, c: 1}
  - {id: x, x: 200, y: 165, t: "X", forma: circulo, c: 3}
  - {id: y, x: 330, y: 165, t: "Y", forma: circulo, c: 3}
  - {id: x2, x: 460, y: 55, t: "X'", forma: circulo, c: 3}
  - {id: y2, x: 590, y: 55, t: "Y'", forma: circulo, c: 3}
  - {id: main, x: 330, y: 14, t: "main", forma: etiqueta, c: 2}
  - {id: rama, x: 330, y: 205, t: "mi-rama", forma: etiqueta, c: 3}
flechas:
  - {id: f1, de: b, a: a}
  - {id: f2, de: c, a: b}
  - {id: f3, de: x, a: a}
  - {id: f4, de: y, a: x}
  - {id: f5, de: x2, a: c}
  - {id: f6, de: y2, a: x2}
pasos:
  - texto: "Saliste de `A` con `mi-rama` (X, Y). Mientras, `main` avanzó con B y C."
    mostrar: [a, b, c, x, y, f1, f2, f3, f4, main, rama]
  - texto: "`git rebase main` **vuelve a aplicar** tus cambios encima de C. X se copia como un commit nuevo, X' (otro hash)."
    mostrar: [x2, f5]
    resaltar: [x2]
    viaje: [{de: x, a: x2, t: "X", c: 3}]
  - texto: "Lo mismo con Y → Y'. La etiqueta `mi-rama` pasa al final."
    mostrar: [y2, f6]
    mover: {rama: [590, 100]}
    resaltar: [y2]
    viaje: [{de: y, a: y2, t: "Y", c: 3}]
  - texto: "X e Y quedan sin rama (`git reflog` aún los encuentra). Tu historia es **una línea recta**, como si hubieras empezado después de C."
    ocultar: [x, y, f3, f4]
    resaltar: [x2, y2]
  - texto: "Por eso **la regla de oro**: no hagas rebase de commits que ya compartiste, porque cambian sus hashes."
{{< /animacion >}}

---

## 2. La regla de oro

> [!CAUTION]
> **No reescribas commits que otras personas ya tienen.** Rebase, `--amend` y `reset` crean commits nuevos y abandonan los viejos. Si los viejos ya estaban en GitHub y un compañero trabajó sobre ellos, su historia y la tuya dejarán de encajar, y arreglarlo es muy pesado.

{{< ilustra id="ud07-regla-oro" alt="Tu rama, que solo tienes tú, se puede reescribir. La rama compartida, que tiene todo el equipo, no: los demás se quedarían con una historia distinta." pie="Reescribe lo que solo tienes tú; nunca lo que ya han descargado otros." >}}

En la práctica:

| Puedes reescribir | No reescribas |
|---|---|
| Commits que solo están en tu equipo | `main` y cualquier rama que use más gente |
| Tu propia rama de trabajo, aunque esté subida, si nadie más trabaja en ella (por ejemplo, la de tu PR) | Una rama compartida en la que otros hacen commits |

Si reescribes tu rama ya subida, GitHub rechazará el `push` normal porque los commits no encajan. Ahí, y solo ahí, se fuerza, **con seguro**:

```bash
git push --force-with-lease
```

`--force-with-lease` solo sobrescribe si la rama remota sigue como la viste la última vez. Si un compañero subió algo, se niega en lugar de borrarlo. `--force` a secas no comprueba nada.

---

## 3. Rebase interactivo: limpiar antes de compartir

Antes de abrir una PR, tu rama suele tener commits como estos:

```text
e4c1a07 Añade la ruta de Bèrnia
9b2f3d8 errata
5a7e1c0 wip
1d0c9f4 Añade la foto de Bèrnia
```

{{< ilustra id="ud07-squash" alt="Cuatro commits desordenados: añade ruta, corrige errata, otra errata y ahora sí. Con squash se juntan en un único commit con un buen mensaje." pie="Cuatro intentos se convierten en un commit que se entiende." >}}

Con `git rebase -i` puedes reordenarlos, unirlos, cambiar mensajes o quitar alguno:

```bash
git rebase -i HEAD~4       # o: git rebase -i main
```

Git abre el editor con una lista (¡del más **antiguo** al más nuevo, al revés que `log`!):

```text
pick 1d0c9f4 Añade la foto de Bèrnia
pick 5a7e1c0 wip
pick 9b2f3d8 errata
pick e4c1a07 Añade la ruta de Bèrnia

# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash" but keep only the previous commit's log message
# d, drop = remove commit
```

Cambias las palabras del principio, y el orden de las líneas si quieres:

```text
pick e4c1a07 Añade la ruta de Bèrnia
fixup 9b2f3d8 errata
pick 1d0c9f4 Añade la foto de Bèrnia
fixup 5a7e1c0 wip
```

Al guardar y cerrar, quedan dos commits limpios:

```text
3f8a2b6 Añade la foto de Bèrnia
c71d0e5 Añade la ruta de Bèrnia
```

| Palabra | Para qué |
|---|---|
| `pick` | Dejar el commit como está |
| `reword` | Cambiar solo el mensaje |
| `squash` | Unirlo al anterior y combinar los mensajes |
| `fixup` | Unirlo al anterior y descartar su mensaje |
| `edit` | Pararse en ese commit para cambiarlo (`--amend`) y seguir |
| `drop` | Quitar el commit |

> [!TIP]
> **Commits de arreglo automáticos.** Si sabes que un cambio corrige un commit anterior, guárdalo con `git commit --fixup=e4c1a07`. Después, `git rebase -i --autosquash main` coloca y marca solo los `fixup`.

> [!TIP]
> **Deja un salvavidas.** Antes de un rebase que te dé respeto, crea una rama con `git branch copia`. Si sale mal, tu trabajo sigue ahí con nombre propio.

---

## 4. `cherry-pick`: copiar un commit

Pere arregló en su rama un error del menú que también afecta a `main`, pero su rama aún no está lista para fusionar. Puedes copiar **solo ese commit**:

```bash
git switch main
git cherry-pick 8c3d1e9
```

```text
[main 2a6f4b0] Corrige el menú en móviles
 Date: Mon Oct 5 18:02:11 2026 +0200
 1 file changed, 2 insertions(+), 2 deletions(-)
```

Se crea un commit nuevo con los mismos cambios. Úsalo con moderación: si después se fusiona la rama de Pere, el cambio aparecerá dos veces en la historia (Git suele darse cuenta y no da conflicto). Es muy habitual para llevar un arreglo urgente a una rama de versión antigua.

---

## 5. `stash`: el cajón

Estás a mitad de un cambio, sin nada que merezca un commit, y te piden arreglar algo urgente en otra rama. Git no te deja cambiar de rama con cambios que chocan. Guárdalos en el **cajón**:

```bash
git stash push -m "Bèrnia a medias"
git switch main
# ... arreglas, commit, push ...
git switch ruta-bernia
git stash pop
```

{{< ilustra id="ud07-stash" alt="Estás a medias y hay que cambiar de rama. git stash guarda los cambios en un cajón y deja la carpeta limpia. Al volver, git stash pop los saca y sigues donde estabas." pie="El cajón guarda lo que está a medias mientras atiendes otra cosa." >}}

```text
Saved working directory and index state On ruta-bernia: Bèrnia a medias
```

| Orden | Qué hace |
|---|---|
| `git stash` / `git stash push -m "..."` | Guarda los cambios de ficheros con seguimiento y deja el directorio limpio |
| `git stash -u` | Incluye también los ficheros nuevos (sin seguimiento) |
| `git stash list` | Lista el cajón: `stash@{0}`, `stash@{1}`… |
| `git stash pop` | Recupera el último y lo quita del cajón |
| `git stash apply stash@{1}` | Recupera uno sin quitarlo |
| `git stash drop stash@{1}` | Tira uno |

> [!WARNING]
> El cajón no es un sitio para guardar trabajo días: se olvida lo que hay dentro y no se sube a GitHub. Si el trabajo va para largo, mejor un commit en tu rama (y luego, si quieres, lo unes con `fixup`).

---

## 6. `reflog`: la red de seguridad

Has hecho `git reset --hard HEAD~3` y te has dado cuenta de que esos tres commits sí servían. O borraste una rama con `-D`. ¿Perdido? Casi nunca. Git apunta en el **reflog** cada movimiento de `HEAD`:

```bash
git reflog
```

```text
c53dfb0 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
8e1f2a4 HEAD@{1}: commit: Añade la ruta de Guadalest
6b0d3c7 HEAD@{2}: commit: Añade la ruta de Bèrnia
4a9c1e2 HEAD@{3}: commit: Añade el pie de página
c53dfb0 HEAD@{4}: merge ruta-montgo: Fast-forward
```

El commit que quieres está ahí, con su hash. Para volver:

```bash
git reset --hard 8e1f2a4          # main vuelve a como estaba
# o, más prudente:
git branch rescate 8e1f2a4        # crea una rama y lo miras con calma
```

| Situación | Cómo se recupera |
|---|---|
| `reset --hard` de más | `git reflog` → `git reset --hard <hash>` |
| Rama borrada con `-D` | `git reflog` (o el hash del mensaje de borrado) → `git branch <nombre> <hash>` |
| Rebase que salió mal | `git reflog` → el hash de antes de `rebase (start)` → `git reset --hard <hash>` |
| Commits hechos en HEAD separado | `git reflog` → `git switch -c <rama> <hash>` |

> [!IMPORTANT]
> El reflog es **local** (no se sube ni se clona) y caduca: por defecto guarda 90 días las entradas normales y **30 días** las de commits que ya no están en ninguna rama (justo los que querrás rescatar). Y solo recupera lo que estuvo en un **commit**: los cambios que nunca confirmaste y borraste con `restore` o `reset --hard` no están en ningún sitio. Moraleja: haz commits a menudo.

---

## 7. Resumen

1. `rebase` reaplica tus commits sobre otra base: historia recta, pero **commits nuevos**.
2. **Regla de oro**: no reescribas commits que otros ya tienen. Para tu rama, `push --force-with-lease`, nunca `--force`.
3. `rebase -i` ordena, une (`squash`, `fixup`), renombra (`reword`) y quita (`drop`) commits antes de una PR.
4. `cherry-pick` copia un commit concreto a la rama actual.
5. `stash` guarda cambios a medias un rato; `stash pop` los devuelve.
6. `reflog` recupera commits «perdidos» durante semanas (30 días por defecto los que no están en ninguna rama).

## 8. Comprueba que lo has entendido

{{< quiz >}}
- q: "Después de `git rebase main`, ¿qué les pasa a los commits de tu rama?"
  options: ["Se quedan igual, con el mismo hash", "Se sustituyen por copias con el mismo contenido y otro hash", "Se fusionan en `main`", "Se borran"]
  answer: 1
  explain: "Al cambiar su padre, cambia su hash: son commits nuevos. Por eso no se debe hacer sobre commits compartidos."
- q: "¿En cuál de estos casos es aceptable reescribir la historia?"
  options: ["En `main`, para quitar un commit feo", "En tu rama de una PR en la que solo trabajas tú", "En la rama `develop` que usa todo el equipo", "En cualquier rama si avisas por el chat"]
  answer: 1
  explain: "Solo cuando nadie más tiene esos commits (o trabaja sobre ellos). Después, `git push --force-with-lease`."
- q: "En `git rebase -i`, ¿qué palabra une un commit al anterior descartando su mensaje?"
  options: ["`pick`", "`squash`", "`fixup`", "`drop`"]
  answer: 2
  explain: "`squash` también une, pero te deja combinar los mensajes. `fixup` se queda solo con el del commit anterior."
- q: "Te piden un arreglo urgente en `main` y tienes cambios a medias que no quieres confirmar. ¿Qué haces?"
  options: ["`git reset --hard`", "`git stash`, cambias de rama, arreglas y luego `git stash pop`", "`git push --force`", "Copias los ficheros a otra carpeta"]
  answer: 1
  explain: "El stash guarda los cambios y deja el directorio limpio para cambiar de rama."
- q: "Borraste la rama `ruta-bernia` con `-D` y no estaba fusionada. ¿Cómo la recuperas?"
  options: ["No se puede", "Buscando su último hash en `git reflog` y `git branch ruta-bernia <hash>`", "Con `git stash pop`", "Con `git revert ruta-bernia`"]
  answer: 1
  explain: "Los commits siguen en el repositorio unas semanas; solo falta una etiqueta que apunte a ellos."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Integración continua · UD05 · 2. Estrategias de fusión en la rama estable](https://lorenalresusta.github.io/Integracion-Continua/ud05-rama-estable/ud05-teoria/#2-estrategias-de-fusión-en-la-rama-estable) compara *merge*, *squash* y *rebase* cuando un equipo entero fusiona en la misma rama.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud07-reescribir/ud07-juego/): quiz, parejas y caza de errores.
