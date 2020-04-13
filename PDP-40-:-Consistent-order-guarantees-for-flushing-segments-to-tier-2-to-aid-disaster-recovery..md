**Status**: Draft

**Related issues**:

# Summary
## Motivation
During disaster recovery it is often required that we recreate consistent system state from the data found in long term storage (tier-2) and write ahead logs (tier-1). 
At the time of disaster, segments are flushed to long term storage at varying offsets and speeds which means there is no consistency guarantees for related segments. This results in huge use case/test case matrix to consider while designing recovery protocols (either manual or automated).

This PDP outlines an approach to ensure **consistent order guarantees** for flushing segments to tier 2 to aid disaster recovery.

The focus of this PDP is consistent order for the segments _within one single container during a single flush cycle._ This PDP does not cover any global (i.e cross container) order.

## Shortcomings of the current implementation
Currently all the segments are flushed to long term storage based on either the size based or the time-based thresholds. In addition, all segments are flushed independently and there are no dependencies between them and hence no order guarantees.   

This causes problem especially for Disaster Recovery, because there are number of scenarios where the write ahead log may be lost (either fully or partially). In all these scenarios the goal is to create a consistent state of system by using data stored on long term storage and reconciling it with minimal data loss. However, segments on long term storage may not be flushed or flushed at different points in time creating large use case matrix to deal with. 

* There are number of cases where there are auxiliary segments that are associated with main segments and any discrepancy between them needs to be resolved. (Eg. segment and its attributes) 

* Some system segments like metadata are critical.  
  * Any missing data from them means the recovery tool has no data to guide the reconciliation.  
  * If segments are deleted or truncated before metadata is updated and flushed to the tier-2 then tool will find data in metadata about the segments but segments themselves might be missing. 

# Key Design Changes
## Proposal
The solution is to introduce consistent order for the segments within one single container during each flush cycle.  

Enforcing consistent order allows us to make strong assumption about the contents of other segments based on relationships between them.  

Below are proposed rules. 

#### 1. Always flush container metadata segment on every iteration and always flush it last. 
* Irrespective of thresholds container metadata segments are always flushed every flush cycle.  
* Contents of metadata table segments are critical to functioning of container as they are used to access rest of the segments, any missing metadata or inconsistencies with actual data on tier-2 will cause critical failures of the system.  
* The container metadata segments are flushed last so that all changes made to tier-2 during flush cycle are always reflected in segment metadata. When a record is found in metadata then we are guaranteed that reality on tier-2 is consistent with snapshot of data found in metadata segments. 
* In terms of performance, the assumption is that the cost of frequent flushes is amortized by large number of segments and/or big writes with the actual user data. 

#### 2. Always flush all system segments (all segments under _system scope). 
* Irrespective of thresholds container metadata segments are always flushed every flush cycle.  
* Contents of metadata table segments are critical to functioning of container as they are used to access rest of the segments, any missing metadata or inconsistencies with actual data on tier-2 will cause critical failures of the system. 
* There may be additional sequence enforced on system segments. 
* In terms of performance, the assumption is that the cost of frequent flushes is amortized by large number of segments and/or big writes with the actual user data. 

#### 3. For table segments, always flush data segment before index segment. 
* This avoids situation where index points to data that is not yet written to tier-2. 
* This may mean data segment is flushed even if threshold is not met. 

#### 4. For all segments always flush data whenever attribute segment is flushed. 
* This avoids situation where attribute points to data that is not yet written to tier-2. 
* This may mean data is flushed even if threshold is not met. 

#### 5. Delayed delete and truncate. 
* The operations for delete and truncate we split them into two distinct phases executed on two successive flush cycles. This avoids situations where segment is deleted or truncated but updated metadata is not yet flushed to the .
* Mark segment deleted or truncated in metadata in first iteration 
* Actually delete/truncate in second iteration 

## Requirements

## API Changes
## Internal Changes
# Key Concepts

# Key Concerns
## Compatibility and Migration
## Performance

# Design Details
# Appendix
## Discarded Approaches
## Assumptions
## Priorities and Tradeoffs
## Pros and Cons
## References