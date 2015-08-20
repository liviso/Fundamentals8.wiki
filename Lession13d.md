### Expresiones lambda

Las expresiones lambda son como los métodos utilizados como argumento para otro método. Tienen todo lo que un método tiene:
* Los parámetros de entrada
* Un cuerpo de método
* Un valor de retorno

![](http://snag.gy/bVuN8.jpg)

**replaceAll**

``` java
import java.util.Arrays;
import java.util.List;
import java.util.ArrayList;

public class ModifyList {

    public static void main(String[] args) {
        String[] names = {"Ned", "Fred", "Jessie", "Alice", "Rick"};
        List<String> myList = new ArrayList(Arrays.asList(names));

        System.out.println("Before replaceAll " + myList);

        myList.replaceAll(s -> s.toUpperCase());
        System.out.println("List. replaceAll lambda: " + myList);

    }
}
```

Salida

``` java
Before replaceAll [Ned, Fred, Jessie, Alice, Rick]
List. replaceAll lambda: [NED, FRED, JESSIE, ALICE, RICK]
```
### Las API mejoradas que utilizan Lambda

Hay tres API mejoradas que aprovechan las expresiones lambda:

* java.util.functions: Nueva. Proporciona tipos destino de las expresiones lambda
* java.util.stream: Nueva. Proporciona clases que admiten operaciones de flujos de valores
* java.util: Mejorada. Interfaces y clases que conforman el marco colecciones. Mejora de usar expresiones lambda. Incluye List y ArrayList.

Un tipo lambda especifica el tipo de expresión que un método está esperando. 

* replaceAll toma una expresión de tipo UnaryOperator.

![](http://snag.gy/fSyte.jpg)

* Todos los tipos de hacen cosas similares, pero tienen diferentes entradas, declaraciones, y salidas.

**El tipo UnaryOperator Lambda**

A UnaryOperator tiene una sola entrada y devuelve un valor del mismo tipo que la entrada.

* Ejemplo String in  - String out 
* El cuerpo del método actúa sobre la entrada de alguna manera, devolviendo un valor del mismo tipo que el valor de entrada.
* Ejemplo replaceAll

![](http://snag.gy/XAJPt.jpg)

**El tipo predicado Lambda**

* Un tipo predicado toma un solo argumento de entrada y devuelve un valor lógico (boolean).

Ejemplo: String in - boolean out  

* removeIf toma una expresión de tipo predicado. Elimina todos los elementos del ArrayList que satisfacen la expresión Predicado.

![](http://snag.gy/bCz3o.jpg)

Ejemplos

``` java
public class ModifyList {
    public static void main(String[] args) {
        String[] names = {"Ned", "Fred", "Jessie", "Alice", "Rick"};
        List<String> myList = new ArrayList(Arrays.asList(names));

        myList.removeIf(s -> s.equals("Alice"));
        System.out.println("myList: " + myList+ " \nsize: "+myList.size());
         
        myList.removeIf(s ->s.length()>5);
        System.out.println("myList: " + myList);
   }
}
```

Salida

``` java
myList: [Ned, Fred, Jessie, Rick] 
size: 4
myList: [Ned, Fred, Rick]
```

Veamos un ejemplo de como podemos aplicar las expresiones lambda en la interfaz Comparable, en la clase Person creada en la lección pasada.

``` java
Collections.sort(person, (Person p1, Person p2)->p1.getNombre().compareTo(p2.getNombre()));
```