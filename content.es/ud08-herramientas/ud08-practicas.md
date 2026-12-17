---
title: "8 · Practica"
weight: 2
bookToc: true
---

# 8 · Practica

---

## Ejercicio 8.1 · La v1.0.0

{{< practica num="8.1" tipo="Guiada" duracion="25 min" nivel="1" ra="Integración continua" entorno="Git · GitHub" entrega="Enlace a la release" >}}

1. En `main` de tu repositorio `rutes`, crea la etiqueta **anotada** `v1.0.0` con el mensaje «Primera versión pública».
2. Etiqueta también como `v0.1.0` el commit en el que se añadió la primera ruta.
3. Sube las dos etiquetas y crea en GitHub una *release* de la `v1.0.0` con notas generadas automáticamente.
4. Corrige una errata, haz commit y decide qué número le toca a la siguiente versión. Etiquétala y súbela.

{{% details "Solución" %}}
```bash
git switch main && git pull
git tag -a v1.0.0 -m "Primera versión pública"
git log --oneline --reverse | grep -m1 "ruta"        # el primer commit de una ruta
git tag -a v0.1.0 <hash> -m "Primera ruta"
git push origin --tags
# GitHub: Releases → Draft a new release → v1.0.0 → Generate release notes → Publish
# errata:
git commit -am "Corrige la duración del Cavall Verd"
git tag -a v1.0.1 -m "Corrige la duración del Cavall Verd"
git push && git push origin v1.0.1
git tag -n
```

```text
v0.1.0          Primera ruta
v1.0.0          Primera versión pública
v1.0.1          Corrige la duración del Cavall Verd
```

Un arreglo que no cambia nada más es un **parche**: `v1.0.1`.
{{% /details %}}

---

## Ejercicio 8.2 · Un hook que guarda secretos

{{< practica num="8.2" tipo="Guiada" duracion="30 min" nivel="2" ra="Metodología DevOps, SAD" entorno="Git · sh" entrega="no" >}}

Escribe un hook `pre-commit` que **impida el commit** si algún fichero preparado:

- se llama `.env` o termina en `.key` o `.pem`, o
- contiene la cabecera de una **clave privada** (una línea que empieza por cinco guiones, `BEGIN`, y acaba en `PRIVATE KEY` y cinco guiones).

Pruébalo con un `.env` de mentira y con un fichero que contenga solo esa cabecera, escrita a mano (nunca uses una clave de verdad).

{{% details "Solución" %}}
```bash
cat > .git/hooks/pre-commit <<'EOF'
#!/bin/sh
fallo=0
for f in $(git diff --cached --name-only --diff-filter=ACM); do
  case "$f" in
    .env|*/.env|*.key|*.pem) echo "✋ $f parece un fichero de secretos"; fallo=1 ;;
  esac
  if git show ":$f" | grep -q -- "-----BEGIN .*PRIVATE KEY-----"; then
    echo "✋ $f contiene una clave privada"; fallo=1
  fi
done
[ $fallo -eq 0 ] || { echo "Commit cancelado. Si es un falso positivo: git commit --no-verify"; exit 1; }
EOF
chmod +x .git/hooks/pre-commit

echo "CLAU_MAPES=clave-de-ejemplo" > .env && git add -f .env && git commit -m "Prueba"
```

```text
✋ .env parece un fichero de secretos
Commit cancelado. Si es un falso positivo: git commit --no-verify
```

`git show ":$f"` lee el fichero **tal como está preparado**, no como está en el disco: así el hook revisa exactamente lo que va a entrar en el commit. Saca el `.env` con `git restore --staged .env`.
{{% /details %}}

---

## Ejercicio 8.3 · Mensajes con formato

{{< practica num="8.3" tipo="Autónoma" duracion="25 min" nivel="2" ra="Integración continua" entorno="Git · sh" entrega="no" >}}

El equipo ha decidido usar **commits convencionales**: el título debe empezar por `feat:`, `fix:`, `docs:`, `style:`, `refactor:` o `chore:`, seguido de un espacio y un texto. Escribe un hook `commit-msg` que lo compruebe y guárdalo en `.githooks/` para compartirlo con el equipo.

