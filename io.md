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
BufferedReader reader = new BufferedReader( new InputStreamReader(System.in) );
String fromConsole = reader.readLine();
```
![pic](https://raw.githubusercontent.com/alexkhitev/prepare_for_sertificate/master/src/ru/akhitev/prepare_for_sertificate/specialist/io/bufferedreader-class-explanation.gif)
## Чтение/Запись в файл XML
### Через XMLStreamReader/XMLStreamWriter
Представление в виде дерева xml.<br/>
Для того, чтобы создать класс (в javax.xml они все абстрактные) необходимо сначала создать фабрику, вызвав статический метод `newInstance` у класса `XMLOutputFactory`<br/>
Вызывая методы `create` у полученной фабрики можно создавать различные объекты. Например, `XMLStreamWriter` (метод `createXMLStreamFactory`)<br/>
После этого, методами `write` идет запись в поток каких то элементов.<br/>
1. `writeStartDocument` - пишет заголовок<br/>
2. `writeStartElement` - начало корневого элемента<br/>
3. `writeCharacters` - просто запись символов

[MainXML](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/io/MainXML.java)
```java
import javax.xml.stream.XMLOutputFactory;
import javax.xml.stream.XMLStreamException;
import javax.xml.stream.XMLStreamWriter;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
...
    public static void main(String[] args) throws FileNotFoundException, XMLStreamException {
        XMLOutputFactory factory = XMLOutputFactory.newFactory();
        XMLStreamWriter writer = factory.createXMLStreamWriter(
                new FileOutputStream("test.xml"), "utf-8"
        );
        writer.writeStartDocument();
        writer.writeStartElement("testElement");
        writer.writeCharacters("test contains");
        writer.writeEndElement();
        writer.writeEndDocument();
        writer.close();
    }
```
[test.xml](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/io/test.xml)
```xml
<?xml version="1.0" ?>
<testElement>
  test contains
</testElement>
```
### Через объектную модель
`DocumentBuilder` отвечает за чтение потока и построение дерева.<br/>
При вызове метода `parse` получается объект класса `Document`, который инкапсулирует в себе все дерево.<br/>
С помощью метода `getElementsByTagName` объекта класса `Document` можно найти все узлы с заданным именем.

[MainXML](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/io/MainXML.java)
```java
import org.w3c.dom.Document;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
...
        DocumentBuilderFactory documentBuilderFactory = DocumentBuilderFactory.newInstance();
        DocumentBuilder documentBuilder = documentBuilderFactory.newDocumentBuilder();
        Document document = documentBuilder.parse(
                new FileInputStream("books.xml")
        );
        NodeList nodeList = document.getElementsByTagName("book");
        for(int i = 0; i< nodeList.getLength(); i++){
            Node node = nodeList.item(i);
            System.out.println(
                    node.getAttributes().getNamedItem("price").getNodeValue()
            );
            System.out.println(
                    node.getFirstChild().getNodeValue().trim()
            );
        }
```
[books.xml](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/io/books.xml)
```xml
<?xml version="1.0" ?>
<books>
    <book price="500">
        Book 1
    </book>
    <book price="300">
        Book 2
    </book>
    <book price="400">
        Book 3
    </book>
</books>
```
Вывод в консоли
```
500
Book 1
300
Book 2
400
Book 3
```

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/-d5PvZ0nlp0/default.jpg)](http://www.youtube.com/watch?v=8cOBo6uq95Y&list=PLOUJEo1gm88qM_xi49r57r5L_l7TyKL_B&index=5)