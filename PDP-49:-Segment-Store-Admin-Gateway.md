Table of Contents:
- [Motivation](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#motivation)
- [Requirements](https://github.com/pravega/pravega/wiki/PDP-49:-Segment-Store-Admin-Gateway#requirements)
- Design
- Assumptions
- Limitations
- Server-Side Changes

# Motivation
As the use of Pravega becomes more widespread, the system is tested in more heterogenous scenarios and workloads. As a natural consequence, we have found bugs in the system that that have been proven to be hard to recover, as they could have impacted the internal metadata of Pravega. One of the main roadblocks we have found to recover from these failure is the lack of a low-level interface that enabled developers to understand and repair the current state of the system's metadata. 

To solve this problem, we propose the Segment Store Admin Gateway. In a nutshell, the Segment Store Admin Gateway it is an alternative service in Segment Store instances that allows developers/administrators performing low level requests on any Segment (including internal Segments) via the Pravega Admin CLI. Note that this is not a static set of repair/debug utilities; instead, the Segment Store Admin Gateway is an extensible end-to-end communication channel that can easily incorporate new debug/repair commands.

This document described the main design decisions and considerations if the Segment Store Admin Gateway.

# Requirements
1. The Segment Store Admin Gateway should enable us to inspect and repair internal Segments (including Container metadata and storage Segments). This is critical to repair the system in situations in which the metadata of Containers has been impacted.
2. New repair/debug commands should be easy to add, even on demand, as we find problems when Pravega is deployed in the wild.
3. The performance of the system should not be impacted.
4. The Segment Store Admin Gateway can execute destructive operations on data if the developer sends a request to do so. This means that we need to keep this mechanism disabled by default and enable it on demand when needed. Also, we should not expose the Segment Store Admin Gateway externally (e.g., via Pravega Operator published ports).
5. If Pravega is deployed with security enabled, the Segment Store Admin Gateway should also require the proper credentials prior executing admin requests.

# Design


# Assumptions

# Limitations

# Server-Side Changes

# References

- Original issue and discussion: [Issue 5915](https://github.com/pravega/pravega/issues/5915).
