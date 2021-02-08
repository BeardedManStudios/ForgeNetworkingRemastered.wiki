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

TODO: Ping here is the time (in milliseconds) from the caller^ to host, or also the time added atop of that, from host back to the caller?

## Advanced Ping
To ping each player, you have to check if the client is bound, not null, etc etc  
Maybe you want to add a ping timer atop of that?  
Here is an [example](https://gist.github.com//HolyFot/39b46bfae5d3b613164adbb9970cfa90), building atop of the above!
(ctrl+f ping)

## Confirming Ping Difference
There is [this software](https://github.com/jagt/clumsy) which can simulate lag, packet drops etc etc (it's pretty neat!)  
If you test your game locally, you should have 0~1 ping.  
But using the above, you should be able to see a big difference, and hence, using the above and ping, you can simulate for all sorts of situations!