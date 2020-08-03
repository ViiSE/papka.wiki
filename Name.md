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
```java
NameFolderRoot - implementation for root name folder.
```
```java
NameFoldersPath - implementation for folder path from folder names.
```
```java
NamePure - implementation for filename with clearing bad chars.
```
```java
NameSystemDriveWin - implementation for name of Windows system drive.
```
## Extends
```java
Folder<T> - interface of folder.
```

## Description
`Name` exists, because all operations about files and folders do not occur without the participation of their name.