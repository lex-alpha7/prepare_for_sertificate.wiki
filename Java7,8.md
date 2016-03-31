# Java7,8
## Кратко:
* try-with-resources Statement
* Path
 * getFileName()
 * getRoot()
 * for (Path element : testFilePath)
 * toUri()
 * toAbsolutePath()
 * normalize()
* Files
 * Files.isSameFile(path1, path2)
 * Files.exists(path, LinkOption.NOFOLLOW_LINKS)
 * Files.isDirectory(path, LinkOption.NOFOLLOW_LINKS)
 * Files.isReadable(path), Files.isWritable(path), Files.isExecutable(path)
 * Files.getAttribute(path, "creationTime"), Files.getAttribute(path, "lastModifiedTime", LinkOption.NOFOLLOW_LINKS)
 * Files.copy(pathSource, pathDestination). если существует, java.nio.file.FileAlreadyExistsException
 * Files.move(pathSource, pathDestination, StandardCopyOption.REPLACE_EXISTING)
 * Files.delete(pathSource) Если каталог не пустой DirectoryNotEmptyException и NoSuchFileException, если не существет
 * Files.walkFileTree(pathSource, new MyFileVisitor())
 * watchService = path.getFileSystem().newWatchService()
* Lambda
 * (String firstStr, String secondStr) -> Integer.compare(firstStr.length(),secondStr.length())
 * () -> { for (int i = 0; i < 1000; i++) doWork(); }
 * (String firstStr, String secondStr) -> {
    if (firstStr.length() < secondStr.length()) return -1;
    else if (firstStr.length() > secondStr.length()) return 1;
    else return 0;
}
 * (final String var) -> ...
 * (@NonNull String var) -> ...
 * @FunctionalInterface
 * button.setOnAction(System.out::println); из button.setOnAction(event -> System.out.println(event));
 * Arrays.sort(strs, String::compareToIgnoreCase)
 * Stream<Button> stream = strs.stream().map(Button::new);
* Метод по умолчанию
 * interface Person {
    long getId();
    default String getFirstName() { return "Jack"; }
}
* stream
 * Создание
  * someCollection.stream()
  * Stream.of("a1", "a2", "a3");
  * Arrays.stream(array);
  * Stream.builder().add("a1").add("a2").add("a3").build()
  * collection.parallelStream();
 * Конвейерных методы
  * filter
  * skip
  * distinct без дубликатов
  * map преобразует
  * limit ограничивает выборку
  * sorted
  * mapToInt, mapToDouble, mapToLong Маппинг в стрим примитивных типов
 * Терминальные методы
  * findFirst
  * findAny
  * collect Представляет в виде указанной коллекции
  * count
  * anyMatch Если переданное условие true хотя бы для одного
  * noneMatch, allMatch
  * min Возвращает минимальный элемент по полученному на вход компаратору
  * max
  * forEach
  * reduce Возвращение одного значения полученного по вычислинею
 

