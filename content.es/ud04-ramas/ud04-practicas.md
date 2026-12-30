---
title: "4 · Practica"
weight: 2
bookToc: true
---

# 4 · Practica

Trabaja en tu repositorio `rutes`. Antes de cada ejercicio, comprueba que estás en `main` y que `git status` está limpio.

---

## Ejercicio 4.1 · Una rama por ruta

{{< practica num="4.1" tipo="Guiada" duracion="25 min" nivel="1" ra="Entornos de desarrollo" entorno="Git · repositorio rutes" entrega="no" >}}

1. Crea la rama `ruta-montgo`, añade `rutes/montgo.html` con un título y dos datos, y haz commit.
2. Vuelve a `main` y comprueba que el fichero no está.
3. Fusiona la rama en `main`. ¿Qué tipo de fusión ha sido?
4. Borra la rama.

{{% details "Solución" %}}
```bash
git switch -c ruta-montgo
mkdir -p rutes && echo "<h2>Montgó</h2><p>753 m · 3 h</p>" > rutes/montgo.html
git add rutes/montgo.html && git commit -m "Añade la ruta del Montgó"
git switch main && ls rutes 2>/dev/null || echo "no existe rutes/"
git merge ruta-montgo
git branch -d ruta-montgo
```

```text
Updating 3c1d7e2..c53dfb0
Fast-forward
```

Fusión rápida: `main` no tenía commits nuevos, así que Git solo movió la etiqueta.
{{% /details %}}

---

## Ejercicio 4.2 · Fusión de tres vías

{{< practica num="4.2" tipo="Guiada" duracion="25 min" nivel="1" ra="Entornos de desarrollo" entorno="Git" entrega="no" >}}

1. Crea la rama `ruta-cavall-verd` y añade en ella `rutes/cavall-verd.html`.
2. Vuelve a `main` y, **en otro fichero** (por ejemplo `css/estils.css`), cambia el color de fondo. Haz commit.
3. Fusiona `ruta-cavall-verd` en `main` y mira el dibujo con `git log --oneline --graph`.

{{< ilustra id="ud04-p-tres-vias" alt="Forma de la historia que se busca: main y la rama avanzan por separado desde un commit común y se juntan en un commit de fusión con dos padres." pie="La forma que debe tener tu historia al terminar. Compárala con git log --graph." >}}

{{% details "Solución" %}}
```bash
git switch -c ruta-cavall-verd
echo "<h2>Cavall Verd</h2><p>Vall de Laguar · 4 h</p>" > rutes/cavall-verd.html
git add . && git commit -m "Añade la ruta del Cavall Verd"
git switch main
echo "body { background: #f5f0e6; }" >> css/estils.css
git commit -am "Cambia el fondo a color arena"
git merge ruta-cavall-verd -m "Fusiona la ruta del Cavall Verd"
git log --oneline --graph -n 5
```

```text
*   8f2a1c4 (HEAD -> main) Fusiona la ruta del Cavall Verd
|\
| * 5b7d0e9 (ruta-cavall-verd) Añade la ruta del Cavall Verd
* | 2e6c3f1 Cambia el fondo a color arena
|/
* c53dfb0 Añade la ruta del Montgó
```

No hubo conflicto porque cada rama tocó un fichero distinto.
{{% /details %}}

---

## Ejercicio 4.3 · Tu primer conflicto

{{< practica num="4.3" tipo="Guiada" duracion="30 min" nivel="2" ra="Entornos de desarrollo, Integración continua" entorno="Git" entrega="no" >}}

1. Crea la rama `titulo-valencia` y cambia el `<h1>` de `index.html` por `Rutes de la Marina Alta`. Haz commit.
2. Vuelve a `main` y cambia **el mismo `<h1>`** por `Rutas de la Marina` (en castellano). Haz commit.
3. Fusiona `titulo-valencia` en `main`. Resuelve el conflicto dejando el título `Rutes de la Marina Alta · Rutas de la Marina Alta`.
4. Comprueba que no quedan marcas y termina la fusión.

{{% details "Solución" %}}
```bash
git switch -c titulo-valencia
sed -i 's|<h1>.*</h1>|<h1>Rutes de la Marina Alta</h1>|' index.html
git commit -am "Pone el título en valenciano"
git switch main
sed -i 's|<h1>.*</h1>|<h1>Rutas de la Marina</h1>|' index.html
git commit -am "Pone el título en castellano"
git merge titulo-valencia
```

