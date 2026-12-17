---
title: "10 · Proyecto final"
weight: 100
bookToc: true
---

# 10 · Proyecto final: *Rutes de la Marina* en equipo

Es el momento de juntarlo todo. En grupos de tres vais a construir y publicar la web *Rutes de la Marina* trabajando como un equipo de verdad: incidencias, una rama por cambio, *pull requests* revisadas, conflictos resueltos, versiones etiquetadas y la web publicada en GitHub Pages. Es, en pequeño, lo que haréis en los proyectos del ciclo y en los cursos de especialización.

**Tiempo orientativo:** 6 horas (repartidas en una o dos semanas). **Lo que necesitas:** las unidades 1 a 9.

## Lo que tenéis que construir

```mermaid
flowchart LR
    I["Incidencias<br/>y tablero"] --> R["Ramas<br/>feature/n-..."]
    R --> PR["Pull requests<br/>con revisión"]
    PR --> CI["Comprobación<br/>automática"]
    CI --> M["main<br/>protegida"]
    M --> T["Etiquetas<br/>v1.0.0, v1.1.0"]
    M --> P["GitHub Pages<br/>la web publicada"]
```

| Pieza | Requisitos |
|---|---|
| **Repositorio** | En la cuenta de una persona (o en una organización de GitHub del grupo), público, con las otras dos como colaboradoras. README con descripción, captura y cómo contribuir; licencia (por ejemplo CC BY-SA 4.0 para los textos); `.gitignore` y `.gitattributes` |
| **Web** | HTML y CSS sin frameworks: una portada con la lista de rutas y **al menos 6 fichas de rutas** (2 por persona) con nombre, comarca, altura, duración, dificultad y una foto propia o con licencia libre (citada) |
| **Organización** | Una incidencia por tarea, asignada, con etiqueta, en un tablero de *Projects*; un hito `v1.0.0` |
| **Flujo** | GitHub Flow: nadie sube a `main`; cada cambio en una rama `feature/<n>-…` o `fix/<n>-…`, con una PR que cierra su incidencia |
| **Protección** | *Ruleset* en `main`: PR obligatoria, 1 aprobación, anular aprobaciones con commits nuevos, conversaciones resueltas, sin `push --force`; comprobación automática obligatoria |
| **Comprobación automática** | Un *workflow* de GitHub Actions que, en cada PR, falla si hay marcas de conflicto o si el HTML no es válido (unidad 8, sección 6) |
| **Hooks del equipo** | Carpeta `.githooks/` con un `pre-commit` que bloquee secretos y un `commit-msg` de commits convencionales; instrucciones en el README |
| **Versiones** | `v1.0.0` al publicar las 6 rutas, con *release* y notas; después, al menos una `v1.0.1` (arreglo) y una `v1.1.0` (algo nuevo, por ejemplo un filtro por dificultad) |
| **Publicación** | La web en GitHub Pages (*Settings → Pages → Deploy from a branch → `main` / `(root)`*), enlazada desde la descripción del repositorio |

## Fases

### Fase 1 · Preparar (1 h)

1. Una persona crea el repositorio con README y licencia, añade a las otras dos y crea la protección de `main`.
2. Cada persona clona, configura `core.hooksPath` y comprueba que un `push` directo a `main` se rechaza.
3. Entre todas, escribís las incidencias de la `v1.0.0` y las repartís en el tablero.

### Fase 2 · Construir la v1.0.0 (2 h)

1. Cada persona trabaja **solo en ramas** y abre una PR por incidencia. Cada PR la revisa otra persona del grupo, con al menos un comentario útil.
2. **Conflicto obligatorio**: las tres personas añadís vuestras rutas a la lista de la portada **a la vez** (en la misma zona de `index.html`). Fusionad las PR una a una y resolved los conflictos en las ramas que queden, desde la terminal.
3. Antes de abrir cada PR, limpiad la rama con `rebase -i` si tiene commits tipo «wip».
4. Cuando el hito esté completo: etiqueta `v1.0.0`, *release* con notas generadas y publicación en Pages.

### Fase 3 · Mantener (2 h)

1. Abrid una incidencia de error real o simulado (una altura mal, un enlace roto) y arregladlo con una rama `fix/…` → `v1.0.1`.
2. Añadid una funcionalidad nueva (filtro por dificultad, mapa, versión en valenciano…) → `v1.1.0`.
3. Una persona introduce sin avisar un error en un commit intermedio (por ejemplo, cambia el 112 del pie por otro número). Otra lo encuentra con `git bisect` y lo arregla con `git revert`.

### Fase 4 · Presentar (1 h)

Preparad una presentación de 5 minutos con el tablero, el dibujo de la historia (`git log --oneline --graph --all`), una PR con su revisión, el conflicto que resolvisteis y la web publicada.

## Entrega

- Enlace al repositorio y a la web publicada.
- Un fichero `MEMORIA.md` en el repositorio, en una PR como todo lo demás, con: reparto de tareas, enlaces a una PR revisada por cada persona, el conflicto que resolvisteis (antes y después), la salida de `git bisect` de la fase 3 y lo que haríais distinto.

## Rúbrica

| Criterio | Peso | Excelente | Suficiente |
|---|--:|---|---|
| Flujo de trabajo | 25 % | Todo entra por PR revisada que cierra su incidencia; ramas cortas y con buen nombre | La mayoría de cambios entran por PR |
| Historia | 20 % | Commits pequeños, convencionales y que explican el porqué; sin «wip» en `main` | Mensajes comprensibles |
| Colaboración y revisión | 20 % | Revisiones con comentarios útiles y sugerencias; conflictos resueltos correctamente | Cada PR tiene una aprobación |
| Protección y automatización | 15 % | *Ruleset*, *workflow* obligatorio y hooks compartidos funcionando | Rama protegida con PR obligatoria |
| Versiones y publicación | 10 % | Tres versiones semver con *releases* y notas; web publicada | `v1.0.0` y web publicada |
| Repositorio presentable y memoria | 10 % | README, licencia, `.gitignore` y memoria completos | README y memoria básicos |

> [!TIP]
> **Lo que más se nota al corregir** es el dibujo de la historia y la calidad de las revisiones. Una historia clara y unas PR bien explicadas dicen más de cómo trabajáis que cualquier otra cosa.

> [!WARNING]
> **Ningún secreto** en el repositorio, ni siquiera de prueba: si necesitáis una clave (por ejemplo, para un mapa), usad un `.env` ignorado y un `.env.example` con valores de mentira.

## Y después

Con este curso tienes la base para:

- entregar y colaborar en cualquier módulo que use GitHub,
- [Docker desde cero](https://lorenalresusta.github.io/Docker/) y [Kubernetes desde cero](https://lorenalresusta.github.io/Kubernetes/), donde guardarás `Dockerfile`, `compose.yaml` y manifiestos en Git,
- [Metodología DevOps](https://lorenalresusta.github.io/Metodologia-DevOps/) y [Flujos de integración continua](https://lorenalresusta.github.io/Integracion-Continua/), donde todo empieza con un `git push`.
