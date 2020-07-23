# Find
## Interface:
```java
public interface Find<T, V> {
    T answer(V query) throws NotFoundException;
}
```
### Methods
```java 
T answer(V query) throws NotFoundException - return search result.
```

## Implementations
```java
FindByExt<T> - find by file extensions.
```
```java
FindByStartWith<T> - find by start with.
```
```java
FindDuplicatesByList<T> - find duplicates from list of files.
```
```java
FindFilesByFolderNameRegex<T> - find files belonging to a folder by its name.
```
```java
FindFilesByRegex - find raw files in folder by regex.
```
```java
FindUniqueByList - find unique from list of files.
```
## Description
The Find interface searches for both files and folders. If search did not return any result, it throws [`NotFoundException`](https://github.com/viise/papka/wiki/NotFoundException).