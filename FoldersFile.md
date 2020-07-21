# FoldersFile
## Interface:
```java
public interface FoldersFile<T, V> {
    List<T> folders(V file);
}
```
### Methods
```java 
List<T> folders() - return list of file folders.
```

## Implementations
```java
FoldersFileNamePure - implementation which return list of folders name from full filename.
```
## Description
FoldersFile is necessary from generating tree folder. It allows get short filename and the short names of folders in which file is located.