# Proposal for rolling transaction in Pravega

Status: Under discussion

Related issues: [Issue 179](https://github.com/pravega/pravega/issues/179), [Issue 1344](https://github.com/pravega/pravega/issues/1344).
Discuss on: [Issue 2045](https://github.com/pravega/pravega/issues/2045)


Currently transactions and scale operation have implicit relationship because transactions are tied to parent segments against which they are created. This means we cannot proceed with scale and seal old segments until all transactions against those segments have completed. 
Since we do not want to stall scale for too long on account of transactions, we have introduced plethora of timeouts in our scheme which not only make our createTxn apis ugly, they also require clients to keep performing periodic pings lest their transactions timeout. 

Another problem is that even though writers are continuously writing data into a transaction, they still require "pinging" the transaction by calling a controller api. This is counter intuitive for application developer. It also opens up possibilities of all sorts of races where if a controller crashes before recording a ping, by the time client recognizes and connects to a different controller the transaction may have timed out. Such situations are clearly undesirable. 

### Objective: Allow transactions to have large timeouts and ability to exist across multiple scale epochs. 

We should be able to commit a transaction even after its parent segments have been sealed. If we are able to achieve this then transactions become decoupled from scale and can be committed at any point in time. This allows transactions to have large timeouts whereby removing the need for regular pings for these transactions. 

Currently when we commit a transaction, we merge txn segments into the parent segments. We propose to have two modes of transaction commits: 
1. If transaction epoch is same as current epoch, we will perform regular transaction segment merge. 
2. If transaction epoch is behind current epoch, we will make transaction segments first class segments. 

There are two ways in which we can achieve (2) -
1. "Elevate" transaction segment by renaming it to follow regular segment's naming convention. (introduce rename segment primitive in segment store) 
2. "Elevate" transaction segment by manipulating metadata in controller. (Note: we do not rename the segment but use txn segments original name which contains reference to parent segment). 

Advantages of `2` over `1` are: `1` will mean the new renamed segment may have a different segement container ownership from where the txn segment was created. This will mean reads from this txn segment will become inefficient. 
Disadvantage of `2` over `1` are: we will need to change the metadata scheme in controller. We will also need to update the client-controller protocol to handle changes to segmentId's scheme from integer to string. 

Since `1` will have a performance cost penalty while `2` has additional code complexity on controller, my suggestion is to choose `2`.

### Proposal:

- Linearize scale and commit transactions on a single processing channel (Stream Event Processor + Request Handler). 
This will ensure that while committing a transaction, no scale is being performed concurrently. 

- When commit for a txn is processed, one of the two things can happen:
1. If txn was created on the currently active epoch, then merge this txn with its parent segments (same as current flow)
2. If txn creation epoch is behind current active epoch, seal `active segments`, elevate txn segments as first class segments and successors to active segments, recreate identical `active segments`

Transaction commits across epochs follow a workflow similar to scale - create new duplicate segments, add txn segments and partial record in history table, then seal existing active segments. 

So as an example: Lets say we have two transactions created against epoch 1
1. epoch 1:s11, s12, s13 ... s1n 
2. create txn t1, t2 (against epoch 1)
   t1 segments created = s11.#t1, s12.#t1, s13.#t1 ... s1n.#t1
   t2 segments created = s11.#t2, s12.#t2, s13.#t2 ... s1n.#t2
3. t1 commit comes. active epoch = 1. 
   t1 is merged into s11, s12, s13 .. s1n
   t2 is still open
3. scale happens --> new segments after scale `s21, s22, s23 ... s2m`
   epoch 2: s21, s22, s23 ... s2m
4. t2 commit comes --> (txn epoch `1` < active epoch `2`)
- 4.a create duplicate active segments in segment store
- 4.b add s11.#t2, s12.#t2, s13.#t2 ... s1n.#t2 as next set of segments in metadata + duplicate active segments atomically. 
   `epoch 3: s11.#t2, s12.#t2, s13.#t2 ... s1n.#t2`
   `epoch 4: s41, s42, s43 ... s4m (partial)`  [Note: s4i is a duplicate of s2i]
- 4.c Seal active segments. complete partial record
     `seal s21, s22, s23 ... s2m -> (complete epoch 4 history record)`

A new create txn request, T3 can be received either:
case 1: before `4.b` : t3 epoch: 2.. t3 segments => s21.#t3 s22.#t3 s23.#t3 ... s2m.#t3
case 2: after `4.b` : t3 epoch: 4.. t3 segments => s41.#t3, s42.#t3, s43.#t3 ... s4m.t3

As an optimization, we can collect and merge multiple transactions from old epoch which have been marked for commit by merging them together into a single new epoch. 
We can do this because we first mark a transaction for commit and then execute the commit workflow. This allows us to collate few transactions that may belong to same epoch and have been committed.

Problems:
1. Create Transaction and Scale workflows can run concurrently. This means transactions can be created as active segments are getting sealed. 
2. Currently we maintain only two latest epoch nodes in the store (during a scale, only the latest otherwise) under which transactions are created. But with this proposed change transactions can live in a much older epochs, so we will need a mechanism to efficiently fetch the transaction metadata based on just the transaction id. 

## Controller changes:

1. Linearize commit transaction workflow on Event Processor.
2. Introduce two modes of commit workflow for transaction. 
3. Update scale workflow to not wait on transactions. Change Scale workflow to complete even if there are transactions against old epoch. 
4. Potentially change transaction id scheme from random GUID to function(epoch, unique id). Like TXID = new GUID (MSB = epoch. LSB = counter).  

Details of controller changes:
1.	Create Transaction:
Since Create transaction and seal segments (via scale) can occur concurrently, we need to stall scale while create transaction is ongoing. 
It is important to note that we don’t want to wait on completion of transactions, merely creation. 
What works in favour is that once scale starts, as first step, new segments are created and hence any subsequent request to create transaction happens on newer segments. 
So only transactions that are being created can impact scale. For this purpose we should introduce a new state in transaction called CREATING. Scale does not wait on transactions that have already reached OPEN state while they can actively wait for a fixed duration followed by cancellation of transactions left in CREATING state post this artificial delay before explicitly cancelling them.
 
2.	Commit Transaction:
As described, there are two ways commit could be proceeded with: commit within same epoch, and commit in a future epoch. 
In former case, it continues to work the way it happens presently. 
In latter case, commit workflow should opportunistically look for sibling transactions from same epoch and make a request to segment store:
```
COMMIT_TRANSACTION(parentSegmentId, newId, List<TxnIds-to-merge>)
```
Here parent segmentId is the id of the original parent (which is definitely sealed). This segmentId identifies the segment container owner for the new resultant segment we will create.
New id is the resultant name of the segment that should be create as parentId.#newId. Controller chooses this newId based on <epoch+txNum> scheme described above. By choosing the epoch in the new txn id as epoch in which this txn is elevated into first class segment, it will help improve query performance in finding epoch corresponding to txn. 
Note: New-id is nice-to-have and we can choose any one of the txn-ids from the list if creating a new id is infeasible. 

The way we can collect multiple transactions into a single request is by changing the scheme where we post single txn-id in commit requests. Instead commit request will only contain epoch. And once the event is picked up, it will look at all outstanding transactions under that epoch and create a temporary node which will capture all the transactions that will be committed as part of processing of this event. This ensures that if such a node exits, during failover, we complete the outstanding work without changing the ordering guarantees of transactions. 

Another advantage of his scheme is that since we can now commit on any epoch at any time, the need to "postpone" commits on new epoch is no longer required. Similarly, we can complete scale quickly and not worry about stalling the event processor checkpoint. So we dont need to encounter ScaleConflict exceptions. And we can give strong ordering guarantees in controller's event processing.  

3.	Abort Transaction:
Abort transaction works almost as it does presently, except it will no longer attempt to signal any incomplete scale operation. 
## Segment Store changes: 
1. Allow transaction segments lifecycle to be decoupled from their parent segments. (From discussion with @andrei no changes are required)
2. Allow merge of multiple sibling (same parent) transaction segments to be merged together into a new segment that is guaranteed to be owned by same segment container (for example, by reusing one of the merged transaction segment's id).  
3. Allow creation of new transaction segments even against sealed and potentially deleted segments. (this will be helpful for choosing a new-id while merging multiple transactions from an older epoch into a new name that still follows the scheme parent.#newid)


New API support(Either of the following will work, though first one is preferable). 

Either: 
```
// Merge multiple sibling transaction segments and create a new name for the merged segment as parentSegmentId.#newId
COMMIT_TRANSACTION(parentSegmentId, newId, List<TxnIds-to-merge>)
```
Or:
```
// Merge multiple sibling transaction segments and use name of one of the segments from the list such that all siblings are merged into the chosen sibling and have final segment as parentSegmentId.#txId
COMMIT_TRANSACTION(parentSegmentId, c, List<TxnIds-to-merge>)
```

## Client changes:
1. Client uses `Segment` object which has segment represented as `String scope, String stream, Integer segmentNumber`. This should change to `String scope, String stream, String segmentId` to support segment name of type `segmentNumber.#TxnId`

## Potentially inefficient scenarios and how we deal with them
We have three potentially inefficient scenarios that come up with rolling transactions scheme:

1. Transactions can commit at any time, whereby causing a scale like occurrence on the stream if commit comes after its original epoch was sealed. 
 
We still want to allow transactions to have arbitrarily large lease time with no restriction on lease renewal. We do this by removing their interdependence on scale by getting rid of `scaleGracePeriod` completely. 
This means if such transactions exist and are committed at arbitrary times, we can have lot of epoch transitions with active segments being sealed and recreated everytime such transactions are committed. 
The proposal works well if transactions are typically short lived (contained within an epoch). And if few transactions from an epoch spill over a scale epoch boundary, their commits will be requested within small time of each other whereby opening possibility of collating multiple transactions. 

If the applications behavior does not conform to the above behavior, and has large number of transaction commits happen at arbitrary times, each commit will result in an effective scale like behavior. This will be inefficient for applications as they will frequently encounter segment seals. 

But for more expected behaviour of short lived transactions with commit requests on same epoch coming within short span of each other opens a possibility of clubbing them together to reduce the churn. 

2. Possibility of cascading effect while committing transactions during scale which may lead to lot of new epochs being created unnecessarily. 
Take for example:
* epoch0: S00, S01 ... S0n
* epoch1: S10, S11 ... ... S1m

Transactions on epoch0 can be committed after epoch0 is sealed. Which means they will become first class segments so it will require epoch1 to be sealed and a duplicate recreated. Now transactions on epoch1 encounter a "scale like scenario" with epoch1 being sealed. So when they are committed, they will again require sealing of existing segments and recreation of duplicate segments. 
Something like:
* epoch0: S00, S01 ... S0n
* epoch1: S10, S11 ... ... S1m
* epoch2: S00.Txn, S01.Txn ... S0n.Txn
* epoch3: S10', S11' ... ... S1m'
* epoch4: S10.Txn, S11.Txn ... ... S1m.Txn
* epoch5: S10'', S11'' ... ... S1m''

This can keep cascading without any additional scale coming in and lead to performance overheads for our clients and potential explosion of metadata on controller.

To solve this, we need to associate duplicate segments with the original segment such that transactions from original epoch can be safely merged with duplicate epoch without requiring creation of newer epochs. We can achieve this by following transaction like naming scheme for duplicate epochs. This will effectively make them appear like siblings for transactions from original epoch and they can now be merged without requiring another seal operation. Thus cascading can be avoided. 

In the above example it would mean epoch3 looks something like `S10.#2, S11.#2 ... ... S1m.#2` and we will not need epoch4 and epoch 5 as transactions on epoch2 can be merged into epoch4 directly as with our naming scheme we have ensured they appear like siblings and their keyspaces are identical for us to allow such merges. 

However, this opens up requirement for ability to create transactions against sealed segments. Because segments from epoch1 would have been sealed but we have first class segments that are named using transaction like naming scheme. So we need ability to call createTxn(S10.#2, TxnId) it should create a new segment called S10.#TxnId (note: s10 is already sealed here but S10.#2 is not). This will make S10.#2 and S10.#TxnId effective siblings and as per earlier requirement, they can be merged. 

3. Currently createTxn is very efficient as transactions on old epoch block any scale to proceed until they are created and completed. However, with scale now needs to wait on any transaction in "creating" state until it is created and active before proceeding with sealing. However, since transactions can fail during creation phase and are typically cleaned up when their timeouts kick in, this can make the scale stall for large periods. 
So in order to avoid such occurrences we need to make scale cancel transaction creations after waiting for a reasonable period. This may cause some create transactions to fail (with a very low probability, as creates should not take longer that the wait period and seal is attempted only after new epoch's creation so newer transactions are created on new epoch). 

So even though we introduce a potential failure path during create transaction, where a create request can be cancelled by a scale, its probability will be very low and creates should continue to be as efficient as they are in present scheme.    


## Discarded alternatives
1. Always make transaction segments top level segments upon commit
2. Rename transaction segments in segment store to elevate them to top level segments.
