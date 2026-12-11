# Java X-Ray

**See what happens in memory.** Java X-Ray is an interactive web app that teaches how Java really works under the surface, starting with the memory model: the stack, the heap and references. Each exercise follows the same method: read a small program, predict what it prints, draw its memory, then check your prediction step by step.

[Versión en español más abajo](#versión-en-español)

## How it works

1. **Predict.** You only see the code. Before any animation, you draw memory at a given moment (write what each cell contains, drag arrows from reference cells to objects, create the objects you think exist) and type what each `println` prints.
2. **Check.** The program runs step by step (Previous / Next / Play). The current line is highlighted, frames are pushed and destroyed, every cell that holds an address gets an arrow to its object, orphaned objects are marked and the console fills up.
3. **Learn from the gap.** If your prediction was wrong, the animation stops at the exact step where your idea and reality split, with a short explanation of the misconception.

If you just want to see the program run, press **Watch it run** instead. The same animation plays by itself, without grading your prediction, and you can try the exercise again whenever you want to test yourself.

The animation makes the copies visible: when a step copies a value or an address, a token flies from the source cell to the destination. New frames slide onto the stack and destroyed ones collapse, arrows that stop pointing to an object retract into their cell, orphaned objects fade out and the console types each new line. Speed follows the Slow / Normal / Fast setting, and with reduced motion enabled no effect is played.

## Exercises

1. **Copying an int vs copying a reference.** The same `=` on an `int` and on a `Person` reference, and what happens when the copy changes.
2. **Reassigning a reference leaves the old object alone.** A reference gets a new object; the first object and the other reference are untouched.
3. **Both cases in one program.** An `int` and a reference copied and incremented side by side, then the copied reference gets a new object.
4. **Three methods, three effects.** One method gets an `int`, another changes the object it receives and a third tries to replace it.
5. **A method that changes its parameters.** An object and an `int` passed to a method that assigns `100`, changes a field and sets its parameter to `null`.
6. **What `==` compares.** Two equal `int` values, two objects with the same content and two references to the same object.
7. **new String and ==.** Two `new String("hola")` and a copied reference: `==` compares addresses, `equals` compares the text.
8. **Literals and the String pool.** Two equal literals share one pool object, while `new String` always creates a new one.
9. **toUpperCase does not change the String.** A call whose result is not stored creates an object that is orphaned at once, and `s` keeps its text.
10. **name = name.trim().** `trim` creates a new object and the `=` only changes the cell; the original `" Javi "` stays untouched.
11. **equals not defined: the one from Object.** `Person` does not define `equals`, so the inherited `return this == obj;` runs and compares addresses.
12. **An equals of our own.** `Person` overrides `equals(Object obj)`: the method goes to both objects and compares their fields.

Exercises 7 to 10 introduce `String`. String objects live on the heap and are shown with their address and their text in quotes. Literals live in the String pool, marked with a `pool` tag: all literals with the same text share a single object, and pool objects are never marked as orphans. `new String("...")` and String methods such as `toUpperCase` and `trim` always create a new object outside the pool.

Exercises 11 and 12 are about `equals` in your own classes. The frame of an instance method has an extra cell, `this`, which gets a copy of the address in the variable before the dot. When a class does not define `equals`, the code inherited from `Object` is shown while it runs. A cast such as `(Person) obj` is shown as a read: it changes neither the cell nor the object.

## Rules the app teaches

- `=` always copies the content of one cell into another. It never links variables.
- A primitive variable contains its value. An object variable contains an address; the object lives on the heap.
- Only what is left of `=` changes: `p.age = x` changes the object, `p = x` changes the cell `p`.
- Every method call creates a frame with new cells for its parameters, which receive copies. Java always passes by value.
- `null` is a value that lives in a cell, never in an object.
- An object that no cell can reach is orphaned and the garbage collector cleans it up.
- `==` compares the content of two cells (values or addresses), not the text of two Strings.
- `equals` is a method call: it goes to the object and compares its content.
- `String` is immutable: no method changes the object.
- Objects are created by `new` or by a method. The `=` only copies a value (here, an address) into a cell.
- Every class inherits from `Object`. The default `equals` compares addresses, just like `==`; an `equals` of your own goes to both objects and compares their content.
- `this` is the frame's cell that refers to the object the method was called on.
- The parameter of `equals` must be `Object`. With `@Override`, the compiler warns you if the signature does not match.

## Project structure

Everything lives in a single self-contained `index.html` (HTML, CSS and JavaScript, no build step, no backend). It works on mobile and desktop, in light and dark mode, in English and Spanish.

Exercises are pure data. Each one defines its code, its execution steps as small memory operations (`call`, `return`, `new`, `declare`, `set`, `setField`, `print`, and for Strings `literal` and `strcall`), the snapshot the student must draw and optional hints for typical mistakes. The engine simulates the steps, derives every memory state, highlights what changed, detects orphans and grades the drawing structurally (the invented addresses don't matter, only which object each arrow reaches). Adding an exercise never requires touching the engine. Data errors are reported in the page on load.

Identifiers are translated too. Each exercise keeps a single version of its code and steps with canonical (Spanish) identifiers, plus a `names` map such as `{ en: { Persona: 'Person', edad: 'age' } }`. The code, the frames, cells, classes, fields and every label are shown in the current language, so the English version reads `Person p = new Person();` and the Spanish one `Persona p = new Persona();`.

Adding a language means adding one block to the `UI` dictionary, the matching key to each localized field of the exercises and, if needed, a `names` map for that language.

Calling `jxSelfTest()` in the browser console checks every exercise in every language: it simulates and validates the data, grades the correct answer (everything must be right), triggers every hint and checks that it diverges at its own step, and looks for forbidden characters in the texts. It returns the list of failures, empty when everything is fine.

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

Si solo quieres ver cómo se ejecuta el programa, pulsa **Ver la ejecución**. La misma animación se reproduce sola, sin corregir tu predicción, y puedes repetir el ejercicio cuando quieras ponerte a prueba.

La animación hace visibles las copias: cuando un paso copia un valor o una dirección, una ficha vuela desde la celda de origen hasta la de destino. Los frames nuevos entran en la pila deslizándose y los destruidos se comprimen, las flechas que dejan de llegar a un objeto se retraen hacia su celda, los objetos huérfanos se apagan y la consola escribe cada línea nueva. La velocidad sigue el ajuste Lenta / Normal / Rápida, y con el movimiento reducido activado no se reproduce ningún efecto.

### Ejercicios

1. **Copiar un int frente a copiar una referencia.** El mismo `=` sobre un `int` y sobre una referencia a `Persona`, y qué pasa cuando cambia la copia.
2. **Reasignar una referencia no toca el objeto anterior.** Una referencia recibe un objeto nuevo; el primer objeto y la otra referencia no cambian.
3. **Los dos casos en el mismo programa.** Un `int` y una referencia copiados e incrementados en paralelo; después la referencia copiada recibe un objeto nuevo.
4. **Tres métodos, tres efectos.** Un método recibe un `int`, otro cambia el objeto que recibe y otro intenta sustituirlo.
5. **Un método que cambia sus parámetros.** Un objeto y un `int` pasan a un método que asigna `100`, cambia un campo y pone su parámetro a `null`.
6. **Qué compara `==`.** Dos `int` iguales, dos objetos con el mismo contenido y dos referencias al mismo objeto.
7. **new String y ==.** Dos `new String("hola")` y una referencia copiada: `==` compara direcciones y `equals` compara el texto.
8. **Literales y String pool.** Dos literales iguales comparten un único objeto del pool, mientras que `new String` siempre crea uno nuevo.
9. **toUpperCase no cambia el String.** Una llamada cuyo resultado no se guarda crea un objeto que queda huérfano al instante, y `s` conserva su texto.
10. **nombre = nombre.trim().** `trim` crea un objeto nuevo y el `=` solo cambia la celda; el `" Javi "` original no se toca.
11. **equals sin definir: el de Object.** `Persona` no define `equals`, así que se ejecuta el heredado, `return this == obj;`, que compara direcciones.
12. **Un equals propio.** `Persona` sobrescribe `equals(Object obj)`: el método va a los dos objetos y compara sus campos.

Los ejercicios 7 a 10 introducen `String`. Los objetos String viven en el heap y se muestran con su dirección y su texto entre comillas. Los literales viven en el String pool, marcados con la etiqueta `pool`: todos los literales con el mismo texto comparten un único objeto, y los objetos del pool nunca se marcan como huérfanos. `new String("...")` y los métodos de String como `toUpperCase` y `trim` crean siempre un objeto nuevo fuera del pool.

Los ejercicios 11 y 12 tratan `equals` en clases propias. El frame de un método de instancia tiene una celda extra, `this`, que recibe una copia de la dirección de la variable que va delante del punto. Cuando una clase no define `equals`, se muestra el código heredado de `Object` mientras se ejecuta. Un cast como `(Persona) obj` se muestra como una lectura: no cambia la celda ni el objeto.

### Reglas que enseña la app

- El `=` siempre copia el contenido de una celda en otra. Nunca crea vínculos entre variables.
- Una variable primitiva contiene el valor. Una variable de tipo objeto contiene una dirección; el objeto vive en el heap.
- Solo cambia lo que está a la izquierda del `=`: `p.edad = x` cambia el objeto, `p = x` cambia la celda `p`.
- Cada llamada a un método crea un frame con celdas nuevas para sus parámetros, que reciben copias. Java pasa siempre por valor.
- `null` es un valor que vive en una celda, nunca en un objeto.
- Un objeto al que no llega ninguna celda queda huérfano y lo limpia el recolector de basura.
- `==` compara el contenido de dos celdas (valores o direcciones), no el texto de dos String.
- `equals` es una llamada a un método: va al objeto y compara su contenido.
- `String` es inmutable: ningún método modifica el objeto.
- Quien crea un objeto es `new` o un método. El `=` solo copia un valor (aquí, una dirección) en una celda.
- Toda clase hereda de `Object`. El `equals` por defecto compara direcciones, igual que `==`; un `equals` propio va a los dos objetos y compara su contenido.
- `this` es la celda del frame que hace referencia al objeto sobre el que se llamó el método.
- El parámetro de `equals` debe ser `Object`. Con `@Override`, el compilador avisa si la firma no coincide.

### Estructura del proyecto

Todo está en un único `index.html` autocontenido (HTML, CSS y JavaScript, sin compilación ni backend). Funciona en móvil y escritorio, en modo claro y oscuro, en inglés y en español.

Los ejercicios son solo datos. Cada uno define su código, sus pasos de ejecución como pequeñas operaciones de memoria (`call`, `return`, `new`, `declare`, `set`, `setField`, `print`, y para String `literal` y `strcall`), la foto de memoria que el alumno debe dibujar y pistas opcionales para los errores típicos. El motor simula los pasos, calcula cada estado de la memoria, resalta lo que cambia, detecta los huérfanos y corrige el dibujo por su estructura (las direcciones inventadas dan igual, solo cuenta a qué objeto llega cada flecha). Añadir un ejercicio nunca obliga a tocar el motor. Los errores en los datos se muestran en la página al cargar.

Los identificadores también se traducen. Cada ejercicio tiene una sola versión de su código y sus pasos, con los identificadores canónicos en español, y un mapa `names` como `{ en: { Persona: 'Person', edad: 'age' } }`. El código, los frames, las celdas, las clases, los campos y todas las etiquetas se muestran en el idioma actual, así que la versión inglesa dice `Person p = new Person();` y la española `Persona p = new Persona();`.

Añadir un idioma consiste en añadir un bloque al diccionario `UI`, la clave correspondiente en cada campo traducible de los ejercicios y, si hace falta, un mapa `names` para ese idioma.

Al llamar a `jxSelfTest()` en la consola del navegador se revisan todos los ejercicios en todos los idiomas: simula y valida los datos, corrige la respuesta correcta (todo debe salir bien), activa cada pista y comprueba que diverge en su propio paso, y busca caracteres prohibidos en los textos. Devuelve la lista de fallos, vacía si todo va bien.

### Cómo usarla

Abre `index.html` en el navegador. Para publicarla, activa GitHub Pages en el repositorio (rama `main`, carpeta raíz).

### Hoja de ruta

El modelo de memoria es el primer módulo. La idea es seguir creciendo hacia temas más avanzados con el mismo método: predecir, dibujar y comprobar.
