### Motivation:
Currently the way we store stream's time series are in monolithic blobs. There are chiefly three time series that are stored in single blobs namely segments record, history and sealed segments record. 
If a stream has large number of average active segments and scales very aggressively then its time series metadata values (segment table, history table and sealedSegmentsRecord) can grow to become unwieldy. 
As an example, if a scale is performed every second then in only one year, we will have at least over 31M segments and 31M epochs. If average number of segments are large, then history time series for 31M records with list of active segments will be proportionally high. 

So we need to reevaluate our schema to make it scale well for any stream comprising of arbitrarily large volumes of metadata. 

As stated at the start, the reason our metadata does not scale currently is because we store time series as a monolithic blob and perform computations by fetching the entire time series. 
There are obvious gains to be made if we stored individual records instead of time series in terms of scalability. But, if we simply put all records individually, we lose the locality benefits and the downside could be increased number of store calls. 
<p>
I will describe a scheme where, by restructuring the metadata columns across timeseries tables and storing individual rows of timeseries tables and changing the way we query against them,
we can improve the scalability of metadata without compromising on query processing times and number of store calls. 

### Following sections will take each metadata record and describe new changes to them:
----------------------------------------------------

#### 1. Segment Metadata: Information about the ranges for each segment 
* Before: segment table with each row representing a segment.
* After: Remove table and segment records. 

To get all metadata corresponding to a segment:
<p>i. segmentId captures the segment's creation epoch. 
<p>ii. Fetch epoch record and get all information about the Segment from the epoch record. 
<p>- segment creation time = epoch creation time
<p>- segment range = stored in epoch record 
 
----------------------------------------------------

#### 2. Epoch Record: Information about active segments that make an epoch 
* Before: history table 
* After: Store individual epoch records against the epoch key. Include segment range information in the epoch. 
- Maintain additional time based index for entire history.  
- Maintain additional chunked time series of deltas between epochs. 

```
index => key: "historyIndex", value: root node for N-ary tree. Root node contains keys which are time start -> leaf node. Leaf nodes to contain time -> epoch keys> 

individual records => Key: epoch, value: HistoryRecord

HistoryRecord: <referenceEpoch, list of SegmentsWithRanges, epochCreationTime>
SegmentsWithRanges: <SegmentNumber, rangeLow, rangeHigh>

```
Also maintain an additional value called "stream head" and "stream tail" records. This can be just the epoch number or the entire epoch record (preferred).  
```
key: "tail", value: list of current segments 

initialSegments
key: "head", value: truncation record (defaults to a value computed from epoch 0)
```

Note: maintaining an index allows us to perform any time-based queries. However, this index can suffer from scalability problems and can grow unmanagably large. 
<p>For example, if a scale happens every second, then in 1 year, we will have 31 million epoch records and hence 31M records to be indexed. at 16 bytes per index record, it will grow to a size of 500Mb in one year! 
This is a relatively simple engineering problem and we just need to split the index. 
There are few options here:
<p>i. We can store index in B+ tree and as index grows, it can keep getting split into child nodes. 
<p>ii. We can have a partial index. Say if we index every 1000th epoch record then we would have reduced the index size by 1000! So 500mb becomes 500 kb. But we lose the granularity.
<p>iii. remove index entirely. We cant unless we are ready to have very costly "getScaleMetadata" query. 
<p>
My suggestion is we go with a two level B+ tree, with root node containing 100k references to leaf nodes and each leaf node containing 10k records. This will give us ability to store 1 Billion records which is more than sufficient for our purposes. 

In addition to individual Epoch records and index, queries on streamcut require timeseries. Fetching individual epoch records will result in large number of calls to the store which would make those processing sub-optimal. 
We can store additional information in history time series. Since time series has scalability problems, we will store time series of deltas across epochs. We will chunk this time series to have fixed number of records. The chunk size will be chosen to ensure that each chunk is individually relatively smaller. 

So each row in time series will look as follows:
```epoch, reference epoch, (-)sealedSegments, (+)newSegments```
Typically, with auto scale, segments to seal will be bounded by `3` segments. NewSegments will be bounded by maxScaleFactor but would typically be small. Also, for rolling txn, we will simply use the reference epoch rather than storing all sealed and new segments delta as that captures the required information. 
At a chunk size of 1000 and average delta size of 100 segments, we will need 800 kb of data. Typically each chunk would be much smaller.  
Note: this time series will otherwise be sub-optimal for processing queries about segments and epochs and we will use individual epoch records for those. 

