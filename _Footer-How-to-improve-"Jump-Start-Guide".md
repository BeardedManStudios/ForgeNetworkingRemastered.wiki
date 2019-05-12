Things that can be improved on this page:
* On Introduction there is "When the sphere is collided with a player, it is destroyed and we add a point to the player who touched the sphere." -> However, this isn't done. No score is registered. However, I don't think its that easy to put it (aka just an RPC with 1 int counter variable), because GameBall's OnCollisionEnter() needs to be tweaked heavily.  
Suggestion: Either remove "When the sphere is collided with a player, it is destroyed and we add a point to the player who touched the sphere." or implement a proper score system

* StartTrigger's Update() is super horrible to look at. There should be a more elegant way to register and destroy the trigger, instead of this, because right now it is simply put - bad practice.

* Importing Unity's Standard Assets, for just an "WASD" implementation is not worth. An entire section is put there, atop with being super slow in implementation (downloading + importing all the assets, just for 1 prefab) and the reader has no idea what an FPSController does in-code. Not to mention if he goes to read it, he will get more confused since it is more than just an "WASD" implementation, and the coding convention is different than this project's
Hence, the suggestion is this: Make a script to replace it that has simple WASD movement using
```csharp
Vector3 inputMovement = Input.GetAxis("Horizontal","Vertical", 0);
```
and 
```csharp
networkObject.position = transform.position
```
and ofc for jumping
```csharp
if (Input.GetKeyDown(Keycode.Space))
localRigidbody.AddForce (whatever number fits here to not go out of bounds);
```