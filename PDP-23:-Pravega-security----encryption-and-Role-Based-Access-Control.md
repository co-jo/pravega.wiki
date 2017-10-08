# Proposal for implementation of security (encryption and RBAC) for Pravega

**Status**: Under Creation

**Related issues**: 

## Motivation
Pravega is built for enterprise use from day one. Enterprises really care of security and the access control of the data. 
This document proposes an approach to implementing security for Pravega.

## Aspects of security
### 1. Encryption

#### a. Encryption of data at rest (Tier-2)
All the tier-2 used have mechanism using which encryption and access control can be enabled. For a secure deployment, Pravega should use these mechanisms. The configuration and credentials for doing this should be passed on to Pravega deployment in a secure manner.

#### b. Encryption of data in flight (over network and in tier-1)
##### 1. All the nodes should authenticate to each other using X.509 certificates
##### 2. Traffic between the nodes should be encrypted using SSL/TLS

#### c. Communication between different components need to be secured
1. Communication between BK and ZK
2. Communication between Pravega segmentstore and ZK
3. Communication between Pravega controller and Pravega Segmentstore
4. Communication between Pravega segmentstore and ZK

### 2. Role based access control
