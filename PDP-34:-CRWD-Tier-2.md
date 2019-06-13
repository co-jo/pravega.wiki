# Summary
This PDP discusses a change to our Tier 2 implementation that would remove the need for uncommon features and requiring only **C**reate, **D**elete, **W**rite and **R**ead (**CRWD**) to be supported by any Tier 2 Storage that Pravega is bound to.

Once implemented, this proposal will allow Pravega to be mounted on a wider variety of Tier 2 systems, including, but not limited to: Amazon S3, Google Cloud, Microsoft ADL, etc. It will also eliminate the need for any sort of Tier 2 fencing mechanisms and instead rely on Tier 1 write fencing (which is already built-in).

# Shortcomings of the current implementation
1. **Too many verbs**. The current implementation of Tier requires a lot of verbs, often with complex semantics. These are: Create File, Delete File, Append-with-offset (conditional, atomic append to a file given its length matches a known value), Read, Concat, Seal and Unseal. None of the current Tier 2 bindings in Pravega support all of these, and for some of them we had to do some gymnastics to make it work.
2. **Fencing is required**. The same Tier 2 file may be modified by multiple instances of the same Segment Container (after failovers). This could lead to data being corrupted in case of runaway instances which is why we often need to implement unorthodox mechanism to prevent that. Since some of them require use of some sort of native Tier 2 feature (such as a server-side atomic operation or lock), each adapter would need to implement its own mechanism, if even possible. 
3. **RollingStorage amplifies the problem**. RollingStorage was added to support head truncation. It rolls over files when they get too big so that earlier ones may be physically deleted if the Segment is truncated. This required the addition of an additional file (the Header file) which is frequently accessed by all Container Instances every time a rollover, open-write/read, create or delete happens. Furthermore, many of the operations implemented by RollingStorage are made up of two or more underlying Tier 2 requests, which cannot be made atomic. This makes RollingStorage unnecessarily complex with a lot of code required to make operations resumable upon a retry.

# New Solution
## Goal
A proper solution that would solve both Tier 2 fencing and reduce the number of required operations is based upon immutability of Tier 2 files. Traditionally, an immutable object cannot be changed after creation, but in this case, we can adapt the definition to mean that **an immutable Tier 2 object may only be modified by the Segment Container instance that created it, but by no other instance**. If we follow this principle, we are guaranteed that no two different Segment Container instances would compete for the same Tier 2 object, thus eliminating the need for fencing.

Intuitively, we can make our Segments create new Tier 2 Chunks (Segment Chunk is a continuous subdivision of a Segment as it is stored in Tier 2) every time we want to modify such a Segment in Tier 2 from a new Container Instance. The following sections describe how we can accomplish that.

## Can we patch the existing solution?

## Outline
# Storage Adapter Overview
## StorageMetadataConnector
## SegmentHandle
## Operations
### Create
### Delete
### OpenWrite
### OpenRead
### Write
### Seal
### Truncate
### Concat
### Read
### GetInfo
# Upgrade Path
# Pros and Cons

