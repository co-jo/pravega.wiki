
1.  **Managing Streams**
    1.  *Creating Streams*
        1.  General: Name, Description and Tags \[Key, Value Pairs\], Stream Group*?*
        2.  Performance Settings: Minimum Consumer Parallelism, Throughput Quota
        3.  Security:
        4.  Storage Options: Replication Group &gt; Primary Ingestion Site, Retention \[Infinite, Time-based or Size-based\], Encryption\[1,0\], Retention
    2.  *Browsing Streams*
        1.  Columns will consists of Name, Event Group, Replication Group, Primary Ingest Site, Actions \[Monitor, Edit\]
    3.  *Edit View*
        1.  Same as Create UI with Delete Option
2.  **Monitoring Streams**
    1.  *List of Streams* with Time Rage Option \[Default = Last 30 minutes, Options = Last 1,2,4,8 hours, Last 1 day, Last 1 week, Date Range Selection\]
        1.  Columns will consists of Name, Producers, Consumers, Completion Rate, Latency, Events In/Sec, Events Out/Sec, Mini Stream Graph, Actions \[Show Detail\]
    2.  *Monitoring a stream*
        Detailed monitoring page will contain following essentials under 4 main sections
        1.  Stream Details
            1.  Stream Name with Time Rage Options \[Default = Last 30 minutes\]
            2.  Stream Details: Size, Replication Policy and %, Access, Segments, \[Edit Option\]
            3.  High Level Metrics for a stream: Producers \#, Consumers \#, Events/ Bytes In/Sec, Events/Bytes Out, Consumption Rate\[0-100%\], Consumption Lag in Sec
            4.  Real-time Graph that has 2 lines for Produced and Consumed Events
                X-axis = Events in Bytes, Y axis = Time
        2.  Producers
            1.  Producer Name
            2.  Real-time Graph for Production Rate. X-axis = Events Size/Sec, Y axis = Time
        3.  Consumers
            1.  Group Name, Consumption Rate, Lags in Seconds \[Expandable to Each Consumer\]
        4.  Stream Replication (Map Graph could be applied)
            1.  Remote Site, Events Ingestion rate, Pending Bytes, Completion Rate \[100%\]
3.  **Dashboard Experience** (Pravega Home)**
    **Dashboard will be home page for Pravega once Service Admin signs in. And it will contain following metrics and graphs
    1.  Stream metrics
        1.  Performance
            1.  Streams Throughput Rate, Producer Rate, Consumer Rate, Latency
        2.  
    2.  System metrics
        1.  Streaming Process
        2.  Traffic (Events In/Out both in Numbers & Sizes on same graph)
        3.  Capacity \[Tier 1 and Tier 2\]
        4.  Geo Access Status
        5.  CPU, Memory and Disk usages
        6.  Alerts and Errors
4.  **Installation and Configuration (Work with Jonathan)**
    1.  *Configuration*
        1.  Platform Admin will be able configure following options
    2.  *Installation*
