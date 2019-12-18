**Table of Contents:**

- [Test #1: Verify security in Pravega standalone mode cluster](#test--1--verify-security-in-pravega-standalone-mode-cluster)
- [Test #2: Verify security in distributed mode cluster using Docker Compose](#test--2--verify-security-in-distributed-mode-cluster-using-docker-compose)
- [Client-side tasks for verifying TLS and Auth](#client-side-tasks-for-verifying-tls-and-auth)
  * [Verify that REST API is Responding](#verify-that-rest-api-is-responding)
  * [Verify that Event Writes and Reads work](#verify-that-event-writes-and-reads-work)

Say, there is a new Pravega RC build and you want to quickly verify that security is working. This document lists some of the tests you should run. 

Note: We are assuming the branch/tag being tested is `v0.6.1-rc6`. Replace it with the appropriate version when running the commands mentioned in these tests when you run them against another branch. 

## Test #1: Verify security in Pravega standalone mode cluster 

The goal of this test is to verify TLS and auth in Pravega standalone mode cluster. In this example, we run Pravega from the source code, but you can also use the release distribution. 

1. Clone the repo. `$ git clone -b v0.6.1-rc6 https://github.com/pravega/pravega.git`

2. Change directory to pravega. `$ cd pravega`

3. Enable and configure TLS and auth by modifying `/path/to/pravega/config/standalone-config.properties` file. 
   
   ```
   # Enable and configure Auth: 
   singlenode.enableAuth=true
   singlenode.userName=admin
   singlenode.passwd=1111_aaaa
   singlenode.passwdFile=../config/passwd

   # Enable and configure TLS: 
   singlenode.enableTls=true
   singlenode.keyFile=../config/server-key.key
   singlenode.certFile=../config/server-cert.crt
   singlenode.keyStoreJKS=../config/server.keystore.jks
   singlenode.keyStoreJKSPasswordFile=../config/server.keystore.jks.passwd
   singlenode.trustStoreJKS=../config/client.truststore.jks
   ```
4. Start the Standalone mode cluster. `./gradlew startStandalone`

5. Now, run [client side tasks for verifying TLS and Auth](https://github.com/pravega/pravega/wiki/Basics-of-Verifying-Pravega-Security#client-side-tasks-for-verifying-tls-and-auth).

## Test #2: Verify security in distributed mode cluster using Docker Compose

1. Build pravega/pravega and pravega/bookkeeper Docker images locally from source code. 
   ```
   $ git clone -b v0.6.1-rc6 https://github.com/pravega/pravega.git
   
   $ cd pravega

   $ sudo ./gradlew docker
   ```

2. Ensure that the `pravega/pravega:latest` and `pravega/bookkeeper:latest` images point to the newly created images, by inspecting the images manually using: `$ sudo docker images`.

3. Prepare a Docker Compose application deployment file. 

4. Launch a cluster using steps described [here](https://github.com/pravega/pravega/tree/master/docker/compose). 

5. Now, run [client side tasks for verifying TLS and Auth](https://github.com/pravega/pravega/wiki/Basics-of-Verifying-Pravega-Security#client-side-tasks-for-verifying-tls-and-auth).

## Client-side tasks for verifying TLS and Auth

### Verify that REST API is Responding

1. Verify that the server is responding by invoking the Controller REST API. The endpoint `/v1/scopes` should list the `_system` scope. 

   ```
   $ curl -v -k -u admin:1111_aaaa https://localhost:9091/v1/scopes
   Expected response: 
   ...
   ...
   < HTTP/1.1 200 OK
   < Content-Type: application/json
   < Content-Length: 36
   <
   * Connection #0 to host localhost left intact
   {"scopes":[{"scopeName":"_system"}]}
   ```
*Now, we'll run a Pravega event writer and reader application to verify that the system is working properly.* 

### Verify that Event Writes and Reads work

1. Install the Pravega client and other libraries into the local Maven repository. 

   `/path/to/pravega $./gradlew install`

2. Note the Pravega client version. `$ ls -lrt ~/.m2/repository/io/pravega/pravega-client`. Say, the most recent version built from the last step is `0.6.1`. 

3. Clone the Pravega samples repo. 

   Note: We are using the branch `r0.6` here as the server is of a similar branch. Replace it with an appropriate version, depending on the version you are trying to verify. 

   ```
   $ git clone -b r0.6 https://github.com/pravega/pravega-samples.git
   ```

4. Change directory: `$ cd pravega-samples`

5. Modify the `pravegaVersion` in `gradle.properties`. (We noted version `0.6.1` in the current version, earlier in this document.)

6. Build Pravega samples. 
   ```
   $ ./gradlew clean installDist
   ```

7. Change directory. 
   ```
   $ cd pravega-samples/pravega-client-examples/build/install/pravega-client-examples/bin`
   ```
8. Run the writer: 
   ```
   $ bin/secureWriter -scope "myScope" -stream "myStream" -uri "tls://localhost:9090" -routingkey "myKey" -message "hello world!"  -truststore "/path/to/pravega/forked/batchclient-tokenprov/pravega/config/server-cert.crt" -username "admin" -password "1111_aaaa"

   Expected output:

   Done creating client config.
   Done creating a stream manager.
   Done creating a scope with the specified name: [myScope].
   Done creating a stream configuration.
   Done creating a stream with the specified name: [myStream] and stream configuration.
   Done creating a client factory with the specified scope and client config.
   Done creating a writer.
   Done writing an event: [hello world!].
   All done with writing! Exiting...
   ```

9. Run the reader:
   ```
   $ bin/secureReader -scope "myScope" -stream "myStream" -uri "tls://localhost:9090" -truststore "/path/to/pravega/forked/batchclient-tokenprov/pravega/config/server-cert.crt" -username "admin" -password "1111_aaaa"	

   Expected output:

   Done creating a client config.
   Done creating a reader group config with specified scope: [myScope] and stream name: [myStream].
   Done creating a reader group with specified name  and config.
   Done creating a client factory with the specified scope and client config.
   Done creating a reader.
   Done reading an event: [hello world!].
   All done with reading! Exiting...
   ```