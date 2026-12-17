---
title: "Cómo usar el curso"
weight: 10
---

# Cómo usar el curso

## Cómo es cada unidad

| Página | Qué hay | Cómo usarla |
|---|---|---|
| **Aprende** | La explicación, con dibujos del historial, comparaciones con cosas cotidianas y cajas **Pruébalo** | Lee con la terminal abierta. Cada **Pruébalo** se hace en el momento: son dos o tres órdenes |
| **Practica** | Ejercicios guiados, autónomos y un reto, con la solución escondida | Intenta cada ejercicio sin mirar. Si te atascas más de diez minutos, abre la solución, entiéndela y **vuelve a hacerlo** sin mirar |

Al final de cada página **Aprende** hay un test de autoevaluación que se corrige solo, y cajas **¿Sabías que…?** y **Caso real** con historias verdaderas (con su fuente) que explican por qué las cosas son como son.

## Cómo leer los dibujos del historial

En casi todas las unidades verás dibujos como este. Cada círculo es un **commit** (una foto del proyecto) y las flechas van del commit nuevo al anterior, que es como lo guarda Git:

```mermaid
gitGraph
    commit id: "README"
    commit id: "portada"
    branch ruta-montgo
    commit id: "Montgó"
    checkout main
    commit id: "título"
    merge ruta-montgo
```

En la terminal verás lo mismo, pero de lado, con `git log --oneline --graph --all`:

```text
*   e1d4b2c (HEAD -> main) Merge branch 'ruta-montgo'
|\
| * c53dfb0 (ruta-montgo) Añade el Montgó
* | 73a03fa Cambia el título
|/
* 0b42cd0 Añade la portada
* 9070ede Añade el README del proyecto
```

## Tres consejos

1. **Mira antes y después.** `git status` antes de cada orden y después. En pocas semanas lo harás sin pensar, como mirar por el retrovisor.
2. **Lee los mensajes de Git.** Casi siempre te dicen qué ha pasado y qué orden escribir a continuación (`use "git add <file>..."`).
3. **No tengas miedo de romper.** Mientras hayas hecho commit, casi todo se puede recuperar (unidad 7). Por eso conviene hacer commits a menudo.

## Tiempos orientativos

| Unidad | Horas | Unidad | Horas |
|---|--:|---|--:|
| 1 · Qué es Git | 3 | 6 · Trabajo en equipo | 5 |
| 2 · Primeros commits | 4 | 7 · Reescribir la historia | 4 |
| 3 · Historia y deshacer | 3 | 8 · Herramientas | 4 |
| 4 · Ramas y fusiones | 5 | 9 · Buenas prácticas | 3 |
| 5 · Repositorios remotos | 4 | 10 · Proyecto final | 6 |

Las unidades 6 y 10 se disfrutan más **en grupo de tres**: cada persona hace de Laia, de Pere o de ti. Si estás solo, puedes simular a los compañeros con dos carpetas clonadas del mismo repositorio.
