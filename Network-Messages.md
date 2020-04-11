| Directory | Previous | Next |
|---|---|---|
| [[Directory]] | [[Getting Started With Alloy]] | [[Network Message Interpreters]] |

---

Network messages are the very core of Forge Networking in this latest revision.

## Creating a message and interpreter
To create a message and an interpreter automatically use the right click context menu `Create -> Forge Networking -> Network Message Script`.

![image](https://user-images.githubusercontent.com/1002223/79035863-2af14100-7b77-11ea-91ae-f5d8b358c328.png)

After you select the network message script option you will be presented with the following dialog window.

![image](https://user-images.githubusercontent.com/1002223/79035880-4e1bf080-7b77-11ea-99ce-04160d25d4b1.png)

**Message name**: This will be the C# class name for your script. The word `Message` is automatically appended to the end of the message name, so there is no need for you to type that as part of the name.

**Interpret on server**: If this checkbox is enabled, then this message is allowed to be interpreted on the server. This means if a client sends this mess age to the server, it will execute it's behavior. If you do not check this box, then the server will ignore this message if it is received.

**Interpret on client**: If this checkbox is enabled, then this message is allowed to be interpreted on the client. This means if a server sends this mess age to the client, it will execute it's behavior. If you do not check this box, then the client will ignore this message if it is received.

**Singleton Interpreter**: This is the default and probably isn't something you would want to turn off unless you are an advanced developer in need of creating new instances of this interpreter for the message to be read by. By turning this on, you will still be able to new up the class (for unit tests and any other reasons), so don't worry.

*Note about singletons: I am by no means a fan of singletons, the only singletons that make any sense are ones that contain no state and are supplied arguments to work with, basically turning them into static functions/classes.*

## How the message works
TBD

---

| Directory | Previous | Next |
|---|---|---|
| [[Directory]] | [[Getting Started With Alloy]] | [[Network Message Interpreters]] |