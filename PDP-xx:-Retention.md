# Proposal for retention in Pravega
**Status**: Under discussion

**Related issues**:

## Motivation
Retention is an integral part of any data system. It is important to enable application to remove their data for at least three reasons:
1. To reclaim storage space
2. To comply with legislation
3. To comply with user requests

We envision in Pravega two broad ways to implement retention:
1. **Manual**: The client API provides a call to truncate the data of a stream at a given point. This point is given by an abstraction that we call a *stream cut*. A stream cut instance is an opaque object that internally contains a mapping of segments to offsets.
2. **Automated**: A stream can be configured to be truncated automatically based on either time or size.

This document proposes a set of changes to the components of Pravega to implement retention, both manual and automated.

## Client API changes
There are two ways to implement retention:
* By manually requesting Pravega to trim a stream using a stream cut.
* By configuring the stream to automatically truncate the stream data according to either size or age.

### Manually trimming a stream
We need to new API calls:
* `CompletableFuture<StreamCut> getStreamCut()`
* `CompletableFuture<Void> trimStream(String stream, StreamCut cut)`

The call to get a stream cut obtains a stream cut object that the application can use to trim it. An application can invoke such method and obtain a cut periodically. Using these cuts, the application can, for example, create a mapping of its own notion of time to cuts, and trim accordingly.

We can have such a call available to both readers and writers, but it belongs naturally on the reader side as cut can represent some point up to which all has been read. A reader group can use a state synchronizer to coordinate the construction of a stream cut that is consistent with the progress of all readers. If we decide to provide such a call on the writer side as well, then we will need to either:
* Coordinate writers and have some notion of writer group
* Have the controller putting such a stream cut object together

The `trimStream` call truncates the stream data using the cut as a reference for the offsets in the stream to cut from. Note that it is responsibility of the application to obtain and store stream cuts.

For the automated implementation of retention, there is an interface currently that enables the configuration of a stream to implement retention by size (total number of bytes) or age (time):

```
io.pravega.client.stream.RetentionPolicy;
```

We do not propose to change that interface here. 

## Controller changes
The controller is the main component implementing the truncation of streams, either manual or automated. There are two mechanisms that the controller needs to implement:
1. Given a stream cut, coordinate the truncation of the stream;
2. For automated retention, the controller is responsible for generating and persisting stream cuts to be used for truncation.

Truncation of a stream given a cut consists of selecting the appropriate segments and either eliminating them completely (completely within the cut) or truncating them in the case they are part of the cut. Once started, the operation needs to complete eventually and calls to truncate must be idempotent.

For age-based truncation, we propose that the controller implements a timer wheel or similar data structure and set a timer for a stream according to the stream configuration. For example, if a stream *s* sets its retention to be 2 days, then every two days, the controller truncates *s* according to the previous cut and generates a new cut using the offsets of the current segments. 

## Segment store changes
The 


## Discarded approaches
TBD