## Could I reuse leshan-*-demo ?
Leshan demos are a good way to explore LWM2M or quickly test interoperability but this should not be reused for production. This are just demos. There is no effort about scalability and they could be completely modify between 2 releases.  
However you could look at the code as an example of the Leshan API.

## Is there a REST API for leshan-*server-demo ?
Yes, there is, but as explained above we don't encourage you to use it. This API is just here to be used by our Web UI demos.

If you still want to use it, it is available at http://yourhost:8080/api/*.

E.g. :
 - http://localhost:8080/api/clients to get all registered clients.
 - http://localhost:8080/api/clients/endpointname to get the registration of the `endpointname` client.
 - http://localhost:8080/api/clients/endpointname/3/0/1 to read the resource /3/0/1 of `endpointname` registered client.

To explore all the API, the easy way is to use web development tools of your browser(like firefox) and see REST request sent when using the leshan-*-demo web UI.

## How request timeout works ?
See [Request-Timeout](https://github.com/eclipse/leshan/wiki/Request-Timeout).

## What happen after a reboot of Leshan Server ?
See [Server Failover](https://github.com/eclipse/leshan/wiki/Server-Failover).

## Using Leshan Server in a Cluster ?
See [Using-Leshan-server-in-a-cluster](https://github.com/eclipse/leshan/wiki/Using-Leshan-server-in-a-cluster).

## All questions relative to LWM2M observer.
See [LWM2M observe](https://github.com/eclipse/leshan/wiki/LWM2M-Observe).

## Could I configure the awake time of a device (Queue mode) ?
Meaning the time during Leshan server consider the device present when using queue mode.  
The default value is 93000ms but you could change this value :
```java
builder.setClientAwakeTimeProvider(new StaticClientAwakeTimeProvider(60000));
```
This is out of the spec but you could see how to have a dynamic per client awake time [here](https://github.com/eclipse/leshan/wiki/Dynamic-awake-time-for-Queue-mode).