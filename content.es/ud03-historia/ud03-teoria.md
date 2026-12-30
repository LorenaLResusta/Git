---
title: "3 · Aprende"
weight: 1
bookToc: true
---

# 3 · Historia y deshacer cambios

## Lo que vas a aprender

- Leer la historia con `git log` y **filtrarla**.
- Ver qué cambió en un commit con `git show`.
- Nombrar commits con **referencias relativas** (`HEAD~1`, `main~3`).
- Ver una versión antigua sin romper nada.
- **Deshacer** en cada situación: cambios sin preparar, preparados, el último commit y un commit ya compartido.

---

## 1. Leer la historia: `git log`

```bash
git log
```

```text
commit 3c1d7e2a9b4f60e18d5c2a7f1e0b9d8c6a5f4e31 (HEAD -> main)
Author: Laia Ferrer <laia@example.com>
Date:   Tue Sep 15 11:20:41 2026 +0200

    Añade la hoja de estilos

commit 0b42cd0e...
```

`git log` muestra los commits del más nuevo al más antiguo. Pulsa `q` para salir y `espacio` para avanzar. Casi siempre querrás una forma más compacta:

| Orden | Qué muestra |
|---|---|
| `git log --oneline` | Un commit por línea: hash corto y título |
| `git log --oneline --graph --all` | Además, el dibujo de las ramas, todas |
| `git log -n 5` | Solo los 5 últimos |
| `git log --stat` | Qué ficheros cambió cada commit y cuántas líneas |
| `git log -p index.html` | Cada cambio de ese fichero, con su diff |
| `git log --author="Pere"` | Solo los de Pere |
| `git log --since="2026-09-01" --until="1 week ago"` | Por fechas |
| `git log --grep="Montgó"` | Los que tienen esa palabra en el mensaje |
| `git log -S "cavall-verd"` | Los que **añadieron o quitaron** ese texto en el código |

> [!TIP]
> **Hazte un alias.** Vas a escribir mucho la versión con dibujo:
> ```bash
> git config --global alias.lg "log --oneline --graph --all --decorate"
> git lg
> ```

### Qué cambió en un commit

```bash
git show 0b42cd0            # mensaje + diff completo
git show --stat 0b42cd0     # solo qué ficheros
git show 0b42cd0:index.html # el fichero tal como estaba en ese commit
```

---

## 2. Nombrar commits

No hace falta copiar hashes todo el rato:

| Referencia | Significa |
|---|---|
| `9070ede` | Un commit por su hash (bastan 4-7 caracteres si no hay otro igual) |
| `HEAD` | Donde estás ahora (el último commit de tu rama) |
| `HEAD~1` o `HEAD~` | El padre: uno antes |
| `HEAD~3` | Tres commits antes |
| `main~2` | Dos antes del final de `main` |
| `v1.0` | Una etiqueta (unidad 8) |

```mermaid
flowchart RL
    D["3c1d7e2<br/>HEAD"] --> C["0b42cd0<br/>HEAD~1"] --> B["9070ede<br/>HEAD~2"]
```

---

## 3. Viajar a una versión antigua

¿Cómo era la portada antes de los estilos? Tienes dos formas, según quieras **mirar un fichero** o **todo el proyecto**:

```bash
git show HEAD~1:index.html          # solo mirar un fichero antiguo
git restore --source=HEAD~1 index.html   # traer esa versión al directorio de trabajo
```

{{< ilustra id="ud03-head" alt="Normalmente HEAD apunta a la rama main y main al último commit. Al viajar a un commit antiguo, HEAD apunta directamente a ese commit y la rama se queda donde estaba. git switch main devuelve HEAD a la rama." pie="Viajar no borra nada: se mueve HEAD y main se queda en su sitio." >}}

```bash
git switch --detach HEAD~2          # todo el proyecto como estaba
```

```text
HEAD is now at 9070ede Añade el README del proyecto
```

Ahora estás en **HEAD separado** (*detached HEAD*): HEAD apunta a un commit, no a una rama. Puedes mirar, compilar o probar. Para volver:

```bash
git switch main
```

> [!WARNING]
> **Si haces commits en HEAD separado**, no pertenecen a ninguna rama y se «pierden» al volver a `main` (se pueden rescatar con el reflog de la unidad 7). Si quieres trabajar a partir de un commit antiguo, crea una rama: `git switch -c arreglo-antiguo`.

> [!NOTE]
> En tutoriales antiguos verás `git checkout` para todo esto. `checkout` hacía demasiadas cosas distintas, y desde 2019 (Git 2.23) se recomiendan `git switch` (cambiar de rama) y `git restore` (recuperar ficheros). `checkout` sigue funcionando.

---

## 4. Deshacer: elige según dónde está el cambio

