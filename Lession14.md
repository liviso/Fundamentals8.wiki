Una excepción es una situación anómala que puede producirse durante la ejecución de un programa, como puede ser un intento de división entre 0, un acceso a posiciones de un array fuera de los limites del mismo o un fallo durante la lectura de datos de entrada y salida. 

Java maneja situaciones inesperadas mediante excepciones. Algo inesperado sucede en el programa.
Java no sabe que hacer, por lo que:
- Crear un manejo de excepción que contiene información útil
- Lanza la excepción al código que invoca el método problemático.

Hay varios tipos diferentes de excepción.

Además de excepciones, en un programa Java pueden producirse errores. Un error representa una situación anormal irreversible, como por ejemplo un fallo de la maquina virtual. Por regla general un programa no deberá intentar recuperarse de un error, dado que son situaciones que se escapan de un programador.

![](http://snag.gy/mqgh1.jpg)

También puede crear sus propias excepciones simplemente extendiendo la clase java.lang.Exception. Esto es muy útil para el manejo de circunstancias excepcionales que pueden surgir en el flujo normal de una aplicación. (Ejemplo: BadCreditException).