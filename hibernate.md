Hibernate — библиотека для языка программирования Java, предназначенная для решения задач объектно-реляционного отображения (object-relational mapping — ORM). <br/>
В двух словах ORM — это отображение объектов какого-либо объектно-ориентированного языка в структуры реляционных баз данных. Именно объектов, таких, какие они есть, со всеми полями, значениями, отношениями и так далее.<br/>
Hibernate значительно уменьшает время разработки приложений, работающих с базами данных, заботится о связи Java классов с таблицами базы данных (и типов данных Java в типы данных SQL), предоставляет средства для автоматического построения запросов и извлечения данных.<br/>
Стоит отметить также, что все классы-сущности должны обязательно иметьгеттеры, сеттеры и конструктор по умолчанию.<br/>
Из файла hibernate.cfg.xml (расположен в корне src) Hibernate будет брать всю необходимую ему информацию
Такие поля, как имя драйвера, формат url, диалект берутся с официального сайта разработчиков базы данных. Логин и пароль указываются того пользователя, которого вы создали в вашей СУБД. Остальные поля — это некоторые дополнительные настройки, которые включают/выключают некоторые не особо важные опции.
Класс util.HibernateUtil будет отвечать за обработку данного hibernate.cfg.xml и установление соединения с базой данных<br/>
Для класса-сущности, определяется интерфейс DAO.<Имя класса-сущности>DAO, содержащий набор необходимых методов<br/>
Для интерфейса DAO.<Имя класса-сущности>DAO, определяется реализация DAO.Impl.<Имя класса-сущности>DAOImpl<br/>
К классу DAO.Factory идет обращение за реализациями DAO, от которых и будут вызываться необходимые методы<br/>
Библиотека Hibernate предлагает три вида запросов к БД:<br/>
1. Criteria<br/>
2. SQL<br/>
3. HQL<br/>
Обработка запросов происходит в классе DAO.Impl.<Имя класса-сущности>DAOImpl<br/>
Hibernate позволяет производить запросы на HQL(The Hibernate Query Language — Язык запросов Hibernate), который во многом похож на язык SQL, с той разницей, что является полностью объектно-ориентированным.<br/>
## Класс-сущность
```java
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.persistence.Table;

import org.hibernate.annotations.GenericGenerator;
// Entity — указывает на то, что данный класс является сущностью.
// Table — задает имя таблицы, в которой будут храниться объекты класса
@Entity
@Table(name="Student")
public class Student {
    
    private Long id;    
    private String name;    
    private Long age;
    
    public Student(){
        name = null;
    }
    
    public Student(Student s){
        name = s.getName();
    }   
    // Id — обозначает поле id
    // GeneratedValue и @GenericGenerator — указывает на то, как будет генерироваться id (у нас — по возрастанию)
    // Column — обозначает имя колонки, соответствующей данному полю
    @Id
    @GeneratedValue(generator="increment")
    @GenericGenerator(name="increment", strategy = "increment")
    @Column(name="id")
    public Long getId() {
        return id;
    }
    
    @Column(name="name")
    public String getName(){
        return name;
    }
    
    @Column(name="age")
    public Long getAge(){
        return age;
    }
    
    public void setId(Long i){
        id = i;     
    }
    
    public void setName(String s){
        name = s;
    }   
    
    public void setAge(Long l){
        age = l;
    }   
}
```
### Связывание таблиц
В Hibernate для связи таблиц предусмотрены следующие виды аннотаций: `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany.`<br/>
С помощью аннотации `@JoinTable` мы указываем, какое поле является внешним ключом к текущей таблице.<br/>
## hibernate.cfg.xml
```xml
<!DOCTYPE hibernate-configuration PUBLIC 
    "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
    "http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
  <session-factory>
    <property name="connection.driver_class">com.mysql.jdbc.Driver</property>
    <property name="connection.url">jdbc:mysql://localhost/my_db</property>   
    <property name="connection.username">root</property>
    <property name="connection.password">Tie_Interceptor</property>
    <property name="connection.pool_size">10</property>
    <property name="dialect">org.hibernate.dialect.MySQL5Dialect</property>
    <property name="show_sql">true</property>
    <property name="hbm2ddl.auto">update</property>
    <property name="hibernate.connection.autocommit">false</property>
    <property name="current_session_context_class">thread</property>

    <mapping class="logic.Student" />
    
  </session-factory>
</hibernate-configuration>
```
## Интерфейс DAO и его реализация
```java
package DAO;

import java.sql.SQLException;
import java.util.List;

import logic.Student;

public interface StudentDAO {
    public void addStudent(Student student) throws SQLException;   //добавить студента
    public void updateStudent(Student student) throws SQLException;//обновить студента
    public Student getStudentById(Long id) throws SQLException;    //получить стедента по id
    public List<Student> getAllStudents() throws SQLException;              //получить всех студентов
    public void deleteStudent(Student student) throws SQLException;//удалить студента
}
```
```java
package DAO.Impl;

import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
import javax.swing.JOptionPane;
import org.hibernate.Session;
import util.HibernateUtil;
import DAO.StudentDAO;
import logic.Student;

public class StudentDAOImpl implements StudentDAO {
    
    public void addStudent(Student stud) throws SQLException {
            Session session = null;
            try {
                session = HibernateUtil.getSessionFactory().openSession();
                session.beginTransaction();
                session.save(stud);
                session.getTransaction().commit();
            } catch (Exception e) {
                JOptionPane.showMessageDialog(null, e.getMessage(), "Ошибка I/O", JOptionPane.OK_OPTION);
            } finally {
                if (session != null && session.isOpen()) {
                    session.close();
                }
            }
      }

      public void updateStudent(Student stud) throws SQLException {
            Session session = null;
            try {
                session = HibernateUtil.getSessionFactory().openSession();
                session.beginTransaction();
                session.update(stud);
                session.getTransaction().commit();
            } catch (Exception e) {
                JOptionPane.showMessageDialog(null, e.getMessage(), "Ошибка I/O", JOptionPane.OK_OPTION);
            } finally {
                if (session != null && session.isOpen()) {
                    session.close();
                }
            }
      }

      public Student getStudentById(Long id) throws SQLException {
            Session session = null;
            Student stud = null;
            try {
                session = HibernateUtil.getSessionFactory().openSession();
                stud = (Student) session.load(Student.class, id);
            } catch (Exception e) {
                JOptionPane.showMessageDialog(null, e.getMessage(), "Ошибка I/O", JOptionPane.OK_OPTION);
            } finally {
                if (session != null && session.isOpen()) {
                    session.close();
                }
            }
            return stud;
      }

      public List<Student> getAllStudents() throws SQLException {
            Session session = null;
            List<Student> studs = new ArrayList<Student>();
            try {
                session = HibernateUtil.getSessionFactory().openSession();
                studs = session.createCriteria(Student.class).list();
            } catch (Exception e) {
                JOptionPane.showMessageDialog(null, e.getMessage(), "Ошибка I/O", JOptionPane.OK_OPTION);
            } finally {
                if (session != null && session.isOpen()) {
                    session.close();
                }
            }
            return studs;
      }

      public void deleteStudent(Student stud) throws SQLException {
            Session session = null;
            try {
                session = HibernateUtil.getSessionFactory().openSession();
                session.beginTransaction();
                session.delete(stud);
                session.getTransaction().commit();
            } catch (Exception e) {
                JOptionPane.showMessageDialog(null, e.getMessage(), "Ошибка I/O", JOptionPane.OK_OPTION);
            } finally {
                if (session != null && session.isOpen()) {
                    session.close();
                }
            }
      }  
}
```
## Hibernate util
```java
package util;

import org.hibernate.SessionFactory;
import org.hibernate.cfg.Configuration;
import org.hibernate.service.ServiceRegistry;
import org.hibernate.service.ServiceRegistryBuilder;

// Отвечает за обработку xml файла hibernate.cfg.xml и установление соединения с нашей базой данных
public class HibernateUtil {
    private static SessionFactory sessionFactory = null;
    
    static {
        try {
                //creates the session factory from hibernate.cfg.xml
                //sessionFactory = new Configuration().configure().buildSessionFactory();
            Configuration configuration = new Configuration();
            configuration.configure();
            ServiceRegistry serviceRegistry = new ServiceRegistryBuilder().applySettings(configuration.getProperties()).buildServiceRegistry();        
            sessionFactory = configuration.buildSessionFactory(serviceRegistry);
        } catch (Exception e) {
              e.printStackTrace();
        }
    }

    public static SessionFactory getSessionFactory() {
        return sessionFactory;
    }
}
```
## factory
```java
package DAO;

import DAO.Impl.StudentDAOImpl;

public class Factory {
      
      private static StudentDAO studentDAO = null;
      private static Factory instance = null;

      public static synchronized Factory getInstance(){
            if (instance == null){
              instance = new Factory();
            }
            return instance;
      }

      public StudentDAO getStudentDAO(){
            if (studentDAO == null){
              studentDAO = new StudentDAOImpl();
            }
            return studentDAO;
      }   
}
```
## Применение
```java
package main;

import java.sql.SQLException;
import java.util.List;

import logic.Student;

import DAO.Factory;

public class Main {
    
    public static void main(String[] args) throws SQLException {
        //Создадим двух студентов
        Student s1 = new Student();
        Student s2 = new Student();
        
        //Проинициализируем их
        s1.setName("Ivanov Ivan");
        s1.setAge(21l);
        s2.setName("Petrova Alisa");
        s2.setAge(24l);
                
        //Сохраним их в бд, id будут сгенерированы автоматически
        Factory.getInstance().getStudentDAO().addStudent(s1);
        Factory.getInstance().getStudentDAO().addStudent(s2);       
        
        //Выведем всех студентов из бд
        List<Student> studs = Factory.getInstance().getStudentDAO().getAllStudents();
        System.out.println("========Все студенты=========");
        for(int i = 0; i < studs.size(); ++i) {
                System.out.println("Имя студента : " + studs.get(i).getName() + ", Возраст : " + studs.get(i).getAge() +",  id : " + studs.get(i).getId());
                System.out.println("=============================");              
        }       
    }
}
```
## Запросы
### Criteria
```java
// Объект Criteria создается с помощью метода createCriteria экземпляра класса Session
Criteria crit = session.createCriteria(Student.class); //создаем критерий запроса
crit.setMaxResults(50);//ограничиваем число результатов
List studs = crit.list();//помещаем результаты в список

// Сужение выборки осуществляется следующим образом:
List studs = session.createCriteria(Student.class)
    .add( Expression.like("name", "Ivanov%") )
    .add( Expression.between("age", 18, 25) )
    .list();

List studs = session.createCriteria(Student.class)
    .add( Expression.like("name", "_van%") )
    .add( Expression.or(
        Expression.eq( "age", new Integer(20) ),
        Expression.isNull("age")
    ) )
    .list();

List studs = session.createCriteria(Student.class)
    .add( Expression.in( "name", new String[] { "Ivanov Ivan", "Petrov Petia", "Zubin Egor" } ) )
    .add( Expression.disjunction()
        .add( Expression.isNull("age") )
        .add( Expression.eq("age", new Integer(20) ) )
        .add( Expression.eq("age", new Integer(21) ) )
        .add( Expression.eq("age", new Integer(22) ) )
    ) )
    .list();
// Expression.like — указывает шаблон, где ‘_’ — любой один символ, ‘%’ — любое количество символов
// Expression.isNull — значение поля равно NULL.
// Expression.between — ‘age’ — имя поля, 18 — минимальное значение указанного поля, 25 — его максимальное значение
// Expression.in — указывает диапазон значений конкретного поля
// Expression.disjunction, Expression.or — дизъюнкция (OR) — объединяет в себе несколько других выражений оператором ИЛИ.
// Expression.eq — определяет равенство поля какому-то значению.

// Результаты также можно отсортировать:
List studs = sess.createCriteria(Student.class)
    .add( Expression.like("name", "Iv%")
    .addOrder( Order.asc("name") )//по возрастанию
    .addOrder( Order.desc("age") )//по убыванию
    .list();
    
// Также есть возможность запроса по данным экземпляра класса:
Student s = new Student();
s.setName("Ivanov Ivan");
s.setAge(20l);
List results = session.createCriteria(Student.class)
    .add( Example.create(s) )
    .list();
    
// Example также можно настраивать:
Example example = Example.create(s)
    .excludeZeroes()           //исключает поля с нулевыми значениями
    .excludeProperty("name")  //исключает поле "name"
    .ignoreCase()              //задает независимое от регистра сравнение строк
    .enableLike();             //использует like для сравнения строк
List results = session.createCriteria(Student.class)
    .add(example)
    .list();
```
### SQL
```java
// Запрос на выборку
sess.createSQLQuery("select * from Student").addEntity(Student.class).list();
sess.createSQLQuery("select id, name, age from Student").addEntity(Student.class).list();
// В createSQLQuery задается сам SQL запрос, а с помощью addEntity указывается, какая сущность ожидается в результате

// В запросах также можно указывать параметры:
Query query = session.createSQLQuery("select * from Student where name like ?").addEntity(Student.class);
List result = query.setString(0, "Ivan%").list();
query = session.createSQLQuery("select * from Student where name like :name").addEntity(Student.class);
List result = query.setString("name", "Ivan%").list();
```
### HQL
```java
// Если запрос с помощью SQL производился методом createSQLQuery, то в HQL будет просто createQuery.
List<Student> studs = (List<Student>)session.createQuery("from Student order by name").list();

// Select в начале запроса можно не указывать. Поскольку HQL — объектно-ориентированный язык, то значение полей можно выбрать и так:
List<String> names = (List<String>)session.createQuery("select stud.name from Student stud order by name").list();
// А еще можно и так:
List result = session.createQuery("select new list(stud, name, stud.age) from Student as stud").list();
```