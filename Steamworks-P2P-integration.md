_Please note this page is a copy of the PR description that added in Steam P2P support_

Benefits using Steam's matchmaking:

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