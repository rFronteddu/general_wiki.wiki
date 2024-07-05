Long-Polling, WebSockets, and Server-Sent Events are popular communication protocols between a client like a web browser and a web server.

A standard HTTP web requests looks like:
* Client opens a connection and requests data from the server
* The server calculates the response
* The server sends the response back to the client on the opened request

## Ajax Polling
Most AJAX applications have the client repeatedly poll a server for data. This creates extra overhead even if there is no data change.

## HTTP Long-Polling
The server does not reply until it his ready. This technique is sometimes referred to as Hanging GET. These calls still have a timeout