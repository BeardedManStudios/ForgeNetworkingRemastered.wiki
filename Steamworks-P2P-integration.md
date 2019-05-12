_Please note this page is a copy of the PR description that added in Steam P2P support_

## Benefits using Steam's matchmaking:

* MasterServer is no longer necessary via public/private lobby searches
* NatHolePunch is no longer necessary via Steams relay servers for users who cannot direct connect.

In order to connect to a user all we need is their Steam ID or the ID to the lobby they are hosting.

```cs
public void ConnectToLobby(CSteamID lobbyId)
{
    SteamP2PClient client = new SteamP2PClient();
    client.Connect(lobbyId);
    networkManager.Initialize(client );
}
```

Hosting a lobby requires your Steam ID, the type of lobby you want to create, and optionally a delegate for further actions (like updating lobby metadata) once it has been registered.

```cs
public void HostNewLobby(bool isPrivate)
{
    SteamP2PServer myLobby = new SteamP2PServer(5); //Max connections
    myLobby.Host(SteamManager.Me, isPrivate ? ELobbyType.k_ELobbyTypeFriendsOnly : ELobbyType.k_ELobbyTypePublic);
}
```

A list of active lobbies can be retrieved via `SteamMatchmaking:RequestLobbyList()`

See the following:
* https://github.com/rlabrecque/Steamworks.NET
* https://partner.steamgames.com/doc/api/ISteamMatchmaking#functions
* https://partner.steamgames.com/doc/api/ISteamNetworking#functions

## Where to get it
**Current** asset store version and nightly builds should include full source code instead of dlls.
You will need to add `STEAMWORKS` to the Scripting Define Symbols list in your Player settings 

![](https://docs.unity3d.com/uploads/Main/ScriptDefines.png)

See the [Platform dependent compilation's Platform custom #defines](https://docs.unity3d.com/Manual/PlatformDependentCompilation.html) section of the Unity online documentation.

### Old information or when built dlls are required:
Currently the automatic nightly builds do not include the Steam client and server and any related classes.
To use it you have to build the code from source. On how to do that please refer to the [Git Source Code (Built)](https://github.com/BeardedManStudios/ForgeNetworkingRemastered/wiki/Getting-Started) section of the Getting started guide.

Also make sure that you have the STEAMWORKS conditional compilation symbol defined in the solution.
You can do that in Visual Studio by going to the Project properties

![Imgur](https://i.imgur.com/pQAIDx0.png)

On the Properties page click on `Build` and add `STEAMWORKS;` into the Conditional compilation symbols field.

![Imgur](https://i.imgur.com/6s5TviL.png)

You will also need to switch the project to .Net 4 on the Application tab of the properties page

![Imgur](https://i.imgur.com/Rzi7Z91.png)

After this building the project following the instructions on the Getting started page should create the dlls with the necessary Steam classes.