The Pravega Segment Store Service is a subsystem that lies at the heart of the entire Pravega deployment. It is the main access point for managing Stream Segments, providing the ability to create, delete and modify/access their contents. The Pravega Client communicates with the Pravega Stream Controller to figure out which Segments need to be used (for a Stream), and both the Stream Controller and the Client deal with the Segment Store Service to actually operate on them.

The basic idea behind the Segment Store Service is that it buffers incoming data in a very fast and durable append-only medium (Tier 1), and syncs it to a high-throughput (but not necessarily low latency) system (Tier 2) in the background, while aggregating multiple (smaller) operations to a Segment into a fewer (but larger) ones.

The Pravega Segment Store Service can provide the following guarantees:
- Stream Segments that are unlimited in length, with append-only semantics, yet supporting arbitrary-offset reads.
- No throughput degradation when performing small appends, regardless of the performance of the underlying Tier-2 storage system.
- Multiple concurrent writers to the same Segment.
 - Order is guaranteed within the context of a single writer, but appends from multiple concurrent writers will be added in the order in which they were received (appends are atomic without interleaving their contents).
- Writing to and reading from a Segment concurrently with relatively low latency between writing and reading.

# Terminology
Throughout the rest of this document, we will use the following terminology:
- **Stream Segment** or **Segment**: A contiguous sequence of bytes. Similar to a file with no size limit. This is a part of a Stream, limited both temporally and laterally (by key). The scope of Streams and mapping Stream Segments to such Streams is beyond the purpose of this document.
- **Tier-2 storage** or **Permanent Storage**: The final resting place of the data.
- **Tier-1 storage**: Fast append storage, used for durably buffering incoming appends before distribution to Tier-2 Storage.
- **Pravega Segment Store Service** or **Segment Store**: The Service that this document describes. 
- **Transaction**: A sequence of appends that are related to a Segment, which, if persisted, would make up a contiguous range of bytes within it. This is used for ingesting very large records or for accumulating data that may or may not be persisted into the Segment (but its fate cannot be determined until later in the future).

