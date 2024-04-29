¿Qué tipo de bucles hay en JavaScript?
Los bucles nos permiten repetir el código, de forma fácil y rápida, las veces que lo necesitemos.

La forma de funcionamiento es la siguiente: image

Fuente: lenguajejs.com

Hay muchos diferentes tipos de bucles, pero esencialmente, todos hacen lo mismo: repiten una acción varias veces. Los diversos mecanismos de bucle ofrecen diferentes formas de definir los puntos de inicio y terminación del bucle. En JavaScript podemos realizar los siguientes tipos de bucles principalmente: while, do...while y for.

Bucle while.

El bucle while es uno de los bucles más simples que podemos crear. Tiene tres partes: la inicialización de la variable contador, la condición planteada y el incremento deseado.

Con el siguiente ejemplo de sintaxis del código podemos entender su forma de funcionar:

let i = 0;  // Inicialización de la variable contador

// Condición: Mientras la variable contador sea menor de 5 while (i < 5) { console.log("Valor de i:", i);

i = i + 1; // Incrementamos el valor de i }

Los pasos que se realizan para comprender de lo que ocurre dentro del código anterior son los siguientes:

Antes de empezar i = undefined Antes de comenzar el programa. Iteración #1 i = 0 ¿(0 < 5)? Verdadero. Mostramos 0 por pantalla. i = 0 + 1 Iteración #2 i = 1 ¿(1 < 5)? Verdadero. Mostramos 1 por pantalla. i = 1 + 1 Iteración #3 i = 2 ¿(2 < 5)? Verdadero. Mostramos 2 por pantalla. i = 2 + 1 Iteración #4 i = 3 ¿(3 < 5)? Verdadero. Mostramos 3 por pantalla. i = 3 + 1 Iteración #5 i = 4 ¿(4 < 5)? Verdadero. Mostramos 4 por pantalla. i = 4 + 1 Iteración #6 i = 5 ¿(5 < 5)? Falso. Salimos del bucle.

La operación i = i + 1 es lo que se suele llamar un incremento de una variable. Es muy común simplificarla como i++, que hace exactamente lo mismo: aumenta en 1 su valor.

Bucle do...while.

Es una variación del bucle while. La diferencia fundamental, a parte de variar un poco la sintaxis, es que este tipo de bucle siempre se ejecuta una vez, al contrario que el bucle while que en algún caso podría no ejecutarse nunca.

Veamos un ejemplo práctico de sintaxis:

let i = 5;

do { console.log("Hola a todos"); i = i + 1; } while (i < 5);

console.log("Bucle finalizado");

En el código podemos observar lo siguiente: En lugar de utilizar un while desde el principio junto a la condición, escribimos do. El while con la condición se traslada al final del bucle. Lo que ocurre en este caso es que el interior del bucle se realiza siempre, y sólo se analiza la condición al terminar el bucle, por lo que aunque no se cumpla, se va a realizar al menos una vez. Este tipo de buble es interesante cuando queremos establecer un bucle pero queremos que siempre se realice una vez, independientemente de si cumple o no la condición.

Bucle for.

El bucle for es quizás uno de los más utilizados en el mundo de la programación. Para entender su funcionamiento, vamos a tomar como referencia el ejemplo anterior utilizado para el bucle while:

// for (inicialización; condición; incremento) for (let i = 0; i < 5; i++) { console.log("Valor de i:", i); }

La descrición del código es el siguiente: Separamos por ; lo que establecemos dentro de los paréntesis del for. Lo primero es la inicialización let i = 0. Esto ocurre sólo una vez antes de empezar el bucle. Lo segundo es la condición i < 5. Esto se comprueba al principio de cada iteración. Lo tercero es el incremento i++, es decir, i = i + 1. Esto ocurre al final de cada iteración.

Podemos observar que la sintaxis de un bucle for es mucho más compacta y rápida de escribir que la de un bucle while, sin embargo puede parecernos más críptica cuando la vemos por primera vez.

La sintaxis del bucle for es mucho más práctica porque te obliga a escribir la inicialización, la condición y el incremento antes del propio bucle, y eso hace que no te olvides de estos tres puntos fundamentales, cosa que suele ocurrir en los bucles while, lo que suele desembocar en un bucle infinito. Aunque también puede ocurrir en el bucle for, suele ser menos habitual.

Interrupción de bucles. Por norma general, un buen hábito de programación cuando creamos bucles es pensar la forma de hacer que esos bucles siempre vayan desde un número inicial a un número final y terminen las repeticiones. De esta forma son predecibles y fáciles de leer. Sin embargo, en algunas ocasiones nos puede interesar hacer interrupciones o saltos de iteraciones para conseguir algo más específico que con un bucle íntegro es más complejo de conseguir.

Para interrumpir un bucle utilizaremos break, tanto en bucles while como en bucles for.

Veamos unos ejemplos.

for (let i = 0; i < 11; i++) { if (i == 5) { break; }

console.log("Valor de i:", i); }

En este caso, se van a realizar las iteraciones desde el 0 al 4, y cuando lleguemos a la iteración 5, se entrará en el if y como cumple su condición, se hará un break y se abandonará el for, continuando el resto del programa.

Siguiendo el mismo ejemplo, con while haríamos lo siguiente:

let i = 0;

while (i < 11) { if (i == 5) { break; }

console.log("Iteración número ", i); i = i + 1; }

