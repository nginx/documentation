---
title: Cross-namespace configuration
canonical: /nginx-ingress-controller/lts/configuration/ingress-resources/cross-namespace-configuration/
toc: true
weight: 500
f5-content-type: how-to
f5-product: NGINX Ingress Controller
---

This topic explains how to spread Ingress configuration across different namespaces in F5 NGINX Ingress Controller LTS.

You can spread the Ingress configuration for a common host across multiple Ingress resources using Mergeable Ingress resources. Such resources can belong to the *same* or *different* namespaces. This enables easier management when using a large number of paths. See the [Mergeable Ingress Resources](https://github.com/nginx/kubernetes-ingress/tree/release-2026-lts/examples/ingress-resources/mergeable-ingress-types) example in our GitHub repo.

As an alternative to Mergeable Ingress resources, you can use [VirtualServer and VirtualServerRoute resources]({{< ref "/nic/lts/configuration/virtualserver-and-virtualserverroute-resources.md" >}}) for cross-namespace configuration. See the [Cross-Namespace Configuration](https://github.com/nginx/kubernetes-ingress/tree/release-2026-lts/examples/custom-resources/cross-namespace-configuration) example in our GitHub repo.
