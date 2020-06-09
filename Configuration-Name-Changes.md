**Status:** Draft

**Related Issues:** [PR 4713](https://github.com/pravega/pravega/pull/4713)

# Old vs. New Configuration Property Names

## Controller

|Old Property Name | New Property Name |
|:----------------|:------------------|
|controller.containerCount|controller.container.count|
|controller.hostMonitorEnabled|controller.hostMonitor.enable|
|controller.minRebalanceIntervalSeconds|controller.rebalance.interval.seconds.min|
|controller.replyWithStackTraceOnError|controller.request.replyWithStackTraceOnError.enable|
|controller.requestTracingEnabled|controller.request.tracing.enable|
|controller.dumpStackOnShutdown|controller.dumpStackOnShutdown.enable|
|controller.usePravegaTables|controller.pravegaTables.enable|
|controller.service.port|controller.service.rpc.listener.port|
|controller.service.asyncTaskPoolSize|controller.service.asyncTaskPool.size|
|controller.service.hostIp|controller.segmentstore.connect.host.nameOrIp|
|controller.service.hostPort|controller.segmentstore.connect.port|
|controller.service.publishedRPCHost|controller.service.rpc.published.host.nameOrIp|
|controller.service.publishedRPCPort|controller.service.rpc.published.port|
|controller.service.cluster|controller.cluster.name|
|controller.service.restIp|controller.service.rest.listener.host.ip|
|controller.service.restPort|controller.service.rest.listener.port|
|controller.rest.tlsKeyStoreFile|controller.security.tls.server.keyStore.location|
|controller.rest.tlsKeyStorePasswordFile|controller.security.tls.server.keyStore.pwd.location|
|controller.|controller.|
|controller.|controller.|
|controller.|controller.|
|controller.|controller.|
|controller.|controller.|
|controller.|controller.|
|controller.|controller.|
## Segment Store

## Bookkeeper

## Storage Bindings


