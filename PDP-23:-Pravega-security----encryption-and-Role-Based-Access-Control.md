# Proposal for implementation of security (encryption and RBAC) for Pravega

**Status**: Under Creation

**Related issues**: 

## Motivation
Pravega is built for enterprise use from day one. Enterprises really care of security and the access control of the data. 
This document proposes an approach to implementing security for Pravega.

## Types of security
1. Encryption

a. Encryption of data at rest (Tier-2)
b. Encryption of data in flight (over network and in tier-1)

2. Role based access control
