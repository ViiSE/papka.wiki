# FolderPure
```java
FolderPure<T> - main implementation of interface Folder<T>.
```

## Constructors
```java
public FolderPure(String fullName, List<T> files)


String fullName - full name folder;
List<T> files - list of files.
```

```java
public FolderPure(String fullName, T... files)


String fullName - full name folder;
T... files - save varargs files.
```

```java
public FolderPure(String fullName, List<T> files, List<Folder<T>> children)


String fullName - full name folder;
List<T> files - list of files;
List<Folder<T>> children - list of children.
```

```java
public FolderPure(Name name, List<T> files)


Name name - name folder (default - NamePure);
List<T> files - list of files.
```

```java
public FolderPure(Name name, T... files)


Name name - name folder (default - NamePure);
T... files - save varargs files.
```

```java
public FolderPure(Name name, List<T> files, Folder<T>... children)


Name name - name folder (default - NamePure);
List<T> files - list of files;
T... children - save varargs children.
```


```java
public FolderPure(Name name, List<T> files, List<Folder<T>> children)


Name name - name folder (default - NamePure);
List<T> files - list of files;
List<Folder<T>> children - list of children.
```

## Example
```java
List<String> rootFiles = new ArrayList<String>() {{
            add("file1.png");
            add("file2.png");
        }};

Folder<String> child = new FolderPure<>(
        "/music",
        new ArrayList<String>() {{
            add("musicA.mp3"); }});

Folder<String> root = new FolderPure<>(
        new NameFolderRoot(),
        rootFiles,
        new ArrayList<Folder<String>>() {{
            add(child);
        }});
```

## Links
[Folder](https://github.com/ViiSE/papka/wiki/Folder) - implementable interface.