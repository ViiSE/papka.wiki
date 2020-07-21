# FoldersFileName
```java
FoldersFileName - implementation which return list of folders name from full filename.
```

## Constructors
```java
No constructors.
```

## Example
```java
String filename = "/music/classic/chopin.mp3";
FoldersFile<String, String> foldersFile = new FoldersFileName();
List<String> folders = foldersFile.folders(filename);
folders.foreach(System.out::println);
```
```
Output:

/
music
classic
```

## Links
[FoldersFile](https://github.com/ViiSE/papka/wiki/FoldersFile) - implementable interface.