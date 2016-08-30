Pravega is a new streaming storage primitive based on append only distributed commit log.

### **Durable**
Events are persisted on disk and replicated within the cluster to prevent data loss.

### **Exactly once delivery**
Events are persisted on disk and replicated within the cluster to prevent data loss.

### **Transaction support**
Events are persisted on disk and replicated within the cluster to prevent data loss.

### **Infinite**
Pravega is designed to store streams for infinite period of time. This would allow

### **Tiered**
Pravega uses a combination of in memory cache (protected by Twitter’s Distributed Log and Apache BookKeeper) for low latency writes and reads at the tail, and HDFS (or other scale-out distributed file systems) for high throughput, high capacity, and low cost storage for the rest of the streams.

### **Elastic** 
Due to the variable nature of volume, variety and velocity of data streams, Pravega adapts itself elastically to sustain same performance to handle incoming and outgoing events.

### **Scalable**
Pravega is designed to have no acceptable limitation on number of streams, segments, or even stream length or retention. 

### **Resilient to Failures**
Pravega self-detects failures and self recovers from these cases, ensuring business continuity.

### **Global**
Pravega replicates stream events globally, enabling allowing producers and consumers access streams at high throughput and to fail over among sites for high availability in the event of site wide disaster. 