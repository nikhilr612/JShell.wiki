>In this article we have  
1. `reader` Command  
2. `lexer` Command  
3. `write-append` Command  
4. `file-truncate` Command  
5. `delete` Command  

##`Reader` Command
This is file control command. It reads whatever, however text in the file is give. This command takes a String parameter i.e, The path of the file to be read. If the file is in The same directory as JShell.jar is then there is no need for inputting an absolute path.

Ex:
Readme.txt File(Contents) - 

```bash
Thank You For Downloading JShell

Only Linux and Windows are supported currently

Linux Users Run the .shell file.
Windows Users Run the .bat file.
```

Output -  
```bash
JShell> reader Readme.txt
Thank You For Downloading JShell

Only Linux and Windows are supported currently

Linux Users Run the .shell file.
Windows Users Run the .bat file.
JShell>
```

__*Built-In Help*__
```bash
JShell> ?help reader
Command: reader
Abbrev:  r
Params:  (file)
Description: Reads simple text from files as it is
Number of parameters: 1
file    String  The file to be read from


JShell>
```

##`Lexer` Command
Lexer command is a simple test/prototype of the reader command, no possible uses found, but is great for young DEVs to learn from the code involved. It lists every word in a text file separated by a space or `" "`

__*Built-In Help*__
```bash
JShell> ?help lexer
Command: lexer
Abbrev:  lx
Params:  (file)
Description: Reads the contents of a file and prints every word in a seperate line
Number of parameters: 1
file    String  File to be read.


JShell>
``` 

##`write-append` Command
This is a file control command. This command appends i.e, adds lines of text to a file. It takes to parameters. First the File to be appended to.  Second, the String to be appended. It will create a new file if the given file does not exist.

Ex:
```bash
JShell> write-append Test.txt Hi
File wasn't found created new file.
Done
JShell>
```

Test.txt  
```bash
Hi
```

__*Built-In Help*__
````bash
JShell> ?help write-append
Command: write-append
Abbrev:  wa
Params:  (file, text)
Description: Writes to a file if there is no file a new file will be created.
Number of parameters: 2
file    String  The file to be writeen
text    String  The text to be appended


JShell>
````

##`file-truncate` Command
This Command will completely truncate a given file i.e, it will obliterate/destroy/erase all the data in the file wothout actually deleting the main file. This Command is useful when you want to wipe data but can't delete file. Such as a self-destruct Script file.

Ex:
```bash
JShell> file-truncate Test.txt
```

Now if we try to 'reader' it this is what we'll get
```bash
JShell> r Test.txt
JShell>
```

We wont even get a blank line, cause there's  nothing in the file not even a line. Just void.

__*Built-In Help*__
```bash
JShell> ?help file-truncate
Command: file-truncate
Abbrev:  ft
Params:  (file)
Description: Truncates a file. Wipes out all data in file
Number of parameters: 1
file    String  File to be truncated.


JShell>
```

##Delete Command
This is the Delete Command and it is quite self-explanatory. It takes in one parameter the file to delete.

__*Built-In Help*__
```bash
Command: delete
Abbrev:  del
Params:  (file)
Description: Deletes Files
Number of parameters: 1
file    String  The file to be deleted


JShell>
```