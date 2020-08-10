**Status: DRAFT/UNDER CONSTRUCTION.**
Discussion and comments in [Issue 5056](https://github.com/pravega/pravega/issues/5056).

Table of Contents:
1. [Motivation](#motivation)  
2. [Requirements](#requirements)  
3. [Design](#design)  
4. [Client API](#client-api)  
5. [Segment Store Changes](#server-side-changes)  
6. [Client and Wire Protocol Changes](#client-and-wire-protocol-changes)


***

# Motivation
The current maximum Stream Event size is 8MB. This is adequate for the vast majority of Streaming use cases that Pravega can encounter, however there are a few that require more. Video streaming devices, for example, may require more than 8MB per *atomic* write (the reasons are many: an uncompressed 4K frame has just under 8.3M pixels, each of which taking more than 4 bytes each; a video compressor may end up writing multiple frames at once, with the total write size easily exceeding 100MB). There are other use cases out there, but this one is most relatable to the world of Event Streaming.

# Requirements
After PDP 43 is implemented, Pravega should:
1. Accept Events larger than 8MB. Maximum should be hardcoded to 1024GB.
2. Large Events should match the ingress/egress performance of writing/reading the same amount of data using the classic (8MB max) API. 
    - Example. Appending a 1GB Event should have comparable throughput to appending 128 8MB Events in short sequence from the same Client Application/Writer. Similarly on the read side.
3. There should not be any added memory pressure on the client. The Pravega Client should not buffer the whole event in the host application memory nor force the calling code to do so.
    - This is currently not possible with the current Client API so it is acceptable to provide a slightly modified API to support large events. Current API must be backwards compatible with no breaking contract changes.

Out of scope:
- Large appends will not be supported cross-scaling boundaries. If an Append is initiated on Segment A, and Segment A is then sealed (as a result of a split/merge), then the Append should be aborted and retried by the calling code (the user).
    - Cross-scaling support may be added in a future Pravega release.

# Design
## Using existing Stream Transactions
This approach would work in the following way:
1. When a Large Event is about to be appended, a Transaction is opened (using the Controller).
2. We split the Event in smaller chunks (8MB max each) and append them to the Transaction using the same Routing Key as the Large Append.
3. When we finished, we commit the Transactions.

Pros:
- Uses existing infrastructure.
- Low cost of development.
- Is not affected by scaling events.
- Transactions are atomic and their contents (per Routing Key) are added as a contiguous block to the target Segment (so the Large Event could be reconstructed).

Cons: 
- Each individual append is an Event in itself, with Envelope Header included. Readers will need special handling to differentiate this from regular Events and compose the Large Event.
- The application code itself would be responsible with breaking up the Large Event into smaller chunks and then recomposing it.
- Stream Transactions incur noticeable costs in terms of resources and latency (due to their distributed nature). They are not appropriate for the high frequency required for Large Events and would significantly drag down system performance if used.

## Using Micro Transactions 

# Client API

# Segment Store Changes

# Client and Wire Protocol Changes
