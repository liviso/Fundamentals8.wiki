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

Si usáramos el operador ==, aunque las dos cadenas tengan el mismo nombre, la salida sera diferente, porque el operador ==, compara la referencia en memoria, y se están declarando dos variables con distinta referencia en memoria, daría el mismo resultado solo si se realiza lo siguiente:  (s1=s2), de esta manera solo queda una referencia en memoria, y la otra es capturada por el Garbage Collector.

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