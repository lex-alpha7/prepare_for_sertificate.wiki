# ООП
## Nested класс
Это класс, определенный внутри другого класса с модификатором доступа `static`
```java
import static java.lang.System.out;

public class MyTest {

     public static class MyNested{
         public String nestedField = "Nested class";

         public void showNested(){
              out.println(nestedField);
         }

    }

}
```
Это обычный класс, просто обращение к нему происходит с указанием имени внешнего класс. Но от внешнего класс класс `Nested` не зависит. Внешний класс можно не создавать.
```java
public class Main {

    public static void main(String[] args){
         //MyTest = new MyTest();
         //test.show;

         MyTest.MyNested nested = new MyTest.MyNested();
         nested.showNested();
    }

}
```
## Inner класс
Это класс, определенный внутри другого класса, но без модификатора `static`
```java
import static java.lang.System.out;

public class MyTest {

     public class MyInner{
         public String innerField = "Inner class";

         public void showInner(){
              out.println(innerField);
         }

    }

}
```
`Inner` класс рассматривается как часть внешнего класс, в который он встроен. Экземпляр Inner класса не может существовать без экземпляра внешнего класса. Для создания экземпляра нужно вызывать метод `new` у экземпляра внешнего класса.
```java
public class Main {

    public static void main(String[] args){
         MyTest = new MyTest();
         test.show;

         MyTest.MyInner nested = test.new MyInner();
         inner.showInner();
    }

}
```
## Локальный класс
Класс, определенный внутри метода. Область видимости этого класса ограничена методом. То есть, его можно использовать только в методе, где он определен.
```java
public void readFromLocalClass(){
    System.out.println("prepare");
    
    class Local(
         private int x;
         Local(int x){
             this.x = x;
         }
         public int getX(){
              return x;
         }
    }

    Local l = new Local(10);
    System.out.println(l.getX());
}
```
## Анонимный класс
Это класс, определение которого совпадает с созданием экземпляра этого класса, записывается совместно. Это значит, что экземпляр анонимного класса существует только один. После метода new записывается название родительского класса или название интерфейса, который реализует анонимный класс. Определение класса одновременно является и созданием объекта этого класса. Если не интерфейс, а родительский класс, то в скобках могут быть переданы параметры для конструктора.
```java
Scalable s = new Scalable(15){
    int z;
    public this (int z){
        this.z = z;
    }
    @Override
    public void scale(double s){
        System.out.println("Масштабирование из объекта анонимного класса");
    }

};
```
Часто используется при работе с событиями.
### Интерфейс функции
```java
public interface IMathFunction{
    public double f(double x);
}
```
### Класс интеграла
```java
public class Main{

    public static final long STEPS = 1000000L;

    public static double integral(double a, double b, IMathFunction mathFunction){
        double h = (b-a)/STEPS;
        double sum = 0.0;
         for(long i = 0; i < STEPS; i++){
              double x = a+h*i+h/2;
              double y = mathFunction.f(x);
              sum += y*h;
         }
    }

    public static void main(String[] args){
         // Sin2 s = new Sin2(); 
         // double r = integral(0, Math.PI/2, s);
        double r = integral(0, Math.PI/2,
               new IMathFunction(){
                   @Override
                   public double f(double x){
                       return Math.pow(Math.sin(x), 2.0);
                   }
              }
          );
         System.out.printf("Integral : %g", r);
    }
    
    /* class Sin2 implements IMathFunction{
        @Override
         public double f (double x){
             return Math.pow(Math.sin(x), 2.0);
         }
    }*/
}
```
За счет  использования анонимного класса удалось сократить код, избавившись от закомментированной части.
## Абстрактный класс
Абстрактный класс - это класс, который не может иметь свои экземпляры. Используется как базовый класс для создания наследников. У наследников уже можно реализовать абстрактные методы. Если у наследника не реализованы какие то абстрактные методы абстрактного родителя, то этот класс тоже должен быть абстрактным.
Смысл в том, чтобы вынести общие поля и общую функциональность в абстрактный класс.
### Абстрактный класс
```java
﻿public abstract class TestBase{
   
     public String field = "TestBase";
   
     public abstract void show();
}
```
### Наследник абстрактного класса
```java
public class Test extends TestBase{

    @Override
    public void show(){
         System.out.println("Test");
    }

}
```
### Основная программа
```java
public class Main{
    

     public static void main(String[] args){
             Test t = new Test();
              t.show();
              //TestBase tb = new TestBase(); Выдаст ошибку, т.к. абстрактный класс
              
     }

}
```
## Проверка на реализацию интерфейса
Если требуется проверить класс на реализацию интерфейса, можно использовать оператор `instanceof`
```java
if (f instanceof Moveable)
```
## Приведение типа
Если требуется вызвать метод, которого нет предка, но есть у интерфейса, то можно реализовать проверку на то, что текущий объект является реализацией нужного интерфейса и привести тип.
```java
public static void scaleScene(double n){

    for (Figure f : figures)
         if (f instanceof Scalable)
              ((Scalable)f).scale(n)
}
Начало класса, к которому это будет вызвано
public class Circle extends Figure
     implements Scalable, Moveable{
    ...
}
```
## Пустые интерфейсы
Используются для того, чтобы сгруппировать классы, "повесить ярлык". Пример - интерфейс `Serializable`
## Generic класс
Параметризация позволяет создавать классы, интерфейсы и методы, в которых тип обрабатываемых данных задается как параметр. Нужно помнить, что `value-type` (например, `int`) не может быть приведен к `reference-type` (к примеру, AccType), по этому результат сложения двух `Integer` пришлось сначала приводить к `Integer` (т.к. результат сложения имеет тип `int`)
### Accumulator
```java
public class Accumulator<AccType>{
    private AccType acc;
    public Accumulator(AccType a){
         acc = a;
    }
    public AccType getAcc(){
         return acc;
    }
    @SupressWarning("unchecked")
    public void add(AccType a){
              if(a instanceof String)
                   acc = (AccType)((String)acc + (String)a);
              if(a instanceof Integer)
                   acc = (AccType)((Integer)((Integer)acc + (Integer)a));
    }
}
```
### Main
```java
public class Main{
    public static void main(String[] args){
         Accumulator<String> acc1 = new Accumulator<String>("Начало");
         acc1.add("Привет");
         Accumulator<Integer> acc2 = new Accumulator<Integer>(123);
         acc2.add(137);
         System.out.printf("%s %d",acc1.getAcc(),acc2.getAcc());
    }
}
```
При этом, можно ограничить набор типов, используя слово `extends`
```java
<AccType extends Number>
```

## finalize
Этот метод вызывается у объекта перед тем, как его уничтожит java-машина. Фактически - противоположность конструктора. К примеру, в нем можно освобождать ресурсы, используемые объектом. Этот метод есть у `Object`, следовательно, у каждого объекта.
```java
class SomeClass
{
	String name;

	public SomeClass(String name)
	{
		this.name = name;
	}
	
	protected void finalize() throws Throwable
	{
		System.out.printf("%s destroyed", name);
	}
}
```