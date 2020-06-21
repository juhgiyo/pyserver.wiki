_Read [asyncore](https://github.com/juhgiyo/pyserver/wiki/asyncore/) in prior to properly use the `pyserver`!_

In order to create Multicast server object, you need first declare handler class as a subclass of `IUdpCallback`. The handler class can override below functions:

```python
# def on_started(self, server):
# def on_stopped(self, server):
# def on_received(self, server, addr, data):
# def on_sent(self, server, status, data):
# def on_join(self, server, multicast_addr):
# def on_leave(self, server, multicast_addr):

# Sample implementation is as below:

from pyserver.network import *

class EchoMulticastHanlder(IUdpCallback):
    def __init__(self):
        pass

    # called when UDP server is started
    def on_started(self, server):
        print('Multicast Server is started')

    # called when UDP server is stopped
    def on_stopped(self, server):
        print('Multicast Server is stopped')

    # called when new packet arrived
    def on_received(self, server, addr, data):
        print('Received : ' + str(data))
        # print('Received : ' + str(data.decode())) # Python3
        server.send(addr, server.port, data)

    # called when packet is sent
    def on_sent(self, server, status, data):
        print('Sent with status code (' + str(status) + ')')

    # called when joined to a multicast group
    def on_join(self, server, multicast_addr):
        print('Joined ' + multicast_addr)

    # called when left from a multicast group
    def on_leave(self, server, multicast_addr):
        print('Left ' + multicast_addr)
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
enable_loopBack = True # True enable loopback / False disable loopback
bind_addr =''       # '' if any of interface can be used, otherwise give IP address of the interface to use
                   # If bindAddr is omitted, then '' is used
multicast_server = AsyncMulticast(port, handler, ttl, enable_loopback, bind_addr)
```

To join multicast group (ex. 224.255.255.255):

```python
# - multicast address range: 224.0.0.0 - 239.255.255.255
# - linux : route add -net 224.0.0.0 netmask 240.0.0.0 dev eth0 
#          to enable multicast
multicast_server.join('224.255.255.255')
```

To leave multicast group (ex. 224.255.255.255):

```python
multicast_server.leave('224.333.444.555')
```

To send a packet to the destination multicast group of '224.333.444.555:8080':

```python
# Must join '224.255.255.255' first
# multicast_server.join('224.255.255.255')
multicast_server.send('224.255.255.255', 8080, 'Hello Guys')
# multicast_server.send('224.255.255.255', 8080, 'Hello Guys'.encode()) # Python3
```

To stop the server:

```python
multicast_server.close()
```

This is it!

_Also see [asyncUDP](https://github.com/juhgiyo/pyserver/wiki/asyncUDP/) to find out how to create a UDP server instance!_