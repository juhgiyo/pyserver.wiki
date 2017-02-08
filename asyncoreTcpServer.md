_Read [asyncore](https://github.com/juhgiyo/pyserver/wiki/asyncoreUDP/) in prior to properly use the `pyserver`!_

In order to create TCP server object, you need first declare handler class/classes, which is/are subclass of `ITcpSocketCallback`, `ITcpServerCallback`, `IAcceptor`. The handler class/classes must override below functions:

To handle each socket packet transport, a subclass of `ITcpSocketCallback` must be implemented:

```python
# def on_newconnection(self, sock, err):
# def on_disconnect(self, sock):
# def on_received(self, sock, data):
# def on_sent(self, sock, status, data):

# Sample implementation is as below:

from pyserver.network import *

class EchoSocketHanlder(ITcpSocketCallback):
    def __init__(self):
        pass

    # called when new client connected to the server
    def on_newconnection(self, sock, err):
        print 'New connection made'

    # called when the client disconnected
    def on_disconnect(self, sock):
        print 'Client disconnected'

    # called when new packet arrived from the client
    def on_received(self, sock, data):
        print 'Received : ' + str(data)
        sock.send(data)

    # called when packet is sent
    def on_sent(self, sock, status, data):
        print 'Sent with status code (' + srt(status) + ')'
```

To handle server activities, a subclass of `ITcpServerCallback` must be implemented:

```python
# def on_started(self, server):
# def on_accepted(self, server, sock)
# def on_stopped(self, server):


# Sample implementation is as below:

from pyserver.network import *

class EchoServerHanlder(ITcpServerCallback):
    def __init__(self):
        pass

    # called when server finished the initialization and started listening
    def on_started(self, server):
        print 'The server is started'

    # called when new client accepted
    def on_accepted(self, server, sock):
        print 'New socket is accepted'

    # called when the server is stopped listening and disconnect all the clients
    def on_stopped(self, server):
        print 'The server is stopped'
```

To handle newly connected socket, a subclass of `IAcceptor` must be implemented:

```python
# def on_accept(self, server, addr):
# def get_socket_callback(self):

# Sample implementation is as below:

from pyserver.network import *

class EchoAcceptorHanlder(IAcceptor):
    def __init__(self):
        pass

    # called when new client connected
    # must return boolean : True to accept the connection otherwise reject
    def on_accept(self, server, addr):
        return True # accept always

    # called when the server accepted the client and ask for the handler
    # Must return ITcpSocketCallback object
    def get_socket_callback(self):
        return EchoSocketHanlder()
```

After creating the handler class/classes, the TCP server can be simply created as below:

```python
port = 8080
acceptor = EchoAcceptorHanlder()
server_handler = EchoServerHandler() 
bind_addr = ''  # '' if any of interface can be used, otherwise give IP address of the interface to use
              # If bindAddr is omitted, then '' is used
no_delay = True # If True, Nagle's algorithm is not used, otherwise use Nagle's Algorithm

tcp_server = AsyncoreTcpServer(port, server_handler, acceptor, bind_addr, no_delay)
```

To send the data to the all client connected:

```python
for socket in tcp_server.get_socket_list():
    socket.send('Hello There')
```

To stop the server and close all the connected clients:

```python
tcp_server.close()
```

To disconnect all the clients and keep the server running:

```python
tcp_server.shutdown_all()
```

### Using single handler object to handle every socket request

To handle every connected sockets with a single handler object then subclass of `IAcceptor` can be implemented as below:

```python
# def on_accept(self, server, addr):
# def get_socket_callback(self):

# Sample implementation is as below:

from pyserver.network import *

class EchoAcceptorHanlder(IAcceptor):
    def __init__(self):
        self.handler=EchoSocketHanlder()

    # called when new client connected
    # must return boolean : True to accept the connection otherwise reject
    def on_accept(self, server, addr):
        return True # accept always

    # called when the server accepted the client and ask for the handler
    # Must return ITcpSocketCallback object
    def get_socket_callback(self):
        return self.handler
```

This is it!

_Also see [asyncoreTcpClient](https://github.com/juhgiyo/pyserver/wiki/asyncoreTcpClient/) to find out how to create a TCP client instance!_
