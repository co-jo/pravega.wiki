# Summary
The Goal of watermarking is to provide a time bound from the writers to the readers so that they can identify where they are in the stream. The bound should always be conservative. Meaning that if the writer’s time is well behaved, the mark should indicate to the reader that it has received everything before a timestamp. (It may well have received more than this)

This immediately raises the issue of how `time` is defined and what properties does it have. This proposal avoids answering that question by leaving it up to the application. This decision was made for two reasons:
1. Different applications may have different requirements for time.
1. In many applications, meaningful time is necessarily related to the data itself.

## Overview
The general approach is add new APIs to allow the writer to provide time information. This is aggregated by the controller and stored in a special segment associated with the stream. The information stored is timestamp, streamCut pairs. 

The timestamp is derived by taking the minimum of the most recently reported timestamp across all writers. The streamcut is a location in the stream at an event boundary that is at least as far into the stream as the location of the writers when the timestamps were provided.

The readers can read these streamCuts and timestamps from the special segment, and use the ReaderGroupState to coordinate where they are relative to one another. 

# API Changes
## Client Factory changes
When writers are created a new field would need to be specified `writerId`
```java
<T> EventStreamWriter<T> createEventWriter(String writerId, String streamName, Serializer<T> s, EventWriterConfig config);
```
the same goes for transnational writers:
```java
<T> TransactionalEventStreamWriter<T> createTransactionalEventWriter(String writerId, String streamName, Serializer<T> s, EventWriterConfig config);
```
This would be a breaking API change.

## Event writer API changes
In our public interface we add a new API on `EventStreamWriter`.
```java
    /**
     * Notes a time that can be seen by readers which read from this stream by
     * {@link EventStreamReader#getMostRecentWatermark()}. The semantics or meaning of the timestamp
     * is left to the application. Readers might expect timestamps to be monotonic. So this is
     * recommended but not enforced.
     * 
     * There is no requirement to call this method. Never doing so will result in readers invoking
     * {@link EventStreamReader#getMostRecentWatermark()} receiving a null.
     * 
     * Calling this method can be automated by setting
     * {@link EventWriterConfigBuilder#automaticallyNoteTime(boolean)} to true when creating a
     * writer.
     * 
     * @param timestamp a timestamp that represents the current location in the stream.
     */
    void noteTime(long timestamp);
```
Calling this API is totally optional. Instead a user can use a configuration parameter to automate invoking the method passing wall clock time.

On the Transactional writer we would also need to add support. However because unlike the normal writer it does not continuously emit data, but rather new data is only added at commit time, it makes sense to overload `commit()` by adding an optional timestamp parameter:
```java
    /**
     * Commits the transaction similar to {@link #commit()}, but also notes an associated timestamp.
     * Similar to {@link EventStreamWriter#noteTime(long)}.
     * 
     * @param timestamp A timestamp associated with this transaction.
     * @throws TxnFailedException The Transaction is no longer in state {@link Status#OPEN}
     */
    void commit(long timestamp) throws TxnFailedException;
``` 
The timestamp is passed to the controller as part of the commit. This way a commit simultaneously commits the data and supplies the corresponding timestamp.

## Config changes
The `StreamConfiguration` would have the new parameter:
```java
    /**
     * The duration after the last call to {@link EventStreamWriter#noteTime(long)} which the
     * timestamp should be considered valid before it is forgotten. Meaning that after this long of
     * not calling {@link EventStreamWriter#noteTime(long)} readers that call
     * {@link EventStreamReader#getCurrentTimeWindow()} will receive a `null` when they are at the
     * corresponding position in the stream.
     */
    private final long timestampAggrigationTimeout;
```    
The `EventWriterConfig` would have the new parameter:
```java
    /**
     * Automatically invoke {@link EventStreamWriter#noteTime(long)} passing
     * {@link System#currentTimeMillis()} on a regular interval.
     */
    private final boolean automaticallyNoteTime;
```
Because it may take some time for all the writers to come online, for a new stream we may also want to add an intentional delay before writing the first mark to the marks segment. This may or may not be configured on a per-stream basis.

