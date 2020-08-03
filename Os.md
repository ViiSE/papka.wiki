# Os
## Interface:
```java
public interface Os {
    String root();
    Separator separator();
    FoldersFile<String, String> foldersFile();
}
```
### Methods
```java 
String root() - root folder of OS.
```
```java 
Separator separator() - separator of OS.
```
```java 
FoldersFile<String, String> foldersFile() - foldersFile of OS.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/OsUnixLike">OsUnixLike</a> - Unix-like OS.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/OsWindows">OsWindows</a> - Windows OS.
</pre>

## Description
`Os` used when searching for files and folders in the file system.