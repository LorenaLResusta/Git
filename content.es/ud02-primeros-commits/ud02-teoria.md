---
title: "2 · Aprende"
weight: 1
bookToc: true
---

# 2 · Primeros commits

## Lo que vas a aprender

- Las **tres zonas** de Git: directorio de trabajo, área de preparación y repositorio.
- Los **estados** de un fichero y cómo leerlos en `git status`.
- Preparar cambios con `git add` y guardarlos con `git commit`.
- Ver qué has cambiado con `git diff`.
- Borrar, renombrar y **ignorar** ficheros.
- Escribir **mensajes de commit** que sirvan de algo.

---

## 1. Las tres zonas

Git no guarda automáticamente lo que cambias. Tú decides qué entra en cada commit, en dos pasos:

```mermaid
flowchart LR
    W["Directorio de trabajo<br/>(los ficheros que editas)"] -- "git add" --> S["Área de preparación<br/>(staging)"]
    S -- "git commit" --> R[("Repositorio<br/>(.git, la historia)")]
    R -- "git restore / switch" --> W
```

> [!TIP]
> **Una comparación.** Imagina que envías un paquete por correo. Tu mesa es el **directorio de trabajo**: ahí está todo, ordenado o no. La **caja** es el área de preparación: metes en ella solo lo que quieres enviar. Cuando la cierras y pones la etiqueta con el mensaje, eso es el **commit**: ya no se puede cambiar lo que hay dentro.

¿Por qué dos pasos? Porque a menudo cambias varias cosas a la vez (arreglas un error y, de paso, cambias un color) y conviene guardarlas en **commits separados**, cada uno con su explicación. El área de preparación te deja elegir.

{{< animacion titulo="Un cambio recorre las tres zonas" alto="200" >}}
nodos:
  - {id: wd, x: 110, y: 100, t: "Directorio de trabajo", sub: "limpio", w: 180, h: 64, c: 4}
  - {id: idx, x: 320, y: 100, t: "Índice (staging)", sub: "vacío", w: 170, h: 64, c: 2}
  - {id: rep, x: 530, y: 100, t: "Repositorio .git", sub: "2 commits", forma: cilindro, w: 170, h: 74, c: 3}
  - {id: c1, x: 215, y: 175, t: "git add", forma: texto, w: 80, h: 20}
  - {id: c2, x: 425, y: 175, t: "git commit", forma: texto, w: 90, h: 20}
flechas:
  - {id: f1, de: wd, a: idx}
  - {id: f2, de: idx, a: rep}
pasos:
  - texto: "Las tres zonas: tus ficheros (**directorio de trabajo**), lo que irá en el próximo commit (**índice**) y la historia guardada (**repositorio**)."
    mostrar: [wd, idx, rep, f1, f2]
  - texto: "Editas `index.html`. Git lo ve como **modificado**, pero todavía no está preparado para guardarse."
    cambiar: {wd: {sub: "index.html modificado"}}
    resaltar: [wd]
  - texto: "`git add index.html` copia ese cambio al índice: ya está **preparado** (*staged*)."
    mostrar: [c1]
    cambiar: {idx: {sub: "index.html"}}
    resaltar: [idx, f1]
    viaje: [{de: wd, a: idx, t: "index.html", c: 1}]
  - texto: "`git commit -m \"Añade la portada\"` guarda en el repositorio una foto de todo lo preparado. El índice vuelve a coincidir con el último commit."
    mostrar: [c2]
    cambiar: {idx: {sub: "vacío"}, rep: {sub: "3 commits"}, wd: {sub: "limpio"}}
    resaltar: [rep, f2]
    viaje: [{de: idx, a: rep, t: "commit a1b2", c: 3}]
{{< /animacion >}}

---

## 2. Los estados de un fichero

