# Сериализация
<b>Сериализация</b> - это сохранение данных объекта в поток.<br/>
Десериализация - это восстановление объекта из потока.<br/>
Для десирализации нужно, чтобы был подключен класс и, чтобы, в потоке были не только данные, но и указатель на класс.<br/>
Есть интерфейс _java.io.Serializable_. В нем нет методов. Используется как маркер. Если не выставить флаг Serializable, при попытки записать объект в файл будет вылетать _NotSerializableException_.<br/>
<i>ObjectOutputStream</i> - поток, который берет на входе объект, а на выходе получается поток байтов. Его выход можно соединить, к примеру, с со входом _FileOutputStream_.<br/>
ObjectInputStream. Тоже самое, только наоборот.<br/>
Бинарная сериализация - Хороша скоростью, но нигде кроме java ее результат не восстановить. Причем именно той версии JVM.<br/>
Также можно записывать и читать коллекцию объектов.<br/>
## Простая сериализация
<u>Сериализуемый класс</u> ([PersonInfo.java](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/serialization/PersonInfo.java))<br/>
```java
import java.io.Serializable;

public class PersonInfo implements Serializable{
     String name;
     int age;

     public PersonInfo(String name, int age)
     {
          this.name = name;
          this.age = age;
     }

     public void showInfo()
     {
          System.out.printf("Name: %s Age: %d\n", this.name, this.age);
     }
}
```
<u>Сериализующий класс</u> ([Main.java](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/serialization/Main.java))<br/>
```java
import java.io.*;

public class Main {
     public static void main(String[] args) throws IOException, ClassNotFoundException {
          // Создание объекта
          PersonInfo personInfo = new PersonInfo("Aleksei", 27);
          personInfo.showInfo();
          // Подготовка файла
          File file = new File("PersonInfo.ser");
          if( !file.exists() )
          file.createNewFile();
          // Запись объекта в файл
          FileOutputStream fileOutputStream = new FileOutputStream(file);
          ObjectOutputStream objectOutputStream = new ObjectOutputStream(fileOutputStream);
          objectOutputStream.writeObject(personInfo);
          objectOutputStream.close();
          fileOutputStream.close();
          // Чтение объекта из файла
          FileInputStream fileInputStream = new FileInputStream("PersonInfo.ser");
          ObjectInputStream objectInputStream = new ObjectIn9
```
Можно самостоятельно реализовать <u>приватные</u> методы <i>writeObject</i> и <i>readObject</i>.
```java
public class Person implements Serializable {
...
     private void writeObject(ObjectOutputStream objectOutputStream) throws IOException {
          objectOutputStream.writeShort(MAGIC);
          objectOutputStream.writeInt(this.name.length());
          byte[] nameBytes = name.getBytes(CHARSET);
          objectOutputStream.write(nameBytes);
          objectOutputStream.writeInt(this.lastName.length());
          nameBytes = lastName.getBytes(CHARSET);
          objectOutputStream.write(nameBytes);
          objectOutputStream.writeInt(this.age);
     }

     private void readObject(ObjectInputStream inputStream) throws IOException, ClassNotFoundException {
          short magic = inputStream.readShort();
          if(magic != MAGIC)
               throw new ClassNotFoundException();
          int len = inputStream.readInt();
          byte[] bytes = new byte[len];
          inputStream.read(bytes, 0, len);
          this.name = new String(bytes, CHARSET);
          len = inputStream.readInt();
          bytes = new byte[len];
          inputStream.read(bytes, 0, len);
          this.lastName = new String(bytes, CHARSET);
          this.age=inputStream.readInt();
     }
}
```
## Переопределяемая сериализация
Помимо <i>Serializable</i> есть интерфейс (его наследник) <i>Externalizable</i>. 
При реализации этого интерфейса необходимо переопределить <i>readExternal</i> и <i>writeExternal</i> (публичные методы, на входе <i>ObjectInput</i>, <i>ObjectOutput</i>)
<u>Класс, реализующий Externalizable</u> ([Person.java](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/serialization/Person.java))</br>
```java
import java.io.*;

public class Person implements Externalizable {
     private static final short MAGIC = 0x0155;
     private static final String CHARSET = "KOI8-R";
     transient public String name;
     transient public String lastName;
     transient public int age;

     public Person(String lastName, String name, int age){
          super();
          this.lastName=lastName;
          this.name=name;
          this.age=age;
     }

     public void showInfo(){
          System.out.printf("Last name: %s First name: %s Age: %d\n", lastName, name, age);
     }

     @Override
     public void writeExternal(ObjectOutput objectOutput) throws IOException {
          objectOutput.writeShort(MAGIC);
          objectOutput.writeInt(this.name.length());
          byte[] nameBytes = name.getBytes(CHARSET);
          objectOutput.write(nameBytes);
          objectOutput.writeInt(this.lastName.length());
          nameBytes = lastName.getBytes(CHARSET);
          objectOutput.write(nameBytes);
          objectOutput.writeInt(this.age);
     }

     @Override
     public void readExternal(ObjectInput objectInput) throws IOException, ClassNotFoundException {
          short magic = objectInput.readShort();
          if(magic != MAGIC)
               throw new ClassNotFoundException();
          int len = objectInput.readInt();
          byte[] bytes = new byte[len];
          objectInput.read(bytes, 0, len);
          this.name = new String(bytes, CHARSET);
          len = objectInput.readInt();
          bytes = new byte[len];
          objectInput.read(bytes, 0, len);
          this.lastName = new String(bytes, CHARSET);
          this.age=objectInput.readInt();
     }
}
```
## Сериализация XML
Реализуем интерфейс `Externalizable`<br/>
В нем пишем методы `writeXml` и `readXml`, в которых реализуем логику записи и чтения объекта в xml<br/>
```java
    public void writeXml(OutputStream outputStream){
        XMLOutputFactory outputFactory = XMLOutputFactory.newInstance();
        XMLStreamWriter writer;
        try{
            writer = outputFactory.createXMLStreamWriter(outputStream, "utf-8");
            writer.writeStartDocument("utf-8", "1.0");
            writer.writeStartElement("person");
            writer.writeStartElement("lastName");
            writer.writeCharacters(this.lastName);
            writer.writeEndElement();
            writer.writeStartElement("name");
            writer.writeCharacters(this.name);
            writer.writeEndElement();
            writer.writeStartElement("age");
            writer.writeCharacters(String.valueOf(this.age));
            writer.writeEndElement();
            writer.writeEndElement();
            writer.writeEndDocument();
            writer.close();
        } catch (XMLStreamException e) {
            e.printStackTrace();
        }
    }
```

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/-d5PvZ0nlp0/default.jpg)](http://www.youtube.com/watch?v=8cOBo6uq95Y&list=PLOUJEo1gm88qM_xi49r57r5L_l7TyKL_B&index=5)