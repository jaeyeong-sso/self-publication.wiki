## Reference

- Google says : What is Instance ID? - https://developers.google.com/instance-id


## Wrap-up & Takeaways

Instance ID do things like these.

#### Action.1
 "The Instance ID server can tell you when the device on which your app is installed was last used..." (https://developers.google.com/instance-id#confirm-app-device-is-active)

`A kind of "last_access_time" field should be maintained by Instance ID server-side.`

#### Action.2
"1. The InstanceID is backed by a public/private key pair with the private key stored on the local device and the public key registered with the Instance ID service. (https://developers.google.com/instance-id#instance_id_lifecycle)

`Instance ID have to manage plenty of public key which had been generated in every single client device.`

#### Action.3
"Your app can request a fresh InstanceID whenever needed using the getID() method. Your app can store it on your server if you have one that supports your app." (https://developers.google.com/instance-id#instance_id_lifecycle)

`From the Instance ID server point of view, just issue an entirely new ID whenever get a request from client.`

`But, it looks like there is a sophisticated behavior under the hood between GMS and Firebase instance.`

#### Action.4
"Tokens are unique and secure, but your app or the Instance ID service may need to refresh tokens in the event of a security issue or when a user uninstalls and reinstalls your app during device restoration. Your app must implement a listener to respond to token refresh requests from the Instance ID service." (https://developers.google.com/instance-id#instance_id_lifecycle)

`With regard to getting refresh token, 3rd-party server just only accepts a change comes form App(via "Pass Token" phase).`