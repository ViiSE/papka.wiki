# SearchFolder
## Interface:
```java
public interface SearchFolder<T, V> extends Search<Folder<T>, V> {
    Folder<T> answer(V query) throws NotFoundException;
}
```
### Methods
```java 
Folder<T> answer(V query) throws NotFoundException - returns the found folder.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/SearchFolderByFullName">SearchFolderByFullName&lt;T&gt;</a> - find folder by full folder name.
</pre>
<pre>
<a href="https://github.com/viise/papka/SearchFolderByShortName">SearchFolderByShortName&lt;T&gt;</a> - find folder by full folder name.
</pre>
<pre>
<a href="https://github.com/viise/papka/SearchFolderChildByShortName">SearchFolderChildByShortName&lt;T&gt;</a> - find folder among children.
</pre>
<pre>
<a href="https://github.com/viise/papka/SearchFolderInSystem">SearchFolderInSystem</a> - search folder by name in system.
</pre>

## Description
The `SearchFolder` interface searches for a folder by a given criterion. If search did not return any result, it throws [`NotFoundException`](https://github.com/viise/papka/wiki/NotFoundException). This interface extends [`Search`](https://github.com/viise/papka/wiki/Search) interface.