---
title: "2 · Practica"
weight: 2
bookToc: true
---

# 2 · Practica

---

## Ejercicio 2.1 · Los primeros commits de la web

{{< practica num="2.1" tipo="Guiada" duracion="30 min" nivel="1" ra="Entornos de desarrollo" entorno="Git · repositorio rutes" entrega="no" >}}

En el repositorio `rutes` de la unidad 1:

1. Guarda el `README.md` en un primer commit.
2. Crea `index.html` con una página mínima («Rutes de la Marina» y una lista vacía de rutas) y guárdala en otro commit.
3. Añade una carpeta `css/` con `estils.css` y enlázala desde `index.html`. Guarda **los dos ficheros en un solo commit**.
4. Comprueba que tienes tres commits con `git log --oneline`.

**Comprobación**

- [ ] `git status` dice `working tree clean`.
- [ ] `git log --oneline` muestra tres commits con mensajes claros.

{{% details "Solución" %}}
```bash
cd ~/rutes
git add README.md
git commit -m "Añade el README del proyecto"

cat > index.html <<'HTML'
<!DOCTYPE html>
<html lang="es">
<head><meta charset="utf-8"><title>Rutes de la Marina</title></head>
<body>
  <h1>Rutes de la Marina</h1>
  <ul id="rutes"></ul>
</body>
</html>
HTML
git add index.html
git commit -m "Añade la portada"

mkdir css && echo "body { font-family: sans-serif; margin: 2rem; }" > css/estils.css
sed -i 's|<title>|<link rel="stylesheet" href="css/estils.css"><title>|' index.html
git add css/estils.css index.html
git commit -m "Añade la hoja de estilos"
git log --oneline
```

```text
3c1d7e2 (HEAD -> main) Añade la hoja de estilos
0b42cd0 Añade la portada
9070ede Añade el README del proyecto
```
{{% /details %}}

---

## Ejercicio 2.2 · Lo preparado y lo que no

{{< practica num="2.2" tipo="Guiada" duracion="20 min" nivel="1" ra="Entornos de desarrollo" entorno="Git" entrega="no" >}}

1. Añade al `README.md` una línea que describa la web y prepárala.
2. Sin hacer commit, añade **otra** línea al `README.md` con tu nombre.
3. Mira `git status -s`, `git diff` y `git diff --staged`. Explica qué muestra cada uno.
4. Haz un commit y comprueba qué línea ha quedado fuera.

{{% details "Solución" %}}
```bash
echo "Web de rutas de senderismo por la Marina Alta." >> README.md
git add README.md
echo "Mantenida por Marta, Laia y Pere." >> README.md
git status -s
```

```text
MM README.md
```

La primera `M` (preparado) y la segunda (modificado sin preparar): el **mismo fichero** está en las dos zonas con contenidos distintos. `git diff --staged` muestra la línea de la descripción y `git diff`, la de los nombres.

```bash
git commit -m "Describe la web en el README"
git status -s        # " M README.md": la segunda línea sigue pendiente
git commit -am "Añade el equipo al README"
```
{{% /details %}}

---

## Ejercicio 2.3 · Un `.gitignore` de verdad

{{< practica num="2.3" tipo="Guiada" duracion="30 min" nivel="2" ra="Metodología DevOps, Integración continua" entorno="Git" entrega="no" >}}

La web va a usar un generador que crea la carpeta `public/` y descarga dependencias en `node_modules/`. Además, Pere ha dejado un fichero `.env` con una clave de una API de mapas.

1. Simula esos ficheros: `public/index.html`, `node_modules/x/index.js`, `.env` (con el texto `CLAU_MAPES=clave-de-ejemplo`) y un `notas.swp`.
2. Escribe un `.gitignore` que los ignore todos, pero que **sí** deje subir `public/robots.txt`.
3. Comprueba con `git status` y con `git check-ignore -v` que funciona, y guarda el `.gitignore` en un commit.

{{% details "Solución" %}}
```bash
mkdir -p public node_modules/x
touch public/index.html public/robots.txt node_modules/x/index.js notas.swp
echo "CLAU_MAPES=clave-de-ejemplo" > .env
cat > .gitignore <<'GI'
node_modules/
public/*
!public/robots.txt
.env
*.swp
GI
git status -s
git check-ignore -v .env public/index.html
git add .gitignore public/robots.txt
git commit -m "Ignora dependencias, generados y secretos"
```

```text
?? .gitignore
?? public/
.gitignore:4:.env	.env
.gitignore:2:public/*	public/index.html
```

Fíjate en `public/*` en lugar de `public/`: si se ignora la **carpeta** entera, Git no entra en ella y la excepción `!public/robots.txt` no funciona. Ignorando su **contenido**, la excepción sí se aplica.
{{% /details %}}

---

## Ejercicio 2.4 · El fichero que se coló

{{< practica num="2.4" tipo="Autónoma" duracion="20 min" nivel="2" ra="Todas" entorno="Git" entrega="no" >}}

Laia hizo commit de un fichero `debug.log` de 40 MB antes de que existiera la regla `*.log`. Simúlalo (crea `debug.log` con algo de texto y haz commit) y después haz que Git deje de vigilarlo **sin borrarlo de tu disco** y que no vuelva a aparecer en `git status`.

{{% details "Solución" %}}
```bash
seq 1 100000 > debug.log
git add debug.log && git commit -m "Añade registro de depuración"
echo "*.log" >> .gitignore
git rm --cached debug.log
git add .gitignore
git commit -m "Deja de versionar debug.log"
ls debug.log           # sigue en el disco
git status             # limpio
```

El fichero sigue en el commit anterior y ocupa espacio en la historia. Si fuera un secreto, habría que cambiarlo (unidad 9).
{{% /details %}}

---

## Reto 2.5 · Dos cambios, dos commits

{{< practica num="2.5" tipo="Reto" duracion="25 min" nivel="3" ra="Integración continua" entorno="Git" entrega="no" >}}

En **un mismo fichero** `index.html` haz dos cambios que no tengan nada que ver: corrige una errata del título al principio y añade un pie de página al final. Guárdalos en **dos commits separados** sin deshacer ninguno, usando `git add -p`.

{{% details "Solución" %}}
```bash
git add -p index.html
```

```text
@@ -3,1 +3,1 @@
-<head>...<title>Rutes de la Marina</title></head>
+<head>...<title>Rutes de la Marina Alta</title></head>
(1/2) Stage this hunk [y,n,q,a,d,j,J,g,/,e,?]? y
@@ -7,3 +7,4 @@
   <ul id="rutes"></ul>
+  <footer>Rutes de la Marina · 2026</footer>
 </body>
(2/2) Stage this hunk [y,n,q,a,d,K,g,/,e,?]? n
```

```bash
git commit -m "Corrige el título de la portada"
git commit -am "Añade el pie de página"
git log --oneline -2
```

Si los dos cambios están tan cerca que Git los muestra en un solo trozo, pulsa `s` para dividirlo o `e` para editarlo a mano.
{{% /details %}}
