Stream
======

We use the term Stream to refer to a theoretically infinite stream of bytes based on append-only logs.  Streams can be appended to at the tail (front) of the Stream and consumed from any point in the Stream. Streams can be consumed in parallel by any number of consumers.

Streaming Storage then, describes the system that allows developers to manipulate these streams.  This document is an overview of the key concepts in the Streaming Storage Programming model. 

Streaming Storage is a new software defined storage primitive based on the append-only log data structure. Streaming Storage can implement applications that rapidly ingest information into Tier-2, messaging systems similar to Apache Kafka, NoSQL databases such as a Time Series Database (TSDB), workflow engines, event-oriented applications and many other systems. Jay Kreps speculates on some of the many  uses for append-only logs [here](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying).

EMC is building Streaming Storage using open source.

![pravega high level architecture](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/pravega.arch.png)

A Streaming Client Java library is provided for building client-side applications such as analytics applications using Flink, Kafka applications using a bespoke Kafka-compliant API and other applications such as a TSDB.

The Streaming Storage Service itself provides a data plane API (Pravega Node) for publishing and consuming Streams as well as a control plane API (Stream Controller) for creating and updating Streams.

We optimize the way Stream data is stored by combining and tiering two different types of storage: Tier 1 storage (low latency) and Tier 2 storage (highly scalable, cheap, high throughput).

Software Deployment
===================

The following is a representation of the software deployed in a Streaming Storage system:

![pravega deployment architecture](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/deployment.arch.png)

Streaming Storage is a distributed system deployed to a cluster.  Client applications are deployed with a Streaming Client library containing the client-side implementation of the Streaming Storage API. 

The Streaming Client library manages the interaction between client code and the Streaming Storage system via TCP sockets and a wire protocol.

