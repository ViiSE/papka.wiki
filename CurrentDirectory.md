# CurrentDirectory
```java
CurrentDirectory - directory where the program is being executed.
```

## Constructors
```java
public CurrentDirectory(Separator separator)


Separator separator - OS separator.
```

## Example
```java
Directory<String> dir = new CurrentDirectory(new SeparatorUnix());
String dirName = dir.name();
System.out.println(dirName);
```

```
Output:
/home/viise/papka/
```

## Links
[Directory](https://github.com/ViiSE/papka/wiki/Directory) - implementable interface.

[Separator](https://github.com/ViiSE/papka/wiki/Separator) - constructor argument.