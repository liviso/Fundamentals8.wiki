Una excepción es una situación anómala que puede producirse durante la ejecución de un programa, como puede ser un intento de división entre 0, un acceso a posiciones de un array fuera de los limites del mismo o un fallo durante la lectura de datos de entrada y salida. 

Java maneja situaciones inesperadas mediante excepciones. Algo inesperado sucede en el programa.
Java no sabe que hacer, por lo que:
- Crear un manejo de excepción que contiene información útil
- Lanza la excepción al código que invoca el método problemático.

Además de excepciones, en un programa Java pueden producirse errores. Un error representa una situación anormal irreversible, como por ejemplo un fallo de la maquina virtual. Por regla general un programa no deberá intentar recuperarse de un error, dado que son situaciones que se escapan de un programador.

![](http://snag.gy/mqgh1.jpg)

También puede crear sus propias excepciones simplemente extendiendo la clase java.lang.Exception. Esto es muy útil para el manejo de circunstancias excepcionales que pueden surgir en el flujo normal de una aplicación. (Ejemplo: 
BadCreditException).

**Tipos de Excepciones**

* Excepciones check (marcadas). Su captura debe de ser obligatoria, se producen al invocar a ciertos métodos de determinadas clases y son lanzadas desde el interior de dichos métodos como consecuencia de algún fallo durante la ejecución de los mismos.

Todas las clases de excepciones, salvo RuntimeException y sus subclases, pertenecen a este tipo.

Un ejemplo de excepción check es IOException. Esta excepción es lanzada por el método readLine() de la clase BufferedReader cuando se produce un error durante la operación de lectura, lo que obliga al programa que va a hacer uso de dicho método a capturar la excepción.

* Excepciones Uncheck (no marcadas). Pertenecen a este grupo todas las excepciones de tiempo de ejecución, es decir RuntimeException y todas sus subclases. 

No es obligatorio capturar dentro de un programa Java una excepción no marcada, el motivo es que gran parte de ellas (NullPointerException, ClassCastException), se producen como consecuencia de una mala programación.

Ejemplo 

![](http://snag.gy/8uUvO.jpg)

![](http://snag.gy/OUTo8.jpg)

Exception es subclase de Throwable. 

Si durante la ejecución de un programa Java se produce una excepcion y está no es capturada, la maquina virtual provoca la finalización inmediata del mismo, enviando a la consola el volcado de pila.

![](http://snag.gy/GUWs2.jpg)

**Captura de Excepciones**

Permite cachar el objeto de excepción lanzado por la instrucción e indicar las diferentes acciones a realizar según la clase de excepción producida.

![](http://snag.gy/5Gbht.jpg)

Sentencia Try-Catch

* try es un bloque para detectar excepciones.
* catch es un manejador para capturar excepciones de los bloques try.

Ejemplo 1

``` java
int numerador=0;
int denominador=10;
try{
double division= numerador/denominador;
}catch(ArithmeticException e){
System.out.println("No se puede dividir entre 0");
}   
```
Ejemplo 2

``` java
public class Utils {
    
    public void doThis(){
        try {
            doThat();
        } catch (Exception e) {
            System.out.println("doThis - Exception caught "+e.getMessage());
        }
    }
    public void doThat() throws Exception {
        System.out.println("doThat: Throwiing exception");
        throw new Exception("Ouch!");
    }
    public static void main(String[] args) {
       Utils theUtils= new Utils();
       theUtils.doThis();
        System.out.println("Back to main method");
    }
}
```
Salida

```  java
doThat: Throwiing exception
doThis - Exception caught Ouch!
Back to main method
```

![](http://snag.gy/SKQ4w.jpg)

Mala Practica

![](http://snag.gy/TeFab.jpg)

**Excepciones Multiples**

``` java
import java.io.File;
import java.io.IOException;

public class ManejoArchivo {

    public static void main(String args[]) {
        try {
            createFile();
        } catch (IOException ioe) {
            System.out.println(ioe);
        } catch (IllegalArgumentException iae) {
            System.out.println(iae);
        } catch (Exception e) {
            System.out.println(e);
        }
    }

    public static void createFile() throws IOException {
        File testF = new File("C:\\Users\\Livs\\Desktop");
        File tempF = testF.createTempFile("tem", null, testF);

        System.out.println("Temp filename: " + tempF.getPath());
        int myInt[] = new int[5];
        myInt[5] = 25;
    }
}
```

**Creando nuestras propias Excepciones**

**Finally**

Su uso es opcional. El bloque finally se ejecutará tanto si se produce una excepción como si no, garantizando así que un determinado conjunto de instrucciones siempre sean ejecutadas.

Si se produce una excepción en try, el bloque finally se ejecutará después del catch para el tratamiento de la excepción. En caso de que no hubiese ningún catch para el tratamiento de la excepción producida, el bloque finally se ejecutara antes de propagar la excepción. 

**Algunas Reglas**

* El bloque finally siempre se va a ejecutar.
* Si hay un try, debe existir un catch o un finally.
* Debe ir de la más especifica a la más general.
* Las excepciones check deben ser tratadas.
* Las excepciones uncheck pueden ser o no tratadas.
* Throw crea tu propia excepcion.
* Puedes lanzar tus propias excepciones.
* Puede haber mas de un catch.
* Solo puede haber un bloque finally.