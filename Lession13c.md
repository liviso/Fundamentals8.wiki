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
//access via Iterator
Iterator iterator = listA.iterator();
while(iterator.hasNext()){
  String element = (String) iterator.next();
}
```

Salida
``` java
Usando Iterator

element 0
element 1
element 2
```

_Utilizando For-each_ 

``` java
for (Object object : listA) {
String element = (String) object;
System.out.println(element);
}
```

_Utilizando un cliclo for_

``` java
for(int i=0; i < listA.size(); i++) {
Object obj = listA.get(i);
}
```
En java 8 podemos utilizar lambdas, veamos como 

``` java
items.forEach(lista -> System.out.println(lista));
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

Ejemplo 2. Utilizando Genéricos

``` java
import java.util.List;
import java.util.ArrayList;

public class Person {
    private String nombre;
    private String dni;

    public Person(String nombre, String dni) {
        this.nombre = nombre;
        this.dni = dni;
    }

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public String getDni() {
        return dni;
    }

    public void setDni(String dni) {
        this.dni = dni;
    }
    
    @Override
    public String toString(){
        return "Nombre: "+this.nombre+" Dni: "+this.dni;
    }
    
}

class TestPerson{
    public static void main(String[] args) {
        
        Person person1= new Person("Olivia", "1234");
        Person person2= new Person("Maria", "1235");
        
        List <Person>person= new ArrayList<>();
        
        person.add(person1);
        person.add(person2);
        
        for(Person personas:person){
            System.out.println(personas);
        }
    }
}
```
### Interfaces Comparable y Comparator

* **Comparator:** En el que tú especificas la forma en la que quieres que sean ordenados.

``` java
public class Person implements Comparator<Person>{
......
@Override
    public int compare(Person per1, Person per2) {
        if (per1.toString().length() < per2.toString().length()) {
            return 1;
        } else if (per1.toString().length() > per2.toString().length()) {
            return -1;
        } else {
            return 0;
        }
    }
}
```

Salida. Se ordenaron de acuerdo al tamaño del nombre

``` java
Nombre: Bonifacio Dni: 2235
Nombre: Azucena Dni: 3535
Nombre: Zuri Dni: 1235
Nombre: Oli Dni: 3234
```
* **Comparable:** Ordena los elementos según su orden natural (de menor a mayor o alfabéticamente).

``` java
public class Person implements Comparable{
.......
@Override
    public int compareTo(Object t) {
        return this.nombre.compareTo(((Person)t).getNombre());
    }
}

```

Salida. Se ordenaron por el nombre

``` java
Nombre: Azucena Dni: 3535
Nombre: Bonifacio Dni: 2235
Nombre: Olivia Dni: 3234
Nombre: Zuriel Dni: 1235
```

### Convirtiendo un arreglo en una Lista
La clase java.util.Arrays tiene muchos métodos estáticos de utilidad para trabajar con arrays.

``` java
String[] nums = {"one", "two", "three"};
List<String> myList = Arrays.asList(nums);

for (String numero : myList) {
System.out.println(numero);
}
```
**Convirtiendo de un array a un ArrayList**

``` java
String[] nums = {"one","two","three"};
List<String> myList = Arrays.asList(nums);  
ArrayList<String> myArrayList = new ArrayList(myList);

```

Existe un atajo, veamos como hacerlo

``` java
String[] nums = {"one","two","three"};
ArrayList<String> myArrayList = 
new ArrayList( Arrays.asList(nums));  
```


* Utilizar ArrayList cuando se quiera una iteración rápida, y no hacer muchas operaciones de inserción o borrado. 
* LinkedList. Es ordenado por indice como el ArrayList pero itera más lentamente, es buena opción cuando se quiere rapidez de inserción y eliminación.

### Stream en Java 8

Un Stream representa una secuencia de elementos y soporta diferentes tipos de operaciones para realizar cálculos sobre esos elementos.

Ejemplo 3

``` java
List<String> myList = Arrays.asList("a1", "a2", "b1", "c2", "c1");

myList.stream()
 //  .filter(s -> s.startsWith("c"))
     .map(String::toUpperCase)
     .forEach(System.out::println);
```

Salida

``` java
A1
A2
B1
C2
C1
```