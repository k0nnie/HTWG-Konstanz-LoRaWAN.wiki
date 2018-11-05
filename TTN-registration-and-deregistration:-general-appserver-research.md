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

## security
https://www.thethingsnetwork.org/docs/network/security.html

Security and Privacy
The Things Network is a highly secure public network that supports true end-to-end encryption, mitigations against various man-in-the-middle attacks and support for different 128-bit encryption keys for every single end device.

LoRaWAN enforces using AES 128-bit message integrity checks and payload encryption. Payloads are fully encrypted between the Node and the Handler component of the backend. 

User Accounts
On the public community network, user accounts are stored in the account server. identification via username/mail + password

Applications
Users can create applications and they can authorize other users access to applications. Applications are identified by a unique Application ID. Each Application has one or more Access Keys to access application data and/or to manage devices.