## Event reader API changes
On the reader side, we would add a new method on the `EventStreamReader` to obtain the location of the reader in terms of time: 
```java
    /**
     * Returns a window which represents the range of time that this reader is currently reading as
     * provided by writers via the {@link EventStreamWriter#noteTime(long)} API.
     * 
     * If no writers were providing timestamps at the current position in the stream `null` will be returned.
     *  
     * @return A TimeWindow which bounds the current location in the stream, or null if one cannot be established.
     */
    TimeWindow getCurrentTimeWindow();
```
Where `TimeWindow` is defined as:
```java
/**
 * Represents a time window for the events which are currently being read by a reader.
 * 
 * The upper time bound is a timestamp which is greater than or equal to any that were provided by
 * any writer via the {@link EventStreamWriter#noteTime(long)} API prior to the current location in
 * the stream.
 * 
 * Similarly the lower time bound is a timestamp which is less than or equal to the most recent
 * value provided via the {@link EventStreamWriter#noteTime(long)} API for by any writer using that
 * API at the current location in the stream.
 *
 * upperTimeBound will always be greater than or equal to lowerTimeBound.
 */
@Data
public class TimeWindow {
    private final long lowerTimeBound;
    private final long upperTimeBound;
}
```
Note that the `TimeWindow` that is seen by readers can be affected by `timestampAggrigationTimeout` in the config above. Different applications may wish to be more or less conservative as to when writers are 'alive' and need to be considered.

# Internal Changes
To support this new API some additional information is needed. 

For each Event Stream we add a metadata segment which contains timestamps. (This is referred to below as the ‘marks segment’) It contains records which consist of:
* A timestamp
* A set of writer ids
* A streamCut

To write this data the controller would need more information supplied to it by the client and the service. 
On the `Controller` interface on the client we would need to add the `writerId` and the `timestamp` to a transaction commit call:
```java
     /**
      * Commits a transaction, atomically committing all events to the stream, subject to the
      * ordering guarantees specified in {@link EventStreamWriter}. Will fail with
      * {@link TxnFailedException} if the transaction has already been committed or aborted.
      * 
      * @param stream Stream name
      * @param writerId The writer that is comiting the transaction.
      * @param timestamp The timestamp the writer provided for the commit (or null if they did not specify one).
      * @param txId Transaction id
      * @return Void or TxnFailedException
      */
     CompletableFuture<Void> commitTransaction(final Stream stream, final String writerId, final Long timestamp, final UUID txId);
```
and we would need to add a brand new call to propagate the information obtained from a call to `noteTimestamp()` on `EventStreamWriter`. That would look like:
```java
    /**
     * Notifies that the specified writer has noted the provided timestamp when it was at
     * lastWrittenPosition.
     * 
     * This is called by writers via {@link EventStreamWriter#noteTime(long)} or
     * {@link Transaction#commit(long)}. The controller should aggrigate this information and write
     * it to the stream's marks segment so that it read by readers who will in turn ultimately
     * surface this information through the {@link EventStreamReader#getCurrentTimeWindow()} API.
     * 
     * @param writer The name of the writer. (User defined)
     * @param stream The stream the timestamp is associated with.
     * @param timestamp The new timestamp for the writer on the stream.
     * @param lastWrittenPosition The position the writer was at when it noted the time.
     */
    void noteTimestampFromWriter(String writer, Stream stream, long timestamp, Position lastWrittenPosition);

    /**
     * Notifies the controller that the specified writer is shutting down gracefully and no longer
     * needs to be considered for calculating entries for the marks segment. This may not be called
     * in the event that writer crashes.
     * 
     * @param writerId The name of the writer. (User defined)
     * @param stream The stream the writer was on.
     */
    void writerShutdown(String writerId, Stream stream);
```
In order to supply this `Position` the `EventStreamWriterImpl` would need to internally track the offsets for the segments it was writing to. To do this we would piggyback this information onto the acks it is already receiving from the server. This would involve making a backwards compatible change to the wire protocol to add a `currentSegmentWriteOffset` to `DataAppended`:
```java
     @Data
     public static final class DataAppended implements Reply, WireCommand {
        final WireCommandType type = WireCommandType.DATA_APPENDED;
        final UUID writerId;
        final long eventNumber;
        final long previousEventNumber;
        final long currentSegmentWriteOffset;
//...
```
A similar field would be required for `SegmentMerged`: 
```java
     @Data
     public static final class SegmentsMerged implements Reply, WireCommand {
        final WireCommandType type = WireCommandType.SEGMENTS_MERGED;
        final long requestId;
        final String target;
        final String source;
        final long newTargetWriteOffset;
//...
```
This would expand the size of each of these messages by 8 bytes. It would be compatible because the absence of the field can be detected.

## Server changes
Besides returning the current offsets on merge and ack there are no changes required. In the event that a `SegmentMerged` is lost and the client reconnects to see the segment is already merged, the client can synthesize a valid if conservative offset by calling `getSegmentLength()`.

