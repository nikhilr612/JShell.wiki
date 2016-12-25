>In this article, we have :-     
1. JShell built-in Help service.  
2. Automatic JShell help manual/.html file generation(creation).  
3. The `?la` and `?l` commands  

##JShell built-in Help service  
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
This is a basic help output. It is quite self explanatory, yet -  
Command: Shows the command you are asking help for.
Abbrev: Short for Abbreviation, in this case `p`.  
Params: The parameters or inputs for this command, in this case p1,which is a String.  
Below the number of Parameters there is a short table in which the left side is the parameter name and the right side is the type of value the parameter accepts.  

>A String is a type of value, which consists of characters[a-z&A-Z&1-9&!-)] and starts with `"`  and ends with `"`.
Example `"Hello World"`  

##Creating JShell Manual
JShell has built in manual command which generates .html file with help for if not all,but most of the commands in JShell.  
This is the `?generate-html-help` or `?ghh` command. This command creates a list of help for all the commands and arranges them in a html(Hyper Text Markup Language) file, which can be opened by your browser. This command takes two parameters, one is  the file to save the command table(help) to and weather to include the prefixed commands like `!run-script`
