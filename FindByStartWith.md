# FindByStartWith
```java
FindByStartWith<T> - find by start with.
```

## Constructors
```java
public FindByExt(Find<T, String> find)


Find<T, String> find - find by files.
```

## Example
```java
List<String> rootFiles = new ArrayList<>();
rootFiles.add("root1.png");
rootFiles.add("root2.pdf");
rootFiles.add("root12.txt");
rootFiles.add("root4.pdf");
rootFiles.add("root5.txt");

Folder<String> root = new FolderPure<>(
        new NameFolderRoot(),
        rootFiles);

find = new FindByStartWith<>(
        new FindFilesByRegex(root, false));
List<String> files = find.answer("root1");
files.forEach(System.out::println);
```

```
Output:

root1.png
root12.txt
```

## Links
[Find](https://github.com/ViiSE/papka/wiki/Find) - implementable interface.