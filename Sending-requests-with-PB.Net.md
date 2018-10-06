Sending a push notification
----
To send a push notification, we need to make a `PushRequest`
After [establishing your client](https://github.com/Adomix/PushBulletNet/wiki/Establishing-a-client-&-the-returned-information) we may safely begin to do so.
Making the PushRequest is fairly simple.
***
1. First, We need to find the device we want to send the notification to.
For example, I will be using the first device made by Samsung I have registered.

See: [How to get your devices](https://github.com/Adomix/PushBulletNet/wiki/Establishing-a-client-&-the-returned-information)
```cs
var device = devices.FirstOrDefault(x => x.Manufacturer.Equals("Samsung", StringComparison.OrdinalIgnoreCase));
```
I recommended using `StringComparison.OrdinalIgnoreCase` because if the API returns the manufacturer with different casing your device will be null.

2. Sending the request
```cs
await client.PushAsync("NotificationTitle", "NotificationContent", "target device identity");
// My example:
await client.PushAsync("Wrapper test", "This request will work!", device.Iden);
```
***
Creating a new PB chat
----
Creating a new chat is extremely easy. Just call the async method and pass the receiver's email.
```cs
await client.CreateChatAsync("targetEmail");
```