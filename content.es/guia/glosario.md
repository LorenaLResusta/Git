---
title: "Glosario"
weight: 50
---

# Glosario

| Término | En una línea |
|---|---|
| **Repositorio** | La carpeta del proyecto más su historia completa, guardada en la carpeta oculta `.git` |
| **Commit** | Una foto del proyecto en un momento, con autor, fecha, mensaje y un enlace a la foto anterior |
| **Hash** | El identificador de un commit (`9070ede…`), calculado a partir de su contenido: si algo cambia, cambia el hash |
| **Directorio de trabajo** | Los ficheros que ves y editas en la carpeta del proyecto |
| **Área de preparación** (*staging*, índice) | La «caja» donde preparas lo que irá en el próximo commit, con `git add` |
| **Rama** (*branch*) | Una etiqueta móvil que apunta a un commit y avanza sola con cada commit nuevo |
| **HEAD** | La etiqueta que dice dónde estás: normalmente apunta a la rama actual |
| **HEAD separado** (*detached HEAD*) | Estás en un commit concreto, no en una rama: lo que hagas no avanza ninguna rama |
| **Fusión** (*merge*) | Juntar el trabajo de dos ramas. Puede ser **rápida** (*fast-forward*) o crear un **commit de fusión** |
| **Conflicto** | Las dos ramas cambiaron las mismas líneas y Git no sabe con cuál quedarse: decides tú |
| **Rebase** | Volver a aplicar tus commits encima de otra base, como si hubieras empezado más tarde. Crea commits nuevos |
| **Remoto** | Otro repositorio con el que te sincronizas, normalmente en GitHub. El principal se llama `origin` |
| **Rama de seguimiento** | La copia local de una rama remota (`origin/main`), que se actualiza con `fetch` |
| **Push / Fetch / Pull** | Subir tus commits / traer los del remoto sin tocar tus ramas / traerlos y fusionarlos |
| **Clonar** | Copiar un repositorio remoto entero, con toda su historia |
| **Fork** | Tu copia en GitHub de un repositorio ajeno, para proponer cambios sin tener permiso de escritura |
| **Pull request** (PR) | Una petición para fusionar una rama en otra, con revisión y comentarios. En GitLab, *merge request* |
| **Rama protegida** | Rama a la que no se puede subir directamente: hace falta una PR aprobada y con las comprobaciones en verde |
| **Etiqueta** (*tag*) | Un nombre fijo para un commit, normalmente una versión (`v1.2.0`) |
| **Stash** | Un cajón donde guardar cambios a medias para dejar limpio el directorio de trabajo |
| **Cherry-pick** | Copiar un commit concreto de otra rama a la actual |
| **Reflog** | El diario de dónde ha estado HEAD: permite recuperar commits «perdidos» |
| **Hook** | Un script que Git ejecuta solo en ciertos momentos, por ejemplo antes de cada commit |
| **Bisect** | Búsqueda binaria en la historia para encontrar el commit que introdujo un error |
| **`.gitignore`** | Lista de ficheros que Git no debe vigilar: compilados, dependencias, secretos |
| **GitHub Flow** | Modelo de trabajo con una rama `main` siempre publicable y una rama corta por cambio, que entra con PR |
