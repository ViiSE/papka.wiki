# How it works?
To understand how Papka is works, let's look at an example.
We have raw files list like this:

<pre>
/music/sound1.mp3
/music/sound2.mp3
/music/sound3.mp3
/music/opus/o1.mp3
/music/opus/o2.mp3
/doc/table.xslx
/doc/doc.docx
/doc/present.pptx
/diary
</pre>

After instantiating `Folder` and first calling one of its methods, the following occurs:

1) An instance of `Map` is created in which the key is the full name of the folder and the value is the list of files of this folder (In alphabet order).
<img src=https://user-images.githubusercontent.com/43209824/88003332-f4e53500-cb47-11ea-92b6-a5dc24fd3117.png width=30% height=30%/>

2) Folders full name split separator `/` and creates instances of `Folder`. For example, folder `/music/opus/` will turn into `/music` folder, which contains `opus` folder, i.e. `opus` is a child of `music`. Files of `music` is `sound1.mp3`, `sound2.mp3`, `sound3.mp3`, and files of `opus` is `o1.mp3` and `o2.mp3`. Thus, we get the following Java-object:
<img src=https://user-images.githubusercontent.com/43209824/88003374-10504000-cb48-11ea-9aa4-4f467033aec4.png width=60% height=60%/>