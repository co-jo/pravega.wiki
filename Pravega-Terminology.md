To standardize of the terminology used to talk about Pravega Streaming with various stakeholders (contributors, engineering, end users, marketing...etc), we arrived at the following decisions.

Emboldened words refer to the team's preferred nomenclature. Struck out words were discarded after deliberation. 

1.  **Pravega**
    1.  This refer to the Streaming Service offering as a whole
2.  **Stream**
    1.  Unit of logical organization of events
3.  **Tier 1**
    1.  Sub-components of Streaming Storage
4.  **Tier 2**
5.  **Pravega Node**
    1.  Application instance or process
6.  **Events**
7.  **Tier 1** 
    1.  (Bookkeeper, DistLog is just an implementation detail.) 
8.  **Consumer/Producer**
9.  **Consumer Group** 
    1.  *Concept, but not in API. Similar to Kafka’s CG*
10. **Streaming Client**
    1.  Generic term for either Producer or Consumer
11. **Stream Controller **
    1.  Control plane
12. **Pravega Streaming Client API**
    1.  Generalization of Producer API/Consumer API
13.  **Segment**
    1.  A Stream contains many of the above
14. **Stream Group**
15. **Transaction**
16. **Seal** 
    1.  Internal, not at API level. Might bleed into logs/debug msgs.
17. **Commit**
18. **Delete** 
    1.  ...a transaction
19. **Tiering Controller** (Writer)
    1.  Internal
