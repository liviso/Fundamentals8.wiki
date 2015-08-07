### Configurar Las variables de Entorno

1. Tener instalado JDK8 
2. Ir a Equipo -> dar clic derecho -> propiedades
 ![]( http://snag.gy/Y9pIa.jpg)

3. Seleccionar Configuracion Avanzada del sistema
![](http://snag.gy/VOwbV.jpg)

4. Seleccionar Variables de Entorno 
![](http://snag.gy/jQmUy.jpg)

5. Crear una nueva variable del sistema, con el nombre "JAVA_HOME", y coocar la ruta correspondiente donde se instalo el jdk 8.
![](http://snag.gy/9gYuB.jpg)

6. Buscar la variable del sistema con el nombre de "PATH", y añadir la variable creada anteriormente, indicando la ruta del jdk 8 hasta la carpeta (bin). (Es muy importante colocar un punto y coma separando instrucciones  -> ;)
![](http://snag.gy/3FHFJ.jpg)

7. Pulsar la tecla Windows+R y escribir regedit.
![](http://snag.gy/anVyt.jpg)

8. Desplegar la carpeta con el nombre "HEY_LOCAL_MACHINE" -> "SOFTWARE" -> "JAVASOFT" -> "JAVA RUNTIME ENVIRONMENT", seleccionar este directorio y editar el archivo de nombre "Current Version" y colocar 1.8.
![](http://snag.gy/wXim6.jpg)

9. Abrir una terminal como administrador y escribir "java -version"
![](http://snag.gy/Yi6xS.jpg)

### Configurar la variable de entorno CLASSPATH

1.- Crear una nueva variable del sistema, con el nombre CLASSPATH. 

![](http://snag.gy/6X4mv.jpg)

Pulsa el botón "Aceptar".

Veamos una funcionalidad de configurar la variable CLASSPATH.

![](http://snag.gy/j1QAt.jpg)

### Mi primer Programa
1. Crear una Carpeta con el nombre "Lession 2", y crear un archivo java con el nombre "HelloWorld"
2. Crear la siguiente Estructura
![](http://snag.gy/3Tg64.jpg)

3. Abrir la linea de comandos y compilar la clase "HelloWorld"
![](http://snag.gy/yrqgv.jpg)