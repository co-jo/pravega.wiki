**Status**: Under discussion

**Related issues**: [Issue 1924](https://github.com/pravega/pravega/issues/1924), [Issue 1917](https://github.com/pravega/pravega/issues/1917)

## Summary
This proposal discusses a solution that would allow customers to access data in Tier2 directly, in large batches, without using the Segment Store's resources. This may be used in a number of scenarios:
- Large amounts of reads are needed for various batch operations for processes that do not care about the latest data, but for which throughput is very important.
    - Reading via the Segment Store's APIs would consume shared resources, such as network bandwidth or threads, which would negatively affect the performance of other operations supported by the Segment Store.
- Active-passive replication: data are ingested in a data center, but replicated (via Tier2) into a different data center, where it needs to be consumed by various processes.

We therefore propose creating a slimmed down version of the Segment Store that processes Tier2 reads only. We'll call this the Read-Only Segment Store (RSS) for the remainder of this document.

## API Changes
- Client
    - New API (TBD) that exposes direct reads from Tier2, without providing ordering between Segments.
    - A way to specify (config object or new API) that we want to connect to a RSS or normal Segment Store.
- Wire Protocol
    - We are planning to use the same transport as before
    - We may need to add another Reply, which indicates that a particular operation is not supported (since the RSS will not support any modify operations (Create/Delete/append/seal/merge/etc).

## Internal Changes
- The RSS is the same as the Segment Store (starts the same way, exposes the same [StreamSegmentStore](https://github.com/pravega/pravega/blob/master/segmentstore/contracts/src/main/java/io/pravega/segmentstore/contracts/StreamSegmentStore.java) interface, but it will only implement `read` and `getStreamSegmentInfo`. All other operations will throw `UnsupportedOperationException`.
- There will be no Segment Containers in this implementation. The RSS is a stateless, leaderless service which is able to process read requests for any Segment.
    - The RSSs can register themselves in a ZK instance (or in some local Controller), and the Client can access that information in order to send the requests in a round-robin fashion to them. For V1, though, we can skip this registration and have the Client take in the address and port of the RSS directly.
    - This can scale horizontally by simply adding more instances of the RSS.
- The `read` and `getStreamSegmentInfo` requests will be sent directly to Tier2 using the configured Tier2 adapter. These requests will need to fetch the contents of the Segment State file in order to determine attributes (for `getStreamSegmentInfo`) or truncation offsets (for both operations).
- There will be no "tail reads" supported here. Requests are either fulfilled using Tier2 data or rejected.

## Compatibility and Migration
N/A

## Discarded Approaches
- Implement Tier2 access directly into Client.
    - Pros: 
        - No need for yet another service that needs to be deployed and managed.
        - No extra hop when reading may produce better performance.
    - Cons: 
        - Upgrade difficulties. If a change to the Tier2 adapter/layout is done Server-side, there may be clients out there that haven't been updated yet (and they may be hard to update due to other factors). 
        - Thickening the client. This will have the client pull in a lot of extra dependencies (such as all supported Tier2 adapters) making it pretty large.

## References
N/A