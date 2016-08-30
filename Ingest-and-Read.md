Pravega Ingest and Read
=======================

-   [Publishing Events](#PravegaIngestandRead-PublishingEvents)

    -   [Determining the Segment](#PravegaIngestandRead-DeterminingtheSegm)

    -   [Finding the Segment Container for the Segment](#PravegaIngestandRead-FindingtheSegmentC)

    -   [Locating the Streaming Instance hosting the Segment Container](#PravegaIngestandRead-LocatingtheStreami)

    -   [Persisting (appending) the Event](#PravegaIngestandRead-Persisting(appendi)

        -   [A Note on Segment Containers](#PravegaIngestandRead-ANoteonSegmentCont)

-   [Synchronizing Data from Tier1 to Tier2](#PravegaIngestandRead-SynchronizingDataf)

-   [Consuming Events](#PravegaIngestandRead-ConsumingEvents)

    -   [Client-Side Processing of the Read Request](#PravegaIngestandRead-Client-SideProcess)

    -   [Processing the Read Request by the Pravega Node](#PravegaIngestandRead-ProcessingtheReadR)

    -   [Tail Reads](#PravegaIngestandRead-TailReads)

    -   [Catch Up Reads](#PravegaIngestandRead-CatchUpReads)

    -   [Long Polling (reading from the Future)](#PravegaIngestandRead-LongPolling(readin)

    -   [Summary of Guarantees](#PravegaIngestandRead-SummaryofGuarantee)

    -   [Multi-Protocol Access from Tier2 (ECS)](#PravegaIngestandRead-Multi-ProtocolAcce)

Overview

This document is an overview of the basic flow surrounding how data is published into Streaming Storage and how data is consumed from the system.  The reader should already be familiar with the [concepts of Streaming Storage.](/display/NAUT/Pravega+Concepts)

Publishing Events
=================

The following code shows how to create a Stream object by using API on a StreamController object.  The Stream object is used to create a Producer object and that Producer object provides the means by which an Event can be published into the Stream.

**Publish Event**

…

Stream s1 = stream\_controller.createStream(“stream1”, stream\_config);

…

Producer&lt;T&gt; p = s1.createProducer(t\_serializer, producer\_config);

…

p.publish(routing\_key, event);

…

Lets examine what happens in the publish operation.  The ultimate goal of the publish operation is to efficiently persist the Event data into the appropriate structure in the Streaming Storage system.

There are several key problems that need to be solved by the implementation of the publish() method:

1.  [Which Segment](https://asdwiki.isus.emc.com:8443/display/NAUT/Streaming+Storage+Ingest+and+Read#StreamingStorageIngestandRead-DeterminingtheSegment) should this Event be appended to?

2.  [Which Segment Container](https://asdwiki.isus.emc.com:8443/display/NAUT/Streaming+Storage+Ingest+and+Read#StreamingStorageIngestandRead-FindingtheSegmentContainerfortheSegment) is responsible for managing the Segment?

3.  [Which Pravega Node](https://asdwiki.isus.emc.com:8443/display/NAUT/Streaming+Storage+Ingest+and+Read#StreamingStorageIngestandRead-LocatingtheStreamingInstancehostingtheSegmentContainer) contains the Segment Container?

Once the client has located the right Pravega Node, the remaining task is to use the TCP wire protocol to [make the request to persist the Event](https://asdwiki.isus.emc.com:8443/display/NAUT/Streaming+Storage+Ingest+and+Read#StreamingStorageIngestandRead-Persisting(appending)theEvent).

Determining the Segment
-----------------------

This is where the Routing Key comes into play.  In the publish() method, the client provides a Routing Key and the Event data to be published. 

The Routing Key determines how this Event relates to other Events in the system.  Any two Events with the same Routing Key are guaranteed to be delivered to ANY consumer in the order in which they were received by the StreamingStorage system from the Producer.

The Routing Key can be any string: it could be a data item naturally occurring with the Event (like sensor-id, customer-id, metric-id, etc), it could be a randomly generated number, it could be a monotonically increasing integer, etc.  It is the client’s responsibility to associate the Routing Key with any higher level Event ordering semantic important to the application.  For example, if it is important to applications that Events be processed in order by customer-id, then choosing customer-id as the Routing Key would be the best choice.

The system implements the mapping between a Routing Key and its corresponding Segment using a consistent hash.  The Routing Key is consistently hashed to one of the Segments in the Stream.  Remember that the number of Segments can change over time, so the Segment containing an Event with a given Routing Key might change.  But in the time between a Segment merge or split operation, the Segment corresponding to a given value of Routing Key is the same.

The number of Segments for a Stream is cluster metadata maintained by the StreamController.  The Streaming Client caches this information and periodically updates its cache as Segments scale.

We now know which Segment the Event is bound for, but which Segment Container manages that Segment?

Finding the Segment Container for the Segment
---------------------------------------------

Each Segment is associated with exactly 1 Segment Container.  The Segment Container is the only object in the system that can append data to the Segment; serializing writes in this way allows us to make guarantees about Event ordering, durability and ensure the Segment does not become corrupted.

When a Pravega system is deployed, it is configured with a fixed number of Segment Container instances.   Segment Containers can be added or removed by an administrator, but we imagine this is done very infrequently.  Therefore we treat the number of Segment Containers as essentially static.

The relationship between a Segment and its Segment Container is determined by a hash function.  A hash of the Segment identifier (a combination of the Stream’s name and the Segment number) is generated and then a modulo taken relative to the number of Segment Containers in the system to determine the identifier of the Segment Container responsible for the Segment.

We now know which Segment Container manages the Segment, but which Streaming Instance hosts that Segment Container?

Locating the Streaming Instance hosting the Segment Container
-------------------------------------------------------------

A Pravega node hosts zero or more Segment Containers. 

We use Zookeeper to maintain information about which Pravega node hosts the Segment Container.  Zookeeper leader election is used to make sure there is always 1 Pravega Node hosting that Segment Container.  The Streaming Client keeps a cache of which Pravega node hosts which Segment Container leader, based on information retrieved from Zookeeper. 

Now that the system has figured out which Pravega node hosts the Segment Container for the Stream Segment, it knows where to send the Event to be persisted.

Persisting (appending) the Event
--------------------------------

Streaming Storage has defined a wire protocol using TCP sockets as the means by which a Streaming Client performs operations on the Streaming Storage cluster.

One of the operations defined by the wire protocol is the “append” operation.  The Streaming Client is responsible for serializing the Event into a byte stream and then sending an “append” operation to the right Pravega node.

When a Pravega node receives an “append” operation, it checks to make sure it still hosts the Segment Container object that is the “owner” for the targeted Segment (things can change, nodes can fail, so periodically the client’s metadata might be out of date; failure scenarios implemented by the Streaming Client and Streaming Instance are beyond the scope of this document).

In our case, we will assume the Pravega node contains the right Segment Container, in which case the “append” operation is sent to the Segment Container object for final processing.

The Segment Container receives the “append operation” and queues up a “write entry” in its internal queue of operations within its Durable Log, adding a callback so that it can process the response back to the Streaming Client.

When the “write entry” is dequeued and processed, the contents of the Event is written into Tier 1 storage and thus the Event is now durably persisted.  In addition, some metadata in the Segment Container is updated so the Event is now available for Consumers to read.  The write to Tier 1 and metadata update happens atomically.

When the Event is persisted (and metadata updated) the callback is triggered with a success code.  If the processing of the “write entry” failed, the callback is triggered with an error code.  The callback then prepares the Ack (or error) and returns it to the Streaming Client. 

Our system guarantees that the StreamingClient receives an Ack if and only if the Event is durably persisted and available for Consumers to read (or there is an error).

At some point in the future (see [Synchronizing Data from Tier 1 to Tier 2](https://asdwiki.isus.emc.com:8443/display/NAUT/Streaming+Storage+Ingest+and+Read#StreamingStorageIngestandRead-SynchronizingDatafromTier1toTier2) ) the Event data is moved into Tier 2 Storage.  Regardless of when this happens, Consumers can read the Event efficiently from either Tier 2 or Tier 1.  The Segment Container encapsulates where the Event data is actually persisted.

### A Note on Segment Containers

The Segment Container is not exclusive to a single Segment, in fact a Segment Container is usually responsible for managing many Segments across many different Streams.  This organization has huge benefits to overall system latency and throughput as we will observe. 

Consider the following figure:

<embed src="./media/image1.tmp" width="468" height="388" />

Writes to StreamA (Segments 3 and 4), Stream B (Segment 2) and StreamC (Segment 3) are all mapped to Stream Container 7.  This means that when data is written to Tier 1 storage, each IO contains data from multiple different Stream Segments.

We don’t do a separate write to storage for each append operation.  Rather, operations are queued up, and periodically a separate thread wakes up, dequeues all the operations and “batches” the write operations into a single update to Tier 1 Storage.  In this way, we achieve:

-   Much better throughput, especially when we have many small append operations

-   Much better average latency and overall more consistent latencies across all the operations[\[sgg1\]](#_msocom_1) 

-   No scaling limitation due to file descriptors; we don’t keep a separate file open per Segment in Tier1, therefore we avoid related scalability problems that Kafka has

It is difficult to tune Kafka to meet different applications, each with its own combination of frequency of append operations as well as size of each data item. 

<embed src="./media/image2.tmp" width="468" height="405" />

Because we multiplex appends from different Streams, we can have as good performance with high frequency small payload applications (eg IoT) as with low frequency large payload applications (such as animation rendering).

Synchronizing Data from Tier1 to Tier2
======================================

[\[sgg1\]](#_msocom_1) 

The ultimate goal of the system is to get Stream data into Tier 2 (ECS).  We need to keep Tier 1 as small as possible to make sure that we efficiently use memory and low-latency storage (SSD) so that tail reads/writes are fast. 

How does data get from Tier 1 to Tier2 ?  This process is called “Synchronization”.

Each Segment Container has a Synchronizer object with the responsibility of periodically moving Segment data from Tier 1 into Tier 2.  This process reads the entries in the Durable Log, and for certain entries, processes them as operations on Tier 2.

The Synchronizer batches write operations destined to the various Segment representations in Tier 2.  Instead of treating each separate append operation to the Segment as a separate write operation into Tier 2, we do a single write operation per Segment during each synchronization.

When the writes to Tier 2 storage are acknowledged, the Synchronizer cleans up Segment metadata in the readIndex and metadata cache to reflect which parts of the Segments are in Tier 2, and notifies the Durable log that the corresponding entries can be removed.

Consuming Events
================

Now lets take a look at how Events are consumed in the System.

**Consuming Events**

...

Consumer&lt;T&gt; c = s1.createConsumer(t\_serializer, consumer\_config, position, rateChangeListener);

…

Event t = c.getNextEvent(timeoutInMillis);

…

 

Just like with the Producer, the Consumer object is created from a method on a Stream object.  The creation includes a serializer that tells the system how to convert an Event from a stream of bytes into an object; a configuration for the consumer to set various configurable properties (such as which ConsumerGroup it is associated with), a position object and a rate change listener call back.

The position object indicates which subset of Segments in the Stream the Consumer will consume from and what offset in each Segment to consume from.  The position object is often determined by the Consumer’s relationship within a ConsumerGroup.

<embed src="./media/image3.tmp" width="468" height="236" />

Details of how the ConsumerGroup is formed, and how Segments are mapped to individual Consumers within a ConsumerGroup is beyond the scope of this document.  The system guarantees that each Event published into the Stream will be consumed by at most 1 Consumer within the ConsumerGroup.

The rate change listener is a callback that is invoked if the set of Segments within the Stream scales up or down, allowing the application to adjust by scaling the number of Consumer instances.

Client-Side Processing of the Read Request
------------------------------------------

The getNextEvent() operation blocks until an Event is available for consumption (or the given timeout expires).  The operation is implemented in the Streaming Client to manage the interaction between the client and the various Segments implemented in the system.

In the case depicted in the previous figure, our consumer (Consumer 1) is consuming from two Segments in Stream1.  A separate object for each Segment is set up in the client and manages a buffered read on that Segment.  Each object tries to keep a buffer of Events by aggressively invoking read operations for its corresponding Segment.

The read operation is targeted at the Segment Container object for the Segment. The mechanism by which the  Segment Container is located is described in [Finding the Segment Container for the Segment](https://asdwiki.isus.emc.com:8443/display/NAUT/Streaming+Storage+Ingest+and+Read#StreamingStorageIngestandRead-FindingtheSegmentContainerfortheSegment).   Once the client knows which Segment Container and which Pravega node to contact, it forwards the read request to that Pravega node using the wire protocol.

Processing the Read Request by the Pravega Node
-----------------------------------------------

When a Pravega node receives a read request, it does the usual check to make sure it hosts the Segment Container for the Segment and passes the request on to that Segment Container.

The read request asks for a certain number of bytes starting at a given offset in the Segment.  The read operation is fulfilled by gathering Events from some combination of Tier 1, Tier 2 or Events that may come in the future.

<embed src="./media/image4.tmp" width="468" height="213" />

In the above example, consider a situation in which each Event is 100 bytes.  E7 is an Event in Tier2 that starts at offset 700.

A read request for 400 bytes starting at offset 900 should return a stream of data corresponding to Events E9 and E10 from Tier 2 and Events E11 and E12 from Tier 1.

The Segment Container maintains several important structures to accelerate reads:

-   A “readIndex” that indicates for each Segment managed by the container:

    -   at which offset data is in Tier 2,

    -   and for the data in Tier 1, it contains an efficient in-memory map of where the Event data at various offsets can be found in memory.

-   A “cache” of data read from Tier 2 for each Segment

-   Other Segment metadata including the overall length of a Segment

In the diagram above, we see that Events E11 and E12 are in Tier 1 and thus available in memory for low latency reads via the readIndex.  Events E10 and older are in Tier 2.  Some of them will be in cache, some of them will require a read to Tier 2 storage. 

Tail Reads
----------

Tail reads are simple, efficient and done with low-latency.  It is basically a request to the readIndex to return the data found in various buffers indexed by the readIndex’s map.

Catch Up Reads
--------------

For Segment data not in Tier 1, we need to retrieve the information from Tier 2.  We don’t retrieve the data from Tier 2 one at a time with separate read operations; rather, we build a read-ahead cache to retrieve the required part of the Segment plus optimistically other data that may be requested in the near future by clients.  This cache of course will age out data not recently requested to maintain efficient use of memory.

The read-ahead cache makes efficient use of expensive read access to Tier 2 and reduces overall latency and increases throughput of catch-up reads.

Long Polling (reading from the Future)
--------------------------------------

Some requests cannot be filled by the current data in the Segment.  Referencing our example Segment, imagine a request to start reading at offset 1200 (e.g. after E12 (the last Event successfully published)).  In this case the Segment Container sets up a new long-poll read and adds it to the queue of long-poll reads maintained by the Segment Container.  These long-poll read objects wait until new data is published into the Segment, and when that data is available, the long-poll read objects are invoked, telling them about the newly available data. Data retrieved from long-poll reads are aggressively returned to the client via the wire protocol.

Summary of Guarantees
---------------------

The system makes the following guarantees to consumers:

1.  Events once acknowledged, are replicated and durably stored

2.  Events once acknowledged are available to be read by consumers

3.  Events are never duplicated or reordered internally

4.  The contents of a Stream are immutable; re-reading from any given point in the Stream will return the exact same data

5.  All Events in a Transaction will either all be appended to a Stream exactly once or none of them will be appended

These guarantees are made with the additional assertion that Events can be inserted with low latency and with very large throughput.  Furthermore Streams can scale to hundreds of millions of Events and each Stream is a very inexpensive object to create.

Multi-Protocol Access from Tier2 (ECS)
--------------------------------------

In EMC’s productized version of Streaming Storage, ECS is the embodiment of Tier 2 Storage.  Not only do we get an efficient, highly scalable, low-cost cloud-enabled Tier 2, we also get the possibility of accessing the Stream data through other protocols (such as HDFS, NFS, S3, etc) and even have the possibility of reading Streaming data across geographies via ECS’s Geo replication feature.

Streams are stored in ECS as directories/buckets and Segments appear as files/objects under the Stream.  The name of the file is prepended with the timestamp of when the Segment was created, this allows the client some way to reason about the relative order of the files within the directory.

 The following figure shows the directory/bucket structure for a Stream named “stream1” comprised of 4 Segments:

<embed src="./media/image5.tmp" width="468" height="243" />

The actual format of the file/objects corresponds to the way Events in a Segment are placed in storage:

<embed src="./media/image6.tmp" width="468" height="209" />

The Segment file/object should be treated as a sequence of bytes, the bytes are organized into a set of Event objects.  We will supply a Java class to deserialize this structure into Event objects.  Each Event object has a header and payload.  The header contains a Tag, Length and Timestamp.  The Tag is an integer (always the value 3).  It is an artifact of the way we enqueue operations like append, seal, merge, etc) within the Segment Container.  Essentially these are garbage bytes that should be ignored.  The Length field is the length of the payload.  The Timestamp contains the wall clock time on the client when the Event was submitted to the publish() operation.  The client is responsible for then deserializing the payload into whatever domain-specific objects are appropriate for his/her application.

 [\[sgg1\]](#_msoanchor_1)Section needs work

 [\[sgg1\]](#_msoanchor_1)Review email, add text on why
