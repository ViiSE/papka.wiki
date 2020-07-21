# FolderRawText
```java
FolderRawText - implementation to create a folder from a raw list of files (raw full filename list).
```

## Constructors
```java
public FolderRawText(List<String> rawFiles)


List<String> rawFiles - list of full file names.
```

```java
public FolderRawText(String... rawFiles)


String... rawFiles - save varargs of full file names.
```

```java
public FolderRawText(Name name, String... rawFiles)


Name name - folder name;
String... rawFiles - save varargs full file names.
```

```java
public FolderRawText(Name name, List<String> rawFiles)


Name name - folder name;
List<String> rawFiles - list of full file names.
```

```java
public FolderRawText(Name name, TreeFolder<String> trFolder)


Name name - folder name;
TreeFolder<String> trFolder - for building tree folder from full file names.
```

## Example
```java
Folder<String> folders = new FolderRawText(
                "/root124",
                "/root1.png",
                "/root2.png",
                "/root3.png");
```

## Links
[Folder](https://github.com/ViiSE/papka/wiki/Folder) - implementable interface.