| Estado | Qué significa | Cómo aparece en `git status -s` |
|---|---|---|
| Sin seguimiento (*untracked*) | Git lo ve, pero nunca ha estado en un commit | `??` |
| Preparado (*staged*) | Irá en el próximo commit | Letra en la **primera** columna: `A`, `M`, `D` |
| Modificado (*modified*) | Ha cambiado desde el último commit, pero no está preparado | Letra en la **segunda** columna: ` M` |
| Confirmado (*committed*) | Igual que en el último commit | No aparece |

```mermaid
stateDiagram-v2
    [*] --> SinSeguimiento: creas el fichero
    SinSeguimiento --> Preparado: git add
    Preparado --> Confirmado: git commit
    Confirmado --> Modificado: lo editas
    Modificado --> Preparado: git add
    Confirmado --> SinSeguimiento: git rm --cached
```

---

## 3. El primer commit

> [!TIP]
> **Pruébalo.** En el repositorio `rutes` de la unidad 1, con el `README.md` creado:

```bash
git add README.md
git status
```

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   README.md
```

```bash
git commit -m "Añade el README del proyecto"
```

```text
[main (root-commit) 9070ede] Añade el README del proyecto
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

La primera línea dice en qué rama se ha guardado (`main`), que es el primero (`root-commit`), su hash corto (`9070ede`) y el mensaje. Ahora `git status` dirá `nothing to commit, working tree clean`: todo está guardado.

### Formas de preparar

| Orden | Qué prepara |
|---|---|
| `git add index.html` | Un fichero |
| `git add css/` | Una carpeta entera |
| `git add .` | Todo lo que ha cambiado desde la carpeta actual hacia abajo, también lo nuevo |
| `git add -u` | Solo lo que ya tenía seguimiento (no los ficheros nuevos) |
| `git add -p` | Trozo a trozo: Git te pregunta por cada cambio (`y` sí, `n` no, `s` dividir, `q` salir) |

> [!WARNING]
> **Cuidado con `git add .` a ciegas.** Es la forma más habitual de subir por error una contraseña, un fichero de 2 GB o la carpeta `node_modules`. Mira antes `git status` y ten un buen `.gitignore` (sección 6).

### Si escribes `git commit` sin `-m`

Git abre tu editor para que escribas el mensaje. La primera línea es el **título**; deja una línea en blanco y, si hace falta, explica más abajo. Guarda y cierra el editor para terminar el commit; si lo cierras con el mensaje vacío, el commit se cancela.

> [!TIP]
> **Atajo con cuidado.** `git commit -am "mensaje"` prepara y guarda a la vez todos los ficheros **que ya tenían seguimiento**. Los ficheros nuevos no entran: hay que hacerles `git add` la primera vez.

---

## 4. Ver qué has cambiado: `git diff`

```bash
echo "Web de rutas de senderismo por la Marina Alta." >> README.md
git diff
```

{{< ilustra id="ud02-diff" alt="Las tres zonas y qué compara cada orden. git diff compara tu carpeta con lo preparado. git diff --staged compara lo preparado con el último commit. git diff HEAD compara tu carpeta con el último commit." pie="Cada orden compara dos zonas distintas." >}}

```diff
diff --git a/README.md b/README.md
index 2ec5be5..8a1d3f0 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,2 @@
 # Rutes de la Marina
+Web de rutas de senderismo por la Marina Alta.
```

| Línea | Significado |
|---|---|
| `--- a/` y `+++ b/` | Versión anterior (a) y nueva (b) |
| `@@ -1 +1,2 @@` | El trozo empieza en la línea 1; antes tenía 1 línea y ahora tiene 2 |
| `+` en verde | Línea añadida |
| `-` en rojo | Línea quitada (una línea modificada aparece como una quitada y otra añadida) |

| Orden | Compara |
|---|---|
| `git diff` | Directorio de trabajo con el área de preparación: **lo que aún no has preparado** |
| `git diff --staged` | Área de preparación con el último commit: **lo que va a entrar en el commit** |
| `git diff HEAD` | Todo lo cambiado desde el último commit |

