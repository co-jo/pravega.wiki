Table of Contents:
- Motivation
- Requirements
- Design
- Assumptions
- Limitations
- Discarded Approaches
- References

## Motivation

## Requirements

## Design

## Assumptions
- The internal Segment for an `EventProcessor` durably stores the data in the order in which it is appended.
- If there is a critical problem related to an `EventProcessor`'s Segment (e.g., `DataCorruptionException`), the Segment Container will shut down.

## Limitations
- While exceptions in the execution of an `EventProcessor` handler are expected, if we realize of a bug in a handler, there is no other option that fixing the bug via code change (i.e., requires re-deployment).
- The framework needs to encode the length of individual events as a header for each `add()` operation, as otherwise we just read a continuous range of bytes from a Segment (i.e., there is no notion of "event"). In the same way, reads in `ContainerEventProcessor` need to parse the length of an event prior to actually reading the event itself.

## Discarded Approaches
- Initially, we discussed the option of re-using the same the "Controller Event Processor" framework to also cope with the requirements described here. However, while  

## References

- Original issue and discussion: [Issue 5909](https://github.com/pravega/pravega/issues/5909).