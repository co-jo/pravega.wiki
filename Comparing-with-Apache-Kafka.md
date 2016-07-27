=Comparing Pravega and Apache Kafka=

* [ Overview]
* [ Pravega and Kafka – Similar Concepts]
* [ Kafka – A Good Start]
* [ Characteristics of Pravega] 
** [ Thoughtful use of Software Defined Storage – Tiering]
** [ Infinite Retention]
** [ Multiplexing Persistence Across Streams to Optimize I/O]
** [ Avoid Other Limitations of Local Storage]
** [ Auto Scaling – Segments vs Partitions]
** [ No Data Loss]
** [ Exactly Once Delivery Guarantees]
** [ Ordering Guarantees]
** [ Transactions]
** [ Process Chaining in a Streaming Pipeline]
** [ Built-in Multiprotocol Access with ECS]
** [ Cross-Geo Access to Stream Data with ECS]
** [ Enhanced Data Protection with ECS]
* [ Key differentiators between Pravega and Kafka]

=Overview=

Pravega and Apache Kafka have much in common, they are both based on the append-only log data structure and both can be used in messaging systems.&nbsp; However, there are significant differences in approach.&nbsp; This document is compares Pravega and Apache Kafka.

We assume the reader is familiar with [http://kafka.apache.org/ Kafka] concepts as well as [../../../display/NAUT/Pravega+Concepts Pravega concepts].

=Pravega and Kafka – Similar Concepts=

[https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying Jay Krep’s article] showed the industry the importance of append-only log based data structures for truly scale-out distributed infrastructure.&nbsp; Apache Kafka has been a very successful scale-out open source distributed system based on the append-only log data structure.&nbsp;&nbsp;

Pravega has similar heritage of append-only logs and has similar programming model concepts as Kafka; but also some critical differences.

The following table compares the key programming model concepts:

=Kafka – A Good Start=

Kafka was not built with streaming applications in mind.&nbsp; As developers have tried to use Kafka for streaming, they have encountered several critical shortcomings of Kafka:

# '''Durability is fuzzy.'''&nbsp; Strict durability implies that once a write operation is acknowledged by a system, the data '''''cannot''''' disappear.&nbsp; Strict durability, with no possibility of data loss, requires data to be persisted to durable media (disk).&nbsp; Kafka configuration does not provide for this guarantee, therefore Kafka’s durability semantics are weak; no configuration prevents the possibility of data loss. What is a developer supposed to do with “mostly durable”?&nbsp; This makes it harder to build fault tolerant applications that have consistent behavior.
# '''Durability - Performance tradeoff'''. Kafka writes message data in a read friendly way, but this is very costly on write. To mitigate this cost, Kafka keeps the message data in RAM. To make messages fully durable would incur a very significant performance penalty.&nbsp; The most durable configuration of Kafka (which still has a data loss window) has worse performance than the Kafka configuration minimizing durability.
# '''Performance variation'''.&nbsp; Because of reliance on OS caching and other techniques, Kafka provides reasonably good performance for reading and writing at the tail of the Partition.&nbsp; However, as the number of such Partitions increase, pressure on the OS cache degrades the performance of tail reads and writes.&nbsp; Furthermore, for consumers not reading from the tail, performance drops significantly.
# '''Topic Partitions are a scaling bottleneck'''.&nbsp;&nbsp; ~~Replace this with observation that 1000 partitions caused performance to drop off.&nbsp; We cannot find the reference.
# '''Topics cannot scale dynamically'''.&nbsp; Each topic is created with an initial number of partitions.&nbsp; To accommodate a growing number of consumers, new partitions can be added, but this is a manual control plane operation.&nbsp; Adding partitions changes the way messages appear in which partitions, [http://www.confluent.io/blog/how-to-choose-the-number-of-topicspartitions-in-a-kafka-cluster/ potentially altering the semantics for the consumers].&nbsp; Furthermore, there is no way to reduce the number of partitions on a topic, to cope with decreased demand on a topic.&nbsp;
# '''Uncertain consistency'''.&nbsp; Depending on configuration, a message may be available before it is acknowledged to the producer. This means that in the presence of failure, two <nowiki>consumer.co</nowiki>nsume calls on the same partition at the same offset will return different sets of data. Under various modes this results in messages apparently being inserted, going missing or being reordered.
# '''No guaranteed de-duplication. '''Under a number of different circumstances (connections dropped, producer failure, etc.), messages can be duplicated in the broker. Because messages are written in batches that the broker does not inspect, it cannot dedupe messages. Instead a messageId is provided to the consumer, so that it can perform its own deduplication. But with no knowledge of what sort of failure might have happened at which point before it received the message, it cannot guarantee deduplication unless it compares each incoming messageId against all previous ones (Requiring IDs to be held for all time). This makes exactly once semantics impossible in practice. It is much more difficult to build applications that need to deal with duplicate messages (at least once delivery semantics).
# '''No Transactional writes'''.&nbsp; Kafka does not support the ability for a producer to publish a set of messages and have them written atomically. This feature is critical for allowing one exactly once system to send messages to another exactly once system.

=Characteristics of Pravega=

Based on an analysis of how streaming applications and streaming engines such as Flink work, we can identify some areas where a proper streaming storage solution would be a superior alternative to Kafka.&nbsp;

&nbsp;

==Thoughtful use of Software Defined Storage – Tiering==

Append-only log based systems have three distinct data access patterns: low latency writes at the “tail” of the log; low-latency reads from the “tail”; and high throughput “catch-up reads” from the entire log.&nbsp; Real time streaming applications, such as IoT, real-time analytics or system monitoring require quick availability of data.&nbsp; Other applications, such as machine learning model training, high through put analytics,&nbsp; and other batch-oriented applications rely on being able to efficiently read through historical data from the logs.&nbsp;

One style of persistence does not fit all needs.

Unlike Kafka, which relies simply on local storage for persistence, Pravega uses a couple of Software Defined Storage approaches to address the data access patterns for logs.&nbsp;&nbsp; We use a combination of in memory cache (protected by [https://blog.twitter.com/2015/building-distributedlog-twitter-s-high-performance-replicated-log-service Twitter’s Distributed Log] and [http://bookkeeper.apache.org/ Apache BookKeeper]) for low latency reads and writes at the tail, and we use scale-out SDS approaches such as ECS for high throughput, high capacity, and inexpensive storage for the bulk of the log.&nbsp; We also take advantage of read-ahead caching for even better throughput.

==Infinite Retention==

Data should be stored for a configurable amount of time so that certain applications can “catch up” by reading the older part of a Stream.&nbsp; If the cost of storage can be reduced sufficiently, there should be no reason to ever delete data.

Again, tiering storage helps us.&nbsp; For optimal performance, Tier-1 storage should be configured with low latency storage such as SSD or even non-volatile memory.&nbsp; This type of memory is expensive, most customers cannot afford to store all the Event data in expensive storage and nor do they need to.&nbsp; Pravega automatically moves data from Tier-1 to less expensive Tier-2 when the data is no longer at the “tail” of the Stream. Because the cost of retaining data is reduced to that of archival storage, customers aren’t compelled to quickly delete old data.

==Multiplexing Persistence Across Streams to Optimize I/O==

In Kafka, each Partition writes to a separate file (actually 2 files).&nbsp; For systems, like machine metrics collection, which involve millions of small data records, this can become a performance bottleneck.&nbsp;

Pravega multiplexes appends from multiple different Segments (from multiple different Streams).&nbsp; The key component is called a SegmentContainer.&nbsp; A SegmentContainer coordinates appends from multiple different Segments so the Event data is persisted quickly and with multiple appends to different Segments happening on one I/O operation.&nbsp; With this approach we achieve:

* Much better throughput, especially when we have many small append operations
* Much better average latency and overall more consistent latencies across all the Pravega append operations
* No scaling limitation due to file descriptors; we don’t keep a separate file open per Segment in Tier1, therefore we avoid related scalability problems that Kafka has.

==Avoid Other Limitations of Local Storage==

Streams are essentially unlimited in length.&nbsp; There should be no throughput degradation regardless the number or size of Streams, the number of Producers or Consumers.

In Pravega, catch up reads and tail reads come from different pools of dedicated memory, so those data access patterns do not interfere with each other.

With Kafka, the size of a Partition is limited by the smallest available storage capacity of any node in the cluster.&nbsp; With Pravega, the size of a Segment is limited only by the overall storage capacity of the'' entire cluster''.

==Auto Scaling – Segments vs Partitions==

In Kafka, the number of Partitions determines the amount of parallelism you can have on the consumption side.&nbsp; If a Topic has 10 Partitions, you can have a maximum of 10 Consumers in a ConsumerGroup consuming the messages in the Topic, one per Partition.

In Kafka, an admin can increase the amount of parallelism by increasing the number of Partitions.&nbsp; This is a heavy operation at the control plane; a manual operation done by an admin at the command line.&nbsp; Furthermore, this is very disruptive as this changes which subset of the messages any individual Consumer in a ConsumerGroup will receive.

Lastly, in Kafka, scaling is a one-way street.&nbsp; Although an admin can add Partitions to a Topic, there is currently no way to reduce the number of Partitions.&nbsp; Once you have scaled up, you are stuck.

In Pravega, we implement Segments in a very different way.&nbsp; First, we instrument Streams so that they can react automatically to changes in rates of data input. &nbsp;If a Stream’s ingest rate goes above a certain threshold, Segments are added (by subdividing existing Segments), therefore increasing overall parallelism of consumption.&nbsp; If the rate goes below a certain threshold, Segments are merged.&nbsp; All of this is subject to a developer specified scaling policy that allows this behavior to be tuned to the needs of the application.

We have also added operations to the Pravega API to provide Consumer applications hooks to measure the rate of Events written to a Stream and get notified when a Stream scales up and scales down.&nbsp;&nbsp; That way, the Consumer application can be designed to react and adjust its capacity in sync with changes in the capacity of the Stream(s) it is consuming.&nbsp; This is absolutely tailor made for Streaming engines like Flink to adjust processing parallelism.

==No Data Loss==

Real business value can be derived from the streamed data, so any data loss should be avoided.&nbsp; Data, once written, should be immutable and never change or go missing, even in the presence of failures.

In Kafka, there are many ways in which data can be lost.&nbsp; First, there is no way to guarantee data is persistent even when the write operation is acknowledged to the Producer.&nbsp; There are various tuning parameters on Brokers and Topics that can reduce the window of potential data loss, but it not possible to guarantee no data loss.&nbsp; There are entire [http://www.slideshare.net/JiangjieQin/no-data-loss-pipeline-with-apache-kafka-49753844 seminars] dedicated on how to painstakingly tweek a Kafka system to reduce data loss.&nbsp; Often times at a significant increase in latency.

In our solution, no write to a Stream is acknowledged nor is the data visible to a Consumer before that data has been persisted to durable storage. It is not possible in our approach to lose data, short of catastrophic data center wide failure.&nbsp; Once written to a Stream, data won’t change or go missing; ever.&nbsp; And by the way, we do this without the developer being forced to sacrifice latency.

==Exactly Once Delivery Guarantees==

Producers use [https://asdwiki.isus.emc.com:8443/display/NAUT/Comparing+Pravega+and+Apache+Kafka Transactions] to ensure data is written exactly once even if they fail. &nbsp;Events are delivered to the Consumer in a predictable order, making it simple for a Consumer to be configured to receive elements in order and exactly once.&nbsp; The exactly once guarantee can be made in the presence of Consumer, Producer, or service failures.

Kafka can provide exactly once semantics only in the presence of Consumer failures, but in the presence of producer failures or server failures, it can provide only at least once semantics. In the presence of correlated server failures (losing power to a whole rack or data center), Kafka is reduced to “best effort”.

Our system provides exactly once in all cases.

==Ordering Guarantees==

Pravega provides the following ordering guarantees:

# Events with the same RoutingKey are consumed by a Consumer in the order they were published into Pravega
# Events with different routingKeys sent to a specific Consumer will always be seen in the same order even if the Consumer backs up and re-reads them.
# If there are multiple Consumers reading a Stream and they re-read the stream from an earlier Position, they will receive the same Events in the same order.

Kafka cannot guarantee consistent replay.&nbsp;

With our API, it is possible for a Consumer to replay a Stream from any Position in the Stream and receive the same set of Events in the same order each time. This holds even in the presence of failure.

While Kafka does allow a Consumer to read from any offset in the Partition, the order of messages may be different between replays.&nbsp; There are several ways this could happen in Kafka:

* Broker failure: A message (messageA) is written at a given offset and consumed by a Consumer before it is persisted.&nbsp; The Broker that accepted the write crashes before the messageA is persisted.&nbsp; A new Broker takes over but that offset will not contain the message
* Producer failure: A Producer produces a message (messageA), crashes before it receives the ack from the Broker.&nbsp; When the Producer recovers, it republishes the same message

&nbsp;

==Transactions==

Pravega provides a Transaction operation on its Producer interface.&nbsp;

An application would use a Transaction if there were a set of Events it wanted to submit, as a batch, and have all of those Events made available for consumers.&nbsp; The Transaction also provides the possibility for the application to forget about those Events entirely.

An application, such as a Flink job, could execute some algorithm, generating a set of intermediate Events to be made available for further downstream processing.&nbsp; Using a Transaction, the Events could be gathered in a Transaction, and then once the processing is done (eg a time window has been completed, or an upstream watermark is encountered), the application would commit the Transaction, making those Events visible downstream.&nbsp; If the process failed (eg a machine crash, or some error condition detected), the Transaction could be dropped (or a timeout on the Transaction would expire).&nbsp; This makes it simpler to build fault tolerant applications.&nbsp; See also [https://asdwiki.isus.emc.com:8443/display/NAUT/Comparing+Pravega+and+Apache+Kafka Process Chaining], below.

This is a different facility than Producer side batching in memory, because Transactions have the same durability guarantees as Streams.&nbsp; If a Producer crashes, the Transaction, and all the Events successfully published into it are still there; the Producer can recover, and pick up the Transaction where it was left off, or simply drop the Transaction and start its processing over again.

==Process Chaining in a Streaming Pipeline==

Stream processing engines, like Flink, deploy applications as a graph of processes (often called jobs) distributed across a cluster.&nbsp; Jobs have source(s) and sink(s) providing input and output respectively to the job.&nbsp;&nbsp; One example application using Flink to address a factory automation use case is shown in the following figure:

[[image:Picture 1|624x368px|ca085a7923f44dac5e272b3ccfc97458]]

&nbsp;

A set of sensor data from the factory floor is consumed into the stream processing application and converted into a messaging system (queue/Topic/Stream) called a “Raw Sensor Stream”.&nbsp; The engine deploys a set of jobs, such as a “Sessionize job”, “Temperature Threshold Alerting” job, etc.&nbsp; The “Sessionize job”, for example, consumes from the “Raw Sensor Stream” (source) and groups the individual data items into a “session” on a window of time or some other criteria.&nbsp; These sessions are then output to a sink (“Sessionized Sensor Stream”).

The jobs can exchange information in a variety of ways, for example using messaging, shared databases like Cassandra or MySQL, or shared file systems like HDFS or NFS.&nbsp; The factory automation example could have used HDFS as sources and sinks instead of a messaging system.

One approach is to use Kafka as sources and sinks.&nbsp; This makes it fairly easy to chain the jobs together.&nbsp; The factory automation example could be built using Kafka to implement the “Raw Sensor Stream” and the “Sessionized Sensor Stream”.&nbsp; Building Spark or Flink jobs using Kafka this way is fairly popular.&nbsp;

However, this approach starts getting complicated when the developer considers failure situations.&nbsp; Kafka does not provide “exactly once” delivery semantics.&nbsp; Therefore when jobs crash, it is quite possible that messages are re-published after job recovery.&nbsp; Many developers use HDFS as a sink, relying on application-specific techniques to avoid data duplication.&nbsp; A combination of Kafka and HDFS makes the deployment architecture harder to build and maintain.&nbsp; And we haven’t even talked about the additional complexity in the jobs to deal with issues related to ordering, durability etc.

We built Pravega in a way that makes developing Spark or Flink applications easier.&nbsp; Pravega’s ordering guarantees, exactly once delivery semantics and durability guarantees make writing jobs easier.&nbsp; Using Pravega, the developer does not need to resort to using something like HDFS to achieve exactly once semantics.

This is one example of where Prevega’s Transaction feature shines.&nbsp; A job can use a Transaction to write out data to a Prevega Stream (sink) as it comes in. When it performs a checkpoint it can commit the Transaction and begin a new one. Because a Transaction is atomic, and cannot be committed more than once, guaranteeing every data item ends up in the Stream exactly once, even in the face of jobs crashing and restarting.

==Built-in Multiprotocol Access with ECS==

EMC product implementations of Pravega use ECS as the implementation of Tier-2 storage.&nbsp;&nbsp;

Amongst the many benefits of using ECS to store the bulk of Stream Data, customers can access Stream data using “catch-up” reads via any of the various protocols (HDFS, S3, NFS) provided by ECS.&nbsp; This makes it very easy for customers to build HDFS based Map-Reduce jobs, for example, that consume older data from Streams without impacting other jobs that are tailing Streams.

In Kafka, customers would have to build processing pipelines to copy the data out of Kafka into S3 or into an HDFS system.&nbsp; While all of this is doable, and systems like Kafka Connectors was built to do this, the additional complexity of maintaining the data copying systems and the additional storage burden implied by copying the data makes this approach difficult to manage and expensive to maintain.

==Cross-Geo Access to Stream Data with ECS==

Another benefit of using ECS is Geo.&nbsp; This unique feature of ECS allows Streams to be geo-replicated over the WAN, making Stream data available for remote processing.&nbsp;

For example, we could have a small “edge” cluster operating on an oil rig, collecting the stream of monitoring data coming off the machines on the oil platform.&nbsp; This Stream of data could be geo replicated, along with Streams coming from other oil platforms, and made available to a central data center for complex, batch-oriented analysis.&nbsp;

Geo-access to Streaming data can also be used as part of disaster recovery scenarios.

These types of operation, and similar geo scenarios, are all easy to implement when Pravega Tier-2 is implemented using ECS.&nbsp; Although it is possible to replicate data in Kafka using a separate tool (Kafka MirrorMaker), that approach introduces yet another tool into the cluster that needs to be managed and maintained.

==Enhanced Data Protection with ECS==

In addition to the benefits mentioned above, using ECS for Tier-2 also provides us:

* Efficient data protection through erasure coding
* Additional data protection through data integrity checking
* Secure data through encryption at rest.

=Key differentiators between Pravega and Kafka=

# Pravega exploits the qualities of two different software defined storage techniques matching the requirements of append-only log data access patterns. &nbsp;Kafka uses direct attached storage for all data access
# Pravega uses a Segment Container to multiplex reads and writes across Streams for more efficient use of storage.&nbsp; Kafka uses separate sets of files per Partition. &nbsp;
# Segment Containers, together with tiered storage allows Prevega to avoid performance variability seen in Kafka systems due to Kafka’s reliance on the OS cache.
# In Pravega the size of a Stream is limited by storage capacity in the cluster.&nbsp; In Kafka, a Partition is limited by the amount of storage on the smallest node in the cluster.
# Pravega allows Segments to dynamically scale up and down, based on rate of incoming Events, and it provides programming model hooks to allow consumers to adjust to Segment scaling.&nbsp; In Kafka, it is a manual, admin task to increase the number of Partitions in a Topic.&nbsp; There is no way to reduce the number of Partitions.&nbsp; There is no programming model notification to consumers that the Partition number has changed.
# Pravega does not permit data loss.&nbsp; When a publish operation is ACK’d to the Producer, the Event will never be lost.&nbsp; In Kafka, because it uses memory replication to protect data, there are numerous situations where Messages can be lost after the ACK.
# Pravega provides exactly once delivery semantics and strict ordering guarantees, making it much easier to build fault tolerant applications.&nbsp; Kafka cannot make these guarantees.
# Pravega provides consistent ordering of Events when consumers replay from a given position in the Stream.&nbsp; Kafka cannot guarantee consistent ordering of Messages across replay.
# Pravega achieves its ordering, delivery and durability guarantees without a severe performance penalty.&nbsp; Unlike Kafka, which uses memory to make writes more efficient, Pravega takes a different approach. Pravega uses memory to speed up reads.
# Pravega provides Transactions; Kafka does not.

It would not be easy for Kafka to duplicate the additional functionality provided by Pravega without a significant re-architecture.&nbsp; Therefore adding these features to the existing Kafka code base was not considered feasible and motivated our introduction of a new approach to using append-only Logs for streaming that we call Pravega.&nbsp;

