Pravega is a new streaming storage primitive based on append only distributed commit log.

### **No Data Loss**
Pravega guarantees that data is immutable and never change or go missing, even in the presence of failures.

### **Exactly once delivery**
Producers use transaction to ensure data is written exactly once even if they fail. 

### **Infinite**
Pravega is designed to store streams for infinite period of time. 

### **Elastic** 
Due to the variable nature of volume, variety and velocity of incoming and outgoing data streams, Pravega elastically splits and merges segments of streams to handle increasing/decreasing number of parallel consumers.

### **Scalable**
Pravega is designed to have no acceptable limitation on number of streams, segments, or even stream length.

### **Resilient to Failures**
Pravega self-detects failures and self recovers from these cases, ensuring business continuity.

### **Global**
Pravega replicates stream events globally, enabling allowing producers and consumers access streams at high throughput and to fail over among sites for high availability in the event of site wide disaster. 