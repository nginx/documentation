---
title: Customize OIDC Configuration with NGINX Ingress Controller
canonical: /nginx-ingress-controller/tutorials/oidc-custom-configuration/
weight: 1800
toc: true
f5-content-type: how-to
f5-product: NGINX Ingress Controller
---

The F5 NGINX Ingress Controller implements OpenID Connect (OIDC) using the NGINX OpenID Connect Reference implementation: [nginx-openid-connect](https://github.com/nginxinc/nginx-openid-connect).

This guide will walk through how to customize and configure this default implementation.

## Prerequisites

{{< call-out class="note" >}}This guide only works with F5 NGINX Ingress Controller version 5.3.0 or above. Please make sure you are using a compatible version before proceeding.{{< /call-out >}}

{{< call-out class="note" >}}If you use F5 WAF for NGINX, keep the `app_protect_enable off;` blocks in the internal locations of `oidc.tmpl`. These blocks turn off F5 WAF for NGINX for OIDC subrequests. If your custom `oidc.tmpl` comes from an earlier NGINX Ingress Controller version, copy these blocks from the default `oidc.tmpl`.{{< /call-out >}}

This guide assumes that you have an F5 NGINX Ingress Controller deployed. If not, please follow the installation steps using either the [Manifest]({{< ref "/nic/install/manifests.md" >}}) or [Helm]({{< ref "/nic/install/helm.md" >}}) approach.

To customize the NGINX OpenID Connect Reference implementation, you will need to:

1. Create a ConfigMap containing the contents of the default `oidc.tmpl` file
2. Attach a `Volume` and `VolumeMount` to your deployment of the F5 NGINX Ingress Controller

This setup will allow the custom configuration in your ConfigMap to override the contents of the default `oidc.tmpl` file.

## Step 1 - Creating the ConfigMap

Run the below command to generate a ConfigMap with the contents of the `oidc.tmpl` file.
**NOTE** The ConfigMap must be deployed in the same `namespace` as the F5 NGINX Ingress Controller.

```console
kubectl create configmap oidc-config-map --from-literal=oidc.tmpl="$(curl -k https://raw.githubusercontent.com/nginx/kubernetes-ingress/v{{< nic-version >}}/internal/configs/version2/oidc.tmpl)"
```

Use the `kubectl describe` command to confirm the contents of the ConfigMap are correct.

```shell
kubectl describe configmap oidc-config-map
```

```yaml
Name:         oidc-config-map
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
oidc.tmpl:
----
    # Advanced configuration START
    set $internal_error_message "NGINX / OpenID Connect login failure\n";
    set $pkce_id "";
    set $idp_sid "";
    # resolver 8.8.8.8; # For DNS lookup of IdP endpoints;
    subrequest_output_buffer_size 32k; # To fit a complete tokenset response
    gunzip on; # Decompress IdP responses if necessary
    # Advanced configuration END

    ...
    # Rest of configuration file truncated
```

## Step 2 - Customizing the default configuration

Once the contents of the `oidc.tmpl` file has been added to the ConfigMap, you are free to customize the contents of this ConfigMap.
This example demonstrates adding a comment to the top of the file. The comment will be shown at the top of the `oidc.tmpl` file.
This comment will be `# >> Custom Comment for my OIDC file <<`

```shell
kubectl edit configmap oidc-config-map
```

Add the custom content:

```yaml
# Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file will be
# reopened with the relevant failures.
#
apiVersion: v1
data:
  oidc.tmpl: |2-
        # >> Custom Comment for my OIDC file <<
        # Advanced configuration START
        set $internal_error_message "NGINX / OpenID Connect login failure\n";
        set $pkce_id "";
        set $idp_sid "";
        # resolver 8.8.8.8; # For DNS lookup of IdP endpoints;
        subrequest_output_buffer_size 32k; # To fit a complete tokenset response
        gunzip on; # Decompress IdP responses if necessary
        # Advanced configuration END

        ...
        # Rest of configuration file truncated
```

{{< call-out class="important" >}}

In the next step, NGINX Ingress Controller will be deployed using this ConfigMap.

Any changes made to this ConfigMap must be made **before** deploying or updating NGINX Ingress Controller. If an update is applied to the ConfigMap after NGINX Ingress Controller is deployed, it will not be applied.

Applying any updates to the data in this ConfigMap will require NGINX Ingress Controller to be re-deployed.

{{< /call-out >}}

## Step 3 - Add Volume and VolumeMount to the Ingress Controller deployment

In this step we will add a `Volume` and `VolumeMount` to the NGINX Ingress Controller deployment.
This will allow you to mount the ConfigMap created in Step 1 and overwrite the contents of the `oidc.tmpl` file.

This document will demonstrate how to add the `Volume` and `VolumeMount` using both Manifest and HELM

### Manifest

The below configuration shows where the `Volume` and `VolumeMount` can be added to your Deployment, Daemonset, or StatefulSet file.

The `VolumeMount` must be added the `spec.template.spec.containers` section.

The `Volume` must be added the `spec.template.spec` section:

```yaml
apiVersion: apps/v1
kind: <WORKLOAD_KIND>
metadata:
  name: <NAME>
  namespace: <NAMESPACE>
spec:
  ...
  ...
  template:
    ...
    ...
    spec:
      ...
      ...
      volumes:
      - name: oidc-volume
        configMap:
          name: <CONFIG_MAP_NAME> # Must match the name of the ConfigMap
      containers:
        ...
        ...
        volumeMounts:
        - name: oidc-volume
          mountPath: /oidc.tmpl
          subPath: oidc.tmpl # Must match the name in the data filed
          readOnly: true
```

Replace the placeholders as follows:

- `<WORKLOAD_KIND>`: `Deployment`, `DaemonSet`, or `StatefulSet`, depending on how you deployed NGINX Ingress Controller
- `<NAME>`: the name of the resource
- `<NAMESPACE>`: the Kubernetes namespace where NGINX Ingress Controller is installed
- `<CONFIG_MAP_NAME>`: the name of your ConfigMap

Once the `Volume` and `VolumeMount` has been added the manifest file, apply the changes to the Ingress Controller deployment.

Confirm the `oidc.tmpl` file has been updated:

```shell
kubectl exec -it -n <NAMESPACE> <NGINX_INGRESS_POD> -- cat /oidc.tmpl
```

Replace `<NGINX_INGRESS_POD>` with the name of your NGINX Ingress Controller pod.

### Helm

Deployments using helm will need to edit their existing
Edit the NGINX Ingress Controller Deployment/DaemonSet/StatefulSet yaml to include a `Volume` and `VolumeMount`.

The `Volume` should be within the `spec.template.spec` section.

The `VolumeMount`must be added the `spec.template.spec.containers` section.

For Deployments:

```shell
kubectl edit deployments <DEPLOYMENT_NAME> -n <NAMESPACE>
```

Replace `<DEPLOYMENT_NAME>` with the name of your NGINX Ingress Controller Deployment.

For DaemonSets:

```shell
kubectl edit daemonset <DAEMONSET_NAME> -n <NAMESPACE>
```

Replace `<DAEMONSET_NAME>` with the name of your NGINX Ingress Controller DaemonSet.

For StatefulSets:

```shell
kubectl edit statefulset <STATEFULSET_NAME> -n <NAMESPACE>
```

Replace `<STATEFULSET_NAME>` with the name of your NGINX Ingress Controller StatefulSet.

```yaml
apiVersion: apps/v1
kind: <WORKLOAD_KIND>
metadata:
  name: <NAME>
  namespace: <NAMESPACE>
spec:
  ...
  ...
  template:
    ...
    ...
    spec:
      ...
      ...
      volumes:
      - name: oidc-volume
        configMap:
          name: <CONFIG_MAP_NAME> # Must match the name of the ConfigMap
      containers:
        ...
        ...
        volumeMounts:
        - name: oidc-volume
          mountPath: /oidc.tmpl
          subPath: oidc.tmpl # Must match the name in the data filed
          readOnly: true
```

Once the Deployment/DaemonSet/StatefulSet has been edited, save the file and exit.

Confirm the `oidc.tmpl` file has been updated:

```shell
kubectl exec -it -n <NAMESPACE> <NGINX_INGRESS_POD> -- cat /oidc.tmpl
```
