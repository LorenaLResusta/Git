---
title: "3 · Practica"
weight: 2
bookToc: true
---

# 3 · Practica

Para estas prácticas necesitas un repositorio con algo de historia. Créalo con este script, que simula dos semanas de trabajo de Laia y Pere:

```bash
cd ~ && rm -rf historia && mkdir historia && cd historia && git init -q
c() { GIT_AUTHOR_NAME="$1" GIT_AUTHOR_EMAIL="$2@example.com" GIT_AUTHOR_DATE="$3" GIT_COMMITTER_DATE="$3" git commit -qm "$4"; }
mkdir rutes
echo "# Rutes de la Marina" > README.md; git add .; c Laia laia "2026-09-14T10:00" "Añade el README"
echo "<h1>Rutes</h1>" > index.html; git add .; c Laia laia "2026-09-14T11:00" "Añade la portada"
echo "Montgó · 753 m · 3 h" > rutes/montgo.html; git add .; c Pere pere "2026-09-16T17:00" "Añade la ruta del Montgó"
echo "Serra Gelada · 438 m · 4 h" > rutes/serra-gelada.html; git add .; c Pere pere "2026-09-17T18:30" "Añade la ruta de la Serra Gelada"
sed -i 's/753/735/' rutes/montgo.html; git add .; c Laia laia "2026-09-21T09:15" "Cambia la altura del Montgó"
echo "<a href='rutes/cavall-verd.html'>Cavall Verd</a>" >> index.html; git add .; c Pere pere "2026-09-23T16:40" "Enlaza el Cavall Verd desde la portada"
git rm -q rutes/serra-gelada.html; c Laia laia "2026-09-25T12:00" "Quita la Serra Gelada"
echo "Penyal d'Ifac · 332 m · 2 h" > rutes/ifac.html; git add .; c Pere pere "2026-09-28T19:05" "Añade el Penyal d'Ifac"
git log --oneline
```

---

## Ejercicio 3.1 · Detective de la historia

{{< practica num="3.1" tipo="Guiada" duracion="25 min" nivel="1" ra="Todas" entorno="Git · repositorio historia" entrega="no" >}}

Responde usando solo órdenes de Git:

1. ¿Cuántos commits ha hecho Pere?
2. ¿Qué commits se hicieron entre el 20 y el 26 de septiembre?
3. ¿Qué ficheros cambió el commit «Añade la portada»?
4. ¿Qué altura tenía el Montgó en el commit `HEAD~4`?

{{% details "Solución" %}}
```bash
git log --oneline --author=Pere | wc -l                    # 4
git log --oneline --since=2026-09-20 --until=2026-09-26
git show --stat HEAD~6
git show HEAD~4:rutes/montgo.html
```

```text
Montgó · 753 m · 3 h
```

Otra forma para contar: `git shortlog -sn` muestra cuántos commits tiene cada persona.
{{% /details %}}

---

## Ejercicio 3.2 · ¿Quién cambió la altura?

{{< practica num="3.2" tipo="Guiada" duracion="20 min" nivel="2" ra="Todas" entorno="Git" entrega="no" >}}

La altura real del Montgó es 753 m, pero la web dice 735. Encuentra **en qué commit** se cambió, **quién** lo hizo y **cómo** era la línea antes. Después corrígelo con un commit nuevo.

{{% details "Solución" %}}
```bash
git log -S "735" --oneline
git show <hash> 
sed -i 's/735/753/' rutes/montgo.html
git commit -am "Corrige la altura del Montgó: 753 m"
```

```text
e2b7c41 Cambia la altura del Montgó
```

```diff
-Montgó · 753 m · 3 h
+Montgó · 735 m · 3 h
```

Fue Laia, el 21 de septiembre. Fíjate en que el mensaje no explicaba **por qué**: un buen cuerpo de mensaje habría evitado la confusión.
{{% /details %}}

---

## Ejercicio 3.3 · Recuperar la Serra Gelada

{{< practica num="3.3" tipo="Guiada" duracion="20 min" nivel="2" ra="Todas" entorno="Git" entrega="no" >}}

Al final sí querían la ruta de la Serra Gelada. Encuentra el commit que la borró y recupera el fichero tal como estaba justo antes. Guárdalo en un commit.

{{% details "Solución" %}}
```bash
git log --oneline -- rutes/serra-gelada.html
```

```text
a91f0d3 Quita la Serra Gelada
4c2e8b5 Añade la ruta de la Serra Gelada
```

```bash
git restore --source=a91f0d3~1 rutes/serra-gelada.html
git add rutes/serra-gelada.html
git commit -m "Recupera la ruta de la Serra Gelada"
```

`a91f0d3~1` es el padre del commit que la borró, el último en el que existía. Otra opción, más directa aquí: `git revert a91f0d3`.
{{% /details %}}

---

## Ejercicio 3.4 · Deshacer según el caso

{{< practica num="3.4" tipo="Autónoma" duracion="30 min" nivel="2" ra="Integración continua" entorno="Git" entrega="no" >}}

Haz cada caso y deshazlo con la orden adecuada. Después de cada uno, comprueba con `git status` y `git log --oneline -3`.

1. Edita `index.html`, escribe basura y descarta el cambio.
2. Crea `.env` con `CLAU=clave-de-ejemplo`, prepáralo y sácalo del área de preparación sin borrarlo.
3. Haz un commit con el mensaje `asdf` y cámbialo por uno decente.
4. Haz un commit que borre `README.md` y deshazlo **sin dejar rastro** (imagina que aún no lo has subido).
5. Haz un commit que cambie el título de la portada y deshazlo **dejando rastro** (imagina que ya está en GitHub).

{{% details "Solución" %}}
```bash
# 1
echo "basura" >> index.html && git restore index.html
# 2
echo "CLAU=clave-de-ejemplo" > .env && git add .env && git restore --staged .env
# 3
echo "<footer>2026</footer>" >> index.html && git commit -qam "asdf"
git commit --amend -m "Añade el pie de página"
# 4
git rm -q README.md && git commit -qm "Borra el README"
git reset --hard HEAD~1
# 5
sed -i 's/Rutes/Rutes de la Marina/' index.html && git commit -qam "Cambia el título"
git revert --no-edit HEAD
git log --oneline -3
```

```text
9d0e6a2 (HEAD -> main) Revert "Cambia el título"
1f7b3c8 Cambia el título
6a0c2d4 Añade el pie de página
```

En el caso 4, `reset --hard` es seguro porque el commit no estaba compartido y no había otros cambios pendientes. Antes de usarlo, mira siempre `git status`.
{{% /details %}}

---

## Reto 3.5 · El viaje en el tiempo

{{< practica num="3.5" tipo="Reto" duracion="25 min" nivel="3" ra="Todas" entorno="Git" entrega="no" >}}

1. Vuelve a ver el proyecto entero tal como estaba el **17 de septiembre por la noche** (sin buscar el hash a mano: usa `git rev-list` o `main@{...}` con la ayuda de Git).
2. Comprueba qué rutas existían ese día.
3. Desde ahí, crea una rama `version-septiembre` y vuelve a `main`.

{{% details "Solución" %}}
```bash
hash=$(git rev-list -n 1 --before="2026-09-17 23:59" main)
git switch --detach $hash
ls rutes/
git switch -c version-septiembre
git branch
git switch main
```

```text
montgo.html  serra-gelada.html
  main
* version-septiembre
```

`git rev-list -n 1 --before=…` devuelve el último commit anterior a esa fecha. Al crear la rama desde el HEAD separado, cualquier commit que hagas allí queda a salvo.
{{% /details %}}
