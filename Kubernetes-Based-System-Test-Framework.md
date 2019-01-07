## Introduction

The K8s (Kubernetes) based system framework allows the user to write system tests against Pravega. The tests are run using a customized Junit test runner which ensures Pravega is deployed with the test specific configuration (specified using `@Enviroment` annotated method) on a K8s cluster along with the [Pravega-operator](https://github.com/pravega/pravega-operator) and [Zookeeper-operator](https://github.com/pravega/zookeeper-operator). The system tests running against the deployed Pravega instance also run inside a pod on the K8s cluster, thereby simplifying running tests on remote clusters. This framework also allows users to dynamically scale the components (either Pravega components or Zookeeper instances) during the course of execution of the tests. This is specially helpful to verify and validate failover scenarios of the different components/services.

## Prerequisites
There are 2 prerequisites to run system tests on K8s.
1. Ensure that you are able to access the K8s cluster using `kubectl`. 
   Note: `kubectl` version should be >= `v1.13.0`
2. Ensure tier2 is configured and a [PersitentVolumeClaim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims) with the name `pravega-tier2` is configured. 
   (refer : https://github.com/pravega/pravega-operator on the steps to configure tier2 pvc.)
 
## Commands
The following commands can be used to run system tests with Pravega.

a. Run a specific system test against the latest version of `Pravega`
```
gradle --info startK8SystemTests -DimageVersion=latest 
       --tests io.pravega.test.system.PravegaTest
```
This command will deploy Pravega and related components like Zookeeper, Bookkeeper with the `latest` tag from dockerhub and run [PravegaTest](https://github.com/pravega/pravega/blob/master/test/system/src/test/java/io/pravega/test/system/PravegaTest.java) against it.

b. Run all the existing system tests against a specific version of `Pravega` residing inside a private docker repository.
```
gradle --info startK8SystemTests -DdockerRegistryUrl=private-docker-repo:8116 
       -DimagePrefix=customfix -DimageVersion=0.5.0-2066.6ba29eb
```
This command will deploy Pravega and related components from the docker repo `private-docker-repo` with version `0.5.0-2066.6ba29eb`. The docker Pravega docker images will have the tag `customfix/pravega:0.5.0-2066.6ba29eb`.
If `imagePrefix` system property is not mentioned then `pravega` is used as the default prefix.

## FAQ
1. Where can we find the test logs after the execution of the test?

The test logs can be found under `pravega/test/system/build/test-results` folder. The framework starts the download of the logs as and when the tests have started execution. The users can tail these files to get the latest logs of the test.

2. How can we download the Pravega component logs?

Pravega log collection utility [Pravega-k8-log-collector](https://github.com/pravega/pravega-tools/tree/master/pravega-k8-log-collection) can be used to download it from the cluster.