# FindFolders
## Interface:
```java
public interface FindFolders<T, V> extends Find<List<Folder<T>>, V> {
    List<Folder<T>> answer(V query) throws NotFoundException;
}
```
### Methods
```java 
List<Folder<T>> answer(V query) throws NotFoundException - returns the list of found folders.
```

## Implementations
```java
FindFoldersByRegex<T> - find folders by regular expression.
```
## Description
The FindFolders interface searches for a folders by a given criterion. If search did not return any result, it throws [`NotFoundException`](https://github.com/viise/papka/wiki/NotFoundException). This interface extends [`Find`](https://github.com/viise/papka/wiki/Find) interface.