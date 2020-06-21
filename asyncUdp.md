_Read [asyncore](https://github.com/juhgiyo/pyserver/wiki/asyncore/) in prior to properly use the `pyserver`!_

In order to create UDP server object, you need first declare handler class as a subclass of `IUdpCallback`. The handler class can override below functions:

```python
# def on_started(self, server):
# def on_stopped(self, server):
# def on_received(self, server, addr, data):
# def on_sent(self, server, status, data):

# Sample implementation is as below:

from pyserver.network import *

class EchoUdpHanlder(IUdpCallback):
    def __init__(self):
        pass

    # called when UDP server is started
    def on_started(self, server):
        print('UDP Server is started')

    # called when UDP server is stopped
    def on_stopped(self, server):
        print('UDP Server is stopped')

    # called when new packet arrived
    def on_received(self, server, addr, data):
        print('Received : ' + str(data))
        # print('Received : ' + str(data.decode())) # Python3
        server.send(addr, server.port, data)

    # called when packet is sent
    def on_sent(self, server, status, data):
        print('Sent with status code (' + srt(status) + ')')
```

After creating the handler class, the UDP server object can be simply created as below:

```python
port = 8080
handler = EchoUdpHanlder()
bind_addr =''  # '' if any of interface can be used, otherwise give IP address of the interface to use
              # If bindAddr is omitted, then '' is used
udp_server = AsyncUDP(port, handler, bind_addr)
```

To send a packet to the destination of '222.333.444.555:8080':

```python
udp_server.send('222.333.444.555.', 8080, 'Hello There')
# udp_server.send('222.333.444.555.', 8080, 'Hello There'.encode()) # Python3
```

To stop the server:

```python
udp_server.close()
```

This is it!

_Also see [asyncMulticast](https://github.com/juhgiyo/pyserver/wiki/asyncMulticast/) to find out how to create a UDP Multicast server instance!_