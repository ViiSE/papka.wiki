# FindByExt
```java
FindByExt<T> - find by file extension.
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
rootFiles.add("root3.txt");
rootFiles.add("root4.pdf");
rootFiles.add("root5.txt");

Folder<String> root = new FolderPure<>(
        new NameFolderRoot(),
        rootFiles);

find = new FindByExt<>(
        new FindFilesByRegex(root, false));
List<String> files = find.answer(".txt");
files.forEach(System.out::println);
```

```
Output:

root3.txt
root5.txt
```

## Links
[Find](https://github.com/ViiSE/papka/wiki/Find) - implementable interface.