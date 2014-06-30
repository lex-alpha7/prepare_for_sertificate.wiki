# Коллекции
## Общее
Располагаются в `java.util`<br/>
Коллекцию можно рассматривать, как динамический массив. Она представляет собой набор ссылок на объекты.
Коллекции:<br/>
1. коллекции (основаны на множествах), которые реализуют ненумерованное множество объектов. К элементам коллекции нет произвольного доступа (через индексатор, например)<br/>
2. коллекции (основаны на массивах), в которых все элементы пронумерованны. К элементам можно обратится по индексу<br/>
3. словари/карты. Элементами являются пары "ключ:значение". Позволяют искать по ключу конкретное значение<br/>
4. очереди. Нет произвольного доступа к элементам, но можно, например, обращаться к концу очереди.<br/>
## Рекомендации
Использовать интерфейсы<br/>
создавать переменные типа интерфейс, а сами коллекции нужного типа. Для универсальности.<br/>
```java
List<String> userList = new ArrayList<String>();
```
## Интерфейсы коллекций
### Collection<E>
Базовый интерфейс - Collection<E>. Он типизирован.<br/>
Некоторые методы Collection<E>:<br/>
1. `add`<br/>
2. `contains`<br/>
3. `clear`<br/>
4. `remove`<br/>
5. `iterator`<br/>
6. `toArray`<br/>
7. `toArray`(конкретного типа)<br/>
8. `size`<br/>
метод iterator позволяет получить объект класса, реализующего класс `Iterator`. Итератор позволяет перебрать все элементы коллекции.<br/>
Методы Iterator<E>:<br/>
1. `hasNext`<br/>
2. `next`<br/>
### List<E>
Доступ к элементам возможен по индексу.<br/>
Имеет методы:<br/>
1. `get(index)`<br/>
2. `set(index, value)`<br/>
3. `subList(index,index)`<br/>
### Set<E>
Набор элементов, которые не дублируются. Нет возможности обратиться к элементам по индексу. Методе `add` возвращает false, если элемент уже есть и true - если добавление успешно.
### Map<K,V>
Типизирована типом ключа и типом значения. Множество, элементами которого являются элементы типа Map.Entry<K,V><br/>
Методы:<br/>
1. `put(key,value)`<br/>
2. `get(key)`<br/>
### Map.Entry<K,V>
Элемент словаря. Пара "ключ:значение"<br/>
Методы:<br/>
1. `getKey`<br/>
2. `getValue`<br/>
3. `setValue`<br/>
## Классы коллекций
### ArrayList<E>
Наиболее близок к обычным массивам. Разница в том, что он переменного размера.<br/>
Находится в одном месте в памяти.<br/>
Хорошо работает, когда часто нужно получить элементы по индексу.<br/>
Но добавление в коллекцию может занимать время (даже значительное)<br/>
Преимущества ArrayList перед Array:<br/>
1. вставка/удаление элементов массива, чтобы не оставалось дырок<br/>
2. изменение размера<br/>
Если нужно записать в массив еще один элемент, а места уже нет:<br/>
1. создается еще один массив, вдвое большего размера<br/>
2. все элементы старого массива копируются в новый массив<br/>
3. новый массив сохраняется во внутренней переменной объекта ArrayList<br/>
4. старый массив объявляется мусором.<br/>
### HashMap<K,V>
Используют, когда большие объемы и нужно осуществлять поиски.<br/>
Хранит ключ, значение и хэш. Хэш - код, который позволяет ускорить алгоритм поиска. Также, хэш используется для сравнения объектов.<br/>
### HashSet<E>
Используют при больших объемах. Хранит пару "объект/хэш". Хэш используется для ускорения доступа к объекту.
### HashTable<K,V>

### LinkedList<E>
Похож на `ArrayList`. Также позволяет работать с элементами по индексу.<br/>
Коллекция размазана по памяти и элементы связаны между собой ссылками.<br/>
Позволяет быстро добавлять элементы в коллекцию из разных мест, в отличии от `Arraylist`.<br/>
Но получение элемента по индексу будет выполнятся медленнее, чем у `ArrayList`<br/>
### Stack<E>
Коллекция, в которой нет произвольного доступа к элементам. Доступ есть только к верхнему элементу (положить или взять)<br/>
## Перебор элементов List
### Использование итератора
Порядок перебора элементов коллекции итератором не определен!<br/>
```java
List<String> array = new Arraylist<String>();
array.add("Костя");
array.add("Андрей");
array.add("Сергей");
Iterator<String> iterator = array.iterator();
while(iterator.hasNext()){
    String s = iterator.next();
}
```
Если бы коллекция была не типизирована, то и итератор был бы не типизирован.
### Использование конструкции "for(Тип переменная : Список)"
Ввели в java5, чем заменили перебор итератором. По механизму идентичен использованию итератора.
```java
List array = new ArrayList();
array.add(1);
array.add(2);
array.add("Сергей");
for(Object o : array){
    System.out.println(o);
}
```
### Перебор по индексу
В отличие от перебора итератором, порядок однозначно определен.
```java
List<String> array = new Arraylist<String>();
array.add("Костя");
array.add("Андрей");
array.add("Сергей");
for (int i=0; i<array.size(); i++){
    System.out.println( array.get(i) );
}
```
## Перебор элементов Map
### Используя метод entrySet
Из коллекции получаем множество пар "ключ:значение" и их перебираем итератором.
```java
Map<String, Integer> persons = new HashTable<String, Integer>();
persons.put("Сергей", 33);
persons.put("Костя", 5);
persons.put("Андрей", 37);
for(Map.Entry<String,Integer> p : persons.entrySet()){
    System.out.printf("%s %d\n", p.getKey(), p.getValue() );
}
```
### Используя ключи
```java
for(String key : persons.keySet()){
    System.out.printf("%s %d\n", key, persons.get(key) );
}
```
## Преобразования
### Коллекции в массив
```java
List<String> array = new Arraylist<String>();
array.add("Костя");
array.add("Андрей");
array.add("Сергей");
Object[] names = array.toArray();
```
### Массива в список (Не создавая копии)
```java
Object[] names = ...
List l = Arrays.asList( names );
```
При попытки добавить или удалить элементы l, будет возникать исключение. Так как будет иметь дело с тем же массивом, не создавая копии.
### Массива в список (Создавая копию)
```java
List l = new ArrayList( Arrays.asList( names ) );
```
Будет создана копия массива, представленного, как список. И в нее уже можно добавлять элементы и удалять из списка.
## Статические методы классов Collections и Arrays
### Сортировка
```java
Collections.sort(array);
```
### Сортировка по убыванию
```java
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        Integer[] numbers = new Integer[3];
        numbers[0]=Integer.parseInt(reader.readLine());
        numbers[1]=Integer.parseInt(reader.readLine());
        numbers[2]=Integer.parseInt(reader.readLine());
        reader.close();
        Arrays.sort(numbers, Collections.reverseOrder());
```
Либо
```java
        Collections.reverse(numbers);
```
### Максимальное число в коллекции
```java
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        List<Integer> numberList = new ArrayList<Integer>();
        numberList.add(Integer.parseInt(reader.readLine()));
        numberList.add(Integer.parseInt(reader.readLine()));
        numberList.add(Integer.parseInt(reader.readLine()));
        numberList.add(Integer.parseInt(reader.readLine()));
        System.out.println(Collections.max(numberList));
```