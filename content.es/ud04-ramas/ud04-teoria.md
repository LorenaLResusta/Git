---
title: "4 · Aprende"
weight: 1
bookToc: true
---

# 4 · Ramas y fusiones

## Lo que vas a aprender

- Qué es una **rama** de verdad (spoiler: un fichero de 41 bytes).
- Crear ramas, cambiar entre ellas y ver dónde estás.
- Las dos formas de **fusionar**: rápida y de tres vías.
- **Resolver conflictos** sin miedo.
- Cuándo borrar una rama y cómo ponerles nombre.

---

## 1. Para qué sirven las ramas

Estás añadiendo la ruta del Montgó, que te llevará una semana. A mitad, Laia te avisa: hay una errata grave en la portada y hay que arreglarla **ya**. Sin ramas, tendrías que publicar tu ruta a medias o deshacer tu trabajo. Con ramas:

```mermaid
gitGraph
    commit id: "portada"
    branch ruta-montgo
    commit id: "Montgó: texto"
    commit id: "Montgó: mapa"
    checkout main
    commit id: "corrige errata" type: HIGHLIGHT
    checkout ruta-montgo
    commit id: "Montgó: fotos"
    checkout main
    merge ruta-montgo
```

Cada línea de trabajo vive en su rama. `main` siempre tiene la versión buena, y lo nuevo entra cuando está terminado.

---

## 2. Qué es una rama por dentro

Una rama es **una etiqueta con el hash de un commit**. Nada más:

```bash
cat .git/refs/heads/main
```

```text
3c1d7e2a9b4f60e18d5c2a7f1e0b9d8c6a5f4e31
```

Cuando haces un commit, la rama en la que estás **avanza sola** al commit nuevo. Y `HEAD` dice en qué rama estás:

```bash
cat .git/HEAD
```

```text
ref: refs/heads/main
```

```mermaid
flowchart RL
    C3["3c1d7e2"] --> C2["0b42cd0"] --> C1["9070ede"]
    M(["main"]) -.-> C3
    H(["HEAD"]) -.-> M
```

Por eso crear una rama en Git es **instantáneo** y no ocupa espacio: no copia ningún fichero, solo crea una etiqueta nueva.

---

## 3. Crear y cambiar de rama

| Orden | Qué hace |
|---|---|
| `git branch` | Lista las ramas; la actual lleva `*` |
| `git branch ruta-montgo` | Crea la rama donde estás, pero **no** cambia a ella |
| `git switch ruta-montgo` | Cambia a esa rama |
| `git switch -c ruta-montgo` | Crea y cambia, todo en uno (lo más habitual) |
| `git switch -` | Vuelve a la rama anterior |
| `git branch -v` | Cada rama con su último commit |

> [!TIP]
> **Pruébalo.**

```bash
git switch -c ruta-montgo
echo "<h2>Montgó</h2><p>753 m · 3 h · dificultad media</p>" > montgo.html
git add montgo.html
git commit -m "Añade la ruta del Montgó"
git switch main
ls
```

```text
Switched to a new branch 'ruta-montgo'
[ruta-montgo c53dfb0] Añade la ruta del Montgó
 1 file changed, 1 insertion(+)
 create mode 100644 montgo.html
Switched to branch 'main'
README.md  css  index.html
```

¡`montgo.html` ha desaparecido! No te asustes: está en su rama. Al cambiar de rama, Git deja los ficheros como están en el último commit de esa rama. `git switch ruta-montgo` y vuelve a aparecer.

> [!WARNING]
> **Cambiar de rama con cambios sin guardar.** Si tienes ficheros modificados que chocan con la otra rama, Git no te deja cambiar (`Your local changes ... would be overwritten`). Haz commit, o guárdalos un momento con `git stash` (unidad 7). Si no chocan, los cambios «viajan» contigo a la otra rama, lo que a veces sorprende.

---

## 4. Fusión rápida (*fast-forward*)

Si `main` no ha cambiado desde que creaste la rama, fusionar es solo **mover la etiqueta** hacia delante:

```bash
git switch main
git merge ruta-montgo
```

```text
Updating 3c1d7e2..c53dfb0
Fast-forward
 montgo.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 montgo.html
```

