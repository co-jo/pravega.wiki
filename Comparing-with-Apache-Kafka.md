Comparing Pravega and Apache Kafka
==================================

-   [Overview](#ComparingPravegaandApacheKafka-Overview)

-   [Pravega and Kafka – Similar Concepts](#ComparingPravegaandApacheKafka-Pravegaa)

-   [Kafka – A Good Start](#ComparingPravegaandApacheKafka-Kafka–AG)

-   [Characteristics of Pravega](#ComparingPravegaandApacheKafka-Characte)

    -   [Thoughtful use of Software Defined Storage – Tiering](#ComparingPravegaandApacheKafka-Thoughtf)

    -   [Infinite Retention](#ComparingPravegaandApacheKafka-Infinite)

    -   [Multiplexing Persistence Across Streams to Optimize I/O](#ComparingPravegaandApacheKafka-Multiple)

    -   [Avoid Other Limitations of Local Storage](#ComparingPravegaandApacheKafka-AvoidOth)

    -   [Auto Scaling – Segments vs Partitions](#ComparingPravegaandApacheKafka-AutoScal)

    -   [No Data Loss](#ComparingPravegaandApacheKafka-NoDataLo)

    -   [Exactly Once Delivery Guarantees](#ComparingPravegaandApacheKafka-ExactlyO)

    -   [Ordering Guarantees](#ComparingPravegaandApacheKafka-Ordering)

    -   [Transactions](#ComparingPravegaandApacheKafka-Transact)

    -   [Process Chaining in a Streaming Pipeline](#ComparingPravegaandApacheKafka-ProcessC)

    -   [Built-in Multiprotocol Access with ECS](#ComparingPravegaandApacheKafka-Built-in)

    -   [Cross-Geo Access to Stream Data with ECS](#ComparingPravegaandApacheKafka-Cross-Ge)

    -   [Enhanced Data Protection with ECS](#ComparingPravegaandApacheKafka-Enhanced)

-   [Key differentiators between Pravega and Kafka](#ComparingPravegaandApacheKafka-Keydiffe)

Overview
========

Pravega and Apache Kafka have much in common, they are both based on the append-only log data structure and both can be used in messaging systems.  However, there are significant differences in approach.  This document is compares Pravega and Apache Kafka.

We assume the reader is familiar with [Kafka](http://kafka.apache.org/) concepts as well as [Pravega concepts](../../../display/NAUT/Pravega+Concepts).

Pravega and Kafka – Similar Concepts
====================================

[Jay Krep’s article](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) showed the industry the importance of append-only log based data structures for truly scale-out distributed infrastructure.  Apache Kafka has been a very successful scale-out open source distributed system based on the append-only log data structure.  

Pravega has similar heritage of append-only logs and has similar programming model concepts as Kafka; but also some critical differences.

The following table compares the key programming model concepts:

 

| **Kafka Concept** | **Pravega Analogous Concept** | **Comments**                                                                                                                                                                                                                                                                                      |
|-------------------|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Topic             | Stream                        |                                                                                                                                                                                                                                                                                                   |
| Partition         | Stream Segment                | Although similar, Stream Segments provide much more flexibility in scaling up and down, how the client is notified of changes in scale, and how the admin can configure when scaling happens                                                                                                      |
| Replicas          | &lt;none&gt;                  | Kafka exposes the data protection model (replicas) in the programming model and the control plane.  Managing replicas is a customer pain point for Kafka in production.  Pravega relies on the storage layer for data protection, simplifying the programming model and the administration model. |
| Message           | Event                         | Kafka has a bit more metadata (eg CRC field) associated with a Message.                                                                                                                                                                                                                           |
| Producer          | Producer                      |                                                                                                                                                                                                                                                                                                   |
| Consumer          | Consumer                      |                                                                                                                                                                                                                                                                                                   |
| ConsumerGroup     | ConsumerGroup                 |                                                                                                                                                                                                                                                                                                   |
| /bin              | StreamController              | Pravega provides runtime APIs for the control plane.  Kafka provides shell scripts.                                                                                                                                                                                                               |
| &lt;none&gt;      | Transactions                  | Kafka does not have the concept of atomic commits of batches of Events                                                                                                                                                                                                                            |
| Broker            | Pravega Node                  | These concepts are roughly equivalent; see comment on Replicas, above.  A critical difference is that Brokers store some consumer state whereas a Pravega node does not.                                                                                                                          |

In fact, programming model can be the same.  We plan on developing a Kafka API on top of Pravega that provides compatibility with Kafka in the data path, allowing existing Kafka applications to work with Pravega, but also exposing additional Pravega features over and above what is provided in Kafka.  Of course, there are significant implementation differences that would prevent compatibility at the control plane.

Despite the similarities between Pravega and Kafka, there are some fundamental weaknesses in Kafka that we outline next and because of those weaknesses we were encouraged to take a different approach.  We outline the fundamental differences between Kafka and Pravega in the last section. 

Kafka – A Good Start
====================

Kafka was not built with streaming applications in mind.  As developers have tried to use Kafka for streaming, they have encountered several critical shortcomings of Kafka:

1.  **Durability is fuzzy.**  Strict durability implies that once a write operation is acknowledged by a system, the data ***cannot*** disappear.  Strict durability, with no possibility of data loss, requires data to be persisted to durable media (disk).  Kafka configuration does not provide for this guarantee, therefore Kafka’s durability semantics are weak; no configuration prevents the possibility of data loss. What is a developer supposed to do with “mostly durable”?  This makes it harder to build fault tolerant applications that have consistent behavior.

2.  **Durability - Performance tradeoff**. Kafka writes message data in a read friendly way, but this is very costly on write. To mitigate this cost, Kafka keeps the message data in RAM. To make messages fully durable would incur a very significant performance penalty.  The most durable configuration of Kafka (which still has a data loss window) has worse performance than the Kafka configuration minimizing durability.

3.  **Performance variation**.  Because of reliance on OS caching and other techniques, Kafka provides reasonably good performance for reading and writing at the tail of the Partition.  However, as the number of such Partitions increase, pressure on the OS cache degrades the performance of tail reads and writes.  Furthermore, for consumers not reading from the tail, performance drops significantly.

4.  **Topic Partitions are a scaling bottleneck**.   ~~Replace this with observation that 1000 partitions caused performance to drop off.  We cannot find the reference.

5.  **Topics cannot scale dynamically**.  Each topic is created with an initial number of partitions.  To accommodate a growing number of consumers, new partitions can be added, but this is a manual control plane operation.  Adding partitions changes the way messages appear in which partitions, [potentially altering the semantics for the consumers](http://www.confluent.io/blog/how-to-choose-the-number-of-topicspartitions-in-a-kafka-cluster/).  Furthermore, there is no way to reduce the number of partitions on a topic, to cope with decreased demand on a topic. 

6.  **Uncertain consistency**.  Depending on configuration, a message may be available before it is acknowledged to the producer. This means that in the presence of failure, two consumer.consume calls on the same partition at the same offset will return different sets of data. Under various modes this results in messages apparently being inserted, going missing or being reordered.

7.  **No guaranteed de-duplication.** Under a number of different circumstances (connections dropped, producer failure, etc.), messages can be duplicated in the broker. Because messages are written in batches that the broker does not inspect, it cannot dedupe messages. Instead a messageId is provided to the consumer, so that it can perform its own deduplication. But with no knowledge of what sort of failure might have happened at which point before it received the message, it cannot guarantee deduplication unless it compares each incoming messageId against all previous ones (Requiring IDs to be held for all time). This makes exactly once semantics impossible in practice. It is much more difficult to build applications that need to deal with duplicate messages (at least once delivery semantics).

8.  **No Transactional writes**.  Kafka does not support the ability for a producer to publish a set of messages and have them written atomically. This feature is critical for allowing one exactly once system to send messages to another exactly once system.

Characteristics of Pravega
==========================

Based on an analysis of how streaming applications and streaming engines such as Flink work, we can identify some areas where a proper streaming storage solution would be a superior alternative to Kafka. 

 

Thoughtful use of Software Defined Storage – Tiering
----------------------------------------------------

Append-only log based systems have three distinct data access patterns: low latency writes at the “tail” of the log; low-latency reads from the “tail”; and high throughput “catch-up reads” from the entire log.  Real time streaming applications, such as IoT, real-time analytics or system monitoring require quick availability of data.  Other applications, such as machine learning model training, high through put analytics,  and other batch-oriented applications rely on being able to efficiently read through historical data from the logs. 

One style of persistence does not fit all needs.

Unlike Kafka, which relies simply on local storage for persistence, Pravega uses a couple of Software Defined Storage approaches to address the data access patterns for logs.   We use a combination of in memory cache (protected by [Twitter’s Distributed Log](https://blog.twitter.com/2015/building-distributedlog-twitter-s-high-performance-replicated-log-service) and [Apache BookKeeper](http://bookkeeper.apache.org/)) for low latency reads and writes at the tail, and we use scale-out SDS approaches such as ECS for high throughput, high capacity, and inexpensive storage for the bulk of the log.  We also take advantage of read-ahead caching for even better throughput.

Infinite Retention
------------------

Data should be stored for a configurable amount of time so that certain applications can “catch up” by reading the older part of a Stream.  If the cost of storage can be reduced sufficiently, there should be no reason to ever delete data.

Again, tiering storage helps us.  For optimal performance, Tier-1 storage should be configured with low latency storage such as SSD or even non-volatile memory.  This type of memory is expensive, most customers cannot afford to store all the Event data in expensive storage and nor do they need to.  Pravega automatically moves data from Tier-1 to less expensive Tier-2 when the data is no longer at the “tail” of the Stream. Because the cost of retaining data is reduced to that of archival storage, customers aren’t compelled to quickly delete old data.

Multiplexing Persistence Across Streams to Optimize I/O
-------------------------------------------------------

In Kafka, each Partition writes to a separate file (actually 2 files).  For systems, like machine metrics collection, which involve millions of small data records, this can become a performance bottleneck. 

Pravega multiplexes appends from multiple different Segments (from multiple different Streams).  The key component is called a SegmentContainer.  A SegmentContainer coordinates appends from multiple different Segments so the Event data is persisted quickly and with multiple appends to different Segments happening on one I/O operation.  With this approach we achieve:

-   Much better throughput, especially when we have many small append operations

-   Much better average latency and overall more consistent latencies across all the Pravega append operations

-   No scaling limitation due to file descriptors; we don’t keep a separate file open per Segment in Tier1, therefore we avoid related scalability problems that Kafka has.

Avoid Other Limitations of Local Storage
----------------------------------------

Streams are essentially unlimited in length.  There should be no throughput degradation regardless the number or size of Streams, the number of Producers or Consumers.

In Pravega, catch up reads and tail reads come from different pools of dedicated memory, so those data access patterns do not interfere with each other.

With Kafka, the size of a Partition is limited by the smallest available storage capacity of any node in the cluster.  With Pravega, the size of a Segment is limited only by the overall storage capacity of the *entire cluster*.

Auto Scaling – Segments vs Partitions
-------------------------------------

In Kafka, the number of Partitions determines the amount of parallelism you can have on the consumption side.  If a Topic has 10 Partitions, you can have a maximum of 10 Consumers in a ConsumerGroup consuming the messages in the Topic, one per Partition.

In Kafka, an admin can increase the amount of parallelism by increasing the number of Partitions.  This is a heavy operation at the control plane; a manual operation done by an admin at the command line.  Furthermore, this is very disruptive as this changes which subset of the messages any individual Consumer in a ConsumerGroup will receive.

Lastly, in Kafka, scaling is a one-way street.  Although an admin can add Partitions to a Topic, there is currently no way to reduce the number of Partitions.  Once you have scaled up, you are stuck.

In Pravega, we implement Segments in a very different way.  First, we instrument Streams so that they can react automatically to changes in rates of data input.  If a Stream’s ingest rate goes above a certain threshold, Segments are added (by subdividing existing Segments), therefore increasing overall parallelism of consumption.  If the rate goes below a certain threshold, Segments are merged.  All of this is subject to a developer specified scaling policy that allows this behavior to be tuned to the needs of the application.

We have also added operations to the Pravega API to provide Consumer applications hooks to measure the rate of Events written to a Stream and get notified when a Stream scales up and scales down.   That way, the Consumer application can be designed to react and adjust its capacity in sync with changes in the capacity of the Stream(s) it is consuming.  This is absolutely tailor made for Streaming engines like Flink to adjust processing parallelism.

No Data Loss
------------

Real business value can be derived from the streamed data, so any data loss should be avoided.  Data, once written, should be immutable and never change or go missing, even in the presence of failures.

In Kafka, there are many ways in which data can be lost.  First, there is no way to guarantee data is persistent even when the write operation is acknowledged to the Producer.  There are various tuning parameters on Brokers and Topics that can reduce the window of potential data loss, but it not possible to guarantee no data loss.  There are entire [seminars](http://www.slideshare.net/JiangjieQin/no-data-loss-pipeline-with-apache-kafka-49753844) dedicated on how to painstakingly tweek a Kafka system to reduce data loss.  Often times at a significant increase in latency.

In our solution, no write to a Stream is acknowledged nor is the data visible to a Consumer before that data has been persisted to durable storage. It is not possible in our approach to lose data, short of catastrophic data center wide failure.  Once written to a Stream, data won’t change or go missing; ever.  And by the way, we do this without the developer being forced to sacrifice latency.

Exactly Once Delivery Guarantees
--------------------------------

Producers use [Transactions](https://asdwiki.isus.emc.com:8443/display/NAUT/Comparing+Pravega+and+Apache+Kafka#ComparingPravegaandApacheKafka-Transactions) to ensure data is written exactly once even if they fail.  Events are delivered to the Consumer in a predictable order, making it simple for a Consumer to be configured to receive elements in order and exactly once.  The exactly once guarantee can be made in the presence of Consumer, Producer, or service failures.

Kafka can provide exactly once semantics only in the presence of Consumer failures, but in the presence of producer failures or server failures, it can provide only at least once semantics. In the presence of correlated server failures (losing power to a whole rack or data center), Kafka is reduced to “best effort”.

Our system provides exactly once in all cases.

Ordering Guarantees
-------------------

Pravega provides the following ordering guarantees:

1.  Events with the same RoutingKey are consumed by a Consumer in the order they were published into Pravega

2.  Events with different routingKeys sent to a specific Consumer will always be seen in the same order even if the Consumer backs up and re-reads them.

3.  If there are multiple Consumers reading a Stream and they re-read the stream from an earlier Position, they will receive the same Events in the same order.

Kafka cannot guarantee consistent replay. 

With our API, it is possible for a Consumer to replay a Stream from any Position in the Stream and receive the same set of Events in the same order each time. This holds even in the presence of failure.

While Kafka does allow a Consumer to read from any offset in the Partition, the order of messages may be different between replays.  There are several ways this could happen in Kafka:

-   Broker failure: A message (messageA) is written at a given offset and consumed by a Consumer before it is persisted.  The Broker that accepted the write crashes before the messageA is persisted.  A new Broker takes over but that offset will not contain the message

-   Producer failure: A Producer produces a message (messageA), crashes before it receives the ack from the Broker.  When the Producer recovers, it republishes the same message

 

Transactions
------------

Pravega provides a Transaction operation on its Producer interface. 

An application would use a Transaction if there were a set of Events it wanted to submit, as a batch, and have all of those Events made available for consumers.  The Transaction also provides the possibility for the application to forget about those Events entirely.

An application, such as a Flink job, could execute some algorithm, generating a set of intermediate Events to be made available for further downstream processing.  Using a Transaction, the Events could be gathered in a Transaction, and then once the processing is done (eg a time window has been completed, or an upstream watermark is encountered), the application would commit the Transaction, making those Events visible downstream.  If the process failed (eg a machine crash, or some error condition detected), the Transaction could be dropped (or a timeout on the Transaction would expire).  This makes it simpler to build fault tolerant applications.  See also [Process Chaining](https://asdwiki.isus.emc.com:8443/display/NAUT/Comparing+Pravega+and+Apache+Kafka#ComparingPravegaandApacheKafka-ProcessChaininginaStreamingPipeline), below.

This is a different facility than Producer side batching in memory, because Transactions have the same durability guarantees as Streams.  If a Producer crashes, the Transaction, and all the Events successfully published into it are still there; the Producer can recover, and pick up the Transaction where it was left off, or simply drop the Transaction and start its processing over again.

Process Chaining in a Streaming Pipeline
----------------------------------------

Stream processing engines, like Flink, deploy applications as a graph of processes (often called jobs) distributed across a cluster.  Jobs have source(s) and sink(s) providing input and output respectively to the job.   One example application using Flink to address a factory automation use case is shown in the following figure:

<img src="./media/image1.png" width="624" height="368" />

 

A set of sensor data from the factory floor is consumed into the stream processing application and converted into a messaging system (queue/Topic/Stream) called a “Raw Sensor Stream”.  The engine deploys a set of jobs, such as a “Sessionize job”, “Temperature Threshold Alerting” job, etc.  The “Sessionize job”, for example, consumes from the “Raw Sensor Stream” (source) and groups the individual data items into a “session” on a window of time or some other criteria.  These sessions are then output to a sink (“Sessionized Sensor Stream”).

The jobs can exchange information in a variety of ways, for example using messaging, shared databases like Cassandra or MySQL, or shared file systems like HDFS or NFS.  The factory automation example could have used HDFS as sources and sinks instead of a messaging system.

One approach is to use Kafka as sources and sinks.  This makes it fairly easy to chain the jobs together.  The factory automation example could be built using Kafka to implement the “Raw Sensor Stream” and the “Sessionized Sensor Stream”.  Building Spark or Flink jobs using Kafka this way is fairly popular. 

However, this approach starts getting complicated when the developer considers failure situations.  Kafka does not provide “exactly once” delivery semantics.  Therefore when jobs crash, it is quite possible that messages are re-published after job recovery.  Many developers use HDFS as a sink, relying on application-specific techniques to avoid data duplication.  A combination of Kafka and HDFS makes the deployment architecture harder to build and maintain.  And we haven’t even talked about the additional complexity in the jobs to deal with issues related to ordering, durability etc.

We built Pravega in a way that makes developing Spark or Flink applications easier.  Pravega’s ordering guarantees, exactly once delivery semantics and durability guarantees make writing jobs easier.  Using Pravega, the developer does not need to resort to using something like HDFS to achieve exactly once semantics.

This is one example of where Prevega’s Transaction feature shines.  A job can use a Transaction to write out data to a Prevega Stream (sink) as it comes in. When it performs a checkpoint it can commit the Transaction and begin a new one. Because a Transaction is atomic, and cannot be committed more than once, guaranteeing every data item ends up in the Stream exactly once, even in the face of jobs crashing and restarting.

Built-in Multiprotocol Access with ECS
--------------------------------------

EMC product implementations of Pravega use ECS as the implementation of Tier-2 storage.  

Amongst the many benefits of using ECS to store the bulk of Stream Data, customers can access Stream data using “catch-up” reads via any of the various protocols (HDFS, S3, NFS) provided by ECS.  This makes it very easy for customers to build HDFS based Map-Reduce jobs, for example, that consume older data from Streams without impacting other jobs that are tailing Streams.

In Kafka, customers would have to build processing pipelines to copy the data out of Kafka into S3 or into an HDFS system.  While all of this is doable, and systems like Kafka Connectors was built to do this, the additional complexity of maintaining the data copying systems and the additional storage burden implied by copying the data makes this approach difficult to manage and expensive to maintain.

Cross-Geo Access to Stream Data with ECS
----------------------------------------

Another benefit of using ECS is Geo.  This unique feature of ECS allows Streams to be geo-replicated over the WAN, making Stream data available for remote processing. 

For example, we could have a small “edge” cluster operating on an oil rig, collecting the stream of monitoring data coming off the machines on the oil platform.  This Stream of data could be geo replicated, along with Streams coming from other oil platforms, and made available to a central data center for complex, batch-oriented analysis. 

Geo-access to Streaming data can also be used as part of disaster recovery scenarios.

These types of operation, and similar geo scenarios, are all easy to implement when Pravega Tier-2 is implemented using ECS.  Although it is possible to replicate data in Kafka using a separate tool (Kafka MirrorMaker), that approach introduces yet another tool into the cluster that needs to be managed and maintained.

Enhanced Data Protection with ECS
---------------------------------

In addition to the benefits mentioned above, using ECS for Tier-2 also provides us:

-   Efficient data protection through erasure coding

-   Additional data protection through data integrity checking

-   Secure data through encryption at rest.

Key differentiators between Pravega and Kafka
=============================================

1.  Pravega exploits the qualities of two different software defined storage techniques matching the requirements of append-only log data access patterns.  Kafka uses direct attached storage for all data access

2.  Pravega uses a Segment Container to multiplex reads and writes across Streams for more efficient use of storage.  Kafka uses separate sets of files per Partition.  

3.  Segment Containers, together with tiered storage allows Prevega to avoid performance variability seen in Kafka systems due to Kafka’s reliance on the OS cache.

4.  In Pravega the size of a Stream is limited by storage capacity in the cluster.  In Kafka, a Partition is limited by the amount of storage on the smallest node in the cluster.

5.  Pravega allows Segments to dynamically scale up and down, based on rate of incoming Events, and it provides programming model hooks to allow consumers to adjust to Segment scaling.  In Kafka, it is a manual, admin task to increase the number of Partitions in a Topic.  There is no way to reduce the number of Partitions.  There is no programming model notification to consumers that the Partition number has changed.

6.  Pravega does not permit data loss.  When a publish operation is ACK’d to the Producer, the Event will never be lost.  In Kafka, because it uses memory replication to protect data, there are numerous situations where Messages can be lost after the ACK.

7.  Pravega provides exactly once delivery semantics and strict ordering guarantees, making it much easier to build fault tolerant applications.  Kafka cannot make these guarantees.

8.  Pravega provides consistent ordering of Events when consumers replay from a given position in the Stream.  Kafka cannot guarantee consistent ordering of Messages across replay.

9.  Pravega achieves its ordering, delivery and durability guarantees without a severe performance penalty.  Unlike Kafka, which uses memory to make writes more efficient, Pravega takes a different approach. Pravega uses memory to speed up reads.

10. Pravega provides Transactions; Kafka does not.

It would not be easy for Kafka to duplicate the additional functionality provided by Pravega without a significant re-architecture.  Therefore adding these features to the existing Kafka code base was not considered feasible and motivated our introduction of a new approach to using append-only Logs for streaming that we call Pravega.
