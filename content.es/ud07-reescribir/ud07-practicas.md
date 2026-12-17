---
title: "7 · Practica"
weight: 2
bookToc: true
---

# 7 · Practica

Estas prácticas se hacen en un repositorio de pruebas, para que puedas romper sin miedo. Créalo así:

```bash
cd ~ && rm -rf reescribir && mkdir reescribir && cd reescribir && git init -q
for r in portada montgo ifac; do echo "$r" > $r.html; git add .; git commit -qm "Añade $r"; done
git switch -qc ruta-bernia
echo "Bèrnia" > bernia.html; git add .; git commit -qm "Añade la ruta de Bèrnia"
echo "1129 m" >> bernia.html; git commit -qam "wip"
echo "4 h 30 min" >> bernia.html; git commit -qam "errata"
echo "foto.jpg" > bernia-foto.txt; git add .; git commit -qm "Añade la foto de Bèrnia"
git switch -q main
echo "Guadalest" > guadalest.html; git add .; git commit -qm "Añade la ruta de Guadalest"
echo "<footer>CC BY-SA</footer>" >> portada.html; git commit -qam "Añade la licencia"
git log --oneline --graph --all
```

---

## Ejercicio 7.1 · Al día con rebase

{{< practica num="7.1" tipo="Guiada" duracion="20 min" nivel="2" ra="Integración continua" entorno="Git · repositorio reescribir" entrega="no" >}}

1. Mira el dibujo de la historia: `ruta-bernia` y `main` se han separado.
2. Pon `ruta-bernia` al día con **rebase** sobre `main`.
3. Compara el hash de «Añade la ruta de Bèrnia» antes y después. ¿Por qué ha cambiado?
4. Fusiona la rama en `main`. ¿Qué tipo de fusión es?

{{% details "Solución" %}}
```bash
git log --oneline -1 ruta-bernia~3       # hash antes
git switch ruta-bernia
git rebase main
git log --oneline -1 ruta-bernia~3       # hash después: distinto
git log --oneline --graph --all
git switch main && git merge ruta-bernia
```

```text
Updating 5e2d9a1..b3c7f40
Fast-forward
```

El commit tiene otro padre (el último de `main`), así que tiene otro hash. Como la rama ya contiene todo `main`, la fusión es **rápida**: historia en línea recta. Deshaz la fusión para el siguiente ejercicio: `git reset --hard HEAD@{1}`.
{{% /details %}}

---

## Ejercicio 7.2 · Limpiar antes de la PR

{{< practica num="7.2" tipo="Guiada" duracion="25 min" nivel="2" ra="Integración continua" entorno="Git" entrega="no" >}}

Deja la rama `ruta-bernia` con solo **dos** commits: «Añade la ruta de Bèrnia» (con la altura y el tiempo dentro) y «Añade la foto de Bèrnia». Los commits «wip» y «errata» deben desaparecer, pero **no sus cambios**.

{{% details "Solución" %}}
```bash
git switch ruta-bernia
git rebase -i main
```

En el editor:

```text
pick 3a1f0c2 Añade la ruta de Bèrnia
fixup 7e4b2d9 wip
fixup c0d8e15 errata
pick 9f6a3b7 Añade la foto de Bèrnia
```

```bash
git log --oneline main..ruta-bernia
cat bernia.html
```

```text
4d2c8e0 (HEAD -> ruta-bernia) Añade la foto de Bèrnia
8b1e7a3 Añade la ruta de Bèrnia
Bèrnia
1129 m
4 h 30 min
```
{{% /details %}}

---

## Ejercicio 7.3 · Un conflicto en pleno rebase

{{< practica num="7.3" tipo="Guiada" duracion="25 min" nivel="3" ra="Integración continua" entorno="Git" entrega="no" >}}

1. En `main`, cambia la primera línea de `portada.html` por `Rutes de la Marina` y haz commit.
2. En `ruta-bernia`, cambia la misma línea por `Rutes · Bèrnia` y haz commit.
3. Haz rebase de `ruta-bernia` sobre `main`, resuelve el conflicto y termina el rebase.
4. Repite el paso 3 desde el principio (usa el reflog para volver) y esta vez **aborta**.

{{% details "Solución" %}}
```bash
git switch main && sed -i '1s/.*/Rutes de la Marina/' portada.html && git commit -qam "Título de la portada"
git switch ruta-bernia && sed -i '1s/.*/Rutes · Bèrnia/' portada.html && git commit -qam "Bèrnia en la portada"
git rebase main
```