# Architecture
The **Segment Store** is made up of the following components:
- **Pravega Node**: a host running a Pravega Process.
- **Stream Segment Container** (or **Segment Container**): A logical grouping of Stream Segments. The mapping of Segments to Containers is deterministic and does not require any persistent store; Segments are mapped to Containers via a hash function (based on the Segment's name).
- **Durable Data Log Adapter**: an abstraction layer for Tier-1 Storage.
- **Storage Adapter**: an abstraction layer for Tier-2 Storage.
- **Cache**: an abstraction layer for append data caching.
- **Streaming Client**: an API that can be used to communicate with the Pravega Segment Store. 

The **Segment Store** handles writes by first writing them to a log (Durable Data Log) on a fast storage (SSDs preferably) and immediately acking back to the client, after they have been persisted there. Subsequently, those writes are then aggregated into larger chunks and written in the background to Tier-2 storage. Data for appends that have been acknowledged (and are in Tier-1) but not yet in Tier-2 is stored in the Cache (in addition to Tier-1). Once such data has been written to Tier-2 Storage, it may or may not be kept in the Cache, depending on a number of factors, such as Cache utilization/pressure and access patterns.

More details about each component described above can be found in the **Components** section (below).

## System Diagram

![System Diagram](https://github.com/emccode/pravega/blob/master/doc/img/system_diagram.png)

In this example, we represent 3 nodes running a Pravega process on each. Each of these processes has multiple **Segment Containers** (1, 2, 3). 
-   Segment Container 1 has Leader on Node 1 and Followers on Nodes 2 and 3 
-   Segment Container 2 has Leader on Node 2 and Followers on Nodes 1 and 3
-   Segment Container 3 Has Leader on Node 1 and Followers on Nodes 2 and 3
-   Only Leader Segment Containers are active (perform all operations). Followers sit idle until they become leaders.

# Components

## Segment Containers
Segment Containers are a logical grouping of Segments, and are responsible for all operations on those Segments within their span. A Segment Container is made of multiple sub-components:
- **Segment Container Metadata**: A collection of Segment-specific metadata that describe the current state of each Segment (how much data in Tier-2, how much in Tier-1, whether it is sealed, etc.), as well as other misc info about each Container.
- **Durable Log**: The Container writes every operation it receives to this log and acks back only when the log says it has been accepted and durably persisted..
- **Read Index**: An in-memory index of where data can be read from. The Container delegates all read requests to it, and it is responsible for fetching the data from wherever it is currently located (Cache, Tier-1 Storage or Tier-2 Storage).
- **Cache**: Used to store data for appends that exist in Tier-1 only (not yet in Tier-2), as well as blocks of data that support reads.
- **Storage Writer**: Processes the durable log operations and applies them to Tier-2 storage (in the order in which they were received). This component is also the one that coalesces multiple operations together, for better back-end throughput.

### Segment Container Metadata
The Segment Container Metadata is critical to the good functioning and synchronization of its components. This metadata is shared across all components and it comes at two levels: Container-wide Metadata and per-Segment Metadata. Each serves a different purpose and is described below.

#### Container Metadata
Each Segment Container needs to keep some general-purpose metadata that affects all operations inside the container:

- **Operation Sequence Number**: The largest sequence number assigned by the _Durable Log_. Every time a new Operation is received and successfully processed by the _Durable Log_, this number is incremented (its value never decreases or otherwise roll back, even if an operation failed to be persisted).
 - The Operation Sequence Number is guaranteed to be strict-monotonic increasing (no two Operations have the same value, and an Operation will always have a larger Sequence Number than all Operations before it).
- **Online flag**: A value that indicates whether a Container is healthy. Sometimes, due to internal or external factors, a possible data corruption may be detected from which it is impossible to recover automatically. In such cases the container enters a hybrid On-Off state, where it is running, but will not process any operation, whether externally visible or in the background - doing so may actually lead to data loss.
- **Restart Counter**: A value used to determine if we have a runaway Container. It is possible that Containers fail to start (due to a number of reasons), in which case the Stream Controller may have them infinitely bounce over a larger number of Nodes (making any sort of debugging very hard). Having a Poison/Restart Counter can help us prevent situations like this by taking a Container offline if it restart it too many times without success.

#### Segment Metadata
Each Segment Container needs to keep per-segment metadata, which it uses to keep track of the state of each segment as it processes operations for it. The metadata can be volatile (it can be fully rebuilt upon recovery) and contains the following properties for each segment that is currently in use:

-   **Name** the name of the Segment.
-   **Id**: Internally assigned unique Segment Id. This is used to refer to Segments, which is preferred to the Name.
-   **Storage Length**: the highest offset of the data that exists in Tier-2 Storage.
-   **Durable Log Length**: the highest offset of the committed data in Tier-1 Storage.
-   **Last Modified**: the timestamp of the last processed (and acknowledged) append.
-   **IsSealed:** whether the Segment is closed for appends (this value may not have been applied to Tier-2 Storage yet).
-   **IsSealedInStorage**: whether the Segment is closed for appends (and this has been persisted in Tier-2 Storage).
-   **IsMerged**: whether this Segment has been merged into another one (but this has not yet been persisted in Tier-2 Storage). This only applies for Transactions. Once the merger is persisted into Tier-2, the Transaction Segment does not exist anymore (so _IsDeleted_ will become true).
-   **IsDeleted:** whether the Segment is deleted or has recently been merged into another Segment. This only applies for recently deleted Segments, and not for Segments that never existed.

The following is **always** true for any Segment:  **Storage Length** <= **Durable Log Offset**.

### Log Operations

A Log Operation is the basic unit that is enqueued in the _Durable Log_. It does not represent an action, per se, but is the base for several serializable operations (we can serialize multiple types of operations, not just Appends). Each Operation is the result of an external action (which denote the alteration of a Segment), or an internal trigger, such as Metadata maintenance operations.

Every Log Operation has the following elements:
-   **Sequence Number**: the unique sequence number assigned to this entry (see more under _Container Metadata_).

These are the various types of Log Operations: 
-   **Storage Operations** represent operations that need to be applied to the underlying Tier-2 Storage:
 -   **StreamSegmentAppendOperation**: Represents an Append to a particular Segment.
 -   **CachedStreamSegmentAppendOperation**: Same as _StreamSegmentAppendOperation_, but this is for internal use (instead of having an actual data payload, it points to a location in the cache from where the data can be retrieved).
 -   **StreamSegmentSealOperation**: When processed, it sets a flag in the in-memory metadata that no more appends can be received. When the _Storage Writer_ processes it, it marks the Segment as read-only in Tier-2 Storage.
 -   **MergeTransactionOperation**: Indicates that a Transaction is to be merged into its parent Segment.
-   **Metadata Operations** are auxiliary operations that indicate a change to the Container Metadata. They can be the result of an external operation (we received an request for a Segment we never knew about before, so we must assign a unique Id to it) or to snapshot the entire Metadata (which helps with recovery and cleaning up Tier-1 Storage). The purpose of the _Metadata Operations_ is to reduce the amount of time needed for failover recovery (when needed):
    -   **StreamSegmentMapOperation**: maps an Id to a Segment Name.
    -   **TransactionMapOperation**: maps an Id to a Transaction and to its Parent Segment.
    -   **Metadata Checkpoint** includes an entire snapshot of the Metadata. This can be useful when during recovery - this contains all metadata up to this point, which is a sufficient base for all operations after it.

### Durable Log

The Durable Log is the central component that handles all Log Operations. All Operations (which are created by the Container) are added to the Durable Log, which processes them in the order in which they were received. It is made up of a few other components, all of which are working towards a single goal of processing all incoming operations as quickly as possible, without compromising data integrity.

#### Information Flow in the Durable Log

1. All received operations are added to an Operation Queue (the caller receives a Future which will be completed when the operation is durably persisted)
2. The Operation Processor picks all operations currently available in the queue (if the queue is empty, it will wait until at least one Operation is added).
3. The Operation Processor runs as a continuous loop (in a background thread), and has four main stages.
 1. Dequeue all outstanding Operations from the Operation Queue (described above)
 2. Pre-process the Operations (validate that they are correct and would not cause undesired behavior, assign offsets (where needed), assign _Operation Sequence Numbers_, etc.)
 3. Write the operations to a DataFrameBuilder, which serializes and packs the operations in DataFrames. Once a DataFrame is complete (full or no more operations to add), the DataFrameBuilder sends the DataFrame to the DurableDataLog. Note that an Operation may span multiple DataFrames - the goal is to make best use of the DurableDataLog throughput capacity by making writes as large as possible (but also taking into account that there may be a maximum size limit per write).
 4. When a DataFrame has been durably persisted in a DurableDataLog, the OperationProcessor post-processes all operations that were fully written so far (adds them to in-memory structures, updates indices, etc.) and completes the Futures associated with them.

#### Truncation
Based on supplied configuration, the _Durable Log_ auto-adds a special kind of operation, named _MetadataCheckpointOperation_. This operation, when processed by the _Operation Processor_, collects a snapshot of the entire _Container Metadata_ and serializes it to the _Durable Data Log_. This special Operation marks a **Truncation Point** - a place in the stream of _Log Operations_ where we can issue Truncate operations. It is very important that after every truncation, the first operation to be found in the log is a _MetadataCheckpointOperation_, because without the prior operations to reconstruct metadata, this is the only way to be able to process subsequent operations.

#### Operation Processor
The Operation Processor is a sub-component of the _Durable Log_ that deals with incoming _Log Operations_. Its purpose is to validate, persist, and update Metadata and other internal structures based on the contents of each operation.

#### Operation Metadata Updater
The Operation Metadata Updater is a sub-component of the _Durable Log_ that is responsible with validating operations based on the current state of the metadata, as well as update the Metadata after a successful committal of an operation. Internally it has various mechanisms to cope with failures, and it can rollback certain changes in failure situations.

#### Durable Data Log
The Durable Data Log is an abstraction layer to an external component that provides append-only semantics. It is supposed to be a system which provides very fast appends to a log, that guarantees the durability and consistency of the written data. The read performance is not so much a factor, because we do not read directly from this component - we only read from it when we need to recover the contents of the _Durable Log_.

As explained above, _Log Operations_ are serialized into Data Frames (with a single Operation able to span multiple such Frames if needed), and these Frames are then serialized as entries into this Durable Data Log. This is used only as a fail-safe, and we only need to read these Frames back if we need to perform recovery (in which case we need to deserialize all _Log Operations_ contained in them, in the same order in which they were received).

#### In-Memory Operation Log
The In-Memory Operation Log (ML) contains committed (and replicated) _Log Operations_ in the exact same order as they were added to the Durable Data Log. While the Durable Data Log contains a sequence of DataFrames (which contain serializations of Operations), the ML contains the actual Operations, which can be used throughout the Durable Log (and the _Storage Writer_).

The ML is essentially a chain of _Log Operations_ ordered by the time when the Operation was received. We always add at one end, and we remove from the other. When we truncate the _Durable Data Log_ the ML is also truncated at the same location.

### Read Index
The Read Index helps the _Segment Container_ perform reads from streams at arbitrary offsets. While the _Durable Log_ records (and can only replay) data in the order in which it is received, the Read Index can access the data in a random fashion. The Read Index is made of multiple Segment Read Indices (one per live stream).

The **Segment Read Index** (SRI) is a data structure that is used to serve reads from memory, as well as pull data from Tier-2 Storage and provide _Future Reads_ (tail reads). When a read request is received, the SRI returns a read iterator, that will return data as long as the read request parameters have not yet been satisfied. The iterator will either fetch data that is immediately available in memory, or request data from Tier-2 storage (and bring it to memory) or, if it reached the current end of the Segment, return a Future that will be completed when new data is added (thus providing tailing or future reads).

### Cache
The Cache is a component where all data (whether from new appends or that was pulled from Tier-2 storage) is stored. It is a key-value store, and both the _Read Index_ and any other consumer of _Durable Log_ operations (via its _read_ method) will be accessing it to fetch data. 

The Cache is defined as an abstraction layer, and currently there is only an in-memory implementation (via a HashMap) of it. In the future, we might consider replacing that with a memory-disk hybrid component, which will not be bound by the limitations of available memory.

### Storage Writer
----------------

Pravega is by no means the final resting place of the data, nor is it meant to be a storage service. The Tier-2 Storage is where we want data to be in the long term and Pravega is only used to store a very short tail-end of it (using Tier-1 Storage), enough to make appends fast and aggregate them into bigger chunks for committal to Tier-2 Storage. In order to perform this, it needs another component (Storage Writer) that reads data from the _Durable Log_ in the order in which it was received, aggregates it, and sends it to Tier-2 Storage.

Just like the _Durable Log_, there is one Storage Writer per _Segment Container_. Each Writer reads Log Operations from the In-Memory Operation Log (exposed via the _read_ method in the _Durable Log_) in the order they were processed. It keeps track of the last read item by means of its Sequence Number. This state is not persisted, and upon recovery, it can just start from the beginning of the available _Durable Log_.

The Storage Writer can process any _Storage Log Operation_ (Append, Seal, Merge), and since Pravega is the sole actor modifying such data in Tier-2, it applies them without restraint. It has several mechanisms to detect and recover from possible data loss or external actors modifying data concurrently.

Pravega Node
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

# Integration with Stream Controller
Actual methods for how _Segment Containers_ are mapped to hosts and what rules are used for moving from from one to another are beyond the scope of this document. Here, we just describe how the _Segment Store Service_ interacts with the _Stream Controller_ and how it manages the lifecycle of _Segment Containers_ based on external events.

## Segment Container Manager
Each instance of a _Pravega Segment Store Service_ will need a Segment Container Manager. The role of this component is to manage the lifecycle of the Segment Containers that are assigned to that node (service). It performs the following duties:
-   Connects to the Pravega Stream Controller Service-Side Client (i.e., a client that deals only with _Segment Container_ events, and not with the management of Streams and listens to all changes that pertain to Containers that pertain to its own instance.
-   When it receives a notification that it needs to start a _Segment Container_ for a particular Container Id, it initiates the process of bootstrapping such an object. It does not notify the requesting client of success until the operation completes without error.
- When it receives a notification that it needs to stop a _Segment Container_ for a particular Container Id, it initiates the process of shutting it down. It does not notify the requesting client of success until the operation completes without error.
- If the _Segment Container_ shuts down unexpectedly (whether during Start, or during its normal operation), it will not attempt to restart it locally; instead it will notify the Stream Controller Client of the fact.

# Data Flow
Here are a few examples on how data flows inside the Pravega Segment Store Service.

## Appends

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

![Stream Container](https://github.com/emccode/pravega/blob/master/doc/img/stream.container.3.png)

## Reads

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

![](https://github.com/emccode/pravega/blob/master/doc/img/stream.container.4.png)

## Seal Segment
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

## Merge Transaction
-----------------------------
1.  Node receives read request with *Batch Id*, *StreamContainer Id*.
2.  Node verifies if it is Leader for given StreamContainer. If not, returns an appropriate error code to client.
3.  Node delegates request to StreamContainer instance.
4.  StreamContainer verifies that the Batch belongs to the StreamContainer. If not, it returns an appropriate error code to the client.
5.  StreamContainer verifies the Batch is eligible for merging (TBD what the requirements are).
6.  StreamContainer seals the Batch (see [Seal Stream](#pravega-seal-stream) above).
7.  StreamContainer creates a new Merge Batch Entry and enqueues it into the Durable Log.
    1.  Durable Log takes the Merge Batch Entry and processes it internally, but does not wait for the operation to be actually completed (it only waits for the op to be serialized into the RTL).
8.  StreamContainer updates the Stream Metadata for the given stream indicating that the batch has been added (pretty much incrementing some offsets).
    1.  This sequence of events needs to be carefully implemented: we want to make sure that concurrent appends (with this operation) will not cause mismatches between the append offsets and the batch itself.
9.  Returns the length of the stream + batch (from metadata) to the caller.