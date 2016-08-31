-   Motivation
-   [Advantages](#Brokerlessclientdesign-Advantages)
-   [Disadvantages](#Brokerlessclientdesign-Disadvantages)
    -   [Virtualizing Streams](#Brokerlessclientdesign-VirtualizingStre)
    -   [Ordering](#Brokerlessclientdesign-Ordering)
        -   [Additional Ordering Guarantees](#Brokerlessclientdesign-AdditionalOrderi)
    -   [Compatibility ](#Brokerlessclientdesign-Compatibility)
-   [Components](#Brokerlessclientdesign-Components)
    -   [Stream Controller](#Brokerlessclientdesign-StreamManager)
    -   [Producer](#Brokerlessclientdesign-Producer)
    -   [Consumer](#Brokerlessclientdesign-Consumer)

Motivation
----------

We want to create a client design that supports:
-   Sending events of up to a bounded size
-   Separation of the producer and consumer
-   Ability to scale the producers and consumers independently. There should not be any correlation between the producer and consumer.
    -   Locations that different consumer can divide between them. I.e. have half of their events go to consumer \#1 and the other half go to consumer \#2.
-   High throughput
-   Multiple concurrent producers to the same stream
-   Low producer to consumer latency
-   Low producer send latency
-   Linear scale out in both event rate and number of streams
-   Events are strongly durable
-   Re-reading from the same offset of same stream (or stream segment) will always result in the same events in the same order
-   Support for multiple groups of consumers, where within each group members subdivide the total set the events
-   Events must delivered in order within constraints (specific requirements in the "Ordering" section below)
-   A consumer should be able to configure itself so that it simulates processing each event exactly once, even in the event of failure
-   A producer should be able to configure itself so that it writes every event it needs to produce will be seen exactly once, even if the producer fails

Overview
--------

The document describes how consumers and producers communicate with Pravega. For terminology, please refer to [Pravega Concepts](Pravega-Concepts).

![Client Interaction Diagram](https://github.com/emccode/pravega/blob/master/doc/img/streaming-client-interaction.png)

#### Virtualizing Streams

In order to support multiple consumers consuming from a stream, event is written to multiple underlying segments, each of which is assigned to a consumer. If one consumer group has fewer higher capacity members they assign each consumers more than one segments. The number of segments may change over time, with the goal of having each steam contain fixed capacity of data. This implicitly models the need to scale up and down in the system. Consumers can react to changes in the read rate, scaling up or down as needed. 

#### Ordering

Order is achieved by having the producer decide to which events are published. This is done by creating an identifier called "eventRoutingKey" the system guarantees that any two events with the same eventRoutingKey will be received in the same order they were sent. To do this, eventRoutingKey is hashed, and ranges of the resulting hash are mapped to different segments. When the event rate changes the current set of segments can be replaced by either more or fewer segments. So this means that the same eventRoutingKey will map to different segments depending on when it is published. The transition between which segments an event should go to is atomic. This is done by sealing the original segment. Any further attempts to publish to it will fail, so subsequent events must go to the new segment. Consumers mirror this behavior by first reading all of the event from the original segment before reading the data in the subsequent one.

When consumers back up, they still see the same events in the same order within a segment. Related events are always properly ordered, because later events with the same eventRoutingKey will either end up in the same segment, or in a subsequent one.

##### Additional Ordering Guarantees

To know where to consume from, which segments are part of a stream needs to be stored. This information can be stored into its own segment. An intelligent client can use this info can be used to obtain even stronger ordering guarantees. They can do this by ordering events between two segments using a consistent function. This however requires that if they reach the head of one of their segments they not consume events from another if they can't be sure they won't come after the event they wish to read. To resolve this, and prevent blocking indefinitely, they can either wait for an event to be written naturally, or they can force one to appear by publishing a dummy event themselves.

Components 
-----------

### Stream Controller

The Stream Controller is a service that performs control plane operations to allow a Stream to be made up of multiple segments. This includes:

-   Scaling up and down
    -   Scale up is done by sealing one segments and creating two in its place
    -   Scaling down is the reverse
    -   Policies can be plugged in indicating when to scale up and down.
-   Storing metadata what segments are make up the stream. 

The API exposed to client libraries interacting with the Stream Controller would look like this (may vary slightly during implementation):

~~~~
public interface StreamController {
  Stream createStream(String streamName, StreamConfiguration config, int initialRateEstimate);
  Stream alterStream(String streamName, StreamConfiguration config);
  Stream getStream(String streamName);
  List<Position> getIntitialPositions(StreamSegment segments, int numberOfConsumers);
  List<Position> splitOrMerge(List<Position> consumers, int newNumberOfConsumers);
}
~~~~

The metadata which is maintained by the Stream Controller is written to external storage that offers read after write consistency (i.e. either HDFS or Zookeeper). 
In either case, this removes any state from the service, so all the hosts can be treated as homogeneous. So while there is no leader election, or "ownership" of data, for background processes like checking the rate of streams it would be wasteful to have multiple hosts doing redundant work. (Consistency of having a single background worker does not affect producer's or consumer's consistency) This can be implemented using Curator for maintaining membership, and hashing streams onto hosts to determine which should be doing then periodic checks.

### Producer

Works as follows:
-   Publish() locates the appropriate segment Producer and delegates to it
-   Upon receiving a stream sealed error queries a Stream Controller host to see which segments make up a stream and re-configures itself
-   Batches can be written, but all events in a batch share an eventRoutingKey. This is because these are mapped to an underlying segment which is the unit of atomicity. 

~~~~
public interface Producer<Type> {
  void publish(String routingKey, Type event);
  Transaction<Type> startTransaction(String routingKey);
  void close();
}
public interface Transaction<Type> {
  void add(Type event) throws TxFailedException;
  void commit() throws TxFailedException;
  void drop();
}
~~~~

### Consumer

Works as follows:

-   Wraps multiple segment consumers
-   Events from different segments are delivered in a defined order.
-   Upon reaching the end of a segment queries a Stream Controller host to see which segments make up a stream and re-configures itself
-   When one of the segments merges or splits it issues a callback to the client that can use the above method to reconfigure where it is reading from.
    -   The client can use a Utility function to take the positions (offsets) of N consumers recreates equivalent positions for M consumers.
        List&lt;Position&gt; rebalance(List&lt;Position&gt; consumers, int newNumber);
        -   This function can be used to scale up or down by dividing up segments in a consistent way

~~~~
public interface Consumer<T> { 
  T getNextEvent(long timeout);
  Position getPosition();
  void setPosition(Position p);
  void registerRateChangeListener(RateChangeListener l);
}
~~~~
