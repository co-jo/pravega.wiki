# Verifying Segment Store TLS Reload in Kubernetes clusters

## Overview

It's easy to verify TLS reload using Pravega standalone - just replace the segment store certificates with new ones. That feature was built as part of pull request [3966 - Segment store TLS reload upon certificate refresh](https://github.com/pravega/pravega/pull/3966)

How do you verify TLS reload in Kubernetes (K8S) clusters? Since we use K8S secrets to deploy the certificates in these clusters, you can't just replace the files or change their timestamps using the `touch` command. The steps below explain how to do it. 

## Setting up a Pravega cluster for dynamic TLS Certificate reloading

### Step 1: Deploy Cert Manager

```
# Install the cert-manager CRDs. We must do this before installing the Helm
# chart in the next step for `release-0.9` of cert-manager:
kubectl apply -f https://raw.githubusercontent.com/jetstack/cert-manager/release-0.9/deploy/manifests/00-crds.yaml

# Create the namespace for cert-manager
kubectl create namespace cert-manager

# Label the cert-manager namespace to disable resource validation
kubectl label namespace cert-manager certmanager.k8s.io/disable-validation=true

## Add the Jetstack Helm repository
helm repo add jetstack https://charts.jetstack.io

## Updating the repo just incase it already existed
helm repo update

## Install the cert-manager helm chart
helm install \
  --name cert-manager \
  --namespace cert-manager \
  --version v0.9.0 \
  jetstack/cert-manager

```

### Step 2: Setup the issuer

References: 
* https://cert-manager.io/docs/configuration/ca/

Here, we'll use an existing CA as the issuer in Cert Manager. 

1. Create a secret using the CA certificate and key.
   ```
   kubectl create secret tls ca-key-pair `
       --cert=ca.crt \
       --key=ca.key \
       --namespace=default
   ```
2. Verify that the secret is created properly. 
   ```
   kubectl get secret ca-key-pair
   kubectl describe secret ca-key-pair
   ```
3. Create an issuer configuration file (`issuer.yaml` file) using the `ca-key-pair` secret.

  ```yaml
  apiVersion: certmanager.k8s.io/v1alpha1
  kind: Issuer
  metadata:
    name: ca-issuer
    namespace: default
  spec:
    ca:
      secretName: ca-key-pair 
  ```



. Before you deploy a Pravega cluster, 

1. Prepare a manifest with a Pravega configuration that has TLS and Auth on. In addition, add this property:
   ```
   # New config property (since 0.8.x)
   pravegaservice.security.tls.certificate.autoReload.enable

   # or, alternatively old config property (for older versions than 0.8.x)
   pravegaservice.enableTlsReload=true 
   ```
2. Deploy the Pravega cluster. 
3. 

