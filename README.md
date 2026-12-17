# Git desde cero

Curso práctico y progresivo de **Git** para aprender sin haberlo usado nunca y terminar trabajando en equipo con ramas, *pull requests*, revisión de código y resolución de conflictos. Es la base de las entregas en GitHub de los ciclos y de los cursos de especialización de Metodología DevOps e Integración continua. Sitio estático con [Hugo](https://gohugo.io/) y el tema [hugo-book](https://github.com/alex-shpak/hugo-book), con la misma estructura que el resto de repositorios de apuntes.

Publicado en GitHub Pages: <https://lorenalresusta.github.io/Git/> · Otros cursos de apoyo: [Docker desde cero](https://lorenalresusta.github.io/Docker/) · [Kubernetes desde cero](https://lorenalresusta.github.io/Kubernetes/).

## Estructura

```text
content.es/
├── _index.md                    portada y camino del curso
├── guia/                        cómo usar el curso, entorno, asignaturas, chuleta y glosario
├── ud01-que-es-git/             _index · ud01-teoria (Aprende) · ud01-practicas (Practica)
├── ud02-primeros-commits/
├── ud03-historia/
├── ud04-ramas/
├── ud05-remotos/
├── ud06-equipo/
├── ud07-reescribir/
├── ud08-herramientas/
├── ud09-buenas-practicas/
└── ud10-proyecto/               proyecto final en equipo
layouts/_shortcodes/             practica, quiz, descarga, figura, sw, sabias, caso
```

## Compilar en local

```bash
git clone --recurse-submodules <url-del-repositorio>
hugo server
```