```mermaid
flowchart TD
    Q{"¿Dónde está lo<br/>que quieres deshacer?"} --> W["Editado, sin preparar"]
    Q --> S["Preparado (git add)"]
    Q --> L["En el último commit,<br/>sin subir"]
    Q --> P["En un commit ya<br/>subido y compartido"]
    W --> W1["git restore fichero<br/>⚠ pierdes la edición"]
    S --> S1["git restore --staged fichero<br/>no pierdes nada"]
    L --> L1["git commit --amend<br/>git reset"]
    P --> P1["git revert commit<br/>nunca reset"]
```

### Descartar cambios de un fichero

```bash
git restore index.html
```

Deja `index.html` como en el último commit (o como en el área de preparación, si lo preparaste).

> [!CAUTION]
> `git restore <fichero>` **borra tus cambios sin confirmar** y no hay papelera: como nunca estuvieron en un commit, Git no puede recuperarlos. Antes, mira `git diff` para estar seguro.

### Sacar algo del área de preparación

```bash
git restore --staged .env
```

El fichero vuelve a estar modificado (o sin seguimiento), con tus cambios intactos. Es lo que te propone el propio `git status`.

### Corregir el último commit: `--amend`

¿Te has olvidado un fichero o el mensaje tiene una errata?

```bash
git add css/estils.css           # lo que faltaba (si falta algo)
git commit --amend -m "Añade la hoja de estilos y la enlaza"
```

`--amend` **no modifica** el commit: crea uno nuevo que lo sustituye, con otro hash. El viejo queda abandonado.

> [!WARNING]
> Usa `--amend` solo con commits que **no hayas subido** todavía. Si ya están en GitHub y otros los tienen, cambiarlos obliga a todos a arreglar su copia (unidad 7).

---

## 5. `git revert`: deshacer sin borrar la historia

Pere subió ayer un commit que rompía el menú y ya lo tiene todo el equipo. No se puede borrar, pero se puede **compensar**:

```bash
git revert 7a4e2f1
```

```text
[main 5d8c0b3] Revert "Cambia el menú a desplegable"
 1 file changed, 3 insertions(+), 12 deletions(-)
```

`revert` crea un commit **nuevo** que hace justo lo contrario del indicado. La historia queda completa y honesta: se ve el error y su arreglo.

```mermaid
gitGraph
    commit id: "portada"
    commit id: "menú desplegable" type: REVERSE
    commit id: "rutas nuevas"
    commit id: "Revert menú" type: HIGHLIGHT
```

Es la forma **segura** de deshacer en ramas compartidas como `main`.

---

## 6. `git reset`: mover la rama hacia atrás

`reset` mueve la rama actual a otro commit, como si los posteriores no se hubieran hecho. Lo que cambia es **qué pasa con los cambios** de esos commits:

| Orden | La rama | El área de preparación | Tus ficheros | Para qué |
|---|---|---|---|---|
| `git reset --soft HEAD~1` | Atrás | Con los cambios del commit | Intactos | Rehacer el commit de otra forma (unir dos commits, cambiar el mensaje) |
| `git reset HEAD~1` (`--mixed`) | Atrás | Vacía | Con los cambios | Volver a preparar los cambios por partes |
| `git reset --hard HEAD~1` | Atrás | Vacía | **Como en el commit de destino** | Tirar los commits **y su trabajo** |

```mermaid
flowchart LR
    subgraph antes ["Antes"]
      A1["A"] --- B1["B"] --- C1["C ← main, HEAD"]
    end
    subgraph despues ["Después de git reset HEAD~1"]
      A2["A"] --- B2["B ← main, HEAD"]
      C2["C (abandonado)"]
    end
    antes --> despues
```

> [!CAUTION]
> **`git reset --hard` borra el trabajo sin confirmar sin preguntar.** Los commits abandonados todavía se pueden rescatar unos días con `git reflog` (unidad 7), pero los cambios que no estaban en ningún commit se pierden para siempre. Y como `--amend`, no uses `reset` sobre commits que ya has compartido: usa `revert`.

{{< animacion titulo="revert frente a reset" alto="210" >}}
nodos:
  - {id: a, x: 90, y: 110, t: "A", forma: circulo, c: 1}
  - {id: b, x: 230, y: 110, t: "B", forma: circulo, c: 1}
  - {id: c, x: 370, y: 110, t: "C", sub: "error", forma: circulo, r: 24, c: 6}
  - {id: d, x: 510, y: 110, t: "D", sub: "revierte C", forma: circulo, r: 26, c: 2}
  - {id: main, x: 370, y: 45, t: "main", forma: etiqueta, c: 2}
flechas:
  - {id: f1, de: b, a: a}
  - {id: f2, de: c, a: b}
  - {id: f3, de: d, a: c}
