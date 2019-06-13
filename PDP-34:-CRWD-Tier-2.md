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
The Storage Adapter is a software layer implementing the `Storage` contract which organizes the data in Tier 2 and the metadata in the SMTS (Table Segment). It wraps around a `RawStorage` implementation and provides the APIs that the upstream Segment Store code requires of Tier 2 while implementing them with minimal requirements from downstream storage adapters.
## StorageMetadataConnector
This is a component that will interface the `StorageAdapter` with the SMTS. Its API will look along these lines and each call will be persisted using a single update operation on the SMTS.
- create(SegmentName) -> SegmentHandle
- delete(SegmentName)
- openRead(SegmentName) -> SegmentHandle
- openWrite(SegmentName) -> SegmentHandle
- merge(SourceSegmentHandle, TargetSegmentHandle)
- seal(SegmentHandle)
- truncate(SegmentHandle)

## SegmentHandle
The SegmentHandle is keeping an in-memory version of the metadata for the Segment Chunks. This is very similar to the existing `RollingStorage`'s `SegmentHandle` in that it will contain offsets mapped to Data Chunk names which can be used to access written data.

Due to the increased number of rollovers expected, the serialization format would be a compact representation of the history of the segment, made up of an ordered list of:
- A Segment Name and the Offset at which it was merged into this segment.
    - This is used initially to define the name of the segment.
    - This is used for every segment merge to record the source segment's name and the merge offset. This helps us avoid renaming the source segment's file names.
- An offset. This, combined with the previously recorded segment name, can be used to determine the Chunk Name that contains data starting at this offset.
- This will be exemplified in a section below.

## Operations
### Create
1. SMTS.put(Key=SegmentName, Condition=NotExists, Value=Blank Handle with one Data Chunk)
2. Return newly created Handle

### Delete
1. Delete all Data Chunks in Tier 2
2. SMTS.remove(Key=SegmentName, Condition=Exists)

### OpenWrite
1. SMTS.get(Key=SegmentName) -> Serialized Handle with Version. If not exists, throw exception.
2. Add new Data Chunk to Handle
3. SMTS.put(Key=SegmentName, Condition=VersionMatch, Value=Serialized Handle)
4. Return handle

### OpenRead
1. SMTS.get(Key=SegmentName) -> Serialized Handle with Version. If not exists, throw exception.
2. Return handle

### Write
1. If this is the first write to the active DataChunk, invoke `RawStorage.create(DataChunkName)`.
2. If rollover is needed, invoke `openWrite` and update handle.
3. Write at the end of the file (or wherever the offset says we should write)
4. Update in-memory handle with new file size.

### Seal
1. Update in-memory handle with seal and final offset.
2. SMTS.put(Key=SegmentName, Condition=VersionMatch, Value=SerializedHandle)

### Truncate
1. Locate DataChunk(s) to delete
2. Invoke `RawStorage.delete` on the identified chunks.
3. Update in-memory handle to reflect deleted chunks (remove them)
4. SMTS.put(Key=SegmentName, Condition=VersionMatch, Value=SerializedHandle)

### Concat
1. Update Target Handle by adding all the Data Chunk info from the Source handle
    - Add a new entry `Merge Segment: <source-name> at target offset <offset>`
    - Then copy new offsets
2. SMTS.update-batch(Key1=SourceSegment, Condition1=VersionMatch, Action1=Delete;Key2=TargetSegment, Condition2=VersionMatch,Action2=Update with Serialized Handle)
    - This operation is not yet implemented in `TableStore` but its is straightforward to do so.

### Read
1. Locate DataChunk(s) to read from using **only** information from the handle.
    - It is possible (due to runaway container instances) that an older instance kept writing to its own Data Chunk after a new one was created by a newer instance. In this case, the extra data from the older Chunk is ignored and read from the new chunk - it should be identical anyway.
2. Invoke `RawStorage.read` repeatedly from the Data Chunks that were identified.
    - A handle refresh may be required if it gets out of date (the same Container instance may have a Write handle (StorageWriter) and one or more read handles (Read Index)).
4. Return data.

### GetInfo
1. SMTS.get(SegmentName) - if not exists, throw
2. `RawStorage.getInfo(LastDataChunk)`
3. Return LastDataChunk.Offset + the result from 2. above.

# Upgrade Path
We wish to be backwards compatible with `RollingStorage` based Tier 2 layouts. This is the reason why it is important to stick with the Data Chunk naming conventions outlined above - they are the same as `RollingStorage`.

Some APIs detailed above will need to be changed in the following way:
- Create, Delete, OpenWrite, OpenRead and GetInfo
    - If no entry exists in SMTS, then attempt to locate the Header Chunk in Tier 2.
    - If Header Chunk exists in Tier 2, import it into SMTS. Do not remove it from Tier 2.
    - If Header Chunk does not exist in Tier 2, throw SegmentNotExistsException
- Every time we update the Handle into SMTS, we may decide to write it to Tier 2 as a whole file.
    - This will help rolling upgrades (old code should still work)
    - This should aid in disaster recovery (if we lose Tier 1 completely, but still have Tier 2). If we do not have the Header files stored in Tier 2 we may not be able to recover anything from there.

# Pros and Cons
The upside:
- No longer using Tier 2 for Fencing. All such operations are done by relying in Tier 1 writes (which have fencing built-in).
- No longer worrying about zombie cases (runaway segment Container instances) as Container instances will not be competing for the same Chunks anymore.
- Support for wider variety of Tier 2 implementations
- Less metadata in Tier 2 (no more Header files)

The downside:
- Expecting a larger number of Tier 2 Chunks (Files, Objects, etc.)
- Require access to Tier 1 (Metadata Table) so we can determine the Tier 2 layout of a Segment.
    - This can be mitigated by periodically snapshoting the SMTS contents as a Header file (see Backwards Compatibility)