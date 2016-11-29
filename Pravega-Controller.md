# Controller API

Following are the APIs exposed by Pravega Controller
```
CreateStreamStatus createStream(StreamConfig streamConfig
UpdateStreamStatus alterStream(StreamConfig streamConfig)
StreamSegments getCurrentSegments(String scope, String streamName)
StreamSegments getCurrentSegments(String scope, String streamName, long timestamp)
List<Position> getNextSegments(String scope, String streamName, List<Position> current)
UUID createTransaction(String scope, String streamName)
TransactionStatus commitTransaction(String scope, String streamName, UUID txId)
TransactionStatus abortTransaction(String scope, String streamName, UUID txId)
TransactionStatus getTransactionStatus(String scope, String streamName, UUID txId)
```

# Stream Metadata Store Design

From the controller API, it follows that Controller needs to answer the following queries.

A. Read
   1. Find currently active segments (`ReadActiveSegments`)
   2. Find segments active at a given timestamp (`ReadActiveSegmentsAtTS`)
   3. Given a set of segments and whether they have reached End-of-Segment, find the next set of segments that can be read from, if any (`ReadSuccessors`)

B. Update
   1. Seal a set of segments and add a set of new segments (`Scaling`)
   2. Create/Commit/Abort a transaction (`CreateTx`/ `CommitTx`/ `AbortTx`)

## Following are key goals in the design of Stream Metadata Store

1. `ReadActiveSegments` query is invoked by Producers and tailing Consumers, for real time processing. Hence this query should be very efficient.
2. `ReadActiveSegmentsAtTS` is invoked by catchup consumers, hence it can be less efficient than `ReadActiveSegments`.
3. `ReadSuccessors` is invoked by catchup consumer when it completely reads a segment. It is typically invoked asynchronously, hence it is ok for it to be less efficient than the other two read queries.
4. Stream metadata scan should be avoided as far as possible for answering any query.
5. Query performance should be independent of number of streams in the system.

We shall store 3 tables per stream to manage the segments within that stream. This is depicted in the following image.

![Stream Metadata Store](https://github.com/bhargav-gulavani/pravega/blob/master/metadata-store.png)

<p align="center"><b>Figure 1. Stream Metadata Tables per Stream</b></p>

Legends.
  _S_ -> number of scaling operations on a stream, equals number of rows in History Table and Index Table.
  _m_ -> max number segments active at any given point of time, equals max row in History Table.


## Query Complexity
1. FindSegment given its number i: _O(1)_
   - Read _32_ bytes starting from _32*i_ in Segment Table
2. ReadActiveSegments: _O(m)_
   - Read last row from History Table
3. ReadActiveSegmentsAtTS: _O(k + log S)_
   - Find highest index smaller than _ts_ from Index, follow pointer into History table and fetch the row
4. ReadSuccessors: _O(k * (m + log S)<sup>2</sup>)_
   - Same as earlier, except that finding predecessors and successors may need to access Index and History Table and each such operation may need _O(m + log S)_
5. Scaling: _O(m + k + k’)_, where _k_ is no. of new segments, _k’_ is no. of sealed segments
   - Append _k_ new rows to Segment Table for _k_ new segments – _O(k)_
   - Append _1_ new row to History Table, key = scaling timestamp, value = new set of active segments – _O(m + k + k’)_
   - Add _1_ new scaling timestamp to index, may need index tree rebalancing – _O(1)_

## Store Choice
1. Currently we use ZK to store the stream metadata store tables. However, ZK performance degrades with the size of stored metadata. Furthermore, since the max size of znode data is 1MB, we need to split the tables if they grow beyond 1MB.

2. HDFS can be used to store the stream metadata store tables. Each table can map to a file in HDFS. Using HDFS, the stream metadata store can scale infinitely.

## Note on Stream Metadata Store growth.

The table sizes per stream is not static, it increases with scaling events on the stream. Each row in segment table is _32_ bytes long, each row in index table is _16_ bytes long, and each row in history table is _8m_ long where _m_ is a number of active segments at a given point in time. Suppose we assume that a scaling operation happens every hour where _n_ new segments get added and _n_ old segments get sealed, the segment table shall grow at the rate of _32n_ bytes per hour, index table shall grow at the rate of _16_ bytes per hour, and history table shall grow at the rate of _8m_ bytes per hour. If we assume _n=1_ and _m=5_, the rate of growth of per stream metadata is 88 bytes per hour. With this rate per stream metadata shall grow at the rate of 800KB per year. However, read and update query performance of `ReadActiveSegments`, which is called by producers and tailing consumers, and that of `Scale` operations is independent of the table sizes.