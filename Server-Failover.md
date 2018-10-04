This page aims to explain how to Leshan Server behave after a restart/crash or reboot.

# Persistent state

Here is a short description of what could be persisted or not with Leshan.
- At **DTLS/Scandium** level : By default there is no persisted state. DTLS session or connection is not persisted. Scandium provide a way to persist Session but we never tested it. (see below  for more details)
- At **CoAP/Californium** level : The only state which could be persisted is about observation. MID/Token for short living request can not be persist.
- At **LWM2M/Leshan** level : we could persist registrations, observations, bootstrap configuration and security information by implemented corresponding store.

# Consequences
Concretely what does it means ?

### For DTLS (Scandium)
#### About connections
A connection in DTLS contains all information needed to decrypt a message. Without any DTLS extension a connection is identified by address/port of foreign peer. 

So when an encrypted packet **is received**, server will search if there is connection associated to this packet, if there is no connection or if connection available does not allow to decrypt packet, packet will be dropped/ignored. So after a restart, all encrypted packet will be dropped. Meaning that clients need to established a new connection by doing a full or abbreviated handshake.

What's happen if server **send a request** to a client after a restart ? 
1. For queue mode, this should not really happen as this is always client which initiates the connection.
2. For "standard/connected" mode, [the LWM2M specification is not clear about that](https://github.com/OpenMobileAlliance/OMA_LwM2M_for_Developers/issues/410) but currently Leshan server will try to established a connection to the client : So Leshan server will act as DTLS client.

#### About sessions
A session contains a set of negotiated cryptography parameters from which a connection can be created.
1 connection is linked to only 1 session but 1 session could be used to create several connections.

A full handshake create a new session with a corresponding connection.
A session can be reused to create new connection using abbreviated handshake (also called session resumption).
Session resumption allow to save some cryptographic parameters transfer and computation (saving some latency, CPU and bandwidth). The benefits is mainly present for X509 where certificates can be very large. For PSK there is almost no benefits...

By default session is not persisted. But Scandium provides a way to do that. Look at [SessionCache](https://github.com/eclipse/californium/blob/2.0.x/scandium-core/src/main/java/org/eclipse/californium/scandium/dtls/SessionCache.java) and if your server will act as DTLS client (as explained above), you should probably implements [ClientSessionCache](https://github.com/eclipse/californium/blob/2.0.x/scandium-core/src/main/java/org/eclipse/californium/scandium/dtls/ClientSessionCache.java) too.

### For CoAP (Californium)
Californium handles some states in memory like MID and token.
CoAP MID is used to detect duplicates and for optional reliability.
CoAP Token is used to match request with response.

Currently Californium does not provide any way to persist this state (except token for notifications).   

So what happen after a restart ?  
**Short answer** : "all short living exchange are lost" and "long living exchange(notification) could still be handled".  
**Detailed answer** :
- deduplication of old messages is not possible. Generally this is not an issue as duplicate messages do not cross the DTLS layer as connection is lost...
- retransmission(reliability) of outgoing messages is lost.
- response of request sent before the restart can not be handled.
- for observe, once the relation is established, notification could be handle after a reboot. (see more detailed below)

### For LWM2M (Leshan)
Registration could be persisted and so could survive to a restart.  
Observation could be persisted with registration.  
To better understand what happen for observation/notification you could have a look at [this](https://github.com/eclipse/leshan/wiki/LWM2M-Observe#requestnotifications-matching).
