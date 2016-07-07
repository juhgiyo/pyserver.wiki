_Read [asyncore](https://github.com/juhgiyo/pyserver/wiki/asyncoreUDP/) in prior to properly use the `pyserver`!_

In order to create Multicast server object, you need first declare handler class as a subclass of `IUdpCallback`. The handler class can override below functions:

```python
# def onStarted(self, server):
# def onStopped(self, server):
# def onReceived(self, server, addr, data):
# def onSent(self, server, status, data):
# def onJoin(self, server, multicastAddress):
# def onLeave(self, server, multicastAddress):

# Sample implementation is as below:

from pyserver.network import *

class EchoMulticastHanlder(IUdpCallback):
    def __init__(self):
        pass

    # called when UDP server is started
    def onStarted(self, server):
        print 'Multicast Server is started'

    # called when UDP server is stopped
    def onStopped(self, server):
        print 'Multicast Server is stopped'

    # called when new packet arrived
    def onReceived(self, server, addr, data):
        print 'Received : '+str(data)
        server.send(addr, server.port, data)

    # called when packet is sent
    def onSent(self, server, status, data):
        print 'Sent with status code ('+ str(status)+')'

    # called when joined to a multicast group
    def onJoin(self, server, multicastAddress):
        print 'Joined '+ multicastAddress

    # called when left from a multicast group
    def onLeave(self, server, multicastAddress):
        print 'Left '+ multicastAddress
```

After creating the handler class, the UDP server object can be simply created as below:

```python
port = 8080
handler = EchoMulticastHanlder()
ttl = 1            #      0 - restricted to the same host
                   #      1 - restricted to the same subnet
                   #     32 - restricted to the same site
                   #     64 - restricted to the same region
                   #    128 - restricted to the same continent
                   #    255 - unrestricted in scope
enableLoopBack = True # True enable loopback / False disable loopback
bindAddr =''       # '' if any of interface can be used, otherwise give IP address of the interface to use
                   # If bindAddr is omitted, then '' is used
multicastServer = AsyncoreMulticast(port, handler, ttl, enableLoopBack, bindAddr)
```

To join multicast group (ex. 224.255.255.255):

```python
# - multicast address range: 224.0.0.0 - 239.255.255.255
# - linux : route add -net 224.0.0.0 netmask 240.0.0.0 dev eth0 
#          to enable multicast
multicastServer.join('224.255.255.255')
```

To leave multicast group (ex. 224.255.255.255):

```python
multicastServer.leave('224.333.444.555')
```

To send a packet to the destination multicast group of '224.333.444.555:8080':

```python
# Must join '224.255.255.255' first
# multicastServer.join('224.255.255.255')
multicastServer.send('224.255.255.255', 8080, 'Hello Guys')
```

To stop the server:

```python
multicastServer.close()
```

This is it!

_Also see [asyncoreUDP](https://github.com/juhgiyo/pyserver/wiki/asyncoreUDP/) to find out how to create a UDP server instance!_