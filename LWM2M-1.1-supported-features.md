This concerns only new features added in LWM2M v1.1.x.
 
_(LWM2M 1.1 augments the LWM2M 1.0, look at [this page](https://github.com/eclipse/leshan/wiki/LWM2M-Supported-features) to now about LWM2M 1.0 supported features)_

:green_heart:: Fully implemented.  
:yellow_heart:: Partially implemented or implemented without enough flexibility.  
:construction:: In progress.  
:no_entry:: Not implemented.  

**Support & embed new Models :** :green_heart: 

| Resource Instance Codec |tlv|txt|json|opaque|cbor|senml-json|senml-cbor|
|-|-|-|-|-|-|-|-|
| encoding | :green_heart:| :green_heart: |:green_heart: |:no_entry: |:construction: [#943](https://github.com/eclipse/leshan/pull/943) |:green_heart: (only in master) |:green_heart: (only in master) |
| decoding |:green_heart: |:green_heart: |:green_heart: |:no_entry:  |:construction: [#943](https://github.com/eclipse/leshan/pull/943) |:green_heart: (only in master) |:green_heart: (only in master) |

| Resource Instance Operation |Server|client|
|-|-|-|
| Read | :green_heart:| :green_heart: |
| write |:green_heart: |:green_heart: |
| observe |:no_entry: |:no_entry: |
| cancel observe |:no_entry: |:no_entry: |
| write attributes |:no_entry: |:no_entry: |

| New data type |tlv|txt|json|cbor|senml-json|senml-cbor|
|-|-|-|-|-|-|-|
| Unsigned Integer |:green_heart: |:green_heart: |:green_heart: |:construction: [#943](https://github.com/eclipse/leshan/pull/943)  |:green_heart: (only in master)|:green_heart: (only in master) |
| coreLnk|:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |

| New Data Formats ||
|-|-|
| CBOR |:construction: [#943](https://github.com/eclipse/leshan/pull/943)|
| senML-JSON |:green_heart: (only in master) |
| senML-CBOR |:green_heart: (only in master) |

| Bootstrap ||
|-|-|
| Bootstrap new supported content format param | :no_entry: |
| Handle model versioning (using Discover request?) | :no_entry: |
| Bootstrap-Read | :no_entry: |

| New Device Management request ||
|-|-|
| Read-Composite | :no_entry: |
| Write-Composite | :no_entry: |

| New Information reporting ||
|-|-|
| Send | :no_entry: |
| Observe-Composite | :no_entry: |
| Cancel-Observe-Composite | :no_entry: |

|Security||
|-|-|
|OSCORE|:construction: [#725](https://github.com/eclipse/leshan/issues/725) |
|Enhance x509 support| :construction: [#859](https://github.com/eclipse/leshan/issues/859)|
|Certificate Usage| :construction: (implemented at client side) |

|New Attributes ||
|-|-|
|short server id|  :no_entry: |
| server URI|  :no_entry: |
| enabler version|  :no_entry: |

| New Transport Binding ||
|-|-|
| TCP |:no_entry: |
|LoRaWAN |:no_entry: |
|CIoT|:no_entry: |