```text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

Edita `index.html`: quita las tres marcas y deja solo `<h1>Rutes de la Marina Alta · Rutas de la Marina Alta</h1>`.

```bash
grep -n "<<<<<<<\|=======\|>>>>>>>" index.html    # no debe salir nada
git add index.html
git commit --no-edit
git log --oneline --graph -n 4
```
{{% /details %}}

---

## Ejercicio 4.4 · Abortar y repetir

{{< practica num="4.4" tipo="Autónoma" duracion="20 min" nivel="2" ra="Todas" entorno="Git" entrega="no" >}}

Provoca un conflicto parecido al anterior con el `<footer>` de la portada. Cuando aparezca, **aborta** la fusión y comprueba que todo ha vuelto a como estaba. Después, repítela y resuélvela quedándote **entera con la versión de la otra rama** sin editar el fichero a mano (busca en la ayuda de `git checkout` o `git restore` la opción `--theirs`).

{{% details "Solución" %}}
```bash
git merge pie-nuevo          # conflicto
git merge --abort
git status                   # limpio, como antes
git merge pie-nuevo          # conflicto otra vez
git restore --theirs index.html     # o: git checkout --theirs index.html
git add index.html
git commit --no-edit
```

`--ours` se queda con la versión de tu rama actual y `--theirs` con la de la rama que traes. Úsalos cuando sabes que una de las dos es la buena entera.
{{% /details %}}

---

## Ejercicio 4.5 · Conflicto en varios ficheros

{{< practica num="4.5" tipo="Autónoma" duracion="30 min" nivel="3" ra="Integración continua" entorno="Git" entrega="no" >}}

Laia y tú habéis trabajado a la vez en la ruta del Montgó. Prepara la situación con este script y resuelve la fusión: en `montgo.html` deben quedar los datos **correctos** (753 m y 3 h 30 min), en `estils.css` los **dos** estilos, y `README.md` no tiene conflicto.

```bash
git switch main
echo "<p>753 m · 3 h</p>" > rutes/montgo.html; echo "h2 { color: teal; }" > css/rutes.css
git add . && git commit -qm "Prepara la práctica 4.5"
git switch -c laia-montgo
echo "<p>753 m · 3 h 30 min</p>" > rutes/montgo.html; echo "h2 { color: teal; font-size: 2rem; }" > css/rutes.css
echo "Ruta revisada por Laia." >> README.md; git commit -qam "Revisa el Montgó"
git switch main
echo "<p>735 m · 3 h 30 min</p>" > rutes/montgo.html; echo "h2 { color: teal; } p { line-height: 1.6; }" > css/rutes.css
git commit -qam "Actualiza el Montgó"
git merge laia-montgo
```

{{% details "Solución" %}}
```bash
git status -s
```

```text
M  README.md
UU css/rutes.css
UU rutes/montgo.html
```

`UU` significa que los dos lados lo modificaron (*unmerged*). `README.md` ya está fusionado y preparado. Deja así los dos ficheros, sin marcas:

```text
<p>753 m · 3 h 30 min</p>
```

```css
h2 { color: teal; font-size: 2rem; } p { line-height: 1.6; }
```

```bash
git add rutes/montgo.html css/rutes.css
git commit --no-edit
```

La versión de `main` tenía la altura mal (735): en un conflicto no gana «la mía» ni «la tuya», sino **la correcta**, aunque haya que mezclar.
{{% /details %}}

---

## Reto 4.6 · Ramas que duran demasiado

{{< practica num="4.6" tipo="Reto" duracion="30 min" nivel="3" ra="Integración continua, Metodología DevOps" entorno="Git" entrega="no" >}}

Crea una rama `rediseño` y haz en ella tres commits a lo largo del ejercicio. Mientras tanto, en `main` haz otros tres commits (simulando que el equipo sigue trabajando). Mantén la rama al día **trayendo `main` a ella** después de cada commit de `main`, de forma que la fusión final en `main` sea **rápida**. Explica por qué lo es.

{{% details "Solución" %}}
```bash
git switch -c rediseño
# ... commit en rediseño
git switch main      # ... commit en main
git switch rediseño && git merge main     # al día
# repite tres veces
git switch main
git merge rediseño
```

```text
Updating 1a2b3c4..9f8e7d6
Fast-forward
```

Después del último `git merge main` en `rediseño`, la rama contiene **todos** los commits de `main`. Así que `main` no tiene nada que `rediseño` no tenga y basta con mover su etiqueta. Traer `main` a menudo hace que los conflictos aparezcan pronto y pequeños, en tu rama, en lugar de todos juntos al final.
{{% /details %}}