pasos:
  - texto: "El commit **C** ha metido un error y ya está en `main`."
    mostrar: [a, b, c, f1, f2, main]
    resaltar: [c]
  - texto: "`git revert C` crea un commit nuevo, **D**, que hace lo contrario de C. La historia no se toca: es seguro aunque ya hayas hecho `push`."
    mostrar: [d, f3]
    mover: {main: [510, 45]}
    resaltar: [d]
  - texto: "Volvamos atrás. `git reset --hard B` hace otra cosa: **mueve la rama** a B. C se queda sin rama, como si nunca hubiera existido."
    ocultar: [d, f3]
    mover: {main: [230, 45]}
    cambiar: {c: {sub: "sin rama"}}
    resaltar: [main, c]
  - texto: "Regla práctica: **revert** para lo que ya compartiste; **reset** solo para commits que todavía están únicamente en tu ordenador."
{{< /animacion >}}

> [!TIP]
> **Dos preguntas para elegir.** ¿Está en un commit? ¿Lo tiene alguien más? Si no está en un commit, `restore`. Si lo está y solo lo tienes tú, `reset`. Si ya lo tienen los demás, `revert`.

---

## 7. Recuperar un fichero borrado

```bash
rm rutes/montgo.html            # borrado sin querer (no confirmado)
git restore rutes/montgo.html   # vuelve

git log --oneline -- rutes/serra-gelada.html   # ¿en qué commit desapareció?
git restore --source=4e1a9c0~1 rutes/serra-gelada.html   # la versión anterior al borrado
```

Mientras un fichero haya estado en algún commit, Git lo puede traer de vuelta.

---

## 8. Resumen

1. `git log --oneline --graph --all` y sus filtros (`--author`, `-S`, `--grep`) son tu buscador de la historia.
2. `HEAD~n` nombra commits sin copiar hashes; `git show` enseña qué cambió.
3. `git switch --detach` para mirar el pasado; `git switch -c` para trabajar desde él.
4. Sin confirmar: `restore` (⚠ pierdes) y `restore --staged` (no pierdes).
5. Último commit sin subir: `--amend` o `reset`. Commit compartido: **siempre `revert`**.
6. `reset --hard` es la orden más peligrosa del curso: úsala sabiendo lo que haces.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué orden te dice en qué commit se añadió la palabra `cavall-verd` al código?"
  options: ["`git log --grep=cavall-verd`", "`git log -S cavall-verd`", "`git show cavall-verd`", "`git diff cavall-verd`"]
  answer: 1
  explain: "`-S` busca en los cambios del código. `--grep` busca en los mensajes de commit."
- q: "Un commit con un error ya está en GitHub y tus compañeros lo tienen. ¿Cómo lo deshaces?"
  options: ["`git reset --hard HEAD~1` y `git push`", "`git revert <commit>` y `git push`", "`git commit --amend`", "Borrando el repositorio y creándolo de nuevo"]
  answer: 1
  explain: "`revert` añade un commit que compensa el error sin reescribir la historia que otros ya tienen."
- q: "Has preparado `.env` por error. ¿Cómo lo sacas de la caja sin perder su contenido?"
  options: ["`git restore .env`", "`git rm .env`", "`git restore --staged .env`", "`git reset --hard`"]
  answer: 2
  explain: "`--staged` solo lo saca del área de preparación. `git rm` lo borraría del disco y `restore` sin opción descartaría tus cambios."
- q: "¿Qué hace `git reset --soft HEAD~1`?"
  options: ["Borra el último commit y sus cambios", "Deshace el último commit y deja sus cambios preparados", "Crea un commit que deshace el último", "Cambia de rama"]
  answer: 1
  explain: "La rama vuelve un commit atrás, pero sus cambios quedan en el área de preparación listos para un nuevo commit."
- q: "Estás en *detached HEAD* y haces dos commits. Después haces `git switch main`. ¿Qué pasa con esos commits?"
  options: ["Se fusionan en `main`", "Se borran al instante", "No pertenecen a ninguna rama; solo se pueden rescatar con el reflog o creando una rama con su hash", "Se suben a GitHub"]
  answer: 2
  explain: "Ninguna rama apunta a ellos. Existen un tiempo, y `git reflog` te da su hash para crear una rama: `git switch -c rescate <hash>`."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Integración continua · UD01 · 6. Copias de seguridad y recuperación](https://lorenalresusta.github.io/Integracion-Continua/ud01-repositorios/ud01-teoria/#6-copias-de-seguridad-y-recuperación) aplica estas ideas a la recuperación de repositorios de todo un equipo.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-historia/ud03-juego/): quiz, parejas y caza de errores.
