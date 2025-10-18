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

* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

El error Maximum call stack size exceeded significa que la pila de llamadas (Call Stack) se llenó — es decir, el programa llamó funciones sin parar, sin dejar que terminen, hasta que JavaScript ya no pudo manejar más.

En otras palabras, el programa entró en un bucle infinito de llamadas.
Esto sucede sobre todo cuando una función se llama a sí misma (recursión) sin una condición para detenerse.

function uno() {
  dos();
}

function dos() {
  uno();
}

uno();
* **2.1.** Un callback es simplemente una función que se pasa como argumento a otra función para que se ejecute después de que algo ocurra.
Es como decirle a JavaScript:

“Cuando termines esta tarea, llama a esta otra función.”

* **2.2.**
¿Qué es Callback Hell / Pyramid of Doom?

Este concepto se refiere a una situación en la que en el código asíncrono de JavaScript se utilizan muchas funciones callback anidadas, una dentro de otra, de modo que el código se desplaza continuamente hacia la derecha, formando una especie de pirámide. 
GeeksforGeeks
+2
docs.rajandangi.com.np
+2

Las características comunes incluyen:

Cada operación asíncrona depende del resultado de la anterior, y por tanto se llama desde el callback de la anterior. 
GeeksforGeeks
+1

Gran indentación (espacios/tabulaciones) porque cada nivel añade otra capa de función anónima.

Manejo de errores complejo: hay que comprobar errores en cada nivel. 
GeeksforGeeks

Difícil de leer, de razonar su flujo, de mantener o ampliar.

Una característica gráfica lo llama “Pyramid of Doom” porque visualmente el código va hacia la derecha y hacia abajo en forma de pirámide.


function paso1(data, callback) {
  setTimeout(() => {
    console.log("Paso 1 con:", data);
    callback(data + "→1");
  }, 1000);
}

function paso2(data, callback) {
  setTimeout(() => {
    console.log("Paso 2 con:", data);
    callback(data + "→2");
  }, 1000);
}

function paso3(data, callback) {
  setTimeout(() => {
    console.log("Paso 3 con:", data);
    callback(data + "→3");
  }, 1000);
}

// Aquí se hace la anidación:
paso1("inicio", (resultado1) => {
  paso2(resultado1, (resultado2) => {
    paso3(resultado2, (resultado3) => {
      console.log("Final:", resultado3);
    });
  });
});

En este ejemplo:

paso1 llama a su callback, que a su vez invoca paso2.

paso2 llama a su callback que invoca paso3.

Finalmente, en paso3 se imprime el resultado.
Puedes ver que cada nivel está “anidado” dentro del callback del nivel anterior → se empieza a formar la pirámide.

Este estilo de código se menciona directamente en artículos de callback hell como ilustración.

Hay varias razones:

Legibilidad: Con muchas anidaciones, el código se hace difícil de leer. No se ve claramente el flujo “qué sucede después de qué”.

Mantenimiento: Añadir una nueva operación intermedia o modificar el orden se vuelve engorroso. Si quieres insertar “paso 2.5”, tienes que romper la estructura, agregar un nivel más.

Manejo de errores: Cuando cada callback podría fallar, tienes que escribir comprobaciones de error en cada nivel. Eso lleva a código repetitivo y propenso a errores. 
GeeksforGeeks

Control del flujo: Cuando tantas funciones dependen unas de otras, se pierde claridad sobre cuándo termina todo, qué sucede si uno de los pasos falla o si se desea abortar el proceso.

Escalabilidad: Para tareas más complejas (muchos pasos, condicionales, bucles) la estructura “anidada” se vuelve ingobernable. Tal como lo señalan los expertos: “callbacks no escalan bien para más de dos o tres operaciones asincrónicas”.


### Pregunta 3: El Mundo de las APIs 

Una API (Application Programming Interface) es como un menú de botones o servicios que una aplicación ofrece para que otras puedan hablar con ella o usar sus funciones, sin tener que entender su interior.

Cuando entras a una app del clima, esa app no tiene todos los datos del tiempo dentro.

En cambio, pide los datos a un servicio externo a través de una API del clima (por ejemplo, de Google o OpenWeather).

Esa API le devuelve la información (temperatura, humedad, etc.) para que la app te la muestre.

**3.2**
Una API REST (Representational State Transfer) es una forma de organizar y comunicar información entre un cliente y un servidor usando reglas muy claras.
Podríamos decir que es una API que habla el idioma de la web.

Principios o características principales:

Usa HTTP →
Se basa en los mismos métodos que usa tu navegador:

GET → pedir información

POST → crear algo nuevo

PUT → actualizar algo existente

DELETE → eliminar algo

**2**
Recursos con URLs claras →
Cada “cosa” tiene su propia dirección web (URL).
Ejemplo:

/usuarios → todos los usuarios

/usuarios/3 → el usuario con id 3

Sin estado (Stateless) →
El servidor no recuerda nada entre una petición y otra.
Cada solicitud debe incluir toda la información necesaria (por ejemplo, el token de autenticación).

Separación entre cliente y servidor →
El cliente (por ejemplo, una app web) solo pide y muestra los datos;
el servidor solo los gestiona y los envía.

En resumen:

Una API REST es como un conjunto de reglas de cortesía para hablar con un servidor: todo está bien organizado, sin memoria entre pasos, y usando los métodos estándar de la web.

