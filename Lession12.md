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

**Duplicación de código**

![](http://snag.gy/s9bYO.jpg)

Se decidió añadir un tercer elemento, un par de calcetines, un pantalón y una camisa, así se puede encontrar una mayor duplicidad del código.

**¿Cómo quedaría el diagrama de clases reduciendo código? **

Respuesta: Implementando la Herencia. Nuestro diagrama quedaría de la siguiente forma: 

![](http://snag.gy/HY275.jpg)

Por ejemplo la clase Trousers (Pantalones), puede mandar llamar al método display(), que se encuentra en la clase Clothes (ropa), ya que se esta heredando.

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

| Modificador | Misma Clase | Mismo Paquete | Subclase | Universo |
|---|---|---|---|---|---|---|---|
|private  | si | | | |
|default| si  | | | |      
|protected| si  | si | | |      
|public| si | si | si | si |