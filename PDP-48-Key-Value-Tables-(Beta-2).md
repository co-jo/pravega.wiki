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

# Server-Side Changes

# Client API