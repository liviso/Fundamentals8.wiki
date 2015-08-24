### Interfaces

Habíamos comentado que Java no permite definir herencia múltiple, por lo tanto cada clase tendrá un único "padre". Esto de ninguna manera debe ser considerado como una limitación, ya que el diseño de clase y objetos bien planteado, una clase nunca debería necesitar heredar métodos y/o atributos de más de una única clase base.

Para comprender esto formularemos la siguiente pregunta: ¿qué tienen en común un teléfono celular, un telégrafo y una paloma mensajera? La respuesta es que los tres **permiten enviar mensajes**.

Si lo planteamos en términos de clases, entones deberíamos pensar en una clase base Comunicador, con un método abstracto _enviarMensaje_ y las clases _TelefonoCelular_, _PalomaMensajera_ y _Telegrafo_ heredando de Comunicador.

El hecho de que TelefonoCelular herede de Comunicador limita seriamente su funcionalidad ya que este probablemente debería heredar de la clase Teléfono. 

Las interfaces proveen una solución a este tipo de problemas y constituyen uno de los recursos fundamentales para el diseño de aplicaciones Java.

Es un conjunto de métodos Java que una clase debe implementar .Una interface define un contrato que una clase tiene que cumplir al implementar los métodos .

_Una Interfaz es una clase 100% abstracta._

**¿Para que se usa un interface en Java?**

Un interface en Java se usa para añadir flexibilidad al programa que estamos construyendo.

**Reglas**

* Se usa la palabra reservada _implements_.
* Una interfaz no puede implementar otra interfaz.
* Una interfaz si puede heredar de varias interfaces.
* Todos los métodos de una interfaz son _public abstract_
* Todos los atributos de una interfaz son _public final_
* Si una clase concreta implementa a una interfaz, se deben de implementar todos los métodos abstractos.
* Una interfaz no puede ser final.
* Los métodos sobrescritos deben ser public.

![](http://snag.gy/UTI6E.jpg)

**Implementando la interface Returnable**

![](http://snag.gy/1KBTE.jpg)

![](http://snag.gy/zUgAP.jpg)

Acceso a métodos desde una interface

![](http://snag.gy/8hFDg.jpg)

**Casteo de la referencia de una interface**

La interface Returnable no sabe acerca de los métodos que hay en Trousers. Usando el casting podemos accesar a los métodos definidos fuera de la interface.

![](http://snag.gy/8KGM6.jpg)

### Metodo default en una Interface

A partir de la versión 8 de Java, se pueden crear métodos default.

Características

* El método debe usar la palabra reservada default
* Son métodos totalmente dentro de una interface
* Proporciona mecanismos de herencia útiles.

Ejemplo

``` java
public interface SalesCalc{
public default void printItem() {

    }

}
```
Para diseñar un default method necesitamos crear una interface.

Ejemplo 1.

Creamos una interface con el nombre _CalVentas_, la cual va a contener un método abstracto que se encargara de calcular la ganancia.

``` java
public interface CalVentas {

    public double calcGanancia();

    public default void imprimirVigencia() {
        System.out.println("Enero 2016");
    }

    public default void imprimirReporteArticulo() {

        System.out.println("Ganancia: " + this.calcGanancia());
    }
}
```

En las interfaces también podemos crear métodos estáticos

``` java
 public static void calculoGastos(){
    
}
``` 

Ahora creamos una clase con el nombre _ProductoraCemento_, la cual va a implementar la interface _CalVentas_, marcara un error, en esa linea, porque necesitamos implementar los métodos abstractos de la interface.
![](http://snag.gy/qSUV7.jpg)

``` java
public class ProductoraCemento implements CalVentas{
    private String nombre;
    private double precioVenta;
    private double costo;
    private double peso;

    public ProductoraCemento() {
    }

    public ProductoraCemento(String nombre,double precioVenta, double costo, double peso) {
        this.nombre=nombre;
        this.precioVenta = precioVenta;
        this.costo = costo;
        this.peso = peso;
    }    

    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public double getPrecioVenta() {
        return precioVenta;
    }

    public void setPrecioVenta(double precioVenta) {
        this.precioVenta = precioVenta;
    }

    public double getCosto() {
        return costo;
    }

    public void setCosto(double costo) {
        this.costo = costo;
    }

    public double getPeso() {
        return peso;
    }

    public void setPeso(double peso) {
        this.peso = peso;
    }
    
    @Override
    public double calcGanancia() {
        return precioVenta-costo;
    }

 public void costoTransporte(){
        System.out.println("Costo de Transporte");
    }
}
```
Automáticamente se añadirá a la clase el default method y se podrá utilizar como si se tratara de un método normal.

Ahora creamos una clase de prueba.

``` java
public class TestCementoTolteca {
    public static void main(String[] args) {
        
       // ProductoraCemento pc= new ProductoraCemento();
        
        CalVentas tolteca= new ProductoraCemento("Productora Tolteca", 345, 200, 100);
        tolteca.imprimirReporteArticulo();
        tolteca.imprimirVigencia();
    }
}
```

Salida

``` java
Ganancia: 145.0
Enero 2016
```

Peso si queremos acceder al método costoTransporte, con la referencia tolteca, no podemos, al menos que apliquemos el casting, veamos como:

``` java
if(tolteca instanceof ProductoraCemento){
((ProductoraCemento)tolteca).costoTransporte();
}
```

Salida

``` java
Ganancia: 145.0
Enero 2016
Costo de Transporte
```

* También podemos agregar métodos estáticos.
* Se pueden declarar constantes.

![](http://snag.gy/YLRAn.jpg)

### Reglas

``` java
class Foo {}

class Bar implements Foo {
} // Error una clase no puede implementar otra clase{}

interface Baz {}

interface Fi {}

interface Free {}


implements Baz{}//Error una interface no puede implementar otra interface

interface Zoo extends Foo {
} //Error, una interface no puede extender de una clase

interface Boo extends Fi {
} //  Ok. una interface puede extender de una interface

class Toon extends Foo , Button{} // Error una clase no puede extender de multiples clases

class Zoom implements Fi, Baz {
} //ok. Una clase puede implementar muchas interfaces

interface Vroom extends Fi, Baz {
} //Ok. Una interface puede extender de multiples interfaces.

class Yow extends Foo implements Fi {
} // ok. La clase puede hacer ambas,
//  pero  extends debe ir primero 

```