console.log("Bucle finalizado.")

En este caso, no hay conflicto con los bucle while, ya que el break no vuelve a evaluar la condición del bucle, sino que directamente abandona el bucle while, por lo que es seguro utilizarlo tanto en for como en while.

No obstante, recuerda que estas interrupciones sólo deben usarse en casos muy específicos. Siempre es preferible que el bucle sea predecible y no tenga demasiadas situaciones excepcionales que interrumpan el flujo, ya que a la larga son difíciles de modificar y mantener.

Salta un bucle. Puede ocurrir que queramos saltarnos una iteración concreta. Por ejemplo, queremos hacer un bucle que muestre los números del 0 al 10, pero queremos que el número 5 se lo salte y no lo muestre, continuando con el resto.

Para eso podemos hacer uso de continue, que es una sentencia que al llegar a ella dentro de un bucle, el programa salta y abandona esa iteración, volviendo al principio del bucle.

Veamos un ejemplo:

for (let i = 0; i < 11; i++) { if (i == 5) { continue; }

console.log("Valor de i:", i); }

En este caso se van a realizar las iteraciones desde 0 hasta 4, en la iteración del 5 se entrará en el if y se evaluará como verdadera, ejecutando el continue y saltando a la siguiente iteración. Por lo tanto continuará desde la iteración 6 hasta la 10.

En resumen, la iteración 5 nunca llegará al console.log, por lo que no se mostrará por pantalla.

Bucles infinitos.

Tenemos que prestar mucha atención si utilizamos continue con un bucle while, puesto que puedemoss crear un bucle infinito como el del siguiente ejemplo:

let i = 0;

