# TreeFolder
## Interface:
```java
public interface TreeFolder<T> {
    Folder<T> grow();
}
```
### Methods
```java 
Folder<T> grow() - returns a folder built like a tree.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/TreeFolderPure">TreeFolderPure&lt;T&gt;</a> - main implementation of the tree building algorithm.
</pre>
## Description
`TreeFolder` builds a folder tree. Recommended to use [PreparedFolders](https://www.github.com/viise/papka/wiki/PreparedFolders) and use its result to build a tree folder.