Log Service
===========

We have changed the name of "Streaming Service" to "Pravega". This document may still contain references to the old names. For now, please replace the word "Stream" with "StreamSegment" and "Streaming Service" with "Pravega" until we finalize the actual renames.

 

-   [Introduction](#LogService-Introduction)

    -   [Motivation](#LogService-Motivation)

    -   [Fundamental Requirements for a Stream Processing Storage System](#LogService-FundamentalRequirementsforaS)

    -   [Terminology](#LogService-Terminology)

-   [Architecture](#LogService-Architecture)

    -   [System Diagram](#LogService-SystemDiagram)

    -   [Node Affinity](#LogService-NodeAffinity)

-   [Components](#LogService-Components)

    -   [StreamContainers](#LogService-StreamContainers)

        -   [StreamContainer Metadata](#LogService-StreamContainerMetadata)

            -   [StreamContainer-Wide Metadata](#LogService-StreamContainer-WideMetadata)

            -   [Per-Stream Metadata](#LogService-Per-StreamMetadata)

        -   [Log Entries](#LogService-LogEntries)

    -   [Thread Model](#LogService-ThreadModel)

    -   [Durable Log](#LogService-DurableLog)

        -   [Replicated Transaction Log Queue](#LogService-ReplicatedTransactionLogQueu)

        -   [In-Memory Transaction Log](#LogService-In-MemoryTransactionLog)

        -   [Replicated Transaction Log](#LogService-ReplicatedTransactionLog)

            -   [Apache BookKeeper](#LogService-ApacheBookKeeper)

            -   [Twitter DistributedLog](#LogService-TwitterDistributedLog)

        -   [Durable Log API](#LogService-DurableLogAPI)

    -   [Read Index](#LogService-ReadIndex)

    -   [Cache](#LogService-Cache)

    -   [Log Synchronizer](#LogService-LogSynchronizer)

    -   [Streaming Service Node](#LogService-StreamingServiceNode)

-   [Streaming Node Organization](#LogService-StreamingNodeOrganization)

    -   [Infrastructure](#LogService-Infrastructure)

    -   [Membership](#LogService-Membership)

    -   [Leadership Management](#LogService-LeadershipManagement)

        -   [Streaming Coordinator](#LogService-StreamingCoordinator)

        -   [Streaming Node Participation](#LogService-StreamingNodeParticipation)

        -   [StreamContainer Manager](#LogService-StreamContainerManager)

        -   [Cluster Organization API](#LogService-ClusterOrganizationAPI)

    -   [Replicated Transaction Log Data Recovery](#LogService-ReplicatedTransactionLogData)

    -   [StreamContainer Recovery](#LogService-StreamContainerRecovery)

-   -   [Bookkeeper recovery](#LogService-Bookkeeperrecovery)

    -   [Recovery Speed](#LogService-RecoverySpeed)

-   [Streaming Service API](#LogService-StreamingServiceAPI)

    -   [Batches/Transactions](#LogService-Batches/Transactions)

    -   [Streaming Client](#LogService-StreamingClient)

    -   [Wire Protocol](#LogService-WireProtocol)

        -   [Examples](#LogService-Examples)

-   [Data Flow](#LogService-DataFlow)

    -   [Streaming Client to Streaming Service Nodes](#LogService-StreamingClienttoStreamingSe)

    -   [Streaming Service Appends](#LogService-StreamingServiceAppends)

    -   [Streaming Service Reads](#LogService-StreamingServiceReads)

    -   [Streaming Service Seal Stream](#LogService-StreamingServiceSealStream)

    -   [Streaming Service Merge Batch](#LogService-StreamingServiceMergeBatch)

This document is describing part of a larger system. 

<embed src="./media/image1.tmp" width="468" height="327" />

Specifically the "Streaming Service" box in this diagram:

For details on the ["Messaging Client" see it's wiki.](https://asdwiki.isus.emc.com:8443/display/NAUT/Nautilus+Messaging+Service)

A description of the distributed log is [here](https://blog.twitter.com/2015/building-distributedlog-twitter-s-high-performance-replicated-log-service). It's Github will eventually be [here](https://github.com/twitter/distributedlog).

Here are the homepages for Flink, BookKeeper, kafka and [zookeeper](https://zookeeper.apache.org/).

Introduction
============

Pravega is a service that can process append-only writes and arbitrary reads with high throughput and low latencies. 

The basic idea behind it is that it buffers incoming data in a very fast and durable medium, and syncs it to a high-throughput (but not necessarily low latency) system in the background, while aggregating multiple operations to a file into a single one.

Motivation
----------

We want to have a service that supports:

-   Streams of data essentially unlimited in length

    -   Reading and appending data only - Updates or writes at an offset are non-goals

-   No throughput degradation when performing small appends

-   Multiple concurrent writers to the same stream of data

-   Reading and writing data from a stream concurrently with relatively low latency between writing and reading

Object stores do not support these three characteristics out of the box. Our goal is to build a system that scales horizontally with these features using an object store for aggregated data.

 

In order to improve performance as much as possible, we need to avoid doing as many slow write operations as possible. Slowness in object stores is mainly due to the fact that, for each IO operation, a number of steps need to be performed within the system to ensure the operation succeeded. This includes several table lookups, updates, as well as actually writing data to disk. While thoroughly optimized, all these operations (because they need to be serialized), add up to a lot of latency, especially on heavily used systems.

 

While it might be possible to integrate the Streaming within an object store to improve the its performance for small appends, that is not the goal of the project. Instead our goal is to support running high performance analytics on our platform. Specifically including open source projects such as Apache Flink. To this end we want to only depend on published APIs. As such the streaming service will live on its own.

Fundamental Requirements for a Stream Processing Storage System
---------------------------------------------------------------

-   **High-Throughput***:* Stream processing systems are used in widely varying applications such as operational metrics pipelines to log aggregation to website activity tracking to reacting to high priority events. Most of these applications require a storage system that supports high throughput ingestion that scales elastically. Ideally it should match the throughput of the underlying storage system.

-   **Low latency**: For most write operations, and for reading recently written or heavily accessed files, storage.

-   **Persistent and Durable***:* Real business value can be derived from the streamed data, so data loss should never occur.

-   **Strong consistency:** Data, once written, should be immutable and never change or go missing, even in the presence of failures.

-   **Real-time***:* Streamed data should be available to the consumers in near real time. By possibly employing a write-through cache, the service should allow the consumers to read the tail of the stream with very low latency and without reads from storage.

-   **No scalability limits***: *The only acceptable limits are on the throughput of a single stream.

Terminology
-----------

Throughout the rest of this document, we will use the following terminology:

-   **Stream**: A contiguous sequence of bytes. Similar to a file with no size limit.

-   **Permanent Storage (AKA Tier-2 storage)**: The final resting place of the data

-   **Tier-1 storage**: Fast append storage. (Distributed log in this case.)

-   **Streaming Service**: The Service that this document describes.

-   **Batch:** A sequence of appends that are related to a Stream, which, if persisted, would make up a contiguous range of bytes within it. This is used for ingesting very large records.

Architecture
============

The Streaming Service is made up of the following components:

-   **Streaming Node**: a host running a Streaming Service process

    -   **StreamContainer**: A logical grouping of Streams. Containers handle all operations for the streams that it owns.

    -   **Durable Log**: A Transaction Log that is used to serialize all incoming appends. For this project, we have chosen Apache BookKeeper as a backing implementation for that.

-   **Streaming Client**: an API that can be used to communicate with the Streaming Service

The Streaming Node store small writes by first writing to log on a fast storage (SSDs preferably) and immediately acking back to the client. They then can be aggregated into larger chunks and written in the background to permanent storage. Because the operations have already been ack-ed to the client, the data must be available for reads. So log's contents are held in ram.

System Diagram
--------------

<embed src="./media/image2.tmp" width="468" height="273" />

In this example, we represent 3 nodes running a Streaming Service process on each. Each of these processes has multiple **StreamContainers** (1, 2, 3). 

-   StreamContainer 1 has Leader on Node 1 and Followers on Nodes 2 and 3 

-   StreamContainer 2 has Leader on Node 2 and Followers on Nodes 1 and 3

-   StreamContainer 3 Has Leader on Node 1 and Followers on Nodes 2 and 3

-   Only Leader StreamContainer are active (perform all operations). Followers sit idle until they become leaders.

Node Affinity
-------------

In order to provide strong consistency. There needs to be a single leader for any given stream. All operations on that stream are routed to that node.

This can be achieved in more or less the following manner:

-   **Streams are sharded** to a fixed number of StreamContainer via a sharding function (i.e., SHA). The number of StreamContainers can be set when the cluster is deployed based on the projected traffic (this could change afterwards, but support for that feature is not considered a must).

    -   Sharding can be based on the Stream, so the same stream will always end up in the same StreamContainer

-   **StreamContainers are assigned** to nodes via ZooKeeper.

    -   Each StreamContainer will have one Leader, which performs all operations, and two Followers, which do nothing, but will take over the duties when becoming leaders.

    -   At any given time, exactly one Leader will exist for any given StreamContainer.

    -   StreamContainers will be assigned to available nodes, and may be moved from time to time for load balancing. ZooKeeper can be used to orchestrate this.

Components
==========

StreamContainers
----------------

StreamContainers can be viewed as containers for streams. They are responsible for a disparate group of streams and process all IO operations on those streams. A StreamContainer:

-   Supports the operations described [StreamContainer API](#LogService-BucketAPI).

-   Owns a [**Durable Log**](#LogService-DurableLog). It writes every operation it receives to this log and acks back only when the log says it has been accepted.

-   Has a [**Read Index**](#LogService-ReadIndex) (in-memory index of where data can be read from)

-   Has a [**Cache**](#LogService-Cache) to improve read performance.

-   Has a [**Log Synchronizer**](#LogService-LogSynchronizer) whose job is to process the durable log operations and apply them to Permanent Storage.

### StreamContainer Metadata

StreamContainer Metadata is critical to the good functioning and synchronization of its components. This metadata is shared across all components and it comes at two levels: StreamContainer-wide metadata and per-stream metadata. Each serves a different purpose and is described below.

#### StreamContainer-Wide Metadata

Each StreamContainer needs to keep some StreamContainer-wide metadata that affects all operations inside the StreamContainer:

-   **Sequence Number:** The largest sequence number assigned by the [Durable Log](#LogService-DurableLog). Updates to the value are implicitly stored by the log. It is however needed to create a new ledger and is written to ZooKeeper on ledger creation. (Otherwise a host that fails after persisting all of its data and removing all of its ledgers would not know what sequence number to use upon recovery)

    -   This value only need be persisted periodically (actual value can be recovered from [Durable Log](#LogService-DurableLog)).

-   **Online flag**: some StreamContainers may become corrupted and should automatically take themselves offline (stop serving any requests or perform background tasks) until they are fixed. Such a state is needed in order to prevent data loss.

    -   This value needs to be persisted every time it changes.

-   **Restart Counter**: used to determine if we have a runaway StreamContainer. It is possible that StreamContainers fail to start (due to a number of reasons), which could have ZooKeeper bounce them all over the place (since a start failure would imply giving up leadership). Having a Poison/Restart Counter can help us prevent situations like this by taking a StreamContainer offline if we tried to restart it too many times without success.

    -   This value needs to be persisted every time it changes.

-   **Durable Log Metadata**: this is metadata that the Durable Log (or Replicated Transaction Log part) will use to figure out which ledgers it owns, etc.

    -   This value needs to be persisted every time it changes.

-   **Stream Id to Name mapping**: metadata that maps Stream Ids to their names

    -   This value should either be persisted every time it changes or it can be persisted periodically, provided we serialize the operations in the DurableLog (for recovery).

-   **Batch to Stream mapping**: metadata that maps Batches to their parent streams

    -   This value should either be persisted every time it changes or it can be persisted periodically, provided we serialize the operations in the DurableLog (for recovery).

#### Per-Stream Metadata

Each StreamContainer needs to keep per-stream metadata, which will help it keep track of the state of each stream as it processes operations for it. The metadata can be volatile (it can be fully rebuilt upon recovery) and should contain at least the following properties for each stream with data uncommitted to permanent storage in the StreamContainer:

-   **Stream Name:** the name of the stream.

-   **Stream Id:** nternally assigned stream Id (unless we can retrieve it from Permanent Storage).

-   **Storage Offset** (Low Water Mark): the highest offset of the data in Permanent Storage.

-   **Durable Log Offset** (High Water Mark): the highest offset of the committed data in [Durable Log](#LogService-DurableLog)

-   **Uncommitted Offset**: the highest offset of “in-flight” data (queued for committal in the Durable Log, but not yet acknowledged).

-   **Last Modified**: the timestamp of the last processed (and acknowledged) append.

-   **IsSealed:** whether the stream is closed for appends.

-   **IsDeleted:** whether the stream is deleted (this is needed if we receive a Delete operation or if we recovered, and upon recovery, the underlying stream has been deleted).

The following must **always** be true:

                  Storage Offset &lt;= Durable Log Offset &lt;= Uncommitted Offset.

### Log Entries

A Log Entry is the basic unit that is enqueued in the [Durable Log](#LogService-DurableLog). It does not represent an action, per se, but is the base for several serializable operations (we can serialize multiple types of operations, not just Appends).

Each Log Entry has the following elements:

-   **Stream Id**: the unique id of the stream this entry pertains to.

-   **Sequence Number**: the unique sequence number assigned to this entry.

These are the supported log entries. See the [Log Entry Definitions](#LogService-LogEntryDefinitions) below for actual Java definitions.

-   Storage Operation Entries represent Log Entries that need to be applied to the underlying Permanent Storage:

    -   **Stream Append** is the Log Entry used for Stream Appends.

    -   **Stream Seal** represents a Stream Seal operation. When processed, it sets a flag in the in-memory metadata that no more appends can be received. When the [Log Synchronizer](#LogService-LogSynchronizer) processes it, it executes a Stream Seal operation on the underlying storage

    -   **Merge Batch** is the Log Entry used to merge a batch into its parent stream.

-   Metadata Operation Entries represent Log Entries that are used to recover un-persisted metadata (this avoids having to persist the entire metadata when needed - which adds latency on the hot path; it delays persisting until a background operation can do it).

    -   **Stream Map** maps a Stream Id to a Stream Name.

    -   **Stream Batch Map** maps a Batch to its parent Stream.

    -   **Metadata Persisted** indicates that a Metadata Persist has occurred. This can be useful when recovering metadata - we know that everything up to this point has been persisted so no need to re-apply it (reapplying may actually revert metadata to a previous version, which is undesirable).

Thread Model
------------

The following goals are implicit in the design:

-   Multiple operations occur in parallel to each of the components of the system, even involving the same stream.

-   All modifications are versioned and have a defined order. Each read call reads from exactly one version. Each append or persist call increments the version.

To Achieve this:

-   All IO precedes in parallel and is preformed by dedicated pools.

-   Callbacks don't perform blocking operations. They simply update the in memory state or queue operations to be done.

-   Updates to the in memory representation of a stream are atomic and involve no IO.

Durable Log
-----------

A Durable Log can be regarded as a replicated transaction log. It is made of an ordered collection of [Log Entries](#LogService-LogEntry), where each entry represents an operation that the StreamContainer received and acknowledged to the client, as well as some identifying metadata. In the Streaming Service, the Durable Log is made of a few components, each serving a very well defined purpose.

### Replicated Transaction Log Queue

When Log Entries come into the [Durable Log](#LogService-DurableLog) they are first assigned an Operation Sequence Number.  This is a strictly monotonically increasing number that assigns an order for all operations in a StreamContainer. (To preserve this property the value must be persisted (or recovered) across crashes or leadership changes.) Then entries are queued in order to be written to the [Replicated Transaction Log](#LogService-ReplicatedTransactionLog). The order of the queue is the same as the order of the sequence number.

From the queue they are written to the [Replicated Transaction Log](#LogService-ReplicatedTransactionLog). Once that is complete they are placed into the In-Memory transaction log and whatever callback is associated with them is invoked.

### In-Memory Transaction Log

The In-Memory Transaction Log (MTL) contains committed (and replicated) [Log Entries](#LogService-LogEntry) exactly the same as the [Replicated Transaction Log](#LogService-ReplicatedTransactionLog) (RTL).

The MTL can be viewed as a chain of [Log Entries](#LogService-LogEntry) ordered by the time when the [Log Entry](#LogService-LogEntry) was received. We always add at one end, and we remove from the other. It contains [Log Entries](#LogService-LogEntry) from all the objects that the [Durable Log](#LogService-DurableLog)’s StreamContainer owns, and it does not group by stream.

### Replicated Transaction Log

The Replicated Transaction Log (RTL) is a transaction log that guarantees the durability of entries once they have been acknowledged. The purpose of the RTL is to ensure that we can properly recover data in case of system failure or other crashes.

The implementation behind the RTL should provide an API with the following semantics:

-   **CreateLogSegment** (Log Name) -&gt; Log Segment

    -   Create a new Log Segment in write mode that is part of the Log with given Log Name. Only one Log Segment of a Log can be open for writing at any given time.

-   **GetLogSegments** (Log Name)

    -   Gets an ordered list of all Log Segments (in read mode) that are part of the Log with given Log Name.

-   **DeleteSegment** (Log Segment)

    -   Permanently deletes the given Log Segment.

-   **AddEntry** (Log Segment, Data) -&gt; entry id

    -   Adds a new piece of data at the end of the Log Segment.

-   **ReadEntries** (Log Segment, Start Seq, Count)

    -   Read a number of entries starting with the given one from the given Log Segment.

#### Apache BookKeeper

[Apache BookKeeper](http://bookkeeper.apache.org/) is very well suited to implement the durable part of the log. This open source technology has been tested and it provided the performance and reliability guarantees that we need to implement the system. This is how we can use BookKeeper to serve our needs:

-   Each [Durable Log](#LogService-DurableLog) can have a sequence of BookKeeper ledgers, and each ledger will be capped at a maximum predefined size (i.e., 64MB, 128MB).

-   All ledgers except the last one are closed for writes and we only append new operations to the last ledger. When a ledger reaches its limit, it is closed and a new one is opened.

-   Upon StreamContainer recovery, a new ledger is created and added to the list, regardless of whether the previous ledger reached its limit or not.

-   When the StreamContainer [Log Synchronizer](#LogService-LogSynchronizer) has fully synced all entries within a ledger, the ledger is marked as *fully sync-ed*, and become eligible to be dropped.

-   We can store the Ledgers on fast SSDs which are not shared with any other service, especially Permanent Storage. We don't need too much of this, as they are only meant to store a "buffer data" on a rolling basis: enough to be able to aggregate into larger chunks for committal to Permanent Storage.

-   Any ledger that has been synced to Permanent Storage can be deleted in order to reclaim disk space.

#### Twitter DistributedLog

[Twitter DistributedLog](https://blog.twitter.com/2015/building-distributedlog-twitter-s-high-performance-replicated-log-service) is pretty much an enhancement to BookKeeper. They provide a few features that make BookKeeper management better. Semantically speaking, it behaves the same way as BookKeeper, but requires less maintenance.

As of this writing, there isn't much more public information about DistributedLog (or any Open-Source Project for that matter). Once the source is made available, we can analyze it in more details and see how we can make use of it.

Regardless, the use of BookKeeper or DistributedLog is very nicely abstracted inside the Replicated Transaction Log, and if we want to use one over the other, we just need to provide a different implementation of this and plug it in.

### Durable Log API

The Durable Log can provide an API with the following semantics.

-   **Append **(Log Entry, Callback): Adds a new [Log Entry](#LogService-LogEntry) to the log.

    1.  Atomically assign an Operation Sequence Number (based on the value from *[StreamContainerMetadata](#LogService-BucketWideMetadata).SequenceNumber*).

    2.  Add the [Log Entry](#LogService-LogEntry) to the RTL queue (passing along the Callback).

    3.  Return control to caller; the outcome of the operation will be set asynchronously via the given Callback.

-   **Truncate** (Sequence Number): Deletes all entries up to and including the given Sequence Number.

    1.  If the Sequence Number is not an entry at the end of a Ledger, do nothing.

    2.  Otherwise:

        1.  Instruct the RTL to drop the Ledger that owns the entry.

        2.  Drop all entries in the MTL up to and including the given Sequence Number.

-   **Read **(Sequence Number, Count)**:** Reads a number of [Log Entries](#LogService-LogEntry) from the MTL starting from the given Sequence Number.

    1.  This helps the [Log Synchronizer](#LogService-LogSynchronizer) to replay the Transaction Log in order to persist the data to Permanent Storage.

For completeness, the Durable Log, In-Memory Transaction Log and Replicated Transaction Log should all implement the [Transaction Log API](#LogService-TransactionLogAPI).

**Background Operations**

The **Replicated Transaction Log Queue Processor** is a background task that runs continuously in a loop, performing the following operations:

1.  Picks up all outstanding items ([Log Entries](#LogService-LogEntry)) from the RTL Queue.

2.  Creates Write Frames which are then written into Ledger Entries (one Write Frame per entry) and writes those to the RTL. A Write Frame may contain any number of [Log Entries](#LogService-LogEntry), and it may even contain partial [Log Entries](#LogService-LogEntry) (BookKeeper has a cap of 1MB per Ledger Entry, so splitting may be necessary).

3.  If the RTL call succeeds, the following happen:

    1.  All [Log Entries](#LogService-LogEntry) in the successful batch are considered durably stored.

    2.  A Log Entry (which contains the sequence number) is added to the In-Memory Transaction Log.

    3.  Updates the *StreamMetadata.DurableLogOffset* for the and adds a pointer to the entry in the MTL to the Read Index.

    4.  The Callbacks associated with the Write Entries are invoked with a success code.

4.  If the RTL call fails (after an adequate number of retries), the following happen:

    1.  All [Log Entries](#LogService-LogEntry) in the batch are considered failed.

    2.  The Callbacks associated with the [Log Entries](#LogService-LogEntry) are invoked with a failure code.

    3.  A check is initiated to see if the host still owns the StreamContainer. If not the StreamContainer needs to suspend processing and give up leadership immediately.

Read Index
----------

The Read Index helps the StreamContainer perform random reads from streams at arbitrary offsets. While the Durable Log records (and replays) data in the order in which it is received, the Read Index can access the data in a random fashion. The Read Index is made of multiple Stream Read Indices (one per live stream).

The **Stream Read Index** (SRI) is a data structure that is used to serve reads from memory (i.e., the “Read” operation will use this). Internally it should have an optimized data structure that allows very fast additions (O(1)) and fast reads (O(log*n*) or better – *n* is number of entries).

The SRI mostly cares about Stream Append Entries and not necessarily Stream Seal or Merge Batch. After further design is done, we might decide to have it process those too, in order to properly serve its purpose (i.e., Merge Batch may be used to redirect reads to different streams (batches) for certain offsets).

The SRI should allow the following operations:

-   **Update Entries: **Adds (or replaces) one or more items in a specified Stream Read Index. In the case of append this may be a pointer to a Stream Append Entry in the MTL, or when data is written to permanent storage, multiple values may be replaced with a pointer into the storage system.

-   **Read** (Stream Id, Offset, Length): This will return a set of pointers for where the data is located, either in the MTL or an indication that the data may be in permanent storage.

For a sample Java-like API, see [Read Index API](#LogService-ReadIndexAPI).

Cache
-----

To speed up reads from permanent storage, there is a cache component. It may provide storage for recently written items that the server anticipates will be read soon, data that was recently read, or read-ahead for various readers connected to the host.

The Cache can implement eviction policies tuned for stream behavior.

Log Synchronizer
----------------

The Streaming Service is by no means the final resting place of the data. The Permanent Storage is where we want data to be in the long term and the Streaming Service is only used to store a very short tail-end of it, enough to make appends fast and aggregate them into bigger chunks for committal to Permanent Storage. In order to perform this, it needs a Log Synchronizer that reads data from the Durable Log, aggregates it, and sends it to Permanent Storage in larger groups.

**General Notes**

-   There is one Log Synchronizer per StreamContainer.

-   Each Log Synchronizer reads Log Entries from the In-Memory Transaction Log in the order they were logged.

    -   Keeps track of the last read item from the Durable Log, by means of its Sequence Number. This state is not persisted, and upon recovery, it can just start from the beginning of the available Durable Log (see below for how it handles already committed data).

**Major Loop Steps**

1.  Reads next N Log Entries from Durable Log using the API described above.

2.  Processes each Log Entry and only takes action for Storage Operation Entries (since Log Synchronizer only deals with Storage Operations).

    1.  For Stream Append Entries

        1.  Creates a list of pointers of buffers corresponding to the Stream Append Entries, by looking at the corresponding entry in Stream Read Index.

        2.  Each Stream Append Entry is carefully validated for consistency (offsets match). Offsets can be initially read from Permanent Storage, and then they are kept in memory.

    2.  For Stream Seal Entries

        1.  Updates the internal state for the stream so that it does not allow any new Stream Append Entries. 

        2.  Immediately makes the stream "ready" for flushing (see next step)

    3.  For Merge Batch Entries (Merge Batch *B* into Stream *S*)

        1.  Validates that Batch B is 'Sealed' and completely flushed to Permanent Storage. If not, forces a *Seal* *+* *Flush.*

        2.  Issues a Concat operation in Permanent Storage to attach *B* at the end of *S*.

        3.  Marks B as deleted (since it no longer exists).

3.  Identifies which buffers are ready for flushing to Permanent Storage (based on factors such as size, time or sealed status) and flushes those to Permanent Storage.

    1.  If successful, update *StreamMetadata.StorageOffset* and the *Read Index* to reflect the new values.

    2.  If unsuccessful, goes back to step 1 above.

4.  Acknowledges all Log Entries that were synced to Permanent Storage back to the Durable Log (Truncate) and clears the buffers of committed data.

5.  Goes back to step 1.

    1.  If no data was read in this loop and no data is eligible for flushing, sleeps a predetermined amount of time before resuming.

<embed src="./media/image3.tmp" width="468" height="381" />

Streaming Service Node
----------------------

-   Exposes all IO operations that StreamContainers expose, as well as metadata operations.

    -   Metadata operations can include APIs for “where is the node that handles this StreamContainer?".

    -   Such metadata operations can aid the Service API Client in locating where to route operations for a file.

-   Shares the same nodes with the BookKeeper cluster.

    -   This should work well, as each they use complementary resources on the system

-   May share the same nodes with Permanent Storage.

    -   This will need to be determined on a case-by-case basis, depending on available system resources (NIC capacity, dedicated SSD availability, RAM availability).

-   Has an active connection to ZooKeeper to perform all StreamContainer leadership operations.

    -   It can use [Apache Curator](http://curator.apache.org/) as a ZooKeeper client. It hides away most of the low-level ZK concepts and has nice features, such as built-in leader election, etc.

Streaming Node Organization
===========================

Infrastructure
--------------

A standard solution for Streaming Node Organization (Membership, Leadership, etc.) would involve using ZooKeeper. However, ZooKeeper exposes too low-level primitives for this. A better solution is[ Apache Curator](http://curator.apache.org), which allows one to do leader election among a set of participating nodes. However we can choose another solution that solves this, including EMC's vNest. All operations that relate to Cluster Membership and Leadership Management should be abstracted out in a pluggable module that exposes an interface which doesn't force any dependencies on underlying infrastructure.

For the remainder of this chapter, we will use ZooKeeper to refer to the underlying infrastructure, but bear in mind there is no commitment to using it right now.

Membership
----------

There can be several Streaming Clusters running in the same data center. To know which cluster a Streaming Node should join, it will need to read a **Streaming Group Id** from its configuration. This Id is shared across all Streaming Nodes that are related: Streaming Nodes that have the same Streaming Group Id (and point to the same ZooKeeper instance) will participate in the same Cluster, and no interaction will happen between Streaming Nodes in that have different Streaming Group Ids (or point to different ZooKeeper instances).

If ZooKeeper were to be used as a backing infrastructure, all data for a node would go in a path like this:

-   *&lt;zk-root&gt;/streaming/&lt;streaming-group-id&gt;/*

    -   *&lt;zk-root&gt;* is a user-chosen common root for that cluster (i.e. this can include tenant or other kinds of information).

    -   *&lt;streaming-group-id&gt;* represents the Streaming Group Id of the cluster to join.

The path above is called **Streaming Root Path** for purposes of this chapter.

Leadership Management
---------------------

To implement proper StreamContainer leadership, we will need a mechanism that performs the following tasks:

-   Chooses 3 Streaming Nodes to host each StreamContainer.

-   Chooses 1 of the 3 Streaming Nodes to be a StreamContainer leader, while making sure that only one leader exists for a StreamContainer at any given time.

-   Chooses new nodes should one of these nodes fail (making sure there are always 3 nodes that host a StreamContainer).

-   Bootstrapping a StreamContainer (either on cluster start or when needed).

-   Node rebalancing (TBD: if some nodes become too hot, move some StreamContainers to other nodes).

### Streaming Coordinator

One way to implement the Leadership Management scheme described above is to introduce the role of a Streaming Group Coordinator (or **Streaming Coordinator** in brief).

-   All participating Streaming Nodes are eligible for this role, however only one gets chosen to act as Coordinator (this is the most basic feature offered by Curator, and does not involve too much synchronization).

-   What it does

    -   Based on Streaming Config, determines how many StreamContainers are there in the system.

    -   For each StreamContainer, (randomly) selects 3 Streaming Nodes that can participate in hosting the StreamContainer.

        -   If at any given time, a StreamContainer participation drops under 3, the Coordinator will find a new node to participate in hosting it.

    -   TBD: it could also "rebalance" StreamContainers if some machines have more StreamContainers (or more load) and others have less.

-   How it can do it (ZooKeeper example only)

    -   Each participating node will have a ZooKeeper node on this path: *&lt;streaming-root-path&gt;/nodes/&lt;node-name&gt;/*

        -   This can have a sub-path named StreamContainers/ which contains a node for each StreamContainer assigned to this node. This lists the StreamContainers that this node will participate in hosting.

        -   The node will listen on this path and react to any changes that may happen on it (if StreamContainer nodes appear or disappear).

    -   Each StreamContainer will have a a ZooKeeper node on thus path: *&lt;streaming-root-path&gt;/StreamContainers/&lt;StreamContainer-id&gt;*

        -   This can have a sub-path/sub-node to store the [StreamContainer Metadata](#LogService-BucketWideMetadata).

        -   This can have a sub-path/sub-nodes that store all Streaming Nodes that participate in hosting this StreamContainer. These are ephemeral nodes that will vanish when those hosts die, lose connection or give up leadership.

        -   This can have one or more sub-nodes that can be used to synchronize leadership between participating nodes.

### Streaming Node Participation

A Streaming Node will keep a watch on its node (on the path *&lt;streaming-root-path&gt;/nodes/&lt;node-name&gt;/*). When this node changes (it is changed by the Streaming Coordinator), it gets notified and takes action accordingly:

-   When an entry for StreamContainer is added, it starts processing the StreamContainer and requests leadership for it. If it acquires leadership, this node becomes leader for the StreamContainer. Otherwise it simply sits idle until it gets leadership or is instructed not to participate in that StreamContainer anymore.

-   When an entry for a StreamContainer is removed, it instructs its in-memory instance of the StreamContainer to stop processing. If the node was a leader for the StreamContainer, it halts all processing immediately and surrenders leadership. If it was a follower, it just unregisters the StreamContainer internally.

### StreamContainer Manager

Each instance of a Streaming Node will need a StreamContainer Manager. The role of this component is to manage the lifecycle of the StreamContainers that are assigned to that node. It performs the following duties:

-   Connects to ZooKeeper (via the API described in the next section), and listens to all changes that pertain to the ZooKeeper node that is associated with the Streaming Node it runs on.

-   For each StreamContainer listed under that, it tries to acquire a LeaderHandle (see API)

    -   If acquired successfully, it creates the StreamContainer instance locally and starts it.

    -   If not acquired, it doesn't do anything - the API will block until leadership acquisition is successful or some other problem occurred.

    -   If the StreamContainer indicates it stopped processing (either normally or via some fault), it will immediately give up leadership.

### Cluster Organization API

See [Cluster Management API](#LogService-ClusterManagementAPI) for proposed Java-like API.

Recovery

As with any system that stores data (even for a small amount) and markets itself as reliable (or durable), it needs to handle node failures and promptly recover from that. In our proposed implementation we have divided the recovery into two major parts.

Replicated Transaction Log Data Recovery
----------------------------------------

-   This is the most important piece. We need to make sure the data we store in the Durable Log is available after a failure.

-   The Apache BookKeeper service is a mature solution that handles node recovery seamlessly and makes it transparent to its users (our service). We only need to take care of the operational component of this process - configuring the service, actually starting processes after failures (common to all solutions actually) and monitoring its health.

StreamContainer Recovery
------------------------

-   When a host fails, a new host is selected to be the leader for a given StreamContainer.

    -   The existence of a single leader is guaranteed by ZooKeeper.

    -   The new host, when becoming leader for a StreamContainer, opens a new ledger, and the Fencing Technology within BookKeeper will ensure that only one instance of a StreamContainer is able to write to this ledger (this is a key feature that BookKeeper provides, which is paramount to making sure we don’t write to a ledger from two places – thus corrupting data).

-   The new leader can recover the state of the StreamContainer by replaying the Replicated Transaction Log from ledgers that the StreamContainer owns which have not yet been synchronized. All replayed events are then added to the In-Memory Transaction Log and Stream Read Index, so the Ledgers will never have to be read from again (as long as the StreamContainer lives).

    -   We don’t need to replay sync-ed ledgers, because the contents of those logs has already been applied to Permanent Storage, so it is not needed any more. Doing this will also speed up recovery by only replaying what is actually necessary.

<embed src="./media/image4.tmp" width="468" height="480" />
===========================================================

### Bookkeeper recovery

If a BookKeeper node fails and it is automatically handled by BookKeeper internally, and any journals with less than their configured redundancy are re-replicated. No work is required in our layer.

### Recovery Speed

There are more StreamContainers than hosts, so when any given host fails different hosts take over different StreamContainers. So if F hosts fail and there are N hosts in the cluster then each the recovery time will be proportional to how long it takes to reconstruct the fraction F/N of the data stored on any given host that is not yet persisted to permanent storage.

Currently we see recovery speeds from BookKeeper at hundreds of MB/s, but if process is too slow it could be accelerated in several ways if need be:

1.  Starting recovery of the log while still waiting for confirmation the old host is dead. (There needs to be a bit of a delay before declaring a host dead, as we don't want to switch leaders simply because a host had a GC.)

2.  Maintaining separate ledgers for data and metadata. Recovery can be completed by replaying only the metadata and loading the data lazily.

3.  Having a hot standby. If the next host in line to be leader reads the log in advance of a failure and stores the data in it's memory or disk, recovery can be near instant.

These likely won't be necessary as given the speed we can already recover; especially in the case of a graceful shutdown.

Streaming Service API
=====================

The Streaming Service should implement the [StreamStore API](#LogService-StreamStoreAPI), which it exposes to the Wire Protocol sitting above it.

Batches/Transactions
--------------------

The Streaming Service guarantees that, as soon as it acks an append, that append has been written to the end of the stream (in some order) and that it was written as a whole unit. This is a key guarantee that it provides. However, in certain scenarios, the user may want to do one of the following two things:

-   Ingest a data record that is too large to fit in one append without degrading system performance (i.e., hundreds of megabytes).

-   Append some data, but decide later whether to persist it into the object (and thus make it available for consumption) or drop it completely.

In both of the above cases, the object should not be locked. That is, while the user is trying to ingest such a large append, the object should still be able to accept appends/reads to it in a normal fashion.

The Streaming Service can provide the above functionality by means of Batches (see Terminology for definition). The Streaming Service can provide the following features with respect to batches:

-   Multiple concurrent batches from different producers are allowed at any given time for an object.

-   If the producer loses the reference to a batch (i.e., it crashes) it loses the batch. However, if the producer loses connection (but doesn't loose internal state), it doesn’t lose the batch.

-   Pretty much we don't offer any means to recover a batch once it's lost.

Batches can be implemented in the following way:

-   Each batch is a full, stand-alone object in the storage system, which is linked to the parent stream.

    -   A stream can have any number of batches at any given time, but a batch can only be a child of a stream (i.e., a batch cannot have sub-batches).

    -   The batch stream and its parent must hash into the same StreamContainer.

-   Lifecycle

    -   A batch stream is created when the producer asks for it.

    -   If the producer drops the batch, it will be immediately deleted.

    -   If the batch is inactive for a specified amount of time (a TTL), it will be garbage-collected

-   Direct access to the batch should not be allowed – it cannot be used as a standalone stream.

-   When a batch is merged into its parent stream, we do the following steps

    -   We flush both the parent object and the batch stream

    -   We put a lock on the parent stream (for appends) and we seal the batch stream.

    -   We issue a *concat* operation on the underlying Storage System to append the batch object to its parent stream.

    -   We release the lock on the parent stream and refresh whatever metadata we may have on it.

-   If the underlying Storage System doesn't support *concat*, we cannot support this.

Streaming Client
----------------

We need a client for our service which our callers can use to perform operations IO operations. It only exposes IO operations on streams, and does not expose system internals (such as the existence of StreamContainers). 

Its only smarts are that it knows how to figure out where a particular stream should go (by issuing a metadata request to one of the Service instances). It can cache this for future calls.

We can do stream-&gt;StreamContainer sharding here and cache locations for StreamContainers (and only update those if we detect StreamContainers were moved). This should prevent us from having to do too many double operations (one for location, one for the actual op).

See [Streaming Client API](#LogService-StreamingClientAPI) for API definition.

Wire Protocol
-------------

When a client opens a writer to a stream, a socket is created and any data sent over it is interpreted by the server as data to append to the stream.

The following is the data format:

TopicNameLength,

TopicName,

BoundaryPointer

Data

BoundaryPointer

Data

BoundaryPointer

Data

 

Where BoundaryPointer is a 4-byte relative pointer to a location where a stream can be split. Data occurs in minimum of 32KB segments.

A client that calls append on a stream will not have their write subdivided. Instead a pointer will be inserted inside the data streams which points to the end of the record in which we are.

If a user calls flush on a connection because they don't want to write any more data, the data block will be padded out to 32KB. Then a pointer is written with a negative value, pointing backwards at the end of the last record.

This way all data can be persisted immediately if the client does not anticipate sending more.

The server can then keep track of where 32KB boundaries fall on each stream writing to it. To find a good location to break a stream for interleaving it just has to read the number written at the 32KB boundary, and then break the stream at the location it points to.

### Examples

If small records are written there is one pointer every 32KB.

If a 1MB record was written on a new connection, the first 32kb is written followed by a pointer whose value is (1MB-32KB) followed by the remaining data in the record.

Data Flow
=========

Here are a few examples on how data flows in the Streaming Service.

Streaming Client to Streaming Service Nodes
-------------------------------------------

1.  Upon initialization, Streaming Client issues metadata request to a Streaming Node to determine cluster configuration (i.e., Number of StreamContainers, etc.)

2.  Streaming Client receives request from caller (Append, Read, Seal, Merge, etc. – steps are about the same for all)

3.  Streaming Client shards Stream -&gt; StreamContainer Id

4.  Streaming Client looks up StreamContainer Id owner in the local cache.

5.  If cache miss, issue metadata request to arbitrary Ingestion Node to request location of StreamContainer. Once received, it adds the result to its local cache.

6.  Streaming Client issues request to the node owning the StreamContainer.

    1.  If the node indicates it is not the owner of the StreamContainer, Streaming Client invalidates cache and goes back to 4 above. If this operation is retried more than N times, the operation is failed to the caller.

7.  Streaming Client waits for response and either:

    1.  Returns Success (along with any relevant data) to the caller.

    2.  Raises Exception with appropriate code to caller in case of failure.

Streaming Service Appends
-------------------------

1.  Node receives append request with params: *Stream Id/Name*, *StreamContainer Id* and *Payload*.

2.  Node verifies if it is Leader for given StreamContainer. If not, it returns an appropriate error code to client.

3.  Node delegates request to StreamContainer instance.

4.  StreamContainer verifies that the Stream belongs to the StreamContainer. If not, it returns an appropriate error code to the client.StreamContainer verifies that the Stream exists by checking Stream Metadata and raises an exception if not.

    1.  This may involve a round-trip to Permanent Storage if the object is not already known.

5.  StreamContainer creates a Write Entry for the append

6.  StreamContainer sends Write Entry to the Durable Log with a callback for operation completion.

7.  Durable Log atomically assigns Write Entry offset based on *StreamMetadata.UncommittedLength* and updates the *StreamMetadata.UncommittedLength* by the length of the payload.

8.  Durable Log takes the Write Entry and processes it according to the algorithm described in the Sections "Appends" and "Replicated Transaction Log Queue Processor"

9.  Upon completion:

    1.  **Success**: Entry is added to the Read Index and any Long-Poll reads for the object are activated, if they meet the trigger criteria.

    2.  **Failure**: The call is failed. If multiple pending appends for the same object were queued, those will need to be failed too.

<embed src="./media/image5.tmp" width="468" height="480" />

Streaming Service Reads
-----------------------

1.  Node receives read request with *Stream Id/Name*, *StreamContainer Id*, *Read Offset*, *Max-Length*.

2.  Node verifies if it is Leader for given StreamContainer. If not, returns an appropriate error code to client.

3.  Node delegates request to StreamContainer instance.

4.  StreamContainer verifies that the Stream belongs to the StreamContainer. If not, it returns an appropriate error code to the client.

5.  StreamContainer verifies that the Stream exists by checking Stream Metadata and raises an exception if not.

    1.  This may involve a round-trip to Permanent Storage if the object is not already known.

6.  If (*Read Offset* + *Min-Count*) &lt;= *StreamMetadata.DurableLogOffset*

    1.  StreamContainer issues request to Read Index

    2.  Read Index processes request following the steps described in the section "Reads".

    3.  If Read Index indicates it has all the data, is is simply returned, and the next steps are not executed.

    4.  If Read Index indicates it doesn’t have all the data, additional read request(s) will be issued to the Cache to request the data.

    5.  If not all the data requested is available in the Cache, additional read request(s) will be issues to the Permanent Storage to retrieve the missing data.

    6.  The retrieved data will be put into the Cache.

    7.  The final response will be assembled based on entries from the Read Index and Cache.

7.  If (*Read Offset* + *Min-Count*) &gt; *StreamMetadata.DurableLogOffset* (we are requesting data from the future)

    1.  StreamContainer adds request to a queue of long-poll reads.

    2.  A background process, triggered by appends to the object, will activate a dormant long-poll read request if the trigger condition is met (Read Offset + *Min-Count &lt;= StreamMetadata.DurableLogOffset*).

    3.  Once triggered, step 7 is executed.

<embed src="./media/image6.tmp" width="468" height="481" />

Streaming Service Seal Stream
-----------------------------

1.  Node receives read request with *Stream Id/Name*, *StreamContainer Id*.

2.  Node verifies if it is Leader for given StreamContainer. If not, returns an appropriate error code to client.

3.  Node delegates request to StreamContainer instance.

4.  StreamContainer verifies that the Stream belongs to the StreamContainer. If not, it returns an appropriate error code to the client.

5.  StreamContainer creates a new Stream Seal Entry and enqueues it into the Durable Log.

    1.  Durable Log takes the Stream Seal Entry and processes it internally, but does not wait for the operation to be actually completed (it only waits for the op to be serialized into the RTL).

6.  StreamContainer updates the Stream Metadata for the given stream indicating that the it is sealed (after this, no more appends are accepted).

    1.  This sequence of events needs to be carefully implemented: we want to make sure that no race conditions will cause appends (for the same stream) to be accepted right after we sealed it. Perhaps this will be better implemented in the Append path (TBD).

7.  Returns the length of the stream (from metadata) to the caller.

Streaming Service Merge Batch
-----------------------------

1.  Node receives read request with *Batch Id*, *StreamContainer Id*.

2.  Node verifies if it is Leader for given StreamContainer. If not, returns an appropriate error code to client.

3.  Node delegates request to StreamContainer instance.

4.  StreamContainer verifies that the Batch belongs to the StreamContainer. If not, it returns an appropriate error code to the client.

5.  StreamContainer verifies the Batch is eligible for merging (TBD what the requirements are).

6.  StreamContainer seals the Batch (see [Seal Stream](#LogService-StreamingServiceSealStream) above).

7.  StreamContainer creates a new Merge Batch Entry and enqueues it into the Durable Log.

    1.  Durable Log takes the Merge Batch Entry and processes it internally, but does not wait for the operation to be actually completed (it only waits for the op to be serialized into the RTL).

8.  StreamContainer updates the Stream Metadata for the given stream indicating that the batch has been added (pretty much incrementing some offsets).

    1.  This sequence of events needs to be carefully implemented: we want to make sure that concurrent appends (with this operation) will not cause mismatches between the append offsets and the batch itself.

9.  Returns the length of the stream + batch (from metadata) to the caller.
