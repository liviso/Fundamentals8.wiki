### Método equals()

Compara una cadena con otra, haciendo distinción entre mayúsculas y minúsculas, se debe de utilizar este método, en vez del operador ==, cuando se van a comparar el contenido de dos cadenas de texto.

Ejemplo

``` java
public class Employees {
          public String name1 = "Fred Smith";
	  public String name2 = "Fred Smith";
         
	  public void areNamesEqual() {             
	      if (name1.equals(name2)) {
	        System.out.println("Same name.");
  	    }
	      else {
  	      System.out.println("Different name.");
	      }
	    }
          
          public static void main(String[] args) {
        new Employees().areNamesEqual();
    }
}
```
Resultado

``` java
Same name.
```

### Método equalsIgnoreCase

Actúa igual que el anterior pero sin hacer distinción de mayúsculas y minúsculas.

Ejemplo

``` java
public class Employees {
          public String name1 = "Fred Smith";
	  public String name2 = "fred smith";
         
	  public void areNamesEqual() {             
	      if (name1.equalsIgnoreCase(name2)) {
	        System.out.println("Same name.");
  	    }
	      else {
  	      System.out.println("Different name.");
	      }
	    }
          
          public static void main(String[] args) {
        new Employees().areNamesEqual();
    }
}
```
Resultado

``` java
Same name.
```

### Operador ==
``` java
public class Employees {

	  public String name1 = "Fred Smith";
	  public String name2 = "Fred Smith";
    
	  public void areNamesEqual() {
	      if (name1 == name2) {
	        System.out.println("Same name.");
  	    }
	      else {
  	      System.out.println("Different name.");
	      }
	    }
  	}
```
Resultado

```java
Same name.
```

El operadar ==, compara las referencias en memoria. Name1, y name2 apuntan a la misma referencia "Fred Smith".

**Usando el operador new en la clase String**

````java
public class Employees {
	  public String name1 = new String("Fred Smith");
	  public String name2 = new String("Fred Smith");
    
	  public void areNamesEqual() {
	      if (name1 == name2) {
	        System.out.println("Same name.");
  	    }
	      else {
  	      System.out.println("Different name.");
	      }
	    }
  	}
```
Resultado 

``` java 
Different name.
```

Al utilizar el operador new, se crean dos referencias a memoria diferentes, aunque contengan el mismo valor.

**Operadores condicionales comunes**

![](http://snag.gy/gxVAV.jpg)

### **Operador Ternario**

![](http://snag.gy/6wfbu.jpg)

Ventaja: Se puede utilizar en una sola línea
``` java
int numberOfGoals = 1;
String s = (numberOfGoals==1 ? "goal" : "goals");      
System.out.println("I scored " +numberOfGoals +" "+s );
```
Ventaja: Coloca la operación directamente dentro de una expresión

``` java
int numberOfGoals = 1;       
System.out.println("I scored " +numberOfGoals +" "+(numberOfGoals==1 ? "goal" : "goals") );
```

Desventaja: Puede tener sólo dos resultados posibles
![](http://snag.gy/TAXiL.jpg)

Ejercicio

Usa el operador ternario, para resolver el siguiente ejercicio.

``` java
int x = 4, y = 9;
if ((y / x) < 3){
x += y;
}
else x *= y;
```

### Sentencia Switch

Una manera de simular el  uso de múltiples  else if es la sentencia  switch. 
Básicamente,  cuando  tengan  que  verificar  una  variable  por  algunos  val ores  en  concreto,  lo  mejor  es  utilizar  switch

Sintaxis

![](http://snag.gy/PUZpc.jpg)

* Solo se puede comparar contra un valor, no contra un rango (>,<, >=, <=, no están permitidos).
* La sentencia break es opcional, pero si no se especifica, se seguirán ejecutando las lineas inferiores hasta toparse con otro break o terminar la sentencia switch.
* No puede haber dos case que comparen el mismo valor.

* Se pueden combinar varios case sucesivamente ( ejemplo: case 3: case 4: ) puede calificar con cualquiera de los valores, y solo es necesario que califique para 1.
* La sentencia default se ejecuta si no calificó ningún case . Esta no necesita estar al final.
* Por más que se ejecute default, si no se especifica un break, y hay más sentencias debajo de esta, se ejecutarán como un case normal. 

A partir de Java 7 podemos usar un switch para seleccionar entre diferentes posibles cadenas de caracteres.

Ejemplo

``` java 
 int month = 11;

        boolean isLeapYear = true;

        switch (month) {
            case 1:
            case 3:
            case 5:
            case 7:
            case 8:
            case 10:
            case 12:
                System.out.println("31 days in the month.");
                break;
            case 2:
                if (!isLeapYear) {
                    System.out.println("28 days in the month.");
                } else {
                    System.out.println("29 days in the month.");
                }
                break;
            case 4:
            case 6:
            case 9:
            case 11:
                System.out.println("30 days in the month.");
                break;
            default:
                System.out.println("Invalid month.");
        }
```