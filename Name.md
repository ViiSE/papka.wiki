# Name
## Interface:
```java
public interface Name {
    String shortName();
    String fullName();
}
```
### Methods
```java 
String fullName() - return full name.
```
```java 
String shortName() - return short name.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/NameFolderRoot">NameFolderRoot</a> - implementation for root name folder.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/NameFoldersPath">NameFoldersPath</a> - implementation for folder path from folder names.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/NamePure">NamePure</a> - implementation for filename with clearing bad chars.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/NameSystemDriveWin">NameSystemDriveWin</a> - implementation for name of Windows system drive.
</pre>

## Extends
```java
Folder<T> - interface of folder.
```

## Description
`Name` exists, because all operations about files and folders do not occur without the participation of their name.