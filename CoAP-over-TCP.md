(work in progress)

Since LWM2M v1.1.x, **CoAP over TCP** was added to LWM2M specification. Here we will try to summarize our understanding about this topic. Please to not hesitate to open issue if something seems not clear, incomplete or even wrong to you.  

_:information_source:   Note CoAP over TCP in Leshan is under development and is based on experimental Californium feature ([#1047](https://github.com/eclipse/leshan/issues/1047))._

# Why/When should I use **CoAP over TCP**

**CoAP over UDP** (or CoAP over DTLS over UDP) is the **recommended** binding for [contrained-node networks](https://www.rfc-editor.org/rfc/rfc7228#section-2.3) mainly because of its low code footprint, and small over-the-wire message size. For those same reason, I guess you should even consider it as your primary choice in most use cases.  

But there are some reasons which could lead you to accept **CoAP over TCP** (or CoAP over TLS over TCP) costs which are mainly a larger code size, more round trips, increased RAM requirements, and larger packet sizes.

The known reasons are : 
1. Your network blocks UDP traffic. (e.g. by some firewalls)
2. You face some NAT traversal issue with UDP.  
 Using [LWM2M Queue Mode could help for UDP](https://github.com/eclipse/leshan/wiki/LWM2M-Devices-with-Dynamic-IP) but [Always-on][1] use case could be very difficult to achieve on UDP when NAT is involved. 
3. You plan do transfer large payload.

_Sources :_ 
 - [_LWM2M-v1.1.1@transport§6.2. Firewall Traversal_](http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Transport-V1_1_1-20190617-A.html#6-2-0-62-Firewall-Traversal)
 - [_LWM2M-v1.1.1@transport§6.3. NAT Traversal_](http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Transport-V1_1_1-20190617-A.html#6-3-0-63-NAT-Traversal)
 - [_RFC8323 - CoAP (Constrained Application Protocol) over TCP, TLS, and WebSockets § 1-Introduction_](https://www.rfc-editor.org/rfc/rfc8323#section-1)


# TCP Connection lifecycle in LWM2M

The LWM2M specification doesn't specify anything about this.
The only thing we know is that : 

> "The LwM2M Server expects that the LwM2M Client is reachable via the TCP binding at any time."

(from [LWM2M-v1.1.1@core§6.2.1.2. Behavior with Current Transport Binding and Modes](http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Core-V1_1_1-20190617-A.html#6-2-1-2-0-6212-Behaviour-with-Current-Transport-Binding-and-Modes))

I think this sentence mainly concerns the [Always-on][1] use case but of course didn't apply to Queue Mode use case.  
Note that actually, [chapter about Queue Mode][2] in LWM2M specification is strongly CoAP over UDP/DTLS oriented.  

Let's try to go deeper in this 2 different use cases (Always-on and Queue Mode).  
_:information_source: : Note that this is just some thoughts and we don't really know what is expected by LWM2M specification authors._

## Always-on use case

In that case the client should be reachable all the LWM2M Registration lifetime. 
Meaning a TCP connection should always be open during the whole registration lifetime even for long period of inactivity.

### What is not clear is : 
 - How should behave the client if connection is closed by foreign peer (server/middleware) ? I guess it should try to re-established the connection as soon as possible but should it register itself again?
 - How does it works with [CoAP Observe][3] knowing that _"Responses MUST be returned over the same connection as the originating request"_ (from [rfc8323§4.3-Message Transmission](https://www.rfc-editor.org/rfc/rfc8323#section-4.3))

### How to deal with NAT : 

NAT binding expires after a certain time of inactivity. So if you want to keep your connection always-on, you need to periodically send data.
TCP is better than UDP in that case because : 
> According to [HomeGateway](https://www.rfc-editor.org/rfc/rfc8323#ref-HomeGateway), 
> the mean for TCP and UDP NAT binding timeouts is
> 386 minutes (TCP) and 160 seconds (UDP).  Shorter timeout values
> require keepalive messages to be sent more frequently.  Hence, the
> use of CoAP over TCP requires less-frequent transmission of
> keepalive messages.

A pure LWM2M solution could be to send `Registration Update` Request periodically to maintain NAT and also update registration lifetime.
But maybe a more optimal solution could rather be to send [CoAP Keep-Alive message](https://www.rfc-editor.org/rfc/rfc8323#section-5.4) : 
>    In CoAP over reliable transports, Empty messages (Code 0.00) can
   always be sent and MUST be ignored by the recipient.  This provides a
   basic keepalive function. 

## Queue Mode / [Normal-off][1] use case 

In that case the client is not reachable most of the time and is just "on" sporadically. 

Regarding TCP, you have 2 strategies : 
- either you use long-lived connection (with application-layer heartbeat if NAT is involved)
- or multi short-lived connections for each awake-time. 

See [RFC9006 - TCP Usage Guidance in the Internet of Things (IoT) § 4.3.TCP Connection Lifetime](https://www.rfc-editor.org/rfc/rfc9006.html#section-4.3)

### What is not clear is : 
- multi short-lived connections seems not really compatible with [CoAP Observe][3] knowing that _"Responses MUST be returned over the same connection as the originating request"_ (from [rfc8323§4.3-Message Transmission](https://www.rfc-editor.org/rfc/rfc8323#section-4.3))
- should TCP connection state  be used to guess sleeping/awake state of the device ?
- `CoAP MAX_TRANSMIT_WAIT` wait time sounds a strange value for CoAP over TCP ? 
- Is there better strategy allowed at client side to known when to go back to sleep. Maybe using [Ping/Pong with custody Option](https://www.rfc-editor.org/rfc/rfc8323#section-5.4.1) instead of MAX_TRANSMIT_WAIT time out ? 

### How to deal with NAT :

For long-lived connections, this is pretty much like `Always-on` use case : see [How to deal with NAT above :point_up: ](#how-to-deal-with-nat-).

For short-lived connections, NAT traversal should be not an issue because not need to maintain a connection during inactivity period. 

# Dealing with half-open connection

TBD.


[1]:https://www.rfc-editor.org/rfc/rfc7228#section-4.3 "Strategies for Using Power for Communication"
[2]:http://www.openmobilealliance.org/release/LightweightM2M/V1_1_1-20190617-A/HTML-Version/OMA-TS-LightweightM2M_Transport-V1_1_1-20190617-A.html#6-5-0-65-Queue-Mode-Operation "LWM2M Queue Mode Operation"
[3]:https://www.rfc-editor.org/rfc/rfc7641 "Observing Resources in CoAP"
