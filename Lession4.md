### Tipos de datos Primitivos
|Tipo Básico|Tamaño|
|---|---|---|---|
|byte  | 8 bits | 
|short| 16 bits  |      
|int| 32 bits  |      
|long| 64 bits | 
|char| 16 bits | 
|float| 32 bits | 
|double| 64 bits | 
|boolean| - | 

Los datos primitivos se pueden organizar en cuatro tipos:
* Numéricos enteros. Son los tipo byte, short, int y long.
* Carácter: El tipo char representa un carácter codificado en el sistema unicode.
* Numérico decimal: Los tipos float y double representan números decimales en coma flotante.
* Lógicos: El tipo boolean es el tipo de dato lógico , los dos unicos posibles valores que puede representar un dato lógico son true y false.

### Variables
Es un espacio físico de memoria donde un programa puede almacenar un dato para su posterior utilización.

**Tipos de datos de una variable **
* Tipos primitivos: Variable conteniendo un tipo primitivo.
* Tipo objeto: Variable conteniendo una referencia a un objeto.

**Declaración de variables**

Una variable se declara como: tipo_dato nombre_variable.

**Reglas**
* Debe comenzar con un carácter alfabético.
* No puede contener espacios , signos de puntuación, o secuencias de escape, puede contener $ y _.
* No puede utilizarse como nombre de variable una palabra reservada a Java.

Tipos de variables


![](http://snag.gy/fnGdj.jpg)

También es posible declarar en una misma instrucción varias variables de igual tipo.
tipo variable1, variable2, variable3;

![](http://snag.gy/LnMpm.jpg)

Ejemplo de variables usando (_)  y 0x .
![](http://snag.gy/lCHUo.jpg)

**Tipo de dato String**

![](http://snag.gy/34zQu.jpg)

Las variables String pueden ser concatenadas con el operador (+)
![](http://snag.gy/iKH3i.jpg)

**Pero que pasa cuando queremos que las comillas dobles estén presentes en el mensaje de salida**

Necesitamos usar una secuencia de escape, en este caso seria de la siguiente manera: 

![](http://snag.gy/DHsuT.jpg)

### Operadores Matemáticos

![](http://snag.gy/5PdXx.jpg)

### Operadores Lógicos 

![](http://snag.gy/rN8bx.jpg)

### Operadores Unarios

![](http://snag.gy/28Bvs.jpg)

Nota: 
* x++= Cuando el operador esta después de la variable (posfijo) se va a operar la variable después de ser utilizado.
* ++x= Cuando el operador esta antes de la variable (prefijo) se va a operar la variable antes de ser utilizado.

![](http://snag.gy/nR1mK.jpg)

Ejemplo

![](http://snag.gy/YaBig.jpg)