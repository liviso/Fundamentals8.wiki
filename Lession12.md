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

* En Java no está permitida la herencia múltiple, es decir, usa subclase no puede heredar más de una clase.
* Si es posible un herencia multinivel, es decir, A puede ser heredada por B y C puede heredar de B
* Una clase puede ser heredada por varias clases.

![](http://snag.gy/Bp1sO.jpg)

### Relación "Es Un"

La herencia entre dos clases establece una relación entre las mismas de tipo "Es un", lo que significa que un objeto de una subclase también "es un" objeto de la superclase.

Por ejemplo Vehículo es la superclase de Coche, por lo que un Coche "es un" Vehículo. De la misma forma, Animal es la superclase de Mamífero y está a su vez es superclase de León, esto nos lleva a que un León "es un" mamífero y "es un" animal.

Ejemplo

Tenemos una representación de una tabla con la clase Shirt y Troursers, se encuentran totalmente encapsuladas para que solo puedan ser accedidas por medio de los métodos get y set, observamos que ambas clases ocupan muchos de los mismos métodos, esto puede dar lugar a la duplicación de código, por lo que el mantenimiento y la expansión de código, es muy propenso a errores.

![](http://snag.gy/8gCvK.jpg)

### Relación "Tiene un"

Indica que una clase A tiene una variable de instancia que contiene una referencia a B.

**Duplicación de código**

![](http://snag.gy/s9bYO.jpg)

Se decidió añadir un tercer elemento, un par de calcetines, un pantalón y una camisa, así se puede encontrar una mayor duplicidad del código.

**¿Cómo quedaría el diagrama de clases reduciendo código? **

Respuesta: Implementando la Herencia. Nuestro diagrama quedaría de la siguiente forma: 

![](http://snag.gy/HY275.jpg)

Por ejemplo la clase Trousers (Pantalones), puede mandar llamar al método display(), que se encuentra en la clase Clothing (ropa), ya que se esta heredando.

Ahora vamos a crear nuestra clase base, es decir la superclase.

``` java 
package lession12.herencia;

public class Clothing {
    private int itemID;
    private String desc;
    private char colorCode;
    private double price;

    public Clothing() {
    }

    public Clothing(int itemID, String desc, char colorCode, double price) {
        this.itemID = itemID;
        this.desc = desc;
        this.colorCode = colorCode;
        this.price = price;
    }

    public void display(){
        System.out.println("Item description: "+getDesc());
        System.out.println("\tID: "+getItemID());
        System.out.println("Precio: "+getPrice());
        System.out.println("\tPrice: "+getPrice());
    }

    public int getItemID() {
        return itemID;
    }

    public void setItemID(int itemID) {
        this.itemID = itemID;
    }

    public String getDesc() {
        return desc;
    }

    public void setDesc(String desc) {
        this.desc = desc;
    }

    public char getColorCode() {
        return colorCode;
    }

    public void setColorCode(char colorCode) {
        this.colorCode = colorCode;
    }

    public double getPrice() {
        return price;
    }

    public void setPrice(double price) {
        this.price = price;
    }
}
```

Ahora vamos a crear la clase Shirt, ya esta extiende de Clothing.

``` java
package lession12.herencia;

public class Shirt extends Clothing{
    private char fit;

    public Shirt() {
        
    }
    public Shirt(int itemID, String desc, char colorCode, double price, char fit) {
        super(itemID, desc, colorCode, price);
        
        this.fit=fit;
    }
    
    public char getFit(){
        return fit;
    }
    
    public void setFit(char fit){
        this.fit=fit;
    }
}
```

Con la palabra clave **extends**, permite a la clase Camisa a heredar todos los miembros de la clase de Ropa.

* **Super**: Refiere a la superclase, es decir a la clase (Clothing) - Ropa, se utiliza para invocar al constructor de la superclase.

Mediante el uso de esta técnica, el constructor de la superclase puede ser invocado para establecer todos los atributos comunes de el objeto que se construyen.

Si en vez de llamar al constructor con parámetros quisiéramos invocar al constructor de la superlase sin parametros, lo invocamos de la siguiente forma:

super();

También podemos acceder a los atributos de la superclase con super

``` java
System.out.println("Abributo desde super: "+super.getColorCode());
```

_**Cualquier llamada a super() siempre debe ir en la primer linea de cualquier constructor de la superclase.**_

* **This**: Se refiere a la instancia del objeto actual. El único atributo adicional que tiene la camisa es el atributo _fit_, y ​​se establece después de la invocación del constructor de la superclase. Aunque la palabra clave this no es realmente necesario aquí (no hay ningún campo en forma en la superclase), es una buena práctica de programación, ya que hace el código más legible.

Si se desea invocar a otro de los constructores de su misma clase, se debe utilizar la palabra reservada this en vez de super, siendo el constructor invocado el qué concluirá la llamada al constructor de la superclase. 

Ejemplo:

``` java
public Clothing(int itemID, String desc, char colorCode, double price) {
this();
this.itemID = itemID;
this.desc = desc;
this.colorCode = colorCode;
this.price = price;      
}
```

**Llamando a los constructores**

![](http://snag.gy/47mw2.jpg)

Llamando al constructor con this()

![](http://snag.gy/2kAOK.jpg)

### Sobrescritura de Métodos

Una subclase implementa a ciertos métodos que ya fueros definidos en la implementación de la superclase. 

**Modificadores de Acceso**

![](http://snag.gy/bMtLF.jpg)

Cada vez que una clase hereda un método de su superclase, existe la posibilidad de sobrescribir el método (a menos que este haya sido declarado con el modificador de no acceso final). El beneficio de la sobrescritura es la habilidad de definir comportamiento particular para una clase especifica.

Características

* La lista de argumentos debe ser exactamente igual que el método a sobrescribir.
* El valor de retorno debe ser del mismo tipo, o subtipo.
* El modificador de acceso no puede ser más restrictivo que el del método a sobrescribir.
* El modificador de acceso puede ser menos restrictivo que el método a sobrescribir.
* No es posible sobrescribir un método que haya sido declarado como static.
* Si un método no puede ser heredado, no puede ser sobrescrito.

**¿Qué pasa en tiempo de ejecución?**

![](http://snag.gy/m02bR.jpg)

Si el método display se encuentra sobrescrito en la clase Shirt lo ejecuta, pero si solo existe en la super clase Clothing, ejecutara el método de esta clase.

### Sobrecarga

La sobrecarga de métodos permite utilizar el mismo nombre de un método, el cual toma una cantidad y/o tipo de parámetros diferentes.

Las reglas para la sobrecarga son:

* Debe de modificarse la lista de parámetros.
* Puede modificar el tipo de valor de retorno.
* Puede cambiar el modificador de acceso.
* Pueden ser sobrecargados en la misma clase, o en una subclase.

Básicamente un método sobrecargado no es más que un método completamente diferente, pero que utiliza un nombre que ya existe. 

Para invocar un método sobrecargado, es necesario especificar los parámetros del tipo esperado según el método que queramos invocar. 

Ejemplo

Creamos la clase Animal 

``` java
public class Animal {

    public void eat() {
        System.out.println("El animal come");
    }
}
```

Creamos la clase Horse, para hacer uso de herencia "Horse es un Animal".

``` java
public class Horse extends Animal {
   
    @Override
    public void eat() {
        System.out.println("El caballo come");
    }

  
   public void eat(String comida) {
      System.out.println("El caballo come " + comida);
      
    }
   
   public void eat(int cantidad, String comida){
       System.out.println("El caballo come " + cantidad+" kg de "+comida);
   }
}
```

Para usar herencia siempre hay que hacer la relación "es un" (is-a). Veamos algunos ejemplos:

![](http://snag.gy/ivQul.jpg)

### Polimorfismo

El polimorfismo nos permite tratar una subclase como si fuera una clase del tipo de su superclase. La contrapartida de esto es que solo se podrán llamar a los atributos que se encuentren disponibles para el tipo de clase declarada.

![](http://snag.gy/BPoLR.jpg)

Una característica muy importante de Java es la capacidad de utilizar no sólo la propia clase pero si cualquier superclase de la clase como su tipo de referencia. En el ejemplo mostrado en la diapositiva, puede referirse tanto a un objeto Shirt y Trouser un objeto con una referencia de Clothing.

**Aplicando Polimorfismo**

![](http://snag.gy/KEQtN.jpg)

El método puede ser implementado con distintos tipos de objeto, Shirt, Trourers o Socks.

**Métodos de acceso, utilizando una referencia de una superclase**

![](http://snag.gy/OxWgj.jpg)

El uso de un tipo de referencia de Cloting, no permite al acceso al método getFit o getGender

**Casteando el tipo de Referencia**

![](http://snag.gy/DWs6X.jpg)

Teniendo en cuenta que una superclase no puede tener acceso a todos los métodos del objeto que hace referencia, _¿cómo se puede acceder a esos métodos?_ La respuesta es que puede hacerlo mediante la sustitución de la referencia superclase con:

* Una referencia que es el mismo tipo que el objeto. El código de este ejemplo muestra una referencia Clothing siendo arrojado a una referencia Trousers para acceder al método GetFIT, que no es accesible a través de la referencia de la ropa, por eso se dice que se realiza un casting.

### Método instanceof 

Cuando utilizamos herencia, a veces en necesario saber si un objeto pertenece a una clase en concreto. Para realizar esto utilizaremos el operador instanceof, este devuelve un boolean, siendo true en caso de que pertenezca a dicha clase, falso en caso contrario.

Sintaxis

``` java
objeto instanceof clase
```

Ejemplo

``` java
class TestHorse {

    public static void main(String[] args) {
        Horse h = new Horse();

        Animal horse = new Horse();
        if (horse instanceof Animal) {
            System.out.println("horse pertenece a la clase Animal");
        } else {
            System.out.println("horse no pertenece a la clase Animal");
        }
    }
}
```

Posible error de casting "ClassCastException"

![](http://snag.gy/P1Sl3.jpg)

El operador instanceof es usado, para evitar este tipo de errores.

![](http://snag.gy/bnaeW.jpg)

En este código se verifica si c1, pertenece a la clase Trousers, y evitando así que se lance una exception 