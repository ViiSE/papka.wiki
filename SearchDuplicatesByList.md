# SearchDuplicatesByList
```java
SearchDuplicatesByList<T> - search duplicates from list of files.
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

Search<List<String>, List<String> search = new SearchDuplicatesByList<>();

List<String> files = search.answer(list);
files.forEach(System.out::println);
```

```
Output:

/music/opus/opus111.mp3
```

## Links
[Search](https://github.com/ViiSE/papka/wiki/search) - implementable interface.