## Конфигурация XML
Самая суть конфигурационного файла находится в тегах bean. В этом теге необходимо указать id(по нему вы получите этот bean в вашей javaпрограмме), class (имя класса, которое представляет этот bean. Если класс находится в пакетах, то указывается так: пакет1.пакет2.пакетN.ИмяКласса). И уже внутри этого тега вы можете задать конфигурацию объекта этого класса.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
<bean id="hello" class="main.Hello">
<constructor-arg value="Hi!!!"/>
</bean>
</beans>
```
Может получиться так, что в нашем конструкторе несколько аргументов. В этом случае мы просто напишем несколько раз тег constructor-arg:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
<bean id="hello" class="main.Hello">
<constructor-arg value="Value1"/>
<constructor-arg value="Value2"/>
<constructor-arg value="Value3"/>
</bean>
</beans>
```
Чтобы наверняка знать, что Spring не перепутает значения для аргументов, мы можем явно задать их тип, имя или порядок:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
<bean id="hello" class="main.Hello">
<constructor-arg index="0" type="String" name="s" value="Hi!!!"/>
<constructor-arg index="1" type="int" name="year" value="2012"/>
<constructor-arg index="2" type="String" name="who" value="Alice"/>
```
Также в классе Hello мог бы быть другой атрибут, например private String who, и мы бы его не хотели инициализировать с помощью конструктора.
Чтобы это property работало, в вашем классе обязательно должны быть геттер и сеттер для данного атрибута с именами getWho(), setWho(String).
 В этом случае наш config.xml стал бы таким:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
<bean id="hello" class="main.Hello">
<constructor-arg value="Hi!!!"/>
<property name="who" value="Alice"/>
</bean>
</beans>
```
### IoC
Для Inversion of Control и Dependency Injection
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
<bean id="hello" class="main.Hello">
<constructor-arg value="Hi!!!"/>
</bean>
<bean id="country" class="main.Country">
<!-- Dependency Injection, то есть инъекцию зависимости, для Inversion of Control, то есть инверсия контроля.  -->
<property name="capital" ref="capital"/>
</bean>
<bean id="capital" class="main.Capital">
</bean>
</beans>
```
### Singleton
Указание фабричного метода в атрибуте factory-method. Для синглтона
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"
xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
<bean id="country" class="main.Country">
<property name="capital" ref="capital"/>
</bean>
<bean id="capital" class="main.Capital" factory-method="getInstance">
</bean>
</beans>
```
## Применение в java
```java
package main;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Hello {
    private String s;
    
    public Hello(String str){
        s = str;
    }
    
    public void sayHi(){
        System.out.println(s);
    }
    
    public static void main(String []args){
        // Параметр у конструктора класса ClassPathXmlApplicationContext является массив String, так как таких конфигурационных файлов может быть несколько. 
        // Также вместоClassPathXmlApplicationContext можно использоватьFileSystemXmlApplicationContext,
        // который используется абсолютно также с той разнице, что путь к config.xml нужно будет указывать полностью. 
        ClassPathXmlApplicationContext ac = new ClassPathXmlApplicationContext(new String[] {"config.xml"});//показываем Spring где лежит файл конфигурации
        // Необходимый bean мы получаем с помощью метода getBean(String)
        // Обратите внимание, что полученный beanмы явно преобразовываем к типу нашего класса.
        Hello h = (Hello) ac.getBean("hello");//указываем id нашего bean-а
        h.sayHi();
    }
}
```
### IoC в java
```java
package main;

import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Country {

    private Capital capital;
    
    /* public Country(){
     * 	capital = new Capital();
     * }
     * 
     * В закомментированном коде есть проблема:
     * класс Country слишком сильно привязан к классу Capital и контролирует его.
     * Намного лучше было бы, если класс Country получал объект класса Capital.
     * Такая смена контроля и называется Inversion of Control, то есть инверсия контроля.
     * Для осуществления данной инверсии нам необходимо применить Dependency Injection, то есть инъекцию зависимости.
     * Делается это в конфигурационном файле Spring. 
     * Для Capital нужно добавить геттеры и сеттеры
     */
    
    public Country(){
        capital = new Capital();
    }
    
    public void setCapital(Capital c){
        capital = c;
    }
    
    public Capital getCapital(){
        return capital;
    }
    
    public static void main(String []args){
        ClassPathXmlApplicationContext ac = new ClassPathXmlApplicationContext(new String[] {"config.xml"});
        Country Russia = (Country) ac.getBean("country");
    }
}
```