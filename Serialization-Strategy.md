| Directory | Previous | Next |
|---|---|---|
| [[Directory]] | [[Message Pools]] | [[Engine Facade]] |

---

The serialization strategy is a way of being able to describe how to serialize any type to a `byte[]` and back from a `byte[]` back to it's type. There are plenty of standard C# ways to do this kind of thing; however, we often want to use the minimal amount of bandwidth to send the same information which can be re-constructed on the other side of the network. For this, the serialization strategy allows you to swap and add new ways of serializing specific types to a `byte[]`.

## TBD

---

| Directory | Previous | Next |
|---|---|---|
| [[Directory]] | [[Message Pools]] | [[Engine Facade]] |