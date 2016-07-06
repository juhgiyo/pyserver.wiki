_Read [asyncore](https://github.com/juhgiyo/pyserver/wiki/asyncoreUDP/) in prior to properly use the `pyserver`!_

In order to create UDP server object, you need first declare handler class as a subclass of `IUdpCallback`. The handler class must override below functions:

```python
# def onStarted(self, server):
# def onStopped(self, server):
# def onReceived(self, server, addr, data):
# def onSent(self, server, status, data):

# Sample implementation is as below:

from pyserver.network import *

class EchoUdpHanlder(IUdpCallback):
    def __init__(self):
        pass

    # called when UDP server is started
    def onStarted(self, server):
        print 'UDP Server is started'

    # called when UDP server is stopped
    def onStopped(self, server):
        print 'UDP Server is stopped'

    # called when new packet arrived
    def onReceived(self, server, addr, data):
        print 'Received : '+str(data)
        server.send(addr, server.port, data)

    # called when packet is sent
    def onSent(self, server, status, data):
        print 'Sent with status code ('+ srt(status)+')'
```

After creating the handler class, the UDP server object can be simply created as below:

```python
port = 8080
handler = EchoUdpHanlder()
bindAddr =''  # '' if any of interface can be used, otherwise give IP address of the interface to use
              # If bindAddr is omitted, then '' is used
udpServer = AsyncoreUDP(port, handler, bindAddr)
```

To send a packet to the destination of '222.333.444.555:8080':

```python
udpServer.send('222.333.444.555.', 8080, 'Hello There')
```

To stop the server:

```python
udpServer.close()
```

This is it!

_Also see [asyncoreMulticast](https://github.com/juhgiyo/pyserver/wiki/asyncoreMulticast/) to find out how to create a UDP Multicast server instance!_