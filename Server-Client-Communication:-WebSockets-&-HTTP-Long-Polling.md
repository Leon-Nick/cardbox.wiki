### Summary

A web application's typical client-server relationship consists of the webpage sending the server one or more requests, and the server sending back a response for each request. In this way, a client can talk to the server, and the server can respond to the client. However, this is not enough for a multiplayer application; the server must be able to send a client updates immediately, instead of waiting for the client to request them. Two popular ways to achieve this are to use web sockets, or HTTP long polling.

A web socket is a two-way connection, in this case between a client and the server. Unlike the typical HTTP request/response pattern, this connection stays open between the server and client, allowing both to send and receive live data.

Unfortunately, a web socket connection can't always be established. In this case, one can simply have the client periodically ask (poll) the server for updates. If the client sends update requests often enough, HTTP polling can be used to approximate live updates.

Thankfully, instead of implementing any of this directly, the project uses the [Socket.IO](socket.io) library to manage server-client communication.

### Links

- Web Sockets and Socket.IO: <https://www.youtube.com/watch?v=1BfCnjr_Vjg>
- Guide to HTTP Long Polling: <https://javascript.info/long-polling>