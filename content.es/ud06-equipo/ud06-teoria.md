---
title: "6 · Aprende"
weight: 1
bookToc: true
---

# 6 · Trabajo en equipo

## Lo que vas a aprender

- El modelo de trabajo **GitHub Flow**.
- Organizar el trabajo con **incidencias** (*issues*).
- Proponer cambios con una **pull request** y **revisar** las de los demás.
- Las tres formas de fusionar una PR.
- **Proteger** la rama `main`.
- Contribuir a un proyecto ajeno con un **fork**.

---

## 1. GitHub Flow

Cuando varias personas suben directamente a `main`, tarde o temprano alguien sube algo roto y todos se lo descargan. **GitHub Flow** es el modelo más sencillo para evitarlo, y el que usan muchísimos equipos:

```mermaid
flowchart LR
    A["1 · Rama nueva<br/>desde main"] --> B["2 · Commits"]
    B --> C["3 · Push y<br/>pull request"]
    C --> D["4 · Revisión y<br/>comprobaciones"]
    D -- "cambios pedidos" --> B
    D --> E["5 · Fusión en main"]
    E --> F["6 · Borrar la rama<br/>y publicar"]
```

Las reglas:

1. **`main` siempre funciona** y se puede publicar en cualquier momento.
2. Cada cambio, por pequeño que sea, se hace en una **rama nueva** creada desde `main`, con un nombre que diga qué hace.
3. Cuando quieres opinión o has terminado, abres una **pull request**.
4. Alguien **revisa** el cambio; si hay comprobaciones automáticas, deben pasar.
5. Se **fusiona** en `main` y se borra la rama.

Ramas **cortas** (horas o pocos días) y PR **pequeñas**: son más fáciles de revisar y dan menos conflictos.

{{< animacion titulo="GitHub Flow en cinco pasos" alto="220" >}}
nodos:
  - {id: c1, x: 70, y: 60, t: "v1", forma: circulo, c: 1}
  - {id: b1, x: 210, y: 160, t: "1", forma: circulo, c: 3}
  - {id: b2, x: 330, y: 160, t: "2", forma: circulo, c: 3}
  - {id: pr, x: 480, y: 160, t: "Pull request", sub: "revisión + pruebas", w: 150, h: 54, c: 5}
  - {id: m, x: 570, y: 60, t: "v2", forma: circulo, c: 2}
  - {id: main, x: 70, y: 18, t: "main", forma: etiqueta, c: 2}
  - {id: rama, x: 270, y: 205, t: "mapa-rutas", forma: etiqueta, c: 3}
flechas:
  - {id: f1, de: b1, a: c1}
  - {id: f2, de: b2, a: b1}
  - {id: f3, de: b2, a: pr, discont: true}
  - {id: f4, de: m, a: c1}
  - {id: f5, de: m, a: b2}
pasos:
  - texto: "`main` siempre funciona y se puede publicar."
    mostrar: [c1, main]
  - texto: "Para cada tarea, una **rama** con nombre claro desde `main`, y commits pequeños en ella."
    mostrar: [b1, b2, f1, f2, rama]
    resaltar: [rama]
  - texto: "Subes la rama y abres una **pull request**: el equipo revisa el código y GitHub Actions pasa las pruebas."
    mostrar: [pr, f3]
    resaltar: [pr]
    viaje: [{de: b2, a: pr, t: "push", c: 3}]
  - texto: "Con la aprobación y las pruebas en verde, se **fusiona** en `main`."
    mostrar: [m, f4, f5]
    mover: {main: [570, 18]}
    resaltar: [m]
  - texto: "Se **borra la rama** y se publica. La siguiente tarea vuelve a empezar desde el `main` actualizado."
    ocultar: [rama, pr, f3]
{{< /animacion >}}

---

## 2. Incidencias: qué hay que hacer

Antes de programar, conviene apuntar el trabajo. En GitHub, cada tarea, error o idea es una **incidencia** (*issue*) con número, descripción, responsable y etiquetas.

| Campo | Ejemplo |
|---|---|
| Título | `El enlace del Cavall Verd da error 404` |
| Descripción | Qué pasa, cómo reproducirlo, qué debería pasar |
| Asignada a | Pere |
| Etiquetas | `bug`, `ruta` |
| Hito | `v1.0 · Publicación` |

Las incidencias se enlazan con el código: si un commit o una PR dice **`Closes #12`** (o `Fixes #12`), al fusionarse en `main` la incidencia 12 se cierra sola. Con **Projects** puedes ver las incidencias en un tablero *kanban* (Por hacer · En curso · Hecho), como en la asignatura de Metodología DevOps.

---

## 3. La pull request

Una **pull request** (PR) es una propuesta: «he hecho estos commits en esta rama; ¿los fusionamos en `main`?». En GitLab se llama *merge request*. No es una orden de Git, sino una función de GitHub, con su propia página donde se ve:

- la **conversación**: descripción y comentarios,
- los **commits** de la rama,
- los **ficheros cambiados**, con el diff y comentarios línea a línea,
- el estado de las **comprobaciones** automáticas (unidad 8 y curso de Integración continua),
- si **se puede fusionar** sin conflictos.

