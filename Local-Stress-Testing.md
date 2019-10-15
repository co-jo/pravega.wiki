Pravega comes equipped with a stress test tool that can be used either locally or against a cluster. This is different from [Pravega Benchmark](https://github.com/pravega/pravega-benchmark) whose sole purpose is to do performance testing.

This tool is called **Self Tester** and is part of the core Pravega repository.

# Intended Uses
The Self Tester can be used for the following purposes:
- Benchmarking the performance of the Segment Store Segment API in the following scenarios:
    - With or without BookKeeper as Tier 1 (if not, then it uses a zero-latency in-memory implementation).
    - Directly or via the Pravega Client.
    - In the same process as the Self Tester (useful for debugging in the IDE).
    - Creating an entire Pravega Cluster locally and testing against that.
    - Against an existing (external) Pravega cluster.
- Testing the correctness of the Segment Store (ordering, transactions, etc.)
- Benchmarking the performance of the Segment Store Table API.

All operations invoked are categorized by type (i.e., Append, Seal, Read, etc.) and their latencies are output at the end of the test. 

# How to Run
The Self Tester can be invoked in two ways:
- From the command line:
    - `./gradlew selftest <args-in-javaopts-format>`
- From the IDE
    - Class ` io.pravega.test.integration.selftest.SelfTestRunner`. The args are passed as Java Opts (which can easily be configured from your IDE).

# Arguments
# Interpreting output