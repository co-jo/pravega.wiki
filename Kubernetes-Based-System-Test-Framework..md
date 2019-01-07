## Introduction

The K8s(Kubernetes) based system framework allows the user to write system tests against Pravega. The tests are run using a customized Junit test runner which ensures Pravega is deployed with the test specific configuration (specified using `@Enviroment` annotated methods) on a K8s cluster along with the [Pravega-operator](https://github.com/pravega/pravega-operator) and [Zookeeper-operator](https://github.com/pravega/zookeeper-operator). The system tests running against the deployed Pravega instance also run inside a pod on the K8s cluster, thereby simplifying running tests on remote clusters. This framework also allows users to dynamically scale the components(either Pravega components or zk instances) during the course of execution of the tests. This is specially helpful to verify and validate failover scenarios of the different components/services.


