| Directory | Previous | Next |
|---|---|---|
| [[Directory]] | [[Getting Started With Alloy]] | [[Spawning Example]] |

---

## Running the sample

Chat is about as basic as we can get for an example of networking as the only thing to worry about is sending a string across the network and when it arrives we display it in some way to the player. To start we need to tell the game that we wish to open the chat example when we host/connect.

1. Open the MultiplayerMenu scene
2. Click on ForgeMain in the hierarchy
3. In the inspector, change "Scene To Load" to be `Chat`

*This scene (Chat) can be located in the `Assets/Examples/Chat/Scenes` folder.*

We'll start by testing out the chat sample and then we'll check out the code. To do this, we first need to make sure that Unity is setup to build the project correctly.

1. Open Unity's build settings
2. Ensure that the first scene to build is set to **MultiplayerMenu**
3. Ensure that the **Chat** scene is in the build list as well
4. Make sure that "Run In Background" is set in the player settings
5. Make the application run in windowed mode (800 x 600 is good enough)

Now that you have the project all setup, you can make a build of the game. Once the build has been made, run 2 instances of the build. One will act as the server, the other will act as the client. Click the **Host** button on one instance, and click **Connect** on the other.

At this point you should see the same white box with a text input box at the bottom that says "Send". Type a message into the message box on one of the instances and click the send button. The other instance should instantly see the message (with a name next to the message). If you do the same in the other instance you will have the same result in the previous instance. Great! Now we see the messages being sent across the network, it is time to check out the code and see what all has been made in order for this example to work.

## What makes the sample work
TBD

---

| Directory | Previous | Next |
|---|---|---|
| [[Directory]] | [[Getting Started With Alloy]] | [[Spawning Example]] |