**3.3**
/api/character/30
 Por tanto, al hacer una petición GET a esa dirección, la API te devolverá los datos del personaje #2, por ejemplo (resumen simplificado):

**3.4**
Son herramientas para probar y explorar APIs sin necesidad de escribir código todavía.
Te permiten enviar solicitudes (requests) a un servidor y ver las respuestas (responses) directamente, como si fueras el programa que usa la API.
Su función principal:

 Probar cómo responde una API antes o mientras estás desarrollando tu aplicación.
Con ellas puedes:
Hacer peticiones GET, POST, PUT, DELETE, etc.
Ver fácilmente el código de estado (por ejemplo, 200 OK o 404 Not Found).
Leer el contenido devuelto por la API (normalmente en JSON).
Probar distintos parámetros, cabeceras (headers) o tokens de autenticación.
Guardar tus pruebas en colecciones para reutilizarlas después.

**3.5**
**Códigos 100–199 → Informativos**
Propósito: Indican que la solicitud fue recibida y el servidor sigue procesándola.
Qué significan: Son respuestas temporales, no finales.

Ejemplo:

100 Continue → El cliente puede seguir enviando el resto de la solicitud (por ejemplo, el cuerpo de un archivo grande).

**Códigos 200–299 → Éxito**
Propósito: Indican que la solicitud fue exitosa.
Qué significan: El servidor entendió, procesó y devolvió lo esperado.
💬 “Todo correcto, aquí tienes lo que pediste.”

Ejemplos:

200 OK → Todo salió bien (respuesta más común).

**Códigos 300–399 → Redirecciones**
Propósito: Indican que el cliente debe ir a otra URL o tomar una acción adicional.
Qué significan: El recurso no está en esta dirección, sino en otra.
💬 “Lo que buscas está allá.”

Ejemplo:

301 Moved Permanently → El recurso se movió de forma permanente a una nueva dirección.

**Códigos 400–499 → Errores del cliente**
Propósito: Indican que la solicitud está mal hecha o el cliente no tiene permiso.
Qué significan: El error viene del lado del usuario (el navegador o tu app).
Ejemplos:
400 Bad Request → La solicitud tiene un formato incorrecto.
El error está en lo que me pediste.”

**Códigos 500–599 → Errores del servidor**
Propósito: Indican que el servidor falló al procesar una solicitud válida.
Qué significan: El error viene del lado del servidor, no del cliente.
500 Internal Server Error → Error general del servidor.
“El problema es mío, no tuyo.”

**5**
Las palabras clave async y await son una forma moderna y más clara de manejar código asíncrono en JavaScript — es decir, tareas que toman tiempo, como pedir datos a una API o leer un archivo.
**async**
Se coloca antes de una función para decirle a JavaScript que esa función va a trabajar de forma asíncrona.
 Automáticamente, esa función devuelve una Promise.
 **await**
 Solo se puede usar dentro de una función async.
Sirve para esperar que una Promise se resuelva antes de seguir con la siguiente línea.
async → declara una función que trabaja con promesas.
await → “espera” que la promesa se cumpla antes de continuar.

****
Antes de que existieran async y await, el manejo de código asíncrono en JavaScript se hacía encadenando promesas así:
¿Qué problema tiene esto?
Cuando hay muchas operaciones encadenadas, el código se vuelve difícil de leer.
Si necesitas manejar errores en puntos específicos, se complica.
Cuesta seguir el flujo lógico (qué pasa primero, después y al final).

**5.2**
**Azúcar sintáctico**
Es una forma de decir que no crea nada nuevo, solo hace más fácil y agradable de escribir algo que ya existía.
En este caso, async/await no reemplaza a las Promises,
simplemente ofrece una sintaxis más limpia y legible para usarlas.

Las promesas siguen siendo la base.

async/await es solo otra manera de escribir el mismo flujo, sin cambiar cómo funciona por dentro.
Decir que async/await es “azúcar sintáctico” sobre las promesas significa que no cambia su funcionamiento,
solo mejora la forma de escribir y entender el código que ya usaba promesas.

***5.3**
Vamos a tomar el ejemplo del Callback Hell / Promises de antes (donde simulábamos pasos con setTimeout) y lo reescribiremos usando async/await y un bloque try...catch.

Primero convertimos cada paso en una Promise,
y luego usamos await para ejecutar cada una de forma secuencial:


// Cada paso devuelve una Promise
function paso1(data) {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("Paso 1 con:", data);
      resolve(data + "→1");
    }, 1000);
  });
}

function paso2(data) {
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log("Paso 2 con:", data);
      resolve(data + "→2");
    }, 1000);
  });
}

function paso3(data) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log("Paso 3 con:", data);
      // simulamos un error si el dato contiene "error"
      if (data.includes("error")) {
        reject("❌ Error en el paso 3");
      } else {
        resolve(data + "→3");
      }
    }, 1000);
  });
}

// Función principal con async/await
async function ejecutarPasos() {
  try {
    let resultado1 = await paso1("inicio");
    let resultado2 = await paso2(resultado1);
    let resultado3 = await paso3(resultado2);
    console.log("✅ Proceso completado:", resultado3);
  } catch (error) {
    console.error("⚠️ Se produjo un error:", error);
  }
}

ejecutarPasos();


Usamos await para esperar que cada paso termine antes de seguir.
Todo está dentro de un try...catch para manejar errores fácilmente.
El código se lee de arriba a abajo, más limpio y entendible.






