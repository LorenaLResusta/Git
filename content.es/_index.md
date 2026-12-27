---
title: "Git desde cero"
weight: 1
bookToc: true
---

# Git desde cero

Un curso **práctico y progresivo** para aprender Git sin haberlo usado nunca y terminar trabajando en equipo como se hace en una empresa: ramas, *pull requests*, revisión de código y resolución de conflictos. Es la base de casi todo lo que viene después: las prácticas que se entregan en un repositorio, **Implantación de aplicaciones web** y **Despliegue de aplicaciones web**, y los cursos de especialización de **Metodología DevOps** e **Integración continua**, donde Git es la herramienta central.

| | |
|---|---|
| **Para quién** | Alumnado de ASIR, DAM, DAW y cursos de especialización, y profesorado que quiera ponerse al día |
| **Qué necesitas saber** | Manejarte un poco en la terminal: moverte por carpetas, crear y editar un fichero de texto |
| **Duración orientativa** | 30 – 40 horas, a tu ritmo |
| **Entorno** | Git en tu equipo (Linux, Windows o macOS) y una cuenta gratuita de GitHub |
| **Hilo del curso** | *Rutes de la Marina*, una pequeña web de rutas de senderismo que mantienes con dos compañeros, Laia y Pere |

> [!TIP]
> **Cómo aprovechar el curso.** Git se aprende escribiendo órdenes y **mirando qué pasa** después de cada una. Ten siempre a mano `git status` y `git log --oneline --graph`: son tus ojos. Al final de cada unidad hay ejercicios con la **solución escondida**: inténtalo antes de abrirla.

## El camino

```mermaid
flowchart LR
    A["1 · Qué es Git<br/>e instalación"] --> B["2 · Primeros<br/>commits"]
    B --> C["3 · Historia y<br/>deshacer cambios"]
    C --> D["4 · Ramas<br/>y fusiones"]
    D --> E["5 · Repositorios<br/>remotos"]
    E --> F["6 · Trabajo en equipo:<br/>pull requests"]
    F --> G["7 · Reescribir<br/>la historia"]
    G --> H["8 · Herramientas:<br/>etiquetas, hooks, bisect"]
    H --> I["9 · Buenas prácticas<br/>y seguridad"]
    I --> J["10 · Proyecto final"]
```

## Unidades

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">3 h</span><h3>1 · Qué es Git</h3><p>El problema que resuelve, control de versiones distribuido, instalación, configuración y tu primer repositorio.</p><div class="sad-card-links"><a href="ud01-que-es-git/ud01-teoria/">Aprende</a> · <a href="ud01-que-es-git/ud01-practicas/">Practica</a> · <a href="ud01-que-es-git/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>2 · Primeros commits</h3><p>Las tres zonas (directorio de trabajo, área de preparación y repositorio), <code>add</code>, <code>commit</code>, <code>status</code>, <code>diff</code> y <code>.gitignore</code>.</p><div class="sad-card-links"><a href="ud02-primeros-commits/ud02-teoria/">Aprende</a> · <a href="ud02-primeros-commits/ud02-practicas/">Practica</a> · <a href="ud02-primeros-commits/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">3 h</span><h3>3 · Historia y deshacer</h3><p>Leer la historia con <code>log</code> y <code>show</code>, volver atrás con <code>restore</code>, <code>reset</code>, <code>revert</code> y <code>--amend</code> sin perder trabajo.</p><div class="sad-card-links"><a href="ud03-historia/ud03-teoria/">Aprende</a> · <a href="ud03-historia/ud03-practicas/">Practica</a> · <a href="ud03-historia/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">5 h</span><h3>4 · Ramas y fusiones</h3><p>Qué es de verdad una rama, crear y cambiar de rama, fusión rápida y de tres vías, y resolver tu primer conflicto.</p><div class="sad-card-links"><a href="ud04-ramas/ud04-teoria/">Aprende</a> · <a href="ud04-ramas/ud04-practicas/">Practica</a> · <a href="ud04-ramas/ud04-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>5 · Repositorios remotos</h3><p>GitHub, claves SSH, <code>clone</code>, <code>push</code>, <code>fetch</code> y <code>pull</code>, ramas de seguimiento y qué hacer cuando el servidor rechaza tu <code>push</code>.</p><div class="sad-card-links"><a href="ud05-remotos/ud05-teoria/">Aprende</a> · <a href="ud05-remotos/ud05-practicas/">Practica</a> · <a href="ud05-remotos/ud05-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">5 h</span><h3>6 · Trabajo en equipo</h3><p>GitHub Flow, <em>pull requests</em>, revisión de código, <em>forks</em>, ramas protegidas e incidencias. Conflictos entre compañeros.</p><div class="sad-card-links"><a href="ud06-equipo/ud06-teoria/">Aprende</a> · <a href="ud06-equipo/ud06-practicas/">Practica</a> · <a href="ud06-equipo/ud06-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>7 · Reescribir la historia</h3><p><code>rebase</code> e interactivo, <code>cherry-pick</code>, <code>stash</code> y <code>reflog</code>, la red de seguridad que lo recupera casi todo.</p><div class="sad-card-links"><a href="ud07-reescribir/ud07-teoria/">Aprende</a> · <a href="ud07-reescribir/ud07-practicas/">Practica</a> · <a href="ud07-reescribir/ud07-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>8 · Herramientas</h3><p>Etiquetas y versiones semánticas, <em>hooks</em>, <code>bisect</code> para cazar errores, <code>blame</code>, alias y <code>.gitattributes</code>.</p><div class="sad-card-links"><a href="ud08-herramientas/ud08-teoria/">Aprende</a> · <a href="ud08-herramientas/ud08-practicas/">Practica</a> · <a href="ud08-herramientas/ud08-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">3 h</span><h3>9 · Buenas prácticas y seguridad</h3><p>Buenos mensajes y commits pequeños, modelos de ramas, secretos que nunca deben subirse, commits firmados y ficheros grandes.</p><div class="sad-card-links"><a href="ud09-buenas-practicas/ud09-teoria/">Aprende</a> · <a href="ud09-buenas-practicas/ud09-practicas/">Practica</a> · <a href="ud09-buenas-practicas/ud09-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">6 h</span><h3>10 · Proyecto final</h3><p>Publica <em>Rutes de la Marina</em> en equipo con GitHub Flow: ramas protegidas, revisiones, conflictos, una versión etiquetada y la web en GitHub Pages.</p><div class="sad-card-links"><a href="ud10-proyecto/">Empezar</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Material de consulta

- [Cómo usar el curso](/guia/como-usar/) · [Preparar el entorno](/guia/entorno/)
- [Para qué te sirve en cada asignatura](/guia/asignaturas/)
- [Chuleta de órdenes](/guia/chuleta/) · [Glosario](/guia/glosario/)
- Otros cursos de apoyo: [Docker desde cero](https://lorenalresusta.github.io/Docker/) · [Kubernetes desde cero](https://lorenalresusta.github.io/Kubernetes/)

## Convenciones

> [!NOTE]
> Las órdenes se escriben **sin el símbolo del sistema** (`$`) para que puedas copiarlas. La salida, cuando se muestra, va en un bloque aparte. Los identificadores de commit (`3f9c2a1`) serán distintos en tu equipo, porque dependen del autor y de la fecha: eso es normal.

> [!WARNING]
> Las cajas de **Atención** avisan de errores típicos. Las de **Peligro** (en rojo) avisan de órdenes que pueden **hacer desaparecer trabajo**, como `git reset --hard` o `git push --force`: léelas dos veces.
