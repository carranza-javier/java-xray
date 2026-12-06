# Java X-Ray

**See what happens in memory.** Java X-Ray is an interactive web app that teaches how Java really works under the surface, starting with the memory model: the stack, the heap and references. Each exercise follows the same method: read a small program, predict what it prints, draw its memory, then check your prediction step by step.

[Versión en español más abajo](#versión-en-español)

## How it works

1. **Predict.** You only see the code. Before any animation, you draw memory at a given moment (write what each cell contains, drag arrows from reference cells to objects, create the objects you think exist) and type what each `println` prints.
2. **Check.** The program runs step by step (Previous / Next / Play). The current line is highlighted, frames are pushed and destroyed, every cell that holds an address gets an arrow to its object, orphaned objects are marked and the console fills up.
3. **Learn from the gap.** If your prediction was wrong, the animation stops at the exact step where your idea and reality split, with a short explanation of the misconception.

## Rules the app teaches

- `=` always copies the content of one cell into another. It never links variables.
- A primitive variable contains its value. An object variable contains an address; the object lives on the heap.
- Only what is left of `=` changes: `p.edad = x` changes the object, `p = x` changes the cell `p`.
- Every method call creates a frame with new cells for its parameters, which receive copies. Java always passes by value.
- `null` is a value that lives in a cell, never in an object.
- An object that no cell can reach is orphaned and the garbage collector cleans it up.
- `==` compares the content of two cells (values or addresses).

## Project structure

Everything lives in a single self-contained `index.html` (HTML, CSS and JavaScript, no build step, no backend). It works on mobile and desktop, in light and dark mode, in English and Spanish.

Exercises are pure data. Each one defines its code, its execution steps as small memory operations (`call`, `return`, `new`, `declare`, `set`, `setField`, `print`), the snapshot the student must draw and optional hints for typical mistakes. The engine simulates the steps, derives every memory state, highlights what changed, detects orphans and grades the drawing structurally (the invented addresses don't matter, only which object each arrow reaches). Adding an exercise never requires touching the engine. Data errors are reported in the page on load.

Adding a language means adding one block to the `UI` dictionary and the matching key to each localized field of the exercises.

## Running it

Open `index.html` in a browser. To publish it, enable GitHub Pages for the repository (branch `main`, root folder).

## Roadmap

The memory model is the first module. The goal is to keep growing towards more advanced topics with the same predict, draw and check method.

---

## Versión en español

**Mira lo que pasa en la memoria.** Java X-Ray es una aplicación web interactiva que enseña cómo funciona Java por dentro, empezando por el modelo de memoria: el stack, el heap y las referencias. Todos los ejercicios siguen el mismo método: leer un programa pequeño, predecir qué imprime, dibujar su memoria y comprobar la predicción paso a paso.

### Cómo funciona

1. **Predice.** Solo ves el código. Antes de cualquier animación dibujas la memoria en un momento concreto (escribes qué contiene cada celda, arrastras flechas desde las celdas de referencia hasta los objetos, creas los objetos que crees que existen) y escribes qué imprime cada `println`.
2. **Comprueba.** El programa se ejecuta paso a paso (Anterior / Siguiente / Reproducir). Se resalta la línea actual, los frames se apilan y se destruyen, cada celda que guarda una dirección tiene una flecha hasta su objeto, los objetos huérfanos se marcan y la consola se va llenando.
3. **Aprende del fallo.** Si tu predicción era incorrecta, la animación se detiene en el paso exacto donde tu idea y la realidad se separan, con una explicación corta del error.

### Reglas que enseña la app

- El `=` siempre copia el contenido de una celda en otra. Nunca crea vínculos entre variables.
- Una variable primitiva contiene el valor. Una variable de tipo objeto contiene una dirección; el objeto vive en el heap.
- Solo cambia lo que está a la izquierda del `=`: `p.edad = x` cambia el objeto, `p = x` cambia la celda `p`.
- Cada llamada a un método crea un frame con celdas nuevas para sus parámetros, que reciben copias. Java pasa siempre por valor.
- `null` es un valor que vive en una celda, nunca en un objeto.
- Un objeto al que no llega ninguna celda queda huérfano y lo limpia el recolector de basura.
- `==` compara el contenido de dos celdas (valores o direcciones).

### Estructura del proyecto

Todo está en un único `index.html` autocontenido (HTML, CSS y JavaScript, sin compilación ni backend). Funciona en móvil y escritorio, en modo claro y oscuro, en inglés y en español.

Los ejercicios son solo datos. Cada uno define su código, sus pasos de ejecución como pequeñas operaciones de memoria (`call`, `return`, `new`, `declare`, `set`, `setField`, `print`), la foto de memoria que el alumno debe dibujar y pistas opcionales para los errores típicos. El motor simula los pasos, calcula cada estado de la memoria, resalta lo que cambia, detecta los huérfanos y corrige el dibujo por su estructura (las direcciones inventadas dan igual, solo cuenta a qué objeto llega cada flecha). Añadir un ejercicio nunca obliga a tocar el motor. Los errores en los datos se muestran en la página al cargar.

Añadir un idioma consiste en añadir un bloque al diccionario `UI` y la clave correspondiente en cada campo traducible de los ejercicios.

### Cómo usarla

Abre `index.html` en el navegador. Para publicarla, activa GitHub Pages en el repositorio (rama `main`, carpeta raíz).

### Hoja de ruta

El modelo de memoria es el primer módulo. La idea es seguir creciendo hacia temas más avanzados con el mismo método: predecir, dibujar y comprobar.
