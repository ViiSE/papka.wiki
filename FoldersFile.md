# FoldersFile
## Interface:
```java
public interface FoldersFile<T, V> {
    List<T> folders(V file);
}
```
### Methods
```java 
List<T> folders(V file) - return list of file folders.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/FoldersFileName">FoldersFileName</a> - implementation which return list of folders name from full filename.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/FoldersFileNameWin">FoldersFileNameWin</a> - implementation which return list of folders name from full filename from Windows.
</pre>

## Description
`FoldersFile` is necessary from generating tree folder. It allows get short filename and the short names of folders in which file is located.