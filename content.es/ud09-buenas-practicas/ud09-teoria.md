---
title: "9 · Aprende"
weight: 1
bookToc: true
---

# 9 · Buenas prácticas y seguridad

## Lo que vas a aprender

- Qué hace que una historia de commits sea **útil**.
- Los **commits convencionales**.
- Los modelos de ramas más comunes y cuándo usar cada uno.
- Cómo evitar publicar **secretos** y qué hacer si ocurre.
- **Firmar** commits.
- Qué hacer con **ficheros grandes** y cómo dejar un repositorio presentable.

---

## 1. Una historia que se pueda leer

| Costumbre | Por qué |
|---|---|
| **Un cambio lógico por commit** | Se puede revertir, revisar o llevar a otra rama sin arrastrar otras cosas |
| **Cada commit funciona** | `bisect` y `revert` necesitan que cualquier punto de la historia se pueda probar |
| **Commits frecuentes**, limpiados antes de compartir | Tienes red de seguridad mientras trabajas y una historia clara cuando la publicas (unidad 7) |
| **Mensajes que explican el porqué** | El código dice qué cambió; solo el mensaje cuenta la razón |
| **Nada generado ni personal** | Ni `node_modules`, ni compilados, ni la configuración de tu editor (unidad 2) |
| **Ramas cortas** | Menos conflictos, revisiones más fáciles |

### Commits convencionales

