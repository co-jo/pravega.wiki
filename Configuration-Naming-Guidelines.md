**Status:** Draft

**Related Issues:** [Issue 4712](https://github.com/pravega/pravega/issues/4712)

## The new scheme

The new naming scheme has a hierarchical structure of the following form: 

```
<namespace>.<configuration-item>.<unit*>.<qualifier*>

* represents "optional"
```
It contains these parts: 

* A **_namespace_** value that answers the question "in what context?"
* A **_configuration item_** value that answers "what is being configured?" 
* An optional **_unit_** that may represent a unit (like `seconds`, `milliseconds`, `bytes`, etc.), a counter (like `count`), a gauge (like time), etc. 
* An optional _**qualifier**_ term that qualifies the configuration, like `max`, `min`, `avg`, `ip`, `nameorIp`, `name`, `size`, `location`, etc. 

Here are a few examples: 

|Fully Qualifies Configuration Name & value| Namespace| Configuration Item | Unit | Qualifier |
|:----------------------------|:-------------|:-----|:---------------:|:---------------:|
|`pravegaservice.service.listener.port` = `12345` | `pravegaservice.service.listener` | `port` | `-` | `-`| 
| `controller.container.count` = `4`| `controller` | `container` | `count` | `-`|
| `pravegaservice.dataLog.impl.name` = `...` | `pravegaservice.dataLog` | `impl` | `-`| `name` | 
| `controller.request.tracing.enable` = `true` | `controller.request` | `tracing` | `-`  | `enable` | 
| `...server.certificate.location` = `../server-cert.crt` | `...server` | `certificate` | `-` | `location` | 
| `writer.flush.timeout.milliseconds` = `60000` | `writer.flush` | `timeout` | `milliseconds` | `-` | 
| `controller.transaction.lease.count.max` = `30000` | `controller.transaction` | `lease` | `count` | `max` |

## Guidelines
1. Structure your **namespaces** hierarchically from left to right, from a highest-level concept to the lowest-level. 
   
   The first word of the namespace typically represents the high-level **component** to which the item like `controller`, `pravegaservice` (for Segment Store), `autoscale` (for `Auto Scaler`), HDFS, and so on. The configuration files where you define these configurations, define the first word implicitly to all configurations defined therein. For example, all configurations starting with `pravegaservice` are defined in `ServiceConfig.java`, where you'll find definitions of configurations like `dataLog.impl.name` (representing `pravegaservice.dataLog.impl.name`). 

   The subsequent terms in the namespace represent areas and sub-areas. Consider `controller.transaction.lease.count.max` for an example. In this configuration, `controller.transaction.lease` namespace contains `transaction`, which represents that the specific configuration part `lease` applies to the area `transactions`. 

2. When using **units**, usee their plural form. Use 







