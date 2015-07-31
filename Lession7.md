### Cómo funciona la concatenación de Strings en Memoria?

El método concat se utiliza aquí, y se crea un nuevo objeto de tipo String y se devuelve una nueva cadena de referencia que apunta a este nuevo objeto.

En el diagrama, esto se demuestra por el hecho de que la cadena de referencia  myString 0x034009 ya no lo es, porque ese objeto ya no se conoce, ahora es inaccesible y será basura recogida. 

![](http://snag.gy/yILLQ.jpg)

Lo mismo ocurre cuando se utiliza el operador (+) para concatenar cadenas.

![](http://snag.gy/219mZ.jpg)