while (i < 11) {

if (i == 5) { continue; //¡¡¡CUIDADO!!!, bucle infinito }

console.log("Iteración número ", i); i = i + 1; }

console.log("Bucle finalizado.")

En este código podemos observar que el incremento que tenemos en la última línea dentro del bucle i = i + 1;, a diferencia del bucle for, no ocurre en el bucle while dentro del if, por lo que en la iteración 5, se entrará en el bucle if, el continue hará que saltes al principio del bucle pero no se incrementará el contador porque en ningún caso estamos pasando por el incremento. Por esa razón, nos quedaremos en un eterno bucle infinito, salvo que incluyamos un incremento dentro del if y antes del continue.

La diferencia del continue en el bucle while y en el bucle for, es que en el primero, el incremento se hace de forma manual y se tiene que llegar explícitamente a esa parte para incrementar el valor del contador. En el caso del for, el incremento va incluido en la parte entre paréntesis, por lo que al hacer el continue se incrementa automáticamente.

¿Cuáles son las diferencias entre const, let y var?

Para responder a esta pregunta creo que es interesante ver la evolución que ha tenido JavaScript en el tiempo. Nota explicativa para comprender mejor el gráfico: ECMAScript es una especificación de lenguaje de scripting en la que se basa JavaScript. Ecma International está a cargo de estandarizar ECMAScript.

Declaración de variable var. Antes de la llegada de ECMASCRIPT-6, las declaraciones var eran las que se utilizaban. Pero su uso daba algunos problemas a la hora de programar con ellas.

Problema número 1, relacionado con el ámbito de var. El ámbito, significa esencialmente dónde están disponibles estas variables para su uso. Las declaraciones var tienen un ámbito global o un ámbito de función/local.

El ámbito es global cuando una variable var se declara fuera de una función. Esto significa que cualquier variable que se declare con var fuera de una función está disponible para su uso en toda la pantalla.

var tiene un ámbito local cuando se declara dentro de una función. Esto significa que está disponible y solo se puede acceder a ella dentro de esa función.

Para entenderlo mejor, vemos el siguiente ejemplo.

var saludar = "hey, hola";

function nuevaFuncion() {
    var hola = "hola";
}
Aquí, saludar tiene un ámbito global porque existe fuera de la función mientras que hola tiene un ámbito local. Así que no podemos acceder a la variable hola fuera de la función. Así que si realizamos esto:

var tester = "hey, hola";

function nuevaFuncion() {
    var hola = "hola";
}
console.log(hola); // error: hola is not defined
Obtendremos un error que se debe a que hola no está disponible fuera de la función.

Problema número 2, relacionado con que las variables realizadas con var se pueden volver a declarar y modificar. Esto significa que podemos hacer esto dentro del mismo ámbito y no obtendremos un error.

var saludar = "hey, hola";
var saludar = "dice Hola tambien";
y esto también

var saludar = "hey, hola";
saludar = "dice Hola tambien";
Problema número 3, relacionado con el denominado hoisting de var. Hoisting es un mecanismo de JavaScript en el que las variables y declaraciones de funciones se mueven a la parte superior de su ámbito antes de la ejecución del código. Esto significa que si codificamos de la siguiente forma:

console.log (saludar);
var saludar = "dice hola"
se interpretará así:

var saludar;
console.log(saludar); // saludar is undefined
saludar = "dice hola"
Entonces las variables con var se elevan a la parte superior de su ámbito y se inicializan con un valor de undefined.

Problema número 4, relacionado la forma en la que var se comporta. Veamos un ejemplo de código:

var saludar = "hey, hola";
var tiempos = 4;

if (tiempos > 3) {
    var saludar = "dice Hola tambien"; 
}

console.log(saludar) // "dice Hola tambien"
Vemos que si tiempos > 3 devuelve true, saludar se redefine para "dice Hola tambien". Esto no es un problema si queremos redefinir saludar de manera global, pero se convierte en un problema cuando no te das cuenta de que la variable saludar había sido definida ya antes.

Si hemos utilizado saludar en otras partes de tu código, obtendremos un resultado inesperado. Esto probablemente causará muchos errores en nuestro código.

Para poder mejorar la forma de utilizar la declaración de variables de una manera más apropiada y sin problemas, como ya se ha indicado, en el año 2015, con

Tras la llegada de ECMASCRIPT-6, se han podido utilizar dos nuevas declaraciones de variables para programar: let y const. Veamos que ofrecen cada una de ellas.

Declaración de variable let. let es una mejora de las declaraciones que antes se realizaban con var y resuelve problemas que antes se daban.

Primera característica: let tiene un ámbito de bloque. Un bloque es un trozo de código delimitado por {}. Un bloque está entre llaves. Dicho de otra forma: todo lo que está dentro de llaves es un bloque.

Una variable declarada en un bloque con let solo está disponible para su uso dentro de ese bloque. Veamos esto con un ejemplo:

let saludar = "dice Hola"; let tiempos = 4;

if (tiempos > 3) { let hola = "dice Hola tambien"; console.log(hola);// "dice Hola tambien" } console.log(hola) // hola is not defined Vemos que el uso de hola fuera de su bloque (las llaves donde se definió) devuelve un error. Esto se debe a que las variables let tienen un alcance de bloque.

Segunda característica: let puede modificarse pero no volver a declararse. Al igual que var, una variable declarada con let puede ser actualizada dentro de su ámbito. A diferencia de var, una variable let no puede ser re-declarada dentro de su ámbito. Así que mientras esto funciona:

let saludar = "dice Hola";
saludar = "dice Hola tambien";
esto devolverá un error:

let saludar = "dice Hola";
let saludar = "dice Hola tambien"; // error: Identifier 'saludar' has already been declared
Sin embargo, si la misma variable se define en diferentes ámbitos, no habrá ningún error:

let saludar = "dice Hola";
if (true) {
    let saludar = "dice Hola tambien";
    console.log(saludar); // "dice Hola tambien"
}
console.log(saludar); // "dice Hola"
En este caso no nos da error porque ambas instancias son tratadas como variables diferentes, ya que tienen ámbitos diferentes.

Esto hace que let sea una mejor opción que var. Cuando se utiliza let, no hay que preocuparse de sí se ha utilizado un nombre para una variable antes, puesto que una variable solo existe dentro de su ámbito.

Además, como una variable no puede ser declarada más de una vez dentro de un ámbito, entonces el problema discutido anteriormente que ocurre con var no sucede.

Característica tercera: hoisting de let Al igual que var, las declaraciones let se elevan a la parte superior. A diferencia de var que se inicializa como undefined, la palabra clave let no se inicializa. Sí que si intentas usar una variable let antes de declararla, obtendrás un Reference Error.

Declaración de variable const. Las variables declaradas con const mantienen valores constantes.

Veamos qué similitudes tiene con la declaración let.

Similitud primera: la declaracione const tienen un ámbito de bloque. Al igual que las declaraciones let, solamente se puede acceder a las declaraciones const dentro del bloque en el que fueron declaradas.

Similitud segunda: const no puede modificarse ni volver a declararse Esto significa que el valor de una variable declarada con const s el mismo dentro de su ámbito. No se puede actualizar ni volver a declarar. Así que si declaramos una variable con const, no podemos hacer esto:

const saludar = "dice Hola";
saludar = "dice Hola tambien";// error: Assignment to constant variable. 
ni esto:

const saludar = "dice Hola";
const saludar = "dice Hola tambien";// error: Identifier 'saludar' has already been declared
Por lo tanto, toda declaración const, debe ser inicializada en el momento de la declaración.

Este comportamiento es algo diferente cuando se trata de objetos declarados con const. Mientras que un objeto const no se puede actualizar, las propiedades de este objeto sí se pueden actualizar. Como resultado, si declaramos un objeto const como este:

const saludar = {
    mensaje: "dice Hola",
    tiempos: 4
}
mientras que no podemos hacer esto:

saludar = {
    palabras: "Hola",
    numero: "cinco"
} // error:  Assignment to constant variable.
podemos hacer esto:

saludar.mensaje = "dice Hola tambien";
Esto actualizará el valor de saludar.mensaje sin devolver errores.

Similitud tercera: hoisting de const. Al igual que let, la declaración const se eleva a la parte superior, pero no se inicializan.

Así pues, resumiendo, las diferencias entre variables son, básicamente, cuatro:

Las declaraciones var tienen un ámbito global o un ámbito función/local, mientras que let y const tienen un ámbito de bloque. Las variables var pueden ser modificadas y re-declaradas dentro de su ámbito; las variables let pueden ser modificadas, pero no re-declaradas; las variables const no pueden ser modificadas ni re-declaradas. Todas ellas se elevan a la parte superior de su ámbito. Pero mientras que las variables var se inicializan con undefined, let y const no se inicializan. Mientras que var y let pueden ser declaradas sin ser inicializadas, const debe ser inicializada durante la declaración.

Fuente: freecodecamp.org ¿Qué es una función de flecha? La funcione flecha es una forma simple y concisa para crear funciones, que a menudo es mejor que la expresió de función.

Se llama función de flecha, porque se ve así:

let func = (arg1, arg2, ..., argN) => expression; Esto crea una función func que acepta los parámetros arg1..argN, luego evalúa la expression del lado derecho mediante su uso y devuelve su resultado.

En otras palabras, es la versión más corta de:

let func = function(arg1, arg2, ..., argN) { return expression; };

Lo podemos ver con el ejemplo concreto siguiente.

let sum = (a, b) => a + b;

/* Esta función de flecha es una forma más corta de:

let sum = function(a, b) { return a + b; }; */

console.log( sum(1, 2) ); // 3 Podemos ver que (a, b) => a + b significa una función que acepta dos argumentos llamados a y b. Tras la ejecución, evalúa la expresión a + b y devuelve el resultado.

Si solo tenemos un argumento, se pueden omitir paréntesis alrededor de los parámetros, lo que lo hace aún más corto.

Por ejemplo:

let double = n => n * 2; // Más o menos lo mismo que: let double = function(n) { return n * 2 }

console.log( double(3) ); // 6 Si no hay parámetros, los paréntesis estarán vacíos; pero deben estar presentes:

let sayHi = () => console.log("¡Hola!");

sayHi(); Las funciones de flecha se pueden usar de la misma manera que las expresiones de función.

Por ejemplo, para crear dinámicamente una función:

let age = prompt("What is your age?", 18);

let welcome = (age < 18) ? () => console.log('¡Hola!') : () => console.log("¡Saludos!");

welcome(); Las funciones de flecha pueden parecer desconocidas y poco legibles al principio, pero eso cambia rápidamente a medida que los ojos se acostumbran a la estructura.

Son muy convenientes para acciones simples de una línea.

También exite la función de flecha multilínea. La función de flecha que hemos visto anteriormente es muy simple. Toma los parámetros a la izquierda de =>, los evalúa y devuelve la expresión del lado derecho.

A veces necesitamos una función más compleja, con múltiples expresiones o sentencias. En ese caso debemos encerrarlos entre llaves. La diferencia principal es que las llaves necesitan usar un return para devolver un valor (tal como lo hacen las funciones comunes).

Un ejemplo.

let sum = (a, b) => { // la llave abre una función multilínea let result = a + b; return result; // si usamos llaves, entonces necesitamos un "return" explícito };

console.log( sum(1, 2) ); // 3

En resumen: La función de flecha es útil para acciones simples, especialmente las de una sola línea. La función de flecha puede ser utilizada de dos formas:

Sin llaves: (...args) => expression – el lado derecho es una expresión: la función la evalúa y devuelve el resultado. Pueden omitirse los paréntesis si solo hay un argumento, por ejemplo n => n*2. Con llaves: (...args) => { body } – las llaves nos permiten escribir varias declaraciones dentro de la función, pero necesitamos un return explícito para devolver algo.

¿Qué es la deconstrucción de variables? La denominada deconstrucción de variables es también denominada en español como desestructuración de variables. Es así como me voy a referir a ella a partir de ahora.

La asignación de desestructuración es una característica que tiene JavaScript desde ECMAScript-6.

La desestructuración es una expresión que hace posible extraer valores de las matrices, o propiedades de objetos, en otras variables. Es decir, podemos obtener datos de matrices y objetos, y asignarlos a variables. Veamos un ejemplo.

Antes de la aparición de la asignación de desestructuración, al querer extraer la información de una matriz, se hacía de la siguiente forma:

let introduccion = ["Hola", "yo" , "soy", "Sara"]; let saludo = introduccion[0]; let nombre = introduccion[3];

console.log(saludo);//"Hola" console.log(nombre);//"Sara"

Podemos ver que cuando queremos obtener los datos de una matriz, tenemos que hacer lo mismo una y otra vez.

La asignación de desestructuración hace que esto sea más fácil. Veamos primero la asignación de desestructuración con matrices y, después, la desestructuración de objetos.

Desestructuración básica de una matriz. Si queremos extraer datos de matrices, podemos hacer esto:

let introduccion = ["Hola", "yo" , "soy", "Sara"]; let [saludo, pronombre] = introduccion;

console.log(saludo);//"Hola" console.log(pronombre);//"yo" También podemos hacer esto con la matriz:

let [saludo, pronombre] = ["Hola", "yo" , "soy", "Sara"];

console.log(saludo);//"Hola" console.log(pronombre);//"yo"

Declarando variables antes de la asignación Las variables pueden ser declaradas antes de su asignación, algo como esto:

let saludo, pronombre; [saludo, pronombre] = ["Hola", "yo" , "soy", "Sara"];

console.log(saludo);//"Hola" console.log(pronombre);//"yo"

Nota que las variables son establecidas de izquierda a derecha. De esta manera la primera variable obtiene el valor del primer elemento de la matriz, la segunda variable obtiene el valor del segundo elemento de la matriz, y así sucesivamente.

Cómo excluir elementos en una matriz. Si, por ejemplo, queremos obtener el primer y el último elemento de nuestra matriz, lo haremos de la siguiente manera:

let [saludo,,,nombre] = ["Hola", "yo" ,"soy", "Sara"];

console.log(saludo);//"Hola" console.log(nombre);//"Sara"

Observamos que en lugar de usar una coma, usamos tres. La coma es usada para omitir valores en una matriz. Es decir, cuando deseamos omitir un elemento en una matriz, usemos una coma.

Veamos otro ejemplo excluyendo el primer y tercer elemento en la lista:

let [,pronombre,,nombre] = ["Hola", "yo" , "soy", "Sara"];

console.log(pronombre);//"yo" console.log(nombre);//"Sara"

Es la coma es la que hace la “magia”. Sí que si queremos excluir todos los elementos, haríamos lo siguiente:

let [,,,,] = ["Hola", "yo" , "soy", "Sara"];

Asignación del resto de una matriz. También podemos asignar algunos valores de una matriz a una variable y el resto a otra. Veamos cómo podríamos hacer esto:

let [saludo,...introduccion] = ["Hola", "yo" , "soy", "Sara"];

console.log(saludo);//"Hola" console.log(introduccion);//["yo", "soy", "Sara"] Usando este patrón, puedes obtener y asignar la parte de la matriz faltante a una variable.

Asignación de desestructuración con funciones Podemos extraer los datos de una matriz devuelto por una función. Digamos que tenemos una función que retorna una matriz, como en el ejemplo:

function obtenerArray() { return ["Hola", "yo" , "soy", "Sara"]; } let [saludo,pronombre] = obtenerArray();

console.log(saludo);//"Hola" console.log(pronombre);//"yo" Obtenemos los mismos resultados.

Usando valores por defecto Se pueden asignar valores por defecto a las variables en caso de que el valor que extraemos de una matriz sea undefined:

let [saludo = "Hola",nombre = "Sara"] = ["Hola"];

console.log(saludo);//"Hola" console.log(nombre);//"Sara" De esta manera nombre es "Sara", porque no está definido en la matriz.

Intercambio de valores usando la asignación de desestructuración Podemos usar la asignación de desestructuración para intercambiar valores de las variables.

let a = 3; let b = 6;

[a,b] = [b,a];

console.log(a);//6 console.log(b);//3

Ahora veamos cómo trabajar con la desestructuración de objetos.

Desestructuración de objetos

Antes de ECMASCRIPT-6, para extraer datos de un objeto, y asignarlos a nuevas variables se hacía de la siguiente manera:

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"};

let nombre = persona.nombre; let pais = persona.pais; let trabajo = persona.trabajo;

console.log(nombre);//"Sara" console.log(pais);//"Nigeria" console.log(trabajo);//Desarrolladora" Desde la implantación de ES6, en lugar de asignar los valores uno por uno podemos usar el objeto de la izquierda para extraer los datos:

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"};

let {nombre, pais, trabajo} = persona;

console.log(nombre);//"Sara" console.log(pais);//"Nigeria" console.log(trabajo);//Desarrolladora"

Obtendremos los mismos resultados. También es válido asignar variables a un objeto que no ha sido declarado:

let {nombre, pais, trabajo} = {nombre: "Sarah", pais: "Nigeria", trabajo: "Desarrolladora"};

console.log(nombre);//"Sara" console.log(pais);//"Nigeria" console.log(trabajo);//Desarrolladora"

Variables declaradas antes de ser asignadas. La variables en objetos pueden ser declarados antes de ser asignadas con desestructuración:

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"}; let nombre, pais, trabajo;

{nombre, pais, trabajo} = persona;

console.log(nombre);// Error : "Unexpected token ="

Espera, ¡¿Qué acaba de pasar?!. Oh, olvidamos agregar () antes de las llaves.

Los paréntesis alrededor de la declaración de asignación es una sintaxis requerida cuando usamos la asignación de desestructuración sin una declaración. Esto es así porque los {} en el lado izquierdo se considera un bloque y no un objeto literal. Así que aquí está como hacer esto de la marea correcta:

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"}; let nombre, pais, job;

({nombre, pais, trabajo} = persona);

console.log(nombre);//"Sara" console.log(trabajo);//"Desarrolladora"

También es importante tener en cuenta que al usar esta sintaxis, los () deberían estar precedidos por una coma. De lo contrario, podría usarse para ejecutar una función de la línea anterior.

Tenemos que tener en cuenta que las variables en el objeto del lado izquierdo deben tener el mismo nombre que las propiedades del objeto persona. Si los nombres son diferentes, obtendremos un undefined:

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"};

let {nombre, amigos, trabajo} = persona;

console.log(nombre);//"Sara" console.log(amigos);//undefined Pero si queremos usar un nuevo nombre de variable, bueno, podemos hacerlo.

Usando un nuevo nombre de variable Si queremos asignar valores de un objeto a una nueva variable en lugar de usar el nombre de su propiedad, podemos hacer esto:

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"};

let {nombre: otroNombre, trabajo: trabajar} = persona;

console.log(otroNombre);//"Sara" console.log(trabajar);//"Desarrolladora"

Los valores extraídos son pasados a las nuevas variables otroNombre y trabajar.

Usando valores por defecto Los valores por defecto también pueden ser usados en la desestructuración de objetos, en caso de que una variable sea undefined en un objeto del que desea extraer datos.

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"};

let {nombre = "myNombre", amiga = "Annie"} = persona;

console.log(nombre);//"Sara" console.log(amiga);//"Annie" Entonces, si el valor no es undefined, la variable guarda el valor extraído del objeto como en el caso de nombre. De lo contrario, es usado el valor predeterminado como en el caso de amiga.

También podemos establecer valores por defecto cuando asignamos valores a una nueva variable:

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"};

let {nombre:otroNombre = "myNombre", amiga: compañera = "Annie"} = persona;

console.log(otroNombre);//"Sara" console.log(compañera);//"Annie" Entonces nombre fue extraído de persona y asignado a una variable diferente. La variable amiga, por otra parte, fue undefined en persona, por lo que la variable compañera tiene asignado el valor por defecto.

Nombre de propiedad calculado El nombre de propiedad calculado es otra característica de los objetos que también funciona para la desestructuración. Puedes especificar el nombre de una propiedad a través de una expresión, si lo pone entre corchetes.

let propiedad = "nombre";

let {[propiedad] : otroNombre} = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora"};

console.log(otroNombre);//"Sara"

Combinando matrices con objetos. Las matrices también pueden ser usadas con objetos en la desestructuración de objetos.

let persona = {nombre: "Sara", pais: "Nigeria", amigas: ["Annie", "Becky"]};

let {nombre:otroNombre, amigas: compañeras} = persona;

console.log(otroNombre);//"Sara" console.log(compañeras);//["Annie", "Becky"]

Anidamiento en desestructuración de Objetos. Objetos también pueden ser anidados al desestructurar:

let persona = { nombre: "Sara", lugar: { pais: "Nigeria", ciudad: "Lagos" }, amigas : ["Annie", "Becky"] };

let {nombre:otroNombre, lugar: { pais : region, ciudad : x} } = persona;

console.log(otroNombre);//"Sarah" console.log(region);//"Nigeria"

Resto en la desestructuración de objetos. La sintaxis del resto también se puede usar para obtener los valores restantes. Esas claves y sus valores se copian en un nuevo objeto:

let persona = {nombre: "Sara", pais: "Nigeria", trabajo: "Desarrolladora" amigas: ["Annie", "Becky"]};

let {nombre, amigas, ...otros} = persona;

console.log(nombre);//"Sara" console.log(amigas);//["Annie", "Becky"] console.log(otros);// {pais: "Nigeria", trabajo: "Desarrolladora"}

Aquí, las propiedades restantes, que no han sido extraídas, se asignan a la variable otros. La sintaxis del resto es ...otros. La variable ...otros se puede renombrar a cualquier variable que desee.

Por último, veamos como se puede usar la desestructuración de objetos en funciones.

Desestructuración de objetos en funciones. La desestructuración de objetos se puede utilizar para asignar parámetros a las funciones:

function persona({nombre: x, trabajo: y} = {}) { console.log(x); }

persona({nombre: "Michelle"});//"Michelle" persona();//undefined persona(amiga);//Error : amiga is not defined

Observa los {} en el lado derecho del objeto de parámetros. Nos permite llamar a la función sin pasar ningún argumento. Es por eso que no obtenemos un undefined. Si removemos esto, obtendremos un mensaje de error.

También podemos asignar valores por defecto a los parámetros.

function persona({nombre: x = "Sara", trabajo: y = "Desarrolladora"} = {}) { console.log(x); }

persona({nombre});//"Sara"

Fuente: freecodecamp.org

¿Qué hace el operador de extensión en JavaScript?

El operador de extensión también está disponible desde el año 2015 con ECMASCRIPT-6. En inglés se denomina spread operator. Así lo denominaremos a partir de ahora en esta explicación

Utilizando una función nativa de JavaScript como Math.max (que devuelve el argumento más grande de un array), planteamos lo siguiente:

let arr = [3, 5, 1];

console.log( Math.max(...arr) ); // 5 El operador spread ...arr “expande” el objeto arr, es decir, convierte el array en una lista de argumentos.

También podemos pasar múltiples iterables de esta manera:

let arr1 = [1, -2, 3, 4]; let arr2 = [8, 3, -8, 1];

console.log( Math.max(...arr1, ...arr2) ); // 8

También podemos combinar el operador spread con valores normales:

let arr1 = [1, -2, 3, 4]; let arr2 = [8, 3, -8, 1];

console.log( Math.max(1, ...arr1, 2, ...arr2, 25) ); // 25

El operador spread también puede ser usado para combinar arrays:

let arr = [3, 5, 1]; let arr2 = [8, 9, 15];

let merged = [0, ...arr, 2, ...arr2];

console.log(merged); // 0,3,5,1,2,8,9,15 (0, luego arr, después 2, después arr2)

En los ejemplos anteriores utilizamos un array para demostrar el operador spread, pero cualquier iterable funcionará también.

Por ejemplo, aquí usamos el operador spread para convertir la cadena en un array de caracteres:

let str = "Hola";

console.log( [...str] ); // H,o,l,a

El operador spread utiliza internamente iteradores para iterar los elementos. ...str se convierte en "H","o","l","a". La lista de caracteres es pasada a la inicialización del array [...str].

El operador spread es usado para pasar un array a funciones que normalmente requieren una lista de muchos argumentos.

Fuente: es.javascript.info ¿Qué es la programación orientada a objetos?

La Programación Orientada a Objetos (POO, o en inglés OOP) es un estilo de programación muy utilizado, donde creas y utilizas estructuras de datos de una forma muy similar a la vida real, lo que facilita considerablemente la forma de planificar y preparar el código de tus programas o aplicaciones.

Una de las partes más complejas cuando estás empezando en el mundo de la programación (o incluso cuando ya llevas tiempo) es a la hora de crear las estructuras de datos. Con ejemplos sencillos, esto no es un problema, sin embargo, cuando los ejercicios se complican, una buena elección de una estructura de datos adecuada puede simplificar mucho el ejercicio, o complicarlo demasiado.

Problemas comunes Cuando comenzamos a programar, nuestros ejemplos son bastante sencillos y faciles de controlar y modificar. Sin embargo, a medida que tenemos que programar cosas más complejas, todo se vuelve más complicado de organizar. Uno de los problemas más faciles de observar, es que comenzamos a tener una gran cantidad de variables y funciones, que al estar inconexas en nuestro código, es fácil que al seguir añadiendo más variables y funciones, nuestro código se descontrole y se vuelva muy difícil de entender.

Por esa razón, necesitamos una forma de organizar las variables y constantes, las funciones y tenerlo todo bien agrupado, de modo que con el tiempo, sea sencillo de entender, modificar y ampliar. Esa agrupación, en programación, se denomina Clase.

Orientación a objetos El concepto de orientación a objetos se ve muy claro cuando tenemos en nuestra mente el concepto de Clase. Todos los elementos relacionados con esa Clase los vamos a incluir en su interior. Por un lado, las variables y constantes que teníamos «sueltas» en nuestro programa, las agruparemos dentro de una clase, donde también incluiremos todas las funciones.

Las variables y constantes incluidas en una clase se denominan propiedades, y se utilizan para guardar información relacionada (se suele denominar estado). Por otro lado, las funciones incluidas en una clase se denominan métodos y se utilizan para realizar una acción relacionada con la clase.

Ejemplo Piensa, por ejemplo, en el protagonista (héroe) de un juego. Tiene una serie de variables relacionadas con él (vidas, fuerza, energía, etc...), pero también tiene una serie de funciones relacionadas con él (hablar, disparar, curar, etc...). Todas ellas, las podríamos agrupar en una clase porque tienen relación con ese concepto de personaje:

Personaje
Vidas restantes (propiedad) # Número de vidas que le quedan al personaje
Fuerza (propiedad) # Número que representa la fuerza del personaje
Energía (propiedad) # Número que representa la energía de la vida actual
Velocidad (propiedad) # Número que representa la velocidad actual del personaje
Hablar (método) # Función que hará que el personaje diga algo
Disparar (método) # Función que hará que el personaje dispare con su arma
Curar (método) # Función que hará que el personaje use un botiquín
Sin embargo, el concepto de Clase es un concepto abstracto. En el juego, por ejemplo, podríamos tener dos héroes que podemos elegir al principio. Ambos héroes tienen los mismos atributos y funciones, pero son dos personajes diferentes. Por esa razón, en la programación orientada a objetos se tiene un concepto llamado Clase y otro concepto llamado Objeto:

Programación orientada a objetos

El primero de ellos, la Clase se refiere al concepto abstracto de personaje, mientras que el segundo de ellos, el objeto se refiere a un elemento particular. Por ejemplo, la clase podría ser Personaje, mientras que los objetos serían Mario y Luigi, ya que ambos se basan en un Personaje, pero tienen sus detalles particulares (Mario podría tener más vida, o Luigi más energía, diferentes velocidades, etc...).

Similitud con la vida real Además de proveernos una forma de agrupar y organizar nuestro código y crear nuevos elementos basados en ellas sin repetirnos, las clases nos ofrecen una forma similar a la vida real de crear estructuras de datos, que de otra forma podría ser mucho más complejo.

Si por ejemplo, necesitaramos añadir una variable que indique la velocidad que tiene el personaje, podríamos añadir una propiedad denominada velocidad que contenga un 5. Luego, podríamos incluir un método denominado correr que cambie esa propiedad velocidad a 10, y un método denominado caminar que la vuelva a cambiar a 5.

Como ves, se trata de una forma que se asemeja bastante al mundo real, y puede ser mucho más sencillo para nosotros crear estructuras de datos para nuestros programas porque sólo tenemos que pensar en el elemento en la vida real, e imitarlo al programarlo.

Todo esto puede complicarse bastante, pero una vez sentadas estas bases, ya podemos comenzar a ver un poco de código para entender como funciona la Programación orientada a objetos en Javascript.

Fuente: lenguajejs.com ¿Qué es una promesa en JavaScript?

Las promesas son una forma de manejar tareas asíncronas y, junto con async-await, nos permiten escribir un código más claro y legible.

El término asíncrono se refiere a una situación en la que dos o más eventos no ocurren al mismo tiempo, es decir, pueden suceder varias cosas relacionadas sin esperar a que se complete la acción anterior.

En JavaScript, las funciones asíncronas son muy importantes debido a la naturaleza de un solo subproceso de JavaScript. Con la ayuda de funciones asíncronas, el bucle de eventos de JavaScript puede encargarse de otras cosas cuando la función solicita algún otro recurso.

Por ejemplo, utilizaremos un código asíncrono en las APIs que obtienen un archivo de la red, cuando accedemos a una base de datos y devolvemos datos de ella, cuando accedemos a una transmisión de video desde una cámara web, o si estamos transmitiendo la pantalla a un casco de realidad virtual.

Una promesa puede estar en uno de estos estados: pending (pendiente): estado inicial, ni cumplida ni rechazada. fulfilled (cumplida): significa que la operación se completó con éxito. rejected (rechazada): significa que la operación falló. Veamos en un gráfico lo que esto significa:

Fuente:freecodecamp.org

La función que se pasa a una nueva promesa se llama ejecutora. Sus argumentos (resolve y reject) se denominan callbacks y los proporciona JavaScript. Cuando el ejecutor obtiene el resultado, ya sea ahora o más tarde, debe llamar a una de estas callbacks.

Veamos un ejemplo de una promesa:

const miPromesa = new Promise(function(resolve, reject) => { setTimeout(() => { resolve('foo'); }, 300); });

Y aquí van ejemplos de una promesa cumplida frente a una promesa rechazada:

// promesa cumplida let promesa = new Promise(function(resolve, reject) { setTimeout(() => resolve(new Error("Hecho!")), 1000); });

// resolve ejecuta la primera funcion en .then promesa.then( result => alert(result), // Muestra "hecho!" depues de 1 segundo error => alert(error) // no se ejecuta ); // promesa rechazada let promesa = new Promise(function(resolve, reject) { setTimeout(() => reject(new Error("Whoops!")), 1000); });

// reject ejecuta la segunda funcion en .then promesa.then( result => alert(result), // No se ejecuta error => alert(error) // Muestra "Error: Whoops!" despues de 1 segundo ); ¿Qué hacen async y await por nosotros?

Usamos la palabra “async” antes de una función para decir que es asíncrona y la palabra “await”, que pausa la ejecución de la función a la espera de que se obtengan todos los datos y siempre debe estar dentro de la función async.

async function fetchData() { try { const response = await fetch("https://randomuser.me/api"); const data = await response.json(); console.log(data); document.getElementById("contenido").innerHTML = <img src="${data.results[0].picture.large}" width="200px"/> <p>Nombre: ${data.results[0].name.first} ${data.results[0].name.last}; } catch (error) { console.log("Error: " + error); } } fetchData();

En este ejemplo, podemos ver varias cosas:

La función que hemos llamado fetchData es asíncrona (por eso ponemos delante async), por lo que no bloquea la ejecución de otras tareas mientras espera a que se resuelva la promesa. Es decir, podríamos realizar otras tareas mientras se termina de ejecutar la función.

Luego usamos await a la espera de que la llamada a la API se resuelva y nos devuelva los datos en formato JSON. Y además, hemos añadido un bloque catch que nos sirve para capturar errores en caso de que se produzcan.

Es habitual que el uso de async/await pueda dar lugar a despistes o errores más comunes de lo que crees. Algunos de ellos pueden ser los siguientes:

El primer problema que podemos encontrar es el olvido de marcar una función como “async” al usar “await” dentro de ella. Esto puede conducir a errores difíciles de depurar, ya que el código puede parecer correcto, pero no se comportará como esperamos. Otro problema que puede surgir es la falta de manejo adecuado de errores al utilizar async-await. Si no envolvemos nuestras operaciones asincrónicas en bloques “try-catch”, es posible que los errores pasen desapercibidos y no se manejen correctamente. Además, debemos tener en cuenta que el uso excesivo de async-await puede llevar a un código poco eficiente. Si tenemos múltiples operaciones asincrónicas y las esperamos una tras otra con await, estaremos bloqueando la ejecución de otras tareas y perdiendo el beneficio de la programación asíncrona. Debemos recordar que async-await solo funciona dentro de funciones marcadas como “async”. Si intentamos utilizar await fuera de una función asíncrona, nos encontraremos con errores de sintaxis.

Enlace: https://github.com/VicenteHeredia/Checkpoint_8.wiki.git Ejercicio práctico:

-Cree un bucle for en JavaScript que imprima cada nombre en esta lista: miLista = “velma”, “exploradora”, “jane”, “john”, “harry” -Cree un bucle while que recorra la misma lista y también imprima los nombres. Nota: Recuerda crear un contador para que el ciclo no sea infinito. -Cree una función de flecha que devuelva "Hola mundo".

Enlace: https://github.com/VicenteHeredia/Checkpoint_8.git

[ Add a custom footer](https://github.com/VicenteHeredia/Checkpoint_8/wiki/_new?wiki%5Bname%5D=_Footer)
Pages 3
Find a page…
[Home](https://github.com/VicenteHeredia/Checkpoint_8/wiki)
[Ejercicio práctico.](https://github.com/VicenteHeredia/Checkpoint_8/wiki/Ejercicio-pr%C3%A1ctico.)
[Ejercicio teórico.](https://github.com/VicenteHeredia/Checkpoint_8/wiki/Ejercicio-te%C3%B3rico.)
[¿Qué tipo de bucles hay en JavaScript?](https://github.com/VicenteHeredia/Checkpoint_8/wiki/Ejercicio-te%C3%B3rico.#qu%C3%A9-tipo-de-bucles-hay-en-javascript)
[Personaje](https://github.com/VicenteHeredia/Checkpoint_8/wiki/Ejercicio-te%C3%B3rico.#personaje)
[ Add a custom sidebar](https://github.com/VicenteHeredia/Checkpoint_8/wiki/_new?wiki%5Bname%5D=_Sidebar)
Clone this wiki locally
https://github.com/VicenteHeredia/Checkpoint_8.wiki.git
Footer
© 2024 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Docs](https://docs.github.com/)
[Contact](https://support.github.com/?tags=dotcom-footer)
Manage cookies
Do not share my personal information
Ejercicio teórico. · VicenteHeredia/Checkpoint_8 Wiki