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
```java
PreparedFoldersMapFile - Prepares folders as Map<String, Folder<File>>, where key is full folder name, and value 
is the folder with files.
```
```java
PreparedFoldersMapFilesRaw - Prepares folders as Map<String, List<File>>, where key is full folder name, and value is the list of folder files.
```
```java
PreparedFoldersMapFileSystem - Prepares folders as Map<String, Folder<File>>, where key is full folder name, and value is the folder with files.
```
```java
PreparedFoldersMapFileWin - Prepares folders as Map<String, Folder<File>>, where key is full folder name, and value is the folder with files of Windows.
```
```java
PreparedFoldersMapFile - Prepares folders as Map<String, Folder<File>>, where key is full folder name, and value is the folder with files.
```
```java
PreparedFoldersMapRaw - Prepares raw data to map [key, value]: [folder name, list of files of this folder].
```
```java
PreparedFoldersMapText - Prepares raw data to map [key, value]: [folder name, instance of Folder with list of files of this folder].
```
## Description
`PreparedFolders` prepares raw files for the subsequent tree folder building. This is the first point of building a tree folder.