---
title: "5 · Practica"
weight: 2
bookToc: true
---

# 5 · Practica

---

## Ejercicio 5.1 · Tu clave SSH

{{< practica num="5.1" tipo="Guiada" duracion="20 min" nivel="1" ra="Todas" entorno="Git · OpenSSH · GitHub" entrega="no" >}}

1. Comprueba si ya tienes una clave en `~/.ssh/` (`ls ~/.ssh`). Si no, crea una de tipo `ed25519` con una frase de paso.
2. Añade la clave **pública** a tu cuenta de GitHub.
3. Comprueba la conexión con `ssh -T git@github.com`.

**Comprobación**

- [ ] GitHub te saluda por tu nombre de usuario.
- [ ] En *Settings → SSH and GPG keys* aparece la clave con el nombre de tu equipo.

{{% details "Solución" %}}
```bash
ls ~/.ssh
ssh-keygen -t ed25519 -C "marta@portatil"
cat ~/.ssh/id_ed25519.pub        # copia esta línea en GitHub
ssh -T git@github.com
```

```text
Hi marta-llorca! You've successfully authenticated, but GitHub does not provide shell access.
```

La primera vez SSH te pregunta si confías en `github.com`. Comprueba que la huella coincide con la que publica GitHub en su documentación (*GitHub's SSH key fingerprints*) antes de responder `yes`.
{{% /details %}}

---

## Ejercicio 5.2 · *Rutes de la Marina* en GitHub

{{< practica num="5.2" tipo="Guiada" duracion="20 min" nivel="1" ra="Todas las asignaturas con entregas en GitHub" entorno="Git · GitHub" entrega="Enlace al repositorio" >}}

1. Crea en GitHub un repositorio **público y vacío** llamado `rutes`.
2. Conecta tu repositorio local y sube `main`.
3. Abre la página del repositorio y comprueba que ves los commits con sus mensajes.
4. Crea la rama `ruta-ifac` con un commit y súbela también.

{{% details "Solución" %}}
```bash
cd ~/rutes
git remote add origin git@github.com:<tu-usuario>/rutes.git
git push -u origin main
git switch -c ruta-ifac
echo "<h2>Penyal d'Ifac</h2><p>332 m · 2 h</p>" > rutes/ifac.html
git add . && git commit -m "Añade la ruta del Penyal d'Ifac"
git push -u origin ruta-ifac
git branch -vv
```

```text
  main      c53dfb0 [origin/main] Añade la ruta del Montgó
* ruta-ifac 7d1e0a2 [origin/ruta-ifac] Añade la ruta del Penyal d'Ifac
```

Al subir la rama, GitHub responde con un enlace `Create a pull request for 'ruta-ifac'`: lo usarás en la unidad 6.
{{% /details %}}

---

## Ejercicio 5.3 · Dos equipos, un repositorio

{{< practica num="5.3" tipo="Guiada" duracion="30 min" nivel="2" ra="Entornos de desarrollo" entorno="Git · GitHub" entrega="no" >}}

Si no tienes un compañero a mano, simula a Laia con **otro clon** en otra carpeta.

1. Clona tu repositorio en `~/rutes-laia`. Configura **solo en ese clon** el nombre `Laia Ferrer`.
2. Como Laia, añade un commit y súbelo.
3. Vuelve a `~/rutes`. ¿Qué dice `git status`? ¿Y después de `git fetch`?
4. Mira qué ha hecho Laia antes de traerlo, y tráelo.

{{% details "Solución" %}}
```bash
git clone git@github.com:<tu-usuario>/rutes.git ~/rutes-laia
cd ~/rutes-laia
git config user.name "Laia Ferrer"
echo "Rutas revisadas en septiembre de 2026." >> README.md
git commit -am "Añade la fecha de revisión" && git push

cd ~/rutes && git switch main
git status                    # up to date (¡no ha mirado la red!)
git fetch
git status                    # behind by 1 commit
git log --oneline main..origin/main
git diff main origin/main
git pull
```

```text
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
```
{{% /details %}}

---

## Ejercicio 5.4 · El `push` rechazado

{{< practica num="5.4" tipo="Guiada" duracion="30 min" nivel="2" ra="Entornos de desarrollo, Integración continua" entorno="Git · GitHub" entrega="no" >}}

1. En `~/rutes-laia`, cambia la primera línea del `README.md` y súbelo.
2. En `~/rutes`, **sin hacer pull**, cambia la misma línea de otra forma, haz commit e intenta subirlo.
3. Lee el mensaje de error, integra el trabajo de Laia resolviendo el conflicto y sube.
4. Vuelve a `~/rutes-laia` y trae el resultado. Los dos clones deben quedar iguales.

{{% details "Solución" %}}
```bash
cd ~/rutes-laia && sed -i '1s/.*/# Rutes de la Marina Alta/' README.md && git commit -qam "Título completo" && git push
cd ~/rutes && sed -i '1s/.*/# Rutes per la Marina/' README.md && git commit -qam "Cambia el título" && git push
```

```text
 ! [rejected]        main -> main (fetch first)
```

```bash
git pull                       # CONFLICT (content): Merge conflict in README.md
nano README.md                 # deja un título y quita las marcas
git add README.md && git commit --no-edit
git push
cd ~/rutes-laia && git pull
git log --oneline --graph -n 4
```

Comprueba con `git log -1` en los dos clones que el último commit tiene el mismo hash.
{{% /details %}}

---

## Ejercicio 5.5 · Limpieza de ramas

{{< practica num="5.5" tipo="Autónoma" duracion="15 min" nivel="2" ra="Todas" entorno="Git · GitHub" entrega="no" >}}

Fusiona `ruta-ifac` en `main` y súbelo. Después borra la rama **en tu equipo y en GitHub**. Desde `~/rutes-laia`, la rama `origin/ruta-ifac` sigue apareciendo en `git branch -a`: averigua cómo hacer que desaparezca.

{{% details "Solución" %}}
```bash
cd ~/rutes && git switch main && git merge ruta-ifac && git push
git branch -d ruta-ifac
git push origin --delete ruta-ifac
cd ~/rutes-laia
git fetch --prune              # borra las origin/* que ya no existen en el remoto
git branch -a
```

Para que lo haga siempre: `git config --global fetch.prune true`.
{{% /details %}}

---

## Reto 5.6 · Dos remotos

{{< practica num="5.6" tipo="Reto" duracion="30 min" nivel="3" ra="Metodología DevOps" entorno="Git · GitHub · git --bare" entrega="no" >}}

El centro quiere tener una **copia de seguridad** del repositorio en su propio servidor. Simula ese servidor con un repositorio *bare* (sin directorio de trabajo) en `/tmp/servidor-centre/rutes.git`. Añádelo a tu repositorio como segundo remoto llamado `centre` y sube a él **todas** las ramas y etiquetas. Después clónalo desde ahí para comprobar que la copia está completa.

{{% details "Solución" %}}
```bash
git init --bare /tmp/servidor-centre/rutes.git
cd ~/rutes
git remote add centre /tmp/servidor-centre/rutes.git
git push centre --all
git push centre --tags
git remote -v
git clone /tmp/servidor-centre/rutes.git /tmp/comprobacion && git -C /tmp/comprobacion log --oneline -3
```

```text
centre	/tmp/servidor-centre/rutes.git (fetch)
centre	/tmp/servidor-centre/rutes.git (push)
origin	git@github.com:marta-llorca/rutes.git (fetch)
origin	git@github.com:marta-llorca/rutes.git (push)
```

Un repositorio *bare* es lo que tienen los servidores (GitHub incluido): solo la carpeta `.git`, sin ficheros de trabajo, porque nadie edita allí. Una ruta de carpeta sirve como URL de un remoto igual que una de GitHub.
{{% /details %}}