### Abrir una PR

```bash
git switch -c fix/12-enlace-cavall-verd
# ... arreglas el enlace ...
git commit -am "Corrige el enlace a la ruta del Cavall Verd"
git push -u origin fix/12-enlace-cavall-verd
```

```text
remote: Create a pull request for 'fix/12-enlace-cavall-verd' on GitHub by visiting:
remote:      https://github.com/marta-llorca/rutes/pull/new/fix/12-enlace-cavall-verd
```

En la página de GitHub elige **base: `main`** y **compare: tu rama**, y escribe una buena descripción:

```markdown
## Qué cambia
El enlace de la portada apuntaba a `cavall_verd.html` y el fichero se llama `cavall-verd.html`.

## Cómo probarlo
Abre `index.html` y pulsa en «Cavall Verd»: debe abrir la ficha.

Closes #12
```

> [!TIP]
> **PR en borrador.** Si quieres enseñar algo a medias para pedir opinión, abre la PR como *Draft*. Nadie la fusionará hasta que la marques como *Ready for review*.

### Seguir trabajando en una PR

Una PR **sigue a la rama**, no a unos commits concretos. Si te piden cambios, haz más commits en la misma rama y `git push`: aparecen solos en la PR. No hace falta abrir otra.

> [!TIP]
> **La prueba de los diez minutos.** Si tu PR no se puede revisar en diez minutos, pártela en dos. Te la aprobarán antes y con mejores comentarios.

---

## 4. Revisar código

Revisar no es buscar culpables: es la mejor forma de aprender del código de los demás y de que dos personas conozcan cada parte del proyecto. En la pestaña **Files changed** puedes comentar cualquier línea y, al terminar, enviar la revisión con una de tres opciones:

| Opción | Cuándo |
|---|---|
| **Comment** | Comentarios o preguntas, sin aprobar ni bloquear |
| **Approve** | Está bien: se puede fusionar |
| **Request changes** | Hay que cambiar algo antes de fusionar |

Buenas costumbres al revisar:

- Pregunta en lugar de ordenar: «¿Qué pasa si la ruta no tiene foto?» mejor que «Esto está mal».
- Distingue lo importante de las preferencias (muchos equipos marcan estas últimas con `nit:`, de *nitpick*).
- Usa **sugerencias** (botón ±) para proponer el cambio exacto; el autor lo acepta con un clic.
- Revisa pronto: una PR esperando tres días bloquea a un compañero.

Y al recibir una revisión: los comentarios son sobre el código, no sobre ti. Responde, cambia o explica por qué no, y marca cada conversación como resuelta.

---

## 5. Fusionar la PR

GitHub ofrece tres botones; el equipo decide cuáles permite:

| Botón | Qué hace | Historia en `main` |
|---|---|---|
| **Create a merge commit** | Fusión de tres vías con `--no-ff` | Se ven todos los commits de la rama y un commit de fusión |
| **Squash and merge** | Junta todos los commits de la PR en **uno** | Un commit por PR, limpio. Se pierden los commits intermedios |
| **Rebase and merge** | Copia los commits de la rama encima de `main`, uno a uno | Línea recta, con todos los commits |

```mermaid
gitGraph
    commit id: "A"
    branch fix
    commit id: "intento 1"
    commit id: "arregla errata"
    commit id: "por fin"
    checkout main
    commit id: "B"
    merge fix id: "Merge PR #13"
```

