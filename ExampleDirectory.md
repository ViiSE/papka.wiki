# ExampleDirectory
```java
ExampleDirectory - test directory (papka/example).
```

## Constructors
```java
public ExampleDirectory(Directory<String> curDir, Separator separator)


Directory<String> curDir - current directory (or another Directory<T> implementation);
Separator separator - OS separator.
```

## Example
```java
Directory<String> dir = new ExampleDirectory(
        new CurrentDirectory(new SeparatorUnix()),
        new SeparatorUnix());

String dirName = dir.name();
System.out.println(dirName);
```

```
Output:
/home/viise/papka/example/
```

## Links
[Directory](https://github.com/ViiSE/papka/wiki/Directory) - implementable interface.

[Separator](https://github.com/ViiSE/papka/wiki/Separator) - constructor argument.