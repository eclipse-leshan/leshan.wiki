This concerns only new features added in LWM2M v1.1.x.
 
_(LWM2M 1.1 augments the LWM2M 1.0, look at [this page](https://github.com/eclipse/leshan/wiki/LWM2M-Supported-features) to now about LWM2M 1.0 supported features)_

:green_heart:: Fully implemented.  
:yellow_heart:: Partially implemented or implemented without enough flexibility.  
:construction:: In progress.  
:no_entry:: Not implemented.  

**Support & embed new Models :** :construction: [#870](https://github.com/eclipse/leshan/pull/870)

| Resource Instance Operation |tlv|txt|json|opaque|cbor|senml-json|senml-cbor|
|-|-|-|-|-|-|-|-|
| Read | :construction: [#877](https://github.com/eclipse/leshan/pull/877)| :construction: [#882](https://github.com/eclipse/leshan/pull/882) |:construction: [#882](https://github.com/eclipse/leshan/pull/882) |:construction: [#882](https://github.com/eclipse/leshan/pull/882) |:no_entry: |:no_entry: |:no_entry: |
| write |:construction: [#882](https://github.com/eclipse/leshan/pull/882) |:construction: [#882](https://github.com/eclipse/leshan/pull/882) |:construction: [#882](https://github.com/eclipse/leshan/pull/882) |:construction: [#882](https://github.com/eclipse/leshan/pull/882) |:no_entry: |:no_entry: |:no_entry: |
| observe |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |
| cancel observe |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |
| write attributes |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |

| New data type |tlv|txt|json|opaque|cbor|senml-json|senml-cbor|
|-|-|-|-|-|-|-|-|
| Unsigned Integer |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |
| coreLnk|:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |:no_entry: |

| New Data Formats ||
|-|-|
| CBOR |:no_entry:|
| senML-JSON |:construction: [#681](https://github.com/eclipse/leshan/pull/681) [#708](https://github.com/eclipse/leshan/pull/708)|
| senML-CBOR |:no_entry:|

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
