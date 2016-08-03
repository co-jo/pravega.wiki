To standardize of the terminology used to talk about Pravega Streaming with various stakeholders (contributors, engineering, end users, marketing...etc), we arrived at the following decisions.

Emboldened words refer to the team's preferred nomenclature. Struck out words were discarded after deliberation. 

1.  ~~Streaming Service~~/~~Streaming Storage, Velox~~, ~~Messaging~~, **Pravega**
    1.  This refer to the Streaming Service offering as a whole
2.  ~~Topic ~~**Stream**
    1.  Unit of logical organization of events
3.  **Tier 1** ~~Low Latency Storage~~
    1.  Sub-components of Streaming Storage
4.  **Tier 2**, ~~Long Term Storage~~
5.  ~~Streaming Node~~/ **Pravega Node**/~~Broker~~
    1.  Application instance or process
6.  ~~Message~~/**Events**/~~Entries~~
7.  **Tier 1** 
    1.  (Bookkeeper, DistLog is just an implementation detail.) 
8.  **Consumer/Producer**
9.  **Consumer Group** 
    1.  *Concept, but not in API. Similar to Kafka’s CG*
10. **Pravega Client**, ~~Streaming Client ~~
    1.  Generic term for either Producer or Consumer
11. ~~Stream Manager~~/**Stream Controller **
    1.  Control plane
12. **Pravega API,** ~~Streaming API~~
    1.  Generalization of Producer API/Consumer API
13.  ~~Stream~~ **Segment**/~~Log/Segment/Shard/Partition~~
    1.  A Stream contains many of the above
14. *~~Log Segment (aka Ledger). ~~*
    1.  This is not expected to be user/client facing. Decided to not choose a specific name for this concept.
15. ~~Topic Group/~~**Stream Group**/~~Stream Collection/Named Configurations~~
16. ~~Batch~~/**Transaction**
17. **Seal**/~~Close~~ 
    1.  Internal, not at API level. Might bleed into logs/debug msgs.
18. ~~Merge~~/**Commit**/~~Submit~~
19. ~~Drop~~/**Delete** 
    1.  ...a transaction
20. ~~Log Synchronizer,~~  **~~Event Tiering Controller~~, Tiering Controller**
    1.  Internal
