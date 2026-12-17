---
title: "Para qué te sirve"
weight: 30
---

# Para qué te sirve en cada asignatura

Git no es una asignatura del ciclo, pero aparece en casi todas: para entregar prácticas, para desplegar una web, para guardar la configuración de un servidor o para colaborar en el proyecto final.

| Asignatura | Para qué usa Git | Unidades del curso que necesitas |
|---|---|---|
| Entornos de desarrollo (1.º DAM y DAW) | Control de versiones desde el IDE, ramas y repositorios remotos | 1 – 6 |
| Cualquier módulo con entregas en GitHub | Clonar el enunciado, hacer commits y entregar con `push` o con una *pull request* | 1, 2, 5 y 6 |
| [Implantación de aplicaciones web](https://lorenalresusta.github.io/IAW/) (2.º ASIR) | Desplegar aplicaciones desde un repositorio y guardar ficheros de configuración | 1 – 5 |
| [Gestión de bases de datos](https://lorenalresusta.github.io/GBD/) y [Bases de datos](https://lorenalresusta.github.io/BBDD/) (1.º) | Guardar los scripts SQL con su historia y comparar versiones | 1 – 3 |
| [Metodología DevOps](https://lorenalresusta.github.io/Metodologia-DevOps/) (especialización) | Repositorios de equipo, flujos de ramas, protección del código e infraestructura como código | Todo el curso (sobre todo 6, 8 y 9) |
| [Flujos de integración continua](https://lorenalresusta.github.io/Integracion-Continua/) (especialización) | Ramas estables, *pull requests*, *hooks*, etiquetas de versión y GitHub Actions | Todo el curso |
| [Despliegue de contenedores](https://lorenalresusta.github.io/Despliegue-Contenedores/) y [Mantenimiento](https://lorenalresusta.github.io/Mantenimiento-Contenedores/) (especialización) | Ficheros `Dockerfile`, `compose.yaml` y manifiestos de Kubernetes versionados | 1 – 6 |

```mermaid
flowchart LR
    G["Curso de Git"] --> ENT["Entregas en GitHub<br/>todos los módulos"]
    G --> IAW["IAW · Despliegue<br/>webs desde un repositorio"]
    G --> DVO["Metodología DevOps<br/>repositorios de equipo"]
    DVO --> CI["Integración continua<br/>pipelines y rama estable"]
    G --> D["Curso de Docker"]
    D --> K["Curso de Kubernetes"]
```

> [!TIP]
> Si solo tienes una semana antes de empezar a entregar prácticas en GitHub, haz las unidades **1, 2, 5 y 6**. Antes de los cursos de especialización, haz el curso entero: allí se da por sabido.
