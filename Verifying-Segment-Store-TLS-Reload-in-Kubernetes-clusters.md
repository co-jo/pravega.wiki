# Verifying Segment Store TLS Reload in Kubernetes clusters

## Overview

It's easy to verify TLS reload using Pravega standalone - just replace the segment store certificates with new ones. That feature was built as part of pull request [3966 - Segment store TLS reload upon certificate refresh](https://github.com/pravega/pravega/pull/3966)

How do you verify TLS reload in Kubernetes (K8S) clusters? Since we use K8S secrets to deploy the certificates in these clusters, you can't just replace the files or change their timestamps using the `touch` command. The steps below explain how to do it. 


