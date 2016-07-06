_Read [asyncore](https://github.com/juhgiyo/pyserver/wiki/asyncoreUDP/) in prior to properly use the `pyserver`!_

In order to create TCP client object, you need first declare handler class as a subclass of `ITcpSocketCallback`. The handler class must override below functions:

```python
# def onNewConnection(self, sock, err):
# def onDisconnect(self, sock):
# def onReceived(self, sock, data):
# def onSent(self, sock, status, data):

# Sample implementation is as below:

from pyserver.network import *

class EchoSocketHanlder(ITcpSocketCallback):
    def __init__(self):
        pass

    # called when connected to the server
    def onNewConnection(self, sock, err):
        print 'Connected to the server'

    # called when disconnected from the server
    def onDisconnect(self, sock):
        print 'Disconnected from the server'

    # called when new packet arrived
    def onReceived(self, sock, data):
        print 'Received : '+str(data)
        sock.send(data)

    # called when packet is sent
    def onSent(self, sock, status, data):
        print 'Sent with status code ('+ srt(status)+')'
```

After creating the handler class, the TCP client can be simply created as below:

```python
hostname='111.222.333.444'
port = 8080
handler = EchoSocketHandler()
noDelay = True # If True, Nagle's algorithm is not used, otherwise use Nagle's Algorithm
tcpClient = AsyncoreTcpClient(hostname, port, handler, noDelay)
```

To send a packet to the server:

```python
tcpClient.send('Hello')
```

To disconnect or close the connection:

```python
tcpClient.close()
```

This is it!

_Also see [asyncoreTcpServer](https://github.com/juhgiyo/pyserver/wiki/asyncoreTcpServer/) to find out how to create a TCP server instance!_