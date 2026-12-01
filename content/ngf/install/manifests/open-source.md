---
title: Use Manifests to install NGINX Gateway Fabric with NGINX Open Source
canonical: /nginx-gateway-fabric/install/manifests/open-source/
description: "Install NGINX Gateway Fabric with NGINX Open Source using Kubernetes manifests."
linkTitle: NGINX Open Source
weight: 100
toc: true
f5-content-type: installation-guide
f5-product: F5 NGINX Gateway Fabric
f5-summary: >
  Apply Kubernetes manifests to install NGINX Gateway Fabric with the NGINX Open Source data plane.
  Use this when you prefer declarative YAML over Helm.
f5-keywords: "NGINX Gateway Fabric, manifests, NGINX Open Source, install, YAML"
f5-audience: operator
---

This page describes how to use Manifests to install NGINX Gateway Fabric with NGINX Open Source.

It explains how to install the Gateway API resources and add authentication certificates, then deploy NGINX Gateway Fabric and its custom resource definitions.

By following these instructions, you will finish with a functional NGINX Gateway Fabric instance for your Kubernetes cluster.

{{< call-out class="note" >}} 

To learn which Gateway API resources NGINX Gateway Fabric currently supports, view the [Gateway API Compatibility]({{< ref "/ngf/overview/gateway-api-compatibility.md" >}}) topic. 

To install an experimental NGINX Gateway Fabric version view the [Use Manifests to install NGINX Gateway Fabric (experimental) with NGINX Open Source]({{< ref "/ngf/install/manifests/open-source-experimental.md" >}}) topic.

{{< /call-out >}}

## Before you begin

To complete this guide, you will need the following pre-requisites:

- [A supported Kubernetes version]({{< ref "/ngf/overview/technical-specifications.md" >}})
- A functional Kubernetes cluster

## Install the Gateway API resources

{{< include "/ngf/installation/manifests/api-resources.md" >}}

You should also create the _nginx-gateway_ namespace, which is used by the Manifest files by default:

```shell
kubectl create namespace nginx-gateway
```

## Install cert-manager

{{< include "ngf/deploy-cert-manager.md" >}}

## Add certificates for secure authentication

{{< include "/ngf/installation/manifests/secure-certificates.md" >}}

## Deploy the custom resource definitions

{{< include "/ngf/installation/manifests/crds.md" >}}

## Deploy NGINX Gateway Fabric

By default, NGINX Gateway Fabric is installed in the **nginx-gateway** namespace.

If you want to deploy it in another namespace, you must modify the Manifest files.

{{< call-out class="note" >}} By default, NGINX Gateway Fabric watches all namespaces. To limit the namespaces that it watches, add `--watch-namespaces=x,y,z` to the Deployment arguments, specifying the names of your namespaces. {{< /call-out >}}

Your next step is dependent on how you intend to expose NGINX Gateway Fabric:

{{< tabs name="install-manifests" >}}

{{% tab name="Default" %}}

To deploy NGINX Gateway Fabric with NGINX Open Source, use this `kubectl` command:

```shell
kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v{{< version-ngf >}}/deploy/default/deploy.yaml
```

{{% /tab %}}

{{% tab name="AWS NLB" %}}

To deploy NGINX Gateway Fabric with NGINX Open Source, use this `kubectl` command:

```shell
kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v{{< version-ngf >}}/deploy/default/deploy.yaml
```

To set up an AWS Network Load Balancer service, add these annotations to your Gateway infrastructure field:

```yaml
spec:
  infrastructure:
    annotations:
      service.beta.kubernetes.io/aws-load-balancer-type: "external"
      service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: "ip"
      service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
```

{{% /tab %}}

{{% tab name="Azure" %}}

To deploy NGINX Gateway Fabric with NGINX Open Source and `nodeSelector`, use this `kubectl` command:

```shell
kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v{{< version-ngf >}}/deploy/azure/deploy.yaml
```

{{% /tab %}}

{{% tab name="NodePort "%}}

To deploy NGINX Gateway Fabric with NGINX Open Source and a `NodePort` service, use this `kubectl` command:

```shell
kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v{{< version-ngf >}}/deploy/nodeport/deploy.yaml
```

{{% /tab %}}

{{% tab name="OpenShift "%}}

To deploy NGINX Gateway Fabric with NGINX Open Source on OpenShift, use this `kubectl` command:

```shell
kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v{{< version-ngf >}}/deploy/openshift/deploy.yaml
```

{{% /tab %}}

{{< /tabs >}}

{{< details summary="Example output" >}}

```text
namespace/nginx-gateway configured
serviceaccount/nginx-gateway created
serviceaccount/nginx-gateway-cert-generator created
role.rbac.authorization.k8s.io/nginx-gateway-cert-generator created
clusterrole.rbac.authorization.k8s.io/nginx-gateway created
rolebinding.rbac.authorization.k8s.io/nginx-gateway-cert-generator created
clusterrolebinding.rbac.authorization.k8s.io/nginx-gateway created
service/nginx-gateway created
deployment.apps/nginx-gateway created
job.batch/nginx-gateway-cert-generator created
gatewayclass.gateway.networking.k8s.io/nginx created
nginxgateway.gateway.nginx.org/nginx-gateway-config created
nginxproxy.gateway.nginx.org/nginx-gateway-proxy-config created
```

{{< /details >}}

## Verify the deployment

{{< include "/ngf/installation/manifests/verify-deployment.md" >}}

## Access NGINX Gateway Fabric

{{< include "/ngf/installation/expose-nginx-gateway-fabric.md" >}}

## Next steps

{{< include "/ngf/installation/next-steps.md" >}}