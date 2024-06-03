This concerns only new features added in LWM2M v1.1.x.
 
_(LWM2M 1.1 augments the LWM2M 1.0, look at [this page](https://github.com/eclipse/leshan/wiki/LWM2M-Supported-features) to now about LWM2M 1.0 supported features)_

:green_heart:: Fully implemented.  
:yellow_heart:: Partially implemented or implemented without enough flexibility.  
:construction:: In progress.  
:no_entry:: Not implemented.  

**Support & embed new Models :** :green_heart: 

| Resource Instance Codec |tlv|txt|json|opaque|cbor|senml-json|senml-cbor|
|-|-|-|-|-|-|-|-|
| encoding | :green_heart:| :green_heart: |:green_heart: |:green_heart: |:green_heart: |:green_heart: |:green_heart: |
| decoding |:green_heart: |:green_heart: |:green_heart: |:green_heart:  |:green_heart: |:green_heart: |:green_heart: |

| Resource Instance Operation |Server|client|
|-|-|-|
| Read | :green_heart:| :green_heart: |
| write |:green_heart: |:green_heart: |
| observe |:green_heart:|:green_heart: |
| cancel observe |:green_heart: |:green_heart: |
| write attributes |:green_heart: |:green_heart: |

| New data type |tlv|txt|json|cbor|senml-json|senml-cbor|
|-|-|-|-|-|-|-|
| Unsigned Integer |:green_heart: |:green_heart: |:green_heart: |:green_heart:  |:green_heart: | :green_heart: |
| coreLnk|:green_heart: |:green_heart: |:green_heart: |:green_heart: |:green_heart: |:green_heart: |

| New Data Formats ||
|-|-|
| CBOR |:green_heart:|
| senML-JSON |:green_heart:  |
| senML-CBOR |:green_heart:  |

| Registration ||
|-|-|
| Supported content format (ct=?)|  :green_heart: |


| Bootstrap ||
|-|-|
| Bootstrap new supported content format param | :green_heart:|
| Handle model versioning (using Discover request?) | :green_heart: |
| Bootstrap-Read | :green_heart: |

| New Device Management request ||
|-|-|
| Read-Composite | :green_heart:  |
| Write-Composite | :green_heart:  |

| New Information reporting | Server | Client |
|-|-| - |
| Send | :green_heart:  |:green_heart: |
| Observe-Composite | :green_heart: |:green_heart: |
| Cancel-Observe-Composite | :green_heart:|:green_heart: |
| Write Attribute for Observe-Composite | :green_heart: | :no_entry:  |

|Security||
|-|-|
|OSCORE| :test_tube: (**experimental**) [#725](https://github.com/eclipse/leshan/issues/725#issuecomment-1179011055) |
|Certificate Usage| :green_heart: |

|New Attributes | Client | Server |
|-|-|-|
|short server id| :green_heart: | :green_heart: |
| server URI|  :green_heart: | :green_heart: |
| enabler version|  :green_heart: | :green_heart: |
| epmin/epmax |  :no_entry: |:green_heart: |

| New Transport Binding ||
|-|-|
| TCP |:test_tube: (**experimental**) [#1528](https://github.com/eclipse-leshan/leshan/pull/1528) [#1607](https://github.com/eclipse-leshan/leshan/pull/1607)|
|LoRaWAN |:no_entry: |
|CIoT|:no_entry: |
