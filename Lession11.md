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

**Formato de Fechas**

El siguiente ejemplo muestra la fecha del día, con un formato especifico dd/MM/YYYY.

``` java
DateTimeFormatter formatter= DateTimeFormatter.ofPattern("dd/MM/YYYY");
LocalDate date1= LocalDate.now();
String formattedDate=date1.format(formatter);
System.out.println(formattedDate);
```

Con el siguiente ejemplo hacemos uso de algunos métodos con los que cuenta la clase LocalDate.

``` java
public static void main(String[] args) {
    LocalDate now, bDate;
    now = LocalDate.now();
    out.println("Fecha: " + now);
    bDate = LocalDate.of(1994, 11, 10);
    out.println("Mi cumpleaños : " + bDate);
    out.println("La fecha de mi cumpleaños ya paso? " + bDate.isBefore(now));
    out.println("Fue un año bisiesto? " + bDate.isLeapYear());
    out.println("Fue el dia: " + bDate.getDayOfWeek());

    DateTimeFormatter formatter= DateTimeFormatter.ofPattern("dd/MM/YYYY");
    String day=(now.with(next(MONDAY)).format(formatter));
    out.println("Next Monday date: " + day);
  }
```

Salida

``` java
Fecha: 2015-08-06
Mi cumpleaños : 1994-11-10
La fecha de mi cumpleaños ya paso? true
Fue un año bisiesto? false
Fue el dia: THURSDAY
Next Monday date: 10/08/2015
```

**LocalTime**

``` java
public static void main(String[] args) {
LocalTime now = LocalTime.now();
LocalTime nowPlus=now.plusHours(1).plusMinutes(15);
        
System.out.println("Ahora es: "+now);
System.out.println("Qúe tiempo es ahora? "+nowPlus);
        
LocalTime nowHrsMins=now.truncatedTo(MINUTES);
System.out.println(nowHrsMins);
    }
```

Salida:

``` java
Ahora es: 23:25:07.644
Qúe tiempo es ahora? 00:40:07.644
23:25
```

**LocalDateTime**

``` java
LocalDateTime meeting=LocalDateTime.now();
System.out.println(meeting);
```

Salida
``` java
2015-08-06T23:29:35.438
```

**ZonedDateTime**

``` java
Clock clock = Clock.systemUTC();
        
ZonedDateTime zoneDateTime=ZonedDateTime.now();
ZonedDateTime zonedDateTimeClock=ZonedDateTime.now(clock);
ZonedDateTime zoneDateTimeZone=ZonedDateTime.now(ZoneId.of("America/Mexico_City"));
   
System.out.println(zoneDateTime);
System.out.println(zonedDateTimeClock);
System.out.println(zoneDateTimeZone);
````

Resultado

``` java
2015-08-07T00:03:47.808-05:00[America/Mexico_City]
2015-08-07T05:03:47.906Z
2015-08-07T00:03:47.906-05:00[America/Mexico_City]
```

**Trabajando con Diferentes Calendarios**

El calendario predeterminado se basa en el calendario gregoriano. Si necesita fechas de tipo no gregorianos:

Utilizar las clases de java.time.chrono

Ejemplo. Convertir de LocalDate a JapaneseDate.

``` java
LocalDate myDate =  LocalDate.now();
JapaneseDate jDate = JapaneseDate.from(mydate);
System.out.println("Japanese date: "+ jDate);
```
Salida

Japanise Date. Japanese Heisei 26-01-16