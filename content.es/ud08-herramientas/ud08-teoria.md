---
title: "8 · Aprende"
weight: 1
bookToc: true
---

# 8 · Herramientas

## Lo que vas a aprender

- Marcar versiones con **etiquetas** y numerarlas con **versionado semántico**.
- Automatizar comprobaciones con **hooks**.
- Encontrar el commit que introdujo un error con **`git bisect`**.
- Saber quién y cuándo cambió cada línea con **`git blame`**.
- Atajos y ajustes: alias, `git grep`, `.gitattributes`.
- Qué son las comprobaciones de **GitHub Actions** que viste en las PR.

---

## 1. Etiquetas: nombres fijos para versiones

Una rama se mueve con cada commit; una **etiqueta** (*tag*) se queda **siempre** en el mismo commit. Se usan para marcar versiones publicadas: `v1.0.0`, `v1.1.0`…

| Tipo | Orden | Guarda |
|---|---|---|
| Ligera | `git tag v1.0.0` | Solo el nombre que apunta al commit |
| Anotada (recomendada) | `git tag -a v1.0.0 -m "Primera versión pública"` | Además autor, fecha y mensaje (y se puede firmar) |

```bash
git tag -a v1.0.0 -m "Primera versión pública: 6 rutas"
git tag                      # lista
git show v1.0.0              # datos de la etiqueta y del commit
git tag -a v0.9.0 4d1a9c3 -m "Versión de pruebas"   # etiquetar un commit anterior
```

> [!IMPORTANT]
> `git push` **no sube las etiquetas**. Hay que subirlas aparte: `git push origin v1.0.0` (una) o `git push --tags` (todas). Y, como los commits publicados, una etiqueta publicada no se mueve: si te equivocaste, saca la `v1.0.1`.

### Versionado semántico

