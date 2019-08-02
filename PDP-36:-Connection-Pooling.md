## Introduction:
A Stream in Pravega is split into set of shards or partitions generally referred to as `Segment`s. When an event is written to the Stream by the Pravega Client it is written into one of these segments based on the event routing key. These `Segment`s which are a part of  `SegmentContainer`s are managed by the different Segment Store Service instances.

At present the Pravega `EventStreamWriter` creates new connections to different segment stores for every `Segment` it is writing to. A new connection to a segment store is created even when multiple segments are owned by the same segment store. In the case of `EventStreamReader`, every `Segment` being read by the Pravega client maps to a new connection.  `RevisionedStreamClient`, which enables to read and write to a Stream with strong consistency also creates new connection to a segment store for every `Segment` it is reading from and a new connection for every Segment it is writing to. 

The number of connections created increases if the user is writing and reading from multiple Streams.

The goal of connection pooling is to ensure a common pool of connections between the client process and the segment stores, which does not require a linear growth of the number of connections with the number of segments. 

## Requirements:
The requirement can be broken down into the following

* WireCommand Changes to enable connection pooling during Append path.
* WireCommand Changes to enable connection pooling during Segment Reads.
* WireCommand changes to enable connection pooling for the RevisionedStreamClient.
* Connection pool for Netty channels (`io.netty.channel.Channel`)  and enable the ability to match 1:1 replies that a request generated.


## API Changes:
No changes to the API are expected.