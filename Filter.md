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
<pre>
<a href="https://github.com/viise/papka/wiki/FilterFiles">FilterFiles&lt;T&gt;</a> - filter by files.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/FilterFilesRaw">FilterFilesRaw</a> - filter by full filename.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/FilterFolders">FilterFolders</a> - filter by folders.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/FilterFilesUniqueNormalize">FilterFilesUniqueNormalize&lt;T&gt;</a> - filter in which duplicate files are collapsed into one file.
</pre>

## Description
The interface `Filter` provides filtering. It differs from [`Find`](https://github.com/viise/papka/wiki/Find) in that it does not throws [`NotFoundException`](https://github.com/viise/papka/wiki/Find). It's recommended to use [`FilterFilesUniqueNormalize`](https://github.com/viise/papka/wiki/FilterFilesUniqueNormalize) on a row list of files before building folder tree. 