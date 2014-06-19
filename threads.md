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
Фрагмент [MyThread5](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/MyThread5.java)
```java
public class MyThread5 implements Runnable {
    private Thread thread;
    private volatile boolean cancel=false;
...
   @Override
    public void run() {
        double d=1.0;
        for (int i=0; i<30; i++){
            if(isCancel()) //Проверка на отмену из-вне
                return;
            for(int j=0; j<1000000;j++)
                d=d*d/d;
        }
    }
...
   public void setCancel(boolean cancel){
        this.cancel=cancel;
    }

    public boolean isCancel(){
        return cancel;
    }
```
Фрагмент [Main4]    @Override
    public void run() {
        double d=9999.0;
        for (int i=0; i<30; i++){
            if(isCancel()) //Проверка на отмену из-вне
                return;
            for(int j=0; j<1000000;j++)
                d=d*d/d;
        }
    }    @Override
    public void run() {
        double d=9999.0;
        for (int i=0; i<30; i++){
            if(isCancel()) //Проверка на отмену из-вне
                return;
            for(int j=0; j<1000000;j++)
                d=d*d/d;
        }
    }(https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main3.java)
```java
        MyThread5 myThread5 = new MyThread5(); // Создание потока реализовано в конструкторе.
        myThread5.getThread().start(); // start вынесен в main, чтобы видеть, что это поток, а не объект
        Thread.sleep(1000); // приостановить текущий поток
        //myThread5.getThread().interrupt(); // завершить поток, если сработал блок с ожиданием. Его там сейчас нет.
        myThread5.setCancel(true); // установка флага, для завершения потока
        System.out.println("End of main");
```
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
`InterruptedException` можно выбрасывать напрямую, чтобы попасть в блок логики завершения потока. Например, по переменной, изменяемой из-вне
[MyThread6](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/MyThread6.java)
```java
    @Override
    public void run() {
        try{
            double d=9999.0;
            for (int i=0; i<30; i++){
                if(isCancel()) //Проверка на отмену из-вне
                    throw new InterruptedException(); // так мым попадем в блок catch, в котором можно заложить шаги завершения потока
                for(int j=0; j<1000000;j++)
                    d=d*d/d;
            }
        }catch(InterruptedException ex){
            ex.printStackTrace();
        }
    }
```

## Приостановка методом sleep
`sleep` - статический метод и может быть вызван только для текущего потока<br/>

