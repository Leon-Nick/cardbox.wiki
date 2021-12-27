### Summary

Socket.IO is a library for managing two-way peer-to-peer or (in our case) client-server connections. A two-way connection allows live updates to come from either the server or the client, making it ideal for live state updates in a multiplayer sandbox application. Behind the scenes, Socket.IO tries to establish a [web socket](./server-client-communication:-websockets-&-http-long-polling) connection, and uses [HTTP long polling](./server-client-communication:-websockets-&-http-long-polling) as a fallback.

### Links

- Website: <https://socket.io/>
- A Video Tutorial: <https://www.youtube.com/watch?v=1BfCnjr_Vjg>