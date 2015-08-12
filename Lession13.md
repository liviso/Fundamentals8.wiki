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

Creamos una clase java de nombre Coordenada

``` java
public class Coordenada{
    private double x;
    private double y;

    public Coordenada() {
    }

    public Coordenada(double x, double y) {
        this.x = x;
        this.y = y;
    }
    
    public void setX(double x){
        this.x=x;
    }
    
    public double getX(){
    return x;
    }
    
    public void setY(double y){
    this.y=y;
    }
    
    public double getY(){
    return y;
    }
    
  //  @Override
  //  public String toString(){
  //  return "valor de x: "+x+" valor de y: "+y;
  //  }
}
```

Creamos una clase Principal java DibujaCoordenada

``` java
public class DibujaCordenada {
    
    public static void main(String[] args) {
       Coordenada coordenada = new Coordenada(4,6);
        System.out.println(coordenada);
    }
    
}
```

Únicamente se creo un objeto de la clase Coordenada, con el constructor que recibe dos parámetros, y se imprime el resultado.

Si la ejecutamos nos imprime el objeto tal cual: con el nombre del paquete, el nombre de la clase, y un número especifico, pero realmente nosotros no queremos esto.

``` java
lession13.claseObject.Coordenada@15db9742
```

Ahora descomentamos las lineas de la clase Coordenada, las cuales contiene el método toString(), y volvemos a ejecutar la clase DibujaCoordenada.java

``` java
valor de x: 4.0 valor de y: 6.0
```

La anotación:

@Override

Es no es obligatoria escribirla antes del método, pero se recomienda ponerla, porque indica que estamos sobrescribiendo el método toString() heredado de Object.