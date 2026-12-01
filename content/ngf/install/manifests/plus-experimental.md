---
title: Use Manifests to install NGINX Gateway Fabric (experimental) with NGINX Plus
canonical: /nginx-gateway-fabric/install/manifests/plus-experimental/
description: "Install NGINX Gateway Fabric with experimental features using manifests and NGINX Plus."
linkTitle: NGINX Plus (experimental)
weight: 400
toc: true
f5-content-type: installation-guide
f5-product: F5 NGINX Gateway Fabric
f5-summary: >
  Apply Kubernetes manifests to install NGINX Gateway Fabric with NGINX Plus and experimental Gateway API features.
  Requires NGINX Plus credentials and is suited to non-Helm deployments.
f5-keywords: "NGINX Gateway Fabric, manifests, NGINX Plus, experimental, install"
f5-audience: operator
---

This page describes how to use Manifests to install NGINX Gateway Fabric (experimental) with NGINX Plus.

It explains how to install the Gateway API resources and add authentication certificates, then deploy NGINX Gateway Fabric and its custom resource definitions.

Using experimental NGINX Gateway Fabric versions allows to test API resources from upcoming releases as outlined by the [Milestone Roadmap](https://github.com/orgs/nginx/projects/10/views/5).

By following these instructions, you will finish with a functional NGINX Gateway Fabric instance for your Kubernetes cluster.

{{< call-out class="note" >}} 

To learn which Gateway API resources NGINX Gateway Fabric currently supports, view the [Gateway API Compatibility]({{< ref "/ngf/overview/gateway-api-compatibility.md" >}}) topic.

{{< /call-out >}}

## Before you begin

To complete this guide, you will need the following pre-requisites:

- An active NGINX Plus subscription (Purchased or trial)
- [A supported Kubernetes version]({{< ref "/ngf/overview/technical-specifications.md" >}})
- A functional Kubernetes cluster

## Download your JSON web token

{{< include "/ngf/installation/nginx-plus/download-jwt.md" >}}

## Create license and registry secrets

First, create the _nginx-gateway_ namespace, which is used by the Manifest files by default:

```shell
kubectl create namespace nginx-gateway
```

{{< call-out class="note" >}}

The commands in the rest of this document should be run in the same directory as your **license.jwt** file.

JWTs are sensitive information and should be stored securely. Delete them after use to prevent unauthorized access.

{{< /call-out >}}

Once you have obtained your license JWT, create a Kubernetes secret using `kubectl create`:

```shell
kubectl create  -n nginx-gateway secret generic nplus-license --from-file license.jwt
```

Then create another Kubernetes secret to allow interactions with the F5 registry:

```shell
kubectl create -n nginx-gateway secret docker-registry nginx-plus-registry-secret \
  --docker-server=private-registry.nginx.com \
  --docker-username=$(cat license.jwt) \
  --docker-password=none
```

You can verify the creation of the secrets using `kubectl get`:

```shell
kubectl get -n nginx-gateway secrets
```

{{< details summary="Example output" >}}

```text
NAME                         TYPE                             DATA   AGE
nginx-plus-registry-secret   kubernetes.io/dockerconfigjson   1      8s
nplus-license                Opaque                           1      21s
```

{{< /details >}}

## Install the Gateway API resources

{{< include "/ngf/installation/manifests/api-resources-experimental.md" >}}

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

```shell
kubectl apply -f https://raw.githubusercontent.com/nginx/nginx-gateway-fabric/v{{< version-ngf >}}/deploy/experimental-nginx-plus/deploy.yaml
```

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