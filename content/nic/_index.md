---
# The title is the product name
title: F5 NGINX Ingress Controller
# The URL is the base of the deployed path, becoming "docs.nginx.com/<url>/<other-pages>"
url: /nginx-ingress-controller/
canonical: /nginx-ingress-controller/
# The cascade directive applies its nested parameters down the page tree until overwritten
cascade:
  # The logo file is resolved from the theme, in the folder /static/images/icons/
  logo: NGINX-Ingress-Controller-product-icon.svg
# The subtitle displays directly underneath the heading of a given page
f5-subtitle:
# Indicates that this is a custom landing page
f5-landing-page: true
# Types have a 1:1 relationship with Hugo archetypes, so you shouldn't need to change this
f5-content-type: landing-page
# Intended for internal catalogue and search, case sensitive:
# Agent, N4Azure, NIC, NIM, NGF, NAP-DOS, NAP-WAF, NGINX One, NGINX+, Solutions, Unit
f5-product: NGINX Ingress Controller
---

## About

NGINX Ingress Controller is an [Ingress Controller]({{< ref "/glossary/#k8s-ingress-controller">}}) implementation for NGINX that can load balance Websocket, gRPC, TCP and UDP applications.

It supports standard [Ingress]({{< ref "/glossary/#k8s-ingress-controller">}}) features such as content-based routing and TLS/SSL termination. Several NGINX and NGINX Plus features are available as extensions to Ingress resources through [Annotations]({{< ref "/nic/configuration/ingress-resources/advanced-configuration-with-annotations">}}) and the [ConfigMap]({{< ref "/nic/configuration/global-configuration/configmap-resource">}}) resource.

## Featured content

{{<card-section showAsCards="true" isFeaturedSection="true">}}
  {{<card title="Install NGINX Ingress Controller with Helm" titleUrl="/nginx-ingress-controller/install/helm">}}
    Use Helm to deploy and configure a NGINX Ingress Controller cluster
  {{</card>}}
  {{<card title="Migrate from Ingress-NGINX Controller" titleUrl="/nginx-ingress-controller/install/migrate-ingress-nginx">}}
    Replace an Ingress-NGINX cluster with NGINX Ingress Controller
  {{</card>}}
  {{<card title="Changelog" titleUrl="/nginx-ingress-controller/changelog">}}
    Review the changes from the latest NGINX Ingress Controller releases
  {{</card>}}
{{</card-section>}}