### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.

Cuando una función llama a otra, JavaScript necesita recordar quién la llamó y en qué  está punto del código, para poder volver atrás cuando la función termine.
Aquí es donde entra el Call Stack (pila de llamadas).

Imagina que eres un chef preparando un menú de varios platos.

Empiezas cocinando la entrada (función entrada()),

pero mientras la haces, te das cuenta de que necesitas preparar una salsa especial (función sasa()l).
Entonces dejas la entrada “en pausa”, haces la salsa, y cuando terminas la salsa, vuelves a la entrada.

El Call Stack funciona igual:
es una pila donde JavaScript apila las funciones que están en ejecución, y las quita cuando terminan.
on salsa() {
  console.log("Preparando la salsa");
}
functi

function entrada() {
  console.log("Comenzando la entrada");
  salsa();
  console.log("Entrada lista");
}

entrada();