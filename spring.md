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
## IoC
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