I decided to check out how to more effectively store the most number of `String`:
* Trust **the row pool**
* To implement the storage by **id**
# Content
* [Data](https://github.com/MrChebik/Coconut-IDE/wiki/Optimization:--A-pool-of-strings-vs-id#data)
* [Results](https://github.com/MrChebik/Coconut-IDE/wiki/Optimization:--A-pool-of-strings-vs-id#results)
  * [Heap memory](https://github.com/MrChebik/Coconut-IDE/wiki/Optimization:--A-pool-of-strings-vs-id#heap-memory)
  * [Memory usage](https://github.com/MrChebik/Coconut-IDE/wiki/Optimization:--A-pool-of-strings-vs-id#memory-usage)
* [Screenshots](https://github.com/MrChebik/Coconut-IDE/wiki/Optimization:--A-pool-of-strings-vs-id#screenshots)
* [Code](https://github.com/MrChebik/Coconut-IDE/wiki/Optimization:--A-pool-of-strings-vs-id#code)
  * [Row Pool](https://github.com/MrChebik/Coconut-IDE/wiki/Optimization:--A-pool-of-strings-vs-id#row-pool)
  * [Id](https://github.com/MrChebik/Coconut-IDE/wiki/Optimization:--A-pool-of-strings-vs-id#id)
# Data
| Type         |  Value  |
|--------------|:-------:|
| Objects      |  53,852 |
| Variables    |    3    |
| Strings      |  10,701 |
| Links (pool) | 107,704 |

I'm going to store all the `public` `class` / `method` / `variable` names, their `package`, `return type`, and the `type` of the object itself.  
At this point, the values were collected from system (`rt`), without:
* `com.sun`
* `com.oracle`
* `sun`
* `java.applet`
* `jdk`
# Results
The row pooled version takes up more space than the id, by more than 6-10 Mb (heap memory) and 10-20 Mb as a whole (by KDE System Guard). The disadvantage of this option is that you need some time to add the item to the store.

I can only assume that the difference in memory is due to the fact that a reference to a row from the pool takes up more space than storing the id value.
## Heap memory
| Stage (Mb)                   | Row Pool |   id   |
|------------------------------|:--------:|:------:|
| At the start                 |    167   |   162  |
| First GC                     |    41    |   61   |
| Second GC                    |    43    |   43   |
| 4 seconds after GC           |    69    |   67   |
## Memory usage
| Stage (Mb)                   | Row Pool |   id   |
|------------------------------|:--------:|:------:|
| At the start                 |    512   |   498  |
| First GC                     |    325   |   379  |
| Second GC                    |    334   |   323  |
| 4 seconds after GC           |    344   |   323  |

# Screenshots
**10972** PID (left) - `String` type of store.  
**11336** PID (right) - `int` type of store.
### At the start
![Img](https://i.imgur.com/hKNn0Wl.png)
### First GC
![Img](https://i.imgur.com/oU6a1vx.png)
### Second GC
![Img](https://i.imgur.com/7na1Ndt.png)
### 4 seconds after GC
![Img](https://i.imgur.com/GyikRGI.png)
# Code
## Row Pool
```java
public class AutocompleteItem {
    public String flag;
    public String text;
    public String packageName;
    public String returnTypeS;

    public AutocompleteClusterLetterClass returnType;

    public AutocompleteItem(String flag,
                            String text,
                            String returnTypeS) {
        this.flag = flag;
        this.text = text;
        this.returnTypeS = returnTypeS;
    }

    public AutocompleteItem(String flag,
                            String text,
                            String packageName,
                            String returnTypeS) {
        this.flag = flag;
        this.text = text;
        this.packageName = packageName;
        this.returnTypeS = returnTypeS;
    }

    @Override
    public String toString() {
        return flag +
                " " +
                text +
                (packageName.length() == 0 ?
                        "  "
                        :
                        " (" + packageName + ")");
    }
}
```
## Id
```java
public class AutocompleteItem {
    public int flag;
    public String text;
    public int packageName;
    public int returnTypeS;

    public AutocompleteClusterLetterClass returnType;

    public AutocompleteItem(int flag,
                            String text,
                            int returnTypeS) {
        this.flag = flag;
        this.text = text;
        this.returnTypeS = returnTypeS;
    }

    public AutocompleteItem(int flag,
                            String text,
                            int packageName,
                            int returnTypeS) {
        this.flag = flag;
        this.text = text;
        this.packageName = packageName;
        this.returnTypeS = returnTypeS;
    }

    @Override
    public String toString() {
        return this.getFlag() +
                " " +
                text +
                (this.getPackageName().length() == 0 ?
                        "  "
                        :
                        " (" + this.getPackageName() + ")");
    }

    public String getFlag() {
        return CollectorAutocompleteText.flag[flag];
    }

    public String getPackageName() {
        return CollectorAutocompleteText.packageName.get(packageName);
    }

    public String getReturnTypeS() {
        return CollectorAutocompleteText.returnTypeS.get(returnTypeS);
    }
}
```
```java
public class CollectorAutocompleteText {
    public static String[] flag;
    public static List<String> packageName;
    public static List<String> returnTypeS;

    static {
        flag = new String[] {"A", "C", "I", "M", "V", "?"};
        packageName = new ArrayList<>();
        returnTypeS = new ArrayList<>();
    }

    public static int addPackageName(String text) {
        return addToList(packageName, text);
    }

    public static int addReturnTypeS(String text) {
        return addToList(returnTypeS, text);
    }

    private static int addToList(List<String> list, String text) {
        for (int i = 0; i < list.size(); i++)
            if (list.get(i).equals(text))
                return i;
        list.add(text);

        return list.size() - 1;
    }
}
```