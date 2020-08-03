# Search
## Interface:
```java
public interface Search<T, V> {
    T answer(V query) throws NotFoundException;
}
```
### Methods
```java 
T answer(V query) throws NotFoundException - return search result.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/SearchByContains">SearchByContains<T></a> - search by contains.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchByExt">SearchByExt<T></a> - search by extensions.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchByStartWith">SearchByStartWith<T></a> - search by start with.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchDuplicatesByList">SearchDuplicatesByList<T></a> - search duplicates from list of files.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchDuplicatesByList">SearchDuplicatesByList<T></a> - search duplicates from list of files.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchFilesByFolderNameInSystem">SearchFilesByFolderNameInSystem</a> - search files in filesystem by folder name.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchFilesByFolderNameRegex">SearchFilesByFolderNameRegex<T></a> - search files by folder name.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchFilesByFullNameRegex">SearchFilesByFullNameRegex</a> - search files by full name.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchFilesByRegex">SearchFilesByRegex</a> - search raw files in folder by regex.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchFilesByShortNameRegex">SearchFilesByShortNameRegex</a> - search files by short name.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchFilesInSystem">SearchFilesInSystem</a> - search files in filesystem.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SearchUniqueByList">SearchUniqueByList</a> - search unique from list of files.
</pre>
## Description
The `Search` interface searches for both files and folders. If search did not return any result, it throws [`NotFoundException`](https://github.com/viise/papka/wiki/NotFoundException).