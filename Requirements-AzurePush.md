# Requirements AzurePush

- Register
- Unregister

> _From: [Using REST APIs from the Device](https://msdn.microsoft.com/en-us/library/azure/dn495631.aspx)_
>
> When using the REST APIs from a mobile device, a common pattern is to store the `registrationIds` of the registrations associated with the device in local storage. This enables you to update tags and channel information with a single update call.
> 
> Because mobile connections are not always reliable, it is best to avoid creating a new registration without being able to store the `registrationId` in local storage. This can result in the device registering multiple times, causing duplicate notifications. You can achieve this by using the [Create Registration ID](https://msdn.microsoft.com/en-us/library/azure/dn495626.aspx) and [Create or Update Registration](https://msdn.microsoft.com/en-us/library/azure/dn495630.aspx) REST APIs.
> 
> The first API returns a `registrationId` without actually creating a registration. When the ID has been securely stored on the device storage, the device can call the [Create or Update Registration](https://msdn.microsoft.com/en-us/library/azure/dn495630.aspx) API.
> 
> **In order to keep the device local storage in sync with the hub, even in the event of loss of local storage data, it is suggested that you delete all registrations with the current channel (that is, the ChannelURI, device token, or GCM registrationId) every time local storage is not initialized.**

## REST API Resources
- [Common Concepts](https://msdn.microsoft.com/en-us/library/azure/dn495627.aspx)
    - [Parse Connection String](https://msdn.microsoft.com/en-us/library/azure/dn495627.aspx#Anchor_0)
    - [Create SAS Security Token](https://msdn.microsoft.com/en-us/library/azure/dn495627.aspx#Anchor_1)
- [Using REST APIs from the Device](https://msdn.microsoft.com/en-us/library/azure/dn495631.aspx)
- [Create Registration](https://msdn.microsoft.com/en-us/library/azure/dn223265.aspx)
- [Update Registration](https://msdn.microsoft.com/en-us/library/azure/dn223262.aspx)
- [Create or Update Registration](https://msdn.microsoft.com/en-us/library/azure/dn495630.aspx)
- [Create Registration ID](https://msdn.microsoft.com/en-us/library/azure/dn495626.aspx)
- [Delete Registration](https://msdn.microsoft.com/en-us/library/azure/dn223268.aspx)
- [Read Registration](https://msdn.microsoft.com/en-us/library/azure/dn223261.aspx)
- [Read All Registrations of a Channel](https://msdn.microsoft.com/en-us/library/azure/dn223271.aspx)
- [Read All Registrations with a Tag](https://msdn.microsoft.com/en-us/library/azure/dn223274.aspx)
