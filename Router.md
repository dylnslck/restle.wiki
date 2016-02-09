# Router

A Router is the bridge between a client and a Restle app. It is responsible for creating
the necessary routes via some transport mechanism (typically HTTP), for manipulating
data using Restle's Model interface, for formatting data using a Serializer, and for
returning data to the client over the same transport mechanism (in the case of HTTP,
setting up the required headers, etc).

## API

### .connect() -> Promise

Returns a resolved promise when the router is up and running, i.e. an Express HTTP
server has initialized or a WebSocket handshake.

### .disconnect() -> Promise

Returns a resolved promise when the router has successfully disconnected, i.e. an
Express HTTP server is closed or a WebSocket connection is broken.

### .setup() -> Boolean

Performs any necessary setup. For example, this is the appropriate place to set up any HTTP routes.
