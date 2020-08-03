# NameFoldersPath
```java
NameFoldersPath - implementation for folder path from folder names.
```

## Constructors
```java
public NameFoldersPath(List<String> foldersName, Separator separator)

List<String> foldersName - list of folders name;
Separator separator - separator of folder path (default - SeparatorUnix).
```
```java
public NameFoldersPath(List<String> foldersName)

List<String> foldersName - list of folders name.
```

## Example
```java
List<String> foldersName = new ArrayList<>();
foldersName.add("/");
foldersName.add("files");
foldersName.add("music");
foldersName.add("opus");

Name fPath = new NameFoldersPath(foldersName);

System.out.println("Full folder name: " + fPath.fullName());
System.out.println("Short folder name: " + fPath.shortName());
```

```
Output:

Full folder name: /files/music/opus/
Short folder name: opus
```


## Links
[Name](https://github.com/ViiSE/papka/wiki/Name) - implementable interface.