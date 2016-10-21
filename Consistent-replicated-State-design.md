# State Synchronizer

A StateSynchronizer provides a means for data to be written and read by multiple processes, while consistency is guaranteed using optimistic checks. A rough version of this API is [checked in here.](https://github.com/emccode/pravega/blob/feature-stateTracker/clients/streaming/src/main/java/com/emc/pravega/state/StateSyncronizer.java)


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