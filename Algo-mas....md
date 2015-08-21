### La clase Math

Esta clase proporciona métodos para la realización de las operaciones matemáticas más habituales en tu programa. Todos los métodos de la clase Math son estáticos, por lo que no necesitamos crear ninguna instancia de la clase para su utilización.

**Constantes Publicas**
* static double E. Contiene el valor doble más cercano al número e.
* static double PI. Contiene el valor doble más cercano al número pi.

**Métodos**

* numero **max**(numero1, numero2). Devuelve el mayor de dos números. Existen varias versiones de este método.

``` java
public class Temperatura {
    public static void main(String[] args) {
        int [] temp={25,38,12,30};
        int maxima=temp[0];
        
        for(int tp:temp){
            maxima=Math.max(maxima, tp);
        }
        System.out.println("Temperatura maxima: "+ maxima);
    }
}
```

* numero **min**(numero 1, numero 2). Deuelve e menor de dos números. Existen también cuatro versiones distintas.
* double **ceil**(double n). Devuelve el entero mayor más cercano al número indicado en el parámetro.

``` java
double d= Math.ceil(4.3); // almacena el valor 5.0
```

* double **floor**(double n). Devuelve el entero menor más cercano al número indicado en el parámetro.
``` java
double d= Math.floor(4.3); // almacena el valor 4.0
```

* double **round**(double n). Duvuelve el entero más cercano al número indicado en el parámetro.
``` java
double d= Math.round(4.3); // almacena el valor 4
```

* double **pow** (double n1, double n2). Devuelve el resultado de elevar n1 a n2.

* double **random**(). Devuelve un número aleatorio mayor o igual que 0.0 y menor que 1.0.

El siguiente programa obtiene 3 números aleatorios

``` java

```

El siguiente programa utiliza esté método para generar 10 números aleatorios entre 1 y 50 y después almacenarlos en un array.

``` java
public class Random {
    public static void main(String[] args) {
        int [] m= new int [10];
        for(int i=0; i<m.length;i++){
            m[i]=(int)(Math.random()*50+1);
            System.out.println(m[i]);
        }
    }
}
```
Resultado

``` java
3
33
46
6
17
23
43
36
11
36
```
### BigDecimal