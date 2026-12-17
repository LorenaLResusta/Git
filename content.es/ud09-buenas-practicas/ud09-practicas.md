---
title: "9 · Practica"
weight: 2
bookToc: true
---

# 9 · Practica

---

## Ejercicio 9.1 · Ordenar una historia desordenada

{{< practica num="9.1" tipo="Guiada" duracion="30 min" nivel="2" ra="Integración continua" entorno="Git" entrega="no" >}}

Este script crea una rama con una historia típica de «viernes por la tarde». Déjala, con `rebase -i`, en **tres commits convencionales**: uno que añade la ruta, otro que corrige el menú y otro de documentación.

```bash
cd ~ && rm -rf ordenar && mkdir ordenar && cd ordenar && git init -q
echo "<nav>Inici</nav>" > index.html; echo "# Rutes" > README.md; git add .; git commit -qm "inicio"
git switch -qc feature/benicadell
echo "Benicadell" > benicadell.html; git add .; git commit -qm "cosas"
echo "<nav>Inici · Rutes</nav>" > index.html; git commit -qam "menu"
echo "1104 m" >> benicadell.html; git commit -qam "mas cosas"
echo "Cómo añadir una ruta: crea un fichero en rutes/." >> README.md; git commit -qam "readme"
echo "5 h" >> benicadell.html; git commit -qam "ya"
git log --oneline
```

{{% details "Solución" %}}
```bash
git rebase -i main
```

```text
reword 3b1c0a2 cosas
fixup  8d4e1f7 mas cosas
fixup  c2a9b60 ya
reword 5f7d2e3 menu
reword 9a0b4c1 readme
```

Mensajes nuevos, uno en cada editor que se abre:

```text
feat: añade la ruta del Benicadell
fix: enlaza la lista de rutas desde el menú
docs: explica cómo añadir una ruta
```

Al mover las líneas de `mas cosas` y `ya` justo debajo de `cosas`, se pueden unir con `fixup`. Si al reordenar aparece un conflicto, resuélvelo y `git rebase --continue`.
{{% /details %}}

---

## Ejercicio 9.2 · Commits verificados

{{< practica num="9.2" tipo="Guiada" duracion="25 min" nivel="2" ra="Metodología DevOps, SAD" entorno="Git · OpenSSH · GitHub" entrega="Captura de un commit Verified" >}}

1. Configura Git para firmar todos tus commits con tu clave SSH.
2. Crea el fichero de firmantes de confianza para que tu equipo pueda verificar tus firmas.
3. Añade la clave como *Signing key* en GitHub, haz un commit firmado en `rutes`, súbelo y comprueba que aparece como **Verified**.

{{% details "Solución" %}}
```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

mkdir -p ~/.config/git
echo "$(git config user.email) $(cat ~/.ssh/id_ed25519.pub)" > ~/.config/git/firmantes
git config --global gpg.ssh.allowedSignersFile ~/.config/git/firmantes

git commit --allow-empty -m "chore: prueba de commit firmado"
git log --show-signature -1
git push
```

```text
Good "git" signature for marta-llorca@users.noreply.github.com with ED25519 key SHA256:...
```

El correo del commit debe ser uno de los verificados en tu cuenta de GitHub; si no, aparecerá como *Unverified*.
{{% /details %}}

---

## Ejercicio 9.3 · El secreto que se escapó (sin subir)

{{< practica num="9.3" tipo="Guiada" duracion="20 min" nivel="2" ra="SAD, Metodología DevOps" entorno="Git" entrega="no" >}}

En `rutes`, Pere ha hecho **dos** commits: el primero añade `config/mapes.env` con `CLAU_MAPES=clave-de-ejemplo` y el segundo añade una ruta. Todavía **no** ha hecho `push`. Simúlalo y deja la historia sin rastro del fichero, conservando la ruta, con el fichero ignorado y un `config/mapes.env.example` en su lugar.

{{% details "Solución" %}}
```bash
mkdir -p config && echo "CLAU_MAPES=clave-de-ejemplo" > config/mapes.env
git add config && git commit -qm "feat: configura el mapa"
echo "Aitana · 1558 m" > rutes/aitana.html && git add . && git commit -qm "feat: añade la ruta de Aitana"

git rebase -i HEAD~2          # marca "edit" en "configura el mapa"
git rm --cached config/mapes.env
echo "config/*.env" >> .gitignore
echo "CLAU_MAPES=pon-aqui-tu-clave" > config/mapes.env.example
git add .gitignore config/mapes.env.example
git commit --amend --no-edit
git rebase --continue
git log --oneline --stat -2
```

Comprueba que el secreto no está en ningún commit: `git log -p --all -S "clave-de-ejemplo"` no debe mostrar nada. Como no se había subido, **no hace falta** cambiar la clave. Si ya se hubiera subido, sí.
{{% /details %}}

---

## Ejercicio 9.4 · Fotos con Git LFS

{{< practica num="9.4" tipo="Autónoma" duracion="20 min" nivel="2" ra="Todas" entorno="Git · Git LFS · GitHub" entrega="no" >}}

Instala Git LFS, configura `rutes` para que todos los `.jpg` de `fotos/` vayan con LFS y sube un par de fotos. Comprueba con `git lfs ls-files` que están en LFS y mira en GitHub cómo se muestran.

{{% details "Solución" %}}
```bash
sudo apt install -y git-lfs
git lfs install
git lfs track "fotos/*.jpg"
cat .gitattributes
mkdir -p fotos && cp ~/Imágenes/montgo.jpg ~/Imágenes/ifac.jpg fotos/
git add .gitattributes fotos && git commit -m "feat: añade fotos de las rutas con LFS"
git lfs ls-files
git push
```

```text
fotos/*.jpg filter=lfs diff=lfs merge=lfs -text
1a2b3c4d5e * fotos/ifac.jpg
6f7a8b9c0d * fotos/montgo.jpg
```

En GitHub, las fotos se ven con la etiqueta *Stored with Git LFS*. La cuota gratuita de LFS es limitada: úsalo solo para lo que de verdad lo necesite.
{{% /details %}}

---

## Reto 9.5 · Auditoría de un repositorio

{{< practica num="9.5" tipo="Reto" duracion="40 min" nivel="3" ra="Metodología DevOps" entorno="GitHub" entrega="Informe en una incidencia" >}}

Elige el repositorio de **otro grupo** y revisa con esta lista. Abre una incidencia en su repositorio con lo que encuentres y una propuesta de mejora para cada punto:

1. ¿Tiene README útil, licencia, descripción y *topics*?
2. ¿Hay ficheros que no deberían estar (generados, de editor, secretos)? Busca con `git log --all --stat` y `git grep`.
3. ¿Los mensajes de commit explican qué y por qué? ¿Siguen un formato?
4. ¿`main` está protegida? ¿Las PR tienen revisión?
5. ¿Las versiones están etiquetadas con semver?

{{% details "Solución orientativa" %}}
```bash
git clone https://github.com/<otro-grupo>/rutes.git auditoria && cd auditoria
git log --all --diff-filter=A --name-only --format="" | sort -u | grep -Ei '\.env|\.key|\.pem|node_modules|\.vscode|\.DS_Store'
git log --oneline -n 30
git tag
git grep -nEi "password|passwd|secret|clau" -- ':!*.md'
```

Escribe la incidencia con tono constructivo: qué has visto, por qué importa y cómo arreglarlo (con un enlace a la unidad del curso que lo explica). Es una revisión de código a escala de todo el repositorio.
{{% /details %}}
