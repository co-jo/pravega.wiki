Say, there is a new Pravega RC build and you want to quickly verify that security is working. This document lists some of the tests you should run. 

Note: We are assuming the branch/tag being tested is `v0.6.1-rc6`. Replace the appropriate version when you run tests against another branch. 

## Test #1: Verify that Pravega standalone mode cluster running from source code works with TLS and Auth enabled

### Build the Pravega code

1. Clone the repo. `$ git clone -b v0.6.1-rc6 https://github.com/pravega/pravega.git`

2. Change directory to pravega. `$ cd pravega`

3. Install the Pravega client and other libraries into the local Maven repository. `./gradlew install`

### Run the Server with TLS and Auth

1. Enable and configure TLS and auth by modifying `/path/to/pravega/config/standalone-config.properties` file. 
   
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
5. Start the Standalone mode cluster. `./gradlew startStandalone`

### Verify TLS and Auth

6. Verify that the server is responding by invoking the Controller REST API. 

   ```
   $ curl -v -u admin:1111_aaaa https://localhost:9091/v1/scopes

   ```
   

7. We'll now run 







