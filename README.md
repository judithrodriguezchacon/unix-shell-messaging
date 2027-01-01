# Restricted Shell with Inter-Process Messaging

Hi! This is one of my projects from CSCI210: Systems Programming class instructed by Dr. Tolga Can at Colorado School of Mines.

In this project, I implemented a C-based Linux shell that executes a fixed set of commands and allows users to message each other across terminals. A central server routes messages through named pipes (FIFOs).

```
rsh (user1) --serverFIFO--> server --user2 FIFO--> rsh (user2)
```

### What I implemented
- **Sending (`rsh.c`):** the sendmsg command, which parses the input and writes a message struct to the server's FIFO
- **Receiving (`rsh.c`):** a POSIX thread that listens for messages while the shell keeps accepting commands
- **Routing (`server.c`):** reading each request and forwarding it to the target user's FIFO
  
The command loop, message struct, and server setup came from the starter code.


**See it working!**
<img width="1504" height="480" alt="example fixed shell" src="https://github.com/user-attachments/assets/d03c32f7-c657-4d89-92cc-9c6e13f565b4" />
