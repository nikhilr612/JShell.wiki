This article will guide you through Making a simple Hello World Script in JShell.  
### 1. The Direct Command
First Fire up JShell by Running(Double Clicking) the Run.bat file if you chose the full version. Then you will see an interface somewhat like this

```bash
Welcome to JShell 2.0
JShell
JShell>_
```
Now type `print "HelloWorld"` and press Enter/Return
You'll soon see that in that void like window open it'll now display

```bash
C:\Tests-Folder-For-Programs\JShell>java -jar JShell.jar
Welcome to JShell 2.0
JShell
JShell>print "HelloWorld"
HelloWorld
JShell>
```

Well Great! Your first of quadrillion+ commands to the JShell!
That's all nice and done, but what if we want to print multiple texts like  

_Hi I am JShell_  
_I can read(Commands)_  
_I can execute them_  

And let's suppose you are using this shell as a quick execution program, you need to print this text twice to thrice.  
Then, it'll be quite tedious. This is why we have the script files.

We can create a script file with any extension,but for now we'll just use the `.jshell` extension.
We can create it with even notepad, but there is way we can do it right from the Shell.

Now your Shell should be ...
```bash
C:\Tests-Folder-For-Programs\JShell>java -jar JShell.jar
Welcome to JShell 2.0
JShell
JShell>print "HelloWorld"
HelloWorld
JShell>_
```

Just type `giga` in the prompt and give the argument `Script.jshell`

***

### 2. Script Files
>Script file is basically a file, which can be of any extension but recommended to be .JSHELL, that contain commands in order of execution.

Now you'd be prompted by the `giga command line` in which everything you type other than quit-giga will be appended to the file specified.  

>Giga is a built in text editor, which is highly simple, almost like a 'digital typewriter', in which we cannot erase what we have written,but can always erase the file with truncate command. This command is not recommended, use `gigaUI`.  

Now answer the giga prompt with proper command syntax as we're writing a script file which we'll be executing later.
It should be like this according to this tutorial's goals.

```bash
JShell> giga Script.jshell
JShell-giga$ print "Hi I'm JShell"
JShell-giga$ print "I can read(Commands)"
JShell-giga$ print "I can execute them"
JShell-giga$ quit-giga
JShell>

```
>Note: quit-giga ends the giga prompt.  
Now just type `!rs` or `!run-script` with parameter Script.jshell

```python
JShell> !run-script Script.jshell
JShell$ Hi I'm JShell
JShell$ I can read(Commands)
JShell$ I can execute them
JShell>
```

Hurray!Hurrah(Whatever, you get it?)! You've created your very own Script file in JShell.
There are a lot more commands to go through, and these're getting your hands dirty!

***
### Quick Summary
1. `print` Command
2. `!run-script` Command
3. Script File Making  

***  

#### Happy Shell Exploring 