> [!NOTE]
> Si preparas un fichero y `git diff` no muestra nada, no te asustes: el cambio ya está en la caja. Míralo con `git diff --staged`.

> [!TIP]
> **Lee tu propio diff.** Antes de cada commit, `git diff --staged`. Es el momento en que aparecen el `console.log` olvidado y la línea que no querías cambiar.

---

## 5. Borrar, renombrar y mover

Si borras o renombras un fichero con el explorador o con `rm`/`mv`, Git lo ve como un borrado y un fichero nuevo, y tienes que preparar los dos cambios. Las órdenes de Git lo hacen en un paso:

```bash
git mv README.md LEEME.md     # renombra y lo prepara
git rm borrador.txt           # lo borra del disco y lo prepara
git rm --cached datos.csv     # deja de vigilarlo, pero lo mantiene en el disco
git status -s
```

```text
R  README.md -> LEEME.md
D  borrador.txt
D  datos.csv
?? datos.csv
```

`git rm --cached` es la forma de «olvidar» un fichero que se subió por error (por ejemplo, un `.env`), pero ojo: **sigue en los commits anteriores**. En la unidad 9 verás qué hacer si era un secreto.

---

## 6. `.gitignore`: lo que Git no debe ver

Hay ficheros que nunca deben ir al repositorio:

| Tipo | Ejemplos | Por qué no |
|---|---|---|
| Generados | `public/`, `build/`, `*.class`, `*.pyc` | Se crean al compilar; cambian a cada momento |
| Dependencias | `node_modules/`, `vendor/`, `.venv/` | Ocupan mucho y se descargan con una orden |
| Secretos | `.env`, `*.key`, `credenciales.json` | Cualquiera con acceso al repositorio los vería **para siempre** |
| Del sistema o del editor | `.DS_Store`, `Thumbs.db`, `.vscode/`, `*.swp` | Son de tu equipo, no del proyecto |

Crea un fichero llamado `.gitignore` en la raíz del repositorio, una regla por línea:

```text
# Dependencias y ficheros generados
node_modules/
public/

# Secretos: nunca al repositorio
.env
*.key

# Sistema y editor
.DS_Store
*.swp

# Excepción: este sí
!public/robots.txt
```

| Regla | Ignora |
|---|---|
| `*.log` | Cualquier fichero que acabe en `.log`, en cualquier carpeta |
| `/notas.txt` | Solo `notas.txt` de la raíz |
| `tmp/` | Cualquier carpeta llamada `tmp` |
| `docs/**/*.pdf` | Los PDF de `docs` y sus subcarpetas |
| `!importante.log` | Excepción a una regla anterior |

El `.gitignore` se guarda en el repositorio como cualquier otro fichero, así que todo el equipo comparte las mismas reglas.

> [!IMPORTANT]
> `.gitignore` solo afecta a ficheros **sin seguimiento**. Si un fichero ya estaba en un commit, añadirlo al `.gitignore` no hace nada: primero hay que sacarlo con `git rm --cached`.

```bash
git check-ignore -v public/index.html   # ¿qué regla lo ignora?
```

```text
.gitignore:3:public/	public/index.html
```

> [!TIP]
> No hace falta escribirlos desde cero: en <https://github.com/github/gitignore> hay plantillas para cada lenguaje (Java, Python, Node…), y GitHub te ofrece una al crear un repositorio.

---

## 7. Buenos mensajes de commit

Dentro de seis meses, tú o un compañero leeréis la historia para saber **por qué** se cambió algo. Compara:

| Malo | Bueno |
|---|---|
| `cambios` | `Añade la ruta del Montgó con mapa y desnivel` |
| `arreglo` | `Corrige el enlace roto a la ruta del Cavall Verd` |
| `asdf` | `Quita el fondo oscuro del menú en móviles` |
| `cosas de Laia` | `Traduce la portada al valenciano` |

