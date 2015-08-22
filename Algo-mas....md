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

El siguiente programa obtiene 5 números aleatorios

``` java
for(int i = 1; i<=5; i++)
     System.out.println(Math.random());
```

Salida

``` java
0.6586423340678433
0.35474701449674206
0.9552201267900652
0.8309552833908893
0.05210677512170114
```

Para obtener un número entero entre 1 y un límite N, hay que multiplicar el número aleatorio obtenido por N, sumarle 1 y convertirlo a entero.

(int)(Math.random()*N + 1);

Por ejemplo, para obtener 5 números aleatorios enteros entre 1 y 6
``` java
for(int i = 1; i<=5; i++){
     System.out.println((int)(Math.random()*6 + 1));
}
```

Salida

``` java
6
4
5
6
3
```

Para obtener un número entero entre dos valores DESDE , HASTA, ambos incluidos, debemos usar la fórmula:
 (int)(Math.random()*(HASTA-DESDE+1)+DESDE);

Por ejemplo, para generar 5 números enteros al azar entre 8 y 15
``` java
for(int i = 1; i<=5; i++){
     System.out.println((int)(Math.random()*(15-8+1)+8));
}
```

Salida

``` java
12
15
15
10
10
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

Algunos métodos de la clase Random.

* **nextInt**(). Devuelve un número entero positivo o negativo dentro del rango de enteros.
* **nextInt**(int n).Devuelve un número entero >=0 y menor que n.
* **nextDouble**().Devuelve un número positivo de tipo double mayor o igual que 0.0 y menor que 1.0

Para generar 5 enteros al azar:
``` java 
Random rnd = new Random();
for (int i = 1; i <= 5; i++) {
System.out.println(rnd.nextInt());
}
```

Salida

``` java
-1072588798
-1051963714
-607078746
1683680637
-1168607477
```

Para generar 5 enteros entre 0 y 6
``` java
for(int i = 1; i<=5; i++){
     System.out.println(rnd.nextInt(7));
}
```
### ¿Porque usar BigDecimal y no Double en cálculos financieros?

Qué resulta del siguiente ejemplo?
``` java 
double unCentavo = 0.01;
double suma=unCentavo+unCentavo+unCentavo+unCentavo+unCentavo+unCentavo;
System.out.println(suma);
```
Si contestaste: 0.06, estas equivocado.
Se imprime: 0.060000000000000005

Ahora, si utilizamos BigDecimal

``` java
BigDecimal unCentavo= new BigDecimal("0.1");
BigDecimal suma= unCentavo.add(unCentavo).add(unCentavo).add(unCentavo).add(unCentavo).add(unCentavo);
System.out.println(suma);
```

Resultado: 0.6

**Mutiplicando valores**

``` java
 BigDecimal valor1 = new BigDecimal(3);
 BigDecimal valor2 = new BigDecimal(5);
 BigDecimal resultado=valor2.multiply(valor1);
 System.out.println(resultado);
```
