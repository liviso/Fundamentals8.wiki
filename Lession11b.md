### Parseo del array args[]

El parámetro args es un array de Strings que debe aparecer obligatoriamente como argumento del método main en un programa Java.

Recordemos que el nombre de args no es obligatorio, puede ser cualquier otro nombre. Es útil cuando tenemos un programa en el que pedimos al usuario ingresar ciertos datos, por ejemplo; un número, una cadena, etc, sin escribir el código para pedirlos, los mandamos directamente en el args[], para realizar pruebas. 

### ¿Como realizarlo desde un entorno de desarrollo Netbeans?

1.- Crear un proyecto nuevo (Aplicación Java) con el nombre edu.mx.testArgs.
![](http://snag.gy/mjyaf.jpg)
2.- Crea una clase Java con el nombre TestArgs, y agregar el siguiente código.

``` java
public class TestArgs {
    public static void main(String[] args) {
       
      new TestArgs().argumento(args[0]);
    }
    
    public void argumento(String arg){
          System.out.println("Hola: "+arg);
    }
}
```

3.- Seleccionamos el proyecto, damos clic derecho -> propiedades.
![](http://snag.gy/UdDQR.jpg)

4.- Ir a la seccion **run**, elegir el nombre de la clase principal, y en el campo de argumentos colocar cualquier texto, pulsar aceptar. 
![](http://snag.gy/PlPUl.jpg)

5.- Seleccionar el  proyecto completo, dar clic en la opción run. 

![](http://snag.gy/mWLMr.jpg)

Aparece la salida de nuestro programa.

``` java
Hola: olivia
```

### ¿Cómo pasamos los argumentos mediante la linea de comandos?

Requerimientos:
* [Configurar la variable de entorno JAVA_HOME](./Practice1)
* [Configurar la variable CLASSPATH](./Practice1)

1.- Crear una clase java en el escritorio con el nombre Test.java

``` java
public class Test {
    public static void main(String[] args) {
       System.out.println("Total is:"+(args[0]+args[1]));
        int arg1 = Integer.parseInt(args[0]);
        int arg2 = Integer.parseInt(args[1]);
        System.out.println("Total is: " + (arg1+arg2));

    }
}
```

2.- Compilar la clase, con el comando _javac Test.java_

![](http://snag.gy/qyIBz.jpg)

3.- Se coloca el comando para ejecutar una clase: _java Test_, y separando por espacios colocar los argumentos necesarios, de acuerdo al código de la clase Test, se necesita enviar dos parámetros, los cuales son dos Strings, después con el método _parseInt_, se realiza un parseo a entero y se imprime la suma total.

![](http://snag.gy/cj3hu.jpg)