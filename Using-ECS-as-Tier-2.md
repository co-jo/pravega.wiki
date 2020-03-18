# DellEMC ECS Support
Since 0.7 version, Pravega now fully supports DellEMC ECS object storage (ECS for short) as Tier 2 using the open-source Extended S3 Client. This is in addition to other Tier 2 options Pravega supports today (HDFS and Filesystem (NFS)).

# Prerequisites
In addition to usual prerequisites for Pravega, following requisites must be satisfied.
* ECS should be properly provisioned and set up before it can be used by Pravega. 
* It is recommended that be fronted by a load balancer (either hardware or software) and the end point must be accessible to Kubernetes. (See section on load balancer below for working without pre-configured load balancer.)
* Access key and secret should be created. 
* A bucket should be created. 
  * Pravega should have full read write access to this bucket.
  * Retention policy?.
* Each deployment **must** use unique prefix.

# How to configure 
### Step 1. Configure bucket.

### Step 2. Create secret

First create access key and secret keys in ECS to use with Pravega.

Next create a file with the secret definition containing your access and secret keys.
```
apiVersion: v1
kind: Secret
metadata:
  name: ecs-credentials
type: Opaque
stringData:
  ACCESS_KEY_ID: QWERTY@ecstestdrive.emc.com
  SECRET_KEY: 0123456789
```
Assuming that the file is named ecs-credentials.yaml.
```
$ kubectl create -f ecs-credentials.yaml
```
### Step 3. Deploy Pravega with ecs for tier-2
Follow the instructions to [deploy Pravega] (https://github.com/pravega/pravega-operator/blob/master/doc/manual-installation.md#install-the-pravega-cluster-manually) and configure the Tier 2 block in your `PravegaCluster` manifest with your ECS connection details and a reference to the secret above.

Please refer to [Config URI format](https://github.com/EMCECS/ecs-object-client-java/wiki/Config-URI-format) for additional properties that can be configured using Config URI.

```...
spec:
  tier2:
    ecs:
      configUri: http://10.247.10.52:9020?namespace=pravega
      bucket: "shared"
      prefix: "example"
      credentials: ecs-credentials
```
# Additional configuration values

Additional configuration values can be specified in config file for segment store.

| Value | Optional?  | Valid values | Recommended Value| Default Value  | Description  |
| ------------- |:-------------:| -----:|-----:|-----:|:-----|
|**smallObjectSizeLimitForConcat** | Yes | Positive Integer |1 MB |1048576 (1MB).|Size of ECS objects in bytes above which it is no longer considered a small object.This value is used to optimize transactions performance when size of transaction segments is small.For small transaction segments, to implement concat ExtendedS3Storage reads complete source segment and appends it to target instead of using multipart upload.|

# Metrics published
During the course of operation Pravega publishes following metrics.
Metric | Name |Type | Description
| ------------- |:-------------:|:-----:|:-----|
STORAGE_READ_LATENCY | segmentstore.storage.read_latency_ms|Histogram  | Read latency
STORAGE_WRITE_LATENCY | segmentstore.storage.write_latency_ms|Histogram | Write latency
STORAGE_CREATE_LATENCY | segmentstore.storage.create_latency_ms|Histogram | Create latency
STORAGE_DELETE_LATENCY | segmentstore.storage.delete_latency_ms|Histogram | Delete latency
STORAGE_CONCAT_LATENCY | segmentstore.storage.concat_latency_ms|Histogram | Concat latency
STORAGE_READ_BYTES | segmentstore.storage.read_bytes|Counter |  Number of bytes read
STORAGE_WRITE_BYTES | segmentstore.storage.write_bytes|Counter |  Number of bytes written
STORAGE_CONCAT_BYTES | segmentstore.storage.concat_bytes|Counter |  Number of bytes concatenated
STORAGE_CREATE_COUNT | segmentstore.storage.create_count|Counter | Number of create operations 
STORAGE_DELETE_COUNT | segmentstore.storage.delete_count| Counter | Number of delete operations
STORAGE_CONCAT_COUNT | segmentstore.storage.concat_count| Counter | Number of concat operations
STORAGE_LARGE_CONCAT_COUNT | segmentstore.storage.large_concat_count|Counter | Number of concat operations performed without using optimization

# Advanced deployment options
## Load balancing with S3 client
## Multi site support.

# Troubleshooting

# FAQ

# References
* [Dell EMC ECS 3.4.x Product Documentation Index](https://www.dell.com/support/article/en-us/sln319451/dell-emc-ecs-3-4-x-product-documentation-index?lang=en)
* [EMC ECS REST API](http://relweb-asd.lss.emc.com/ecs/release/docs/3.4/API/)
* [Config URI format](https://github.com/EMCECS/ecs-object-client-java/wiki/Config-URI-format)

