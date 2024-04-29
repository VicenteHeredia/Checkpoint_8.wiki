1. ¿Qué tipo de bucles hay en JavaScript?
Los bucles nos permiten repetir el código, de forma fácil y rápida, las veces que lo necesitemos.

La forma de funcionamiento es la siguiente.
Fuente: lenguajejs.com

Hay muchos diferentes tipos de bucles, pero esencialmente, todos hacen lo mismo: repiten una acción varias veces.
Los diversos mecanismos de bucle ofrecen diferentes formas de definir los puntos de inicio y terminación del bucle.
En JavaScript podemos realizar los siguientes tipos de bucles principalmente: while, do...while y for.

Bucle while.

El bucle while es uno de los bucles más simples que podemos crear. Tiene tres partes: la inicialización de la variable contador, la condición planteada y el incremento deseado.

Con el siguiente ejemplo de sintaxis del código podemos entender su forma de funcionar:

let i = 0;  // Inicialización de la variable contador

// Condición: Mientras la variable contador sea menor de 5
while (i < 5) {
  console.log("Valor de i:", i);

  i = i + 1; // Incrementamos el valor de i
}

Los pasos que se realizan para comprender de lo que ocurre dentro del código anterior son los siguientes:

Antes de empezar	i = undefined	Antes de comenzar el programa.	
Iteración #1	i = 0	¿(0 < 5)? Verdadero. Mostramos 0 por pantalla.	i = 0 + 1
Iteración #2	i = 1	¿(1 < 5)? Verdadero. Mostramos 1 por pantalla.	i = 1 + 1
Iteración #3	i = 2	¿(2 < 5)? Verdadero. Mostramos 2 por pantalla.	i = 2 + 1
Iteración #4	i = 3	¿(3 < 5)? Verdadero. Mostramos 3 por pantalla.	i = 3 + 1
Iteración #5	i = 4	¿(4 < 5)? Verdadero. Mostramos 4 por pantalla.	i = 4 + 1
Iteración #6	i = 5	¿(5 < 5)? Falso. Salimos del bucle.

La operación i = i + 1 es lo que se suele llamar un incremento de una variable. Es muy común simplificarla como i++, que hace exactamente lo mismo: aumenta en 1 su valor.

Bucle do...while.

Es una variación del bucle while. La diferencia fundamental, a parte de variar un poco la sintaxis, es que este tipo de bucle siempre se ejecuta una vez, al contrario que el bucle while que en algún caso podría no ejecutarse nunca.

Veamos un ejemplo práctico de sintaxis:

let i = 5;

do {
  console.log("Hola a todos");
  i = i + 1;
} while (i < 5);

console.log("Bucle finalizado");

En el código podemos observar lo siguiente:
En lugar de utilizar un while desde el principio junto a la condición, escribimos do.
El while con la condición se traslada al final del bucle.
Lo que ocurre en este caso es que el interior del bucle se realiza siempre, y sólo se analiza la condición al terminar el bucle, por lo que aunque no se cumpla, se va a realizar al menos una vez.
Este tipo de buble es interesante cuando queremos establecer un bucle pero queremos que siempre se realice una vez, independientemente de si cumple o no la condición.

Bucle for.

El bucle for es quizás uno de los más utilizados en el mundo de la programación.
Para entender su funcionamiento, vamos a tomar como referencia el ejemplo anterior utilizado para el bucle while:

// for (inicialización; condición; incremento)
for (let i = 0; i < 5; i++) {
  console.log("Valor de i:", i);
}

La descrición del código es el siguiente:
Separamos por ; lo que establecemos dentro de los paréntesis del for.
Lo primero es la inicialización let i = 0. Esto ocurre sólo una vez antes de empezar el bucle.
Lo segundo es la condición i < 5. Esto se comprueba al principio de cada iteración.
Lo tercero es el incremento i++, es decir, i = i + 1. Esto ocurre al final de cada iteración.

Podemos observar que la sintaxis de un bucle for es mucho más compacta y rápida de escribir que la de un bucle while, sin embargo puede parecernos más críptica cuando la vemos por primera vez.