```mermaid
flowchart LR
    subgraph antes ["Antes"]
      A1["3c1d7e2 ← main"] --- B1["c53dfb0 ← ruta-montgo"]
    end
    subgraph despues ["Después"]
      A2["3c1d7e2"] --- B2["c53dfb0 ← main, ruta-montgo"]
    end
    antes --> despues
```

{{< animacion titulo="Fusión rápida: Git solo mueve la etiqueta" alto="225" >}}
nodos:
  - {id: c1, x: 90, y: 120, t: "3c1d", forma: circulo, c: 1}
  - {id: c2, x: 250, y: 120, t: "8a02", forma: circulo, c: 1}
  - {id: c3, x: 410, y: 120, t: "c53d", forma: circulo, c: 3}
  - {id: main, x: 250, y: 45, t: "main", forma: etiqueta, c: 2}
  - {id: rama, x: 410, y: 180, t: "ruta-montgo", forma: etiqueta, c: 3}
  - {id: head, x: 250, y: 14, t: "HEAD", forma: texto, w: 60, h: 20}
flechas:
  - {id: f1, de: c2, a: c1}
  - {id: f2, de: c3, a: c2}
pasos:
  - texto: "Partimos de `main` con dos commits. Cada commit apunta a su padre (las flechas van hacia atrás)."
    mostrar: [c1, c2, f1, main, head]
  - texto: "Creamos `ruta-montgo` y hacemos un commit en ella. `main` no se ha movido."
    mostrar: [c3, f2, rama]
    mover: {head: [410, 210]}
    resaltar: [c3, rama]
  - texto: "`git switch main`: `HEAD` vuelve a `main`. Como `main` no ha avanzado, la historia sigue siendo una línea."
    mover: {head: [250, 14]}
    resaltar: [main]
  - texto: "`git merge ruta-montgo`: Git solo **mueve la etiqueta** `main` hasta el último commit. No se crea ningún commit nuevo (*fast-forward*)."
    mover: {main: [410, 45], head: [410, 14]}
    resaltar: [main, c3]
{{< /animacion >}}

No se crea ningún commit nuevo. La historia sigue siendo una línea recta.

> [!IMPORTANT]
> **Se fusiona *en* la rama actual.** `git merge X` trae X a la rama donde estás. Para meter tu rama en `main`, primero `git switch main` y luego `git merge tu-rama`. Es el error más típico al empezar.

> [!TIP]
> **Di la frase en voz alta antes de fusionar:** «estoy en… y traigo…». Si no te sale la primera parte, ejecuta `git status`.

---

## 5. Fusión de tres vías

Si mientras trabajabas en tu rama **alguien añadió commits a `main`**, ya no basta con mover la etiqueta. Git compara tres versiones: el **antepasado común** y el final de cada rama, junta los cambios y crea un **commit de fusión** con dos padres.

```bash
git merge ruta-cavall-verd
```

```text
Merge made by the 'ort' strategy.
 cavall-verd.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 cavall-verd.html
```

```mermaid
gitGraph
    commit id: "portada"
    branch ruta-cavall-verd
    commit id: "Cavall Verd"
    checkout main
    commit id: "corrige errata"
    merge ruta-cavall-verd id: "Merge branch 'ruta-cavall-verd'"
```

Git abre el editor con el mensaje `Merge branch 'ruta-cavall-verd'`: puedes dejarlo tal cual.

| | Rápida | Tres vías |
|---|---|---|
| Cuándo | `main` no ha avanzado | Las dos ramas tienen commits nuevos |
| Commit nuevo | No | Sí, con dos padres |
| Historia | Línea recta | Se ve la rama y su fusión |

> [!NOTE]
> Algunos equipos prefieren ver **siempre** el commit de fusión, para saber qué commits formaban parte de cada tarea. Para eso: `git merge --no-ff rama`. Otros prefieren una línea recta y usan *rebase* (unidad 7). Es una decisión del equipo.

{{< animacion titulo="Fusión de tres vías" alto="220" >}}
nodos:
  - {id: p, x: 90, y: 110, t: "portada", forma: circulo, r: 30, c: 1}
  - {id: e, x: 320, y: 55, t: "errata", forma: circulo, r: 30, c: 1}
  - {id: v, x: 320, y: 170, t: "Cavall", forma: circulo, r: 30, c: 3}
  - {id: m, x: 540, y: 110, t: "merge", forma: circulo, r: 30, c: 2}
  - {id: main, x: 320, y: 12, t: "main", forma: etiqueta, c: 2}
  - {id: rama, x: 450, y: 205, t: "ruta-cavall-verd", forma: etiqueta, c: 3}
