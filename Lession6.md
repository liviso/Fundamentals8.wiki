## Recordando......

### Una Clase
* Describe las propiedades de un objeto y su comportamiento.
* Es usado para crear instancias de objetos.

![](http://snag.gy/5Wm0L.jpg)

**Componentes de una clase**
![](http://snag.gy/p4obY.jpg)

### Programación Orientada a Objetos (POO)

La programación orientada a objetos se puede definir como una técnica o estilo de programación que utiliza objetos como bloques esenciales de construcción. Los elementos básicos de la POO son: objetos, métodos y clases.

En la POO objetos son los elementos principales de construcción, pero simplemente comprenderlos o usarlos dentro de un programa, no significa que se esté programando en un modo orientado a objetos. Los objetivos de esta modalidad de programación son el mejoramiento de la productividad del programador por medio del manejo de la complejidad del software a través del uso de clases y sus objetos asociados.

Los objetos tienen propiedades como, tamaño, nombre, forma, color, y también tienen comportamientos.

**Abstracción**

La abstracción permite no preocuparse de los detalles accesorios, y generalizar y centrarse en los aspectos que permiten tener una visión global del problema.

![](http://snag.gy/KzHKK.jpg)

Modelo de Propiedades y Comportamientos

![](http://snag.gy/rY9vT.jpg)

Creando Instancias de Objetos

![](http://snag.gy/LneZR.jpg)

Con la variable de referencia creada,  con un operador punto (.) se puede acceder a los campos y métodos de una Clase.

![](http://snag.gy/eFxF2.jpg)

Objetos con otro objeto como una propiedad

![](http://snag.gy/ireEX.jpg)

### Referencia de Objetos en Memoria
*Stack: Contiene variables locales

*Heap: Contiene Objetos

![](http://snag.gy/QLc4p.jpg)

Una variable es un espacio fisico en  memoria para almacenar un dato. Este lugar en la memoria es el Stack.

Cuando se crea un objeto en Java, como en “new Shirt()”, el objeto se guarda en una parte de la memoria llamada Heap. Cuando asignamos el objeto a una variable como en “myShirt= new Shirt()”, lo que guardamos en Shirt es la dirección de memoria Heap donde está el objeto.

![](http://snag.gy/mJjjJ.jpg)

En el ejemplo anterior myShirt y yourShirt apuntan al mismo objeto. 
Se inicia el recolector de basura, y significa que ese espacio estará disponible para almacenar objetos.


![](http://snag.gy/JkvHO.jpg)

Una variable creada para un arreglo es una referencia de un objeto, no es un tipo de dato primitivo.

int[]  ages = new ages[4];


![](http://snag.gy/Ytroc.jpg)

### Almacenamiento de Arrays en Memoria

int age = 35;

int[] ages = {19, 42, 92};

![](http://snag.gy/Qh01s.jpg)
