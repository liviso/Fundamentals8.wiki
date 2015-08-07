### Arreglos de dos dimensiones

Se pueden crear matrices de datos usando arrrays multidimensionales (arreglos de arreglos, de arreglos, etc). Una arreglo de dos dimensiones (un arreglo de arreglos), es similar a una hoja de calculo con varias columnas, cada columna representa una lista de elementos, y varias filas. 

Por ejemplo, en la siguiente imagen, la semana 1 seria el indice 0 y la semana 4 seria el indice 3, a lo largo de esa dimensión, mientras que domingo sea el indice 0, el sábado sería el indice 6. 

![](http://snag.gy/ihqGr.jpg)

¿Cómo se declara un arreglo de dos dimensiones?

```java
Sintaxis

type [][] array_identifier;

Ejemplo

int [][] yearlySales;
```

Instancear un arreglo de dos dimensiones

``` java
Sintaxis
array_identifier = new type [number_of_arrays] [length];

Ejemplo
yearlySales = new int[5][4];
//Donde la variable yearlySales ya fue declarada
```

![](http://snag.gy/Zczru.jpg)

¿Como agregar datos, al arreglo ya declarado?

``` java
int[][] yearlySales = new int[5][4];
yearlySales[0][0] = 1000;
yearlySales[0][1] = 1500;
yearlySales[0][2] = 1800;
yearlySales[1][0] = 1000;
yearlySales[3][3] = 2000;
```

Dando como resultado la siguiente imagen:

![](http://snag.gy/CkejQ.jpg)

Veamos un ejemplo utilizando un arreglo de una sola dimensión.

Programa que calcula la suma de todos los números almacenados en un array de enteros, mostrando además el número mayor y el número menor. 

``` java

```