flechas:
  - {id: f1, de: v, a: p}
  - {id: f2, de: e, a: p}
  - {id: f3, de: m, a: e}
  - {id: f4, de: m, a: v}
pasos:
  - texto: "Desde `portada` creas `ruta-cavall-verd` y haces un commit en ella."
    mostrar: [p, v, f1, rama, main]
    mover: {main: [90, 55]}
  - texto: "Mientras tanto, alguien corrige una errata en `main`. Ahora **las dos ramas han avanzado**: ya no basta con mover la etiqueta."
    mostrar: [e, f2]
    mover: {main: [320, 12]}
    resaltar: [e]
  - texto: "`git merge ruta-cavall-verd` compara **tres versiones**: el antepasado común (`portada`) y el final de cada rama."
    resaltar: [p, e, v]
  - texto: "Git junta los cambios en un **commit de fusión con dos padres**, y `main` avanza hasta él."
    mostrar: [m, f3, f4]
    mover: {main: [540, 55]}
    resaltar: [m]
{{< /animacion >}}

---

## 6. Conflictos

Git junta los cambios solo cuando tocan **ficheros distintos** o **líneas distintas** del mismo fichero. Si las dos ramas cambiaron **las mismas líneas**, no puede adivinar cuál es la buena y te lo pregunta:

```bash
git merge ruta-montgo
```

{{< ilustra id="ud04-conflicto" alt="Dos ramas cambian la misma línea: una pone altura 753 metros y otra 752. Git no sabe cuál es la buena y deja las dos entre marcas para que decida una persona." pie="Git junta solo los cambios que no se pisan. Si tocan la misma línea, decides tú." >}}