## Слово volatile
Требуется компилятору, чтобы запретить оптимизацию в отношении указанной переменной.
Например, если компилировать [MyThread5](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/MyThread5.java) отдельно, то компилятор может удалить условие ```if(isCancel())```, так как нигде в тексте класса, переменная cancel не меняет свое значение.
```java
    @Override
    public void run() {
        double d=9999.0;
        for (int i=0; i<30; i++){
            if(isCancel()) //Проверка на отмену из-вне
                return;
            for(int j=0; j<1000000;j++)
                d=d*d/d;
        }
    }
```
## Локальная память потока
Данные потока хранятся в локальной памяти потока. В том числе, текущее состояние. Чтобы при возврате процессора к выполнению потока, поток начал выполнятся с того места, на котором остановился.<br/>
В том числе, в локальную память потока можно помещать свои данные. Так их можно обезопасить с точки зрения потоков.<br/>
Разместить данные в локальной памяти потока можно использовать класс `ThreadLocal`<br/>
```java
private static void ThreadLocal<Integer>threadLocal=
    new ThreadLocal<Integer>(){
        protected Integer initialValue(){
            return new Integer(0);
        }
    }
;
```
Тип можно задать только ссылочный (видно из использования generic).<br/>
[Main4](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main4.java)
```java
public class Main4 {
    private static ThreadLocal<Integer> threadLocal = new ThreadLocal<Integer>(){
        // Переопределять инициализацию не обязательно
        @Override
        protected Integer initialValue(){
            return new Random().nextInt(100);
        }
    };

    public static void main(String[] args) {
        threadLocal.set(new Random().nextInt(100));
        Runnable runnable = new Runnable(){
            public void run(){
                threadLocal.set(new Random().nextInt(100));
                System.out.printf("Thread %s, value is %d\n", Thread.currentThread().getName(),threadLocal.get());
            }
        };
        for(int i=0;i<3;i++)
            (new Thread(runnable)).start();
        System.out.printf("Main Thread value is %d\n",threadLocal.get());
    }
}
```
Вывод
```
Thread Thread-0, value is 45
Thread Thread-2, value is 34
Main Thread value is 6
Thread Thread-1, value is 20
```
У каждого потока `threadLocal` будет своя. Следовательно, не нужна синхронизация. При попытки обращения, поток будет работать со своей `threadLocal`
## Синхронизация потоков
Если есть общие данные, значит нужна синхронизация. Объект синхронизации, как дверь в защищенную область.<br/>
Допустим, есть переменная `n=5` два потока 'th1' и `th2`, каждом из которых `n++`.<br/>
В большинстве случаев в конце будет `n==7`, но иногда `n==6`. Поток `th1` взял значение `n==5` и тут его процессорное время кончилось (так как инкремент не атомарная операция). Поток `th2` взял значение `n==5` и увеличил его. Положил в `n=6`. Поток `th1` продолжил выполняться и увеличил взятое ранее значение 5 на 1 и положил `n=6`. Итог - дальше все не правильно.<br/>
Код с синхронизацией должен быть минимален. Иначе, будет излишнее ожидание, для устранения которого и используются потоки.<br/>
### Варианты синхронизации:
```java
synchronized type method(args-list){
    //synchronized method body
}
```
```java
synchronized(objref){
    // synchronized statements        
}
```
Один поток зашел в этот блок, используя синхронизованный объект. Пока он из этого блока не выйдет, другие потоки, которым нужна эта переменная, будут ждать (`BLOCKED`) перед этим блоком.<br/>
Лучше использовать второй и защищать только то, что нужно. Иначе, другие потоки будут ждать, пока первый поток выполнит все тело метода. Итог - неоправданный простой.<br/>
[Main5](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main5.java)
```java
class Data{
    int count=0;
    static int countSt=0;
}
class MyThread implements Runnable{
    Data obj;
    MyThread(Data d){
        obj=d;
        new Thread(this).start();
    }
    // Методы, реализующий накладку, если не сделать синхронизацию
    void Add(){
        try{
            Thread.sleep(10);
            int n=obj.count;
            n++;
            Thread.sleep(10);
            obj.count=n;
        }catch(InterruptedException ex){ }
    }
    // Методы, реализующий накладку, если не сделать синхронизацию
    static void AddStatic(){
        try{
            Thread.sleep(10);
            int n=Data.countSt;
            n++;
            Thread.sleep(10);
            Data.countSt=n;
        }catch(InterruptedException ex){ }
    }
    public void run(){
        for(int i=0;i<10;i++) Add();
        for(int i=0;i<10;i++) AddStatic();
    }
}

public class Main5 {
    public static void main(String[] args) throws Exception{
        // Обид объект на оба потока
        Data d = new Data();
        MyThread t1 = new MyThread(d);
        MyThread t2 = new MyThread(d);
        Thread.sleep(1000);
        System.out.println(d.count);
        System.out.println(Data.countSt);
    }
```
В результате не 20 и 20, а:
```
10
10
```
Исправление ситуации, используя синхронизацию методов в классе `SynchronyzedMethodsMyThread` в [Main5](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main5.java)
```java
public class Main5 {
    public static void main(String[] args) throws Exception{
        // Обид объект на оба потока
        Data d = new Data();
        //MyThread t1 = new MyThread(d);
        //MyThread t2 = new MyThread(d);
        SynchronyzedMethodsMyThread t1 = new SynchronyzedMethodsMyThread(d);
        SynchronyzedMethodsMyThread t2 = new SynchronyzedMethodsMyThread(d);
        Thread.sleep(1000);
        System.out.println(d.count);
        System.out.println(Data.countSt);
    }
}
...
class SynchronyzedMethodsMyThread implements Runnable{
    Data obj;
    SynchronyzedMethodsMyThread(Data d){
        obj=d;
        new Thread(this).start();
    }
    // Методы, реализующий накладку, если не сделать синхронизацию
    synchronized void Add(){
        try{
            Thread.sleep(10);
            int n=obj.count;
            n++;
            Thread.sleep(10);
            obj.count=n;
        }catch(InterruptedException ex){ }
    }
    // Методы, реализующий накладку, если не сделать синхронизацию
    synchronized static void AddStatic(){
        try{
            Thread.sleep(10);
            int n=Data.countSt;
            n++;
            Thread.sleep(10);
            Data.countSt=n;
        }catch(InterruptedException ex){ }
    }
    public void run(){
        for(int i=0;i<10;i++) Add();
        for(int i=0;i<10;i++) AddStatic();
    }
}
```
Результат:
```
10
20
```
Поправился счетчик, который со `static`, так как там был синхронизован сам класс (объект класс, который содержит метаинформацию. Один.) `SynchronyzedMethodsMyThread`, в отличии от другого счетчика, в котором синхронизировался объект класса `this`. То есть, в случае с методом `Add()`, получилось 2 двери в защищенную область (в каждом экземпляре своя), в то время, как у AddStatic - одна.
```java
    synchronized void Add(){
        try{
            Thread.sleep(10);
            int n=obj.count;
            n++;
            Thread.sleep(10);
            obj.count=n;
        }catch(InterruptedException ex){ }
    }
```
равно
```java
    void Add(){
        try{
            synchronized (this){
                Thread.sleep(10);
                int n=obj.count;
                n++;
                Thread.sleep(10);
                obj.count=n;
            }
        }catch(InterruptedException ex){ }
    }
```
А
```java
    synchronized static void AddStatic(){
        try{
            Thread.sleep(10);
            int n=Data.countSt;
            n++;
            Thread.sleep(10);
            Data.countSt=n;
        }catch(InterruptedException ex){ }
    }
```
равно
```java
    static void AddStatic(){
        try{
            synchronized (SynchronyzedMethodsMyThread.class){
                 ...
            }
        }catch(InterruptedException ex){ }
    }
```
Использование обоих видов синхронизации
```java
public class Main5 {
    public static void main(String[] args) throws Exception{
        // Обид объект на оба потока
        Data d = new Data();
        //MyThread t1 = new MyThread(d);
        //MyThread t2 = new MyThread(d);
        //SynchronyzedMethodsMyThread t1 = new SynchronyzedMethodsMyThread(d);
        //SynchronyzedMethodsMyThread t2 = new SynchronyzedMethodsMyThread(d);
        SynchronyzedBothConstructionsMyThread t1 = new SynchronyzedBothConstructionsMyThread(d);
        SynchronyzedBothConstructionsMyThread t2 = new SynchronyzedBothConstructionsMyThread(d);
        Thread.sleep(1000);
        System.out.println(d.count);
        System.out.println(Data.countSt);
    }
}
...
class SynchronyzedBothConstructionsMyThread implements Runnable{
    Data obj;
    SynchronyzedBothConstructionsMyThread(Data d){
        obj=d;
        new Thread(this).start();
    }
    // Методы, реализующий накладку, если не сделать синхронизацию
    void Add(){
        try{
            synchronized (obj){
                Thread.sleep(10);
                int n=obj.count;
                n++;
                Thread.sleep(10);
                obj.count=n;
            }
        }catch(InterruptedException ex){ }
    }
    // Методы, реализующий накладку, если не сделать синхронизацию
    synchronized static void AddStatic(){
        try{
            Thread.sleep(10);
            int n=Data.countSt;
            n++;
            Thread.sleep(10);
            Data.countSt=n;
        }catch(InterruptedException ex){ }
    }
    public void run(){
        for(int i=0;i<10;i++) Add();
        for(int i=0;i<10;i++) AddStatic();
    }
}
```
Результат:
```
20
20
```
Плюсы такой реализации `Add()` в том, что синхронизируется объект `obj`. Если передали разные объекты - то синхронизации не будет (не нужна), а если один - синхронизация разрешит конфликт.<br/>
## Взаимодействие потоков
`wait()` и `notify()` могут быть вызваны только внутри блока `synchronized`.
`wait()` должен быть вызван внутри блок `try{...}catch(InterruptedException ex){...}`, так как только `interupt` может выбить поток из этого ожидания.<br/>
Пример взаимодействия с флажком [Test](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Test.java)
```java
class Test{
    boolean ready=false;
    synchronized void waitFor(){
        while(!ready) try {
            wait();
        } catch (InterruptedException e) {
            System.out.println("Interrupted...");
        }
    }

    synchronized void goNow(){
        ready = true;
        notify();
    }
}
```
Причем идет не `BLOCKED`, а `WAIT`. То есть, дается возможность еще кому то работать с ресурсами.<br/>
[Main6](https://github.com/alexkhitev/prepare_for_sertificate/blob/master/src/ru/akhitev/prepare_for_sertificate/specialist/threads/Main6.java)
```java
public class Main6 extends Thread{
    private boolean suspended = false; // приостановлен
    private boolean terminated = false; // закончен

    public Main6(){
        suspended = false;
        terminated = false;
    }

    public Main6(boolean susp){
        suspended=susp;
        terminated=false;
    }

    public void terminate(){
        terminated = true;
    }

    public void my_resume(){
        if(suspended){
            suspended=false;
            synchronized (this){
                notify();
            }
            System.out.println("go...");
        }
    }

    public boolean is_suspended(){
        return suspended;
    }

    public void my_suspend(){
        if(!suspended)
            suspended=true;
    }

    public boolean is_suspend(){
        return suspended;
    }

    @Override
    public void run(){
        int count = 0;
        try{
            // Проверка флага. Если флаг завершения true - закончить работу
            while(!terminated){
                synchronized (this){
                    // Проверка флага. Если будет вызван notify, снова будет проверка флага. Если true - дальше wait
                    while(suspended) wait();
                }
                System.out.printf("Count = %d\n", count++);
                Thread.sleep(100);
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    public static void main(String[] args) throws Exception{
        Main6 thr = new Main6();
        thr.start();

        for(int i=0; i<3; i++){
            Thread.sleep(1000);
            if(thr.is_suspend())
                thr.my_resume();
            else
                thr.my_suspend();
        }
        thr.my_resume();
        thr.terminate();
        thr.join();
    }
}
```
Результат:
```
Count = 0
Count = 1
Count = 2
Count = 3
Count = 4
Count = 5
Count = 6
Count = 7
Count = 8
Count = 9
go...
Count = 10
Count = 11
Count = 12
Count = 13
Count = 14
Count = 15
Count = 16
Count = 17
Count = 18
Count = 19
go...
```