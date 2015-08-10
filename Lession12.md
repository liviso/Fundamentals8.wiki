### Herencia

Podemos definir la herencia como la capacidad de crear clases que adquieran de manera automática los miembros (atributos y métodos) de otras clases que ya existen, pudiendo al mismo tiempo añadir atributos y métodos propios.

**Ventajas**

* **Reutilización de código**. En aquellos casos donde se necesite crear una clase que, ademas de otros propios, deba incluir los métodos definidos en otra, la herencia evita tener que reescribir todos esos métodos en la nueva clase.

* **Mantenimiento de aplicaciones existentes**. Utilizando la herencia, si tenemos una clase con una determinada funcionalidad y tenemos la necesidad de ampliar dicha funcionalidad, no necesitamos modificar la clase existente, si no que podemos crear una clase que herede a la primera, adquiriendo toda su funcionalidad y añadiendo la suya propia.

**Nomenclatura y reglas**

Relación de Herencia 

![](http://snag.gy/DmYoN.jpg)

En POO, a la clase que va a ser heredada se le llama superclase o clase base, mientras que a la que hereda se le conoce como subclase o clase derivada.

_Reglas_

* En Java no está permitida la gerencia múltiple, es decir, usa subclase no puede heredar más de una clase.
* Si es posible un herencia multinivel, es decir, A puede ser heredada por B y C puede heredar de B
* Una clase puede ser heredada por varias clases.

![](http://snag.gy/Bp1sO.jpg)

### Relación "Es Un"

La herencia entre dos clases establece una relación entre las mismas de tipo "Es un", lo que significa que un objeto de una subclase también "es un" objeto de la superclase.

Por ejemplo Vehículo es la superclase de Coche, por lo que un Coche "es un" Vehículo. De la misma forma, Animal es la superclase de Mamífero y está a su vez es superclase de León, esto nos lleva a que un León "es un" mamífero y "es un" animal.

Ejemplo

Tenemos una representación de una tabla con la clase Shirt y Troursers, se encuentran totalmente encapsuladas para que solo puedan ser accedidas por medio de los métodos get y set, observamos que ambas clases ocupan muchos de los mismos métodos, esto puede dar lugar a la duplicación de código, por lo que el mantenimiento y la expansión de código, es muy propenso a errores.

![](http://snag.gy/8gCvK.jpg)