La sintaxis del bucle for es mucho más práctica porque te obliga a escribir la inicialización, la condición y el incremento antes del propio bucle, y eso hace que no te olvides de estos tres puntos fundamentales, cosa que suele ocurrir en los bucles while, lo que suele desembocar en un bucle infinito. Aunque también puede ocurrir en el bucle for, suele ser menos habitual.

Interrupción de bucles.
Por norma general, un buen hábito de programación cuando creamos bucles es pensar la forma de hacer que esos bucles siempre vayan desde un número inicial a un número final y terminen las repeticiones. De esta forma son predecibles y fáciles de leer. Sin embargo, en algunas ocasiones nos puede interesar hacer interrupciones o saltos de iteraciones para conseguir algo más específico que con un bucle íntegro es más complejo de conseguir.

Para interrumpir un bucle utilizaremos break, tanto en bucles while como en bucles for.

Veamos unos ejemplos.

for (let i = 0; i < 11; i++) {
  if (i == 5) {
    break;
  }

  console.log("Valor de i:", i);
}

En este caso, se van a realizar las iteraciones desde el 0 al 4, y cuando lleguemos a la iteración 5, se entrará en el if y como cumple su condición, se hará un break y se abandonará el for, continuando el resto del programa.

Siguiendo el mismo ejemplo, con while haríamos lo siguiente:

let i = 0;

while (i < 11) {
  if (i == 5) {
    break;
  }

  console.log("Iteración número ", i);
  i = i + 1;
}

console.log("Bucle finalizado.")

En este caso, no hay conflicto con los bucle while, ya que el break no vuelve a evaluar la condición del bucle, sino que directamente abandona el bucle while, por lo que es seguro utilizarlo tanto en for como en while.

No obstante, recuerda que estas interrupciones sólo deben usarse en casos muy específicos. Siempre es preferible que el bucle sea predecible y no tenga demasiadas situaciones excepcionales que interrumpan el flujo, ya que a la larga son difíciles de modificar y mantener.

Salta un bucle.
Puede ocurrir que queramos saltarnos una iteración concreta. Por ejemplo, queremos hacer un bucle que muestre los números del 0 al 10, pero queremos que el número 5 se lo salte y no lo muestre, continuando con el resto.

Para eso podemos hacer uso de continue, que es una sentencia que al llegar a ella dentro de un bucle, el programa salta y abandona esa iteración, volviendo al principio del bucle.

Veamos un ejemplo:

for (let i = 0; i < 11; i++) {
  if (i == 5) {
    continue;
  }

  console.log("Valor de i:", i);
}

En este caso se van a realizar las iteraciones desde 0 hasta 4, en la iteración del 5 se entrará en el if y se evaluará como verdadera, ejecutando el continue y saltando a la siguiente iteración. Por lo tanto continuará desde la iteración 6 hasta la 10.

En resumen, la iteración 5 nunca llegará al console.log, por lo que no se mostrará por pantalla.

Bucles infinitos.

Tenemos que prestar mucha atención si utilizamos continue con un bucle while, puesto que puedemoss crear un bucle infinito como el del siguiente ejemplo:

let i = 0;

while (i < 11) {

  if (i == 5) {
    continue;       //¡¡¡CUIDADO!!!, bucle infinito
  }

  console.log("Iteración número ", i);
  i = i + 1;
}

console.log("Bucle finalizado.")

En este código podemos observar que el incremento que tenemos en la última línea dentro del bucle i = i + 1;, a diferencia del bucle for, no ocurre en el bucle while dentro del if, por lo que en la iteración 5, se entrará en el bucle if, el continue hará que saltes al principio del bucle pero no se incrementará el contador porque en ningún caso estamos pasando por el incremento. Por esa razón, nos quedaremos en un eterno bucle infinito, salvo que incluyamos un incremento dentro del if y antes del continue.

La diferencia del continue en el bucle while y en el bucle for, es que en el primero, el incremento se hace de forma manual y se tiene que llegar explícitamente a esa parte para incrementar el valor del contador. En el caso del for, el incremento va incluido en la parte entre paréntesis, por lo que al hacer el continue se incrementa automáticamente.
