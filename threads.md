# Многопочность
## многопотоковое программирование
### Минусы 
1. Дороже выйдет разработка (например, время разработки)<br/>
2. Многопоточные приложения медленнее работают (ресурсы, процессорное время, система управления потоками).

### Плюсы
1. Решение проблемы "ожидание" (к примеру, пользовательский интерфейс)


## Класс Thread
Основной класс для работы с потоками.<br/>
`Thread.currentThread` - статический метод, позволяющий получить ссылку на поток, который в данный момент выполняется<br/>
Методы `getName` и `setName` позволяют работать с именами потоков, чтобы избежать работы с id.<br/>
Метод `setPriority` задает приоритет. При этом, не удастся перебить приоритет системных потоков. То есть, случайно повесить систему не удастся.<br/>
`setDaemon` - позволяет создавать вспомогательный поток.<br/>
`getState` - позволяет просмотреть состояние потока (стартовал, работает, завершен).<br/>
## Запуск потока
Старт потока осуществляется путем вызова метода `strat`. Но настоящий момент старта предсказать невозможно.<br/>
Если написать
```java
thread1.start();
thread2.start();
```
Каждый раз они все равно будут стартовать по разному.
### Класс, наследник Thread
<u>Запуск своего потока:</u><br/>
1. Создать экземпляр класса, наследника `Thread`<br/>
2. переопределить метод `run`<br/>
3. Вызвать метод `start` (а не `run`, иначе, будет выполнен в том же потоке)<br/>
```java
class MyThread1 extends Thread{
   MyThread1(){
      super("name");
   }
   public void run(){
      ...
   }
}
```
```java
Class Demo{
   public static void main(String[] args){
      MyThread1 thread = new MyThread1();
      thread.start();
   }
}
```
### Класс, реализующий интерфейс Runnable
Альтернативный способ создания потока Позволяет избежать наследования от Thread.<br/>
Имеет один метод `run`, который необходимо реализовать.<br/>
Для запуска кода из `run` нужно класс, реализующий интерфейс `Runnable` передать на вход конструктору класса `Thread`.<br/>
Для того, чтобы избежать кода
```java
Thread thread = new Thread(new MyThread);
thread.start();
```
Где то за пределами класса, реализующего `Runnable` (для упрощения использования), можно сделать у реализации конструктор, который сам будет запускать поток с выполнением своего же `run`.
```java
class MyThread2 implements Runnable{
   MyThread(this,"name").start();
   public void run(){
      ...
   }
}
```
## Анонимный класс, реализующий runnable
```java
new Thread(){
   public void run(){
      ...
   }
}.start();
```
 ## Обработка ожидания потока
В случае, если требуется дождаться окончания выполнения потока (например, должен подготовить данные), можно использовать метод `join` (он позволяет не тратить процессорное время на текущий, простаивающий поток) и метод `isAlive` (позволяет определить, не закончил ли работать поток)<br/>
```java
thread.join(1000); // Нет загрузки ЦП
```
```java
while(thread.isAlive()){...} // Загружаем CPU работой
```
Лучше не использовать просто `join` а использовать `join(миллисекунды)`

## Выполнение потоков после завершения родителя
[MyThread1](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/MyThread1.java)
```java
public class MyThread1 extends Thread{

    @Override
    public void run(){
        for (int i=0; i<30; i++)
            System.out.printf("Name = %s, i = %d\n", Thread.currentThread().getName(), i);
    }

}
```
[MyThread2](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/MyThread2.java)
```java
public class MyThread2 implements Runnable {
    public Thread thread;

    public MyThread2(){
        thread = new Thread(this); // Можно было старт реализовать тут же
    }

    @Override
    public void run() {
        for (int i=0; i<30; i++)
            System.out.printf("Name = %s, i = %d\n", Thread.currentThread().getName(), i);
    }
}
```
[Main](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main2.java)
```java
public class Main {
    public static void main(String[] args) throws Exception{
        final MyThread1 myThread1 = new MyThread1(); // Классический подход
        MyThread2 myThread2 = new MyThread2(); // Создание потока реализовано в конструкторе.
        System.out.printf("myThread1 демон? : %s; myThread2 демон? : %s\n",myThread1.isDaemon(), myThread2.thread.isDaemon());
        myThread1.start();
        myThread2.thread.start(); // start вынесен в main, чтобы видеть, что это поток, а не объект
        ...
        System.out.println("End of main");
    }
}
```
Результат выполнения<br/>
```
myThread1 демон? : false; myThread2 демон? : false
End of main
Name = Thread-0, i = 0
Name = Thread-1, i = 0
Name = Thread-1, i = 1
...
```
То есть, если потоки не демоны, они не завершатся автоматически при завершении основного потока

