How to establish the client:
----
Establishing a client is rather easy.
```cs
PBClient client = await PBClient.GetClientAsync("YourAPIToken");
```
"YourAPIToken" can be found under your profile settings on PushBullet.

The information that the client returns:
----
The client will return your devices and push history that are available at the time the client is created.
If you add a device or update your pushes through the code, you do not need to remake the client. I have added update methods that are simple for you to call.
```cs
await client.UpdateDevicesAsync();
await client.UpdatePushesAsync();
```
