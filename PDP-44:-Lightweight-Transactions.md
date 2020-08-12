# Motivation 

Pravega provides transactions for atomic update to a batch of events across routing keys. The transactions are designed such that when users create a new transaction, a new set of “shadow” segments are created for the transaction. These segments are separate from the stream’s active segments set and mimic their key range distribution such that events written into the transaction are routed to corresponding shadow segments as they would have routed if they were directly ingested into the stream. When a commit request is issued on the transaction, pravega controller service coordinates merging of shadow transaction segments into their stream segments.  

This transaction abstraction is very powerful as it allows users to get atomic guarantees for events written across multiple routing keys. However, the lifecycle of transactions during both create and commit phases requires distributed coordination across multiple segments which could be spread across multiple segment store instances.  

All the distributed coordination performed by controller service makes the transactions costly where the cost is not justified or amortized if there are small number of events in the transaction. 

If we could avoid the overheads of centralized coordination then that would make the transactions very fast to work with. However, inherently allowing for multiple routing keys in a transactions means they could be mapped to different segments whereby some form of coordination across multiple segments for atomic guarantee is inevitable.  

There is a popular use case where users may want to write several related events for a single routing key atomically. And using the aforesaid transactions for atomic guarantees could prove to be costly, particularly if the number of events being written is also small. We anticipate this to be a common use case and users may desire write performance equivalent to writing non-transactional data into the stream for small single routing key transactions.  

By limiting the scope for atomicity to a single routing key, since all data would be written to a single segment, it will require zero coordination while providing atomic update guarantees for a batch of events. 

# Proposal 

We propose to introduce a new concept called a “lightweight transaction”. This lightweight transaction abstraction is scoped to a single routing key and promises to provide atomic writes guarantees for batch of events with same routing key. Generally, all events from a routing key are written into the same stream segment. However, in case of scaling, the segment may be sealed and replaced. For sake of simplicity we will first describe how the approach will work for a single segment and then describe how we will provide exactly once write and atomicity guarantees across network glitches and segment sealed events.  

The mechanism for batch updates is conceived by leveraging the Append Batch wire protocol that pravega writers use for writing data to pravega. The append batch protocol is initiated when a writer sets up a new append with the segment store and then serialized bytes corresponding to the events are transmitted to the segment store in Append Block packets until an Append Block End packet is sent indicating the end of the batch. The append blocks are buffered on the server until an append block end is send, which is when all the data is written into the segment.  

Here is the sequence of actions from the user’s perspective: 

1. Users initiate a new lightweight transaction object by specifying a “routing key”.  

This would include talking to controller to get the active stream segments and their location and then selecting the segment which is responsible for the data corresponding to the routing key. A new Segment writer is instantiated for this segment whose range includes the consistent hash for the routing key. 

This also generates a new writerId against which the writer state is managed in the segment’s attributes on segment store.  

2. User invokes beginTransaction 

This sets up a new append with segment store by invoking a new setup append using the aforesaid writer id.  

3. User writes multiple events into this transaction. 

The data they write is sent over to segment store via append block messages. The segment output stream would optimize on the amount of data it writes into each block to minimize the network io.  

The data is also buffered on the client in case it needs to retransmit the data (in case the underlying segment is scaled).  

4. User calls commit on the transaction 

The segment writer sends append block end which results in the data being included atomically.  

At this point user can reuse this same lightweight transaction object to invoke another beginTransaction in which case we directly jump to step 2.  

 

# Lightweight Transaction: 

The above approach only requires to be implemented on pravega client by creating new abstraction classes for Lightweight transaction with transaction segment writer class.  

A new LightweightTransaction class maintains a runtime state -including a single segment writer object corresponding to the routing key and the current transaction. This segment writer will be similar to SegmentOutputStream but without automatic batching. This segment writer would maintain state about all the inflight events and the writer id and the event sequence numbers.  

It will allow for one ongoing transaction at any point and calling begin transaction should be matched by corresponding commit transaction.  If commit is called without a begin transaction or if beginTransaction is called multiple times before committing previous being transaction, it will throw an IllegalStateException.  

This class will also need to tackle failure scenarios like connection glitches or segment sealed events. To handle those cases, the segment writer will buffer all the data in the transaction locally and retransmit the data in case it was interrupted due to one of the handleable failure scenarios.  

 

