### Encapsulación

Algunos  de  los  beneficios  aportados  por  el  paradigma  de  orientación  a  objetos  (OO)  son: flexibilidad  y  mantenimiento. Para lograr esto, es necesario escribir las clases de una manera en particular. 
 
Mantener los atributos de los objetos como privados y proporcionar acceso a los mismos a través de métodos públicos (métodos de acceso). Proporcionando la protección de datos "sensibles". Facilidad y flexibilidad en el mantenimiento de las aplicaciones.

La clave para lograr esto es encapsular la lógica y el estado de la clase para que no pueda ser accedido de forma directa, y dejar de manera publica un set de métodos para poder interactuar con la clase.

**Convención de los Java Beans**

**Getters **
* Si la propiedad no es de tipo boolean el prefijo debe ser get 
* Si la propiedad es de tipo boolean el prefijo debe ser is  
* Deben  de  ser public,  no  recibir ningún  argumento,  y  devolver un  valor del  mismo  tipo  que  el  setter para la  propiedad. 

**Setters **
* El prefijo debe ser set 
* Deben de ser public, recibir un parámetro del mismo tipo que la propiedad, y devolver void 

Ejemplo

``` java
public class Employee {
    
    private String nombre;
    private double salario;
    private String rfc;

    public Employee() {
    }
 
    public Employee(String nombre, double salario, String rfc){
        this.nombre=nombre;
        this.salario=salario;
        this.rfc=rfc;  
    }
    
    public void calculaSalarioNeto(){
        salario=salario-(salario*.10);
    }
    
    public void calculaSalarioNeto(double salario){
        this.salario=salario-(salario*.10);
    }
    
    public String getNombre(){
        return nombre;
    }
    
    public void setNombre(String nombre){
        this.nombre=nombre;
    }
    
    public double getSalario(){
        return salario;
    }
    
    public void setSalario(double salario){
        this.salario=salario;
    }
    
    public String getRfc(){
        return rfc;
    }
    
    public void setRfc(String rfc){
        this.rfc=rfc;
    }   
}
```

Clase Principal

``` java
public class UsaEmployee {
    public static void main(String[] args) {
              
        Employee ramon= new Employee("Ramon Morales", 40_000, "RAMO941110MMCSNL04");
        
        System.out.println("Nombre empleado :: "+ramon.getNombre());
        System.out.println("Su salario es :: "+ramon.getSalario());
        
        ramon.calculaSalarioNeto();
        System.out.println("Su nuevo salario es :: "+ramon.getSalario());
       
        Employee rosa= new Employee();
        rosa.setNombre("Rosa");
        rosa.setSalario(1200);
        rosa.setRfc("ROSA941110MMCSNL04");
       
        System.out.println("Nombre empleado: "+rosa.getNombre());
        System.out.println("Su salario es: "+rosa.getSalario());
        rosa.calculaSalarioNeto(rosa.getSalario());
        System.out.println("Su nuevo salario es: "+rosa.getSalario());
       
    }  
}
```
### Herencia

Podemos definir a la herencia como la capacidad de crear clases que adquieran de manera automática los miembro (atributos y métodos) de otras clases que ya existen, pudiendo al mismo tiempo añadir atributos y métodos propios.

Entre las principales ventajas de la herencia, se encuentra;

* **Reutilización de código**: En aquellos casos donde se necesite crear una clase que, deba incluir los métodos definidos en otra, la herencia evita tener que reescribir todos esos métodos en la nueva clase.

* **Mantenimiento de las aplicaciones existentes**: Podemos crear una clase que herede a la primera, adquiriendo toda su funcionalidad y añadiendo la suya propia. 

En POO, a la clase que va a ser heredada se le llama **superclase** o **clase base**, mientras que a la que hereda se le conoce como subclase o clase derivada.