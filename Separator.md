# Separator
## Interface:
```java
public interface Separator {
    String pure();
    char charS();
    String regex();
    Separator mirror();
}
```
### Methods
```java 
String pure() - basic separator.
```
```java 
char charS() - basic char separator.
```
```java 
String regex() - separator for using in regex.
```java 
Separator mirror() - Separator of another Os. Used to replace one separator with another.
``````


## Implementations
<pre>
<a href="https://github.com/viise/papka/wiki/SeparatorUnix">SeparatorUnix</a> - Separator for Unix-like OS.
</pre>
<pre>
<a href="https://github.com/viise/papka/wiki/SeparatorWin">SeparatorWin</a> - Separator for Windows OS.
</pre>

## Description
`Separator` used when growing a file tree, if need to use implementations to interact with filesystem.