Reglas sencillas que sigue casi todo el mundo:

1. **Título corto** (unos 50 caracteres), sin punto final, que complete la frase «Este commit…»: *Añade*, *Corrige*, *Quita*, *Cambia*.
2. Si hace falta, **línea en blanco** y un cuerpo que explique **por qué**, no cómo (el cómo ya está en el diff).
3. **Un cambio lógico por commit.** Si el título necesita una «y», quizá son dos commits.

En la unidad 9 verás los **commits convencionales** (`feat:`, `fix:`…), que usan muchos equipos para generar versiones automáticamente.

{{< ilustra id="ud02-mensaje" alt="Un mal mensaje dice cambios. Uno bueno dice qué hace el commit en una línea corta: Añade el mapa de la ruta del Montgó, y debajo, tras una línea en blanco, por qué." pie="Dentro de seis meses, ¿cuál te servirá para encontrar un cambio?" >}}

---

## 8. Resumen

1. Cambias en el **directorio de trabajo**, preparas con `git add` y guardas con `git commit`.
2. `git status` (o `git status -s`) dice en qué estado está cada fichero.
3. `git diff` muestra lo no preparado; `git diff --staged`, lo que irá en el commit.
4. Usa `git mv` y `git rm`; `git rm --cached` deja de vigilar sin borrar.
5. `.gitignore` evita subir generados, dependencias y **secretos**, pero no afecta a lo que ya tenía seguimiento.
6. Un buen mensaje dice qué y por qué, en un título corto.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "Has editado `index.html` y has hecho `git add index.html`. Después lo vuelves a editar. ¿Qué entra si haces `git commit` ahora?"
  options: ["Las dos ediciones", "Solo la primera edición, la que preparaste", "Solo la segunda", "Nada, hay que repetir el commit"]
  answer: 1
  explain: "`git add` mete en la caja el contenido de ese momento. La segunda edición está modificada, pero sin preparar."
- q: "¿Qué orden muestra lo que va a entrar en el próximo commit?"
  options: ["`git diff`", "`git diff --staged`", "`git log`", "`git status --all`"]
  answer: 1
  explain: "`git diff` sin opciones compara el directorio de trabajo con el área de preparación; `--staged` compara la caja con el último commit."
- q: "En `git status -s` ves `?? notas.txt`. ¿Qué significa?"
  options: ["Que tiene un conflicto", "Que Git no lo vigila: no está en ningún commit", "Que está borrado", "Que está ignorado"]
  answer: 1
  explain: "`??` es un fichero sin seguimiento. Los ignorados no aparecen en absoluto."
- q: "Añades `.env` al `.gitignore`, pero `.env` ya estaba en un commit. ¿Qué pasa?"
  options: ["Git lo borra del historial", "Git lo deja de vigilar automáticamente", "Nada: sigue con seguimiento hasta que hagas `git rm --cached .env`", "Git da un error"]
  answer: 2
  explain: "`.gitignore` solo afecta a ficheros sin seguimiento. Y aun después de `git rm --cached`, el fichero sigue en los commits antiguos."
- q: "¿Cuál es el mejor mensaje de commit?"
  options: ["`cambios varios`", "`Arreglado.`", "`Corrige la altura del Montgó en la ficha de la ruta`", "`he cambiado el fichero rutes/montgo.html línea 14`"]
  answer: 2
  explain: "Dice qué hace el commit, en un título corto y en imperativo. La línea exacta ya la muestra el diff."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Integración continua · UD05 · 1. Commits convencionales](https://lorenalresusta.github.io/Integracion-Continua/ud05-rama-estable/ud05-teoria/#1-commits-convencionales) convierte los mensajes de commit en versiones y notas de versión automáticas.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-primeros-commits/ud02-juego/): quiz, parejas y caza de errores.
