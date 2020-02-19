**Status: IN REVIEW.**

Table of Contents:
1. [Motivation](#headers)  
2. [Requirements](#requirements)  
3. [Design](#design)  
4. [Server-Side Changes](#server-side-changes)  
5. [Client API](#client-api)  

***

# Motivation
Streams are currently the only primitive that Pravega exposes. The unit of data in a Stream is an Event, which is ingested via a Writer and consumed by means of a Reader. Due to the append-only nature of the data being ingested, Pravega provides excellent write performance. It also provides good read performance when Events are accessed (read) in sequence, however locating a single Event is not so easily done using the current API (we either have to save its Event Position in an external database or scan through the entire Stream until we find it).

Real-world analytical pipelines are seldom made up of just Stream Processing. Many applications require storing and retrieving state, and some applications even need to store results in some sort of database (whether structured or not). Such applications require complex deployments involving multiple different types of storage systems, each having its own deployment and runtime requirements. This can easily lead to having significant operational burdens.

We therefore propose the implementation of **Key-Value Tables** (**KVT**): a new primitive that organizes data as indexed **Key-Value Pairs** (**KVP**s) using nothing else but existing features already implemented in Pravega at this time. A KVT is a distributed [Key-Value Store](https://en.wikipedia.org/wiki/Key-value_database) that associates arbitrary Keys to Values and enables common operations on them, such as insertion, retrieval and removal. By providing Key-Value Tables as another primitive in Pravega alongside Streams, we aim to simplify the operational burden of analytical pipelines by not having to maintain disparate storage systems - both KVTs and Streams share the same underlying infrastructure powered by Pravega Segments.

# Requirements
KVTs should be able to support the following:
- **Define a number of partitions**. 
    - The KVT should then uniformly distribute the KVPs among these partitions.
- Optionally group Keys in **Key Families**.
    - All KVPs within the same Key Family will be assigned to the same Partition.
    - KVPs are not required to be assigned to a Key Family.
- **Operations for all KVPs** (that may or may not belong to a Key Family):
    - Insert, update or remove one KVP at a time.
    - Conditionally insert, update or remove one KVP at a time.
    - Retrieve one or more KVPs at a time.
        - The lookup will be by Key.
- **Operations only for KVPs that belong to the same Key Family**:
    - Atomically insert, update or remove one or more KVPs at a time.
    - Atomically, conditionally insert, update or remove one or more KVPs at a time. 
        - If more than one item, all items with conditions must be satisfied in order for the batch to be accepted.
    - Iterate through all Keys or KVPs within a Key Family.
- **Conditional Operations**
    - The Condition can be based on Versions. Each Key will have a version that is changed every time its associated value is changed. 
    - The Condition can be obtained either as a result of an insert/update operation or when a Key is retrieved.

**Out of scope**:
- Auto-scaling.
    - For this PDP, we do not aim to implement any sort of scale-up/scale-down of KVTs.
    - Support for scaling may be implemented in the future and may include input such as update frequency or partition load (number of KVPs per partition).
- Efficient KVP Iterators.
    - Iterators will make use of Table Segment iterators, which do not return KVPs in any particular order nor do they support range iterators at this time.
    - The only way iterators can be made now is by iterating through all KVPs in a Table Segment and filtering out Keys that do not match the filter.
        - A subsequent implementation of a "Sorted Table Segment" (out of scope for this PDP) would enable range iterators and make this operation significantly more efficient.

# Design
Key-Value Tables will build on the existing **Table Segments** (TS). As an analogy, KVTs are to Table Segments what Streams are to Stream Segments.

A quick recap of what Table Segments are:
- Non-distributed Key-Value Store backed by a single Pravega Segment
- Makes use of low-level Segment APIs (not exposed externally) to provide [ACID](https://en.wikipedia.org/wiki/ACID) characteristics. 
- [APIs](https://github.com/pravega/pravega/blob/master/segmentstore/contracts/src/main/java/io/pravega/segmentstore/contracts/tables/TableStore.java)
    - `put`: inserts or updates one or more KVPs. An update will either be accepted or rejected in its entirety (no partial updates). Conditional updates are also supported.
    - `remove` removes one or more KVPs, based on Key. A removal will either be accepted or rejected in its entirety (no partial removals). Conditional removals are also supported.
    - `get` retrieves one more more KVPs, based on Key.
    - `iterator` (over Keys or KVPs). Iterates over all Keys or all KVPs.

Key-Value Tables can take advantage of the same techniques employed today by Pravega to shard KVPs across the KVTs TSs. 

Here is the proposal on how they may be implemented:

### Control Path (Create, Delete)
- We create a `KeyValueTableManager` in the Client (similar to the `StreamManager`) that can be employed by a user to manage KVTs.
- The `KeyValueTableManager` will invoke Controller APIs (via GRPC), and the Controller will update its internal metadata to record the Creation or Deletion of a KVT.
- The Controller will also instruct the Segment Store(s) to create/delete the Table Segment(s) that are part of the KVT.

### Data Path
User-visible API:
- We create a `KeyValueTable` in the Client. This will expose the data-path APIs that are exposed to the user. See [Data Plane API](https://github.com/pravega/pravega/wiki/PDP-39-Key-Value-Tables#data-plane) below.
- The `KeyValueTable` will keep instances of the `TableSegment` interface (one per owned/active `TableSegment`) to which it will delegate the requests. 
- The `TableSegment` interface currently under implementation [Issue 4333](https://github.com/pravega/pravega/issues/4333). It will be built based on the existing code in [SegmentHelper.java](https://github.com/pravega/pravega/blob/master/controller/src/main/java/io/pravega/controller/server/SegmentHelper.java) class in the Controller. This PDP will not change the `SegmentHelper.java` to use this new API.

Hashing and Key Families:
-

# Server-side Changes
## Segment Store
No changes are anticipated.

## Controller
- Support for Key-Value Tables (as a sibling to Streams).
    - KVTs are made of Table Segments
    - Be able to Create, Delete and Seal a KVT.
    - Be able to locate a Table Segment (which Segment Store hosts it) that is part of a KVT.
- Steps:
    1. API for KVT - create/delete with configuration type. 
    2. API to get location of Table Segment.
    3. Define metadata for KVT and abstract their access and storage in MetadataStore interface.
    4. Create-Table workflow that will orchestrate creating different metadata and Table Segments
    5. Delete-Table workflow that will orchestrate deleting different metadata and Table Segments.
- The distribution and mapping to segment container require no change

# Client API 
### Control plane
**`i.p.client.admin.KeyValueTableManager`**
- Similar to its sibling `StreamManager`, it allows creating, deleting and managing KeyValueTables

### Data Plane
**`i.p.client.tables.KeyVersion`**
- Encodes versioning information about a `TableKey`. This can be used for conditional updates.

**`i.p.client.tables.TableKey<KeyType>`**
- Defines a Key in a KVT.
- Has an optional `KeyVersion`:
    - For retrievals, the user can find the latest version of a Key.
    - For updates/removals: if set, this will trigger a conditional update (otherwise it will be unconditional).
- `KeyType` is a user-defined type; user must supply a `Serializer<KeyType>` to `KeyValueTableFactory` to convert this to bytes.

**`i.p.client.tables.TableEntry<KeyType, ValueType>`**
- Defines a Table Entry in a KVT.
- Contains a `TableKey` and a `Value`.
- `KeyType` and `ValueType` are user-defined types; user must supply `Serializer<>` for each to `KeyValueTableFactory` to convert these to bytes.

**`i.p.client.tables.KeyValueTable`**
- API for a single KeyValueTable
- Has generic types for Key and Value (we'll require a `Serializer<>` for each)
- Inserts/Updates:
    - `put(TableEntry entry) -> KeyVersion`
        - Inserts/updates a KVP that does not belong to a Key Family. 
    - `put(String keyFamily, TableEntry entry) -> KeyVersion`
        - Inserts/updates a single KVP that belongs to a Key Family. 
    - `put(String keyFamily, List<TableEntry> entries) -> List<KeyVersion>`
        - Atomically inserts/updates a list of KVPs that belong to a single Key Family. 
- Removals:
    - `remove(TableKey key)`
        - Removes a KVP that does not belong to a Key Family.
    - `remove(String keyFamily, TableKey key)`
        - Removes a KVP that belongs to a Key Family.
    - `remove(String keyFamily, Collection<TableKey> keys)`
        - Atomically removes a set of KVPs that belong to a single Key Family.
- Retrieval:
    - `get(TableKey key) -> TableEntry`
        - Gets a KVP based on a Key that does not belong to any Key Family.
    - `get(List<TableKey> keys) -> List<TableEntry>`
        - Gets list of KVPs based on Keys that do not belong to any Key Family.
    - `get(String keyFamily, TableKey key) -> TableEntry`
        - Gets KVP based on a Key that belongs to a Key Family.
    - `get(String keyFamily, Collection<TableKey> keys) -> List<TableEntry>`
        - Gets list of KVPs based on Keys that belong to a single Key Family.
    - `keyIterator(String keyFamily, IteratorState continuationToken) -> AsyncIterator<...>`
        - Iterates through all Keys that belong to a Key Family. 
        - Continuation Token is used to resume an interrupted iteration.
    - `entryIterator(String keyFamily, IteratorState continuationToken) -> AsyncIterator<...>`
        - Iterates through all KVPs that belong to a Key Family. 
        - Continuation Token is used to resume an interrupted iteration.

**`i.p.client.tables.impl.*`**
- Internal implementation for KeyValueTable; not public.
- `TableSegmentImpl`: API to manage a single Table Segment. 
     - This somewhat mirrors what's in the Controller's SegmentHelper, but it's tailored for a more generic purpose.

**`i.p.client.KeyValueTableFactory`**
- This will be creating instances of `KeyValueTable` which can be used (similar to `EventStreamClientFactory`). 