---
title: Use Helm to uninstall NGINX Ingress Controller LTS
canonical: /nginx-ingress-controller/lts/install/helm/uninstall/
linkTitle: Uninstall
toc: true
weight: 400
f5-content-type: how-to
f5-product: NGINX Ingress Controller
---

This page describes how to use Helm to uninstall F5 NGINX Ingress Controller LTS.

It explains how to remove the chart, then remove the custom resource definitions (CRDs).

By following these instructions, you will remove NGINX Ingress Controller LTS from your Kubernetes cluster.

## Remove the Helm chart

To uninstall NGINX Ingress Controller LTS, you must first remove the chart.

To remove a release named **\<my-release\>**, use the following command:

```shell
helm uninstall <RELEASE_NAME>
```

Replace `<RELEASE_NAME>` with the name of your Helm release.

The command removes all the Kubernetes components associated with the release, then deletes the release itself.

## Remove the CRDs

After removing the release, pull the chart sources:

```shell
helm pull oci://ghcr.io/nginx/charts/nginx-ingress --untar --version {{< nic-lts-helm-version >}}
```

{{< call-out "warning" >}} 

The next command will delete all corresponding custom resources in your cluster across all namespaces. 

Before using it, check there are no custom resources that you want to keep, and that there are no other NGINX Ingress Controller LTS instances running in the cluster.

{{< /call-out >}}

Then use _kubectl_ to delete the CRDs:

```shell
kubectl delete -f crds/
```

{{< details summary="Example output" >}}

```text
customresourcedefinition.apiextensions.k8s.io "aplogconfs.appprotect.f5.com" deleted
customresourcedefinition.apiextensions.k8s.io "appolicies.appprotect.f5.com" deleted
customresourcedefinition.apiextensions.k8s.io "apusersigs.appprotect.f5.com" deleted
customresourcedefinition.apiextensions.k8s.io "apdoslogconfs.appprotectdos.f5.com" deleted
customresourcedefinition.apiextensions.k8s.io "apdospolicies.appprotectdos.f5.com" deleted
customresourcedefinition.apiextensions.k8s.io "dosprotectedresources.appprotectdos.f5.com" deleted
customresourcedefinition.apiextensions.k8s.io "dnsendpoints.externaldns.nginx.org" deleted
customresourcedefinition.apiextensions.k8s.io "globalconfigurations.k8s.nginx.org" deleted
customresourcedefinition.apiextensions.k8s.io "policies.k8s.nginx.org" deleted
customresourcedefinition.apiextensions.k8s.io "transportservers.k8s.nginx.org" deleted
customresourcedefinition.apiextensions.k8s.io "virtualserverroutes.k8s.nginx.org" deleted
customresourcedefinition.apiextensions.k8s.io "virtualservers.k8s.nginx.org" deleted
```

{{< /details >}}

{{< call-out "caution" "Shared resource versions">}}

If you run multiple NGINX Ingress Controller LTS releases in your cluster with custom resources enabled, every release will share a single version of the CRDs.

When uninstalling a release, ensure that you don’t remove the CRDs until there are no other NGINX Ingress Controller LTS releases running in the cluster.

The [Run multiple NGINX Ingress Controller LTSs]({{< ref "/nic/lts/install/multiple-controllers.md" >}}) topic has more details.

{{< /call-out >}}

## Remove secrets

{{< include "/k8s/delete-license-registry-secrets.md" >}}