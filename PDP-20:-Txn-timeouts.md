# Revisiting transaction timeouts

**Status**: Under discussion

**Related issues**:

## Motivation
Transactions enable writers to perform multiple writes to a stream atomically. The current API call to begin a transaction looks like this:

```
Transaction<Type> beginTxn(long transactionTimeout, 
                           long maxExecutionTime,
                           long scaleGracePeriod);
```

The three parameters of the call are configuring different timeouts for a txn:
1. `transactionTimeout` is a lease timeout. If no client pings the controller for this transaction within the specified period, then the txn aborts.
2. `maxExecutionTime` is the maximum amount of time a txn is allowed to remain open, independent of whether a client is pinging the controller for the given txn or not.
3. `scaleGracePeriod` is the maximum amount of time a txn is allowed to block a stream scaling event without aborting. Scaling events currently need to wait until outstanding txns complete before it can proceed. Consequently, choosing a larger value for `scaleGracePeriod` means that stream scaling events can be blocked for a longer time waiting on a txn.   

One problem with setting new txns this way is that it is difficult to choose the values as there are three different timeouts to reason about. The second problem and perhaps a more severe one is the choice of the scale grace period timeout as it has conflicting goals. A longer timeout is appropriate for correctness as the application does not want a txn timing out prematurely. A shorter time out benefits scaling as once we determine that it needs to happen, the application can have access to new segments sooner. 

## Current transaction timeouts

1. Lease timeouts
2. Scale grace period
3. Maximum execution time

### Lease timeouts
We should keep leases, but make the pings internal to the client (making pings internal isn’t high priority).

### Scale grace period
We should consider rolling txns as a way to avoid having outstanding txns blocking a scale event.

### Maximum execution time
We should consider moving any remaining txn to configuration rather than API parameters.

## Open questions

## Discarded approaches