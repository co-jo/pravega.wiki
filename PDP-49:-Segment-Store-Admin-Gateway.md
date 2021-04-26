**Status: UNDER REVIEW**. Discussion and comments in [Issue 5915](https://github.com/pravega/pravega/issues/5915).

Table of Contents:
- Motivation
- Requirements
- Design
- Assumptions
- Limitations
- Server-Side Changes

# Motivation
As the use of Pravega becomes more widespread, the system is tested in more heterogenous scenarios and workloads. As a natural consequence, we have found bugs in the system that that have been proven to be hard to recover, as they could have impacted the internal metadata of Pravega. One of the main roadblocks we have found to recover from these failure is the lack of a low-level interface that enabled developers to understand and repair the current state of the system's metadata. 

To solve this problem, we propose the Segment Store Admin Gateway. In a nutshell, the Segment Store Admin Gateway it is an alternative service in Segment Store instances that allows developers/administrators performing low level requests on any Segment (including internal Segments) via the Pravega Admin CLI. Note that this is not a static set of repair/debug utilities; instead, the Segment Store Admin Gateway is an extensible end-to-end communication channel that can easily incorporate new debug/repair commands.

This document described the main design decisions and considerations if the Segment Store Admin Gateway.

# Requirements

# Design

# Assumptions

# Limitations

# Server-Side Changes


