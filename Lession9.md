### Encapsulación

Mantener los atributos de los objetos como privados y proporcionar acceso a los mismos a través de métodos públicos (métodos de acceso). Proporcionando la protección de datos "sensibles". Facilidad y flexibilidad en el mantenimiento de las aplicaciones.

**Convención de los Java Beans**

**Getters **
* Si la propiedad no es de tipo boolean el prefijo debe ser get 
* Si la propiedad es de tipo boolean el prefijo debe ser is  
* Deben  de  ser public,  no  recibir ningún  argumento,  y  devolver un  valor del  mismo  tipo  que  el  setter para la  propiedad. 

**Setters **
* El prefijo debe ser set 
* Deben de ser public, recibir un parámetro del mismo tipo que la propiedad, y devolver void 




### Herencia

Podemos definir a la herencia como la capacidad de crear clases que adquieran de manera automática los miembro (atributos y métodos) de otras clases que ya existen, pudiendo al mismo tiempo añadir atributos y métodos propios.

Entre las principales ventajas de la herencia, se encuentra;

* **Reutilización de código**: En aquellos casos donde se necesite crear una clase que, deba incluir los métodos definidos en otra, la herencia evita tener que reescribir todos esos métodos en la nueva clase.

* **Mantenimiento de las aplicaciones existentes**: Podemos crear una clase que herede a la primera, adquiriendo toda su funcionalidad y añadiendo la suya propia. 

En POO, a la clase que va a ser heredada se le llama **superclase** o **clase base**, mientras que a la que hereda se le conoce como subclase o clase derivada.