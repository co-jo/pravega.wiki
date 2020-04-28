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
1. Structure your namespaces hierarchically from left to right, from a highest-level concept to the lowest-level. 
   * The first word of the namespace typically represents the high-level component like `controller`, `pravegaservice` (for Segment Store), `autoscale` (for `Auto Scaler`), HDFS, and so on. Each of these have corresponding config files that add this prefix to every configuration, so you don't need to explicitly state in the configuration names. For example, all configurations starting with `pravegaservice` are defined in `ServiceConfig.java`. 
   * The subsequent terms in the namespace should represent areas and sub-areas. For instance, `transaction.lease` part of the namespace in ``controller.transaction.lease.count.max` represents `lease` applies to transactions. 

2. 







