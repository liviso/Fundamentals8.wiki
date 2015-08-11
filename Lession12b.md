### Clases Abstractas

**Abstracción**

La abstracción permite no preocuparse de los detalles accesorios, y generalizar y centrarse en los aspectos que permiten tener una visión global del problema.

![](http://snag.gy/KzHKK.jpg)

![](http://snag.gy/qbXrV.jpg)

Una clase que declara la existencia de métodos pero no la implementación de dichos métodos (o sea, las llaves { } y las sentencias entre ellas), se considera una clase abstracta. 

**Reglas**

* Una clase abstracta puede contener métodos no-abstractos pero al menos uno de los métodos debe ser declarado abstracto. 
* Para declarar una clase o un método como abstractos, se utiliza la palabra reservada abstract.
* Una clase abstracta no se puede instanciar pero si se puede heredar y las clases hijas serán las encargadas de agregar la funcionalidad a los métodos abstractos.
* Si un método es abstracto en una clase, esta debe de ser abstracta.
* La clase abstracta no puede ser final.
*Si es una clase concreta, debe implementar todos los métodos abstractos.

Ejemplo

![](http://snag.gy/mHssm.jpg)

Extendiendo de una clase Abstracta

![](http://snag.gy/rw1Pa.jpg)