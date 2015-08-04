### Programación Orientada a Objetos (POO)

La programación orientada a objetos se puede definir como una técnica o estilo de programación que utiliza objetos como bloques esenciales de construcción. Los elementos básicos de la POO son: objetos, métodos y clases.

En la POO objetos son los elementos principales de construcción, pero simplemente comprenderlos o usarlos dentro de un programa, no significa que se esté programando en un modo orientado a objetos. Los objetivos de esta modalidad de programación son el mejoramiento de la productividad del programador por medio del manejo de la complejidad del software a través del uso de clases y sus objetos asociados.

Los objetos tienen propiedades como, tamaño, nombre, forma, color, y también tienen comportamientos.

**Abstracción**

La abstracción permite no preocuparse de los detalles accesorios, y generalizar y centrarse en los aspectos que permiten tener una visión global del problema.

![](http://snag.gy/KzHKK.jpg)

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
