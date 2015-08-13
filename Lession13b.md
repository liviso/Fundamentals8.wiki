### Interfaces

Habíamos comentado que Java no permite definir herencia múltiple, por lo tanto cada clase tendrá un único "padre". Esto de ninguna manera debe ser considerado como una limitación, ya que el diseño de clase y objetos bien planteado, una clase nunca debería necesitar heredar métodos y/o atributos de más de una única clase base.

Para comprender esto formularemos la siguiente pregunta: ¿qué tienen en común un teléfono celular, un telégrafo y una paloma mensajera? La respuesta es que los tres **permiten enviar mensajes**.

Si lo planteamos en términos de clases, entones deberíamos pensar en una clase base Comunicador, con un método abstracto _enviarMensaje _ y las clases _TelefonoCelular_, _PalomaMensajera _y _Telegrafo _heredando de Comunicador.

El hecho de que TelefonoCelular herede de Comunicador limita seriamente su funcionalidad ya que este probablemente debería heredar de la clase Teléfono. 

Las interfaces proveen una solución a este tipo de problemas y constituyen uno de los recursos fundamentales para el diseño de aplicaciones Java.

_Una Interfaz en una clase 100% abstracta._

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