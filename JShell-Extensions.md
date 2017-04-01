Although JShell has many exciting features, it can be taken to the next level as the extension makes/will make the possibilities of JShell sky high. The sky is/will be the limit. JShell has the feature of using external commands which are currently limited to only jar files. But I surely hope to change that in the near future. But without further wasting time, let's get in to it.

## Setup
1. Download an Extension such as the SocketExtension.jar . This Extension enables us to create a server/client on our computer and connect to our friend's laptop with his computer IP. This will also work with port forwarding.  

2. Create a folder if it isn't already there called "ext"

3. Drag drop/cut paste(Whatever just get the .jar in there and..)

4. There you go, now you can just run it by `start-extension-_-win <ExtensionName>.jar` for windows

## Creating an EXTENSION
--Skip if you are not a programmer--  
Right Now the only way to make an Extension is using JAVA.
In the future as a windows exclusive I hope to add basic python too.

If you are a Java Programmer like me then,  
In you main class go ahead change you main method to look something like this

```java
public static void main(String[] args){
    if(args[0].equals("--run"){
        run();
    }
}
```

Then add a method called run and put the code you'd be putting into the main method otherwise. This `if` statement is required as JShell invokes/runs the extension this way.
Also make sure to pack you java program into a .jar file