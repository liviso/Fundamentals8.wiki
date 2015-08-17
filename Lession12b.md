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
* Si es una clase concreta, debe implementar todos los métodos abstractos.

Ejemplo

![](http://snag.gy/mHssm.jpg)

Extendiendo de una clase Abstracta

![](http://snag.gy/rw1Pa.jpg)

Ejemplo

Creamos la clase abstracta Figura, la cual tendrá un método abstracto, que permitirá calcular el área para las figuras creadas.

``` java
public abstract class Figura {
    private String color;

    public Figura() {
        
    }
    public abstract double area();

    public Figura(String color) {
        this.color = color;
    }

    public String getColor() {
        return color;
    }

    public void setColor(String color) {
        this.color = color;
    }  
}
```

Creamos la clase Circulo, la cual tendrá que extender de Figura e implementar el método abstracto para calcular el área. 

``` java
public class Circulo extends Figura{
    private int radio;

    public Circulo() {
    }

    public Circulo(int radio, String color) {
        super(color);
        this.radio = radio;
    }
    

    public Circulo(int radio) {
        this.radio = radio;
    }

    public int getRadio() {
        return radio;
    }

    public void setRadio(int radio) {
        this.radio = radio;
    }

    @Override
    public double area() {
     return Math.PI*radio*radio;
    }   
}
```

Creamos la clase Triangulo, la cual va a extender de la clase Figura, e implementara el método abstracto para calcular el área.

``` java
public class Triangulo extends Figura{
    private int base;
    private int altura;

    public Triangulo() {
    }

    public Triangulo(int base, int altura, String color) {
        super(color);
        this.base = base;
        this.altura = altura;
    }
    
    public int getBase() {
        return base;
    }

    public void setBase(int base) {
        this.base = base;
    }

    public int getAltura() {
        return altura;
    }

    public void setAltura(int altura) {
        this.altura = altura;
    }

    @Override
    public double area() {
        return base*altura/2;
    }
}
```

Creamos una clase principal con el nombre "Gestionar Figuras", para por hacer uso de las clases creadas. Se crea un objeto de cada figura para robar que funcione correctamente la estructura.

``` java
public class GestionarFiguras {

    public static void mostrar(Figura f) {
        System.out.println("El color de la figura es: " + f.getColor());
        System.out.println("El area de la Figura es: " + f.area());
    }

    public static void main(String[] args) {
        mostrar(new Triangulo(5, 7, "Verde"));

        mostrar(new Circulo(4, "azul"));

//        Triangulo t= new Triangulo(5,7,"Verde");
//        mostrar(t);

//        Figura fig= new Triangulo(5,7,"Verde");
//        mostrar(fig);

    }
}
```

La salida del programa es: 

``` java
El color de la figura es: Verde
El area de la Figura es: 17.0
El color de la figura es: azul
El area de la Figura es: 50.26548245743669
```