{{% details "Solución" %}}
```bash
mkdir -p .githooks
cat > .githooks/commit-msg <<'EOF'
#!/bin/sh
# $1 es el fichero con el mensaje
titulo=$(head -n1 "$1")
if ! echo "$titulo" | grep -qE '^(feat|fix|docs|style|refactor|chore)(\(.+\))?: .+'; then
  echo "✋ El título debe ser «tipo: descripción», por ejemplo «fix: corrige el enlace del Montgó»"
  exit 1
fi
EOF
chmod +x .githooks/commit-msg
git config core.hooksPath .githooks
git add .githooks && git commit -m "añade hooks"            # rechazado
git commit -m "chore: comparte los hooks del equipo"         # aceptado
```

Cada persona del equipo tendrá que ejecutar una vez `git config core.hooksPath .githooks` después de clonar. Apúntalo en el `README.md`.
{{% /details %}}

---

## Ejercicio 8.4 · Caza del commit culpable

{{< practica num="8.4" tipo="Guiada" duracion="30 min" nivel="2" ra="Integración continua, Mantenimiento" entorno="Git" entrega="no" >}}

Este script crea un repositorio con 40 commits. En algún momento, alguien cambió el teléfono de emergencias **112** de `index.html` por otro número. Encuentra el commit con `git bisect` **probando a mano**.

```bash
cd ~ && rm -rf bisect && mkdir bisect && cd bisect && git init -q
echo "<p>Emergencias: 112</p>" > index.html; git add .; git commit -qm "Añade el teléfono de emergencias"; git tag v1.0.0
for i in $(seq 1 40); do
  echo "<li>Ruta $i</li>" >> rutes.html
  [ $i -eq 27 ] && sed -i 's/112/121/' index.html
  git add .; git commit -qm "Añade la ruta $i"
done
```

{{% details "Solución" %}}
```bash
git bisect start
git bisect bad
git bisect good v1.0.0
grep -q 112 index.html && git bisect good || git bisect bad     # repite esta línea
```

```text
Bisecting: 19 revisions left to test after this (roughly 4 steps)
...
4b7e2c9 is the first bad commit
    Añade la ruta 27
```

```bash
git show 4b7e2c9 -- index.html
git bisect reset
```

Unas 6 pruebas para 40 commits. Fíjate en que el mensaje del commit culpable no decía nada del teléfono: por eso es importante un cambio por commit.
{{% /details %}}

---

## Ejercicio 8.5 · `blame` y `log -L`

{{< practica num="8.5" tipo="Autónoma" duracion="15 min" nivel="1" ra="Todas" entorno="Git" entrega="no" >}}

En el repositorio `bisect`, usa `git blame` para ver qué commit tocó por última vez la línea del teléfono y `git log -L` para ver **todas** las versiones de esa línea.

{{% details "Solución" %}}
```bash
git blame index.html
git log -L 1,1:index.html --oneline
```

`blame` muestra solo el último cambio (la ruta 27); `log -L` muestra también el commit que creó la línea con el 112.
{{% /details %}}

---

## Reto 8.6 · Bisect que trabaja solo

{{< practica num="8.6" tipo="Reto" duracion="20 min" nivel="3" ra="Integración continua" entorno="Git · sh" entrega="no" >}}

Repite la búsqueda de la práctica 8.4 con `git bisect run` y un script de comprobación, sin responder tú ninguna pregunta. El script debe estar **fuera** del repositorio para que no cambie entre commits.

{{% details "Solución" %}}
```bash
cat > /tmp/comprueba.sh <<'EOF'
#!/bin/sh
grep -q "Emergencias: 112" index.html
EOF
chmod +x /tmp/comprueba.sh
git bisect start HEAD v1.0.0
git bisect run /tmp/comprueba.sh
git bisect reset
```

```text
running '/tmp/comprueba.sh'
...
4b7e2c9 is the first bad commit
bisect found first bad commit
```

`grep -q` sale con 0 si encuentra el texto (commit bueno) y con 1 si no (malo), justo lo que espera `bisect run`. Con tests de verdad (`npm test`, `pytest`) se hace igual.
{{% /details %}}
