### Clase LocalDate

* LocalDate es una clase que pertenece al paquete java.time.
* El método devuelve la fecha actual.
* Este ejemplo utiliza el formato predeterminado para la zona horaria por defecto.

``` java
LocalDate myDate =  LocalDate.now();
System.out.println("Today's date: "+ myDate);
```
Se debe de agregar la siguiente importación:

java.time.LocalDate;

La API de Java tiene un paquete java.time que ofrece muchas opciones para trabajar con fechas y horas. Algunas clases notables son:

* java.time.LocalDate es un objeto inmutable de fecha y hora que representa una fecha, a menudo visto como año-mes-día.
* java.time.LocalDateTime es un objeto inmutable de fecha y hora que representa una fecha-hora, a menudo visto como año-mes-día-hora-minutos-segundos.
* java.time.LocalTime es un objeto inmutable de fecha y hora que representa un tiempo, a menudo visto como horas-minutos-segundos. El tiempo se representa a nanosegundos precisión.
* java.time.format.DateTimeFormatter proporciona métodos estáticos y no estáticos a fechas utilizando un estilo específico de formato. 

**LocalDate**

* toString() - ISO 8601 format(YYYY-MM-DD).
* No incluye Time
* Se representa como year-month-day

**LocalTime**

* toString - (HH:mm:ss:SSSS)
* No inclute Date 
* Se representa como hora:minuto:segundo:nanosegundo