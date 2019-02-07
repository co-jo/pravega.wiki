# Motivation
In the following, we had test cases failing because the certificate we used in the tests had expired:

https://github.com/pravega/pravega/issues/3345

Here we document the steps we have taken to recreate the key and trust stores so that we fix the issue. This documentation might be also useful for users looking into doing it themselves.

# The recipe

Below are the steps we have taken to create the ``standalone.truststore.jks`` and ``standalone.keystore.jks`` files. A better way of managing SSL certificates - even for standalone mode - would be to setup an internal private CA and use that to sign server certificates. It is something to consider as a future enhancement. 

First, a couple of things to note: 
* Since the existing ``cert.pem`` certificate was still a valid certificate, the same certificate and the corresponding private key ``key.pem`` were used to populate the truststore and the keystore. 
* The same``cert.pem`` file is used as the server certificate for all SSL/TLS communications, either directly or as a component of the ``.jks`` files. 
* The contents of the ``bookie.truststore.jks`` and ``bookie.keystore.jks`` are exactly the same as ``standalone.truststore.jks`` and ``standalone.keystore.jks`` files, respectively. The ``'bookie.*.jks'``files were created by copying the ``'standalone.*.jks'`` files and renaming them. 

There were two major steps in the overall process: 
1. Creating the truststore, which in turn entailed adding the existing server certificate ``cert.pem`` into ``standalone.truststore.jks`` file. 
2. Creating the keystore, which involved adding the existing private key ``key.pem`` into ``standalone.keystore.jks`` file. 

##  Creating the Truststore

|S.No.|Command|Description|
|:----:|:-------|:--------|
|1.|``openssl x509 -outform der -in cert.pem -out cert.der`` | Convert the PEM certificate file to a DER certificate file. |
|2.|``keytool -import -v -trustcacerts -alias caroot -file cert.der -keystore standalone.truststore.jks``| Create the ``standalone.truststore.jks`` truststore file and add the server certificate into it. Enter password ``1111_aaaa`` at the "Enter Keystore Password" prompt.|
|3.| ``keytool -list -v -keystore standalone.keystore.jks``| List the truststore's contents to verify everything is in order.|

## Creating the Keystore

|S.No.|Command|Description|
|:--:|:-------|:---------|
|1.| ``openssl rsa -in key.pem -out keyout.pem`` | Remove password from ``key.pem`` file. |
|2.| ``openssl pkcs12 -export -out key.pfx -inkey keyout.pem -in cert.pem -name localhost`` |  Create a PKCS12 file containing the key. Enter an appropriate export password, when prompted. |
|3.| ``keytool -importkeystore -deststorepass 1111_aaaa -destkeystore standalone.keystore.jks -srckeystore key.pfx -srcstoretype PKCS12`` | Convert the pfx file to jks file. Enter password used in the last step, when prompted. |
|4.| ``keytool -list -v -keystore standalone.keystore.jks`` | Verify the jks file.|