## Motivation
We currently use zookeeper as the durable store for metadata stored by controller. This limits our scalability story of the controller because a)  zookeeper is not efficient for very large volumes of writes b) we are limited by storage capacity of provisioned zookeeper cluster.

Since we are building a KV store using segments, we intend to move most of controller metadata to KVS. 

## Goal
- Decouple cluster mangement and metadata store in the store abstractions to facilitate movement of metadata to KVS without relying on zookeeper's capabilities or a shared session. 
- Implement all metadata stores in controller with KVS as the durable store.  

## Non goal
Move cluster management out of zookeeper. 

## Proposal
In this document will describe changes to controller's metadata store abstraction and processing changes to work with any underlying store that provides following capabilities:

### Prerequisites:
1. A way to group related keys cheaply:
Either via a directory structure for storing keys and value a la zookeeper. Or creation of cheap tables so that all related keys can be placed in specific tables.
2. Efficient CRUD apis on key-value entries:
We should be able to create key value entries efficiently. We should be able to update existing keys and have ability to remove them. 
3. Table level get-all-keys.  

Controller instances are stateless and need to store all of the state in some shared durable store. Each controller instance independently performs processing of background workflows against incoming requests and mutate the persisted `state`. Each different processing is typically performed exclusively on one of the controller instances. Different background worker frameworks use different concurrency mechanisms but currently they are all predicated on using same client for cluster membership and store. This means losing membership also renders controller instance unable to update the state. 
~ However, we need to decouple cluster membership from the store while ensuring concurrency requirements for the processing are honored. ~ We have updated controller's processor's exclusive processing guarantees to rely on underlying store's optimistic concurrency support.
 
### Metadata 
There are 4 top level metadata stores used in controller: HostStore, TaskStore, CheckpointStore, StreamMetadataStore.
TaskStore and StreamMetadataStore also use indexes that are stored in zookeeper. 

1. Host Store:
This is used by cluster management. The information stored using the hostStore in zookeeper is directly watched by all segment store instances for segment container allocation. 
So it is non goal to move cluster management of segment store out of zookeeper. 

2. Task Store
Task store interface is used to store a durable task "lock" 
Task Framework:
TaskFramework is build to use a `Task store` to store metadata related to ongoing tasks. A task represents a background workflow that is performed mutually exclusively against a given resource by one of the controller instances. 
Task Store stores the information about all ongoing background tasks along with information about current `owner` of the task.  
We have only one type of `task` on task framework, for "stream creation". 

Proposal:
Remove task framework. It is an overkill to be only used for stream creation. CreateStream to be called as a `method` on each controller instance. If controller instance crashes while creating a stream, the client will anyway have to reattempt creation of stream as it would not have received positive response from controller. 
To handle concurrency during stream creation, we will employ the same concurrency model that we will use for all stream metadata updates (described later). At a high level, if two controller instances attempt to create the same stream concurrently, one of them will start stream metadata creation but the second one will then fence it out and complete the creation.

3. Event processor checkpoint store:
Event processors store their reader states in checkpoint store. 
This checkpoint store can be moved to a Table in KVS. 
```Key: <process-id, readergroup, reader-id> Value: reader's position (checkpoint)```

4. Stream metadata store:
Metadata Store manages multiple types of metadata for the stream. 
We will have the metadata broken up into multiple tables: 

** Common top level tables 
a. controller processes
```Key: process-id, Value: null```

b. List of Scopes 
Table name: "Scopes"  ```Key: scope-name Value: null```

c. List of streams under the scope. // One table per scope
Table name: `Scope-Name` ```Key: stream-name Value: null``` 

d. Bucketized streams for auto retention // One table per bucket 
Table name: Stream-Bucket-`i` ```Key: scoped-stream-name Value: null``` 

e. Deleted stream starting segment number
Table name: Deleted-Streams-table => ```Key: scoped-stream-name Value: last segment number```

f. Common 
```Key: 96 bit Counter, Value: current 96bit value
Key: Current batch number, Value: current int value
```

g. controller host index // transaction indexes
Table name: controller-process-id ```Key: txnId, Value: txn metadata version```

h. Streams specific tables 
TableName: `ScopedStreamName`_metadata
```Keys: record name, Value: record value
1. StreamConfigurationRecord
2. StreamTruncationRecord
3. EpochTransitionRecord
4. CommittingTransactionsRecord
5. currentEpochRecord
6. HistoryTimeSeriesChunk<Number>
7. SealedSegmentsShard<Number>
8. epoch<Number>
9. sealedSegment<Number>
10. retentionSet
11. streamCutRecord<Identifier>
```

i. TableName: `ScopedStreamName`_active_transactions_`epoch`
```Key: txn id, Value: active txn record```

j. TableName: completed_transactions_`batch`
```Key: <scoped-stream-name, txn-id> Value: Completion status ```

### Processing:
Processing against stream metadata (all stream workflows, including create stream):
We should expose version on stream metadata store interface so that processors work with the store entities by relying on optimistic concurrency and idempotent updates to metadata. 
This will allow us to be resilient to multiple processors attempting to update the same metadata record concurrently.
So if we run into a situation where two controller instances are processing same event concurrently, one of them will succeed in its attempt to update the metadata while the other will fail with a retryable WriteConflict exception. 

### Open Question
Should we maintain zookeeper based metadata store code or remove it entirely? 
Also, with KVS, there is an opportunity to optimize on number of store calls during updates by doing batch updates of multiple keys (for example, segment index and table in a single call). 

