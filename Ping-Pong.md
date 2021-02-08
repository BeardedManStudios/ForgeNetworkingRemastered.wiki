**Ping** measures the round-trip time for messages sent from the originating host to a destination computer that are echoed back to the source.
You probably want to be able to see your Ping in the game. Show it to the player, or use it for the game's mechanics.

First of all, with a networkObject (make sure it is not null!), access the Networker, and register to the `onPingPong` event!
```
networkObject.Networker.onPingPong += OnPingPong;


public void OnPingPong(double ping, NetWorker player)
{
    Debug.Log("Ping: " + (int) ping);
}
```

And somewhere, call Ping()!

`networkObject.Networker.Ping();`

## Advanced Ping
To ping each player, you have to check if the client is bound, not null, etc etc  
Maybe you want to add a ping timer atop of that?  
Here is an [example](https://gist.github.com//HolyFot/39b46bfae5d3b613164adbb9970cfa90), building atop of the above!
(ctrl+f ping)

## Fluctuating Ping
Locally testing your game, you should have 0 ping.
There are 2 ways to simulate different pings
1. [Forge's Internal Functions](https://github.com/BeardedManStudios/ForgeNetworkingRemastered/wiki/Throttling-Network-Internal)
2. [This software](https://github.com/jagt/clumsy) which can simulate lag, packet drops etc etc (it's pretty neat!)  