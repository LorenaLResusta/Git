---
title: "6 · Practica"
weight: 2
bookToc: true
---

# 6 · Practica

Estas prácticas se hacen **en grupos de tres** sobre el repositorio `rutes` de una de las tres personas (la «dueña»), que añade a las otras dos como colaboradoras. Si trabajas solo, usa dos clones con nombres distintos como en la práctica 5.3 y revisa tus propias PR desde la web (GitHub no deja aprobar las tuyas, pero sí comentar).

---

## Ejercicio 6.1 · El equipo y el tablero

{{< practica num="6.1" tipo="Guiada" duracion="30 min" nivel="1" ra="Metodología DevOps" entorno="GitHub · Issues · Projects" entrega="Enlace al tablero" >}}

1. La dueña añade a las otras dos personas en *Settings → Collaborators*; ellas aceptan la invitación y clonan el repositorio.
2. Cread **tres incidencias**, una por persona: *Añadir la ruta de la Serra de Bèrnia*, *Añadir la ruta del Castell de Guadalest* y *Añadir un pie de página con la licencia*. Asignad cada una y ponedle una etiqueta.
3. Cread un *Project* de tipo tablero y añadid las tres incidencias a la columna *Todo*.

{{% details "Solución" %}}
En GitHub: *Issues → New issue* (tres veces), *Assignees* y *Labels* en la barra derecha. Después *Projects → New project → Board* y *Add item* con `#` para buscar las incidencias.

Desde la terminal, con la herramienta oficial **GitHub CLI** (`gh`), también se puede:

```bash
gh issue create --title "Añadir la ruta de la Serra de Bèrnia" --assignee laia-ferrer --label enhancement
gh issue list
```
{{% /details %}}

---

## Ejercicio 6.2 · Una PR revisada

{{< practica num="6.2" tipo="Guiada" duracion="40 min" nivel="2" ra="Integración continua" entorno="Git · GitHub" entrega="Enlace a la PR" >}}

Cada persona:

1. Actualiza `main`, crea una rama con el número de su incidencia (`feature/3-bernia`) y hace el cambio en uno o dos commits.
2. Sube la rama y abre una PR con una descripción que incluya `Closes #<número>`.
3. Revisa la PR de **otra** persona: deja al menos un comentario en una línea y una **sugerencia**, y apruébala.
4. Cuando tenga la aprobación, fusiona su PR con **Squash and merge**, borra la rama y actualiza su `main`.

**Comprobación**

- [ ] Las tres incidencias se han cerrado solas.
- [ ] `git log --oneline` en `main` muestra un commit por PR, con su número entre paréntesis.

{{% details "Solución" %}}
```bash
git switch main && git pull
git switch -c feature/3-bernia
echo "<h2>Serra de Bèrnia</h2><p>1129 m · 4 h 30 min</p>" > rutes/bernia.html
git add . && git commit -m "Añade la ruta de la Serra de Bèrnia"
git push -u origin feature/3-bernia
# GitHub: Compare & pull request · descripción con "Closes #3"
# tras la fusión:
git switch main && git pull
git branch -D feature/3-bernia     # -D porque con squash los commits no coinciden
git fetch --prune
git log --oneline -3
```

```text
b6e2f10 (HEAD -> main, origin/main) Añade la ruta del Castell de Guadalest (#5)
4d1a9c3 Añade la ruta de la Serra de Bèrnia (#4)
0f3e7b2 Añade un pie de página con la licencia (#6)
```
{{% /details %}}

---

## Ejercicio 6.3 · Cambios pedidos

{{< practica num="6.3" tipo="Guiada" duracion="30 min" nivel="2" ra="Integración continua" entorno="Git · GitHub" entrega="no" >}}

1. Una persona abre una PR que añade una ruta **con un error a propósito** (por ejemplo, una altura imposible o un enlace roto).
2. Otra la revisa con **Request changes** explicando el problema.
3. La autora lo corrige con un commit nuevo en la misma rama y hace `push`. Responde al comentario y lo marca como resuelto.
4. La revisora aprueba y se fusiona.

{{% details "Solución" %}}
```bash
# autora, después de la revisión:
git switch feature/7-guadalest
sed -i 's/11290 m/1129 m/' rutes/guadalest.html
git commit -am "Corrige la altura de Guadalest"
git push
```

