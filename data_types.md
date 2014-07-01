# Типы данных
## enum
Это ТИП данных. Тип данных, множество значений которого можно задать просто перечислением. Является объектным типом, расширяющим базовый тип `Enum`. Используется для создания типа множества значений.
К каждому enum можно добавить свои свойства, методы, конструкторы. Хотя это делают не часто.
Можно создать переменную типа.
У Enum перекрыты многие методы класса `Object`. Есть такие методы, как `compareTo`, `equals`, `toString`.
Но есть и свои методы, например, `ordinal`, который выдаст порядковый номер в списке (нумерация начинается с 0).
У Enum есть статический метод `values`. Но возвращает массив всех значений, которые хранит этот тип (например: красный, зеленый, синий).
Еще один метод - `valueOf`, который пытается вернуть значение типа. Если не найдет, то выдаст `IllegalArgumentException`. 
```java
public class Main{
  enum Color {красный, зеленый, синий }
    enum WeekDay{
         Понедельник, Вторник, Среда, Четверг, Пятница, Суббота, Воскресенье;
         @Override
         public String toString(){
              return String.format("День недели: %s", super.toString());
         }
         // Свой метод. Не переопределенный
         public String translate(){
              if ( this.equals( WeekDay.Понедельник ) )
                   return "Monday"
              ...
         }
     }

   public static void main(String[] args){
        Color color;
        color = Color.зеленый;
        System.out.println( color );
        System.out.println( color.ordinal() ); // вернет 1
        for (Color c : Color.values() )
             System.out.println(c);
        Color c1 = Color.valueOf("Красный");    
        System.out.println( c1 ); // это не строка, а значение типа Color
        WeekDay weekDay = WeekDay.Понедельник;
        System.out.println(weekDay.translate());
   }
}
```
## Date
Устарел.
Проблемы с setYear и getYear. Считаются года после 1900.
Проблемы с датами до 1971.
Для решения этих проблем был разработан класс Calendar.
## Calendar
Абстрактный класс. Полноценный класс - `GregorianCalendar`. Сразу создавать `GragorianCalendar` - дурной тон.
Создание идет через статический метод `getInstance`. Возвращается календарь, на основе локальных настроек, если без параметра. Если с параметрами, то в зависимости от этих параметров.
Есть перегруженный метод `set`. Есть вариант установки значения конкретного поля или всех полей по очереди.
Можно перевести `Date` в `long` и в календаре задать это значение через метод `setTimeInMillis`
Можно получить объект типа `Date` из метода `getTime` и объект типа `long` из метода `getTimeInMillis`.
Методом `get` можно получить значения какого то поля. Аналогично `set`
Календарь можно преобразовать в строку, используя форматер `DateFormat` (который так же можно получить через статический метод `getInstance`, который вернет `SimpleDateFormat`).
Проблемы "года после 1900" тут уже нет.
Месяц нумеруется с 0.
В `Locale` нет России, как статической переменной, по этому для России нужно создавать новый класс `Locale`.
```java
import java.text.*;
...
Calendar cal = Calendar.getInstance();
System.out.println( cal.get( Calendar.DAY_OF_MONTH ) );

cal.set( Calendar.YEAR, 2077 );
cal.set( Calendar.MONTH, 8 ); // Нумерация месяцев с 0. тут - сентябрь
cal.set( Calendar.DAY_OF_MONTH, 29 );

DateFormat sdf1 = new DateFormat.getDateInstance(DateFormat.SHORT, new Locale("ru", "ru") ); // краткий формат даты. 29.09.2077
System.out.println( sdf1.format( cal.getTime() ) ); 
DateFormat sdf2 = new DateFormat.getDateInstance(DateFormat.LONG, new Locale("ru", "ru") ); // полный формат даты. 29 сентября 2077. По русски, из-за локали
System.out.println( sdf1.format( cal.getTime() ) ); 
DateFormat timeFormatter = DateFormat.getTimeInstance( DateFormat.SHORT, new Locale("ru", "ru")); // краткий формат времени. 15:55
System.out.println( timeFormatter.format( cal.getTime() ) );
DateFormat timeFormatterUS = DateFormat.getTimeInstance( DateFormat.LONG, new Locale("en","us") ); // длинный формат для usa. 3:55:59 PM MSD
System.out.println(timeFormatterUS.format( cal.getTime() ) );
```
## Литералы
Данные, которые записаны прямо в java-коде<br/>
Примеры:<br/>
```java
"some text" // String
115 // int
0.256 // float
12.3223f // float
12.33333d // double
'T' // char
'5' // char
'\u1234' // char
24324L // long
true // boolean
false // boolean
null // Object
```
## Приведение типов
В результате выполнения кода
```java
float f = 3 / 5;
```
будет получено значение `0`. Так как происходит деление двух чисел типа `int`.<br/>
Чтобы получить корректный результат необходимо хотя бы одно из чисел было дробным. Тогда числа будут преобразованы в дробные и уже потом поделены.<br/>
Пример:<br/>
```java
float f = 3.0f / 5.0f;
```
```java
float f = 3.0f / 5;
```
```java
float 3 / 5.0f;
```
При участии переменных, можно делать так:
```java
int a = 3, b = 5;
float f = (a*1.0f)/b;
```
```java
int a = 3, b = 5;
float f = a/(b*1.0f);
```
```java
int a = 3, b = 5;
float f = (a*1.0f)/(b*1.0f);
```