## The try-with-resources Statement
```java
static String readFirstLineFromFile(String path) throws IOException {
  try (BufferedReader br = new BufferedReader(new FileReader(path))) {
    return br.readLine();
  }
}
```
## nio
### Path
```java
    public static void main(String[] args) { 
         
        // Cоздание объекта Path через вызов статического метода get() класса Paths 
        Path testFilePath = Paths.get("/home/heorhi/testfile.txt"); 
         
        //Пример строки создания объекта Path пути для запуска в Windows 
        //Path testFilePath = Paths.get("D:\\test\\testfile.txt"); 
 
        //Вывод инормации о файле 
        System.out.println("Printing file information: "); 
        System.out.println("\t file name: " + testFilePath.getFileName()); 
        System.out.println("\t root of the path: " + testFilePath.getRoot()); 
        System.out.println("\t parent of the target: " 
                + testFilePath.getParent()); 
 
        //Вывод элементов пути 
        System.out.println("Printing elements of the path: "); 
        for (Path element : testFilePath) { 
            System.out.println("\t path element: " + element); 
        } 
    } 
```
```
Printing file information:  
     file name: testfile.txt 
     root of the path: / 
     parent of the target: /home/heorhi 
Printing elements of the path:  
     path element: home 
     path element: heorhi 
     path element: testfile.txt 
```
```java
    public static void main(String[] args) throws IOException { 
        Path testFilePath = Paths.get("./Test"); 
         
        //Пример строки пути для запуска в Windows 
        //Path testFilePath = Paths.get(".\\Test"); 
         
        System.out.println("The file name is: " + testFilePath.getFileName()); 
        System.out.println("It's URI is: " + testFilePath.toUri()); 
        System.out.println("It's absolute path is: " 
                + testFilePath.toAbsolutePath()); 
        System.out.println("It's normalized path is: " 
                + testFilePath.normalize()); 
 
        //Получение другого объекта строки по нормализованному относительному пути 
        Path testPathNormalized = Paths 
                .get(testFilePath.normalize().toString()); 
        System.out.println("It's normalized absolute path is: " 
                + testPathNormalized.toAbsolutePath()); 
        System.out.println("It's normalized real path is: " 
                + testFilePath.toRealPath(LinkOption.NOFOLLOW_LINKS)); 
    } 
```
```
The file name is: Test 
It's URI is: file:///home/heorhi/workspace/OCPJP/./Test 
It's absolute path is: /home/heorhi/workspace/OCPJP/./Test 
It's normalized path is: Test 
It's normalized absolute path is: /home/heorhi/workspace/OCPJP/Test 
Exception in thread "main" java.nio.file.NoSuchFileException: /home/heorhi/workspace/OCPJP/Test 
    at sun.nio.fs.UnixException.translateToIOException(UnixException.java:86) 
    at sun.nio.fs.UnixException.rethrowAsIOException(UnixException.java:102) 
    at sun.nio.fs.UnixException.rethrowAsIOException(UnixException.java:107) 
    at sun.nio.fs.UnixPath.toRealPath(UnixPath.java:876) 
    at test.Test2.main(Test2.java:23) 
```
```java
    public static void main(String[] args) { 
        Path path1 = Paths.get("Test"); 
        Path path2 = Paths.get("/home/heorhi/workspace/OCPJP/Test"); 
        System.out.println("(path1.compareTo(path2) == 0) is: " 
                + (path1.compareTo(path2) == 0)); 
        System.out.println("path1.equals(path2) is: " + path1.equals(path2)); 
        System.out.println("path2.equals(path1.toAbsolutePath()) is " 
                + path2.equals(path1.toAbsolutePath())); 
         
        System.out.println(path1.toAbsolutePath()); 
    } 
```
```
(path1.compareTo(path2) == 0) is: false 
path1.equals(path2) is: false 
path2.equals(path1.toAbsolutePath()) is true 
/home/heorhi/workspace/OCPJP/Test 
```
## Files
```
    public static void main(String[] args) throws IOException { 
        Path path1 = Paths.get("Test"); 
        Path path2 = Paths.get("/home/heorhi/workspace/OCPJP/Test"); 
 
        System.out.println("Files.isSameFile(path1, path2) is: " 
                + Files.isSameFile(path1, path2)); 
    } 
```
```
Files.isSameFile(path1, path2) is: true 
```
```java
    public static void main(String[] args) { 
        //Проверка для файла 
        Path path = Paths.get("/home/heorhi/workspace/OCPJP/src/test/Test5.java"); 
         
        //Проверка для дериктории 
        //Path path = Paths.get("/home/heorhi/workspace/OCPJP/src/test"); 
         
        if (Files.exists(path, LinkOption.NOFOLLOW_LINKS)) { 
            System.out.println("The file/directory " + path.getFileName() 
                    + " exists"); 
            if (Files.isDirectory(path, LinkOption.NOFOLLOW_LINKS)) { 
                System.out.println(path.getFileName() + " is a directory"); 
            } else { 
                System.out.println(path.getFileName() + " is a file"); 
            } 
        } else { 
            System.out.println("The file/directory " + path.getFileName() + " does not exist"); 
        } 
    } 
```
```
The file/directory Test5.java exists 
Test5.java is a file 
```
```java
    public static void main(String[] args) { 
        Path path = Paths.get("Вставьте сюда путь к какому-либо файлу"); 
        System.out.printf("Readable: %b, Writable: %b, Executable: %b ", 
                Files.isReadable(path), Files.isWritable(path), 
                Files.isExecutable(path)); 
    } 
```
