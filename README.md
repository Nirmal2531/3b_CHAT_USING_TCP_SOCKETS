# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server
4. Send and receive the message using the send function in socket.
## PROGRAM
```
server
import socket

s = socket.socket()
s.bind(('localhost', 23456))
s.listen(1)

print("Server waiting for connection...")

c, addr = s.accept()
print("Client connected")

while True:
    msg = c.recv(1024).decode()
    print("Client:", msg)

    if msg.lower() == "exit":
        break

    reply = input("Server: ")
    c.send(reply.encode())

    if reply.lower() == "exit":
        break

c.close()
s.close()
client
import socket

s = socket.socket()
s.connect(('localhost', 23456))

while True:
    msg = input("Client: ")
    s.send(msg.encode())

    if msg.lower() == "exit":
        break

    reply = s.recv(1024).decode()
    print("Server:", reply)

    if reply.lower() == "exit":
        break

s.close()
```
## OUPUT
<img width="1917" height="1078" alt="Screenshot 2026-12-02 094445" src="https://github.com/user-attachments/assets/60a54c73-84c3-4b03-9f60-a66bc9457dde" />

## RESULT
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
