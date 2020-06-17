LWM2M specification supports dynamic IP environment use cases like devices behind a NAT.

## How to make it works ?

A specification compliant way to support a device which could change its IP address/port is :
1. Devices should use Queue Mode (device initiated communication).
2. When devices wake up/come back,
    1. At DTLS level, devices must do a new handshake (full or abbreviated) or use [connection-Id](https://tools.ietf.org/html/draft-ietf-tls-dtls-connection-id-07).
    2. At LWM2M level, devices should start its communication with an UPDATE request. 
3. When server receives the UPDATE, it will update the registration using the new IP address/port, then it can send pending requests for this devices.

See `LWM2M specification §8.3 Queue Mode Operation` for more details.

## What about observe notification ?

This should be OK with Leshan, you should look at [[LWM2M-Observe#requestnotifications-matching]]

## Is the UPDATE request mandatory ? Should I update registration on Notification ?

Using Queue, this is [mandatory](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/issues/391) and this UPDATE request MUST be done before any other communications. Meaning that registration will not be updated on notifications.

If for some reasons, you can not send this UPDATE request and you need to handle IP address/port changes on notification, you can activate a `Update Registration On Notification` mode since Leshan 1.1. **We strongly recommend you to avoid this mode** if this is possible for you as this is clearly out of specification and this will reduce interoperability. 
This mode can be activated via : `leshanServerBuilder.setUpdateRegistrationOnNotification(true);`

If you don't use DTLS (coap://), you probably need to use a the Relaxed response matching mode too.
`coapConfig.setString(NetworkConfig.Keys.RESPONSE_MATCHING, "RELAXED");`  
See [[LWM2M-Observe#for-udp-without-security]]

