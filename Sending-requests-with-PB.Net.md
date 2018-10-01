How to send push notifications:
----
To send a push notification, we need to make a `PushRequest`
After [establishing your client](https://github.com/Adomix/PushBulletNet/wiki/Establishing-a-client-&-the-returned-information) we may safely begin to do so.
Making the PushRequest is fairly simple.
***
1. First, We need to find the device we want to send the notification to.
For example, I will be using the first device made by Samsung I have registered.
```cs
var device = client.UserDevices.Devices.FirstOrDefault(x => x.Manufacturer.Equals("Samsung", StringComparison.OrdinalIgnoreCase));
```
I recommended using `StringComparison.OrdinalIgnoreCase` because if the API returns the manufacturer with different casing your device will be null.

2. Now, you need to make the PushRequest
```cs
PushRequest pushReq = new PushRequest
{
    TargetDeviceIdentity = device.Iden,
    Title = "TitleOfNotification",
    Content = "BodyOfNotification"
};
```

3. Finally, we need to send the PushRequest we have just created
```cs
await client.PushRequestAsync(pushReq);
```
***
Sending x
----
WIP