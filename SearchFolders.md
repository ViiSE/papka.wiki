# SearchFolders
## Interface:
```java
public interface SearchFolders<T, V> extends Search<List<Folder<T>>, V> {
    List<Folder<T>> answer(V query) throws NotFoundException;
}
```
### Methods
```java 
List<Folder<T>> answer(V query) throws NotFoundException - returns the list of found folders.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/SearchFoldersByRegex">SearchFoldersByRegex&lt;T&gt;</a> - search folders by regular expression.
</pre>
## Description
The `SearchFolders` interface searches for a folders by a given criterion. If search did not return any result, it throws [`NotFoundException`](https://github.com/viise/papka/wiki/NotFoundException). This interface extends [`Search`](https://github.com/viise/papka/wiki/Search) interface.