--------------------------------------------
#### 3. Sealed segments record:
Since we are losing epoch's timeseries (history table), to compute successors we need to store an additional information about each segment's sealing epoch. We can store it here with sealing size. 

* Before: Single record which is a serialized "java map" of sealed segment id -> last offset. This is not scalable! 
We can't store this record as java map just as before because it can grow very large and face scalabiity problems (31M records if one segment is sealed every second for a year).  
So we will need to do something better than that. We have two options:
* After:  
<p>Option 1. store each value as individual record
```key: sealed segment id, value: eosOffset + seal epoch```
Typically segments are sealed in a group (via scale or rolling transaction) and with large number of segments in the epoch (esp in rolling txn), it will result in very large number of store calls. 
<p>Option 2. shard the map and save different subsets in different shards as java map. 
Sharding can be based on "epoch". Lets say every shard contains segments from 1000 epochs. Each shard will not grow very large as number of new segments created in each epoch would typically be small (except rolling txn). So for 1000 epochs with an average of 100 segments created per epoch we have 100k entries in the map. The `shard-size-for-sealed-segment-map` can be fine tuned based on the kind of scale for metadata we would want to support. 

Note: finding the shard where a particular segment would be found is a simple hash (segment epoch divided by shard-size-for-sealed-segment-map). Another interesting property of such a map would be that all segments from same epoch are found in the same shard (and typically neighbouring epochs will be mapped to same shard). 
<p>
With either options, getSuccessor call will continue to be optimal as with few look ups from store we will know the successors. 
<p>However, sealedSegmentsRecord has been used for storing sealed segment sizes. Which is used in stream cut size computations and can also be used for `getSegmentsBetweenStreamCuts`. With option 1, there would be O(number of segment) calls to store to get their sizes. However with option 2 this would typically be much lesser number of calls. 
Suggestion is to go with option 2. 

--------------------------------------------------

#### 4. Truncation Record: Information about current truncation point of the stream. 
// No changes. 

--------------------------------------------------

#### 5. Retention Record: time series of stream cuts captured for retention. 

* Before: map of time -> StreamCutRecord 
* After: break it into `index + individual records`
```
index => key: "retentionIndex", value: <time -> sizeAtTime> 
individual records => key: time, value: StreamcutRecord   

StreamCutRecord: streamCut, time, sizeTillCut
```

Query: Get streamCut before size `s` (or time `t`) => (binary) search index to find the best matching truncation point. Fetch corresponding streamCutRecord. 

