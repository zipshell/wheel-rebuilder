# Notes

## 1. TCP server

**Question:** What happens between `socket()` and `accept()`? If a client sends `PING` twice quickly, how many times does `read()` return, and what is in the buffer?

**My guess:**

- Between socket() and accept(), the socket needs to be bound to a port, and that socket needs to listen to connections from client
- If a client sends PING twice quickly, read() would still return twice, and the buffer just contains each 'PING\n'

**What actually happened:**

- We also need to set the handler for the sigchild signal so that the child process can be cleaned up (since we use process/fork())
- We also need to set the socket option before we bind it to a port
- There's no fixed number. TCP is a stream of bytes, so read() returns whatever has arrived so far. I have to keep a buffer and find the message boundaries myself. In my case, i just followed my initial guess, so I only compare the arrived message with "ping\n" without taking into consideration that it can be "ping\npi" then "ng\n"
- also interesting: the below handshake for TCP is already done by listen(), and accept() just picks up a finished connection

**How Redis does it, and what I missed:**
