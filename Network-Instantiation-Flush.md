After creating or joining a server it is necessary to call NetworkObject.Flush on the related NetWorker.
This is to notify Forge that unity is ready and it is possible to spawn NetworkBehaviors into the scene.

The function gets automatically called by the NetworkManager when you switch scenes if "Automatic Scenes" is ticked on said NetworkManager. (This is also what happens during the default MultiplayerMenu).


Server Example:
```cssharp
        int maxAllowedClients = 32;
        UDPServer server = new UDPServer(maxAllowedClients);
        server.Connect(port:8888);
        NetworkManager.Instance.Initialize(server);
        NetworkObject.Flush(server);
```

Client Example:
```cssharp
    public void OnAccepted(NetWorker sender)
    {
        NetworkObject.Flush(sender);
    }
```
