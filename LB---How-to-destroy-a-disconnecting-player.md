So you have a player and you want him to destroy himself when he disconnects hmm? 

Go to that player's script and inside of the update function input the following code

`
if (networkObject.Owner.Disconnected)
        {
            networkObject.Destroy();
        }
`

Make sure that when you enter this that everyone can run this code and there isn't any pesky returns.
@!LordBailey on discord if you need help.