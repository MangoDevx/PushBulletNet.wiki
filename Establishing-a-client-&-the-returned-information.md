How to establish the client:
----
Establishing a client is rather easy.
```cs
PushBullientClient client = new PushBulletClient("YourAPIToken");
```
"YourAPIToken" can be found under your profile settings on PushBullet.

The information that the client returns:
----
The client only establishes the connection between you and the API. You will need to call the appropriate methods to retrieve the data you want.
```cs
var data = await client.GetUserDataAsync();
var devices = await client.GetDevicesAsync();
var pushes = await client.GetPushesAsync();
```
