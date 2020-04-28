**Status:** Draft

**Related Issues:** [Issue 4712](https://github.com/pravega/pravega/issues/4712)

## The new scheme

The new naming scheme looks has the following structure: `{namespace}.{configuration}.{unit*}.{qualifier*}`. 

(* means optional)

Here are a few examples: 

|Sample Configuration Name & value| Namespace| Configuration | Unit | Qualifier |
|:----------------------------|:-------------|:-----|:---------------:|:---------------:|
| `controller.container.count` = `4`| `controller` | `container` | `count` | |
| `pravegaservice.dataLog.impl.name` = `...` | `pravegaservice.dataLog` | `impl` | | `name` | 
| `controller.request.tracing.enable` = `true` | `controller.request` | `tracing` |  | `enable` | 
| `controller.security.tls.server.certificate.location` = `../server-cert.crt` | `controller.security.tls.server` | `certificate` | | `location` | 
| `writer.flush.timeout.milliseconds` = `60000` | `writer.flush` | `timeout` | `milliseconds` | | 
| `controller.transaction.lease.count.max` = `30000` | `controller.transaction` | `lease` | `count` | `max` |




## Guidelines
1. Structure configuration names hierarchically from left to right. Example: 







