The bridge is one of the main component of this architecture. It's role is to link servers to their client and setup messaging system between them. It basically abstract postMessages and also serves as a dependency injection mechanism.

The code can be found it app/bridge. It has 3 components: `client.js`, `server.js`, `smuggler.js`.

This implementation is **not** the final implementation of the bridge. This implementation can be found here: https://github.com/gaia-components/threads. The concepts are basically the same. Servers are called service and smuggler is called 'manager'. The Readme on this project is probably a lot better than this wiki page btw :-)

## the Client

`client.js` abstract the logic for a client. Creating a new client is done handily by calling `new Client(contractName)`. The client will then register itself to the smuggler and receive (to the 'connected' event) a ref to a communication channel toward the server. Once it receives this channel, it also receives the prototype to implement (see `ClientInternal.prototype.createPrototype` in `client.js`).

All this process is async, but it does not mean you cannot start to call methods on the client as soon as you have a ref to it. You can perfectly do so: these calls are recorded and will be transmitted if/when the server is available (see `RemotePrototype.prototype.invoke` in `client.js`).

All requests are wrapped into promises that will resolve once the server has finished its work.

NB: All the communication are done with BroadcastChannel.postMessage method. This cannot transmit promises, they are just wrappers around an async response. Request are identified with a unique id. Promises that wraps these requests are store in the `waitings` array. As soon as the server respond with a packet with the same uuid as a request and with a result, the corresponding promise is resolved with this value. So all call client-side would look like:

```javascript
var myClient = new Client('awesome-contract');
myClient.unleashTheAwesomeness(params)
  .then((value) => displayTheAwesome(value));
```

A client can disconnect with the disconnect() method. It unregisters itself from the smuggler and the server and stops calling them, but records all the call instead. If it is reconnected (by calling `connect`), it will send back every recorded calls. So no call is lost.

## the Server

`server.js` represents a Server. Creating a server is done by calling `new Server(contractName, version, methods)`. The server then registers itself to the smuggler and is given a list of clients (a list of channel names that can be used to communicate with a client in fact) that have previously registered for this contract. It then send the 'connected' event to every client (and they will start to make requests).

The server can be disconnected by the smuggler. The server then send a 'disconnected' even to every client.

## The smuggler

The Smuggler acts as a middleman between the Client and the Server. It listens for newly created clients and will attempt to pair it to a known service. If the requested service isn't running it will spin one up.