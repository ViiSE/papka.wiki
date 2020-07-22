# FindDuplicatesByList
```java
FindDuplicatesByList<T> - find duplicates from list of files.
```

## Constructors
```java
No constructors.
```

## Example
```java
List<String> filesWithDuplicates = new ArrayList<String>() {{
    add("/music/opus/opus111.mp3");
    add("/music/opus/opus109.mp3");
    add("/music/opus/opus111.mp3");
}};

List<String> files = find.answer(list);
files.forEach(System.out::println);
```

```
Output:

/music/opus/opus111.mp3
```

## Links
[Find](https://github.com/ViiSE/papka/wiki/Find) - implementable interface.