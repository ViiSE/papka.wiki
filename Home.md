# Welcome to the Papka wiki!
Papka is object-oriented library for working with file tree. It can be useful, for example, when using `JavaFX` ([`TreeView`](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/TreeView.html)), or when processing a list of files coming from outside. Papka allows you to work with files and folders like java-object, with supported searching and filtering.

Papka can work with Unix like and Windows filesystems. In this case, the file object becomes an instance of [`java.io.File`](https://docs.oracle.com/javase/8/docs/api/java/io/File.html). If you working on Windows, you can choose raw files style - Unix like style or Windows style. For example, file `/home/papka/file1.txt` after processing will look like this: `File("C:\\home\\papka\\file1.txt")` (see [`FolderFileWin`](https://github.com/viise/papka/wiki/FolderFileWin)).

Using a Papka, you can search files and folders. The [`search`](https://github.com/viise/papka/tree/master/src/main/java/ru/viise/papka/search) package is responsible for this. The main interface is [`Search`](https://github.com/viise/papka/wiki/Search). You can search by extensions, search by beginning of file name, search by contains, search files and folders in filesystem by different criteria, and so on. 

Using a [`system`](https://github.com/viise/papka/tree/master/src/main/java/ru/viise/papka/system) package you can define operating system (OS) using [`OsRepository`](https://github.com/viise/papka/wiki/OsRepository) interface. You can use [`Separator`](https://github.com/viise/papka/wiki/Separator) to get the files and folders separator of different OS.

[`Directory`](https://github.com/viise/papka/wiki/Directory) interface will allow you to get the directory names you need. At the moment `Directory` has two implementations - [`CurrentDirectory`](https://github.com/viise/papka/wiki/CurrentDirectory), lets you get the current directory where the program is executing, and [`ExampleDirectory`](https://github.com/viise/papka/wiki/ExampleDirectory) - Papka's root directory for tests.

## Content
* [Home](https://github.com/viise/papka/wiki/Home)
* [How it works?](https://github.com/viise/papka/wiki/How-it-works%3F)
* [Folder](https://github.com/viise/papka/wiki/Folder)
  * [FolderPure](https://github.com/viise/papka/wiki/FolderPure)
  * [FolderText](https://github.com/viise/papka/wiki/FolderText)
  * [FolderFile](https://github.com/viise/papka/wiki/FolderFile)
  * [FolderFileWin](https://github.com/viise/papka/wiki/FolderFileWin)
* [FoldersFile](https://github.com/viise/papka/wiki/FoldersFile)
  * [FoldersFileName](https://github.com/viise/papka/wiki/FoldersFileName)
  * [FoldersFileNameWin](https://github.com/viise/papka/wiki/FoldersFileNameWin)
* [Name](https://github.com/viise/papka/wiki/Name)
  * [NameFolderRoot](https://github.com/viise/papka/wiki/NameFolderRoot)
  * [NameFoldersPath](https://github.com/viise/papka/wiki/NameFoldersPath)
  * [NamePure](https://github.com/viise/papka/wiki/NamePure)
  * [NameSystemDriveWin](https://github.com/viise/papka/wiki/NameSystemDriveWin)
* [Node](https://github.com/viise/papka/wiki/Node)
* [PreparedFolders](https://github.com/viise/papka/wiki/PreparedFolders)
  * [PreparedFoldersMapFile](https://github.com/viise/papka/wiki/PreparedFoldersMapFile)
  * [PreparedFoldersMapFilesRaw](https://github.com/viise/papka/wiki/PreparedFoldersMapFilesRaw)
  * [PreparedFoldersMapFileSystem](https://github.com/viise/papka/wiki/PreparedFoldersMapFileSystem)
  * [PreparedFoldersMapFileWin](https://github.com/viise/papka/wiki/PreparedFoldersMapFileWin)
  * [PreparedFoldersMapRaw](https://github.com/viise/papka/wiki/PreparedFoldersMapRaw)
  * [PreparedFoldersMapText](https://github.com/viise/papka/wiki/PreparedFoldersMapText)
* [TreeFolder](https://github.com/viise/papka/wiki/TreeFolder)
  * [TreeFolderPure](https://github.com/viise/papka/wiki/TreeFolderPure)
* [Filter](https://github.com/viise/papka/wiki/Filter)
  * [FilterFiles](https://github.com/viise/papka/wiki/FilterFiles)
  * [FilterFilesRaw](https://github.com/viise/papka/wiki/FilterFilesRaw)
  * [FilterFilesUniqueNormalize](https://github.com/viise/papka/wiki/FilterFilesUniqueNormalize)
  * [FilterFolders](https://github.com/viise/papka/wiki/FilterFolders)
* [Search](https://github.com/viise/papka/wiki/Search)
  * [SearchByExt](https://github.com/viise/papka/wiki/SearchByExt)
  * [SearchByStartWith](https://github.com/viise/papka/wiki/SearchByStartWith)
  * [SearchDuplicatesByList](https://github.com/viise/papka/wiki/SearchDuplicatesByList)
  * [SearchFilesByFolderNameInSystem](https://github.com/viise/papka/wiki/SearchFilesByFolderNameInSystem)
  * [SearchFilesByFolderNameRegex](https://github.com/viise/papka/wiki/SearchFilesByFolderNameRegex)
  * [SearchFilesByFullNameRegex](https://github.com/viise/papka/wiki/SearchFilesByFullNameRegex)
  * [SearchFilesByRegex](https://github.com/viise/papka/wiki/SearchFilesByRegex)
  * [SearchFilesByShortNameRegex](https://github.com/viise/papka/wiki/SearchFilesByShortNameRegex)
  * [SearchFilesInSystem](https://github.com/viise/papka/wiki/SearchFilesInSystem)
* [SearchFolder](https://github.com/viise/papka/wiki/SearchFolder)
  * [SearchFolderByFullName](https://github.com/viise/papka/wiki/SearchFolderByFullName)
  * [SearchFolderByShortName](https://github.com/viise/papka/wiki/SearchFolderByShortName)
  * [SearchFolderChildByShortName](https://github.com/viise/papka/wiki/SearchFolderChildByShortName)
  * [SearchFolderInSystem](https://github.com/viise/papka/wiki/SearchFolderInSystem)
* [SearchFolders](https://github.com/viise/papka/wiki/SearchFolders)
  * [SearchFoldersByRegex](https://github.com/viise/papka/wiki/SearchFoldersByRegex)
* [Directory](https://github.com/viise/papka/wiki/Directory)
  * [CurrentDirectory](https://github.com/viise/papka/wiki/CurrentDirectory)
  * [ExampleDirectory](https://github.com/viise/papka/wiki/ExampleDirectory)
* [Os](https://github.com/viise/papka/wiki/Os)
  * [OsUnixLike](https://github.com/viise/papka/wiki/OsUnixLike)
  * [OsWindows](https://github.com/viise/papka/wiki/OsWindows)
* Exceptions
  * [NotFoundException](https://github.com/viise/papka/wiki/NotFoundException)