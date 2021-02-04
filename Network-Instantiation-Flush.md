After creating or joining a server it is necessary to call NetworkObject.Flush on the related NetWorker.
This is to notify Forge that unity is ready and it is possible to spawn NetworkBehaviors into the scene.

The function gets automatically called by the NetworkManager when you switch scenes if "Automatic Scenes" is ticked on said NetworkManager. (This is also what happens during the default MultiplayerMenu).

_**Note:** `Flush` needs to be called on both the server and the client_

On the server:
```cssharp
        int maxAllowedClients = 32;
        UDPServer server = new UDPServer(maxAllowedClients);
        server.Connect(port:8888);
        NetworkManager.Instance.Initialize(server);
        NetworkObject.Flush(server);
```

On the client when not switching scenes, or switching scenes manually:
```cssharp
    //Networker client = new UDPClient();

    client.serverAccepted += OnAccepted;

    ...

    public void OnAccepted(NetWorker sender)
    {
        NetworkObject.Flush(sender);
    }
```

If you are manually loading new scenes then `Flush` needs to be called every time when the new scene loaded on **both the server and the client**. The easiest is to subscribe to Unity's `SceneManager.sceneLoaded` event. Optionally you could use the `NetworkManager.SceneReady` method just like it would be used when "Automatic Scenes" is turned on.

**Note:** If you have a networkObject, with turned off "Automatic Scenes" (NetworkManager) and "DontChangeScenesOnConnect" (MultiplayerMenu), and you load scenes manually, and additively, **flushing won't affect it**. So, if you assume you are going to have only 1 networkObject, on the "main scene", where you add scenes additively atop that scene, you need not bother flushing, or registering on scene events. Flushing is only for networkObjects which are marked to be created. Pending networkObjects, awaiting to be created.

### NetworkObject is null! NetworkStart() still doesn't run!
* Try turning off "Automatic Scenes" (NetworkManager) and "DontChangeScenesOnConnect" (MultiplayerMenu)
* Make sure you flush as shown above

If your networkObject is still null, the problem is likely that it exists before MultiplayerMenu has created a [server](https://github.com/BeardedManStudios/ForgeNetworkingRemastered/wiki/Server-Hosting-Code) or [client](https://github.com/BeardedManStudios/ForgeNetworkingRemastered/wiki/Client-Connecting-Code)  
Try creating it locally, after MultiplayerMenu has executed to the point you have a network, or, if you want to be certain it works, simply [Instantiate](https://github.com/BeardedManStudios/ForgeNetworkingRemastered/wiki/Network-Instantiation) your networkObject when a connection is made.