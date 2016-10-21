# Motivation 
A set of Consumers can be grouped together in order that the set of Events in a Stream can be consumed in parallel.  The grouping of Consumers is called a ConsumerGroup.  Pravega guarantees that each Event in the Stream is consumed by exactly one Consumer in the ConsumerGroup. 

Each Consumer in a ConsumerGroup is assigned zero or more Segments.
The Consumer assigned to a Segment is the only Consumer within the ConsumerGroup that consumes Events from that Segment.  This is the fundamental mechanism by which Pravega makes ordering guarantees of Event delivery to a Consumer – a Consumer will receive Events in the order they were published into a Segment.
There are several challenges associated with this mechanism:
-	How to maintain the mapping of which Consumer within a ConsumerGroup is assigned which Segment
-	How to manage the above mapping when Segments split and merge
-	How to manage the above mapping when Consumers are added to the ConsumerGroup 
-	How to manage the above mapping when Consumers leave the ConsumerGroup either by an explicit operation or the Consumer becoming unavailable due to network outage or the Consumer process failing

To solve these problems we introduce the notion of a "Consistent shared state".

# Tracking state

A StateTracker provides a means for data to be written and read by multiple processes, while consistency is guaranteed using optimistic checks. A rough version of this API is [checked in here.](https://github.com/emccode/pravega/blob/feature-stateTracker/clients/streaming/src/main/java/com/emc/pravega/state/StateSyncronizer.java)

# How can this can be used to solve the problem
Every time the consumers in a consumer group change, a consistent shared state can be updated. Similarly each time one of the consumers is going to start consuming from a new segment, it can update the shared state. 
This allows all consumers to know about all the other consumers in their consumer group and which segments they own.

Given this information:
* A new consumer can infer which segments are available for consumption. 
* Dealing with a segment being merged becomes easy, because the last host to reach the end of its pre-merge segment knows it can freely take ownership of the new segment.
* Consumers can see their relative load and how they are progressing relative to the other consumers in their group and can decide to transfer segments if things are out of balance.

The external APIs that an end user would see would be very simple:

     ConsumerGroup createConsumerGroupOnStream(Stream stream, String groupName);
     Consumer joinConsumerGroup(ConsumerGroup group, String consumerId);
     void consumerOffline(ConsumerGroup group, String consumerId, Position finalPosition);

Where createConsumerGroup creates a shared state for the consumers to listen on. When consumers join the group they use the state to determine which segments to consume from. Then can then shut down by calling consumerOffline which updates the state so that other consumers can take over their segments.
## Examples
### New consumer
1. When a consumer joins a group its online status is added to the shared state
1. Other consumers are listening for updates to the shared state.
1. When a consumer with more than average number of segments sees the new consumer, it may give up a segment by writing its position for that segment to the shared state.
1. The new consumer can take over a shard by recording that it is doing so in the shared state
1. The new consumer can start consuming from the position it read from the shared state for the shard it picked up.
There are no races between multiple consumers coming online concurrently because only one of them can successfully claim ownership of a released position.

### Segments merging
1. When a consumer comes to the end of its segment it records this information in the shared state.
1. When all of the segments that are getting merged together are completed a consumer may claim ownership of the following segment.
There is no ambiguity as to who the owner is, because it is stored in the shared state. There is no risk of a segment being forgotten because any host can see which segments are available by looking at the shared state and claim them.

# Membership tracker
We still need some sort of liveness tracker to tell if consumers are alive. But the problem is greatly simplified.
All we need is a component to test for liveness and call <code>consumerOffline()</code> when it detects a failure.

The membership tracker does not need to produce a consistent view of the cluster, it just needs to be able to declare hosts dead with a very low probability of doing so erroneously. 

# How this could be implemented
For this to work we need two new features from the Pravega Segment Store Service, but there are no changes to the controller.
## Conditional append
We would need to add an optional argument to the append method, which specifies what offset the append is expected to be at. If the append will not go in, nothing should be done and a failure should be returned to the client. This should be easy to implement given our current architecture.

## Truncate segment
We would need to add an operation to delete all data on a given segment before a given offset. (This operation can be logical and need not affect the existing offsets)
This would mean that we would simply keep track of an additional long on a per-segment basis. Any reads for offsets lower than this value should be failed. Additionally any data stored below this offset can be removed.

Given our current architecture, the removal of the data would be lazy. If the data is in tier-1 we would just note this and when it comes time to migrate to tier-2 we could simply skip it. If the data is already in tier-2 we have to wait until the delete level is beyond the size of the oldest file. Once this is the case the whole file can be deleted. 

# Use as a Public API
The SharedState API solves a very general problem, and is extremely complimentary to our existing Stream API.
Just as we have to coordinate amongst consumer processes to ensure consistency, it is quite likely that applications using the consumer API will similarly need to coordinate. This provides a simple and easy way to do so without requiring another component/dependency.