Casi todo el software numera sus versiones como **MAYOR.MENOR.PARCHE** ([semver.org](https://semver.org/lang/es/)):

| Cambia | Cuándo | Ejemplo en *Rutes de la Marina* |
|---|---|---|
| **PARCHE** `1.0.0 → 1.0.1` | Arreglos que no cambian nada para quien lo usa | Corregir la altura del Montgó |
| **MENOR** `1.0.1 → 1.1.0` | Algo nuevo, compatible con lo anterior | Añadir cinco rutas y un buscador |
| **MAYOR** `1.1.0 → 2.0.0` | Cambios **incompatibles** | Cambiar todas las URL de las rutas (los enlaces antiguos dejan de funcionar) |

{{< ilustra id="ud08-semver" alt="La versión 2.4.1 por partes. 2 es la mayor: sube si algo deja de ser compatible. 4 es la menor: sube si se añade algo. 1 es el parche: sube si solo se arreglan fallos." pie="Qué número sube según el cambio." >}}

Las versiones `0.x.y` indican que el proyecto aún no es estable y cualquier cosa puede cambiar.

### *Releases* de GitHub

En GitHub, una **release** es una etiqueta con una página: notas de la versión, enlace para descargar el código en `.zip` y, si quieres, ficheros adjuntos (un instalable, un PDF). *Releases → Draft a new release*, eliges la etiqueta y el botón *Generate release notes* escribe la lista de PR fusionadas desde la versión anterior.

---

## 2. Hooks: scripts que se ejecutan solos

Un **hook** es un script que Git ejecuta automáticamente en ciertos momentos. Están en `.git/hooks/` (hay ejemplos con extensión `.sample`) y para activarlos basta con un fichero ejecutable con el nombre adecuado:

| Hook | Cuándo | Si falla (sale con código ≠ 0) |
|---|---|---|
| `pre-commit` | Antes de crear el commit | **No se hace el commit** |
| `commit-msg` | Después de escribir el mensaje | No se hace el commit |
| `pre-push` | Antes de subir | No se sube |
| `post-merge` | Después de una fusión (también tras `pull`) | Nada: solo informa |

> [!TIP]
> **Pruébalo.** Un `pre-commit` que impide guardar ficheros con marcas de conflicto olvidadas:

```bash
cat > .git/hooks/pre-commit <<'EOF'
#!/bin/sh
# Rechaza el commit si algún fichero preparado tiene marcas de conflicto
if git diff --cached --name-only -z | xargs -0 -r grep -lE '^(<<<<<<<|>>>>>>>)( |$)' ; then
  echo "✋ Hay marcas de conflicto en los ficheros de arriba. Resuélvelas antes del commit."
  exit 1
fi
EOF
chmod +x .git/hooks/pre-commit
```

```text
index.html
✋ Hay marcas de conflicto en los ficheros de arriba. Resuélvelas antes del commit.
```

En caso de emergencia, `git commit --no-verify` se salta los hooks del cliente. Por eso **no son una medida de seguridad**: son una ayuda para no equivocarse.

### Compartir los hooks con el equipo

La carpeta `.git/hooks/` **no se sube** al repositorio. Para que todo el equipo use los mismos:

- Guárdalos en una carpeta del proyecto (por ejemplo `.githooks/`) y que cada persona ejecute una vez `git config core.hooksPath .githooks`.
- O usa el *framework* **pre-commit** (<https://pre-commit.com>), que lee un fichero `.pre-commit-config.yaml` con comprobaciones listas (quitar espacios al final, validar YAML, detectar claves…). Lo usarás en Metodología DevOps.

---

## 3. `git bisect`: ¿qué commit lo rompió?

El buscador de la web funcionaba en la `v1.0.0`. Hoy, 60 commits después, no funciona. ¿Cuál lo rompió? Probar los 60 uno a uno es eterno. `git bisect` hace una **búsqueda binaria**: prueba el commit del medio, le dices si está bien o mal, y descarta la mitad. Con 60 commits, como mucho **6 pruebas**.

```mermaid
flowchart LR
    G["v1.0.0<br/>✅ bien"] --- M1["…"] --- X["commit 30<br/>¿?"] --- M2["…"] --- B["HEAD<br/>❌ mal"]
```

```bash
git bisect start
git bisect bad                 # el commit actual está mal
git bisect good v1.0.0         # esta versión estaba bien
```

```text
Bisecting: 29 revisions left to test after this (roughly 5 steps)
[6e1d0a7c...] Añade la ruta del Benicadell
```

Git te deja en un commit intermedio. Lo pruebas (abres la web, ejecutas los tests) y respondes:

```bash
git bisect good       # o: git bisect bad
```

… y así hasta que Git te dice:

```text
a3f9c21 is the first bad commit
commit a3f9c21...
Author: Pere Soler <pere@example.com>
    Cambia el nombre de la función de búsqueda
```

```bash
git bisect reset      # vuelve a donde estabas
```

### Bisect automático

Si tienes un script que dice si un commit está bien (sale con 0) o mal (con otro código), Git hace todas las pruebas solo:

```bash
git bisect start HEAD v1.0.0
git bisect run ./comprueba-buscador.sh
```

Por eso conviene que **cada commit funcione**: si hay commits a medias que no compilan, bisect se atasca (se saltan con `git bisect skip`).

{{< animacion titulo="git bisect: búsqueda binaria del commit culpable" alto="170" >}}
nodos:
  - {id: k1, x: 50, y: 90, t: "1", forma: circulo, r: 20, c: 1}
  - {id: k2, x: 127, y: 90, t: "2", forma: circulo, r: 20, c: 1}
  - {id: k3, x: 204, y: 90, t: "3", forma: circulo, r: 20, c: 1}
  - {id: k4, x: 281, y: 90, t: "4", forma: circulo, r: 20, c: 1}
  - {id: k5, x: 358, y: 90, t: "5", forma: circulo, r: 20, c: 1}
  - {id: k6, x: 435, y: 90, t: "6", forma: circulo, r: 20, c: 1}
  - {id: k7, x: 512, y: 90, t: "7", forma: circulo, r: 20, c: 1}
  - {id: k8, x: 589, y: 90, t: "8", forma: circulo, r: 20, c: 1}
  - {id: g, x: 50, y: 30, t: "good", forma: etiqueta, c: 2}
  - {id: bd, x: 589, y: 30, t: "bad", forma: etiqueta, c: 6}
  - {id: hd, x: 281, y: 145, t: "probando", forma: etiqueta, c: 5}
pasos:
  - texto: "Ocho commits. En el 1 todo iba bien; en el 8 la web está rota. ¿Cuál lo rompió?"
    mostrar: [k1, k2, k3, k4, k5, k6, k7, k8]
  - texto: "`git bisect start`, `git bisect bad` (el actual) y `git bisect good` con el commit 1."
    mostrar: [g, bd]
  - texto: "Git salta **al medio** (commit 4). Lo pruebas: funciona → `git bisect good`. El fallo está entre 5 y 8."
    mostrar: [hd]
    cambiar: {k4: "✓", k1: "✓", k2: "✓", k3: "✓"}
    mover: {g: [281, 30]}
    resaltar: [k4]
  - texto: "Salta al 6: está roto → `git bisect bad`. Ahora el fallo está entre 5 y 6."
    mover: {hd: [435, 145], bd: [435, 30]}
    cambiar: {k6: "✗", k7: "✗", k8: "✗"}
    resaltar: [k6]
  - texto: "Prueba el 5: roto. **El 5 es el culpable.** Con 8 commits bastan 3 pruebas; con 1000, unas 10. Termina con `git bisect reset`."
    mover: {hd: [358, 145], bd: [358, 30]}
    cambiar: {k5: "✗"}
    resaltar: [k5]
{{< /animacion >}}

> [!TIP]
> **Escribe la prueba primero.** Antes de `bisect start`, decide en una frase cómo sabrás si un commit está bien o mal. Si dudas a mitad, una respuesta equivocada te lleva al commit que no es.

---

## 4. `git blame`: quién cambió esta línea

```bash
git blame rutes/montgo.html
```

```text
c53dfb0f (Marta Llorca 2026-09-16 17:00:12 +0200 1) <h2>Montgó</h2>
e2b7c41a (Laia Ferrer  2026-09-21 09:15:40 +0200 2) <p>735 m · 3 h</p>
```

Para cada línea, el último commit que la tocó, el autor y la fecha. El nombre asusta («culpar»), pero el objetivo no es buscar culpables, sino **contexto**: con el hash, `git show e2b7c41` te dice el porqué (si el mensaje es bueno). GitHub tiene el mismo botón: **Blame**, en cualquier fichero.

| Opción | Para qué |
|---|---|
| `git blame -L 10,20 fichero` | Solo las líneas 10 a 20 |
| `git blame -w` | Ignora cambios solo de espacios |
| `git log -L 10,20:fichero` | Toda la historia de esas líneas, no solo el último cambio |

---

## 5. Pequeñas utilidades

### Alias

```bash
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.st "status -sb"
git config --global alias.ultimo "log -1 HEAD --stat"
git config --global alias.deshaz "reset --soft HEAD~1"
```

### Buscar en el código: `git grep`

```bash
git grep -n "Montgó"            # en los ficheros con seguimiento, con número de línea
git grep -n "Montgó" v1.0.0     # en una versión antigua, sin cambiar de commit
```

Es más rápido que `grep -r` y no entra en `node_modules` ni en lo ignorado.

### Finales de línea: `.gitattributes`

Windows termina las líneas con `CRLF` y Linux y macOS con `LF`. Si un equipo mezcla sistemas, cada guardado cambia todas las líneas y los diffs se vuelven ilegibles (y un script `.sh` con `CRLF` falla en Linux). Un `.gitattributes` en la raíz lo arregla para todos:

```text
# Normaliza el texto a LF en el repositorio
* text=auto eol=lf
# Los .bat de Windows, con CRLF
*.bat text eol=crlf
# Binarios: no tocar ni intentar fusionar
*.png binary
*.jpg binary
*.pdf binary
```

---

## 6. Hooks en el servidor: GitHub Actions

Los hooks de tu equipo se pueden saltar. Para comprobaciones **obligatorias**, se ejecutan en el servidor, en cada `push` o PR. En GitHub se hace con **GitHub Actions**: un fichero YAML en `.github/workflows/` describe qué ejecutar.

```yaml
# .github/workflows/comprobar.yml
name: Comprobar la web
on: [push, pull_request]
jobs:
  html:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Sin marcas de conflicto
        run: "! git grep -nE '^(<<<<<<<|>>>>>>>)( |$)'"
      - name: HTML válido
        run: pipx run html5validator --root . --also-check-css
```

El resultado aparece en la PR como ✅ o ❌, y con una regla de protección (unidad 6) una PR en rojo no se puede fusionar. Es la puerta de entrada a la **integración continua**, que se estudia a fondo en el curso de especialización.

---

## 7. Resumen

1. Las **etiquetas** anotadas marcan versiones; se suben aparte con `git push --tags`.
2. **Semver**: MAYOR (incompatible), MENOR (nuevo y compatible), PARCHE (arreglo).
3. Los **hooks** (`pre-commit`, `commit-msg`, `pre-push`) automatizan comprobaciones locales; se comparten con `core.hooksPath` o el *framework* pre-commit.
4. **`git bisect`** encuentra el commit culpable en pocas pruebas, y con `run` lo hace solo.
5. **`git blame`** da el contexto de cada línea; `git log -L` su historia completa.
6. Alias, `git grep` y `.gitattributes` hacen el día a día más cómodo.
7. Las comprobaciones obligatorias van en el servidor: **GitHub Actions**.

## 8. Comprueba que lo has entendido

{{< quiz >}}
- q: "Has etiquetado la v1.2.0 y has hecho `git push`. Tu compañero no ve la etiqueta. ¿Por qué?"
  options: ["Porque las etiquetas solo son locales para siempre", "Porque `git push` no sube etiquetas: falta `git push origin v1.2.0` o `--tags`", "Porque tiene que hacer `git tag --pull`", "Porque las etiquetas tardan en aparecer"]
  answer: 1
  explain: "Las etiquetas se suben de forma explícita."
- q: "Tu librería estaba en la 2.3.1. Añades una función nueva sin romper nada. ¿Qué versión sacas?"
  options: ["2.3.2", "2.4.0", "3.0.0", "2.3.1-nueva"]
  answer: 1
  explain: "Funcionalidad nueva compatible: sube la MENOR y el PARCHE vuelve a 0."
- q: "Un `pre-commit` termina con `exit 1`. ¿Qué pasa?"
  options: ["El commit se hace con un aviso", "El commit no se hace", "Se hace el commit y no se sube", "Git borra los cambios"]
  answer: 1
  explain: "Si el hook falla, Git cancela el commit (salvo que se use `--no-verify`)."
- q: "Hay 1000 commits entre la versión buena y la mala. ¿Cuántas pruebas necesita `git bisect` como mucho?"
  options: ["Unas 10", "Unas 100", "500", "1000"]
  answer: 0
  explain: "Cada prueba descarta la mitad: 2¹⁰ = 1024."
- q: "¿Por qué no basta con hooks locales para obligar a pasar los tests?"
  options: ["Porque son muy lentos", "Porque cada persona puede no instalarlos o saltárselos con `--no-verify`", "Porque no funcionan en Windows", "Porque no se pueden escribir en bash"]
  answer: 1
  explain: "Lo obligatorio se comprueba en el servidor (GitHub Actions) y se exige con reglas de protección."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Integración continua · UD03 · 2. GitHub Actions a fondo](https://lorenalresusta.github.io/Integracion-Continua/ud03-pipelines/ud03-teoria/#2-github-actions-a-fondo) construye pipelines completos, y [UD05 · 5. Versiones, notas de versión y cierre de incidencias](https://lorenalresusta.github.io/Integracion-Continua/ud05-rama-estable/ud05-teoria/#5-versiones-notas-de-versión-y-cierre-de-incidencias) automatiza las etiquetas semánticas.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud08-herramientas/ud08-juego/): quiz, parejas y caza de errores.
