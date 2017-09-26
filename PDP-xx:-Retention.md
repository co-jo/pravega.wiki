# Proposal for retention in Pravega
**Status**: Under discussion

**Related issues**:

## Motivation
Retention is an integral part of any data system. It is important to enable application to remove their data for at least three reasons:
1. To reclaim storage space
2. To comply with legislation
3. To comply with user requests

We envision in Pravega two broad ways to implement retention:
1. **Manual**: The client API provides a call to truncate the data of a stream at a given point. This point is given by an abstraction that we call a *stream cut*. A stream cut instance is an opaque object that internally contains a mapping of segments to offsets.
2. **Automated**: A stream can be configured to be truncated automatically based on either time or size.

This document proposes a set of changes to the components of Pravega to implement retention, both manual and automated.

## Client API changes

## Controller changes

## Segment store changes

## Discarded approaches




