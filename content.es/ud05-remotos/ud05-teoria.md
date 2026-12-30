---
title: "5 · Aprende"
weight: 1
bookToc: true
---

# 5 · Repositorios remotos

## Lo que vas a aprender

- Qué es un **remoto** y qué significa `origin`.
- Conectarte a GitHub con una **clave SSH**.
- **Subir** un repositorio que ya tienes y **clonar** uno que existe.
- Sincronizarte con `fetch`, `pull` y `push`.
- Entender las **ramas de seguimiento** (`origin/main`).
- Qué hacer cuando el servidor **rechaza** tu `push`.

---

## 1. Remotos

Un **remoto** es otro repositorio de Git con el que te sincronizas, identificado por un nombre corto y una URL. Normalmente está en GitHub, GitLab o un servidor del centro, pero podría ser otra carpeta de tu equipo.

```mermaid
flowchart LR
    subgraph gh ["GitHub"]
      R[("rutes<br/>main")]
    end
    subgraph tu ["Tu equipo"]
      L[("rutes<br/>main · origin/main")]
    end
    subgraph laia ["Equipo de Laia"]
      L2[("rutes<br/>main · origin/main")]
    end
    L -- "push" --> R
    R -- "fetch / pull" --> L
    L2 -- "push" --> R
    R -- "fetch / pull" --> L2
```

Fíjate: tú y Laia **no os conectáis entre vosotros**. Cada uno se sincroniza con el repositorio común de GitHub. Por convenio, el remoto principal se llama **`origin`**.

```bash
git remote -v
```

```text
origin	git@github.com:marta-llorca/rutes.git (fetch)
origin	git@github.com:marta-llorca/rutes.git (push)
```

---

## 2. HTTPS o SSH

GitHub te ofrece dos tipos de URL:

| | HTTPS | SSH |
|---|---|---|
| URL | `https://github.com/usuario/rutes.git` | `git@github.com:usuario/rutes.git` |
| Cómo te identificas | Con un **token personal** (no con tu contraseña) o con un gestor de credenciales | Con una **clave SSH** que generas una vez |
| Ventajas | Funciona en cualquier red, incluso tras proxys estrictos | Una vez configurada, no pide nada |
| Para clonar repositorios públicos | Sin identificarte | Necesita clave |

En el curso usaremos **SSH**: es lo que encontrarás en servidores y en los cursos de especialización.

{{< ilustra id="ud05-ssh" alt="Un par de claves SSH. La privada se queda en tu equipo y no sale nunca. La pública se copia en GitHub. Al conectar, GitHub lanza un reto que solo puede resolver quien tiene la privada." pie="La pública se reparte; la privada no sale de tu equipo." >}}

> [!NOTE]
> Desde 2021 GitHub **no acepta contraseñas** para Git por HTTPS. Si usas HTTPS, necesitas un *personal access token* o el gestor de credenciales que trae Git for Windows y GitHub CLI (`gh auth login`).

### Crear una clave SSH

```bash
ssh-keygen -t ed25519 -C "marta@portatil"
```

```text
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/alumno/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Your identification has been saved in /home/alumno/.ssh/id_ed25519
Your public key has been saved in /home/alumno/.ssh/id_ed25519.pub
```

Se crean dos ficheros: la clave **privada** (`id_ed25519`), que no sale nunca de tu equipo, y la **pública** (`id_ed25519.pub`), que puedes dar a quien quieras.

1. Copia la pública: `cat ~/.ssh/id_ed25519.pub`.
2. En GitHub: *Settings → SSH and GPG keys → New SSH key*, pega la línea y ponle un nombre (el del equipo).
3. Comprueba la conexión:

```bash
ssh -T git@github.com
```

```text
Hi marta-llorca! You've successfully authenticated, but GitHub does not provide shell access.
```

> [!CAUTION]
> **La clave privada es como la llave de tu casa.** No la copies a un USB, no la subas a ningún repositorio y no la compartas con un compañero. Si la pierdes o sospechas que alguien la tiene, bórrala en GitHub y crea otra. Ponerle una frase de paso (*passphrase*) la protege si te roban el portátil.

---

## 3. Subir un repositorio que ya tienes

1. En GitHub: botón **New repository**, nombre `rutes`, **público** y **sin** README, `.gitignore` ni licencia (ya los tienes tú; si GitHub crea un commit, tu historia y la suya no encajarán).
2. En tu equipo:

```bash
git remote add origin git@github.com:marta-llorca/rutes.git
git push -u origin main
```