## Client changes
Internally the writer needs to collect the offsets returned in the Acks it is receiving from the server. When `noteTime` is invoked it sends the timestamp provided along with the latest offsets it has for the segments it is writing to are sent to the controller’s `noteTimestampFromWriter` method.

For a transactional writer, it just passes the timestamp specified on commit to the controller.

Each reader needs to read from the mark segment and compare its position to the streamcuts. 
In the reader group state, a new Map needs to be added from reader to timestamp.
Every time a reader advances beyond a streamCut (counting as its own any unassigned segments) it updates its entry in the reader group state providing the timestamp it just passed. If a reader loses its last segment it removes itself from the map.

When the `getCurrentTimeWindow` method is called on the reader or the reader group state, the minimum time in the map in the reader group state for each stream is returned. IE: The result is a `TimeWindow` where the value is the greatest lower bound of the writer times.


## Controller changes
The role of the controller is to take the timestamps from all of the writers on the stream and write out a stream cut that is greater than or equal to the maximum of all writer’s positions and a timestamp that is the minimum of all of the writers. 

A call to `noteTimestampFromWriter` or `commitTransaction` updates a structure with the position of the writer (or where the transaction committed) and the timestamp provided. In the case of commit the controller will need to obtain the position information itself, where as in the case of `noteTimestampFromWriter` it is explicitly provided by the client. 

To do this there needs to be a single controller instance responsible for aggregating this data for any given stream. It may be useful for this to be the same instance that is managing transactions for that stream.

In the event that a controller instance crashes, the in memory structure will be temporarily lost. It can be recovered by reading the last value written. During recovery there will be a gap where time does not advance.

# Compatibility and Migration
Use of the API for marking is optional. In the event that the writer does not provide us with any information, nothing will be written to the mark segment and the reader will not be able to receive timestamps.

The only backward incompatible change it the addition of the `writerId` to the call to create a new writer.

# Future possibilities
One natural extension to this idea is to allow the user to request a streamCut for given time. We could implement this if we had an index of the marks segment. This could be done by maintaining an ‘index segment’ which contained records that consist of:
* an offset (a pointer to the mark segment)
* A timestamp.
Which are a fixed 16 bytes.

Because the index segment has fixed size records we could easily perform a binary search on it to obtain the closest streamcut in the marks segment to any given timestamp.

Another possible improvement is to use the time information to help with reader rebalancing.
If a stream is marked, when readers rebalance segments instead of rebalancing by summing the number of bytes remaining, they can instead use their time location in the stream to compare who is ahead or behind.

# Disadvantages
## Ties time/progress to a long
Because it becomes part of our API, time is necessarily defined in terms of a long. For some applications this may not be desirable as it does not represent the application's notion of progress.

## Applications reading from multiple streams
This proposal focuses on a single stream, there are applications that process multiple streams. [Enrichment joins](http://training.data-artisans.com/exercises/eventTimeJoin.html) are a good example for the case in which the time is aligned for the multiple streams.

For the case in which time is not aligned, it does not make sense to talk about watermarking. The contract of watermarks is that once the operator receives a watermark for time t, all events with timestamp t or earlier have been received. With streams with data corresponding to time epochs that might not even overlap, such a contract is meaningless. 

## Time window bounds may not be tight
The upper bound provided for time may be quite far behind if one writer had not noted the time for a while when the data was being written. Similarly if a connection is dropped after a segment is merged the offsets for that segment may be behind.

The lower bound is also slack in the event that clocks are not well synchronized. Similarly if committing transactions has a very high latency, it will add to the uncertainty in the lower bound.

# Discarded Approaches
## Keeping a time index on a per segment basis
This could provide a very similar API to the one proposed, and eliminate much of the work done on the controller. However it requires significant changes on the server side and does not work with transactional writers.

## Only supporting ingestion time
Ingestion time has a lot of nice properties, like you don’t actually need to know or hear from all the writers to advance time. However it just doesn’t work for all use cases. Particularly historical data could be a problem. 

## Using extended attributes instead of a index segment
If the SegmentStore could provide API like `findNextAttributeFollowing(Key)` and could scale to very large numbers of attributes, this could be an alternative to the index segment. 
This requires a lot of work server side and would be less compact in terms of storage.
The advantage it would have is that creating a new reader group based on a timestamp would be faster. However this is a rarely performed operation that is not performance critical.

# References
Watermarking in other systems:
* Millwheel: https://ai.google/research/pubs/pub41378.pdf
* Dataflow: https://ai.google/research/pubs/pub43864
* Gigascope: www.vldb.org/conf/2005/papers/p1079-johnson.pdf