# SeparatorUnix
```java
SeparatorUnix - Separator for Unix-like OS.
```

## Constructors
```java
No constructors.
```

## Example
```java
Separator separator = new SeparatorUnix();
System.out.println("Pure: " + os.separator().pure());
System.out.println("Char: " + os.separator().charS());
System.out.println("Regex: " + os.separator().regex());
System.out.println("Mirror: " + os.separator().mirror().getClass().getSimpleName());
```

```
Output:
Pure: /
Char: /
Regex: /
Mirror: SeparatorWin
```

## Links
[Separator](https://github.com/ViiSE/papka/wiki/Separator) - implementable interface.