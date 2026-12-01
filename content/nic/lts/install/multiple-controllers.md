---
title: Run multiple NGINX Ingress Controller LTSs
canonical: /nginx-ingress-controller/lts/install/multiple-controllers/
toc: true
weight: 800
f5-content-type: how-to
f5-product: NGINX Ingress Controller
---

This document describes how to run multiple F5 NGINX Ingress Controller LTS instances.

It explains the following topics:

- Ingress class concept.
- How to run NGINX Ingress Controller LTS in the same cluster with another Ingress Controller and prevent conflicts between them
- How to run multiple NGINX Ingress Controller LTSs.

{{< call-out "note" >}} This document refers to [Ingress]({{< ref "/nic/lts/configuration/ingress-resources/basic-configuration.md" >}}), [VirtualServer]({{< ref "/nic/lts/configuration/virtualserver-and-virtualserverroute-resources.md#virtualserver-specification" >}}), [VirtualServerRoute]({{< ref "/nic/lts/configuration/virtualserver-and-virtualserverroute-resources.md#virtualserverroute-specification" >}}), and [TransportServer]({{< ref "/nic/lts/configuration/transportserver-resource.md" >}}) resources as "configuration resources".{{< /call-out >}}

## Ingress class

The [IngressClass](https://kubernetes.io/docs/concepts/services-networking/ingress/#ingress-class) resource allows for multiple Ingress Controller to operate in the same cluster. It also allow developers to select which Ingress Controller implementation to use for their Ingress resource.
The IngressClass has the following characteristics:

- Every Ingress Controller must only handle Ingress resources for its particular class.
- Ingress resources need to have the `ingressClassName` field set to the value of the class of the Ingress Controller the user wants to use.
- VirtualServer, VirtualServerRoute, Policy, and TransportServer resources need to have the `ingressClassName` field set to the value of the class of the Ingress Controller the user wants to use.

### Configuring Ingress class

The default Ingress class of NGINX Ingress Controller LTS is `nginx`, which means that it only handles configuration resources with the Ingress class set to `nginx`. You can customize the class through the `-ingress-class` command-line argument.

{{< call-out "note" >}} 

If the class of an Ingress resource is not set, Kubernetes will set it to the class of the default Ingress Controller. To make the Ingress Controller the default one, the `ingressclass.kubernetes.io/is-default-class` property must be set on the IngressClass resource. To learn more, see Step 3 *Create an IngressClass resource* of the [Create Common Resources]({{< ref "/nic/lts/install/manifests.md#create-common-resources" >}}) section.

For VirtualServer, VirtualServerRoute, Policy and TransportServer resources, NGINX Ingress Controller LTS will always handle resources with an empty class.

{{< /call-out >}}

## Run NGINX Ingress Controller LTS and another Ingress Controller

It is possible to run NGINX Ingress Controller LTS and an Ingress Controller for another load balancer in the same cluster. This is often the case if you create your cluster through a cloud provider's managed Kubernetes service that by default might include the Ingress Controller for the HTTP load balancer of the cloud provider, and you want to use NGINX Ingress Controller LTS.

To make sure that NGINX Ingress Controller LTS handles specific configuration resources, update those resources with the class set to the value that is configured in NGINX Ingress Controller LTS. By default, this is `nginx`.

## Run multiple NGINX Ingress Controller LTSs

When running NGINX Ingress Controller LTS, you have the following options with regards to which configuration resources it handles:

- Cluster-wide Ingress Controller (default): NGINX Ingress Controller LTS handles configuration resources created in any namespace of the cluster. As NGINX is a high-performance load balancer capable of serving many applications at the same time, this option is used by default in our installation manifests and Helm chart.
- Defined-namespace Ingress Controller: You can configure the Ingress Controller to handle configuration resources only from particular namespaces, which is controlled through the `-watch-namespace` command-line argument. This can be useful if you want to use different NGINX Ingress Controller LTSs for different applications, both in terms of isolation and/or operation.
- Ingress Controller for Specific Ingress Class: This option works in conjunction with either of the options above. You can further customize which configuration resources are handled by the Ingress Controller by configuring the class of the Ingress Controller and using that class in your configuration resources. The [Configuring Ingress Class](#configuring-ingress-class) section above explains where.

These options allow you to run multiple NGINX Ingress Controller LTSs, each handling a different set of configuration resources.

{{< call-out "note" >}}

There is a reference available for all [Command-line arguments]({{< ref "/nic/lts/configuration/global-configuration/command-line-arguments" >}})

Every command-line argument is also available as a parameter for the [Helm chart]({{< ref "/nic/lts/install/helm/parameters.md" >}})

{{< /call-out >}}
