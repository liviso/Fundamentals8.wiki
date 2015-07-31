### Cómo funciona la concatenación de Strings en Memoria?

El método concat se utiliza aquí, y se crea un nuevo objeto de tipo String y se devuelve una nueva cadena de referencia que apunta a este nuevo objeto.

En el diagrama, esto se demuestra por el hecho de que la cadena de referencia  myString 0x034009 ya no lo es, porque ese objeto ya no se conoce, ahora es inaccesible y será basura recogida. 

![](http://snag.gy/yILLQ.jpg)

Lo mismo ocurre cuando se utiliza el operador (+) para concatenar cadenas.

![](http://snag.gy/219mZ.jpg)

**Llamadas de métodos de la clase String, que devuelven datos primitivos**

Una llamada al método puede devolver un solo valor de cualquier tipo. Un ejemplo de un método de tipo primitivo int es el siguiente: 

```java
     String hello = "Hello World";
     int stringLength = hello.length(); 
```

**Llamadas de métodos de la clase String, que devuelven un objeto**

```java
String greet = " HOW ".trim();
String lc = greet + "DY".toLowerCase();
```
o
```java
String lc = (greet + "DY").toLowerCase();
```