**Status:** Draft

**Related Issues:** [Issue 4712](https://github.com/pravega/pravega/issues/4712)

## The new scheme

The new naming scheme has a hierarchical structure of the following form: 

```
<namespace>.<configuration>.<unit*>.<qualifier*>

* represents "optional"
```
It contains these parts: 

* A "**_namespace_**" value that answers the question "in what context?"
* A "**_configuration_**" value that answers "what is being configured?" 
* An optional "**_unit_**" that may represent a unit (like `seconds`, `milliseconds`, `bytes`, etc.), a counter (like `count`), a gauge (like time), etc. 
* An optional "_**qualifier**_" that qualifies the configuration, like `max`, `min`, `name`, `location`, etc. 

Here are a few examples: 

|Sample Configuration Name & value| Namespace| Configuration | Unit | Qualifier |
|:----------------------------|:-------------|:-----|:---------------:|:---------------:|
|`pravegaservice.service.listener.port` = `12345` | `pravegaservice.service.listener` | `port` | `-` | `-`| 
| `controller.container.count` = `4`| `controller` | `container` | `count` | `-`|
| `pravegaservice.dataLog.impl.name` = `...` | `pravegaservice.dataLog` | `impl` | `-`| `name` | 
| `controller.request.tracing.enable` = `true` | `controller.request` | `tracing` | `-`  | `enable` | 
| `...server.certificate.location` = `../server-cert.crt` | `...server` | `certificate` | `-` | `location` | 
| `writer.flush.timeout.milliseconds` = `60000` | `writer.flush` | `timeout` | `milliseconds` | `-` | 
| `controller.transaction.lease.count.max` = `30000` | `controller.transaction` | `lease` | `count` | `max` |

## Guidelines
1. Structure configuration names hierarchically from left to right. Example: 







