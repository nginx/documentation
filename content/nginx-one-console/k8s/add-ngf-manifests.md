---
title: Connect NGINX Gateway Fabric with Manifests
canonical: /nginx-one-console/k8s/add-ngf-manifests/
toc: true
weight: 300
f5-content-type: how-to
f5-product: NGINX One Console
---

This document explains how to connect F5 NGINX Gateway Fabric to F5 NGINX One Console with Manifests.
Connecting NGINX Gateway Fabric to NGINX One Console enables centralized monitoring of all controller instances.

Once connected, you'll see a **read-only** configuration of NGINX Gateway Fabric. For each instance, you can review:

- Read-only configuration file
- Unmanaged SSL/TLS certificates for Control Planes

## Before you begin

Log in to NGINX One Console. If you need more information, review our [Get started guide]({{< ref "/nginx-one-console/getting-started.md#before-you-begin" >}}).

{{< include "/ngf/installation/install-manifests-prereqs.md" >}}

### Create a data plane key

{{< include "/nginx-one-console/how-to/generate-data-plane-key.md" >}}

### Create a Kubernetes secret with the data plane key

{{< include "/nginx-one-console/how-to/k8s-secret-dp-key.md" >}}

## Install Gateway API resources
<!-- Corresponds to step 2 in the UX -->
{{< include "/ngf/installation/install-gateway-api-resources.md" >}}

## Deploy NGINX Gateway Fabric CRDs
<!-- Corresponds to step 3 in the UX -->

{{< include "/ngf/installation/deploy-ngf-crds.md" >}}

## Deploy NGINX Gateway Fabric

Specify the data plane key Secret name in the `--nginx-one-dataplane-key-secret` command-line argument of the nginx-gateway container.

{{< include "/ngf/installation/deploy-ngf-manifests.md" >}}

## Deploy a Gateway

Now that the control plane is installed, you need to create a Gateway, which will provision NGINX and NGINX Agent. For example:

```yaml
kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gateway
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    port: 80
    protocol: HTTP
EOF
```

An NGINX Deployment will be created in the `default` namespace (same namespace as the Gateway). Once `Running`, it should report to the NGINX One Console.

## Verify a connection to NGINX One Console

{{< include "/nginx-one-console/how-to/verify-connection.md" >}}

## Troubleshooting

{{< include "/nginx-one-console/how-to/ngf-troubleshooting.md" >}}

## References

For more details, see:

- [Install NGINX Gateway Fabric with Manifests]({{< ref "/ngf/install/manifests.md" >}})

