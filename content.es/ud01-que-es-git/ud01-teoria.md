---
title: "1 · Aprende"
weight: 1
bookToc: true
---

# 1 · Qué es Git

## Lo que vas a aprender

- Qué problema resuelve un **sistema de control de versiones**.
- La diferencia entre un sistema **centralizado** y uno **distribuido** como Git.
- Qué es un **repositorio** y un **commit**.
- La diferencia entre **Git** y **GitHub**.
- Instalar y **configurar** Git, y crear tu primer repositorio.

---

## 1. El problema: `trabajo_final_v3_AHORA_SI.zip`

Seguro que lo has visto, o lo has hecho:

```text
rutes/
├── index.html
├── index_viejo.html
├── index_bueno.html
├── index_bueno_laia.html
├── index_FINAL.html
└── index_FINAL_2_corregido_pere.html
```

{{< ilustra id="ud01-versiones" alt="Sin Git, una carpeta con cinco copias del trabajo con nombres como final y final de verdad, sin saber qué cambia entre ellas. Con Git, una sola carpeta y una historia ordenada con fecha, autor y motivo." pie="Las mismas versiones: un montón de copias o una historia ordenada." >}}

Tres personas trabajan en la misma web y se pasan los ficheros por correo o por un USB. Al cabo de una semana nadie sabe:

- **cuál es la versión buena**,
- **quién cambió qué** y **por qué**,
- cómo **volver** a como estaba el martes, antes de que se rompiera,
- cómo **juntar** lo que hizo Laia con lo que hizo Pere sin perder nada.

Un **sistema de control de versiones** (VCS, *Version Control System*) resuelve exactamente eso. Guarda cada versión del proyecto con su autor, fecha y explicación, permite volver a cualquiera de ellas y ayuda a juntar el trabajo de varias personas.

> [!TIP]
> **Una comparación.** Piensa en el historial de cambios de un documento de Google Docs, pero para una carpeta entera, con explicaciones escritas por las personas y la posibilidad de abrir «líneas paralelas» de trabajo que luego se juntan.

---

## 2. Centralizado frente a distribuido

| | Centralizado (Subversion, CVS) | Distribuido (Git, Mercurial) |
|---|---|---|
| Dónde está la historia | Solo en el servidor | En el servidor **y en el equipo de cada persona** |
| Trabajar sin red | No puedes guardar versiones | Puedes hacer commits, ver la historia, crear ramas… |
| Si el servidor se rompe | Se pierde la historia (si no hay copia) | Cualquier copia tiene la historia completa |
| Velocidad | Cada operación va por la red | Casi todo es local e instantáneo |

```mermaid
flowchart TB
    subgraph C ["Centralizado"]
      S1[("Servidor<br/>historia completa")]
      S1 --- A1["Laia<br/>solo ficheros"]
      S1 --- B1["Pere<br/>solo ficheros"]
    end
    subgraph D ["Distribuido (Git)"]
      S2[("GitHub<br/>historia completa")]
      S2 --- A2[("Laia<br/>historia completa")]
      S2 --- B2[("Pere<br/>historia completa")]
    end
```

Git se usa hoy en casi todos los proyectos de software, desde el núcleo Linux hasta el código de Windows. En la encuesta anual de Stack Overflow, más del 90 % de los desarrolladores dicen usarlo.

{{< animacion titulo="Centralizado frente a distribuido" alto="230" >}}
nodos:
  - {id: srv, x: 320, y: 50, t: "Servidor", sub: "toda la historia", forma: cilindro, w: 130, h: 60, c: 4}
  - {id: p1, x: 120, y: 180, t: "Laia", sub: "solo la última versión", forma: pc, w: 150, h: 62, c: 1}
  - {id: p2, x: 320, y: 180, t: "Pere", sub: "solo la última versión", forma: pc, w: 150, h: 62, c: 1}
  - {id: p3, x: 520, y: 180, t: "Tú", sub: "solo la última versión", forma: pc, w: 150, h: 62, c: 1}
flechas:
  - {id: f1, de: p1, a: srv, sin: true}
  - {id: f2, de: p2, a: srv, sin: true}
  - {id: f3, de: p3, a: srv, sin: true}
