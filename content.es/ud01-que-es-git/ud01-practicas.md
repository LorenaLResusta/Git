---
title: "1 · Practica"
weight: 2
bookToc: true
---

# 1 · Practica

---

## Ejercicio 1.1 · Git configurado

{{< practica num="1.1" tipo="Guiada" duracion="15 min" nivel="1" ra="Todas las asignaturas con entregas en GitHub" entorno="Git" entrega="no" >}}

1. Comprueba qué versión de Git tienes.
2. Configura tu nombre, tu correo (si quieres, el privado de GitHub), la rama inicial `main` y tu editor favorito.
3. Muestra toda la configuración con el fichero del que viene cada línea.

**Comprobación**

- [ ] `git config user.name` y `git config user.email` muestran tus datos.
- [ ] `git config --list --show-origin` indica que vienen de `~/.gitconfig`.

{{% details "Solución" %}}
```bash
git --version
git config --global user.name "Marta Llorca"
git config --global user.email "marta-llorca@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.editor nano
git config --list --show-origin
```

```text
file:/home/alumno/.gitconfig    user.name=Marta Llorca
file:/home/alumno/.gitconfig    user.email=marta-llorca@users.noreply.github.com
file:/home/alumno/.gitconfig    init.defaultbranch=main
file:/home/alumno/.gitconfig    core.editor=nano
```
{{% /details %}}

---

## Ejercicio 1.2 · El repositorio de *Rutes de la Marina*

{{< practica num="1.2" tipo="Guiada" duracion="20 min" nivel="1" ra="Entornos de desarrollo" entorno="Git" entrega="no" >}}

1. En tu carpeta personal, crea la carpeta `rutes` y conviértela en un repositorio.
2. Comprueba con `git status` que estás en la rama `main` y no hay commits.
3. Crea un fichero `README.md` con el título `# Rutes de la Marina` y vuelve a mirar `git status`. ¿Qué ha cambiado?

{{% details "Solución" %}}
```bash
mkdir ~/rutes && cd ~/rutes
git init
git status
echo "# Rutes de la Marina" > README.md
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md

nothing added to commit but untracked files present (use "git add" to track)
```

Git ve el fichero, pero lo marca como **sin seguimiento** (*untracked*): todavía no forma parte de ninguna versión. En la unidad 2 harás tu primer commit con él.
{{% /details %}}

---

## Ejercicio 1.3 · Mirar dentro de `.git`

{{< practica num="1.3" tipo="Guiada" duracion="20 min" nivel="2" ra="Metodología DevOps" entorno="Git" entrega="no" >}}

1. Muestra el contenido del fichero `.git/HEAD`. ¿A qué apunta?
2. Mira el fichero `.git/config`.
3. Configura **solo en este repositorio** el correo `marta@iesexemple.es` y vuelve a mirar `.git/config`.
4. Comprueba qué correo usará Git aquí y cuál usará en cualquier otra carpeta.

{{% details "Solución" %}}
```bash
cat .git/HEAD
git config user.email "marta@iesexemple.es"
cat .git/config
git config user.email                 # aquí: marta@iesexemple.es
cd /tmp && git config user.email      # fuera: el global
cd ~/rutes
```

```text
ref: refs/heads/main
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
[user]
	email = marta@iesexemple.es
```

`HEAD` apunta a la rama `main`, aunque esa rama todavía no existe en `refs/heads/`: se creará con el primer commit. La configuración local tiene prioridad sobre la global.
{{% /details %}}

---

## Ejercicio 1.4 · Un `git init` donde no tocaba

{{< practica num="1.4" tipo="Autónoma" duracion="15 min" nivel="2" ra="Todas" entorno="Git" entrega="no" >}}

Un compañero hizo `git init` en su carpeta **Descargas** por error y ahora todas las carpetas de dentro aparecen como «sin seguimiento» en su editor. Reproduce el problema en una carpeta de pruebas `/tmp/descargas` con un par de ficheros y arréglalo **sin perder ningún fichero**.

{{% details "Solución" %}}
```bash
mkdir /tmp/descargas && cd /tmp/descargas
touch apuntes.pdf foto.jpg
git init
git status            # los dos ficheros, sin seguimiento
rm -rf .git           # solo la carpeta .git
git status
ls                    # los ficheros siguen ahí
```

```text
fatal: not a git repository (or any of the parent directories): .git
```

> [!CAUTION]
> Fíjate bien en lo que borras: `rm -rf .git` (con el punto) borra la historia de Git; `rm -rf *` borraría tus ficheros.
{{% /details %}}

---

## Reto 1.5 · Encuentra la opción

{{< practica num="1.5" tipo="Reto" duracion="20 min" nivel="2" ra="Todas" entorno="Git" entrega="no" >}}

Usa **solo la ayuda de Git** (`git help` o `-h`, sin buscar en Internet) para averiguar:

1. Qué opción de `git status` muestra la rama en el formato corto.
2. Qué orden de `git config` borra un valor que pusiste por error.
3. Cómo abrir en el editor tu fichero `~/.gitconfig` con una orden de Git.

{{% details "Solución" %}}
```bash
git status -sb                         # -s corto, -b con la rama
git config --global --unset core.editor
git config --global --edit
```

```text
## No commits yet on main
?? README.md
```

Acostúmbrate a mirar la ayuda: el manual de Git es largo, pero buscando con `/` dentro de él (como en `less`) se encuentra casi todo.
{{% /details %}}
