# Introduction
Pravega Streams currently provide support for time and space-based retention policies. 
Here, we do not track if the messages being truncated have been consumed by Readers (Subscribers) or not. 
A Consumption based retention mechanism for a Pravega Stream would enable truncating data in a stream that has been read/processed by all consuming Reader Groups.

Enabling consumption-based retention on Pravega Streams ensures: 
 The stream carries only unconsumed data and is space efficient.
 Messages are not deleted before they are consumed by all Subscribers. 

# Terminology
| Term | Description
| Reader Group (RG)| A Pravega Reader Group that reads from one or more Pravega Streams. A Reader Group can have multiple Readers each reading from 1 or more Segments in the Stream.