pasos:
  - texto: "**Centralizado** (como SVN): la historia vive solo en el servidor. Cada persona tiene únicamente la versión con la que trabaja."
    mostrar: [srv, p1, p2, p3, f1, f2, f3]
    viaje: [{de: srv, a: p1, t: "v3"}, {de: srv, a: p2, t: "v3"}, {de: srv, a: p3, t: "v3"}]
  - texto: "Para guardar una versión o ver una antigua hay que hablar con el servidor. Si se cae o no hay red, **nadie puede hacer commits**."
    cambiar: {srv: {t: "Servidor caído", sub: "sin servicio"}}
    resaltar: [srv]
  - texto: "**Distribuido** (Git): al clonar, cada persona se lleva **toda la historia**. Commits, ramas y `git log` funcionan sin red."
    cambiar: {srv: {t: "GitHub", sub: "una copia más"}, p1: {sub: "historia completa"}, p2: {sub: "historia completa"}, p3: {sub: "historia completa"}}
    resaltar: [p1, p2, p3]
  - texto: "El servidor solo sirve para **compartir**: subes tus commits con `push` y traes los de los demás con `pull`. Si se pierde, cualquier clon lo recupera."
    viaje: [{de: p3, a: srv, t: "push", c: 2}, {de: srv, a: p1, t: "pull", c: 3, tras: 900}]
{{< /animacion >}}

---

## 3. Qué guarda Git: fotos, no diferencias

Cada vez que guardas una versión haces un **commit**. Un commit es una **foto completa** del proyecto en ese momento, más estos datos:

| Dato | Ejemplo |
|---|---|
| Identificador (*hash*) | `9070ede6c1…` (40 caracteres hexadecimales; se suelen mostrar los 7 primeros) |
| Autor y fecha | `Laia Ferrer <laia@example.com>`, 15/09/2026 10:00 |
| Mensaje | «Añade la portada» |
| Padre | El commit anterior |

Git es listo: si un fichero no ha cambiado, no lo vuelve a guardar, sino que apunta al que ya tenía. Por eso un repositorio con miles de commits suele ocupar poco.

```mermaid
flowchart RL
    C3["c53dfb0<br/>Añade el Montgó"] --> C2["0b42cd0<br/>Añade la portada"] --> C1["9070ede<br/>Añade el README"]
```

Las flechas van **hacia atrás**: cada commit sabe quién es su padre, pero no quiénes serán sus hijos. Esta cadena es la **historia** del proyecto.

> [!NOTE]
> **El hash es una huella digital.** Se calcula a partir del contenido, el autor, la fecha y el padre. Si alguien cambiara una sola letra de un commit antiguo, su hash cambiaría, y también el de todos los que vienen detrás. Por eso la historia de Git es muy difícil de falsificar sin que se note.

---

## 4. Git no es GitHub

| | Git | GitHub (y GitLab, Bitbucket, Gitea…) |
|---|---|---|
| Qué es | Un **programa** que instalas en tu equipo | Un **servicio web** que guarda repositorios de Git |
| Funciona sin Internet | Sí | No |
| Quién lo hace | Proyecto libre (creado por Linus Torvalds en 2005) | Empresas (GitHub es de Microsoft) o software libre que instalas tú (Gitea, GitLab CE) |
| Qué añade | Versiones, ramas, fusiones | Un lugar común para compartir, *pull requests*, incidencias, revisiones, automatización (Actions), web gratis (Pages) |

{{< ilustra id="ud01-git-github" alt="Git es el programa que está en tu ordenador y guarda la historia. GitHub es una web que aloja copias de repositorios Git y añade incidencias y pull requests. Git funciona sin conexión y sin GitHub." pie="Git trabaja en tu equipo; GitHub es un sitio donde dejar una copia y colaborar." >}}

Puedes usar Git toda la vida sin GitHub. Pero para trabajar en equipo necesitas un repositorio que todos puedan alcanzar, y ahí entran estos servicios. En las unidades 1 a 4 trabajarás solo en tu equipo; en la 5 subirás tu repositorio a GitHub.

---

## 5. Configurar Git

Antes del primer commit, dile a Git quién eres. Si seguiste la página [Preparar el entorno](/guia/entorno/), ya lo tienes:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-usuario@users.noreply.github.com"
git config --global init.defaultBranch main
```

La configuración tiene tres niveles; el más concreto gana:

| Nivel | Opción | Dónde se guarda | Para qué |
|---|---|---|---|
| Sistema | `--system` | `/etc/gitconfig` | Para todos los usuarios del equipo |
| Usuario | `--global` | `~/.gitconfig` | Tus preferencias, en todos tus proyectos |
| Repositorio | `--local` (por defecto) | `.git/config` | Solo este proyecto. Útil, por ejemplo, para usar el correo del centro en los repos de clase |

```bash
git config --list --show-origin      # todo, y de qué fichero viene
git config user.email                # el valor que se usará aquí
```

> [!TIP]
> **Comprueba quién eres antes de empezar.** En un ordenador compartido, `git config user.name` puede dar el nombre de otra persona. Mirarlo cuesta dos segundos; corregir los autores después, mucho más.

---

## 6. Tu primer repositorio

Un **repositorio** es una carpeta normal en la que Git guarda, en una subcarpeta oculta llamada `.git`, toda la historia.

> [!TIP]
> **Pruébalo.** Crea la carpeta del proyecto del curso y conviértela en repositorio:

```bash
mkdir rutes && cd rutes
git init
```

```text
Initialized empty Git repository in /home/alumno/rutes/.git/
```

```bash
ls -a
git status
```

```text
.  ..  .git
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

