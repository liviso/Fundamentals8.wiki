### La clase Object

Todas las clases son en realidad subclases de una clase más amplia: la clase Object. Cuando decimos esto estamos diciendo que todas las clases que utilicemos hasta las que creamos se extienden de la clase Object.

**Los métodos de la clase Object en Java**

![](http://snag.gy/JuItv.jpg)

**Método toString()**

El método toString() devuelve un String que representa el objeto. El contenido de este String depende del objeto sobre el que se esté aplicando.

El método toString() se invoca de forma automática cuando se nuestra un objeto mediante la instrucción System.out.println o System.out.print.

Esto quiere decir que las siguientes instrucciones son equivalentes:

``` java
System.out.println(unObjeto.toString());
System.out.println(unObjeto);
```

En el siguiente ejemplo se muestran algunos objetos creados, y se muestran en consola.
![](http://snag.gy/ZZkwe.jpg)