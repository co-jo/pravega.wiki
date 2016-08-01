As an operation engineer, I would like to 
 - know whether my Pravega Nodes are running healthy in the cluster
 - know how much resources that my Pravega Nodes are consuming in term of CPU, RAM and Network
 - have an individual or aggregated view of streams, consumers and producers, their status (active or passive) and also distribution of them across each Pravega nodes
 - observe and analyze peak usage stats and how that impacted my resources and quotas
 - know how is resources (CPU, RAM) each of my Pravega nodes are using
 - know how tier 1 and tier 2 storage layers is interacting (Persist Rate/S), and how much is capacity utilization for each of these layers
 - monitor detailed status of replication across data centers
 - get notified in real-time when there is an event happens that violates my system configuration. For example: a warning when a producer tries to publish in a higher rate than its throughput quota, running out of disk space on Node X as it is 95% full etc.
 - filter and analyze all historical warnings and errors on Pravega cluster
 - monitor and search all activities as a logs. For example: stream is created by xxx users at date etc…

As an app developer, I would like to
 - create and manage my streams
 - monitor my streams in real-time for throughput, consumption and its producers and consumers in real time

As Pravega Admin, I would like to
 - Install and configure Pravega
 - Scale up and down Pravega cluster by adding/removing resource
 - Stop and restart Pravega Nodes and Services
 - Upgrade Pravega without disrupting 
