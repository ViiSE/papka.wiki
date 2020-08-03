# Directory
## Interface:
```java
public interface Directory<T> {
    T name();
}
```
### Methods
```java 
T name() - return name of this directory.
```

## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/CurrentDirectory">CurrentDirectory</a> - directory where the program is being executed.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/ExampleDirectory">ExampleDirectory</a> - test directory (<a href="https://github.com/viise/papka/tree/master/example">papka/example</a>).
</pre>

## Description
`Directory` allows you to get the name of the required directory and use it to form a further file name, searching, and so on.