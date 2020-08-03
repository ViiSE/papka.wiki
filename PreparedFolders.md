# PreparedFolders
## Interface:
```java
public interface PreparedFolders<T> {
    T preparation();
}
```
### Methods
```java 
T preparation() - returns prepared data for subsequent tree building.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/PreparedFoldersMapFile">PreparedFoldersMapFile</a> - Prepares folders as Map&lt;String, Folder&lt;File&gt;&gt;, where key is full folder name, and value is the folder with files.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/PreparedFoldersMapFilesRaw">PreparedFoldersMapFilesRaw</a> - Prepares folders as Map&lt;String, List&lt;File&gt;&gt;, where key is full folder name, and value is the list of folder files.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/PreparedFoldersMapFileSystem">PreparedFoldersMapFileSystem</a> - Prepares folders as Map&lt;String, Folder&lt;File&gt;&gt;, where key is full folder name, and value is the folder with files.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/PreparedFoldersMapFileWin">PreparedFoldersMapFileWin</a> - Prepares folders as Map&lt;String, Folder&lt;File&gt;&gt;, where key is full folder name, and value is the folder with files of 
                            Windows.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/PreparedFoldersMapFile">PreparedFoldersMapFile</a> - Prepares folders as Map&lt;String, Folder&lt;File&gt;&gt;, where key is full folder name, and value is the folder with files.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/PreparedFoldersMapRaw">PreparedFoldersMapRaw</a> - Prepares raw data to map [key, value]: [folder name, list of files of this folder].
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/PreparedFoldersMapText">PreparedFoldersMapText</a> - Prepares raw data to map [key, value]: [folder name, instance of Folder with list of files of this folder].
</pre>

## Description
`PreparedFolders` prepares raw files for the subsequent tree folder building. This is the first point of building a tree folder.