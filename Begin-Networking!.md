JShell has multiple networking related advanced features/functionality that includes Simple Communicating server, Personalizable Server and A simple file transfer server(Coming soon).  These functionalities are people who own a broadband and those who want to quickly share information across multiple devices that are connected to the network.

> There are two ways to attain yourself a quick server  
>     1. socket-server command  
>     2. Socket Extension

#### 1.    `socket-server(port)` Command

It is highly recommended that you don't use this command as it is buggy and may be deprecated in later versions.
The usage of this method is discouraged.

```java
void socket-server(int port)
```

The above states socket-server is a command that takes one parameter i.e, the port on which the socket server is to be run. A network address is like your address and the port number is like a suite or room. If the port specified is preoccupied it will result in an exception(error). It is recommended to use ports ranging from 6000 - 9999  

Also If you are on Linux and it gives you an error while accessing port 21, then you must be a `sudo` or `root user`.  
The better thing to do is to just access another port. It's not worth the effort. 