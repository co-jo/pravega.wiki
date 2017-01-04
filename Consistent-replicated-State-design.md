# Synchronizer
A Synchronizer provides a means for data to be written and read by multiple processes, while consistency is guaranteed using optimistic checks. A rough version of this API is [checked in here.](https://github.com/emccode/pravega/blob/master/clients/streaming/src/main/java/com/emc/pravega/state/Synchronizer.java)

This works by having each process keep a copy of the data. All updates are written through the Synchronizer which appends them to a Pravega segment. They can keep up to date of changes to the data by consuming from the segment. To provide consistency a conditional append is used. This ensures that the updates can only proceed if the process performing them has the most recent data. Finally to prevent the segment from growing without bound, we use have a compact operation that re-writes the latest data, and truncates the old data so it can be dropped.

This model works well when most updates are small in comparison to the total data size being stored, as they can be written a small deltas. As with any optimistic concurrency system it would work worst when many processes are all contending to try to update the same information at the same time.

# Example
A concrete example synchroning the contents of a set is [checked in here](https://github.com/emccode/pravega/blob/master/clients/streaming/src/test/java/com/emc/pravega/state/examples/SetSynchronizer.java). We also have an example that is synchronizing [live hosts](https://github.com/emccode/pravega/blob/master/clients/streaming/src/test/java/com/emc/pravega/state/examples/HeartBeatSynchronizer.java).

Imagine you want many processes to share a Map. This can be done by creating by a Synchronizer, which will help coordinate changes to the map. Each client has their own copy of the map in memory and can apply updates to it by passing the map and the update they wish to apply to the Synchronizer. Similarly they can synchronize their map with updates performed by others by passing it to the Synchronizer. 

Every time an update is performed the Synchronizer is recorded to a segment. Updates will fail unless the Map passed into the update method is consistent with all of the updates that have been recorded to the segment. Thus the order of updates is defined by the order in which they are written to the segment. 

# How this could be implemented
For this to work we need two new features from the Pravega Segment Store Service, but there are no changes to the controller.
## Conditional append
We would need to add an optional argument to the append method, which specifies what offset the append is expected to be at. If the append will not go in, nothing should be done and a failure should be returned to the client. This should be easy to implement given our current architecture.

## Truncate segment
We would need to add an operation to delete all data on a given segment before a given offset. (This operation can be logical and need not affect the existing offsets)
This would mean that we would simply keep track of an additional long on a per-segment basis. Any reads for offsets lower than this value should be failed. Additionally any data stored below this offset can be removed.

Given our current architecture, the removal of the data would be lazy. If the data is in tier-1 we would just note this and when it comes time to migrate to tier-2 we could simply skip it. If the data is already in tier-2 we have to wait until the delete level is beyond the size of the oldest file. Once this is the case the whole file can be deleted. 

# Use as a Public API
The Synchronizer API solves a very general problem, and is extremely complimentary to our existing Stream API.
Just as we have to coordinate amongst consumer processes to ensure consistency, it is quite likely that applications using the consumer API will similarly need to coordinate. This provides a simple and easy way to do so without requiring another component/dependency.