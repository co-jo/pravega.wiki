**Status: Draft.**

***

# Motivation
Streams are currently the only primitive that Pravega exposes. The unit of data in a Stream is an Event, which is ingested via a Writer and consumed by means of a Reader. Due to the append-only nature of the data being ingested, Pravega provides excellent write performance. It also provides good read performance when Events are accessed (read) in sequence, however locating a single Event is not so easily done using the current API (we either have to save its Event Position in an external database or scan through the entire Stream until we find it).

We therefore propose the implementation of **Key-Value Tables** (KVT): a new primitive that organizes data as indexed Key-Value Pairs using nothing else but existing features already implemented in Pravega at this time. A KVT is a distributed [Key-Value Store](https://en.wikipedia.org/wiki/Key-value_database) that associates arbitrary Keys to Values and enables common operations on them, such as insertion, retrieval and removal.

# Requirements
# Design
# Server-side Changes
# Client API 