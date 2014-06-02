# Дурной тон
## Конкатенация строк
При работе
```java
String hello = "Привет";
String name = "Леша";
String result = hello + " " + name;
```
В памяти будут созданы строки `"Привет"`, `"Леша"`, `"Привет "`, `"Привет Леша"`.<br/>
То есть при конкатенации не расширяется существующая строка, а создается новая.<br/>
Промежуточный результат будет висеть в памяти, пока не отработает `Garbage Collector`<br/>
### Решение №1
Нужно использовать `String.format(format, args)`. У него параметры такие же, как у `System.out.printf(format, args)`
```java
String result = String.format("%s %s", hello, name)
```
### Решение №2
Использование `StringBuilder`. Расширяет существующую строку, а не создают новую.<br/>
При работе с потоками, `StringBuilder` может выдавать некорректный результат, но быстрее.<br/>
```java
StringBuilder stringBuilder = new StringBuilder();
stringBuilder.append(hello);
stringBuilder.append(" ");
stringBuilder.append(name);
String result = stringBuilder.toString();
```
### Решение №3
Использование `StringBuffer`. Та же функциональность, что и у `StringBuilder`, но безопаснее с точки зрения многопоточности, хоть и медленнее.
```java
StringBuffer stringBuffer = new StringBuffer();
stringBuffer.append(hello);
stringBuffer.append(" ");
stringBuffer.append(name);
String result = stringBuffer.toString();
```