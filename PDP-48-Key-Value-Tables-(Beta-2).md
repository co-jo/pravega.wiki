**Status: PAGE UNDER CONSTRUCTION.**
Discussion and comments in [Issue 5917](https://github.com/pravega/pravega/issues/5917).

Important: This refers to Beta 2 of Key-Value Tables. This builds upon the work that has already been done for Beta 1 ([PDP-39](https://github.com/pravega/pravega/wiki/PDP-39-Key-Value-Tables-(Beta-1))).

Table of Contents:
1. [Motivation](#motivation)  
2. [Requirements](#requirements)  
3. [Design](#design)  
4. [Server-Side Changes](#server-side-changes)  
5. [Client API](#client-api)  

***

# Motivation
The work done in Beta 1 has given us the initial version of Key-Value Tables. Although a good addition to the set of primitives that Pravega exposes, it had a few shortcomings:
- Performance was not up to par in certain cases. This was due to the introduction of "Sorted Table Segments" - a layer on top of existing Hash Table Segments storing the sorted index within those segments themselves; these could easily be thrashed in certain scenarios (where a large number of distinct keys were inserted in arbitrary order).
- The client-side API was forcing users to use a `String` Key Family if they wanted to affinitize keys to partitions (and do multi-key atomic updates or iterators). This was overly restrictive.
- Listing keys/entries within the same Key Family was good, but it was forcing users to put all those keys in the same Key Family (which meant same partition and, implicitly, same segment). This couldn't scale well. A solution for a global iterator was needed.
- No ability to do range/prefix iterators.

# Requirements
1. Stable performance that does not cause the server-side (or client) to crash or become unresponsive, even under heavy loads (for inserts, updates, removals or retrievals). 
2. Either remove or replace Key Family with another concept that is more flexible.
3. Key Ordering (i.e., sorted Key-Value Table) that allows us to do range queries (list keys from _A_ to _B_), or prefix queries (list all keys beginning with prefix _P_).
4. Preserve as much of the public Client API as possible from Beta 1 (i.e., if changes are required, every effort should be made to minimize disruptions).

# Design
In order to satisfy requirement #2, we are suggesting the following change to the Key-Value Table Entry Structure. We will define an Entry to be an **association of a Key to a Value** (with an eTag-like Version). The differences from Beta 1 are:
- A Key no longer has a Key Family.
- A Key is made up of a **Primary Key** and a **Secondary Key**
    - Primary Key is mandatory for all Keys. It is used for hashing the Key to a partition (similarly to how a Key Family used to be). All Keys with the same Primary Key are going to be hashed to the same partition (segment). A Primary Key need not be a String (it can be whatever the user wants it to be).
    - Secondary Key is optional. 
    - Multi-key atomic operations can only be made for Keys with the same Primary Key (those keys will have the same Primary Key, but different Secondary Keys). This is because all these keys are hashed to the same Table Segment, so such operations can be guaranteed to be atomic.

To satisfy requirements #1 and #3, we are suggesting the following changes on the server-side:
- Completely remove the Sorted Table Segment layer sitting on top of select Hash Table Segments. This was introduced with Beta 1 and was only used for KVTs. Since this is the major source of our performance problems, we either have to redesign it or scrap it altogether.
    - Various solutions have been considered for improving it (including some LSM Tree-like structure on top of Segments) but all such solutions would either 1) not solve our performance bottleneck or 2) be prohibitively complex (hard to develop, maintain and debug).
- Create a new type of Table Segment. Call this a Fixed-Key-Length Table Segment. 
    - While similar to Hash Table Segments (existing ones) and providing the same API, Fixed-Key-Length Table Segments have a major difference (which will affect downstream design:
        - All keys must be the same length (declared when the segment is created) and the length should be at most 256 bytes.
    - These segments will store their keys (in their entirety) in the Segment Attribute Index, which is implemented by a sorted data structure (B+Tree index). As such, we will get natural key order for free. The values associated with these Attributes are simply the offsets within the segment where those keys reside.


Fixed-Key-Length Table Segments:



# Server-Side Changes

# Client API