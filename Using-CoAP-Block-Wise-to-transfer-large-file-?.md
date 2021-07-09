One of the frequent asked question is about **how using Leshan to download firmware package?** 

Specifications says : 

>_Basic CoAP messages work well for small payloads from sensors and actuators; however, applications will need to transfer larger payloads occasionally for instance, for firmware updates._   
-- [RFC 7959 - Block-Wise Transfers in the Constrained Application Protocol (CoAP)](https://tools.ietf.org/html/rfc7959)

>_A LwM2M Client MUST support block-wise transfer [CoAP_Blockwise] if it implements the Firmware Update object.  
A LwM2M Server MUST support block-wise transfer_  
 -- The LWM2M specification v1.0 (§E.6 LwM2M Object: Firmware Update)

But in real world this is not that easy!

### What is our recommended way?

In LWM2M there are 3 common ways to get the firmware package :
1. Server sends package to client writing resource `package`(5/0/0), this will use CoAP(s) block1.
2. Server sends a `coap(s)://` package URI to client writing `package URI` resource (5/0/1), then client get package using CoAP(s) block2.
3. Server sends an `http(s)://` package URI to client writing `package URI` resource (5/0/1), then client get package using HTTP/HTTPS.

If you can we **strongly advice to use the 3) HTTP/HTTPS way**, because it should be the more reliable way.  
If for some reasons you can not use it, we advice to fallback with **2)** block2 solution.

### What are problem using CoAP for large payload?

1. This [study](https://www.hs-owl.de/init/uploads/tx_initdb/Duerkop__Czybik__Jasperneite_-_Performance_Evaluation_of_M2M_Protocols_Over_Cellular_Networks.pdf) talks a bit of CoAP blockwise transmission time over cellular networks :
_" Especially in the case of LTE the transmission time depends not only on the total amount of data,
but also on the exact sequencing of data transfer. This has been
clearly observed in the evaluation of CoAP. Its implementation
of  reliable  data  exchange  is  not  suitable  for  the  transmission
of  large  payloads  over  cellular  networks.  Protocols  based  on
TCP  achieve  a  better  performance  due  to  TCP-features  like
windowing."_   
(This is probably a CoAP limitation, [this is mitigates by Achim Kraus Californium maintainer](https://github.com/eclipse/leshan/issues/998#issuecomment-876633913) and so could be more a common implementation limitation)

2. [Comparison and Evaluation of LwM2M and MQTT in Low-Power Wide-Area Networks.pdf](https://github.com/eclipse/leshan/files/6785520/Comparison.and.Evaluation.of.LwM2M.and.MQTT.in.Low-Power.Wide-Area.Networks.pdf) by Alessandro Parmigiani says that :   
_"when  sending  single  messages from  client  to  server, MQTT  outperforms LwM2M for large payload-transfer, consuming 20% less average energy. On the other hand,  when  maintaining  packet lengths below LwM2M’s MTU, MQTT uses  44%  more average energy."_ [Large payload-transfer is the case where Block-Wwise transfer is used](https://github.com/eclipse/leshan/issues/998#issuecomment-876567939).  
(This is probably a CoAP limitation)

3. Leshan is based on [Californium](https://github.com/eclipse/californium/). To handle block-Wise transfer, Leshan use the [Californium transparent block mode](https://github.com/eclipse/californium/issues/669#issuecomment-398664552) which will buffer the whole content of the payload in memory until the transfer is complete. So this will consume a lot of RAM.   
(This is a Leshan limitation, as we could imagine to not use transparent block mode)

4. [block1 transfer does not support that address/port of a peer changes during transfer](https://github.com/eclipse/californium/issues/669#issuecomment-398664552). In Dynamic IP environment (like NAT), this could be an issue causing to retry sending from scratch. Maybe [dtls-connection-id draft](https://tools.ietf.org/html/draft-ietf-tls-dtls-connection-id-10) will help for this.  
(Connection ID is now available in Californium and so usable in Leshan)

### I want to use CoAP for large payload anyway.

If you are using the **2)** block2 recommended way  you will need a kind of CoAP File Transfer Resource.  
There is nothing "ready to use"/"production ready" in Leshan/Californium ecosystem, but you can have a look at https://github.com/eclipse/leshan/issues/367.

If you want to add a kind of Californium CoAP File Transfer Resource directly to Leshan Server, you can do something like this :  
```java
LeshanServer lwServer = builder.build();
lwServer.coap().getServer().add(new MyFileServerResource());
lwServer.start();
```

You should also have a look at [how timer is handled in Leshan/Californium](https://github.com/eclipse/leshan/wiki/Request-Timeout).

You should also be aware of the some Californium properties about Block-Wise Transfert:
 - `PREFERRED_BLOCK_SIZE`
 - `MAX_MESSAGE_SIZE`
 - `MAX_RESOURCE_BODY_SIZE`
 - `BLOCKWISE_STATUS_LIFETIME`
 - `BLOCKWISE_STRICT_BLOCK2_OPTION`

in [NetworkConfig](https://github.com/eclipse/californium/blob/2.0.0-M15/californium-core/src/main/java/org/eclipse/californium/core/network/config/NetworkConfig.java#L135) which can be set using `builder.setCoapConfig(NetworkConfig config)`.