## Sample usage: 
```
        LightweightTransactionWriter<String> txn = clientFactory.lightweightTransactionWriter("myRoutingKey", new JavaSerializer<String>()); 

        txn.beginTransaction(); 

        txn.writeEvent("first txn 1") 

              .thenCompose(v -> txn.writeEvent("first txn 2")) 

              .thenCompose(v -> txn.writeEvent("first txn 3")) 

              .join(); 

        txn.commitTransaction();  

 

        txn.beginTransaction(); 

        txn.writeEvent("second txn 1") 

              .thenCompose(v -> txn.writeEvent("second txn 2")) 

              .join(); 

        txn.commitTransaction();  

 ```

## Handling failure scenarios: 

### Intermediate connection failures: 

Since the batch is completed only when the writer sends append batch end, any partially created batch is discarded by segment store in case of connection failures and the client will establish a new connection with the new setup append and retransmit all the events.  

In case the client had issued an append block end, it would reuse the same writer id while reconnecting to the segment and as part of setup append, it would know the event sequence number till which it had written the data and if that sequence number is ahead of the starting sequence number for the current transaction, then the current transaction is considered committed.  

### Segment Sealed 

If a segment is found to be sealed, the LightweightTranscation object will replace the previous SegmentWriter with the successor segment writer and initiate a new setup append with the segment store for the new segment and retransmit all the events from the buffer.  

If the writer had already issued AppendBlockEnd but there was a connection glitch followed by a segment sealed, the writer will check the state with the sealed segment to determine the last event sequence number and if the transaction is not committed already, then it’s events will be retransmitted to successor segment.  

 

### Unhandled failure case: 
There is a corner case which also plagues pravega’s exactly once write guarantees – client encounters network glitch after issuing Setup block end and when it reconnects it finds the segment to have been deleted. In such cases there is no way for the client to determine if the previous attempt to write was successful or not. But this is very improbable and can happen only if during the network glitch time the stream is scaled and then truncated which deletes the said segment. The exactly once guarantee for writes is impossible to ascertain in this situation for both regular writers and light weight transactions as they rely on segment attributes of previous segment to determine if their write had succeeded or not.  

 

## Automatically Aborting or timing out transactions 

Users can either explicitly abort a transaction or it would be timed out if commit is not issued within the desired time. This will ensure that we release any buffers on client and segment store that were created for the data for this transaction. Since these are lightweight transactions and there is no centralized coordination, we can keep the timeout small. However, the timeout should not automatically compute time difference between start of transaction and now, as the time could have been spent in retrying due handleable failure conditions. So the timer should be triggered after completion of each user call (like write event). If the time elapsed between two write event calls or between writeEvent or commitTransaction call is greater than timeout period, only then should the transaction be aborted automatically. This will ensure that a transaction is automatically aborted only due to caller’s delay in working on the transaction rather than due to any environmental or mechanization induced delays.  

 

# Limitations:  

The drawback of lightweight transaction approach is that since this is a client side only approach, the client is required to maintain all the state of transaction in its memory, which includes buffering all the inflight events until user calls commit. We need to do this primarily to tackle failure scenarios like network glitches or segment sealed events. This means we ought to impose some limits on the amount of data in a single transaction otherwise it could overwhelm the client memory and possibly require wasteful network retransmissions.  

There is an equivalent cost on the segment store also because it buffers the append blocks until an append block end is received. Which means we ought to limit the size of the buffer or a user could use it to attack segment store.  

The question is what is a reasonable limit and should it be based on serialized size or number of events? If its serialized blob’s size, users have no real way of controlling the serialized size explicitly most of the times as they rely on third party libraries for serialization. If its number of events, that may not be a good idea either because that does not really constraint the size. We could keep it open but that opens us up for all sorts of misuses.  

Currently the writer batching size is bounded by a fixed upper bound of 16 mb. But that size limit doesn’t impact the user’s business logic, instead if only affects when the data is flushed to segment store. With a light weight transaction we cannot flush and complete the blocks implicitly, and hence the limit should be somehow communicated to the user and enforced. We can start with the same 16 mb limit on cumulative sizes of all serialized events (though the append block may be slightly higher because of event boundary markers (event sizes) in the payload. And if the size of transactional payload exceeds 16mb, we could throw meaningful exception which suggests users to use regular transactions for writing bigger amounts of data.  

 