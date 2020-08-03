# FoldersFileNameWin
```java
FoldersFileNameWin - implementation which return list of folders name from full filename from Windows.
```

## Constructors
```java
public FoldersFileNameWin(Separator separator)

Separator - separator of full filename.
```

## Example
```java
Separator separator = new SeparatorWin();
FoldersFile<String, String> foldersFile = new FoldersFileNameWin(separator);

String filename = "C:\\music\\classic\\chopin.mp3";

List<String> foldersName = foldersFile.folders(filename);
foldersName.forEach(System.out::println);
```
```
Output:

/
C:
music
classic
```

## Links
[FoldersFile](https://github.com/ViiSE/papka/wiki/FoldersFile) - implementable interface.
[Separator](https://github.com/ViiSE/papka/wiki/Separator) - constructor value.