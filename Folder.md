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
<pre>
<a href="https://github.com/viise/papka/wiki/FolderPure">FolderPure&lt;T&gt;</a> - main implementation.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/FolderText">FolderText</a> - implementation to create a folder from a raw list of files (raw full filename list).
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/FolderFile">FolderFile</a> - implementation to create a folder with java.io.File files from a 
raw list of files from unix-like system (raw full filename list).
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/FolderFileWin">FolderFileWin</a> - implementation to create a folder with java.io.File files 
from a raw list of files from Windows (raw full filename list).
</pre>
## Description
Folder contains files and children. Children is another Folder, which can be obtained with `children()` method from `Node` interface, or can be reached with `travel()` method.

Files in Folder interface is generic type. For example, implementation [`FolderText`](https://github.com/viise/papka/FolderText) has type String for files, i.e. files in FolderText is a short filename.

Folder extends interface [`Node<T>`](https://github.com/viise/papka/Node) and [`Name`](https://github.com/viise/papka/Name).