The server side consists of one or more Streaming Storage Clusters deployed into a data center. A Streaming Storage Cluster is comprised of a set of Pravega Nodes, a cluster of Stream Controllers and a Zookeeper cluster.  Also associated with the Streaming Storage Cluster are a Tier-1 Storage System (Twitter's Distributed Log and Apache BookKeeper) and a Tier 2 Storage system (usually HDFS or similar kind).  Tier-2 Storage may be co-deployed on the same hardware or it may be deployed remotely.

A Stream Controller manages the control plane of the system, keeping information about which Streams exist in the system, how many Segments there are per Stream etc.  A Stream Controller provides an API to create Streams and other control plane operations.  Streaming Storage cluster state is maintained in a combination of Zookeeper and Tier-2; the Stream Controller itself is essentially stateless.

Stream Controllers are organized into a quorum of an odd number of instances.  One Stream Controller is the “leader” that processes requests from clients; other instances are passive followers. 

Key Concepts
============

The following is a description of the key concepts in Streaming Storage.

Stream, Events and Segments
---------------------------

The key data structure in our system is the **Stream**.   A Stream is a named collection of data items (Events).  A Stream is *roughly* analogous to a Topic in Apache Kafka.  A Stream can theoretically be infinite in size.

![Event Segments](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/events.segments.png) 

An **Event** is the fundamental atom of data in our system.  It consists of a Payload and Event Metadata.  The Payload is the application-specific information item like an IoT sensor reading or web data associated with a user click on a website.  It is a sequence of bytes corresponding to a serialized object.  Event metadata is information about the event itself consisting of a Tag, a Length field and a Timestamp.  The Tag contains an opaque control signal used internally in our system.  The Length is the number of bytes in the Payload. The Timestamp contains the value on the client’s clock when the Event was published into Streaming Storage.  Every Event has a Routing Key.  A Routing Key is a String that allows our system to determine which Events are related.  A Routing Key is often derived from data naturally occurring in the Event, something like "customer-id" or "machine-id", but it could also be some artificial String such as a UUID or a monotonically increasing number.

A Stream is decomposed into a set of **Segments**. The Segment is the container for Events within the Stream.   You can think of Segments as a mapping between a Routing Key and time.  At any given time, Events published to a Stream within a given value of Routing Key will all appear in the same Segment.

![Segments](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/rk.segment.png)

The number of Segments determines the upper bound of parallelism of consumers within a ConsumerGroup. 

![Segment Consumer Group](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/rk.segment.consumergroup.png)

We will discuss Consumers and ConsumerGroups below, but for now, we can think of Segments as a way to change the parallelism in the system: the more Segments, the more separate, parallel sets of Consumers we can have consuming the Stream.

A Segment is roughly analogous to a Partition in Apache Kafka, but there are many differences.  Unlike Kafka Partitions, the set of Segments in a Stream can grow *and shrink* over time as load increases and decreases. 

![Segments Split Merge](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/segment.split.merge.overtime.png)

Event Routing Keys are hashed to form a "key space" that logically can be represented as a number between 0 and 1.  The key space is then divided into a number of Segments. The number of Segments can vary over time.

A Stream starts out with a configurable number of Segments.  If the rate of Event ingestion into the Stream is constant, the number of Segments won’t change.  However at time T1, the system noted an increase in the ingestion rate and chose to split Segment 1 into two parts.  Before T1, Events with Routing Key that hashes to the upper part of the key space would be placed in Segment 1. After T1, Events that hash to 0.75 in Segment 3 and those that hash to between 0.5 and 0.75 would appear in Segment 2.  After T1, the number of Consumers within any ConsumerGroup consuming the Stream can be increased to cope with the increased rate of Event ingestion.

We also see another increase in scale at time T2, as Segment 0’s range of Routing Key is split into Segment 5 and Segment 4.

Segments covering a contiguous range of the key space can also be merged.  At time T3, Segment 2’s range and Segment 5’s range are merged into Segment 6.

Streaming Storage provides policy to help developers control how and when Segments scale and the hooks to allow applications to react to changes in the number of Segments in a Stream.

Producer, Consumer, ConsumerGroup
---------------------------------

A Producer is a Streaming Storage Client that creates Events and publishes them into Streams.  A Consumer is a Streaming Storage Client that Consumes events from Streams.

![Consumer Client](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/producer.consumer.client.png)

We provide a Java library, called a Streaming Client, which implements a convenient API for Producer and Consumer applications to use.  The Streaming Client library encapsulates the wire protocol that is used to convey requests and responses between Streaming Storage Clients and the Streaming Storage system.

Consumers can consume from any point in the Stream.  Many Consumers will be consuming Events from the tail of the Stream.  These Events will be delivered to consumers as quickly as possible (within 10s of milliseconds of when they were published).  Some Consumers will read from earlier parts of the Stream (called catch-up reads).  The application developer has control over where in the Stream the Consumer starts reading.

Just like in Kafka, developers can organize Consumers into ConsumerGroups.  A ConsumerGroup is a collection of Consumers that together, in parallel, consume Events from a given Stream.  We guarantee that each Event published to a Stream is sent to exactly one Consumer within the ConsumerGroup.

### Ordering Guarantees

Streaming Storage provides the following ordering guarantees:

1.  Events with the same Routing Key are consumed in the order they were published into Streaming Storage
2.  Events with different Routing Keys sent to a specific Consumer will always be seen in the same order even if the Consumer backs up and re-reads them.
3.  If there are multiple Consumers reading a Stream and they all back up and replay the Stream, they will each see the same Events in the same order each time. 

StreamController
----------------

The StreamController is a server side component of the Streaming Storage System that provides an API for control plane operations such as creating and altering Streams and retrieving information about the Streams in the System.

There are usually multiple (recommended at least 3) instances of Stream Controller running in a cluster for high availability.  Information about the Streams in the system is kept in Zookeeper.

Transactions
------------

Pravega supports Transactions.  The idea of a Transaction is that a Producer can "batch" up a bunch of Events and commit them as a unit into a Stream.  This is useful, for example, with Flink jobs, using Pravega as a Sink.  The Flink job can continuously produce results of some data processing and use the Transaction to durably accumulate the results of the processing.  At the end of some sort of time window (for example) the Flink job can commit the Transaction and therefore make the results of the processing available for downstream processing, or in the case of an error, drop the transaction and the results disappear.

A key difference between our Transactions and producer-side batching, is related to durability.  Events added to a Transaction are durable when the Event is ack'd back to the Producer.  However, the Events in the Transaction are NOT visible to consumers until the Transaction is committed by the Producer.  A Transaction is a lot like a Stream; a Transaction is associated with multiple Segments.  When an Event is published into a Transaction, the Event itself is appended to a Segment of the Transaction.  Say a Stream had 23 Segments, when a Transaction is created on that Stream, conceptually that Transaction also has 23 Segments.  When an Event is published into the Transaction, it is routed to the same numbered Segment as if it were published to the Stream itself (if the Event would have been placed in Segment 12 in the "real" Stream, then it will appear in Segment 12 of the Transaction).  When the Transaction is committed, each of the Transaction's Segments is automatically appended to the corresponding Segment in the real Stream.  If the Stream is dropped, the Transaction, all its Segments and all the Events published into the Transaction are removed from the system.

![Transaction Commit](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/trx.commit.png)

Events published into a Transaction are never visible to the Consumer until that Transaction is committed.

Putting the Concepts all together
---------------------------------

The concepts in the programming model are summarized in the following figure:

![Pravega-All-Components](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/putting.all.together.png)

-   Streaming Storage clients are Producers and Consumers.  Producers produce Events into a Stream.  Consumers consume Events from a Stream.  Consumers are grouped into ConsumerGroups to consume a Stream in parallel.
-   Streams contain a set of Events.  Events are appended to the “tail” of the Stream by Producers.  Consumers can consume Events from anywhere in the Stream
-   The StreamController is a server-side component that manages the control plane of the Streaming Storage system.  Streams are created, updated and listed using the StreamController API.
-   Streams are decomposed into Segments.  Each sub-range of RoutingKeys in a given Stream is mapped to a separate Segment.  The number of Segments is a measure of parallelism in the Stream.  Over time, the number of Segments scales up and down to match changes in the rate of Event production into the Stream.
-   Each Segment is stored in a combination of Tier1 and Tier2 storage.  The tail of the Segment is stored in Tier1 providing low latency reads and writes.  The rest of the Segment is stored in Tier2, providing high throughput read access with near-infinite scale and low cost. 

A Note on Tiered Storage
========================

To deliver an efficient implementation of Streams, our system is based on a tiered storage model.  Events can be placed in low latency/high IOPS storage  (Tier1 Storage) and higher throughput storage (Tier2 Storage). Producers and Consumers are oblivious to the tiered storage model from an API perspective. 

Streaming Storage is based on an append-only Log data structure.  As Leigh Stewart [observed](https://blog.twitter.com/2015/building-distributedlog-twitter-s-high-performance-replicated-log-service), there are really three data access mechanisms in a Log:

![Log Anatomy](https://github.com/emccode/pravega/blob/f7ccfc05a9555b5e0720b3c5408b2417673d5b7f/doc/img/anatomy.of.png)

All of the write activity, and much of the read activity happens at the tail of the Log.  Writes are appended to the Log and many clients want to read data as fast as it arrives in the Log.  These two data access mechanisms are dominated by the need for low-latency – low latency writes by producers and near real time access to the published data by consumers. 

Not all consumers read from the tail of the Log; some consumers want to read starting at some arbitrary position in the Log.  These reads are known as *catch-up reads*.  Access to historical data would typically be done by batch analytics jobs, often using HDFS and Map/Reduce.  However with new streaming applications, you can access historical data as well as current data by just accessing the Log.  One approach would be to store all the historical data in SSDs like we do with the tail data, but that can get very expensive and force customers to economize by deleting historical data.  We prefer a mechanism that allows customers to use cost-effective, highly-scalable, high-throughput storage for the historical part of the log,that way they won’t have to decide when to delete historical data.  Basically, if storage is cheap enough, why not keep all of the history?

Tier1 Storage is used to make writing to Streams fast and durable and to make sure reading from the tail of a Stream is as fast as possible.  Tier1 Storage is based on the open sourced Distributed Log implementation from Twitter, which encapsulates Apache Bookkeeper. Though not essential, we presume that the Tier1 Storage will be typically implemented on faster SSDs or even non-volatile RAM.

Tier2 Storage provides a highly-scalable, high-throughput cost-effective storage. We expect this tier to be typically deployed on spinning disks. Streaming Storage asynchronously migrates Events from Tier1 to Tier2 to reflect the different access patterns to stream data.  Tier2 Storage is based on an HDFS model.  We will use HDFS as the implementation for Tier2.
