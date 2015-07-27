### Instrucciones de Control

**Instrucción If**

Permite comprobar una condición dentro de un programa. En caso de que la instrucción se cumpla se ejecutara un conjunto de instrucciones, mientras que no se cumple, se podrá optar por ejecutar otro conjunto diferente de instrucciones o por no ejecutar ninguna.

![](http://snag.gy/JJGNQ.jpg)

**Expresiones Booleanas**

Recuerde que un tipo de datos booleano puede tener sólo dos valores posibles: **true** y **false**.
De la misma manera, una expresión booleana, compuesto por una combinación de variables, valores y operadores, también debe evaluar a verdadero o falso.
* Mayor que (>)
* Menor o igual que (<=)
* Igual a (==). 

Operadores Relacionales

![](http://snag.gy/wgDCJ.jpg)

Ejemplo

![](http://snag.gy/GXuU3.jpg)


A la hora de utilizar esta instrucción hay que tener en cuenta lo siguiente:

* La condición de comprobación puede ser cualquier expresión cuyo resultado sea de tipo boolean (true o false), en cualquier otro caso se producirá un error de compilación. El siguiente código representa una utilización incorrecta del if

![](http://snag.gy/V6td2.jpg)

* El bloque **else** es opcional. En este caso, si la condición no se cumple el programa continuará su ejecución en la siguiente linea después de la llave de cierre "}" del if.

* Cuando el bloque de sentencias, del _if_, o del _else_, está formado únicamente por la instrucción, la utilización de las llaves delimitadoras es opcional. No obstante, para una mayor claridad del código, se recomienda su uso en cualquier caso. 

El siguiente ejemplo hace referencia al ultimo punto, (el utilizar las llaves { } es opcional).
Se debe de ingresar una fecha, (dia/mes/año) y se comprueba que sea una fecha valida

![Ejemplo 1](http://snag.gy/WhPeX.jpg) 


Ejemplo 2. Programa que pide un número y revisa si dicho número es par o impar

![](http://snag.gy/IjOPx.jpg)

Ejemplo 3. Utilizando la sentencia **else-if** 

![](http://snag.gy/VsUU4.jpg)

### Estructuras de Repetición 

**Ciclo For**

La instrucción repetitiva **for** permite ejecutar un conjunto de instrucciones un número determinado de veces.

La  ejecución  del  ciclo _for_  comienza  con  la  instrucción  de  inicialización,  la  cual  suele  realizar la inicialización de una variable  de  control  incluyendo su declaración. A continuación se comprueba la condición cuyo resultado  debe  ser  siempre de tipo _boolean_; en caso  de  que  el resultado sea _true_, se  ejecutarán  las instrucciones delimitadas por el bloque de llaves {}, después se ejecutara la instrucción de incremento, y volverá a comprobarse la condición. En el momento de que la instrucción sea false, las instrucciones del bloque no se ejecutarán.

Sintaxis

for(inicialización; condición; incremento){
sentencias
}

Sobre la utilización de la instrucción for hay que tener en cuenta lo siguiente:

* La inicialización, condición e incremento son opcionales. En cualquier caso, el delimitador de instrucciones ";" siempre debe de estar presente. En el siguiente ejemplo se omitieron varias declaraciones.

![](http://snag.gy/bRW3J.jpg)

* Si se declara una variable en la instrucción de inicialización, está será accesible únicamente desde el interior del for.

* Al igual que sucede con el if, las llaves delimitadoras del bloque solamente son obligatorias si el for está compuesto por más de una instrucción.

![](http://snag.gy/biae1.jpg) 

**For-each**

A partir de la versión 5 de java, se incorpora esta instrucción, facilita el recorrido de arrays y colecciones para la recuperación de su contenido, eliminando la necesidad de utilizar una variable de control que sirva de indice para acceder a las distintas posiciones.

Sintaxis

![](http://snag.gy/EiuQX.jpg)

**Ciclo While**

Permite ejecutar un bloque de instrucciones mientras se cumpla una determinada condición dentro del programa.

Sintaxis

![](http://snag.gy/YZEVi.jpg)

Ejemplo

![](http://snag.gy/dyNvv.jpg)

**Ciclo do-While**

Se ejecutan las instrucciones y luego se comprueba la condición, lo que garantiza que el bloque de instrucciones se ejecute por lo menos una vez.

Sintaxis

![](http://snag.gy/MwBsN.jpg)

Ejemplo: El siguiente programa muestra números naturales

![](http://snag.gy/fWxfM.jpg)

**Salidas Forzadas de un Bucle** 


**Break**

La utilización del **break** provoca una salida forzada del bucle, continuando la ejecución del programa en la primera sentencia situada después del mismo.

Ejemplo

![](http://snag.gy/lH5q9.jpg)

Al ejecutar el código anterior

![](http://snag.gy/zZtQJ.jpg)

**Continue**

Provoca que el bucle detenga la iteración actual y pase, en caso del _for_, a ejecutar la instrucción de incremento o , en el caso de _while_, a comprobar la condición de entrada.

Ejemplo

![](http://snag.gy/7TMfd.jpg)

Al ejecutar el programa anterior:

![](http://snag.gy/no4GX.jpg)

**¿Qué es un arreglo?**

* Bloque de memoria ordenado consecutivamente que almacena datos del mismo tipo y es de tamaño estático. 
* Cada elemento es accedido por un indice 
* El primer elemento del indice es 0

![](http://snag.gy/vD4p3.jpg)

Sintaxis

![](http://snag.gy/AC9oD.jpg)

Tipos de Arrays
* Anónimos
* Irregulares
* Explícitos
* Implícitos

Ejemplo. El siguiente programa muestra el día de la semana de acuerdo al número ingresado

![](http://snag.gy/B6jxe.jpg)