# Ввод/Вывод
## Вывод в консоль
### Простой вывод
Просто `System.out.println()`, `System.out.print()`. 
```java
System.out.print("Без переноса");
System.out.println("С переносом");
```
### Форматированный
Форматированный вывод `System.out.printf`. При этом, первый параметр - форматирующая строка, а последующие подставляются на место специальных комбинаций символов.
Формат для подстановки следующий 
`%[argument_index$][flags][width][.precision]conversion`
```java
System.out.printf("Что то %s!", "Тестовое");
```
## Особенности printf
### Дополнительный пробелы слева
Для задачи количества символов, которое займет вывод подстановочной переменной можно использовать цифру после символа `%`. Если число по размеру меньше, то слева оно будет дополнено пробелами. Можно использовать для выравнивания
```java
System.out.printf("%4d",n);
```
### Число знаков после запятой
Для дробного числа, после первой цифры после символа % можно было бы поставить второе число через точку. Так можно задавать число знаков после запятой.
```java
System.out.printf("%4.2f",n);
```
## Чтение информации из консоли
### Побайтовое
Плохо в том, что чтение осуществляется побайтово
```java
System.in.read()
```
### Буфферезованный поток
Буферизованный поток. Это означает, что пока пользователь не нажмет Enter, все введенные данные сохраняются в буфере.
Находится в пакете `java.io`
В качестве параметра ему необходимо передать простой `InputStreamReader `(тоже из пакета `java.io`), на вход которому уже идет `System.in`
С помощью `BufferedReader `можно будет прочитать строку и записать ее в переменную `String﻿`
```java
import java.io.BufferedReader;
import java.io.StreamReader;
...
BufferedReader reader = new BufferedReader( new InputStreamReader(System.in) )
String fromConsole = reader.readLine();
```
![pic](https://raw.githubusercontent.com/alexkhitev/prepare_for_sertificate/master/src/ru/akhitev/prepare_for_sertificate/specialist/io/bufferedreader-class-explanation.gif)
## Запись в файл XML
Представление в виде дерева xml.<br/>
Для того, чтобы создать класс (в javax.xml они все абстрактные) необходимо сначала создать фабрику, вызвав статический метод `newInstance` у класса `XMLOutputFactory`<br/>
Вызывая методы `create` у полученной фабрики можно создавать различные объекты. Например, `XMLStreamWriter` (метод `createXMLStreamFactory`)<br/>
После этого, методами `write` идет запись в поток каких то элементов.<br/>
1. `writeStartDocument` - пишет заголовок<br/>
2. `writeStartElement` - начало корневого элемента<br/>
3. `writeCharacters` - просто запись символов