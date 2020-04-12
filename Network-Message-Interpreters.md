| Directory | Previous | Next |
|---|---|---|
| [[Directory]] | [[Network Messages]] | [[Message Pools]] |

---

Messages go hand-in-hand with Message Interpreters, for this, you should read up on [[Network Messages]] before reviewing this document. That being said, without an interpreter, the Message isn't exactly useful.

## Creating an interpreter
When you create any [[Network Messages]] you'll notice that the dialog box (seen below) has 3 checkboxes that are directly related to the behavior of the interpreter. When you click on the **Create** button not only will a message be created, but so will an interpreter. Where the message class will be suffixed with the word **Message**, the interpreter class will be suffixed with the word **Interpreter**.

![image](https://user-images.githubusercontent.com/1002223/79035880-4e1bf080-7b77-11ea-99ce-04160d25d4b1.png)

**Interpret on server**: If this checkbox is enabled, then this message is allowed to be interpreted on the server. This means if a client sends this message to the server, it will execute its behavior. If you do not check this box, then the server will ignore this message if it is received.

**Interpret on client**: If this checkbox is enabled, then this message is allowed to be interpreted on the client. This means if a server sends this message to the client, it will execute its behavior. If you do not check this box, then the client will ignore this message if it is received.

**Singleton Interpreter**: This is the default and probably isn't something you would want to turn off unless you are an advanced developer in need of creating new instances of this interpreter for the message to be read by. By turning this on, you will still be able to new up the class (for unit tests and any other reasons), so don't worry.

## Interpreting a message
The message interpreter will be automatically setup based on the checkboxes you selected in the dialog box. The most important thing to take note of here is the `Interpret` method.

## TBD

## Message interpreter template files
The template system in Forge Alloy is much less a system and much more a file selection and modifying it's contents. The file templates can be located in the `Assets/ForgeNetworking/Editor/Resources/ForgeNetworking/Templates` folder. As it relates to Messages, you'll see a **MessageInterpreterTemplate.txt** file and a **MessageInterpreterTemplateSingleton.txt**. Based on if you select for the interpreter to be a singleton or not will select which of the two templates to use.

---

| Directory | Previous | Next |
|---|---|---|
| [[Directory]] | [[Network Messages]] | [[Message Pools]] |