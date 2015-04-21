**Skippable's networking model** is completely dependent on the style of application used: web, or Java client. It may be completely unnecessary for a small-scale Web-based application.

In the case of Java, the client and server must interact with each other to query and send data. The server is responsible for handling multiple connections, so it must be able to concurrently handle network I/O from the many clients.

On the server side, a `ServerSocket` is created to accept incoming connections, which is done in a separate `Thread`. With each new connection, a `Thread` to handle I/O with that specific connection is started. When a request to close a connection is received, the server will comply by releasing all occupied resources and stopping the `Thread` associated with that connection.

On the client side, only one `Thread` is necessary. A `Socket` object is initialized with the connection information pertaining to the server, and data can be sent and received from it.