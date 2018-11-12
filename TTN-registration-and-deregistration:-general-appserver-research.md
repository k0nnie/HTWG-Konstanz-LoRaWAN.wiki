# What do we need to know about apps on TTN?
https://www.thethingsnetwork.org/docs/applications/
Before you can communicate with devices, you will need to add the application to the network and register devices to it.


### Device Registration
https://www.thethingsnetwork.org/docs/devices/registration.html

### add an application
https://www.thethingsnetwork.org/docs/applications/add.html

after filling out a form you will be redirected to the newly added Application page where you can find the generated App EUI and Access Keys.

### ways of building an app 
1. using APIs https://www.thethingsnetwork.org/docs/applications/apis.html
2. using SDKs https://www.thethingsnetwork.org/docs/applications/sdks.html (z.B. Python, Java oder Go)
3. using integrations https://www.thethingsnetwork.org/docs/applications/integrations.html (z.B. http integration)

At first glance the Python SDK (with MQTT) looks easy and straight forward to use.

-> guide to using Python with the TTN https://www.thethingsnetwork.org/docs/applications/python/

## Messages on TTN - encoding help and tips
To send data back and forth over The Things Network you’ll need to use bytes. This guide will help you encode different types of data in as little bytes possible.

TTN uses the lightweight MQTT protocol that also allows you to send messages to just a specific device.

## deregistering the app (via python)
https://www.thethingsnetwork.org/docs/applications/python/api-reference.html -> client.unregister() #unregisters the application

## security and privacy
https://www.thethingsnetwork.org/docs/network/security.html

### public network - apps/accounts
The Things Network is a highly secure public network that supports true end-to-end encryption, mitigations against various man-in-the-middle attacks and support for different 128-bit encryption keys for every single end device.

User Accounts
On the public community network, user accounts are stored in the account server. identification via username/mail + password

Applications
Users can create applications and they can authorize other users access to applications. Applications are identified by a unique Application ID. Each Application has one or more Access Keys to access application data and/or to manage devices.

### LoraWAN
https://www.thethingsnetwork.org/docs/lorawan/security.html
LoRaWAN 1.0 specifies a number of security keys: NwkSKey, AppSKey and AppKey. All keys have a length of 128 bits.

* The Network Session Key (NwkSKey)
* The Application Session Key (AppSKey)

These two session keys (NwkSKey and AppSKey) are unique per device, per session.

Frame Counter - protection against replay attacks by enforcing messages to transmit the correct framecounter.

-> this also leads to having to reset devices when you reset the frame counter (e.g. by restarting)

### Privacy policy 
https://account.thethingsnetwork.org/legal/privacy-policy

they collect and share metadata to build statistics - but they claim to not sell any of that.
also they may log data your browser sends when you access their services through a browser.

Application and devices data is only accessible to you and collaborators you have added to your application.



how long do they store your data???


X4>8g6m?