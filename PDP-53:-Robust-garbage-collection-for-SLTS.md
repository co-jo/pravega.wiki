Status: Draft.

# Summary 

This PDP discusses a change to our SLTS garbage collection implementation that would  make it more robust and comprehensively cover additional failure modes without adding complexity.

## Background
SLTS manages chunks to create abstraction of segment that can be appended at tail end and truncated at front end.

#### When does SLTS delete chunks ?
* Delete all chunks in segment after segment is deleted
* Delete chunks after segment is truncated
* Delete chunks after segment is de-fragmented
* Delete newly added chunks after failure to persist transaction
* Delete journal chunks after snapshot

#### Why does SLTS need delayed deletion of chunks ?
SLTS needs delayed deletion for chunks for following reason
* To prevent zombie SS instance from making destructive deletes that can potentially affect normal operations on 
* SLTS allows multiple parallel reads at the same time when segment is being truncated or merged. Therefore it is possible that read requests are in flight while chunks are deleted by truncate. Delayed delete prevents need to serialize such requests.
* Background GC allows SLTS to prioritize user requests over maintenance tasks like deleting chunks. 

## Shortcomings of the current implementation
As explained, instead of deleting the chunks immediately we must add chunk to GC queue. 
#### How current implementation works
* Current beta implementation uses in memory priority queue to maintain list of chunks to be deleted. 
* During SLTS operation only the metadata for chunk is marked for deletion and the work item is added to GC queue. 
* A background thread pulls work items from this queue and deletes chunks if corresponding chunk metadata is marked for deletion. 
* The actual deletion task happens on storage thread.

#### Limitations
The current garbage collection is implemented partially in an incremental fashion and does not cover all the failure modes. More specifically implementation does not handle following failure modes and therefore permanently creates/leaves garbage behind.
* The list of garbage chunks is maintained only in memory and therefore after SS restart, this list of garbage chunks is lost. (Persistent queue is planned but not implemented yet)
* The in memory queue is throttled and will not accept new GC tasks when max queue size is reached. This is a potential source of garbage leak
* For the chunks that have been created on LTS but not yet added to the metadata, when there is failure such chunks are leaked.

In addition to design problems, the current implementation is consuming memory by keeping data in memory.

Now the implementing solution for all unimplemented failure modes above is already planned, however during design discussions it became obvious that extending existing design will resulting adding multiple ad-hoc solutions to handle each case.

#### Root Cause
The main cause for all these problem is two fold
1. GC work item queue is not persisted.
2. We don't add chunks to GC queue until transaction is committed. 
This means there is a gap between when chunks become garbage and when they are added to GC queue. Any failure during that gap results in garbage leak.

## Proposal
Below is the summary of this proposal.

_**Add persistent GC Task queue using internal Event Stream**_
* A task stream is created for each container using Segment Container Event Streams.
  * For each container the stream name is fixed to be `GC_queue_<conainer_id>`
  * As explained in the PDP-52, the tasks queued in the stream are persisted via durable log.
* **Types of Tasks :** Three types of work items are added to the queue
  * DeleteSegmentTask : Deletes all chunks in given segment
  * DeleteChunkTask: Deletes a single chunks
  * DeleteJournalChunkTask : Deletes journal entry.
* Each task has start time associated with it, after which it is safe to delete the chunk. Task is not executed until is becomes eligible
  * All chunked are delayed by the same fixed amount of time.
  
_**Change current GC design to read from the persistent GC queue**_
* A GC background task pulls tasks from the queue
* The GC queue waits until the Task becomes eligible 
* Depending on the task chunks are deleted as follows 
  * DeleteSegmentTask : If segment metadata record is marked deleted, then unconditionally delete all chunks. No op otherwise.
  * DeleteChunkTask :  If chunk metadata record is marked deleted, then delete chunk. No op otherwise. 
  * DeleteJournalChunkTask : Unconditionally delete journal chunk.
* In case of any failure 
  * Correctly handles the case when chunk is already deleted or metadata is already deleted.
  * The task is enqueued again for the fixed number of times.  

_**Change SLTS operations to optimistically enqueue tasks for GC**_
* The main idea here is that most SLTS operations succeed therefore we optimistically add all the to be deleted chunks to GC queue before transaction is committed. 
  * The SLTS operations continues to mark metadata for deletion exactly the same way as before
  * If transaction fails to commit, the metadata is not changed and therefore chunks are not marked for deletion 
  * However GC queue still has

## Out of scope

This PDP does not change following 
* Garbage collector uses no more than fixed percentage of storage threads at any time.

## Key Design Changes
#### Public API Changes
None
#### Public Config Changes
None 

#### Internal API changes

Replace current GarbageCollector::addToGarbage method with more strongly typed methods 

* `void addChunkToGarbage(String chunkToDelete)`
* `void addSegmentToGarbage(String segmentToDelete)`

#### Internal functionality change
The changes are limited to internals of `GarbageCollector` class
* Use Event stream as described above.
* All SLTS operations are changed to add chunks/segments to GC queue in optimistic manner

### Observability
#### Metrics
#### Logs
#### Health Checks

## Key Concerns
#### Bootstrap
* The SLTS GarbageCollector is initialized post SLTS bootstrap and therefore does not need any special handling during bootstrap itself.
* The first SystemJournal snapshot is also generated after bootstrap is complete. Therefore SystemJournal does not need to delete chunks during `SystemJournal::bootstrap`
* As far as the SLTS is concerned the segments underlying the GC queue are treated like any other segment and served via 
#### Scalability and Concurrency

#### Performance Impact
* Many SLTS operations now have an indirect dependency on Durable log
#### Compatibility and Migration
* Backward compatibility 
   * Currently there are no persisted data structures related to GC that need to be migrated.
  
#### Fault Scenarios



## Assumptions
1. Event stream segment is treated as system critical and not throttled.
2. The typical clock skew on nodes is order of magnitude smaller than GC delay
3. Same GC delay setting works for all cases where we delete chunks
## Limitations



## Discarded Approaches
Following options were considered for implementing persistent GC queue
* **Maintaining the GC queue in SLTS metadata itself**
  * This is a good solution  but it does not handle newly created chunks 
  * Addition to GC queue has to be serialized or at least thread safe and has potential to become a bottle neck.
* **Periodically persisting GC queue to special chunks**
  * This approach has added complexity to handle zombie and failover scenarios.
  * Does not handle new chunk garbage leak during write failures
* **Periodically scan SLTS metadata and filter out**
  * disadvantage is that this involves whole table scans and does not 
  * complexity in efficient implementation.
* **Periodically scan LTS to discover orphaned chunks**
  * Not efficient at all. 
  * Needs admin tools and adds to deployment complexity.

None of the approaches above solve for all the failure modes at the same time and we may end up implementing all of the above to cover all scenarios.

## References
* [PDP 34: Simplified Tier 2](https://github.com/pravega/pravega/wiki/PDP-34:-Simplified-Tier-2)
* [PDP 51: Segment Container Event Processor](https://github.com/pravega/pravega/wiki/PDP-51:-Segment-Container-Event-Processor) 