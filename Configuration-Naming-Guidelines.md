**Status:** Draft

**Related Issues:** [Issue 4712](https://github.com/pravega/pravega/issues/4712)

## Configuration Naming Scheme

The new naming scheme has a hierarchical structure of the following form: 

```
<namespace>.<configuration-item>.<measurement/unit>*.<qualifier>*

<namespace>.<configuration-item>.<milliseconds|bytes|count|size|etc.>*.<min|max|name|ip|nameOrIp|etc.>*

(* represents "optional")
```
It contains the following parts. We'll highlight the respective parts from a sample configuration `controller.transaction.lease.count.max`. 

|Part No|Part | Mandatory | Description | Highlighted part from the sample configuration |
|:----:|:----:|:-----------:|:-----------|:--------:|
| 1. | **Namespace** | `yes` | The context in which the config item applies | **controller.transaction**.lease.count.max | 
| 2. | **Configuration Item** | `yes` | The answers "what is being configured?" | controller.transaction.**lease**.count.max |
| 3. | **Measurement/Unit** | `no` | Represents unit of the configuration item (`seconds`, `milliseconds`, `bytes`, etc.), a counter (`count`), a gauge (time), size, etc.| controller.transaction.lease.**count**.max | 
| 4. | **Qualifier**| `no` | Qualifies the configuration, like `max`, `min`, `avg`, `ip`, `nameorIp`, `name`, `location`, etc. |  controller.transaction.lease.count.**max**

Here are a few more examples:

|Sample Configuration| Namespace| Configuration Item | Unit | Qualifier |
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

2. When using **units**, use their plural form. Use `seconds` and `bytes`, instead of `second` or `byte`. 

3. Use camel cases for compound names. For example, `readOnly` in `pravegaservice.readOnly.enable`. 

4. Name of all boolean-valued configurations must end with `.enable`. For example: 
   * `controller.hostMonitor.enable`=`false`
   * `#controller.request.tracing.enable`=`true`

5. There is no need for using the term `value` in the names, as it is implicit in the absence of any unit or qualifier. For example `controller.service.rpc.listener.port`, which does not contain any unit or qualifier, configures a port value implicitly. 

6. Use `location` as a qualifier for configurations specifying file paths. One example is `controller.security.tls.server.certificate.location`, which represents the TLS Server certificate file path for Controller. Similarly, one'd use `...trustStore.pwd.location` if the password is specified by a file, but `...truststore.pwd` is the password is directly specified as a configuration value such as "super-secret-password". 

7. Network service's endpoint configuration must have `service` in the namespace. A few examples: 
   * `controller.service.rpc.listener.port` = `9090`
   * `controller.service.rest.listener.port` = `9091`
   * `service.published.host.nameOrIp`