## Демон
[MyThread3](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/MyThread3.java)
```java
public class MyThread3 implements Runnable {
    private Thread thread;
    private String THREAD_NAME = "Daemon-Thread";

    public MyThread3(){
        thread = new Thread(this); // Можно было старт реализовать тут же
        thread.setDaemon(true);
        thread.setName(THREAD_NAME);
    }

    @Override
    public void run() {
        for (int i=0; i<130; i++)
            System.out.printf("Name = %s, i = %d\n", Thread.currentThread().getName(), i);
    }

    public Thread getThread(){
        return thread;
    }
}
```
Фрагмент [Main](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main.java)
```java
        MyThread3 myThread3 = new MyThread3(); // Демон
        System.out.printf("myThread1 демон? : %s; myThread2 демон? : %s; myThread3 демон? : %s\n"
                ,myThread1.isDaemon(), myThread2.thread.isDaemon(), myThread3.getThread().isDaemon());
        myThread1.start();
        myThread2.thread.start(); // start вынесен в main, чтобы видеть, что это поток, а не объект
        myThread3.getThread().start();
```
Результат
```
myThread1 демон? : false; myThread2 демон? : false; myThread3 демон? : true
Name = Thread-0, i = 0
Name = Thread-0, i = 1
...
Name = Thread-1, i = 2
Name = Thread-1, i = 3
Name = Daemon-Thread, i = 0
Name = Daemon-Thread, i = 1
End of main
Name = Daemon-Thread, i = 2
Name = Daemon-Thread, i = 3
Name = Thread-1, i = 4
...
Name = Thread-1, i = 25
Name = Thread-1, i = 26
Name = Thread-1, i = 27
Name = Daemon-Thread, i = 78
Name = Thread-1, i = 28
Name = Thread-1, i = 29
Name = Daemon-Thread, i = 79
```
Система не мгновенно завершает поток-демон. Он еще может успеть много сделать уже после смерти потока-родителя.<br/>
Точно предсказать, когда демон завершит работу невозможно. При каждом запуске `MyThread3` будет успевать вывести разное число чисел.<br/>
Но если убрать `setDaemon(true)`, он доработал бы до конца<br/>

## Ожидание завершения потока
### Жесткое ожидание
Без указания времени. Просто ждать, пока не завершится поток<br/>
Фрагмент [Main2](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main2.java)
```java
MyThread2 myThread2 = new MyThread2(); // Создание потока реализовано в конструкторе.
myThread2.thread.start(); // start вынесен в main, чтобы видеть, что это поток, а не объект
myThread2.thread.join(); // Ожидание завершения потока myThread2.thread
System.out.println("End of main");
```
Результат
```
Name = Thread-0, i = 0
Name = Thread-0, i = 1
Name = Thread-0, i = 2
...
Name = Thread-0, i = 27
Name = Thread-0, i = 28
Name = Thread-0, i = 29
End of main
```
Желательно главный поток жестко не блокировать, чтобы не зависла вся программа, если завис один из потоков.<br/>

## Исключение в потоке
Даже если побочный поток вылетет с исключением, главный поток нормально доработает.<br/>
[MyThread4](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/MyThread4.java)
```java
public class MyThread4 implements Runnable {
    private Thread thread;
    private String THREAD_NAME = "Thread-with-Exception";

    public MyThread4(){
        thread = new Thread(this); // Можно было старт реализовать тут же
        thread.setName(THREAD_NAME);
    }

    @Override
    public void run() {
        int n =0;
        for (int i=0; i<130; i++)
            n = 1/i; // Тут будет исключение
    }

    public Thread getThread(){
        return thread;
    }
}
```
Фрагмент [Main](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main.java)
```java
...
MyThread4 myThread4 = new MyThread4(); // С исключением
...
myThread3.getThread().start();
myThread4.getThread().start();
System.out.println("End of main");
```
Результат выполнения
```
Exception in thread "Thread-with-Exception" java.lang.ArithmeticException: / by zero
myThread1 демон? : false; myThread2 демон? : false; myThread3 демон? : true
	at ru.akhitev.prepare_for_sertificate.specialist.threads.MyThread4.run(MyThread4.java:19)
Name = Thread-1, i = 0
	at java.lang.Thread.run(Thread.java:724)
Name = Thread-0, i = 0
Name = Thread-0, i = 1
...
Name = Thread-1, i = 28
Name = Thread-1, i = 29
Name = Daemon-Thread, i = 30
Name = 
```
## Состояние потока
`NEW` - родился поток<br/>
`WAITING` - в ожидании (wait, sleep, join), `TIME_WAITING` - во временном ожидании (wait, sleep, join)<br/>
`BLOCKED` - в ожидании доступа к синхронизированному ресурсу<br/>
`RUNNABLE` - выполняется или выполнится в ближайшее время<br/>
`TERMINATED` - Завершился поток<br/>

## Завершение потока
### Используя return
Лучший способ завершения потока: `return`, так как это естественное окончание потока<br/>
### Используя метод setDaemon
Позволяет избавится от ситуации, например, закрытия приложения пользователем при получении данных<br/>
### Устаревшие методы управление из-вне
Устаревшие способы управление потоком:<br/>
1. `suspend`<br/>
2. `resume`<br/>
3. `stop`<br/>
Плохая ситуация, например.
Извне вызывается метод `stop` и виртуальная машина грубо завершила поток. Пи этом, он не успел сохранить данные в базу или еще что нибудь. <br/>
### Правильное завершение из-вне
Действующий способ завершения потока:<br/>
`interrupt`<br/>
Работает только на ожиданиях<br/>
Если поток находится в состоянии ожидания, будет выброшено `InterruptedException`.<br/>
Тем самым можно задать правильную бизнес-логику (за счет `try/catch`), которая должна выполнится при завершении<br/>

## Приостановка методом sleep
`sleep` - статический метод и может быть вызван только для текущего потока<br/>
