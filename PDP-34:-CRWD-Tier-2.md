# Summary
This PDP discusses a change to our Tier 2 implementation that would remove the need for uncommon features and requiring only **C**reate, **D**elete, **W**rite and **R**ead (**CRWD**) to be supported by any Tier 2 Storage that Pravega is bound to. This proposal will also eliminate the need for any sort of Tier 2 fencing mechanisms and instead rely on Tier 1 write fencing (which is already built-in).

# Shortcomings of the current implementation
# New Solution
## Goal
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