Suboptimal: purge stale stream cut records (all streamcut records before newly selected truncation record). Will result in O(number of streamCut records to be purged calls to the store. 
Though purge can be done in background as its presence does not cause any correctness issues. 

Note: retention period is governed by us and we do not go below 30 minutes so the index cannot grow beyond ~16000 records in a year which is completely managable. 
 
----------------------------------------------------

#### All other metadata records are either fixed sizes or individual values and will not become scalabiity bottlenecks. 

----------------------------------------------------

#### Next we will examine `all` operations and evaluate the impact of the above metadata schema changes on the processing costs. 

1.  #### getCurrentSegments: 
<p>O(1) 
   <p> read the `stream tail`

2.  #### getSegmentsAtTime: 
<p> O(constant) // 4 calls to store 
   <p> i. read history index root to find the correct leaf node. 
   <p> ii. read history index leaf node to find the epoch at the time. 
   <p> iii. read the `stream head`
   <p> iv. read history epoch node
   <p> v. compute active segments by overlaying `stream head` on epoch

3.  #### getSuccessorsWithPredecessors:
<p>O(constant) // 3 calls to store 
   <p> i. find segment's sealed epoch (from SealedSegmentsRecord). 
   <p> ii. then read segmentIds in the sealed epoch. 
   <p> iii. read previous epoch and compute successorsWithPredecessors  

4.  #### scale stream:
<p>O(number of segments to be sealed) // typically small for auto scale. Can be as many as `number of segments in an epoch` for manual scale. 
   <p> i. read tail of stream. 
   <p> ii. Compute epoch transition record.  
   <p> iii. create new epoch record. 
   <p> iV. seal old segments // O(number of segments to be sealed) calls to store to update sealed segment sizes and sealing epoch 
   <p> v. update history time series chunk and history index chunk if needed. 
   <p> vi. update `currentEpochRecord`
   <p> vii. update state and epochtransitionrecord. 
  

5.  #### rolling txn:
<p>O(`number of segments in txn epoch + number of segments in current epoch`) // this can be large if we have large number of segments in an epoch (say 50k). 
   <p> i. read txn epoch 
   <p> ii. read current epoch
   <p> iii. create txn epoch duplicate
   <p> iv. create current epoch duplicate 
   <p> v. commit txns // O(number of segments in txn epoch) calls to store to update sealed segment size for duplicate txn epoch segments. 
   <p> vi. seal current epoch // O(number of segments to be sealed) calls to store to update sealed segment size and sealing epoch 
   <p> vii. update history index and history time series chunk
   <p> viii. update `currentSegments` 
   <p> ix. update state and committingTxnRecord

<p> Note: if the underlying store supports batched updates, we can optimize on number of calls to store by doing a batched update. 

6.  #### truncation: 
   <p> i fetch existing `truncationRecord`
   <p> ii. verify newTruncationStreamCut > `truncationRecord.streamCut` // see `streamCutComparison`. 
   <p> iii. update truncationRecord. 
   <p> iv. identify segments to delete and segments to truncate 
   <p> v. update truncationRecord

```
O(constant). // we should be able to fetch history time series corresponding to epoch number and we should find all concerned epochs within one or two chunks. 
computeEpochCutMapWithRanges => 
epoch = highestSegmentNumber(SC1).epoch 
toFind = streamCut.segments
while(!toFind.isEmpty) {
  epoch.getRecord.contains(toFind).foreach(x -> toFind.remove(x); epochCutMap.put(segmentRecord(x), epoch));
  epoch--;
}
```

`streamCutComparison`: 
<p>O(number of epochs that stream cut spans) // for computing epoch cut maps.
   <p> i. computeEpochCutMapWithRanges
   <p> ii. compare(SC1, SC2) => SC1.foreach(s1 -> SC2.noneMatch(s2 -> s1.overlaps(s2) && s1.id > s2.id))

`computeSegmentsToDelete`: 
<p>O(`current.epochCutMap.highEpoch - previous.epochCutMap.lowEpoch` / shard-size-for-sealed-segment-map) calls to store. Should be fairly small.  
   <p> i. delete getSegmentsBetweenStreamCuts (`stream head`, currentStreamCut). 

7.  #### getSegmentsBetweenStreamCuts
<p> O(number of epochs between two stream cuts / shard-size-for-sealed-segment-map) 
   <p> i. compute epoch cut map for both stream cuts. 
   <p> ii. loop between epochs SC1.epochCutMap.lowEpoch till SC2.epochCutMap.highEpoch and keep including segments in the result set by fetching them from sealedSegmentsRecord shards. 

8.  #### retention: 
<p> O(number of epochs between previous and new stream cut) + O(number of segments to delete) calls to store 
   <p> i. getRetentionIndex 
   <p> ii. compute new truncation record 
   <p> - getCurrentSegments and generate streamCut // O(1) call to store
	<p> // O(1) store call to generate epoch cut map for the given stream cut.
   <p> - computeSizeTillStreamCut
   <p> iii. find truncation streamcut record from retention index that satisfies retention condition. Compute new truncation record and submit. 

`computeSizeTillStreamCut` -> 
<p>O(number of epochs between two stream cuts / shard-size-for-sealed-segment-map) 
   <p> i. see if there exists a previous streamcut till which we know the size (previous stream cut in retention set). 
   <p> ii. Find segments between two stream cuts. 
   <p> iii. find sizes of all such segments and compute size of segments between streamcuts. 
   <p> iv. compute new stream cut size as increment over previous stream cut size.  

Note: Typically `number of epochs between two stream cuts / shard-size-for-sealed-segment-map` should be fairly small number if shard-size-for-sealed-segment-map is large enough. For example, if two stream cuts are far apart (say a year) and we have 31M epochs between them, if the shard size is 1000, we would have reduced the number of calls to store to 31k. 

9. #### getScaleMetadata
<p>O(number of epochs) calls to the store. // we can limit this based on the window that UI is interested in and only fetch a limited number of epochs. So we need a time based history index using which we only fetch limited number of epochs that the UI is interested in.
<p>If the history index is maintained as a B+ tree with 2 levels and branching factor of 10k then we should be able to support 10k * 10k records. Each leaf node will store 12 bytes of information (time -> epoch) so 10k records will take 120kb space. 