```text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

No ha pasado nada malo: la fusión está **a medias**, esperándote.

```bash
git status
```

```text
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   index.html
```

### Leer las marcas

Git ha escrito las dos versiones dentro del fichero:

```text
<<<<<<< HEAD
<h1>Rutes de la Marina Alta</h1>
=======
<h1>Rutes de la Marina</h1>
<p>Montgó</p>
>>>>>>> ruta-montgo
```

| Marca | Significado |
|---|---|
| `<<<<<<< HEAD` | Empieza **tu** versión (la de la rama donde estás) |
| `=======` | Separador |
| `>>>>>>> ruta-montgo` | Termina la versión de la **otra** rama |

### Resolver en cuatro pasos

1. **Edita** el fichero y déjalo como debe quedar: una versión, la otra o una mezcla. **Borra las tres marcas.**

   ```html
   <h1>Rutes de la Marina Alta</h1>
   <p>Montgó</p>
   ```

2. **Comprueba** que no quedan marcas: `grep -n "<<<<<<<\|>>>>>>>" index.html` no debe mostrar nada.
3. **Marca como resuelto**: `git add index.html`.
4. **Termina la fusión**: `git commit` (el mensaje ya viene escrito).

> [!TIP]
> **Si te agobias, sal.** `git merge --abort` deja todo como estaba antes de la fusión. Respira, habla con tu compañero sobre qué versión es la buena, y vuelve a intentarlo.

> [!WARNING]
> **No hagas `git add` con las marcas dentro.** Git no comprueba el contenido: si añades el fichero con `<<<<<<<`, el commit se guarda así y la web se verá rota. Por eso el paso 2.

### Herramientas que ayudan

- **VS Code** muestra los conflictos con botones: *Accept Current Change*, *Accept Incoming Change*, *Accept Both Changes*.
- `git mergetool` abre la herramienta que tengas configurada (meld, vimdiff, kdiff3).
- `git diff` durante un conflicto muestra solo las partes en conflicto.
- `git config --global merge.conflictStyle zdiff3` añade a las marcas la versión del **antepasado común**, que ayuda mucho a entender qué cambió cada uno.

### Cómo tener menos conflictos

- Ramas **cortas**: cuanto más dura una rama, más se aleja de `main`.
- Trae `main` a tu rama a menudo (`git merge main` estando en tu rama).
- **Hablad**: si dos personas van a tocar el mismo fichero, mejor saberlo antes.
- No reformatees ficheros enteros (cambiar tabuladores por espacios en 500 líneas) en la misma rama que un cambio de contenido.

---

## 7. Borrar ramas

Una rama fusionada ya ha cumplido: todos sus commits están en `main`. Bórrala para no acumular etiquetas viejas:

```bash
git branch --merged        # ramas ya fusionadas en la actual
git branch -d ruta-montgo  # borra si está fusionada
```

```text
Deleted branch ruta-montgo (was c53dfb0).
```

Si no está fusionada, `-d` se niega (`error: the branch 'x' is not fully merged`). Con `-D` la borras igualmente, y sus commits quedan sin rama.

> [!CAUTION]
> `git branch -D` borra una rama **con trabajo que no está en ningún otro sitio**. Si te equivocas, el hash aparece en el mensaje (`was c53dfb0`) y en `git reflog`: `git branch ruta-montgo c53dfb0` la recupera.

---

## 8. Nombres de ramas

Los equipos suelen usar un prefijo con el tipo de cambio y, si hay, el número de la incidencia:

| Prefijo | Para | Ejemplo |
|---|---|---|
| `feature/` o `feat/` | Algo nuevo | `feature/ruta-montgo` |
| `fix/` | Un arreglo | `fix/12-enlace-cavall-verd` |
| `docs/` | Documentación | `docs/readme-instalacion` |
| `hotfix/` | Arreglo urgente en producción | `hotfix/portada-en-blanco` |

En minúsculas, con guiones, sin espacios ni tildes. El nombre debe decir **qué** se hace, no quién (`rama-laia` no ayuda a nadie).

---

## 9. Resumen

1. Una rama es una etiqueta que apunta a un commit y avanza con cada commit; `HEAD` dice en cuál estás.
2. `git switch -c` crea una rama y cambia a ella; los ficheros cambian según la rama.
3. Se fusiona **en la rama actual**: rápida si `main` no ha avanzado; de tres vías (con commit de fusión) si sí.
4. Un conflicto es una pregunta, no un error: edita, quita las marcas, `git add` y `git commit`. O `git merge --abort`.
5. Borra las ramas fusionadas con `-d`; cuidado con `-D`.

## 10. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué hace `git branch nueva`?"
  options: ["Crea la rama y cambia a ella", "Crea la rama, pero sigues en la actual", "Copia todos los ficheros a una carpeta nueva", "Sube la rama a GitHub"]
  answer: 1
  explain: "Solo crea la etiqueta. Para crear y cambiar a la vez: `git switch -c nueva`."
- q: "Estás en `ruta-montgo` y escribes `git merge main`. ¿Qué pasa?"
  options: ["Tu rama entra en `main`", "Los cambios de `main` entran en `ruta-montgo`", "Se borran las dos ramas", "Error: no se puede fusionar `main`"]
  answer: 1
  explain: "Se fusiona en la rama actual. Es útil para poner tu rama al día con lo último de `main`."
- q: "¿Cuándo hace Git una fusión rápida (*fast-forward*)?"
  options: ["Cuando la rama es pequeña", "Cuando la rama de destino no tiene commits nuevos desde que se creó la otra", "Cuando no hay conflictos", "Siempre que se usa `-f`"]
  answer: 1
  explain: "Si `main` no ha avanzado, basta con mover su etiqueta hasta el final de la otra rama."
- q: "En un conflicto, ¿qué hay entre `<<<<<<< HEAD` y `=======`?"
  options: ["La versión de la otra rama", "La versión de la rama donde estás", "La versión del antepasado común", "Las líneas que Git ya ha fusionado"]
  answer: 1
  explain: "`HEAD` es tu rama actual. Debajo del separador está la versión de la rama que traes."
- q: "Has resuelto el conflicto editando el fichero. ¿Qué te falta?"
  options: ["Nada", "`git add` del fichero y `git commit`", "`git merge --continue-all`", "`git push --force`"]
  answer: 1
  explain: "`git add` marca el conflicto como resuelto y `git commit` crea el commit de fusión."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Integración continua · UD01 · 2. Fusionar, rebasar y resolver conflictos](https://lorenalresusta.github.io/Integracion-Continua/ud01-repositorios/ud01-teoria/#2-fusionar-rebasar-y-resolver-conflictos) lleva las fusiones a un equipo con ramas estables y pipelines.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-ramas/ud04-juego/): quiz, parejas y caza de errores.
