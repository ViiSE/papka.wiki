# Folder
## Interface:
```java
public interface Folder<T> extends Node<Folder<T>>, Name {
    List<T> files();
    void travel(Consumer<? super Folder<T>> folder);
}
```
### Methods
```java 
List<T> files() - return list of files folder.
```
```java 
void travel(Consumer<? super Folder<T>> folder) - traversal of the file tree, starting at the root. 
```

## Implementations
```java
FolderPure<T> - main implementation.
```
```java
FolderRawText - implementation to create a folder from a raw list of files (raw full filename list).
```
## Description
Folder contains files and children. Children is another Folder, which can be obtained with `children()` method from `Node` interface, or can be reached with `travel()` method.

Files in Folder interface is generic type. For example, implementation [`FolderRawText`](https://github.com/viise/papka/FolderRawText) has type String for files, i.e. files in FolderRawText is a short filename.

Folder extends interface [`Node<T>`](https://github.com/viise/papka/Node) and [`Name`](https://github.com/viise/papka/Name).