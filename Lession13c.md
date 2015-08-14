### Colecciones

Las interfaces que debes conocer para el examen y para tu vida javística en general son 9.

![](http://snag.gy/IV4Vr.jpg)

Las clases que implementan estas interfaces y que tu necesitas conocer para el examen son las 13 presentadas en la siguiente tabla.

![](http://snag.gy/O0ih2.jpg)
Pero existen más. 

* collection (con c minúscula). Nombre para identificar cualquier estructura que contenga una colección de elementos y permita iterar a través de ellos. 
* Collection: Interface java.util.Colection
* Collections: Clase java.util.Colletions

Interfaces y jerarquía de clases para colecciones.

![](http://snag.gy/3aVdN.jpg)


* List: Lista de objetos (clases que implementan List).
* Set: Únicos objetos (clases que implementan Set).
* Maps: Objetos con un único ID (clases que implementan Map).
* Queues: Objetos organizados por el orden en que se van a procesar.

La siguiente figura muestra  la estructura de un List, un Set, y un Map.

![](http://snag.gy/X2OdE.jpg)

No tienen un tamaño fijo, y permiten añadir y eliminar objetos en tiempo de ejecución.

**Usando la Interface List**

java.util.list es una interfaz de subtipo java.util.Collection. Representa una lista ordenada de objetos, lo que significa poder acceder a los elementos en un orden especifico, y también por un indice .

Algunos ejemplos de como crear una lista son: 

``` java
List listA = new ArrayList();
List listB = new LinkedList();
List listC = new Vector(); //Obsolete Collection
List listD = new Stack();
```

**Ejemplo 1. Agregando Elementos**

``` java
 public static void main(String[] args) {
        List listA = new ArrayList();

        listA.add("element 1");
        listA.add("element 2");
        listA.add("element 3");
    }
```

**Accesando a una lista**

``` java
//access via index
listA.get(0);
listA.get(1);
listA.get(2);
```

**¿Como recorrer una lista?**

La manera más común de examinar los elementos de un List es con el uso de un **Iterator**. Un Iterator es un objeto que está asociado con una colección especifica. Te permite recorrer la colección paso a paso. Hay dos métodos de Iterator que se necesitan saber para el examen:

* boolean **hasNext()**. Retorna true si hay por lo menos un elemento más que se pueda recorrer de la colección.
* Object **next().** Este método retorna el siguiente objeto en la colección y se mueve hacia delate después que el elemento ha sido retornado.


``` java
List listA = new ArrayList();

listA.add("element 0");
listA.add("element 1");
listA.add("element 2");

//access via index

System.out.println(listA.get(0));
System.out.println(listA.get(1));
System.out.println(listA.get(2));

//access via Iterator
Iterator iterator = listA.iterator();
while(iterator.hasNext()){
  String element = (String) iterator.next();
}


//access via new for-loop
for(Object object : listA) {
    String element = (String) object;
}
```

Salida
``` java
Accesando por el indice

element 0
element 1
element 2

Usando Iterator

element 0
element 1
element 2

Usando for-each

element 0
element 1
element 2
```
**Método size()**

Obtiene el tamaño de la lista

``` java
System.out.println("tamaño: "+listA.size());
```

**Método clear**

Remueve los elementos de la lista

``` java
listA.clear();
```

**Método remove(int index)**

Eliminar un elemento de la lista 

``` java
listA.remove(0);
```

### Listas Genéricas

En Java 6, se definían de esta manera 

``` java
ArrayList <String> stuff = new ArrayLisr <String>();
Lis <Dog> myDogs = new ArrayList <Dog> ();
Map <String, Dog> dogMap= new HashMap <String, Dog>();
```

Los parámetros son duplicados en la declaración anterior. A partir de Java 7, la declaración fue simplificada como: 

``` java
ArrayList <String> stuff = new ArrayList<>();
List <Dog> myDogs = new ArrayList <> ();
Map <String, Dog> dogMap = new HashMap<>();
```



* Utilizar ArrayList cuando se quiera una iteración rápida, y no hacer muchas operaciones de inserción o borrado. 
* LinkedList. Es ordenado por indice como el ArrayList pero itera más lentamente, es buena opción cuando se quiere rapidez de inserción y eliminación.