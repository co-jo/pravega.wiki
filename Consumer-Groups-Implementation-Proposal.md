# Motivation 
A set of Consumers can be grouped together in order that the set of Events in a Stream can be consumed in parallel.  The grouping of Consumers is called a ConsumerGroup.  Pravega guarantees that each Event in the Stream is consumed by exactly one Consumer in the ConsumerGroup. 

Each Consumer in a ConsumerGroup is assigned zero or more Segments.
The Consumer assigned to a Segment is the only Consumer within the ConsumerGroup that consumes Events from that Segment.  This is the fundamental mechanism by which Pravega makes ordering guarantees of Event delivery to a Consumer – a Consumer will receive Events in the order they were published into a Segment.
There are several challenges associated with this mechanism:
-	How to maintain the mapping of which Consumer within a ConsumerGroup is assigned which Segment
-	How to manage the above mapping when Segments split and merge
-	How to manage the above mapping when Consumers are added to the ConsumerGroup 
-	How to manage the above mapping when Consumers leave the ConsumerGroup either by an explicit operation or the Consumer becoming unavailable due to network outage or the Consumer process failing

To solve these problems we can use [[Consistent replicated state|Consistent-replicated-State-design]] to enable consumers to coordinate among themselves.

# How Consistent replicated state can be used to solve the problem
Every time the consumers in a consumer group change, a consistent replicated state can be updated. Similarly each time one of the consumers is going to start consuming from a new segment, it can update the replicated state. 
This allows all consumers to know about all the other consumers in their consumer group and which segments they own.

Given this information:
* A new consumer can infer which segments are available for consumption. 
* Dealing with a segment being merged becomes easy, because the last host to reach the end of its pre-merge segment knows it can freely take ownership of the new segment.
* Consumers can see their relative load and how they are progressing relative to the other consumers in their group and can decide to transfer segments if things are out of balance.

The external APIs that an end user would see would be very simple:

    ConsumerGroup createConsumerGroup(String name, Stream stream, ConsumerGroupConfig config);
    ConsumerGroup getConsumerGroup(String name, Stream stream);
    void deleteConsumerGroup(ConsumerGroup group);

Where createConsumerGroup creates a [[consistent replicated state|Consistent-replicated-State-design]] shared by the consumers. To join a consumer group consumers would just specify it in their configuration:

   ConsumerConfig cc = new ConsumerConfig(props);
   props.add(“CG”, “foobarCGNAme”);
   Consumer<T> consumer = a_stream.createConsumer(cc);

When consumers join the group they use the state to determine which segments to consume from. When they shut down they update the state so that other consumers can take over their segments.

# Membership tracker
We still need some sort of liveness tracker to tell if consumers are alive. But the problem is greatly simplified.
All we need is a component to test for liveness and call an api when it detects a failure:

    void consumerOffline(Position lastPosition);

The membership tracker does not need to produce a consistent view of the cluster, it just needs to be able to declare hosts dead with a very low probability of doing so erroneously. 

# Examples
## New consumer
1. When a consumer joins a group its online status is added to the shared state
1. Other consumers are listening for updates to the shared state.
1. When a consumer with more than average number of segments sees the new consumer, it may give up a segment by writing its position for that segment to the shared state.
1. The new consumer can take over a shard by recording that it is doing so in the shared state
1. The new consumer can start consuming from the position it read from the shared state for the shard it picked up.
There are no races between multiple consumers coming online concurrently because only one of them can successfully claim ownership of a released position.

## Segments merging
1. When a consumer comes to the end of its segment it records this information in the shared state.
1. When all of the segments that are getting merged together are completed a consumer may claim ownership of the following segment.
There is no ambiguity as to who the owner is, because it is stored in the shared state. There is no risk of a segment being forgotten because any host can see which segments are available by looking at the shared state and claim them.

## What happens if a consumer does not keep up to date
A Consumer with out of date state can consume from their existing shards without interference. The only disadvantage to they would be that they will not shed load to another consumer should one become available. However because they have to write to the state to start consuming from any segment they don't already own, they must fetch up-to-date information before moving on to a new segment. 

## Impact of availability and latency
Reading and updating the state object can occur in parallel to consumption so there would likely be no visible latency impact. 
A stream would be unavailable for consumption if the Pravega failed in such a way that the segment containing the consumer group information went down and remained offline for long enough for the consumers to exhaust all the events in their existing shards. Of course if Pravega failed in this way, odds are at least some portion of the stream would also be directly impacted and not be able to consume any events. This sort of failure mode would manifest as latency for the consumer, similar to what would happen if they had reached the tail of the stream. 

This is preferable to using an external system to manage this coordination, as that would require adding new components that can fail in different ways, as opposed to further relying on a small set that we need to make highly available anyway. This is particularly notable in the case of a network partition. If the network is split any consumers that are on the same side of the partition as the pravega servers can continue working. If we were to utilize an external service, that service could be cut off and consumers might not be able to make progress even if they could talk to Pravega. 
