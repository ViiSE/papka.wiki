# FindFolder
## Interface:
```java
public interface FindFolder<T, V> extends Find<Folder<T>, V> {
    Folder<T> answer(V query) throws NotFoundException;
}
```
### Methods
```java 
Folder<T> answer(V query) throws NotFoundException - returns the found folder.
```

## Implementations
```java
FindFolderByFullName<T> - find folder by full folder name.
```
```java
FindFolderByShortName<T> - find folder by short folder name.
```
```java
FindFolderChildByShortName<T> - find folder among children.
```
## Description
The FindFolder interface searches for a folder by a given criterion. If search did not return any result, it throws [`NotFoundException`](https://github.com/viise/papka/wiki/NotFoundException). This interface extends [`Find`](https://github.com/viise/papka/wiki/Find) interface.