Con *Squash and merge*, esos tres commits («intento 1», «arregla errata», «por fin») serían uno solo en `main`: «Corrige el enlace del Cavall Verd (#13)». Muchos equipos lo prefieren por eso.

Después de fusionar, GitHub ofrece **Delete branch**. Bórrala, y en tu equipo:

```bash
git switch main
git pull
git branch -d fix/12-enlace-cavall-verd      # con squash, usa -D: Git no reconoce los commits
git fetch --prune
```

### Conflictos en una PR

Si mientras tu PR esperaba alguien fusionó algo que toca las mismas líneas, GitHub dirá *This branch has conflicts that must be resolved*. Arréglalo **en tu rama**:

```bash
git switch fix/12-enlace-cavall-verd
git pull origin main           # trae main a tu rama → conflicto
# resuelve como en la unidad 4
git add index.html && git commit --no-edit
git push                       # la PR se actualiza y ya se puede fusionar
```

---

## 6. Proteger `main`

Las buenas intenciones no bastan: un viernes a última hora alguien hará `git push` a `main`. Por eso GitHub permite **reglas de protección** (*Settings → Rules → Rulesets*, o *Branches* en la vista clásica):

| Regla | Efecto |
|---|---|
| *Require a pull request before merging* | Nadie sube directamente a `main`: todo entra por PR |
| *Required approvals: 1* | Hace falta al menos una aprobación de otra persona |
| *Dismiss stale approvals* | Si se suben commits nuevos, la aprobación se anula |
| *Require status checks to pass* | Las comprobaciones automáticas (tests, *linter*) deben estar en verde |
| *Require conversation resolution* | Todos los comentarios deben estar resueltos |
| *Block force pushes* | Nadie puede reescribir la historia de `main` |

Con estas reglas, un `push` directo a `main` se rechaza:

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

Además, un fichero **`CODEOWNERS`** asigna revisores automáticos por carpeta (por ejemplo, Laia revisa todo lo que toque `css/`).

---

## 7. Forks: contribuir sin permiso de escritura

Para colaborar en el repositorio de un compañero, él te añade como **colaborador** (*Settings → Collaborators*) y trabajas como hasta ahora. Pero en un proyecto ajeno (una librería de software libre, los apuntes de una profesora) no tienes permiso para crear ramas. La solución es un **fork**: tu propia copia del repositorio en GitHub.

```mermaid
flowchart LR
    U[("upstream<br/>profe/apuntes")] -- "1 · Fork" --> F[("origin<br/>tu-usuario/apuntes")]
    F -- "2 · clone" --> L[("Tu equipo")]
    L -- "3 · push de tu rama" --> F
    F -- "4 · pull request" --> U
    U -- "5 · fetch upstream" --> L
```

```bash
git clone git@github.com:tu-usuario/apuntes.git
cd apuntes
git remote add upstream https://github.com/profe/apuntes.git
git switch -c corrige-errata-tema3
# ... commit ...
git push -u origin corrige-errata-tema3
# en GitHub: Contribute → Open pull request (hacia profe/apuntes)
```

Para mantener tu fork al día con el original:

```bash
git switch main
git fetch upstream
git merge upstream/main
git push
```

(O con el botón **Sync fork** de GitHub.)

> [!NOTE]
> **Antes de contribuir a un proyecto de software libre**, lee su `CONTRIBUTING.md`: suele explicar cómo nombrar las ramas, qué pruebas pasar y si hay que abrir antes una incidencia. Y busca incidencias con la etiqueta `good first issue`, pensadas para quien empieza.

---

## 8. Resumen

1. **GitHub Flow**: `main` siempre funciona; una rama corta por cambio; todo entra por PR revisada.
2. Las **incidencias** organizan el trabajo; `Closes #12` las cierra al fusionar.
3. Una **PR** sigue a su rama: para cambiarla, más commits y `push`.
4. Revisa con respeto y pronto: *Comment*, *Approve* o *Request changes*.
5. Fusión: commit de fusión, *squash* (uno por PR) o *rebase* (línea recta).
6. **Protege `main`**: PR obligatoria, aprobaciones, comprobaciones y sin `push --force`.
7. Sin permiso de escritura: **fork**, rama, PR y `upstream` para estar al día.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "En GitHub Flow, ¿de dónde se crea una rama nueva?"
  options: ["De la rama de un compañero", "De `main`, actualizada", "De la última etiqueta", "De `develop`"]
  answer: 1
  explain: "Cada cambio empieza desde la última versión de `main` (`git switch main && git pull && git switch -c ...`)."
- q: "Te han pedido cambios en tu PR. ¿Qué haces?"
  options: ["Cerrar la PR y abrir otra", "Hacer más commits en la misma rama y `git push`", "Editar los commits en GitHub", "Pedir que la fusionen igualmente"]
  answer: 1
  explain: "La PR sigue a la rama: los commits nuevos aparecen solos."
- q: "¿Qué botón deja en `main` un solo commit por PR?"
  options: ["Create a merge commit", "Squash and merge", "Rebase and merge", "Close pull request"]
  answer: 1
  explain: "*Squash* junta todos los commits de la rama en uno."
- q: "La descripción de tu PR incluye `Closes #7`. ¿Qué pasa al fusionarla en `main`?"
  options: ["Se cierra la PR número 7", "Se cierra la incidencia 7", "Se borra la rama 7", "Nada, es un comentario"]
  answer: 1
  explain: "Las palabras clave `Closes`, `Fixes` o `Resolves` cierran la incidencia enlazada cuando el cambio llega a la rama principal."
- q: "Quieres corregir una errata en un repositorio de una profesora donde no tienes permisos. ¿Qué haces?"
  options: ["Pedirle su contraseña", "Clonarlo y hacer `git push`", "Hacer un fork, una rama con el arreglo y una PR hacia su repositorio", "Abrir un issue con el fichero entero corregido"]
  answer: 2
  explain: "El fork es tu copia con permisos; desde ella propones el cambio con una PR."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Metodología DevOps · UD04 · 4. Proteger el código fuente](https://lorenalresusta.github.io/Metodologia-DevOps/ud04-repositorios/ud04-teoria/#4-proteger-el-código-fuente) configura *rulesets*, CODEOWNERS y revisiones obligatorias para un equipo, y [Integración continua · UD05 · 3. La cola de fusión](https://lorenalresusta.github.io/Integracion-Continua/ud05-rama-estable/ud05-teoria/#3-la-cola-de-fusión) explica cómo fusionar muchas PR seguidas sin romper `main`.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud06-equipo/ud06-juego/): quiz, parejas y caza de errores.
