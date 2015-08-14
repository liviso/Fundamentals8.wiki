### Expresiones lambda

**replaceAll**

``` java
import java.util.Arrays;
import java.util.List;
import java.util.ArrayList;

public class ModifyList {

    public static void main(String[] args) {
        String[] names = {"Ned", "Fred", "Jessie", "Alice", "Rick"};
        List<String> myList = new ArrayList(Arrays.asList(names));

        System.out.println("Before replaceAll " + myList);

        myList.replaceAll(s -> s.toUpperCase());
        System.out.println("List. replaceAll lambda: " + myList);

    }
}
```

Salida

``` java
Before replaceAll [Ned, Fred, Jessie, Alice, Rick]
List. replaceAll lambda: [NED, FRED, JESSIE, ALICE, RICK]
```

![](http://snag.gy/bVuN8.jpg)