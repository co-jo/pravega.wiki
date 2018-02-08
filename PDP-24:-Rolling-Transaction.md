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

## Segment Store changes: 
1. Allow creation of transaction segments even against sealed segments. (?)
2. Allow transaction segments lifecycle to be decoupled from their parent segments. (From discussion with @andrei no changes are required)
3. Allow merge of multiple sibling (same parent) transaction segments to be merged together into a new segment that is guaranteed to be owned by same segment container (for example, by reusing one of the merged transaction segment's id).  

## Client changes:
1. Client uses `Segment` object which has segment represented as `String scope, String stream, Integer segmentNumber`. This should change to `String scope, String stream, String segmentId` to support segment name of type `segmentNumber.#TxnId`

## Potentially inefficient scenarios and how we deal with them
TBD
 
## Discarded alternatives
1. Always make transaction segments top level segments upon commit
2. Rename transaction segments in segment store to elevate them to top level segments. 