Muchos equipos siguen la especificación **Conventional Commits** (<https://www.conventionalcommits.org/es/>): el título empieza por un **tipo**:

```text
feat: añade el buscador de rutas por comarca
fix(montgo): corrige la altura de la cima
docs: explica cómo instalar los hooks en el README
style: aplica el formato a las hojas de estilo
refactor: separa la cabecera en un fichero propio
chore: actualiza la plantilla de .gitignore
feat!: cambia las URL de las rutas a /ruta/<nombre>/
```

| Tipo | Versión que provoca |
|---|---|
| `fix:` | PARCHE (1.0.0 → 1.0.1) |
| `feat:` | MENOR (1.0.1 → 1.1.0) |
| `!` o `BREAKING CHANGE:` en el cuerpo | MAYOR (1.1.0 → 2.0.0) |
| `docs:`, `style:`, `refactor:`, `chore:`, `test:` | Ninguna |

La ventaja: herramientas como *release-please* o *semantic-release* leen la historia, deciden el número de la siguiente versión y escriben las notas de versión solas.

---

## 2. Modelos de ramas

No hay un modelo «correcto»: depende de cada cuánto se publica y de cuánta gente trabaja.

| Modelo | Ramas | Para |
|---|---|---|
| **GitHub Flow** (unidad 6) | `main` + ramas cortas por cambio, con PR | Webs y servicios que se publican a menudo. El más sencillo |
| **Trunk-based** | Todos integran en `main` varias veces al día; ramas de horas; lo no terminado se oculta con interruptores (*feature flags*) | Equipos con muchas pruebas automáticas y despliegue continuo |
| **Git Flow** | `main` (versiones publicadas), `develop` (integración), `feature/*`, `release/*`, `hotfix/*` | Software con versiones planificadas y varias versiones mantenidas a la vez (una app de escritorio, un firmware) |

```mermaid
gitGraph
    commit id: "v1.0" tag: "v1.0"
    branch develop
    commit id: "dev"
    branch feature-buscador
    commit id: "buscador 1"
    commit id: "buscador 2"
    checkout develop
    merge feature-buscador
    branch release-1.1
    commit id: "versión 1.1"
    checkout main
    merge release-1.1 tag: "v1.1"
    checkout develop
    merge release-1.1
```

*Git Flow* es el del dibujo: potente, pero con muchas ramas que mantener. Su propio autor recomendó en 2020 no usarlo para aplicaciones web que se publican continuamente. Para la mayoría de proyectos de clase y de empresas web, **GitHub Flow** es suficiente.

---

## 3. Secretos: lo que nunca debe entrar en un commit

Contraseñas, claves de API, tokens, claves privadas SSH o TLS, ficheros `.env` con credenciales… Si entran en un commit y se suben a un repositorio público, hay que darlos por **comprometidos**: existen robots que rastrean GitHub continuamente buscando claves, y las encuentran en minutos.

> [!CAUTION]
> **Borrar el fichero en un commit nuevo no sirve.** El secreto sigue en los commits anteriores, en los clones de tus compañeros, en los *forks* y en las cachés. Lo único que de verdad lo arregla es **cambiar el secreto** (revocar la clave y crear otra).

### Prevenir

1. **`.gitignore`** con `.env`, `*.key`, `*.pem`… desde el **primer** commit.
2. Un fichero **`.env.example`** en el repositorio, con los nombres de las variables y valores de mentira, para que el equipo sepa qué configurar:

   ```text
   # Copia este fichero como .env y pon tus valores
   CLAU_MAPES=pon-aqui-tu-clave
   BD_PASSWORD=cambia-esto
   ```

3. Un **hook** que bloquee secretos (práctica 8.2) o herramientas como *gitleaks* en el *framework* pre-commit.
4. En GitHub, **secret scanning** y **push protection** (activados por defecto en los repositorios públicos): GitHub reconoce claves de cientos de servicios y **rechaza el push** que las contiene.

   ```text
   remote: error: GH013: Repository rule violations found for refs/heads/main.
   remote: - GITHUB PUSH PROTECTION
   remote:   Push cannot contain secrets
   ```

5. En los pipelines, los secretos se guardan en **GitHub Secrets** (*Settings → Secrets and variables*), nunca en el YAML.

### Si se ha escapado

| Paso | Qué hacer |
|---|---|
| 1 · **Revocar** | Lo primero, antes que nada: entra en el servicio (la API de mapas, la base de datos) y anula esa clave. Crea una nueva |
| 2 · Revisar | Mira en el servicio si alguien la usó mientras estaba publicada |
| 3 · Limpiar la historia (opcional) | Con `git filter-repo` o *BFG Repo-Cleaner* se reescribe toda la historia sin el fichero. Es reescribir commits compartidos: todo el equipo tendrá que volver a clonar |
| 4 · Prevenir | Añade la regla al `.gitignore` y un hook para que no se repita |

Si el commit **todavía no se ha subido**, es mucho más fácil: `git reset --soft HEAD~1` (o `rebase -i` si está más atrás), saca el fichero, añádelo al `.gitignore` y vuelve a hacer el commit.

{{< animacion titulo="Por qué borrar la clave en otro commit no basta" alto="220" >}}
nodos:
  - {id: c1, x: 70, y: 70, t: "1", forma: circulo, c: 1}
  - {id: c2, x: 190, y: 70, t: "2", sub: ".env", forma: circulo, r: 26, c: 6}
  - {id: c3, x: 310, y: 70, t: "3", sub: "sin .env", forma: circulo, r: 26, c: 1}
  - {id: gh, x: 500, y: 70, t: "GitHub", sub: "repo público", forma: cilindro, w: 140, h: 70, c: 3}
  - {id: bot, x: 500, y: 180, t: "Bot que busca claves", sub: "revisa cada push", w: 190, h: 50, c: 5}
flechas:
  - {id: f1, de: c2, a: c1}
  - {id: f2, de: c3, a: c2}
pasos:
  - texto: "Por despiste, el commit 2 incluye `.env` con la contraseña de la base de datos."
    mostrar: [c1, c2, f1]
    resaltar: [c2]
  - texto: "Haces `push`. El repositorio es público."
    mostrar: [gh]
    viaje: [{de: c2, a: gh, t: "push", c: 3}]
  - texto: "Te das cuenta y haces el commit 3, que borra `.env`. Pero **el commit 2 sigue en la historia**: cualquiera puede verlo con `git show`."
    mostrar: [c3, f2]
    resaltar: [c2]
  - texto: "Hay bots que leen los push públicos en tiempo real. La clave puede quedar expuesta **en segundos**."
    mostrar: [bot]
    resaltar: [bot]
    viaje: [{de: gh, a: bot, t: "clave", c: 6}]
  - texto: "Lo que sí funciona: **revocar y cambiar la clave** ya, y prevenir con `.gitignore` y un escáner de secretos antes del commit."
    cambiar: {bot: {sub: "la clave ya no sirve"}}
{{< /animacion >}}

> [!TIP]
> **Simulacro.** Imagina que tu clave se publica hoy. ¿Sabes en qué página se anula? Búscala ahora y apúntala: con prisas cuesta mucho más.

---

## 4. Commits firmados

`user.name` y `user.email` los puede poner **cualquiera**: nada impide hacer un commit con tu nombre y tu correo. Para demostrar que un commit es tuyo, se **firma** con una clave. Git admite claves GPG y, desde la versión 2.34, **claves SSH**, que ya tienes de la unidad 5:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true      # firmar siempre
git config --global tag.gpgsign true         # y las etiquetas
```

En GitHub, añade la misma clave pública otra vez en *Settings → SSH and GPG keys*, pero con el tipo **Signing key**. Tus commits aparecerán con la marca **Verified**. Las reglas de protección pueden exigir *Require signed commits*.

```bash
git log --show-signature -1
```

> [!NOTE]
> Para comprobar firmas SSH en tu equipo, Git necesita un fichero con las claves en las que confías (`gpg.ssh.allowedSignersFile`). Sin él, `--show-signature` dirá que no puede verificarla, aunque GitHub sí la muestre como verificada.

---

## 5. Ficheros grandes y binarios

Git guarda **cada versión completa** de cada fichero. Con texto no es problema, pero un vídeo de 500 MB que cambias diez veces son 5 GB en la historia **para siempre**, y cada clon los descarga.

| Situación | Solución |
|---|---|
| Imágenes de la web, PDF pequeños | Normal en Git, pero optimízalos antes |
| Fotos grandes, vídeos, modelos 3D, *datasets* | **Git LFS** (*Large File Storage*): el repositorio guarda un puntero y el fichero real va a otro almacén |
| Ficheros generados (compilados, `public/`) | No van al repositorio: se generan (en un pipeline si hace falta) |
| Copias de seguridad, bases de datos | No van en Git |

```bash
sudo apt install git-lfs
git lfs install                 # una vez por equipo
git lfs track "*.mp4" "fotos/*.jpg"
git add .gitattributes          # ahí se guardan las reglas
git add fotos/ && git commit -m "Añade las fotos de las rutas con LFS"
```

GitHub rechaza ficheros de más de **100 MB** sin LFS y avisa a partir de 50 MB.

---

## 6. Un repositorio presentable

Tu perfil de GitHub es parte de tu currículum. Un repositorio cuidado tiene:

| Fichero | Contenido |
|---|---|
| `README.md` | Qué es, captura o enlace, cómo instalarlo o usarlo, cómo contribuir |
| `LICENSE` | Qué pueden hacer otros con tu código. Sin licencia, legalmente nadie puede reutilizarlo. Para código: MIT, GPL; para textos y fotos: Creative Commons |
| `.gitignore` y `.gitattributes` | Unidades 2 y 8 |
| `CONTRIBUTING.md` | Cómo proponer cambios: ramas, mensajes, pruebas |
| `.github/` | Plantillas de incidencias y de PR, `CODEOWNERS`, *workflows* |

Y en la página del repositorio, una **descripción**, unos **temas** (*topics*) y el enlace a la web si la tiene.

---

## 7. Resumen

1. Commits pequeños, que funcionen, con mensajes que expliquen el porqué; ramas cortas.
2. **Conventional Commits** (`feat:`, `fix:`, `!`) permiten versionar automáticamente.
3. **GitHub Flow** para la mayoría; *trunk-based* para equipos muy automatizados; *Git Flow* para versiones planificadas.
4. Los secretos no entran nunca: `.gitignore`, `.env.example`, hooks y *push protection*. Si se escapan, **revocar primero**.
5. **Firma** los commits con tu clave SSH para que se vean como *Verified*.
6. Ficheros grandes con **Git LFS**; generados y copias, fuera.
7. README, licencia y descripción hacen que un repositorio se entienda y se pueda reutilizar.

## 8. Comprueba que lo has entendido

{{< quiz >}}
- q: "Has subido a GitHub un `.env` con la contraseña de la base de datos. ¿Qué es lo PRIMERO que debes hacer?"
  options: ["Borrar el fichero con un commit nuevo", "Hacer el repositorio privado", "Cambiar la contraseña en la base de datos", "Reescribir la historia con `git filter-repo`"]
  answer: 2
  explain: "La contraseña ya debe considerarse pública. Borrarla de la historia ayuda, pero solo cambiarla impide que se use."
- q: "¿Qué versión provoca el commit `feat: añade el buscador` si la actual es 2.4.1?"
  options: ["2.4.2", "2.5.0", "3.0.0", "Ninguna"]
  answer: 1
  explain: "`feat` es funcionalidad nueva compatible: versión MENOR."
- q: "¿Por qué tiene sentido firmar los commits?"
  options: ["Para que ocupen menos", "Porque cualquiera puede poner tu nombre y correo en un commit; la firma demuestra que lo hiciste tú", "Para que se suban más rápido", "Porque GitHub no acepta commits sin firmar"]
  answer: 1
  explain: "Nombre y correo son texto libre. La firma con tu clave es verificable."
- q: "Un equipo publica su web varias veces al día. ¿Qué modelo de ramas es más adecuado?"
  options: ["Git Flow, con `develop` y ramas `release`", "GitHub Flow o *trunk-based*", "Una rama por persona que se fusiona a final de mes", "Sin ramas, todos en `main` sin revisión"]
  answer: 1
  explain: "Con publicación continua, ramas cortas que entran pronto en `main` con revisión y pruebas."
- q: "Quieres guardar en el repositorio 30 vídeos de las rutas de 200 MB cada uno. ¿Qué haces?"
  options: ["Commit normal", "Git LFS (o, mejor, no guardarlos en el repositorio)", "Comprimirlos en un `.zip` y hacer commit", "Ponerlos en el `.gitignore` y subirlos con `push --force`"]
  answer: 1
  explain: "GitHub rechaza ficheros de más de 100 MB. Git LFS guarda punteros en Git y el fichero en otro almacén."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Metodología DevOps · UD04 · 5. Validación: calidad, seguridad y dependencias](https://lorenalresusta.github.io/Metodologia-DevOps/ud04-repositorios/ud04-teoria/#5-validación-calidad-seguridad-y-dependencias) añade al repositorio análisis de secretos, dependencias y vulnerabilidades, y [Integración continua · UD01 · 4. Autenticación y autorización de las integraciones](https://lorenalresusta.github.io/Integracion-Continua/ud01-repositorios/ud01-teoria/#4-autenticación-y-autorización-de-las-integraciones) explica cómo guardan secretos los pipelines.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud09-buenas-practicas/ud09-juego/): quiz, parejas y caza de errores.
