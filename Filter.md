# Filter
## Interface:
```java
public interface Filter<T> {
    T apply();
}
```
### Methods
```java 
T apply() - return filter result.
```

## Implementations
```java
FilterFiles<T> - filter by files.
```
```java
FilterFilesRaw - filter by full filename.
```
```java
FilterFolders - filter by folders.
```
```java
FilterFilesUniqueNormalize<T> - filter in which duplicate files are collapsed into one file.
```
## Description
The interface `Filter` provides filtering. It differs from [`Find`](https://github.com/viise/papka/wiki/Find) in that it does not throws [`NotFoundException`](https://github.com/viise/papka/wiki/Find). It's recommended to use [`FilterFilesUniqueNormalize`](https://github.com/viise/papka/wiki/FilterFilesUniqueNormalize) on a row list of files before building folder tree. 