`git status` es la orden que más vas a usar: dice en qué rama estás y qué ha cambiado. Ahora mismo, nada.

### Qué hay dentro de `.git`

```bash
ls .git
```

```text
HEAD  branches  config  description  hooks  info  objects  refs
```

| Elemento | Qué guarda |
|---|---|
| `objects/` | Todos los ficheros, carpetas y commits, comprimidos y nombrados por su hash |
| `refs/` | Las ramas y etiquetas: ficheros de texto que contienen un hash |
| `HEAD` | Dónde estás ahora (`ref: refs/heads/main`) |
| `config` | La configuración de este repositorio |
| `hooks/` | Scripts que se ejecutan solos en ciertos momentos (unidad 8) |

> [!CAUTION]
> **No borres ni edites a mano la carpeta `.git`.** Si la borras, la carpeta vuelve a ser normal y **pierdes toda la historia**. Y si haces `git init` en tu carpeta personal por error, Git vigilará todos tus ficheros: borra solo ese `.git` (`rm -rf ~/.git`) con mucho cuidado.

---

## 7. Pedir ayuda

| Orden | Qué muestra |
|---|---|
| `git help` | Las órdenes más comunes |
| `git help commit` | El manual completo de `commit` |
| `git commit -h` | Un resumen corto de opciones, en la terminal |

El libro **Pro Git**, gratuito y traducido al castellano, está en <https://git-scm.com/book/es/v2>. Es la referencia que usa casi todo el mundo.

---

## 8. Resumen

1. Un sistema de control de versiones guarda cada versión con autor, fecha y motivo, y permite volver atrás y juntar trabajo.
2. Git es **distribuido**: cada copia tiene la historia completa y casi todo funciona sin red.
3. Un **commit** es una foto del proyecto con un hash único y un enlace a su padre.
4. **Git** es el programa; **GitHub** es un servicio para compartir repositorios.
5. `git init` crea la carpeta `.git`, que contiene toda la historia: no la toques.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué ventaja tiene un sistema distribuido como Git frente a uno centralizado?"
  options: ["Que no necesita servidor nunca", "Que cada copia tiene la historia completa y puedes hacer commits sin red", "Que los ficheros ocupan menos", "Que no hay conflictos"]
  answer: 1
  explain: "Cada clon es una copia completa. Puedes trabajar sin conexión y, si el servidor se pierde, cualquier copia sirve para recuperarlo."
- q: "¿Qué es un commit?"
  options: ["Un fichero de copia de seguridad", "Una foto del proyecto con autor, fecha, mensaje y enlace al commit anterior", "Una rama", "La subida de ficheros a GitHub"]
  answer: 1
  explain: "Un commit guarda el estado de todo el proyecto y sus metadatos. Subir a GitHub es otra cosa (`push`)."
- q: "¿Qué pasa si borras la carpeta `.git`?"
  options: ["Nada, se regenera", "Se pierden los ficheros del proyecto", "Se pierde toda la historia, pero los ficheros actuales se quedan", "Se sube todo a GitHub"]
  answer: 2
  explain: "La historia vive en `.git`. Los ficheros que ves se quedan, pero ya no hay versiones a las que volver."
- q: "Quieres usar el correo del instituto solo en un repositorio. ¿Qué orden usas dentro de él?"
  options: ["`git config --global user.email ...`", "`git config user.email ...`", "`git config --system user.email ...`", "`git init --email ...`"]
  answer: 1
  explain: "Sin opción, `git config` escribe en `.git/config`, que solo afecta a ese repositorio y tiene prioridad sobre `--global`."
- q: "¿Cuál de estas afirmaciones es correcta?"
  options: ["GitHub es una versión de Git con ventanas", "Git necesita GitHub para funcionar", "Git es un programa; GitHub es un servicio que aloja repositorios de Git", "Git y GitHub son de la misma empresa desde 2005"]
  answer: 2
  explain: "Git es software libre y funciona solo. GitHub, GitLab o Gitea son servicios para compartir repositorios."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Metodología DevOps · UD04 · 2. Git y los flujos de ramas](https://lorenalresusta.github.io/Metodologia-DevOps/ud04-repositorios/ud04-teoria/#2-git-y-los-flujos-de-ramas) parte de aquí y elige un servicio de repositorios para todo un equipo.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-que-es-git/ud01-juego/): quiz, parejas y caza de errores.
