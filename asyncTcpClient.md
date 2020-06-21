_Read [asyncore](https://github.com/juhgiyo/pyserver/wiki/asyncore/) in prior to properly use the `pyserver`!_

In order to create TCP client object, you need first declare handler class as a subclass of `ITcpSocketCallback`. The handler class can override below functions:

```python
# def on_newconnection(self, sock, err):
# def on_disconnect(self, sock):
# def on_received(self, sock, data):
# def on_sent(self, sock, status, data):

# Sample implementation is as below:

from pyserver.network import *

class EchoSocketHandler(ITcpSocketCallback):
    def __init__(self):
        pass

    # called when connected to the server
    def on_newconnection(self, sock, err):
        print('Connected to the server')

    # called when disconnected from the server
    def on_disconnect(self, sock):
        print('Disconnected from the server')

    # called when new packet arrived
    def on_received(self, sock, data):
        print('Received : ' + str(data))
        # print('Received : ' + str(data.decode())) # Python3 
        sock.send(data)

    # called when packet is sent
    def on_sent(self, sock, status, data):
        print('Sent with status code (' + str(status) + ')')
```

After creating the handler class, the TCP client can be simply created as below:

```python
hostname = '111.222.333.444'
port = 8080
handler = EchoSocketHandler()
no_delay = True # If True, Nagle's algorithm is not used, otherwise use Nagle's Algorithm
tcp_client = AsyncTcpClient(hostname, port, handler, no_delay)
```

To send a packet to the server:

```python
tcp_client.send('Hello')
# tcp_client.send('Hello'.encode()) # Python3
```

To disconnect or close the connection:

```python
tcp_client.close()
```

This is it!

_Also see [asyncTcpServer](https://github.com/juhgiyo/pyserver/wiki/asyncTcpServer/) to find out how to create a TCP server instance!_