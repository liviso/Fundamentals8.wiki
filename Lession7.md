En Java las cadenas de caracteres no corresponden a ningún tipo básico, si no que son objetos pertenecientes a la clase java.lang.String.

**Creación de objetos String**

Para crear un objeto String, podemos utilizar el operador **new**. La siguiente instrucción crea un objeto String a partir de la cadena indicada y lo referencia con la variable s: 

```java
     String s= new String ("Texto de Prueba"); 
```

Sin embargo, dada la amplia utilización de estos objetos dentro de un programa, Java permite crear y asignar un objeto de tipo String a una variable de la misma forma que se realiza con cualquier tipo de dato primitivo.

```java
     String s="Texto de Prueba"; 
```

**Inmutabilidad de los objetos String**

En Java, las cadenas de caracteres son objetos inmutables, esto significa que una vez que el objeto se ha creado, no puede ser modificado.

Ejemplo:

```java
     String s="Hola";
     s=s+ "que tal";
```

Al concatenar "Hola" con "que tal" se esta creando un nuevo objeto de texto "Hola que tal".
 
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

**Principales métodos de la clase String **
* int **length()**. Devuelve el número de caracteres de la cadena sobre la que se aplica.
* boolean equals(String otra). Compara la cadena con otra. haciendo distinción entre mayúsculas y minúsculas, se debe de utilizar este método en vez del operador ==, cuando se van a comparar dos cadenas de texto:
```java
String s1="Hola Mundo";
String s2=new String (s1);
        
// s2=s1;
System.out.println(s1+"=="+s2+" "+(s1==s2) );
System.out.println(s1+" equals "+s2+" "+s1.equals(s2));
``` 
 //De este método hablaremos más adelante a detalle

* char **charAt**(int pos). Devuelve el carácter que ocupa la posición indicada dentro de la cadena.

El siguiente programa muestra el número de veces que aparece un carácter dentro de una cadena.
```java
  String s="Texto de prueba";
        char c='e';
        int count=0;
        
        for(int i=0; i<s.length();i++){
            if(s.charAt(i)==c){
                count++;
            }
        }
        System.out.println("La letra "+c+" aparece "+count+ " veces");
``` 

![](http://snag.gy/bWRra.jpg)

* String **substring**(int inicio, int final). Devuelve un trozo de la cadena sobre la que se aplicará. La subcadena devuelta está formada por los caracteres que van desde la posición indicada en _inicio_, hasta la posición _final._

Ejemplo
```java
 String s="Texto de prueba";
 System.out.println(s.substring(9,15));
```
![](http://snag.gy/bt1Rq.jpg)

* int **indexOf**(String cad). Devuelve la posición de la cadena indicada en el parámetro, dentro de la cadena principal. Si no aparece devuelve -1. Se suele utilizar bastante este método para comprobar si un determinado carácter se encuentra presente en una cadena.

Ejemplo. Se muestra la posición de dicho caracter (-) en la cadena 

![](http://snag.gy/UJgTd.jpg)

Usando el método contains.

```java
        String texto="Primero resuelves el problema, después escribes el código";
        String cadena="Primero";
        
        if(texto.contains(cadena)){
            System.out.println("Se encuentra la cadena");
        }
        else{
             System.out.println("No se encuentra la cadena");
        }
```

* String** replace** (char old, char new). Devuelve la cadena resultante de sustituir todas las apariciones del primer caracter, por el segundo caracter.
```java
        String numero="4,56";
        String nuevoNum=numero.replace(',', '.');
        System.out.println(nuevoNum);
```

* String toUpperCase(). Devuelve la cadena en formato mayúsculas.
```java
String frase="Conoce los beneficios de Java 8";
        String fraseM = frase.toUpperCase();
```
* String toLowerCase(). Devuelve la cadena en formato minúsculas.
```java
 String frase="¿QUE ES LO NUEVO DE JAVA 8?";
        String fraseM = frase.toLowerCase();
```
* String [] **split**(String regex). Devuelve el array de Strings resultante de descomponer la cadena de texto en subcadenas, utilizando como separador de elemento el caracter especificado en el parametro regex.

Ejemplo
```java
String dias="Lunes, Martes, Miercoles, Jueves, Viernes, Sabado, Domingo";
String [] cads=dias.split(",");

 for (String diasSemana:cads){
            System.out.println(diasSemana);
        }
```


### La clase StringBuilder

Declarando una instancia
![](http://snag.gy/gig46.jpg)

Un objeto de StringBuilder representa una cadena de texto modificable (mutable). Provee métodos a través de los cuales podemos insertar nuevos caracteres, eliminar algunos o todos y cambiar los caracteres contenidos en las diferentes posiciones del String.

El siguiente programa utiliza un StringBuffer para concatenar n caracteres sobre un string utilizando el método **append**. Al final muestra la cadena resultante y el tiempo que insumió todo el proceso. 
```java
  //Obtengo el milisegundo actual
        long hi=System.currentTimeMillis();
        
        //Instancio un StringBuilder
        StringBuilder sb= new StringBuilder();
        
        //Concatenar ncaracteres
        int n=10000;
        
        char c;
        for(int i=0; i<n; i++){
            //obtengo caracteres entre 'A' y 'Z'
            c=(char) ('A'+i%('Z'-'A'+1));
            //concaneno el caracter en el StringBuilder
            sb.append(c);
        }
        //obtengo el milisegundo actual
        long hf=System.currentTimeMillis();
        
        //muestro la cadena resultante
        System.out.println(sb.toString());
        
        //muestro la cantidad de milisegundos insumidos
        System.out.println((hf-hi)+" milisegundos");
```

![](http://snag.gy/byUcm.jpg)

En el siguiente ejemplo se utiliza el operador **"+"**  para concatenar la cadena en la variable String sb.
```java
long hi=System.currentTimeMillis();
        
        String sb="";
        
        int n=10000;
        
        char c;
        for(int i=0; i<n; i++){
            c=(char) ('A'+i%('A'-'Y'+1));
            //Concateno usando el operador +
            sb=sb+c;
        }
        long hf=System.currentTimeMillis();
        
        System.out.println(sb);
        
        System.out.println((hf-hi)+" milisegundos");
```

![](http://snag.gy/H4POa.jpg)

La clase **StringBuffer** y **StringBuilder** disponen de los mismos métodos y por lo tanto tienen la misma utilidad.

La principal diferencia entre ambas está en el hecho de que los métodos de StringBuffer son de tipo Synchronized para poder ser utilizados en aplicaciones multihilo, los de StringBuilder no lo son, mejorando el rendimiento en aplicaciones en un único hilo.


