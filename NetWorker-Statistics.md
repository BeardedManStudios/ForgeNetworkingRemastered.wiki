The `NetWorker` class contains several statistics via properties that you will probably want to query in your application.

### `List<NetworkingPlayer> Players`
The list of all of the networked players. This is a wrapper around the native network socket with extra meta-data for each connection. Please note that you will need to use a `lock` to make accesses to this list thread-safe. See [[Thread Safe Player Iteration]] for more information on this topic.

Also note that the player count on clients do **NOT** include the server as a player so be sure to add it to the count yourself if needed.

### `int MaxConnections`
Maximum number of allowed connections. Should only be used in server-side code.

**Note:** The returned value will always be `0` for clients.

### `uint ServerPlayerCounter`
The internal counter for a server that monotonically increases for each new client connection. It determines the connection ID of a client. Do not confuse this counter with the player count. See `Players` property if you want to know the number of connected players.

### `ulong BandwidthIn` and `ulong BandwidthOut`
These properties contain the number of bytes that have been received and sent.
