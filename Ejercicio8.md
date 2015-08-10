### Métodos con tipo retorno

* Crear un paquete con el nombre de util, en el proyecto que se ha estado trabajando.
* Crear una clase que se llame Entrada.java

Esta clase será muy practica porque ya no sera necesario crear objetos de  InputStreamReader y BufferedReader en cada clase que se requiera, con un solo objeto bastara para ingresar datos desde teclado.

``` java
import java.io.InputStreamReader;
import java.io.BufferedReader;
import java.io.IOException;


public class Entrada {

    static String incializar() {
        String buzon = "";
        InputStreamReader flujo = new InputStreamReader(System.in);
        BufferedReader teclado = new BufferedReader(flujo);
        try {
            buzon = teclado.readLine();
        } catch (IOException ex) {
            System.out.println("Entrada Incorrecta");
        }
        return buzon;
    }

    public static int entero() {
        int valor = Integer.parseInt(incializar());
        return valor;
    }

    public static double real() {
        double valor = Double.parseDouble(incializar());
        return valor;
    }

    public static String cadena() {
        String valor = incializar();
        return valor;
    }

    public static char caracter() {
        String valor = (incializar());
        return valor.charAt(0);
    }

}
```
¿Cómo mandar llamar a estos métodos, para introducir datos desde teclado?

``` java
public class Test {
    public static void main(String[] args) {
        System.out.println("Ingresa un entero");
        int valor=Entrada.entero();
    }
}
```
Únicamente haciendo mención al nombre de la clase seguido del nombre del método. 