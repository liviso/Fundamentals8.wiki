### Arreglos de dos dimensiones

Se pueden crear matrices de datos usando arrrays multidimensionales (arreglos de arreglos, de arreglos, etc). Una arreglo de dos dimensiones (un arreglo de arreglos), es similar a una hoja de calculo con varias columnas, cada columna representa una lista de elementos, y varias filas. 

Por ejemplo, en la siguiente imagen, la semana 1 seria el indice 0 y la semana 4 seria el indice 3, a lo largo de esa dimensión, mientras que domingo sea el indice 0, el sábado sería el indice 6. 

![](http://snag.gy/ihqGr.jpg)

¿Cómo se declara un arreglo de dos dimensiones?

```java
Sintaxis

type [][] array_identifier;

Ejemplo

int [][] yearlySales;
```

Instancear un arreglo de dos dimensiones

``` java
Sintaxis
array_identifier = new type [number_of_arrays] [length];

Ejemplo
yearlySales = new int[5][4];
//Donde la variable yearlySales ya fue declarada
```

![](http://snag.gy/Zczru.jpg)

¿Como agregar datos, al arreglo ya declarado?

``` java
int[][] yearlySales = new int[5][4];
yearlySales[0][0] = 1000;
yearlySales[0][1] = 1500;
yearlySales[0][2] = 1800;
yearlySales[1][0] = 1000;
yearlySales[3][3] = 2000;
```

Dando como resultado la siguiente imagen:

![](http://snag.gy/CkejQ.jpg)

Veamos un ejemplo utilizando un arreglo de una sola dimensión.

Programa que calcula la suma de todos los números almacenados en un array de enteros, mostrando además el número mayor y el número menor. 

``` java

```

### Ejemplo. Multiplicación de Matrices

![](http://snag.gy/Iqy5E.jpg)

Utilizando arreglos con declaración explicita.

``` java
public class MultiplicacionMatrices {
    public static void main(String[] args) {
        
        double a [][]= new double [3][3];
        double b [][]= new double [3][3];
        double c [][]= new double [3][3];
        
        System.out.println("Ingresa la matriz A\n");
        
        for(int i=0; i<a.length; i++){
            for(int j=0; j<b.length;j++){
                a[i][j]=Entrada.real();
            }             
        }
        
       System.out.println("Ingresa la matriz B\n");
       
        for(int i=0; i<a.length; i++){
            for(int j=0; j<b.length;j++){
                b[i][j]=Entrada.real();
            }             
        }
 System.out.println("\nMatriz C\n");
       
       if(a.length==b.length){
           for(int i=0; i<a.length; i++) {
            for(int j=0; j<b.length; j++){
                for(int n=0; n<c.length; n++){
                     c[i][j]+=a[i][n]*b[n][j];                
                }
                System.out.println(c[i][j]+" ");              
            }
            System.out.println("");
        }
       } 
    }
}
```

Si utilizamos arreglos con declaración Implicita.

``` java
public class MultiplicacionMatrices {
    public static void main(String[] args) {

        double a [][] = {{2,0,1},{3,0,0},{5,1,1}};
        double b [][] = {{1,0,1},{1,2,1},{1,1,0}};
        double c [][] = {{0,0,0},{0,0,0},{0,0,0}};
       
       if(a.length==b.length){
           for(int i=0; i<a.length; i++) {
            for(int j=0; j<b.length; j++){
                for(int n=0; n<c.length; n++){
                     c[i][j]+=a[i][n]*b[n][j];                
                }
                System.out.println(c[i][j]+" ");              
            }
            System.out.println("");
        }
       } 
    }
}
```