En la PR aparece el commit nuevo y la revisión anterior pasa a *Outdated* en esa línea. La autora pulsa *Re-request review* para avisar a la revisora.
{{% /details %}}

---

## Ejercicio 6.4 · Conflicto en una PR

{{< practica num="6.4" tipo="Autónoma" duracion="30 min" nivel="3" ra="Integración continua" entorno="Git · GitHub" entrega="no" >}}

Dos personas abren a la vez sendas PR que añaden su ruta **a la lista de `index.html`, en la misma línea**. Se fusiona la primera. La segunda ve *This branch has conflicts*. Resolvedlo **desde la terminal** en la rama de la segunda PR, de modo que la lista tenga las dos rutas, y fusionad.

{{% details "Solución" %}}
```bash
git switch feature/8-ifac
git pull origin main
```

```text
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
```

```bash
nano index.html            # deja los dos <li>, quita las marcas
git add index.html
git commit --no-edit
git push
```

La PR se actualiza, desaparece el aviso de conflicto y se puede fusionar. GitHub también tiene un botón *Resolve conflicts* para conflictos sencillos, pero en la terminal ves y pruebas el resultado antes de subirlo.
{{% /details %}}

---

## Ejercicio 6.5 · Contribuir desde un fork

{{< practica num="6.5" tipo="Guiada" duracion="30 min" nivel="2" ra="Todas" entorno="Git · GitHub" entrega="Enlace a la PR" >}}

Cada persona del grupo hace un **fork** del repositorio de **otro grupo**, añade una ruta de su comarca y abre una PR hacia el repositorio original. El otro grupo la revisa y la fusiona. Después, la persona sincroniza su fork con el original usando el remoto `upstream`.

{{< ilustra id="ud06-p-fork" alt="Recorrido de una contribución con fork: el repositorio original, tu copia en GitHub, tu clon en el equipo y la pull request de vuelta al original." pie="Los tres repositorios del ejercicio y qué orden une cada par." >}}

{{% details "Solución" %}}
```bash
# GitHub: Fork en el repositorio del otro grupo
git clone git@github.com:<tu-usuario>/rutes.git rutes-fork && cd rutes-fork
git remote add upstream https://github.com/<otro-grupo>/rutes.git
git switch -c ruta-calderona
echo "<h2>Serra Calderona</h2><p>Garbí · 593 m</p>" > rutes/garbi.html
git add . && git commit -m "Añade la ruta del Garbí"
git push -u origin ruta-calderona
# GitHub: Contribute → Open pull request
# tras la fusión:
git switch main && git fetch upstream && git merge upstream/main && git push
```
{{% /details %}}

---

## Reto 6.6 · `main` protegida

{{< practica num="6.6" tipo="Reto" duracion="30 min" nivel="3" ra="Metodología DevOps" entorno="GitHub · Rulesets" entrega="Captura de las reglas" >}}

Configurad un *ruleset* para `main` que exija PR con **una aprobación**, que anule la aprobación si llegan commits nuevos, que exija resolver las conversaciones y que impida forzar. Añadid un fichero `.github/CODEOWNERS` para que todo lo que toque `css/` lo revise siempre la misma persona. Demostrad que:

1. Un `git push` directo a `main` se rechaza.
2. Una PR que toca `css/` pide automáticamente la revisión de esa persona.

{{% details "Solución" %}}
*Settings → Rules → Rulesets → New branch ruleset*: *Target branches* `Include default branch`, y activar *Restrict deletions*, *Require a pull request before merging* (1 aprobación, *Dismiss stale pull request approvals when new commits are pushed*, *Require conversation resolution before merging*) y *Block force pushes*. *Enforcement status: Active*.

```text
# .github/CODEOWNERS
css/   @laia-ferrer
```

```bash
git switch main && echo "prova" >> README.md && git commit -qam "Prueba" && git push
```

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
```

Deshaz el commit de prueba con `git reset --hard origin/main` (no estaba subido). Para que CODEOWNERS sea **obligatorio**, activa también *Require review from Code Owners* en el ruleset.
{{% /details %}}
