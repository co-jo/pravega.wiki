# Summary
This PDP discusses a change to our Tier 2 implementation that would remove the need for uncommon features and requiring only **C**reate, **D**elete, **W**rite and **R**ead (**CRWD**) to be supported by any Tier 2 Storage that Pravega is bound to.

Once implemented, this proposal will allow Pravega to be mounted on a wider variety of Tier 2 systems, including, but not limited to: Amazon S3, Google Cloud, Microsoft ADL, etc. It will also eliminate the need for any sort of Tier 2 fencing mechanisms and instead rely on Tier 1 write fencing (which is already built-in).

# Shortcomings of the current implementation
1. **Too many verbs**. The current implementation of Tier requires a lot of verbs, often with complex semantics. These are: Create File, Delete File, Append-with-offset (conditional, atomic append to a file given its length matches a known value), Read, Concat, Seal and Unseal. None of the current Tier 2 bindings in Pravega support all of these, and for some of them we had to do some gymnastics to make it work.
2. **Fencing is required**. The same Tier 2 file may be modified by multiple instances of the same Segment Container (after failovers). This could lead to data being corrupted in case of runaway instances which is why we often need to implement unorthodox mechanism to prevent that. Since some of them require use of some sort of native Tier 2 feature (such as a server-side atomic operation or lock), each adapter would need to implement its own mechanism, if even possible. 
3. **RollingStorage amplifies the problem**. `RollingStorage` was added to support head truncation. It rolls over files when they get too big so that earlier ones may be physically deleted if the Segment is truncated. This required the addition of an additional file (the Header file) which is frequently accessed by all Container Instances every time a rollover, open-write/read, create or delete happens. Furthermore, many of the operations implemented by `RollingStorage` are made up of two or more underlying Tier 2 requests, which cannot be made atomic. This makes `RollingStorage` unnecessarily complex with a lot of code required to make operations resumable upon a retry.

# New Solution
## Goal
A proper solution that would solve both Tier 2 fencing and reduce the number of required operations is based upon immutability of Tier 2 files. Traditionally, an immutable object cannot be changed after creation, but in this case, we can adapt the definition to mean that **an immutable Tier 2 object may only be modified by the Segment Container instance that created it, but by no other instance**. If we follow this principle, we are guaranteed that no two different Segment Container instances would compete for the same Tier 2 object, thus eliminating the need for fencing.

Intuitively, we can make our Segments create new Tier 2 Chunks (Segment Chunk is a continuous subdivision of a Segment as it is stored in Tier 2) every time we want to modify such a Segment in Tier 2 from a new Container Instance. The following sections describe how we can accomplish that.

## Can we patch the existing solution?
As explained above, the goal is to have immutable Tier 2 Chunks. A simple way to achieve this is to have `RollingStorage` create a new chunk (rollover) every time `openWrite` is invoked. However, that will solve only half the problem. In order to map offsets to Chunks, `RollingStorage` needs to store a Header Chunk, where new Data Chunk offsets and names are continuously appended. This is a very small and fragmented file (appends are less than 100 bytes in length), but the problem is that this Header Chunk is shared across multiple instances of the same Segment Container, so we are not really resolving anything.

## New Solution
We can take ideas from the existing implementation and make use of modern features added to Pravega that were not there at the time `RollingStorage` and the current Tier 2 Adapters were created. 

The new solution would go along these lines:
- Tier 2 File Layout is made exclusively of Data Chunks. 
    - For backwards compatibility, these will be named `<segment-name>#offset_<beginning-offset>`
    - A new Data Chunk will be created either when the currently active Data Chunk exceeds a predefined size (Rollover) or when the Segment is opened for writing by a new instance of its owning Segment Container (i.e., `openWrite`). 
- The Header Chunk is no more. Its equivalent will be stored in an internal, pinned, Storage Metadata Table Segment (SMTS)
    - **SMTS**: Keys are Segment Names, Values are serialized Headers
- Creating, Deleting, Opening (Write/Read), Sealing, Truncating and Concatenating will be operations performed exclusively on the SMTS, taking advantage of the Table Segment's conditional update functionality.
    - Since all Table Segment update operations involve Tier 1 writes, these updates are guaranteed to be performed by a single writer and we no longer have to worry about concurrent instances accessing the same data (BookKeeper takes care of that).
    - Since a Segment Container instance can only deal with one Data Chunk (and no other instance may modify that Chunk), the underlying Tier 2 API can be greatly simplified.
- Internal class/contract changes
    - `Storage`: virtually unchanged. This guarantees that upstream code will not require modifications.
    - `SyncStorage`: 
        - Rename to `RawStorage` and make async. Perhaps inherit from `AsyncStorage`
        - API: `createChunk`, `deleteChunk`, `writeToChunk`, `readFromChunk`, `getChunkInfo`.
        - The API implementations should perform no other unrelated work. All "fencing" code is removed.
    - `AsyncStorage`: 
        - This should be converted to an abstract class and have all Tier 2 impls derive from it.
        - No longer needing to ensure that only one segment operation can execute at any given time. Upstream code will handle this and due to reduced complexity, there is no longer a need for it.
    - All Tier 2 Adapters: implement `RawStorage`
    - `RollingStorage`: delete, but keep rollover and truncation logic.
    - `StorageAdapter`: the software layer (replacing `RollingStorage` and implementing `Storage`) that manages Data Chunks and SMTS. See below for details.

# Storage Adapter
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

