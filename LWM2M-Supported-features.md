Based on LWM2M v1.0.2

Keep in mind that sometimes features are supported by Leshan but not yet present in our demos.

:green_heart:: Fully implemented.   
:yellow_heart:: Partially implemented or implemented without enough flexibility.   
:no_entry:: Not implemented.

## Client Registration
|   | Server | Client | Server Demo | Client Demo |
| ------------- | ------------- | ------------- |------------- |------------- |
| Register | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Register update | :green_heart: | :yellow_heart: [#433](https://github.com/eclipse/leshan/issues/433) [#434](https://github.com/eclipse/leshan/issues/434) | :green_heart: | :yellow_heart: [#453](https://github.com/eclipse/leshan/issues/453)|
| De-register | :green_heart: | :green_heart: | :green_heart: | :green_heart: |

## Device Management
|   | Server | Client | Server Demo | Client Demo |
| ------------- | ------------- | ------------- |------------- |------------- |
| Read | :green_heart: | :green_heart: |  :green_heart: | :green_heart: |
| Write | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Execute | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Create | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Delete | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Write attributes | :green_heart: | :no_entry: [#534](https://github.com/eclipse/leshan/issues/534) | :no_entry: [#341](https://github.com/eclipse/leshan/issues/341)| :no_entry: |
| Discover | :green_heart: | :yellow_heart: [#534](https://github.com/eclipse/leshan/issues/534) |:yellow_heart: [#536](https://github.com/eclipse/leshan/issues/536)|:yellow_heart: |

## Information Reporting
|   | Server | Client | Server Demo | Client Demo |
| ------------- | ------------- | ------------- |------------- |------------- |
| Observe | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Passive Cancel observation | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Active Cancel observation | :no_entry: | :no_entry: | :no_entry: | :no_entry: |
| Notify | :green_heart: | :yellow_heart: [#596](https://github.com/eclipse/leshan/issues/596) | :green_heart: | :yellow_heart: [#596](https://github.com/eclipse/leshan/issues/596) |

# Format
|   | Server | Bootstrap Server | Client|
| ------------- | ------------- | ------------- |------------- |
| Plain-text | :green_heart: | :green_heart: | :green_heart: |
| Opaque | :green_heart: | :green_heart: | :green_heart: |
| TLV | :green_heart: | :green_heart: | :green_heart: |
| JSON | :green_heart: | :green_heart: | :green_heart: |

# Resource Model
|   | Server | Bootstrap Server | Client|
| ------------- | ------------- | ------------- |------------- |
| Object | :green_heart: | :green_heart: | :green_heart: |
| Object Instance | :green_heart: | :green_heart: | :green_heart: |
| Single Resource | :green_heart: | :green_heart: | :green_heart: |
| Multi-instance Resource | :green_heart: | :green_heart: | :green_heart: |
| Object Version | :yellow_heart: [#535](https://github.com/eclipse/leshan/pull/535) | :no_entry: | :green_heart: |
| Reusable Resource | :no_entry: [#329](https://github.com/eclipse/leshan/issues/329) |  |  |

# Security
|   | Server | Bootstrap Server | Client|
| ------------- | ------------- | ------------- |------------- |
| NoSec | :green_heart: | :green_heart: |:green_heart:|
| Pre-Shared-Key | :green_heart: | :green_heart: |:green_heart:|
| Raw-Public-Key | :green_heart: | :green_heart: | :green_heart: |
| X.509 | :green_heart: | :yellow_heart: [#431](https://github.com/eclipse/leshan/issues/431)|:no_entry: [#436](https://github.com/eclipse/leshan/issues/436) |

# Transport binding and mode
|   | Server | Client|
| ------------- | ------------- |------------- |
| UDP | :green_heart: | :green_heart: |
| Queue Mode | :green_heart: | :no_entry: [#596](https://github.com/eclipse/leshan/issues/596) |
| SMS | :no_entry: | :no_entry: |

### Bootstrap
|   | Bootstrap Server | Client | Bootstrap Server Demo | Client Demo | 
| ------------- | ------------- | ------------- |------------- |------------- |
| Bootstrap request | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Discover request | :no_entry: | :no_entry: |:no_entry: | :no_entry: |
| Write request | :green_heart: | :green_heart: | :green_heart: | :green_heart: |
| Delete request | :green_heart:  | :green_heart: | :green_heart: | :green_heart: |
| Bootstrap finished request |  :green_heart:  | :green_heart: | :green_heart: | :green_heart: |
| Bootstrap Factory |  :green_heart: | :green_heart:  |  :green_heart: | :green_heart: |
| Bootstrap Smartcard |  |  |  |  |  |
| Bootstrap Device Initiated |  :yellow_heart: [#437](https://github.com/eclipse/leshan/issues/437) [#404](https://github.com/eclipse/leshan/issues/404)| :yellow_heart:  | :yellow_heart: | :yellow_heart: |
| Bootstrap Server Initiated | :no_entry: | :no_entry: | :no_entry: | :no_entry: |

# Access Control
|   | Server | Bootstrap Server | Client|
| ------------- | ------------- | ------------- |------------- |
| Access Control | :green_heart: | :no_entry:[#404](https://github.com/eclipse/leshan/issues/404) | :no_entry: |

# Attributes
|   | Server |  Client|
| ------------- | ------------- | ------------- |
| Version | :green_heart: | :green_heart: |
| Dimension | :green_heart: | :no_entry: |
| Minimum Period | :green_heart: | :no_entry: |
| Maximum Period | :green_heart: | :no_entry: |
| GreateThan | :green_heart: | :no_entry: |
| LessThan | :green_heart: | :no_entry: |
| Step | :green_heart: | :no_entry: |
