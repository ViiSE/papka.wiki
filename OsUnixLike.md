# OsUnixLike
```java
OsUnixLike - Unix-like OS.
```

## Constructors
```java
No constructors.
```

## Example
```java
Os os = new OsUnixLike();
System.out.println("Root: " + os.root());
System.out.println("Separator: ");
System.out.println("\tPure: " + os.separator().pure());
System.out.println("\tChar: " + os.separator().charS());
System.out.println("\tRegex: " + os.separator().regex());
System.out.println("\tMirror: " + os.separator().mirror().getClass().getSimpleName());
System.out.println("FoldersFile: " + os.foldersFile().getClass().getSimpleName());
```

```
Output:
Root: /
Separator:
    Pure: /
    Char: /
    Regex: /
    Mirror: SeparatorWin
FoldersFile: FoldersFileName
```

## Links
[Os](https://github.com/ViiSE/papka/wiki/Os) - implementable interface.