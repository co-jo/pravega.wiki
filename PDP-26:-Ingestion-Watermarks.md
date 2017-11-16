# Introduction
This proposal introduces watermarks to Pravega in the _ingestion time_ domain.  A watermark is a coarse-grained indication of when event data was written to the stream, made available to readers to perform time-aware processing.  A key goal is to support event time processing in Apache Flink, which works best with connector-provided watermarks.

Event time processing is considered an important/strategic feature to support.  Existing solutions that defer watermark handling to the Flink application ([ref](https://ci.apache.org/projects/flink/flink-docs-release-1.3/dev/event_timestamps_watermarks.html#timestamp-assigners--watermark-generators)) are inadequate, because:
1. the reader group may process stream events out of order (with respect to the ingestion time of the event), complicating the watermark assigner.
2. watermark assigners do not have access to the Flink state backend, further limiting complexity.
3. the reader group may rebalance segment assignment, leading to major jumps (forward or backwards) in time;  Flink requires that the watermark be strictly ascending for a given subtask.

Watermarks effectively encapsulate system internals, e.g. regarding the processing order of the segments that constitute a stream.  Though Pravega guarantees the ordering of events for a given routing key, a total temporal ordering is not guaranteed.   Events with older timestamps may arrive after those with newer timestamps, especially in historical stream processing scenarios.  Thus an event time clock may not be based solely on event timestamps; the clock is best regulated with a watermark.

For more information on the concept of event time, see [Streaming 101 by Tyler Akidau](https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101) and the [Flink documentation](https://ci.apache.org/projects/flink/flink-docs-release-1.3/dev/event_time.html).

**Status:** Under discussion

# Table of Contents
- [Introduction](#introduction)
- [Concepts](#concepts)
  - [Ingestion Time](#ingestion-time)
    - [Temporal Operations](#temporal-operations)
    - [Watermarking](#watermarking)
    - [Watermark Coordination](#watermark-coordination)
    - [Stream Idleness](#stream-idleness)
  - [Event Time](#event-time)
    - [Relating Event Time to Ingestion Time](#relating-event-time-to-ingestion-time)
- [Proposed Changes](#proposed-changes)
  - [Protocol](#protocol)
    - [SegmentRead](#segmentread)
    - [StreamSegmentInfo](#streamsegmentinfo)
  - [Client](#client)
    - [EventRead Interface](#eventread-interface)
    - [Time Domain Configuration](#time-domain-configuration)
    - [SegmentInputStream](#segmentinputstream)
    - [Segment Metadata Client](#segment-metadata-client)
    - [Reader Group State](#reader-group-state)
    - [Reader Group Manager](#reader-group-manager)
    - [EventReaderImpl](#eventreaderimpl)
    - [Mock Segment Streams](#mock-segment-streams)
  - [Contracts](#contracts)
    - [Segment Metadata Attributes](#segment-metadata-attributes)
    - [ReadResultEntry](#readresultentry)
    - [ReadResultEntryContents](#readresultentrycontents)
  - [Segment Store](#segment-store)
    - [Ingestion Time Clock](#ingestion-time-clock)
    - [Operation Processor](#operation-processor)
      - [Appends](#appends)
      - [Transaction Merges](#transaction-merges)
      - [Attribute Updates](#attribute-updates)
    - [Segment Container](#segment-container)
    - [Watermark Advancer](#watermark-advancer)
      - [Configuration: Max Watermark Lag](#configuration-max-watermark-lag)
      - [Configuration: Polling Period](#configuration-polling-period)
      - [Identifying Candidates](#identifying-candidates)
      - [Updating `LAST_WRITE_TIME`](#updating-last_write_time)
      - [Eviction of Inactive Segments](#eviction-of-inactive-segments)
    - [Read Index](#read-index)
      - [Watermark Index](#watermark-index)
      - [Appends](#appends)
      - [Transaction Merges](#transaction-merges)
      - [Attribute Updates](#attribute-updates)
      - [Future Reads](#future-reads)
      - [Redirected Reads](#redirected-reads)
    - [Request Processor](#request-processor)
      - [readSegment](#readsegment)
      - [getStreamSegmentInfo](#getstreamsegmentinfo)
      - [createTransaction](#createtransaction)
  - [Flink Streaming Data Source](#flink-streaming-data-source)
    - [Maximum Event Time Lag](#maximum-event-time-lag)
    - [Timestamp Assigner](#timestamp-assigner)
- [Prototype](#prototype)
  - [Source Code](#source-code)
  - [Incomplete Features and Potential Improvements](#incomplete-features-and-potential-improvements)
    - [Segment Eviction](#segment-eviction)
    - [Reader Checkpoint State (External)](#reader-checkpoint-state-external)
    - [Sealed Segments](#sealed-segments)
  - [Prototype Output](#prototype-output)

# Concepts
## Ingestion Time

### Temporal Operations
Certain operations on a segment (e.g. creates, appends, merges) constitute _temporal operations_ whose time of occurrence is significant.  The timestamp of the temporal operation is drawn from the so-called _ingestion time domain_, defined as the real-world time on the segment server at the time of occurrence.

### Watermarking
The significance of the time of occurrence of a temporal operation is that it serves as a marker for the progression of time as a stream is written.  A reader may then use such time information to advance a _watermark_.  Since streams are an append-only structure, a watermark with timestamp `X` indicates that no event shall follow with an ingestion time _before or at_ time `X`.  Watermarks are useful for stream processing applications where the temporal order of events is significant.

The phrase "(exclusive) minimum ingestion time" is sometimes used to describe the watermark.  Implementation-wise, this implies that recorded timestamps should have `1L` subtracted to formulate a watermark (e.g. to accommodate numerous operations occurring within one millisecond). 

### Watermark Coordination
A reader group coordinates its reads to process each stream event exactly once and to formulate a group-level watermark.   The group-level watermark indicates the exclusive minimum ingestion time of any subsequent event across the entire group.  Processors should use the group-level watermark, rather than the segment-level watermark, to advance the event time clock.  This approach ensures that segment assignment may change dynamically without causing the watermark to jump back on any reader instance (a situation that Flink does not support).

### Stream Idleness
It is important to advance the watermark even when no writes occur on a given segment, i.e. in tail reads.  Otherwise, events may remain buffered indefinitely within the processor as it awaits the further passage of time.

## Event Time
The concept of _event time_ refers to the time when a given event _occurred_ rather than when the event was committed to a Pravega stream.  Stream processing frameworks now provide a sophisticated programming model based on the event time domain.  For example, time-based aggregations may be produced based on the advancement of the event time clock (as opposed to the _processing time clock_ or wall-clock on the processor).   This capability is seen as the foundation for a unified programming model for historical and real-time stream processing with correct (rather than speculative) results.

The event time of a given event is typically stored as a component of the event data and is opaque to Pravega.

### Relating Event Time to Ingestion Time
In concept the ingestion time of an event is wholly unrelated to its event time since event data is opaque.   In practical applications they're likely closely related, the delta for a given event attributable to a combination of buffering and transmission time.   For example, an IOT sensor might produce sensor readings that are sent to Pravega within a few minutes.

In such a scenario, a stream processor may easily drive an event-time clock using the ingestion time watermarks encountered in the course of reading the stream.  A concrete approach is to subtract an application-specific _event-time lag_ from the ingestion timestamp, thus asserting an upper bound on the buffering and transmission time of the event.  For example, a lag time of five minutes would set the event time clock to 11:55 when the ingestion time clock reaches 12:00, thus asserting that all events prior to 11:55 have been read.  Late-record processing logic could compensate for erroneous assertions.

# Proposed Changes
## Overview
The basic idea is to record the time of last occurrence of a segment operation (segment creation, append, merge) as a metadata attribute, to convey that information as a watermark upon segment read, to track it in the reader group state, and to emit a group-wide minimum watermark.

For example: In the below diagram, the stream consists of two segments.   The reader has encountered a watermark of `12:00` on segment 1, and `12:01` on segment 2.   We can therefore be certain that no subsequent event (in any segment) will occur before `12:00`.

```
            ║ create                                                                       
            ║                                                                              
            ║   ║ append                             │ W = 11:55                           
            ║   ║                                    │                                     
            ║   ║   ║  merge                         │        │ W = 12:00                  
            ║   ║   ║                                │        │                            
      ┌─────▼───▼───▼───┐                            │        │            │ W = 12:02     
      │                 │  updateAttribute           ▼┌────┐┌─▼──┐┃┌────┐┌─▼──┐            
      │                 │ (LAST_WRITE_TIME) Segment 1 │ A  ││ B  │┃│ C  ││ D  │            
      │  Operation Log  │  ══════════════►            └────┘└────┘┃└────┘└────┘  ════╗     
      │                 │                             ┌────┐┌────┐┌────┐┃┌────┐      ║     
      │                 │                   Segment 2 │ A  ││ B  ││ C  │┃│ .. │      ║     
      │                 │                             └────┘└────┘└─▲──┘┃└────┘      ║     
      └─────────────────┘                                           │                ║     
                                                                    │ W = 12:01      ║     
                                                                                     ║     
                          ╔════════════════════╗                                   chkpt   
                          ║                    ║          ┌───────────────────┐      ║     
                          ▼            updateGroupState   │   Reader Group    │      ║     
                ┌───────────────────┐          ║          │       State       │      ║     
                │   Event Reader    │          ║          │                   │      ║     
                │ W=12:00           │          ╚══════════│ S1(O=2,W=12:00)   │◄═════╝     
                └───────────────────┘                     │ S2(O=3,W=12:01)   │            
                          ║                               │                   │            
                          ╚══════════read═════════╗       └───────────────────┘            
                                                  ▼                                        
                                                  ┃                                        
┌────────┐┌────┐┌────┐┌────┐┌────┐┌────┐┌────────┐┃┌────┐┌────┐┌────────┐┌────┐            
│W(11:55)││ 1A ││ 2A ││ 1B ││ 2B ││ 2C ││W(12:00)│┃│ 1C ││ 1D ││W(12:01)││ .. │            
└────────┘└────┘└────┘└────┘└────┘└────┘└────────┘┃└────┘└────┘└────────┘└────┘            
                                                  ┃                                        
```

Specific changes are described in the next sections.

## Protocol
### SegmentRead
Enhance the `SegmentRead` response to include a watermark indicating the (exclusive) minimum ingestion time of any subsequent data.  Subsequent means any data at an offset beyond the range covered by the `SegmentRead` or in a successive segment.

Note that `SegmentRead` may be returned with a zero length to communicate a watermark without associated data.  This is useful for watermarking of
tail reads.

### StreamSegmentInfo
Enhance the `StreamSegmentInfo` response to include the segment creation time (in the ingestion time domain).

_Note that `StreamSegmentInfo` contains a `lastModified` field that is unrelated to this proposal.  Consider changing its semantics to be
based on the ingestion clock._

## Client
### EventRead Interface
Return a watermark via new methods on the `EventRead` interface: `isWatermark()` and `getWatermark()`.

Provide a new property `isEvent()` to improve the forwards compatibility of client code.

### Time Domain Configuration
For backwards compatibility reasons, the client should opt-in to watermark reads.  Otherwise a client that isn't
watermark-aware may erroneously treat a watermark as an event (since `isEvent` was not previously available).

Provide a reader configuration option for this purpose, expressing the 'time domain' that the client wishes to operate in.
Expose two domains:
- `ProcessingTime` reflecting current behavior (default value).
- `IngestionTime` reflecting new behavior (watermarks).

### SegmentInputStream
Enhance the `SegmentInputStreamImpl` to expose the current watermark, to be read after a call to `readEventData`.  The semantics are
that the watermark pertains to the most recent event (or `EndOfSegmentException`), and indicates the (exclusive) minimum ingestion time of any
subsequent event.

Note that watermarks obtained via `SegmentRead` responses are understood to indicate the watermark _after_ the read response is fully consumed.
Since the response data is unaligned with respect to event data, the watermark must be internally buffered.

### Segment Metadata Client
Enhance the metadata client to provide the creation time for a given segment.  This information shall be used by the reader group manager
to ascertain the minimum watermark of a segment (see Reader Group Manager section).

### Reader Group State
Track the overall reader group watermark in reader group state:
1. Store the per-segment watermark for all incomplete segments (i.e. all of unassigned, assigned, future).
2. Calculate the global watermark as the minimum of all per-segment watermarks.
3. Initialize watermarks from ReaderGroupStateInit
4. Update the watermarks from CheckpointReader update (w/ updated watermarks for given position data)
5. Update the watermarks from SegmentCompleted update (w/ successive watermarks)

Sort the unassigned readers by watermark (ascending) to prioritize the oldest stream data.

### Reader Group Manager
Use the stream metadata client to ascertain the watermark at a given position.  Use the information to
update the reader group state as mentioned above.

_Use the creation time of the segment as a short-term alternative to obtain a pessimistic watermark.
An improvement would be to use the ReadIndex to obtain a more accurate watermark._

### EventReaderImpl
Track the watermarks obtained from segment input streams and checkpoint the watermarks.

Track the latest watermark and return the watermark at event read time whenever the value is increased due to a group state change.

### Mock Segment Streams
Enhance the mock classes (e.g. `MockSegmentIoStreams`) to support watermarks based on a synthetic clock. This is to facilitate
unit testing of the reader classes (e.g. to verify watermark progression).

## Contracts
### Segment Metadata Attributes
Introduce a `LAST_WRITE_TIME` attribute with which to record the timestamp of the most recent temporal operation.

_Consider renaming this attribute to `LAST_OP_TIME`._

### ReadResultEntry
Introduce a watermark property with implementation-specific semantics.  For `FutureReadResultEntry`, the watermark indicates the watermark of the data immediately preceding the future read range, for use with tail reads (see below).  For `EndOfStreamSegmentReadResultEntry`, the watermark indicates the watermark of the data at the tail of the segment.

### ReadResultEntryContents
Introduce a watermark property indicating the watermark of subsequent (potentially future) content.

## Segment Store
Time handling is encapsulated in the segment container, details follow.

### Ingestion Time Clock
Introduce a clock to authoritatively determine the current time in the ingestion time domain.  Construct the clock in the service builder, and provide it to the operation log and other components that process temporal operations.

### Operation Processor
The operation processor serializes updates to a given segment and shall be responsible for assigning timestamps to temporal operations (using the ingestion time clock).  A good reason to perform this function in the processor is to ensure that the timestamp monotonically increases.  Details follow.

#### Appends
An append shall cause an update to the `LAST_WRITE_TIME` attribute.

#### Transaction Merges
A transaction merge is semantically equivalent to a single, large append at the merge point.  The timestamp of operations that produced the transaction segment are irrelevant; record a new timestamp for `LAST_WRITE_TIME` when the merge is accepted.

#### Attribute Updates
An attribute update shall cause an update to the `LAST_WRITE_TIME` attribute.  The watermark advancer (discussed below) shall use a trivial attribute update operation (discussed below).

### Segment Container
The segment container is responsible for segment creation (including transaction segments).  Segment creation is not handled by the operation log.

Initialize the `CREATION_TIME` and `LAST_WRITE_TIME` attributes for a new segment (using the ingestion time clock).

### Watermark Advancer
The watermark must advance on any segment being read, even when no writes are forthcoming.  We'll refer to such segments as 'idle', not to be confused with 'inactive' which relates to eviction (see below).  A helper service shall be introduced to periodically drive this process.

_Open Issue: How should the watermark of inactive segments be handled?  Ideally the watermark would be advanced as soon as the segment is reactivated._

#### Configuration: Max Watermark Lag
Provide a container-level configuration option to control the maximum lag on the watermark of active segments.  For example, a configured value of one minute indicates that the watermark should be advanced on any segment that has been idle for at least a minute.   The choice of value will determine how much overhead is incurred for idle segments.   Suggested default value: 10 seconds.

#### Configuration: Polling Period
Provide a container-level configuration option to control the rate at which active segments are evaluated for idleness.   Suggested value: 1 second.

#### Identifying Candidates
The advancer shall examine the container's active segments to identify segments whose watermark should be advanced (i.e. 'idle' segments).   The criteria shall be:
1. non-transaction segments,
2. that are not sealed, and
3. whose `LAST_WRITE_TIME` timestamp is in the past (according to the ingestion time clock) by more than `maxWatermarkLag`.

#### Updating `LAST_WRITE_TIME`
To advance the watermark on a given idle segment, the container shall emit a trivial attibute update to the operation log.  Since attribute updates are considered temporal operations, the `LAST_WRITE_TIME` shall be updated automatically.

#### Eviction of Inactive Segments
Segments that haven't been used (read or written) in a while are evicted from the container's in-memory state, to minimize resource usage.  The advancement of watermarks on idle segments mustn't interfere with this.

### Read Index
The read index integrates reads across cache and storage and tracks future reads.   Future reads are typically tail reads to be completed when new data is appended, but are also used when the cache is backfilled from storage.

#### Watermark Index
The read index shall maintain a list of known watermarks, indexed by offset.   The index entry at a given offset conveys the (exclusive) minimum ingestion time of any data existing after that offset.  For example, an entry of `(42L, 12:00)` indicates that data at offset `43L` or beyond has an ingestion time after `12:00`. A special-case entry at offset `-1` records the initial watermark of the segment.

#### Appends
The read index is updated as data is committed to the segment.  Use the `LAST_WRITE_TIME` attribute (as updated by the operation log) to establish a new watermark at `(lastOffset, LAST_WRITE_TIME - 1)`.

#### Transaction Merges
The merge operation produces a new value for the `LAST_WRITE_TIME` attribute, update the watermark index accordingly.

#### Attribute Updates
Enhance the read index to be informed of attribute updates, so as to read the `LAST_WRITE_TIME` attribute and update the watermark index.

_This is necessarily only if `AttributeUpdateOperation` is used to advance the watermark on idle streams.  Adapt accordingly._

#### Future Reads
Future reads should complete upon an update to the relevant watermark, to inform the reader which is waiting for more data.   Introduce a watermark property on `FutureReadResultEntry` to track the watermark value that existed when the future read was initiated; compare this value to the updated watermark to determine whether the read should complete.

Keep in mind that not all future reads are tail reads.

#### Redirected Reads
Redirected reads obtain their content from a child (e.g. transaction) segment.   The watermark to be associated with the content must be obtained from the parent segment, since the merge transaction updates the `LAST_WRITE_TIME` after the child segment is sealed.

### Request Processor
#### readSegment
The processor produces `SegmentRead` responses from the `ReadResult` and its collection of entries.  The processor must return the watermark
associated with the last entry's content (i.e. the cache, storage, or future result).  The `ReadIndex` determines the watermark value.  When aggregating cache entries, use the last entry's watermark.

#### getStreamSegmentInfo
Enhance to return the creation time of the segment (in the ingestion time domain, as recorded with the `CREATION_TIME` metadata attribute).

#### createTransaction
Consolidate the logic related to establishing the `CREATION_TIME` attribute to the segment container.

## Flink Streaming Data Source
The connector shall be enhanced to use the ingestion watermarks as the basis for event time watermarks.

### Maximum Event Time Lag
The data source shall expose a configurable property called `maxEventTimeLag`, with which to specify the expected delta between the ingestion time (as provided by Pravega) and the event time of a given event (as obtained via a Flink `TimestampAssigner`).

The data source shall subtract the configured value from any received watermark, and then emit the adjusted watermark to Flink.

### Timestamp Assigner
The data source shall accept a `TimestampAssigner` with which to assign timestamps to incoming events following deserialization.   This is a convenience to eliminate the need for a transformation operator solely dedicated to assigning timestamps.

# Prototype
A end-to-end prototype was developed to demonstrate the viability of the proposal, using Apache Flink as the stream processor.

## Source Code
The prototype is split into two pull requests:
- Pravega: [pravega/pravega/branches/pdp-26-ingestion-watermark](https://github.com/pravega/pravega/compare/pdp-26-ingestion-watermark?expand=1)
- Flink Connector: [pravega/flink-connectors/branches/issue-41-ingestion-watermark](https://github.com/pravega/flink-connectors/compare/dev-0.2...issue-41-ingestion-watermark?expand=1)

## Incomplete Features and Potential Improvements

### Segment Eviction
The mechanism by which the watermark is advanced on idle segments is probably undermining segment eviction.

### System Streams
The watermark is advanced on all streams including the system streams (e.g. `_system/_commitStream`).  Should the system streams be avoided?

### Reader Checkpoint State (External)
- Include watermarks in reader checkpoint state.  Current solution is to fetch the watermarks at restore time.

### Sealed Segments
The `AsyncSegmentInputStream` synthesizes a `SegmentRead` response when a `SegmentSealed` error is received, with a watermark
value of `Long.MAX_VALUE`.  Improve the behavior to use the actual watermark.

### Recovery
_Issue: Validate the design for potential recovery issues._

## Prototype Output
For reference, output from the `EventTimeITCase` class ([source code](https://github.com/pravega/flink-connectors/blob/issue-41-ingestion-watermark/src/test/java/io/pravega/connectors/flink/EventTimeITCase.java#L88)) within the Flink connector test suite.
```
"C:\Program Files\Java\jdk1.8.0_144\bin\java" -ea -Dpravega.uri=tcp://localhost:9090 -Didea.test.cyclic.buffer.size=1048576 "-javaagent:C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2017.2.5\lib\idea_rt.jar=56276:C:\Program Files\JetBrains\IntelliJ IDEA Community Edition 2017.2.5\bin" -Dfile.encoding=UTF-8 -classpath C:\Users\wrighe3\AppData\Local\Temp\classpath.jar com.intellij.rt.execution.junit.JUnitStarter -ideVersion5 -junit4 io.pravega.connectors.flink.EventTimeITCase
18:31:53,507 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
18:31:53,507 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
18:31:53,507 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [file:/C:/Users/wrighe3/Projects/flink-connectors/out/test/resources/logback.xml]
18:31:53,509 |-WARN in ch.qos.logback.classic.LoggerContext[default] - Resource [logback.xml] occurs multiple times on the classpath.
18:31:53,509 |-WARN in ch.qos.logback.classic.LoggerContext[default] - Resource [logback.xml] occurs at [jar:file:/C:/Users/wrighe3/.m2/repository/io/pravega/pravega-controller/0.2.0-SNAPSHOT/pravega-controller-0.2.0-SNAPSHOT.jar!/logback.xml]
18:31:53,509 |-WARN in ch.qos.logback.classic.LoggerContext[default] - Resource [logback.xml] occurs at [file:/C:/Users/wrighe3/Projects/flink-connectors/out/test/resources/logback.xml]
18:31:53,769 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
18:31:53,783 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
18:31:53,789 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
18:31:53,800 |-INFO in ch.qos.logback.core.joran.action.NestedComplexPropertyIA - Assuming default type [ch.qos.logback.classic.encoder.PatternLayoutEncoder] for [encoder] property
18:31:53,872 |-INFO in ch.qos.logback.classic.joran.action.LoggerAction - Setting level of logger [io.pravega.connectors.flink] to DEBUG
18:31:53,872 |-INFO in ch.qos.logback.classic.joran.action.LoggerAction - Setting level of logger [io.pravega.controller.server.rpc.grpc.v1.ControllerServiceImpl] to INFO
18:31:53,872 |-INFO in ch.qos.logback.classic.joran.action.LoggerAction - Setting level of logger [io.pravega.client.stream.impl.ControllerImpl] to DEBUG
18:31:53,872 |-INFO in ch.qos.logback.classic.joran.action.LoggerAction - Setting level of logger [io.pravega.controller.server.eventProcessor.requesthandlers] to INFO
18:31:53,873 |-INFO in ch.qos.logback.classic.joran.action.LoggerAction - Setting level of logger [io.pravega.segmentstore.server.containers.StreamSegmentContainer] to DEBUG
18:31:53,873 |-INFO in ch.qos.logback.classic.joran.action.LoggerAction - Setting level of logger [io.pravega.segmentstore.server.reading.StreamSegmentReadIndex] to DEBUG
18:31:53,873 |-INFO in ch.qos.logback.classic.joran.action.LoggerAction - Setting level of logger [io.pravega.client.segment.impl.AsyncSegmentInputStreamImpl] to WARN
18:31:53,873 |-INFO in ch.qos.logback.classic.joran.action.LoggerAction - Setting level of logger [io.pravega.client.segment.impl.SegmentInputStreamImpl] to DEBUG
18:31:53,873 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to WARN
18:31:53,873 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
18:31:53,874 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
18:31:53,875 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@731f8236 - Registering current configuration as safe fallback point

2017-11-13 18:31:55,169 1695 [main] WARN  o.a.f.r.t.TaskManagerLocation - No hostname could be resolved for the IP address 127.0.0.1, using IP address as host name. Local input split assignment (such as for HDFS files) may be impacted.
2017-11-13 18:31:56,287 2813 [main] INFO  i.p.c.flink.utils.SetupUtils - Using Pravega services at tcp://localhost:9090.
2017-11-13 18:31:56,295 2821 [main] INFO  i.p.c.flink.EventTimeITCase - 
================================================================================
Test testEventTimeWatermarking(io.pravega.connectors.flink.EventTimeITCase) is running.
--------------------------------------------------------------------------------
2017-11-13 18:31:56,697 3223 [Time-limited test] INFO  i.p.c.stream.impl.ControllerImpl - Controller client connecting to server at localhost:9090
2017-11-13 18:31:56,709 3235 [Time-limited test] WARN  i.p.c.n.impl.ConnectionFactoryImpl - Epoll not available. Falling back on NIO.
2017-11-13 18:31:56,771 3297 [Time-limited test] INFO  i.p.c.stream.impl.ControllerImpl - Controller client connecting to server at localhost:9090
2017-11-13 18:31:56,777 3303 [Time-limited test] INFO  i.p.c.stream.impl.ControllerImpl - Controller client connecting to server at localhost:9090
2017-11-13 18:31:57,251 3777 [grpc-default-executor-0] INFO  i.p.c.stream.impl.ControllerImpl - Scope created successfully: xsuqWTilbRtQjLbzCrYG
2017-11-13 18:31:58,868 5394 [grpc-default-executor-0] INFO  i.p.c.stream.impl.ControllerImpl - Stream created successfully: HjGPSgmmZkXXmxgUZRAv
2017-11-13 18:31:58,868 5394 [Time-limited test] INFO  i.p.c.flink.utils.SetupUtils - Created stream: HjGPSgmmZkXXmxgUZRAv
2017-11-13 18:31:59,082 5608 [grpc-default-executor-0] DEBUG i.p.c.stream.impl.ControllerImpl - Received the following data from the controller [segmentId {
  streamInfo {
    scope: "xsuqWTilbRtQjLbzCrYG"
    stream: "HjGPSgmmZkXXmxgUZRAv"
  }
}
maxKey: 0.5
, segmentId {
  streamInfo {
    scope: "xsuqWTilbRtQjLbzCrYG"
    stream: "HjGPSgmmZkXXmxgUZRAv"
  }
  segmentNumber: 1
}
minKey: 0.5
maxKey: 1.0
]
2017-11-13 18:31:59,197 5723 [Time-limited test] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626719196,A)
2017-11-13 18:31:59,259 5785 [Time-limited test] INFO  i.p.c.flink.FlinkPravegaReader - Creating reader group: flinkprpqafw3pe7jtgi3ggkk for the Flink job
2017-11-13 18:31:59,261 5787 [Time-limited test] WARN  i.p.c.n.impl.ConnectionFactoryImpl - Epoll not available. Falling back on NIO.
2017-11-13 18:31:59,297 5823 [Time-limited test] INFO  i.p.c.stream.impl.ControllerImpl - Controller client connecting to server at localhost:9090
2017-11-13 18:32:00,184 6710 [grpc-default-executor-1] INFO  i.p.c.stream.impl.ControllerImpl - Stream created successfully: _RGflinkprpqafw3pe7jtgi3ggkk
2017-11-13 18:32:00,230 6756 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626749196,B)
2017-11-13 18:32:00,232 6758 [grpc-default-executor-1] DEBUG i.p.c.stream.impl.ControllerImpl - Received the following data from the controller [segmentId {
  streamInfo {
    scope: "xsuqWTilbRtQjLbzCrYG"
    stream: "HjGPSgmmZkXXmxgUZRAv"
  }
}
, segmentId {
  streamInfo {
    scope: "xsuqWTilbRtQjLbzCrYG"
    stream: "HjGPSgmmZkXXmxgUZRAv"
  }
  segmentNumber: 1
}
]
2017-11-13 18:32:00,475 7001 [flink-akka.actor.default-dispatcher-4] WARN  i.p.c.n.impl.ConnectionFactoryImpl - Epoll not available. Falling back on NIO.
2017-11-13 18:32:00,515 7041 [flink-akka.actor.default-dispatcher-4] INFO  i.p.c.stream.impl.ControllerImpl - Controller client connecting to server at localhost:9090
2017-11-13 18:32:00,598 7124 [Source: Custom Source (1/1)] INFO  i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) : Creating Pravega reader with ID 'Source: Custom Source (1/1)' for controller URI: tcp://localhost:9090
2017-11-13 18:32:00,600 7126 [Source: Custom Source (1/1)] WARN  i.p.c.n.impl.ConnectionFactoryImpl - Epoll not available. Falling back on NIO.
2017-11-13 18:32:00,648 7174 [Source: Custom Source (1/1)] INFO  i.p.c.stream.impl.ControllerImpl - Controller client connecting to server at localhost:9090
2017-11-13 18:32:00,697 7223 [Source: Custom Source (1/1)] INFO  i.p.c.flink.FlinkPravegaReader - Starting Pravega reader 'Source: Custom Source (1/1)' for controller URI tcp://localhost:9090
2017-11-13 18:32:00,765 7291 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626708681
2017-11-13 18:32:00,784 7310 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626708681
2017-11-13 18:32:00,784 7310 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626708681
2017-11-13 18:32:01,235 7761 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626689196,C)
2017-11-13 18:32:01,789 8315 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626689196 : (1510626689196,C)
2017-11-13 18:32:02,238 8764 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626719197,A)
2017-11-13 18:32:03,241 9767 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626750230,B)
2017-11-13 18:32:04,243 10769 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626691235,C)
2017-11-13 18:32:05,245 11771 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626722238,A)
2017-11-13 18:32:05,308 11834 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626691235 : (1510626691235,C)
2017-11-13 18:32:06,247 12773 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626753241,B)
2017-11-13 18:32:07,250 13776 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626694243,C)
2017-11-13 18:32:07,317 13843 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626694243 : (1510626694243,C)
2017-11-13 18:32:08,253 14779 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626725245,A)
2017-11-13 18:32:09,256 15782 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626756247,B)
2017-11-13 18:32:10,258 16784 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626697250,C)
2017-11-13 18:32:10,335 16861 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626697250 : (1510626697250,C)
2017-11-13 18:32:11,261 17787 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626728253,A)
2017-11-13 18:32:12,262 18788 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626759256,B)
2017-11-13 18:32:13,265 19791 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626700258,C)
2017-11-13 18:32:13,349 19875 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626700258 : (1510626700258,C)
2017-11-13 18:32:14,267 20793 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626731261,A)
2017-11-13 18:32:15,269 21795 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626762262,B)
2017-11-13 18:32:16,272 22798 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626703265,C)
2017-11-13 18:32:16,365 22891 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626703265 : (1510626703265,C)
2017-11-13 18:32:17,276 23802 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626734267,A)
2017-11-13 18:32:17,284 23810 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-1
2017-11-13 18:32:17,293 23819 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626726273
2017-11-13 18:32:17,369 23895 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626726273
(1510626719196,A)
(1510626719197,A)
(1510626722238,A)
(1510626725245,A)
2017-11-13 18:32:17,370 23896 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626726273
2017-11-13 18:32:18,277 24803 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626765269,B)
2017-11-13 18:32:19,279 25805 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626706272,C)
2017-11-13 18:32:19,381 25907 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626706272 : (1510626706272,C)
2017-11-13 18:32:20,281 26807 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626737276,A)
2017-11-13 18:32:21,284 27810 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626768277,B)
2017-11-13 18:32:22,290 28816 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626709279,C)
2017-11-13 18:32:23,292 29818 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626740281,A)
2017-11-13 18:32:23,302 29828 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626709279 : (1510626709279,C)
2017-11-13 18:32:24,294 30820 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626771284,B)
2017-11-13 18:32:25,297 31823 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626712290,C)
2017-11-13 18:32:25,312 31838 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626712290 : (1510626712290,C)
2017-11-13 18:32:26,299 32825 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626743292,A)
2017-11-13 18:32:27,301 33827 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626774294,B)
2017-11-13 18:32:28,304 34830 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626715297,C)
2017-11-13 18:32:28,328 34854 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626715297 : (1510626715297,C)
2017-11-13 18:32:29,307 35833 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626746299,A)
2017-11-13 18:32:30,310 36836 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626777301,B)
2017-11-13 18:32:31,312 37838 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626718304,C)
2017-11-13 18:32:31,343 37869 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626718304 : (1510626718304,C)
2017-11-13 18:32:32,314 38840 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626749307,A)
2017-11-13 18:32:32,324 38850 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-2
2017-11-13 18:32:32,324 38850 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626739307
2017-11-13 18:32:32,349 38875 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626739307
(1510626728253,A)
(1510626731261,A)
(1510626734267,A)
(1510626737276,A)
2017-11-13 18:32:32,349 38875 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626739307
2017-11-13 18:32:33,318 39844 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626780310,B)
2017-11-13 18:32:34,321 40847 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626721312,C)
2017-11-13 18:32:34,357 40883 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626721312 : (1510626721312,C)
2017-11-13 18:32:35,324 41850 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626752314,A)
2017-11-13 18:32:36,329 42855 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626783318,B)
2017-11-13 18:32:37,333 43859 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626724321,C)
2017-11-13 18:32:38,335 44861 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626755324,A)
2017-11-13 18:32:38,377 44903 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626724321 : (1510626724321,C)
2017-11-13 18:32:39,338 45864 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626786329,B)
2017-11-13 18:32:40,339 46865 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626727333,C)
2017-11-13 18:32:41,342 47868 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626758335,A)
2017-11-13 18:32:41,391 47917 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626727333 : (1510626727333,C)
2017-11-13 18:32:42,344 48870 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626789338,B)
2017-11-13 18:32:43,348 49874 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626730339,C)
2017-11-13 18:32:44,350 50876 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626761342,A)
2017-11-13 18:32:44,403 50929 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626730339 : (1510626730339,C)
2017-11-13 18:32:45,352 51878 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626792344,B)
2017-11-13 18:32:46,354 52880 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626733348,C)
2017-11-13 18:32:47,358 53884 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626764350,A)
2017-11-13 18:32:47,359 53885 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-3
2017-11-13 18:32:47,360 53886 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626754349
2017-11-13 18:32:47,417 53943 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626754349
(1510626740281,A)
(1510626743292,A)
(1510626746299,A)
(1510626749307,A)
(1510626752314,A)
(1510626749196,B)
(1510626750230,B)
(1510626753241,B)
2017-11-13 18:32:47,418 53944 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626754349
2017-11-13 18:32:47,418 53944 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626733348 : (1510626733348,C)
2017-11-13 18:32:48,360 54886 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626795352,B)
2017-11-13 18:32:49,365 55891 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626736354,C)
2017-11-13 18:32:50,368 56894 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626767358,A)
2017-11-13 18:32:50,433 56959 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626736354 : (1510626736354,C)
2017-11-13 18:32:51,369 57895 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626798360,B)
2017-11-13 18:32:52,372 58898 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626739365,C)
2017-11-13 18:32:52,444 58970 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626739365 : (1510626739365,C)
2017-11-13 18:32:53,373 59899 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626770368,A)
2017-11-13 18:32:54,376 60902 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626801369,B)
2017-11-13 18:32:55,378 61904 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626742372,C)
2017-11-13 18:32:56,380 62906 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626773373,A)
2017-11-13 18:32:56,465 62991 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626742372 : (1510626742372,C)
2017-11-13 18:32:57,382 63908 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626804376,B)
2017-11-13 18:32:58,383 64909 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626745378,C)
2017-11-13 18:32:59,384 65910 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Scaling the stream...
2017-11-13 18:32:59,398 65924 [grpc-default-executor-1] DEBUG i.p.c.stream.impl.ControllerImpl - Received the following data from the controller [segmentId {
  streamInfo {
    scope: "xsuqWTilbRtQjLbzCrYG"
    stream: "HjGPSgmmZkXXmxgUZRAv"
  }
}
maxKey: 0.5
, segmentId {
  streamInfo {
    scope: "xsuqWTilbRtQjLbzCrYG"
    stream: "HjGPSgmmZkXXmxgUZRAv"
  }
  segmentNumber: 1
}
minKey: 0.5
maxKey: 1.0
]
2017-11-13 18:32:59,479 66005 [grpc-default-executor-1] INFO  i.p.c.stream.impl.ControllerImpl - Successfully started scale stream: HjGPSgmmZkXXmxgUZRAv
2017-11-13 18:32:59,483 66009 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626745378 : (1510626745378,C)
2017-11-13 18:32:59,819 66345 [grpc-default-executor-1] DEBUG i.p.c.stream.impl.ControllerImpl - Received the following data from the controller [segment {
  segmentId {
    streamInfo {
      scope: "xsuqWTilbRtQjLbzCrYG"
      stream: "HjGPSgmmZkXXmxgUZRAv"
    }
    segmentNumber: 2
  }
  maxKey: 1.0
}
value: 0
value: 1
]
2017-11-13 18:32:59,878 66404 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626755352
2017-11-13 18:32:59,886 66412 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626755352
(1510626755324,A)
2017-11-13 18:32:59,886 66412 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626755352
2017-11-13 18:32:59,914 66440 [grpc-default-executor-1] DEBUG i.p.c.stream.impl.ControllerImpl - Received the following data from the controller [segment {
  segmentId {
    streamInfo {
      scope: "xsuqWTilbRtQjLbzCrYG"
      stream: "HjGPSgmmZkXXmxgUZRAv"
    }
    segmentNumber: 2
  }
  maxKey: 1.0
}
value: 0
value: 1
]
2017-11-13 18:32:59,936 66462 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626769541
2017-11-13 18:32:59,986 66512 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626769541
(1510626758335,A)
(1510626761342,A)
(1510626764350,A)
(1510626767358,A)
(1510626756247,B)
(1510626759256,B)
(1510626762262,B)
(1510626765269,B)
(1510626768277,B)
2017-11-13 18:32:59,987 66513 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626769541
2017-11-13 18:33:00,491 67017 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Scale complete.
2017-11-13 18:33:00,492 67018 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626776380,A)
2017-11-13 18:33:00,502 67028 [grpc-default-executor-1] DEBUG i.p.c.stream.impl.ControllerImpl - Received the following data from the controller [segment {
  segmentId {
    streamInfo {
      scope: "xsuqWTilbRtQjLbzCrYG"
      stream: "HjGPSgmmZkXXmxgUZRAv"
    }
    segmentNumber: 2
  }
  maxKey: 1.0
}
value: 0
value: 1
]
2017-11-13 18:33:00,503 67029 [ScalingRetransmition-xsuqWTilbRtQjLbzCrYG/HjGPSgmmZkXXmxgUZRAv-1] WARN  i.p.c.s.i.SegmentOutputStreamImpl - Connection for segment xsuqWTilbRtQjLbzCrYG/HjGPSgmmZkXXmxgUZRAv/0 failed due to: SegmentSealed Exception for segment:xsuqWTilbRtQjLbzCrYG/HjGPSgmmZkXXmxgUZRAv/0
2017-11-13 18:33:00,504 67030 [nioEventLoopGroup-4-1] WARN  i.p.c.s.i.SegmentOutputStreamImpl - Connection for segment xsuqWTilbRtQjLbzCrYG/HjGPSgmmZkXXmxgUZRAv/0 failed due to: null
2017-11-13 18:33:01,514 68040 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626807382,B)
2017-11-13 18:33:02,517 69043 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626748383,C)
2017-11-13 18:33:02,521 69047 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-4
2017-11-13 18:33:02,521 69047 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626771514
2017-11-13 18:33:02,598 69124 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626771514
(1510626770368,A)
(1510626771284,B)
2017-11-13 18:33:02,598 69124 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626771514
2017-11-13 18:33:02,598 69124 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626748383 : (1510626748383,C)
2017-11-13 18:33:03,520 70046 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626780492,A)
2017-11-13 18:33:04,522 71048 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626811514,B)
2017-11-13 18:33:05,524 72050 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626752517,C)
2017-11-13 18:33:05,615 72141 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626752517 : (1510626752517,C)
2017-11-13 18:33:06,526 73052 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626783520,A)
2017-11-13 18:33:07,528 74054 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626814522,B)
2017-11-13 18:33:08,530 75056 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626755524,C)
2017-11-13 18:33:08,626 75152 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626755524 : (1510626755524,C)
2017-11-13 18:33:09,533 76059 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626786526,A)
2017-11-13 18:33:10,534 77060 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626817528,B)
2017-11-13 18:33:11,538 78064 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626758530,C)
2017-11-13 18:33:11,639 78165 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626758530 : (1510626758530,C)
2017-11-13 18:33:12,542 79068 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626789533,A)
2017-11-13 18:33:13,544 80070 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626820534,B)
2017-11-13 18:33:14,549 81075 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626761538,C)
2017-11-13 18:33:14,555 81081 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626761538 : (1510626761538,C)
2017-11-13 18:33:15,554 82080 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626792542,A)
2017-11-13 18:33:16,555 83081 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626823544,B)
2017-11-13 18:33:17,556 84082 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626764549,C)
2017-11-13 18:33:17,560 84086 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-5
2017-11-13 18:33:17,560 84086 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626764549 : (1510626764549,C)
2017-11-13 18:33:17,560 84086 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626787556
2017-11-13 18:33:17,568 84094 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626787556
(1510626773373,A)
(1510626776380,A)
(1510626780492,A)
(1510626783520,A)
(1510626786526,A)
(1510626774294,B)
(1510626777301,B)
(1510626780310,B)
(1510626783318,B)
(1510626786329,B)
2017-11-13 18:33:17,569 84095 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626787556
2017-11-13 18:33:18,557 85083 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626795554,A)
2017-11-13 18:33:19,559 86085 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626826555,B)
2017-11-13 18:33:20,562 87088 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626767556,C)
2017-11-13 18:33:20,583 87109 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626767556 : (1510626767556,C)
2017-11-13 18:33:21,564 88090 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626798557,A)
2017-11-13 18:33:22,566 89092 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626829559,B)
2017-11-13 18:33:23,569 90095 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626770562,C)
2017-11-13 18:33:23,601 90127 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626770562 : (1510626770562,C)
2017-11-13 18:33:24,571 91097 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626801564,A)
2017-11-13 18:33:25,574 92100 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626832566,B)
2017-11-13 18:33:26,576 93102 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626773569,C)
2017-11-13 18:33:26,615 93141 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626773569 : (1510626773569,C)
2017-11-13 18:33:27,579 94105 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626804571,A)
2017-11-13 18:33:28,582 95108 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626835574,B)
2017-11-13 18:33:29,585 96111 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - Writing: (1510626776576,C)
2017-11-13 18:33:29,632 96158 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Discarded a late record: Record @ 1510626776576 : (1510626776576,C)
2017-11-13 18:33:30,587 97113 [io.pravega.connectors.flink.utils.IotWriter-1] DEBUG i.p.c.f.u.AbstractStreamBasedWriter - writeStreams completed
2017-11-13 18:33:32,593 99119 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-6
2017-11-13 18:33:32,593 99119 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626799585
2017-11-13 18:33:32,646 99172 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626799585
(1510626789533,A)
(1510626792542,A)
(1510626795554,A)
(1510626798557,A)
(1510626789338,B)
(1510626792344,B)
(1510626795352,B)
(1510626798360,B)
2017-11-13 18:33:32,646 99172 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626799585
2017-11-13 18:33:48,310 114836 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-7
2017-11-13 18:33:48,310 114836 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626810292
2017-11-13 18:33:48,326 114852 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626810292
(1510626801564,A)
(1510626804571,A)
(1510626801369,B)
(1510626804376,B)
(1510626807382,B)
2017-11-13 18:33:48,326 114852 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626810292
2017-11-13 18:34:02,314 128840 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-8
2017-11-13 18:34:02,314 128840 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626830307
2017-11-13 18:34:02,396 128922 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626830307
(1510626811514,B)
(1510626814522,B)
(1510626817528,B)
(1510626820534,B)
(1510626823544,B)
(1510626826555,B)
(1510626829559,B)
2017-11-13 18:34:02,396 128922 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Processed a watermark: Watermark @ 1510626830307
2017-11-13 18:34:18,333 144859 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Source: Custom Source (1/1) received checkpoint event for PVG-CHK-9
2017-11-13 18:34:18,333 144859 [Source: Custom Source (1/1)] DEBUG i.p.c.flink.FlinkPravegaReader - Advancing the event time watermark: Watermark @ 1510626840317
2017-11-13 18:34:18,375 144901 [reorder -> Map -> Sink: Unnamed (1/1)] DEBUG i.p.c.f.EventTimeOrderingOperator - Received a watermark: Watermark @ 1510626840317
(1510626832566,B)
2017-11-13 18:34:18,607 145133 [nioEventLoopGroup-4-2] WARN  i.p.c.s.i.SegmentOutputStreamImpl - Connection for segment xsuqWTilbRtQjLbzCrYG/HjGPSgmmZkXXmxgUZRAv/1 failed due to: null
2017-11-13 18:34:18,607 145133 [nioEventLoopGroup-4-3] WARN  i.p.c.s.i.SegmentOutputStreamImpl - Connection for segment xsuqWTilbRtQjLbzCrYG/HjGPSgmmZkXXmxgUZRAv/2 failed due to: null
2017-11-13 18:34:18,614 145140 [main] INFO  i.p.c.flink.EventTimeITCase - 
--------------------------------------------------------------------------------
Test testEventTimeWatermarking(io.pravega.connectors.flink.EventTimeITCase) successfully run.
================================================================================

Process finished with exit code 0
```