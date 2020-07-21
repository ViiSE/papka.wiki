# NamePure
```java
NamePure - implementation for filename with clearing bad chars.
```

## Constructors
```java
public NamePure(String fullName)

String fullName - full filename.
```

## Example
```java
String badName = "/music/op*?\"<>|+\u0000us/opus111.mp3";
Name name = new NamePure(badName);
System.out.println("Short: " + name.shortName());
System.out.println("Full: " + name.fullName());
```

```
Output:

Short: opus111.mp3
Full: /music/opus/opus111.mp3
```


## Links
[Name](https://github.com/ViiSE/papka/wiki/Name) - implementable interface.