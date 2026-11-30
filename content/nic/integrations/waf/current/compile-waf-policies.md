---
title: Compile policy bundles with NGINX Instance Manager
linkTitle: "Local bundles with NGINX Instance Manager"
description: Use the NGINX Instance Manager API to compile an F5 WAF for NGINX policy bundle, then copy it to NGINX Ingress Controller as a local bundle.
weight: 600
toc: true
f5-content-type: how-to
f5-product: F5 NGINX Ingress Controller
aliases:
  - /nginx-ingress-controller/integrations/app-protect-waf-v5/compile-waf-policies/
---

**Applies to:** Current F5 WAF for NGINX integration, bundle-based (local bundles)

## Overview

This guide describes how to use F5 NGINX Instance Manager to compile F5 WAF for NGINX Policies for use with NGINX Ingress Controller.

F5 WAF for NGINX uses policies to configure which security features are set. When these policies are changed, they need to be compiled so that the engine can begin to use them. Compiling policies can take a large amount of time and resources. You can do this with the NGINX Instance Manager. This reduces the impact on a NGINX Ingress Controller deployment.

By using NGINX Instance Manager to compile WAF policies, the policy bundle can also be used immediately by NGINX Ingress Controller without reloading.

{{< call-out class="tip" >}} NGINX Ingress Controller can fetch compiled bundles directly from NGINX Instance Manager or NGINX One Console without the manual download and upload steps described on this page. See [Fetch policy bundles from a remote source]({{< ref "/nic/integrations/waf/current/bundle-sources.md" >}}) for details on automated bundle fetching with optional polling for updates. {{< /call-out >}}

The following steps describe how to use the NGINX Instance Manager API to create a new security policy, compile a bundle, then add it to NGINX Ingress Controller.

## Before you begin

- A working [NGINX Instance Manager]({{< ref "/nim/deploy/" >}}) instance.
- An [NGINX Instance Manager user]({{< ref "/nim/admin-guide/rbac/overview-rbac.md" >}}) for API requests.
- An NGINX Ingress Controller [deployment with F5 WAF for NGINX]({{< ref "/nic/integrations/waf/current/installation.md" >}}).

## Create a new security policy

{{< call-out class="tip" >}} You can skip this step if you intend to use an existing security policy. {{< /call-out >}}

