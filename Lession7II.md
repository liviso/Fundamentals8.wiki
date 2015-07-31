### Constantes

Suponga que usted está escribiendo parte de una aplicación, y lo que necesita hacer referencia al número de meses en un año. Hace la variable de una constante mediante el uso de la palabra clave final para informar al compilador que no desea que el valor de la variable que va a cambiar después de que se ha inicializado. Se suele nombrar en letras mayúsculas. 

![](http://snag.gy/FR85t.jpg)

### La Promoción 

Recordando algunos tipos de dato primitivo....
![](http://snag.gy/CdciB.jpg)

![](http://snag.gy/sVwSV.jpg)
``` java
long intToLong = 6;
double intToDouble = 3; 
```
**_Cuidado con la Promoción_**
![](http://snag.gy/4cyvI.jpg)

Otro ejemplo....

![](http://snag.gy/HqVkZ.jpg)

### Conversiones de Tipos

Java es un lenguaje fuertemente tipificado, lo que significa que es bastante estricto a la hora de asignar valores a las variables. En ciertas circunstancias es posible realizar conversiones que permitan almacenar en una variable un dato de un tipo diferente al declarado.

En java es posible realizar conversiones entre todos los tipos básicos, con excepción del boolean, que es incompatible. 

Las conversiones pueden realizarse de dos maneras, **implícitamente**, o **explicitamente**.

**Conversión Implícita** 

Se realizan de manera automática, es decir, el valor o expresión que va asignar a la variable es convertido automáticamente al tipo de ésta por el compilador. El siguiente código es un ejemplo de conversión implícita.

Para que una conversión pueda realizarse de forma automática, el tipo de la variable destino debe de ser de tamaño igual o superior al tipo de origen.

Esta regla tiene dos excepciones:

* Cuando la variable destino es entera y el origen es decimal (float o double), la conversión no podrá ser automática. 

* Cuando la variable destino es char y el origen es numérico, independientemente del tipo especifico, la conversión no podrá ser automática.


**Conversión Explicita**