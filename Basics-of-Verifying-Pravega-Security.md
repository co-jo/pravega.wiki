Say, there is a new Pravega RC build and you want to quickly verify that security is working. This document lists some of the tests you should run. 

Note: We are assuming the branch/tag being tested is `v0.6.1-rc6`. Replace the appropriate version when you run tests against another branch. 

## Test #1: Verify that TLS and auth work in Pravega standalone mode cluster running from source code

1. Clone the repo.  `$ git clone -b v0.6.1-rc6 https://github.com/pravega/pravega.git`
2. Change directory to pravega. `$ cd pravega`
3. Enable and configure TLS and auth by modifying `/path/to/pravega/config/standalone-config.properties` file. 
   Enable and configure TLS: 
   ```
    
   ```







