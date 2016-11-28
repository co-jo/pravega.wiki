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
A consistent replicated state object representing the ConsumerGroup metadata will be created in each consumer.  This ConsumerGroup metadata consists of:
* a map of online consumers to the segments they own
* a list of positions in segments that can be taken over.
Every time the Consumers in a ConsumerGroup change, the state can be updated. Similarly each time one of the consumers is going to start consuming from a new segment, it can update the replicated state. 
This allows all consumers to know about all the other Consumers in their ConsumerGroup and which segments they own.

Given this information:
* A new consumer can infer which segments are available for consumption. (By virtue of it being absent from the state)
* Dealing with a segment being merged becomes easy, because the last consumer to reach the end of its pre-merge segment knows it can freely take ownership of the new segment.
* Consumers can see their relative load and how they are progressing relative to the other consumers in their group and can decide to transfer segments if things are out of balance.
* This allows consumers to take action directly to ensure all the events are consumed without the need for some external tracker.

## ConsumerGroup APIs
The external APIs to manage ConsumerGroups could be added to the StreamManager object. They would consist of:

    ConsumerGroup createConsumerGroup(String name, Stream stream, ConsumerGroupConfig config);
    ConsumerGroup getConsumerGroup(String name, Stream stream);
    void deleteConsumerGroup(ConsumerGroup group);

When a ConsumerGroup is created, it creates a [[consistent replicated state|Consistent-replicated-State-design]] shared by the consumers. To join a ConsumerGroup consumers would just specify it in their configuration:

    ConsumerConfig cc = new ConsumerConfig(props);
    ConsumerGroup cg = manager.getConsumerGroup("my_consumer_group", a_stream);
    props.setConsumerGroup(cg);
    props.setConsumerId("my_consumer_id");
    Consumer<T> consumer = a_stream.createConsumer(cc);

When consumers join the group they use the state to determine which segments to consume from. When they shut down they update the state so that other consumers can take over their segments.

# Failure detector
We still need some sort of heartbeating mechanism to tell if Consumers are alive. The problem is greatly simplified because it need not produce a view of the cluster or manage any state. The component would just need to detect failures and invoke the <code>void consumerOffline(String consumerId, Position lastPosition);</code> api on the ConsumerGroup

For consistency, the Failure detector should not declare a host as dead that is still processing events. Doing so could violate exactly once processing guarantees.

# Examples
## New consumer
1. When a consumer joins a group its online status is added to the shared state
1. Other consumers receive updates to the shared state.
1. When a consumer with more than average number of segments sees the new consumer, it may give up a segment by writing its position for that segment to the shared state.
1. The new consumer can take over a segment by recording that it is doing so in the shared state.
1. The new consumer can start consuming from the position it read from the shared state for the segment it picked up.

There are no races between multiple consumers coming online concurrently because only one of them can successfully claim ownership of any given segment.

## Segments merging
1. When a consumer comes to the end of its segment it records this information in the shared state.
1. When all of the segments that are getting merged together are completed a consumer may claim ownership of the following segment.

There is no ambiguity as to who the owner is, because it is stored in the shared state. There is no risk of a segment being forgotten because any consumer can see which segments are available by looking at the shared state and claim them.

## Consumer going offline.
1. When a consumer dies the consumerOffline() method will be invoked either by the consumer itself in a graceful shutdown or via a liveness detector. In either case the consumer's last position is passed in.
1. The last position is written to the state.
1. Other consumers will see this when they update their local state.
1. Any of them can decide to take over one or more of the segments owned by the old consumer from where it left off by recording their intention to do so in the state object.
1. Once the state has been updated the new consumer is considered the owner of the segment and can consume from it at will.

## What happens if a consumer does not keep up to date
A Consumer with out-of-date state can consume from their existing segments without interference. The only disadvantage to this is that they will not shed load to another consumer should one become available. However because they have to write to the shared state to start consuming from any segment they don't already own, they must fetch up-to-date information before moving on to a new segment. 

## Impact of availability and latency
Reading and updating the state object can occur in parallel to consumption so there would likely be no visible latency impact. 
A stream would be unavailable for consumption if Pravega failed in such a way that the segment containing the ConsumerGroup information went down and remained offline for long enough for the consumers to exhaust all the events in their existing segments. Of course if Pravega failed in this way, odds are at least some portion of the stream would also be directly impacted and not be able to consume any events. This sort of failure mode would manifest as latency for the consumer, similar to what would happen if they had reached the tail of the stream. 

This is preferable to using an external system to manage this coordination, as that would require adding new components that can fail in different ways, as opposed to further relying on a small set that we need to make highly available anyway. This is particularly notable in the case of a network partition. If the network is split any consumers that are on the same side of the partition as the Pravega servers can continue working. If we were to utilize an external service, that service could be cut off and consumers might not be able to make progress even if they could talk to Pravega. 
