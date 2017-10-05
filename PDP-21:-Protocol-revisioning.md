#  Protocol revisioning

**Status**: Under discussion

**Related issues**:

## Motivation
To be able to add new features to the server in the future we will need to make changes to the protocol for communicating with it. There are different types of changes with different levels of impact.
1. Supplemental information - Additional information is provided on an existing request or reply. This may or may not be used by the recipient, and does not affect the correctness of the application. For instance ids used to trace requests, or metrics could fall into this catagory.
1. New API - A new API on the server side requires new request and reply messages. A server that supports the new API is fully compatible with a client that does not, because the client will never make the call. Similarly a new client could interact with an old server, but would be unable to take advantage of the new API.
1. API change with backward compatible logic - An API on the server is modified, but the old code path is maintained so that older clients can continue to expect the same behavior. (This is very similar to adding an new API but differs in that much of the code for the new API comes from a previous API)
1. New reply type - Support for a new type of reply can work in the opposite way, where the client is first changed to support the new type of reply remaining compatible with the older servers which do not send it, then later the servers can be updated to actually send the new reply.
1. Totally incompatible change - A change that is a complete revision, the older server cannot work with the new client and vice versa. 

We need a mechanism for handling each of these types of changes.

## Open questions

## Discarded approaches