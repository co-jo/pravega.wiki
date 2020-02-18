**Status: Draft.**

***

# Motivation
Streams are currently the only primitive that Pravega exposes. The unit of data in a Stream is an Event, which is ingested via a Writer and consumed by means of a Reader. Due to the append-only nature of the data being ingested, Pravega provides excellent write performance. It also provides good read performance when Events are accessed (read) in sequence, however locating a single Event is not so easily done using the current API (we either have to save its Event Position in an external database or scan through the entire Stream until we find it).

Real-world analytical pipelines are seldom made up of just Stream Processing. Many applications require storing and retrieving state, and some applications even need to store results in some sort of database (whether structured or not). Such applications require complex deployments involving multiple different types of storage systems, each having its own deployment and runtime requirements. This can easily lead to having significant operational burdens.

We therefore propose the implementation of **Key-Value Tables** (**KVT**): a new primitive that organizes data as indexed **Key-Value Pairs** (**KVP**s) using nothing else but existing features already implemented in Pravega at this time. A KVT is a distributed [Key-Value Store](https://en.wikipedia.org/wiki/Key-value_database) that associates arbitrary Keys to Values and enables common operations on them, such as insertion, retrieval and removal. By providing Key-Value Tables as another primitive in Pravega alongside Streams, we aim to simplify the operational burden of analytical pipelines by not having to maintain disparate storage systems - both KVTs and Streams share the same underlying infrastructure powered by Pravega Segments.

# Requirements
KVTs should be able to support the following:
- Define a number of partitions. The KVT should then uniformly distribute the KVPs among these partitions.
- Insert, update or remove one KVP at a time.
- Conditionally insert, update or remove one KVP at a time.
   - The Condition can be based on Versions. Each Key will have a version that is changed every time its associated value is changed. 
   - The Condition can be obtained either as a result of an insert/update operation or when a Key is retrieved.
- Retrieve one or more KVPs at a time.
    - The lookup will be by Key.

Out of scope:
- Auto-scaling.
    - For this PDP, we do not aim to implement any sort of scale-up/scale-down of KVTs.
    - Support for scaling may be implemented in the future and may include input such as update frequency or partition load (number of KVPs per partition).

# Design
# Server-side Changes
# Client API 