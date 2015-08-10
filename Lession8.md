### Métodos

Los métodos definen el comportamiento de los objetos de una clase, estos métodos pueden hacer uso de campos o atributos para almacenar información sobre el objeto.

Los métodos de una clase Java pueden recibir determinados datos (argumentos) en la llamada.
Un método de tipo void es un método sin retorno.

Ejemplo: 

![](http://snag.gy/aaguN.jpg)

**Convenciones de Métodos**

Los métodos siempre deben de comenzar con minúscula. En el caso de tener un nombre compuesto por más de una pablabra, entonces, cada inicial debe comenzar en mayúscula, salvo la primera. 

**¿Cómo llamar a un método desde otra clase?**

![](http://snag.gy/0kVyt.jpg)

**El Método Constructor**

El constructor de una clase es un método "especial" a través de la cual podremos crear los objetos de la clase. Todas las clases tienen (al menos) un constructor. Podemos definirlo (programarlo) explicitamente o bien aceptar el constructor por defecto que Java definirá por nosotros.

![](http://snag.gy/NFBav.jpg)

**Declaración de Constructores**

En Java, cada vez que un objeto es instanciado, esto se logra a través de un constructor, el cual fue invocado co un  new. 
 
* Toda clase tiene al menos un constructor. Si este no se especifica, existe un         constructor implícito. 
* Si se especifica explícitamente al menos un constructor, el constructor implícito deja de existir. 
* Un constructor se define como un método, con la salvedad de que jamás puede       devolver ningún parámetro. 
* El nombre del método debe de ser siempre igual al de la clase. 
* Puede existir más de un constructor. Esto se logra utilizando la sobrecarga de       métodos. 
* Al igual que no pueden existir dos métodos iguales, no pueden existir dos constructores iguales. 
* No pueden ser: static, final ni abstract. 
* Pueden contener en su definición como parámetro cualquier tipo primitivo, objeto, o  incluso var‐args. 

Veamos el siguiente Ejemplo: 

![](http://snag.gy/SE8x0.jpg)

**Argumentos y Parámetros**

Un Argumento es un valor que es pasado durante la llamada del método.

![](http://snag.gy/DkK77.jpg)

Un parámetro es una variable definida en la declaración del método.

![](http://snag.gy/u91pw.jpg) 

**Métodos que tienen un cierto número de parámetros**

![](http://snag.gy/7Q9CW.jpg)

**Métodos con tipo de retorno**

Los métodos pueden retornar valores de distintos tipos

![](http://snag.gy/aAuWK.jpg)

¿Cómo hacer que un método retorne un valor?

* Declarar que el método sera con un tipo de retorno, (omitir void).
* Usar la palabra reservada _return_ dentro del método.

Ejemplo:

![](http://snag.gy/86fg3.jpg)

El siguiente código producen resultados equivalentes (iguales).

![](http://snag.gy/7D8by.jpg)

**¿Cómo seria un código sin métodos?**

![](http://snag.gy/FGlhz.jpg)


[Ejercicio 8.1](./Ejercicio8)

### Métodos y campos Estáticos

**Usando variables estáticas**

El modificador _static_ es aplicado a un método o a una variable. 
Las variables estáticas no están asociadas a objetos concretos de la clase.

Ejemplo:

``` java
public class AreaCirculo {
    //Se declaran dos variables estáticas
    static double valPI=Math.PI;
    static double radio=5.3;
    
    public static void main (String []args){
        //Se obtiene el área a partir de valPI y radio
        double area=valPI*Math.pow(radio,2);
        
        System.out.println("Area del circulo: "+area);
    }
}
```

**Usando métodos estáticos**

![](http://snag.gy/ty30v.jpg)

¿Qué paso en el ejemplo anterior?

Manda error porque la variable _radio_ no esta declarada como _static_ y se esta usando dentro de un contexto estático, es decir dentro de un método declarado como _static_.

Para solucionar este problema se tiene que colocar _static_ a la variable radio.

En el método principal, se esta llamando al método calcularArea, sin crear una instancia de clase. ¿Porque? 

Los métodos estáticos no dependen de un objeto particular de la clase, se les puede invocar sin necesidad de crear objetos.

**Bloques estáticos**

Los bloques estáticos se ejecutan cuando una clase es cargada. 

Ejemplo: 
``` java
public class BloquesEstaticos {
    static {
        System.out.println("Static block");
    }

     public static void main(String[] args) {
         System.out.println("Hola Mundo");
    }
}
```
Salida:
``` java
Static block
Hola Mundo
```

Ventajas

1.-Puedes ejecutar asignaciones a constantes y variables que requieran la ejecución de algún calculo sin la necesidad de crear una instancia.
2.-Si el código que utilizas para inicializar una constante o variable estática causa excepciones, las puedes manejar en bloques try-catch sin la necesidad de usar métodos estáticos o de instancia.

**Bloques de inicialización**

Esta definido por un par de llaves ({}) colocado dentro de la clase, las instrucciones colocadas allí son ejecutadas inmediatamente después de la llamada a super() de nuestro constructor.

Ejemplo

``` java
public class BloqueInicializacion {
    double valPI=Math.PI;
    double radio=5.3;   
    
    {
        System.out.println("Curso Practico");
    }
    
    public void calculoArea(){
        double area=valPI*Math.pow(radio,2);       
        System.out.println("Area del circulo: "+area);
    }
    
    public static void main(String[] args) {
        BloqueInicializacion bloque = new BloqueInicializacion();
        bloque.calculoArea();
    }
}
```

Salida

``` java
Curso Practico
Area del circulo: 88.24733763933729
```

Veamos el siguiente Ejemplo

``` java
class Bloques{
/**
	Los bloques estáticos son bloques que se ejecutan al momento en que se carga 
	una clase dentro de la máquina virtual de java
	**/
	
	static{
		System.out.println("Hola Mundo");
	}

	static{
		System.out.println("Adios Mundo");
	}
/**
	Los blóques anónimos son bloques de código que se ejecutan en el momento
	en el que se crea un objeto de la clase, no importa que constructor se ejecute 
	los bloques anónimos se ejecutarán después de la llamada a super
**/
	
	{
		System.out.println("Soy un bloque anonimo  !");
	}
	{
		System.out.println("Yo también  !");
	}

	public static void main(String args[]){
			new Bloques();
	}
}
```

Salida

``` java
Hola Mundo
Adios Mundo
Soy un bloque anonimo!
Yo también !
```

**Métodos y variables estáticas en el API de Java**

Las importaciones estáticas es una caracteristica incluida en java a partir de la versión 5.
consistente en la posibilidad de importar todos los miembros estáticos de una clase, de modo que pueda hacerse referencia a los mismos sin necesidad de utilizar el nombre de la clase delante del método o atributo.

Puede resultar bastante util cuando se utilizan los métodos de la clase Math, ya que todos ellos son estáticos.

``` java
import static java.lang.Math.pow;
import static java.lang.System.out;

public class Promocion {
    public static void main(String[] args) {
      
        out.println("Importación estática de la clase System");
        
        out.println(pow(2,3));
    }
}
```

### Paso por valor . 

Significa que cuando un argumento se pasa a un método, esté método recibe una copia del valor original. 

### Paso por referencia.

Significa que cuando argumento se pasa a un método, esté método recibe una dirección de memoria del valor original, no la copia del valor. 

Ejemplo

``` java
class Perro{
	String nombre;
	int edad;
}

/**
	En el paso por valor se realiza una copia del valor y se envía, por esto si se 
	modifica ese valor al método que lo mando no le afecta en nada.
	
	En el paso por referencia se manda el mismo objeto y si se alguna hace modificación
	el objeto original también es modificado.
	
	Las variables se pasan por valor y los objetos por referencia.
**/

class PasoPorValorYReferencia{
	
	void modificarValor(Perro y){
		y.nombre="Turco !";
	}
	
	void metodo(){
		Perro p=new Perro();
		p.nombre="Foster";
		p.edad=10;
		modificarValor(p);
		System.out.println(p.nombre);
	}
	
	public static void main(String args[]){
		new PasoPorValorYReferencia().metodo();
	}
}
```