Create a [new security policy]({{< ref "/nim/waf-integration/policies-and-logs/policies/create-policy.md" >}}) using the API: this will require the use of a tool such as [`curl`](https://curl.se/) or [Postman](https://www.postman.com/)

Create the file `simple-policy.json` with the contents below:

```json
{
  "metadata": {
    "name": "Nginxbundletest",
    "displayName": "Nginxbundletest",
    "description": "Ignore cross-site scripting is a security policy that intentionally ignores cross site scripting."
  },
  "content": "ewoJInBvbGljeSI6IHsKCQkibmFtZSI6ICJzaW1wbGUtYmxvY2tpbmctcG9saWN5IiwKCQkic2lnbmF0dXJlcyI6IFsKCQkJewoJCQkJInNpZ25hdHVyZUlkIjogMjAwMDAxODM0LAoJCQkJImVuYWJsZWQiOiBmYWxzZQoJCQl9CgkJXSwKCQkidGVtcGxhdGUiOiB7CgkJCSJuYW1lIjogIlBPTElDWV9URU1QTEFURV9OR0lOWF9CQVNFIgoJCX0sCgkJImFwcGxpY2F0aW9uTGFuZ3VhZ2UiOiAidXRmLTgiLAoJCSJlbmZvcmNlbWVudE1vZGUiOiAiYmxvY2tpbmciCgl9Cn0="
}
```

{{< call-out class="warning" >}} The `content` value must be base64 encoded or you will encounter an error. {{< /call-out >}}

Upload the policy JSON files with the API, which is the same method to create the bundle later.

In the same directory you created `simple-policy.json`, create a POST request for NGINX Instance Manager using the API.

```shell
curl -X POST https://{{NMS_FQDN}}/api/platform/v1/security/policies \
    -H "Authorization: Bearer <ACCESS_TOKEN>" \
    -H "Content-Type: application/json" \
    -d @simple-policy.json
```

Replace `<ACCESS_TOKEN>` with your access token.

You should receive an API response similar to the following output, indicating the policy has been successfully created.

```json
{
    "metadata": {
        "created": "2024-06-12T20:28:08.152171922Z",
        "description": "Ignore cross-site scripting is a security policy that intentionally ignores cross site scripting.",
        "displayName": "Nginxbundletest",
        "externalId": "",
        "externalIdType": "",
        "modified": "2024-06-12T20:28:08.152171922Z",
        "name": "Nginxbundletest",
        "revisionTimestamp": "2024-06-12T20:28:08.152171922Z",
        "uid": "6af9f261-658b-4be1-b07a-cebd83e917a1"
    },
    "selfLink": {
        "rel": "/api/platform/v1/security/policies/6af9f261-658b-4be1-b07a-cebd83e917a1"
    }
}
```

{{< call-out class="important" >}}

Take note of the *uid* field: `"uid": "6af9f261-658b-4be1-b07a-cebd83e917a1"`
It is one of two unique IDs we will use to download the bundle: it will be referenced as *policy-UID*.

{{< /call-out >}}

---

## Create a new security bundle

Once you have created (Or selected) a security policy, [create a security bundle]({{< ref "/nim/waf-integration/policies-and-logs/bundles/create-bundle.md" >}}) using the API. The version in the bundle you create **must** match the WAF compiler version you intend to use.

You can check which version is installed in NGINX Instance Manager by checking the operating system packages. If the wrong version is noted in the JSON payload, you will receive an error similar to below:

```text
{"code":13018,"message":"Error compiling the security policy set: One or more of the specified compiler versions does not exist. Check the compiler versions, then try again."}
```

Create the file `security-policy-bundles.json`:

```json
{
  "bundles": [
    {
      "appProtectWAFVersion": "{{< appprotect-compiler-version >}}",
      "policyName": "Nginxbundletest",
      "policyUID": "",
      "attackSignatureVersionDateTime": "latest",
      "threatCampaignVersionDateTime": "latest"
    }
  ]
}
```

The *policyUID* value is left blank, as it is generated as part of the creating the bundle.

Send a POST request to create the bundle through the API:

```shell
curl -X POST https://{{NMS_FQDN}}/api/platform/v1/security/policies/bundles \
    -H "Authorization: Bearer <ACCESS_TOKEN>" \
    -H "Content-Type: application/json" \
    -d @security-policy-bundles.json
```

You should receive a response similar to the following:

```json
{
    "items": [
        {
            "compilationStatus": {
                "message": "",
                "status": "compiling"
            },
            "content": "",
            "metadata": {
                "appProtectWAFVersion": "{{< appprotect-compiler-version >}}",
                "attackSignatureVersionDateTime": "2024.02.21",
                "created": "2024-06-12T13:28:20.023775785-07:00",
                "modified": "2024-06-12T13:28:20.023775785-07:00",
                "policyName": "Nginxbundletest",
                "policyUID": "6af9f261-658b-4be1-b07a-cebd83e917a1",
                "threatCampaignVersionDateTime": "2024.02.25",
                "uid": "cbdf9577-6d81-43d6-8ce1-2e3d4714e8b5"
            }
        }
    ]
}
```

You can use the API to list the security bundles, verifying the new addition:

```shell
curl --location 'https://127.0.0.1/api/platform/v1/security/policies/bundles' \
-H "Authorization: Bearer <ACCESS_TOKEN>"
```

```json
{
    "items": [
        {
            "compilationStatus": {
                "message": "",
                "status": "compiled"
            },
            "content": "",
            "metadata": {
                "appProtectWAFVersion": "{{< appprotect-compiler-version >}}",
                "attackSignatureVersionDateTime": "2024.02.21",
                "created": "2024-06-13T09:09:10.809-07:00",
                "modified": "2024-06-13T09:09:20-07:00",
                "policyName": "Nginxbundletest",
                "policyUID": "ec8681eb-1e25-4b71-93bd-b91f67c5ac99",
                "threatCampaignVersionDateTime": "2024.02.25",
                "uid": "de08b324-99d8-4155-b2eb-fe687b21034e"
            }
        }
    ]
}
```

{{< call-out class="important" >}}

Take note of the *uid* field: `"uid": "de08b324-99d8-4155-b2eb-fe687b21034e"`

It is one of two unique IDs we will use to download the bundle: it will be referenced as *bundle-UID*.

{{< /call-out >}}

---

## Download the security policy bundle

Use a GET request to download the security bundle using the policy and bundle IDs:

```shell
curl -X GET "https://{NMS_FQDN}/api/platform/v1/security/policies/{policy_uid}/bundles/{bundle_uid}" -H "Authorization: Bearer <ACCESS_TOKEN>" | jq -r '.content' | base64 -d > security-policy-bundle.tgz
```

Replace `{policy_uid}` with the unique identifier (UID) of the policy and `{bundle_uid}` with the unique identifier (UID) of the policy bundle.

This GET request uses the policy and bundle IDs from the previous examples:

```shell
curl -X GET -k 'https://127.0.0.1/api/platform/v1/security/policies/6af9f261-658b-4be1-b07a-cebd83e917a1/bundles/de08b324-99d8-4155-b2eb-fe687b21034e' \
    -H "Authorization: Basic <AUTH_TOKEN>" \
     | jq -r '.content' | base64 -d > security-policy-bundle.tgz
```

Replace `<AUTH_TOKEN>` with your authentication token.

## Download the security log bundle

Use a GET request to download the `secops_dashboard` security log bundle.  The security log bundle adjusts the format of the policy events to be compatible with NGINX Instance Manager:

```shell
curl -X GET "https://{NMS_FQDN}/api/platform/v1/security/logprofiles/secops_dashboard/{{< appprotect-compiler-version >}}/bundle" -H "Authorization: Bearer <ACCESS_TOKEN>" | jq -r .compiledBundle | base64 -d > secops_dashboard.tgz
```

---

## Add volumes and volumeMounts

To use security bundles, your NGINX Ingress Controller instance must have *volumes* and *volumeMounts* for the bundle folder, `/etc/app_protect/bundles`. Precise paths are used to detect when bundles are uploaded to the cluster.

Here is an example of what to add:

```yaml
volumes:
- name: <VOLUME_NAME>
persistentVolumeClaim:
    claimName: <CLAIM_NAME>

volumeMounts:
- name: <VOLUME_MOUNT_NAME>
    mountPath: /etc/app_protect/bundles
```

Replace the placeholders as follows:

- `<VOLUME_NAME>`: the name of the volume
- `<CLAIM_NAME>`: the name of the PersistentVolumeClaim
- `<VOLUME_MOUNT_NAME>`: the name of the volume mount

A full example of a deployment file with `volumes` and `volumeMounts` could look like the following:

```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-ingress
  namespace: nginx-ingress
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-ingress
  template:
    metadata:
      labels:
        app: nginx-ingress
        app.kubernetes.io/name: nginx-ingress
     #annotations:
       #prometheus.io/scrape: "true"
       #prometheus.io/port: "9113"
       #prometheus.io/scheme: http
    spec:
      serviceAccountName: nginx-ingress
      automountServiceAccountToken: true
      securityContext:
        seccompProfile:
          type: RuntimeDefault
      volumes:
      - name: nginx-bundle-mount
        emptydir: {}
      containers:
      - image: <IMAGE_NAME>
        imagePullPolicy: IfNotPresent
        name: nginx-ingress
        ports:
        - name: http
          containerPort: 80
        - name: https
          containerPort: 443
        - name: readiness-port
          containerPort: 8081
        - name: prometheus
          containerPort: 9113
        readinessProbe:
          httpGet:
            path: /nginx-ready
            port: readiness-port
          periodSeconds: 1
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
         #limits:
         #  cpu: "1"
         #  memory: "1Gi"
        securityContext:
          allowPrivilegeEscalation: false
          runAsUser: 101 #nginx
          runAsNonRoot: true
          capabilities:
            drop:
            - ALL
            add:
            - NET_BIND_SERVICE
        volumeMounts:
        -  name: bundle-mount
           mountPath: /etc/app_protect/bundles
        env:
        - name: POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        args:
          - -nginx-configmaps=$(POD_NAMESPACE)/nginx-config
          - -report-ingress-status
          - -external-service=nginx-ingress
```

Replace `<IMAGE_NAME>` with the NGINX Ingress Controller image you built.

---

## Upload the security log bundle

Upload the security log bundle binary file to the NGINX Ingress Controller pods.

{{<tabs name="security-log">}}

{{%tab name="Helm"%}}

```shell
kubectl cp /your/local/path/secops_dashboard.tgz  <NAMESPACE>/<POD_NAME>:/etc/app_protect/bundles/secops_dashboard.tgz -c nginx-ingress
```

Replace `<NAMESPACE>` with the Kubernetes namespace where NGINX Ingress Controller is installed and `<POD_NAME>` with the name of the pod.

{{% /tab %}}

{{%tab name="Manifests"%}}

```shell
kubectl cp /your/local/path/secops_dashboard.tgz  <NAMESPACE>/<POD_NAME>:/etc/app_protect/bundles/secops_dashboard.tgz -c nginx-plus-ingress
```

{{% /tab %}}

{{% /tabs %}}

## Upload the security policy bundle

Upload the binary file to the NGINX Ingress Controller pods.

{{<tabs name="security-bundle">}}

{{%tab name="Helm"%}}

```shell
kubectl cp /your/local/path/<BUNDLE_NAME>.tgz  <NAMESPACE>/<POD_NAME>:/etc/app_protect/bundles/<BUNDLE_NAME>.tgz -c nginx-ingress
```

Replace `<BUNDLE_NAME>` with the name of your bundle.

{{% /tab %}}

{{%tab name="Manifests"%}}

```shell
kubectl cp /your/local/path/<BUNDLE_NAME>.tgz  <NAMESPACE>/<POD_NAME>:/etc/app_protect/bundles/<BUNDLE_NAME>.tgz -c nginx-plus-ingress
```

{{% /tab %}}

{{% /tabs %}}

---

## Create the Policy resource

To use the bundle, create an NGINX Ingress Controller Policy resource that references it. NGINX Ingress Controller loads the bundle from `/etc/app_protect/bundles`.

In the following example, the *apBundle* field names the [security bundle](#download-the-security-policy-bundle) binary file (a tarball). The *apLogBundle* field names the `secops_dashboard.tgz` [file](#download-the-security-log-bundle).

```yaml
apiVersion: k8s.nginx.org/v1
kind: Policy
metadata:
  name: <WAF_POLICY_NAME>
spec:
  waf:
    enable: true
    apBundle: "<BUNDLE_NAME>.tgz"
    securityLogs:
    - enable: true
      apLogBundle: "secops_dashboard.tgz"
      logDest: "<SECURITY_LOG_DESTINATION_URL>"
```

Replace `<WAF_POLICY_NAME>` with the name of your Policy resource and `<SECURITY_LOG_DESTINATION_URL>` with the URL of your security log destination.

---

## Create VirtualServer resource and apply policy

After you create the Policy resource, link it to your *VirtualServer resource*.

```yaml
apiVersion: k8s.nginx.org/v1
kind: VirtualServer
metadata:
  name: webapp
spec:
  host: webapp.example.com
  policies:
  - name: <WAF_POLICY_NAME>
  upstreams:
  - name: webapp
    service: webapp-svc
    port: 80
  routes:
  - path: /
    action:
      pass: webapp
```

Your `VirtualServer` should now apply the generated security policy to your traffic and emit security events to NGINX Instance Manager.