```text
CONFLICT (content): Merge conflict in portada.html
error: could not apply 1e5b7c9... Bèrnia en la portada
```

```bash
nano portada.html              # deja una línea, quita marcas
git add portada.html
git rebase --continue          # abre el editor con el mensaje: guarda y cierra
git reflog | head -12          # busca la línea anterior a "rebase (start)"
git reset --hard HEAD@{N}      # N = el número de esa línea
git rebase main                # conflicto otra vez
git rebase --abort
```
{{% /details %}}

---

## Ejercicio 7.4 · Cherry-pick de un arreglo

{{< practica num="7.4" tipo="Autónoma" duracion="20 min" nivel="2" ra="Integración continua" entorno="Git" entrega="no" >}}

En `ruta-bernia`, corrige una errata en `montgo.html` (que existe en las dos ramas) con un commit propio. Lleva **solo ese commit** a `main`, sin fusionar el resto de la rama. Comprueba con `git log --oneline` en las dos ramas que el arreglo está en ambas con distinto hash.

{{% details "Solución" %}}
```bash
git switch ruta-bernia
echo "Montgó · 753 m" > montgo.html && git commit -qam "Corrige los datos del Montgó"
hash=$(git rev-parse HEAD)
git switch main
git cherry-pick $hash
git log --oneline -1 main
git log --oneline -1 ruta-bernia
```

Mismo mensaje y mismos cambios, distinto hash (distinto padre y fecha de commit). Con `git cherry-pick -x` el mensaje incluye la línea `(cherry picked from commit …)`, útil para saber de dónde vino.
{{% /details %}}

---

## Ejercicio 7.5 · El cajón

{{< practica num="7.5" tipo="Guiada" duracion="20 min" nivel="1" ra="Todas" entorno="Git" entrega="no" >}}

1. En `ruta-bernia`, empieza a editar `bernia.html` y crea un fichero nuevo `bernia-mapa.txt`. No hagas commit.
2. Intenta cambiar a `main`. Si Git no te deja, guarda **todo** (también el fichero nuevo) en el stash con un mensaje.
3. En `main`, haz un commit cualquiera.
4. Vuelve a `ruta-bernia` y recupera tu trabajo.

{{% details "Solución" %}}
```bash
echo "Dificultad media" >> bernia.html; echo "mapa" > bernia-mapa.txt
git stash push -u -m "Bèrnia: dificultad y mapa"
git stash list
git switch main && echo "x" >> ifac.html && git commit -qam "Retoca Ifac"
git switch ruta-bernia
git stash pop
git status -s
```

```text
stash@{0}: On ruta-bernia: Bèrnia: dificultad y mapa
 M bernia.html
?? bernia-mapa.txt
```

Sin `-u`, `bernia-mapa.txt` se habría quedado fuera del cajón (y habría viajado contigo a `main`).
{{% /details %}}

---

## Reto 7.6 · Desastre y rescate

{{< practica num="7.6" tipo="Reto" duracion="25 min" nivel="3" ra="Todas" entorno="Git" entrega="no" >}}

Haz estas tres barbaridades seguidas y después **recupéralo todo** sin volver a escribir ningún fichero:

1. En `main`, `git reset --hard HEAD~3`.
2. `git branch -D ruta-bernia`.
3. En una rama nueva `prueba`, un rebase interactivo con `drop` en todos los commits.

Al final, `main` y `ruta-bernia` deben estar exactamente como antes del paso 1.

{{% details "Solución" %}}
Antes de empezar, apunta los hashes: `git rev-parse main ruta-bernia`. Si no lo hiciste, el reflog los tiene:

```bash
git reflog
```

```text
...  HEAD@{5}: reset: moving to HEAD~3
...  HEAD@{6}: commit: Retoca Ifac        ← main antes del desastre
```

```bash
git switch main
git reset --hard <hash-de-main-antes>
git reflog | grep "ruta-bernia"            # busca un "checkout: moving from ruta-bernia"
git branch ruta-bernia <hash-de-bernia>
git branch -D prueba                       # la rama del rebase no importa
git log --oneline --graph --all
```

El reflog también existe por rama: `git reflog show main` muestra solo los movimientos de `main`, lo que hace más fácil encontrar su estado anterior.
{{% /details %}}