```text
Enumerating objects: 12, done.
Counting objects: 100% (12/12), done.
Delta compression using up to 4 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (12/12), 1.18 KiB | 1.18 MiB/s, done.
Total 12 (delta 1), reused 0 (delta 0), pack-reused 0
To github.com:marta-llorca/rutes.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

`-u` (`--set-upstream`) enlaza tu `main` con `origin/main`. A partir de ahora basta con `git push` y `git pull`.

---

## 4. Clonar

Para trabajar en un repositorio que ya existe (el de un compañero, el de un profesor, uno de software libre):

```bash
git clone git@github.com:marta-llorca/rutes.git
cd rutes
git log --oneline -3
```

`clone` descarga **toda la historia**, crea el remoto `origin` y deja preparada la rama `main` enlazada con `origin/main`. Con un segundo argumento eliges el nombre de la carpeta: `git clone <url> rutes-laia`.

---

## 5. Ramas de seguimiento

Tu repositorio guarda una copia de cómo estaban las ramas del remoto **la última vez que hablaste con él**: son las ramas `origin/main`, `origin/ruta-montgo`… No las tocas tú; se actualizan al hacer `fetch`, `pull` o `push`.

```bash
git branch -a
git status
```

```text
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)
```

| Mensaje de `git status` | Significa | Qué hacer |
|---|---|---|
| `up to date with 'origin/main'` | Igual que la última vez que miraste | Nada (pero quizá haya novedades: `git fetch`) |
| `ahead of ... by 2 commits` | Tienes 2 commits que el remoto no tiene | `git push` |
| `behind ... by 3 commits` | El remoto tiene 3 que tú no | `git pull` |
| `have diverged` | Los dos tenéis commits nuevos | `git pull` (fusión) y luego `git push` |

> [!IMPORTANT]
> `up to date` **no consulta GitHub**: compara con la copia que guardaste la última vez. Para saber si hay novedades de verdad, primero `git fetch`.

---

## 6. `fetch`, `pull` y `push`

| Orden | Qué hace | ¿Toca tus ficheros? |
|---|---|---|
| `git fetch` | Descarga los commits nuevos del remoto y actualiza `origin/*` | No |
| `git pull` | `fetch` + fusiona `origin/main` en tu `main` | Sí |
| `git push` | Sube tus commits y mueve la rama del remoto | No (los tuyos) |

{{< ilustra id="ud05-fetch-pull" alt="fetch trae los commits del remoto a origin/main sin tocar tus ficheros. pull hace fetch y además los junta con tu rama. push envía tus commits al remoto." pie="fetch solo mira; pull mira y mezcla; push envía." >}}

```bash
git fetch
git log --oneline main..origin/main    # qué hay en el remoto que yo no tengo
git diff main origin/main              # qué cambia
git pull
```

> [!TIP]
> **`fetch` antes de `pull`** cuando no sabes qué viene: así puedes mirar los commits nuevos antes de mezclarlos con tu trabajo.

### Subir una rama nueva

```bash
git switch -c ruta-ifac
# ... commits ...
git push -u origin ruta-ifac
```

La primera vez hace falta `-u origin <rama>`; después, `git push` a secas. Para borrarla del remoto cuando ya no sirva: `git push origin --delete ruta-ifac`.

{{< animacion titulo="fetch, pull y push" alto="210" >}}
nodos:
  - {id: wd, x: 100, y: 120, t: "Tus ficheros", sub: "directorio de trabajo", w: 160, h: 60, c: 4}
  - {id: loc, x: 320, y: 120, t: "Repo local", sub: "main · origin/main", forma: cilindro, w: 160, h: 72, c: 1}
  - {id: gh, x: 540, y: 120, t: "GitHub", sub: "origin", forma: cilindro, w: 140, h: 72, c: 3}
  - {id: nota, x: 320, y: 30, t: "", forma: texto, w: 400, h: 22}
flechas:
  - {id: f1, de: wd, a: loc, sin: true}
  - {id: f2, de: loc, a: gh, sin: true}
pasos:
  - texto: "Tres sitios: tus ficheros, tu repositorio local (con la copia `origin/main` de lo último que viste en GitHub) y GitHub."
    mostrar: [wd, loc, gh, f1, f2]
  - texto: "`git fetch` **descarga** los commits nuevos de GitHub y actualiza `origin/main`. Tus ficheros y tu `main` **no cambian**."
    mostrar: [nota]
    cambiar: {nota: "git fetch"}
    resaltar: [loc]
    viaje: [{de: gh, a: loc, t: "commits nuevos", c: 3}]
  - texto: "`git pull` es `fetch` + `merge`: descarga y además **junta** esos commits con tu rama, así que tus ficheros se actualizan."
    cambiar: {nota: "git pull = fetch + merge"}
    resaltar: [wd, loc]
    viaje: [{de: gh, a: loc, t: "fetch", c: 3}, {de: loc, a: wd, t: "merge", c: 2, tras: 1000}]
  - texto: "`git push` **sube** tus commits a GitHub para que los vean los demás."
    cambiar: {nota: "git push"}
    resaltar: [gh]
    viaje: [{de: loc, a: gh, t: "tus commits", c: 1}]
  - texto: "Si alguien subió antes que tú, GitHub **rechaza** el push (*non-fast-forward*). Solución: `git pull`, resolver si hace falta y volver a hacer `push`."
    cambiar: {nota: "push rechazado: primero pull", gh: {sub: "va por delante"}}
    resaltar: [gh]
    viaje: [{de: gh, a: loc, t: "rechazado", c: 6}]
{{< /animacion >}}

---

## 7. El `push` rechazado

Laia subió un commit esta mañana. Tú has hecho otro sin traer el suyo, y al subir:

```bash
git push
```

```text
To github.com:marta-llorca/rutes.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:marta-llorca/rutes.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
```

GitHub te protege: si aceptara tu `push`, el commit de Laia desaparecería de `main`. La solución es **integrar primero** y subir después:

```bash
git pull          # trae el commit de Laia y lo fusiona con el tuyo
git push
```

```mermaid
gitGraph
    commit id: "portada"
    branch laia
    commit id: "Laia: Ifac"
    checkout main
    commit id: "tú: Montgó"
    merge laia id: "Merge origin/main"
```

Si los dos tocasteis las mismas líneas, el `pull` acabará en un **conflicto**, que se resuelve exactamente como en la unidad 4.

### `pull` con fusión o con rebase

`git pull` puede integrar de dos formas, y Git te pide que elijas una vez:

| Configuración | Qué hace | Historia |
|---|---|---|
| `git config --global pull.rebase false` | Fusión (crea un commit de fusión si hace falta) | Se ven las bifurcaciones |
| `git config --global pull.rebase true` | Rebase: pone tus commits encima de los del remoto | Línea recta |
| `git config --global pull.ff only` | Solo si es una fusión rápida; si no, se para | Te obliga a decidir |

En el curso usamos la fusión (`false`) hasta llegar a la unidad 7.

> [!CAUTION]
> **Nunca respondas a un rechazo con `git push --force`.** Sobrescribe la rama del remoto con la tuya y **borra los commits de tus compañeros**. Si alguna vez necesitas forzar (tu propia rama, después de un rebase), usa `git push --force-with-lease`, que se niega si alguien ha subido algo que tú no has visto.

> [!WARNING]
> **Error típico:** copiar de Internet un `--force` porque «así funciona». Funciona porque borra lo que estorba, y lo que estorba es el trabajo de otra persona.

---

## 8. Resumen

1. Un remoto es otro repositorio con nombre y URL; el principal se llama `origin`.
2. Con una **clave SSH** te conectas a GitHub sin contraseñas. La privada no sale de tu equipo.
3. Repositorio que ya tienes: `git remote add origin <url>` + `git push -u origin main`. Uno que existe: `git clone`.
4. `origin/main` es la foto del remoto en tu equipo; se actualiza con `fetch`.
5. `fetch` trae sin tocar nada; `pull` trae y fusiona; `push` sube.
6. Push rechazado: `git pull` y después `git push`. **Nunca `--force` en una rama compartida.**

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué orden descarga las novedades de GitHub sin tocar tus ficheros ni tus ramas?"
  options: ["`git pull`", "`git fetch`", "`git clone`", "`git push --dry-run`"]
  answer: 1
  explain: "`fetch` solo actualiza las ramas de seguimiento (`origin/main`). `pull` además fusiona."
- q: "Al crear el repositorio en GitHub marcaste «Add a README». Ahora `git push` de tu repositorio local falla. ¿Por qué?"
  options: ["Porque GitHub no admite README", "Porque el remoto tiene un commit (el README) que tu historia no tiene", "Porque falta la clave SSH", "Porque la rama se llama distinto"]
  answer: 1
  explain: "Son dos historias distintas. Para subir uno que ya tienes, crea el repositorio vacío. (Se puede arreglar con `git pull --allow-unrelated-histories`.)"
- q: "`git status` dice `Your branch is up to date with 'origin/main'`. ¿Seguro que no hay nada nuevo en GitHub?"
  options: ["Sí, Git lo consulta siempre", "No: compara con la última copia descargada; hay que hacer `git fetch` para saberlo", "Sí, si tienes conexión", "Solo si usas SSH"]
  answer: 1
  explain: "`status` no se conecta a la red. Compara con `origin/main`, que se actualiza al hacer `fetch` o `pull`."
- q: "GitHub rechaza tu `push` con `fetch first`. ¿Qué haces?"
  options: ["`git push --force`", "`git pull` y después `git push`", "Borras tu repositorio y clonas de nuevo", "`git reset --hard origin/main`"]
  answer: 1
  explain: "El remoto tiene trabajo que no tienes. Intégralo con `pull` (resolviendo conflictos si los hay) y vuelve a subir."
- q: "¿Qué fichero NUNCA debes copiar a otro equipo ni subir a un repositorio?"
  options: ["`~/.ssh/id_ed25519.pub`", "`~/.ssh/id_ed25519`", "`.gitignore`", "`~/.gitconfig`"]
  answer: 1
  explain: "Es la clave privada. La `.pub` es la pública y se puede compartir."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Metodología DevOps · UD04 · 3. Acceso: usuarios, perfiles y credenciales](https://lorenalresusta.github.io/Metodologia-DevOps/ud04-repositorios/ud04-teoria/#3-acceso-usuarios-perfiles-y-credenciales) organiza el acceso de un equipo entero: organizaciones, roles y claves de despliegue.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud05-remotos/ud05-juego/): quiz, parejas y caza de errores.
