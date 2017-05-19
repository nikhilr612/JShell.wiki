>In this article, we have :-     
1. JShell built-in Help service.  
2. Automatic JShell help manual/.html file generation(creation).  
3. The `?la` and `?l` commands  

## JShell built-in Help service  
JShell has quite the built-in help service, which can be accessed by the main prompt. All we need to type `help` and we get a basic help message, saying be more specific. 

IF you are here after the Hello World Tutorial, you should know what the print command is. Let's take some help for that.
Just type `?help print` at the main console and you should get an output similar to this  

```bash
JShell> ?help print
Command: print
Abbrev:  p
Params:  (p1)
Description: Outputs text to screen
Number of parameters: 1
p1      String


JShell>
```
This is a basic help output. It is quite self-explanatory, yet -  
Command: Shows the command you are asking help for.
Abbrev: Short for Abbreviation, in this case `p`.  
Params: The parameters or inputs for this command, in this case p1, which is a String.  
Below the number of Parameters there is a short table in which the left side is the parameter name and the right side is the type of value the parameter accepts.  

>A String is a type of value, which consists of characters[a-z&A-Z&1-9&!-)] and starts with `"`  and ends with `"`.
Example `"Hello World"`  

## Creating JShell Manual
JShell has built in manual command which generates .html file with help for if not all, but most of the commands in JShell.  
This is the `?generate-html-help` or `?ghh` command. This command creates a list of help for all the commands and arranges them in a html(Hyper Text Markup Language) file, which can be opened by your browser. This command takes two parameters, one is  the file to save the command table(help) to and weather to include the prefixed commands like `!run-script`  

_The built-in Help for Generate HTML Help_

```bash
JShell> ?help ?ghh
Command: ?generate-HTML-help
Abbrev:  ?ghh
Params:  (file-name, include-prefixed)
Description: Generates an HTML file with command descriptions.
(Similar to output of ?list, but in HTML format).
Number of parameters: 2
file-name       String  Path to the file to save the table to.
include-prefixed        boolean Whether to include commands with prefix (usually system or advanced functionality).


JShell>
```

### `?list` and `?list-all` Commands
Everyone is not a Super Computer or a Computer to be specific, neither are we hard drives and sometimes we forget the commands, I know you can look it up here,but when there's no internet?  
You can ask help from the `list` brothers(commands)  
The `?list` or `?l` command takes one parameter i.e, the starting letter or more likely String of the commands it will search for.  
Ex:  
```bash
JShell> ?list c
abbrev  name    params
cls     clear   ()
cw      create-window   (title, width, height, visibility)
cwd     current-working-directory       ()
c       copy    (file, copyfile)
-/      com     (p1)
JShell>
```

The `?list-all` or `?la` command takes no parameters and lists all the available commands.