---
title: Create a license Secret
canonical: /nginx-ingress-controller/lts/install/license-secret/
toc: true
weight: 300
f5-content-type: how-to
f5-product: NGINX Ingress Controller
---

This document explains how to create and use a license secret for F5 NGINX Ingress Controller LTS.

# Overview

NGINX Plus Ingress Controller requires a valid JSON Web Token (JWT) to download the container image from the F5 registry. This JWT token is also required to run NGINX Plus.

This requirement is part of F5’s broader licensing program and aligns with industry best practices. The JWT will streamline subscription renewals and usage reporting, helping you manage your NGINX Plus subscription more efficiently. The [telemetry](#telemetry) data we collect helps us improve our products and services to better meet your needs.

The JWT is required for validating your subscription and reporting telemetry data. For environments connected to the internet, telemetry is automatically sent to F5’s licensing endpoint.  In offline environments, telemetry is routed through [NGINX Instance Manager]({{< ref "/nim/" >}}). By default usage is reported every hour and also whenever NGINX is reloaded.

{{< call-out "note" >}} Read the [subscription licenses topic]({{< ref "/solutions/about-subscription-licenses.md#for-internet-connected-environments" >}}) for a list of IPs associated with F5's licensing endpoint (`product.connect.nginx.com`). {{< /call-out >}}

## Set up your NGINX Plus license

### Download the JWT

{{< include "/nic/installation/download-jwt.md" >}}

### Create the Secret

The JWT needs to be configured before deploying NGINX Ingress Controller LTS. 

It must be stored in a Kubernetes Secret of type `nginx.com/license` in the same namespace as your NGINX Ingress Controller LTS pod(s).

Create the Secret with the following command:

```shell
kubectl create secret generic license-token --from-file=license.jwt=<PATH/TO/YOUR_JWT> --type=nginx.com/license -n <NAMESPACE>
```

Replace `<PATH/TO/YOUR_JWT>` with the path to your JWT license file.

Once created, you can download the `.jwt` file.

{{< include "/nic/installation/jwt-password-note.md" >}}

### Update the Secret

If you've already deployed NGINX Ingress Controller LTS and need to rotate or renew the JWT (for example, when the existing token is about to expire or has been replaced), update the existing Secret in place.

First, take your new JWT license token, and save it to your existing `license.jwt` file.

Next, use the following command to generate the updated Secret manifest and apply it:

```shell
kubectl create secret generic license-token \
--save-config \
--dry-run=client \
--from-file=license.jwt=<NEW_JWT_FILE_PATH> \
--type=nginx.com/license \
-o yaml | \
kubectl apply -f -
```

Replace `<NEW_JWT_FILE_PATH>` with the path to your new JWT license file.

Notes:
- Replace `license.jwt` on the `--from-file` flag with the path to your renewed JWT file if it's not in the current directory.
- If your Secret resides in a specific namespace, include `-n <NAMESPACE>` on the `kubectl create secret` command so the generated YAML contains the correct namespace.
- Ensure the Secret name (`license-token` by default) matches the name referenced by your Helm values or Management ConfigMap.
- After the Secret is updated, the mounted Secret volume in the Pod is refreshed automatically by Kubernetes. NGINX Plus applies the updated license automatically. If you do not see the update take effect after a short period, restart the Ingress Controller Pod(s) to force a re-read of the Secret.

### Add the license Secret to your deployment

If using a name other than the default `license-token`, provide the name of this Secret when installing NGINX Ingress Controller LTS:

{{<tabs name="plus-secret-install">}}

{{%tab name="Helm"%}}

Specify the Secret name using the `controller.mgmt.licenseTokenSecretName` Helm value.

For detailed guidance on creating the Management block with Helm, refer to the [Helm installation topics]({{< ref "/nic/lts/install/helm/" >}}).

{{% /tab %}}

{{%tab name="Manifests"%}}

Specify the Secret name in the `license-token-secret-name` Management ConfigMap key.

For detailed guidance on creating the Management ConfigMap, refer to the [Management ConfigMap Resource Documentation]({{< ref "/nic/lts/configuration/global-configuration/mgmt-configmap-resource/" >}}).

{{% /tab %}}

{{</tabs>}}

If you are reporting to the default licensing endpoint, then you can now proceed with [installing NGINX Ingress Controller LTS]({{< ref "/nic/lts/install/" >}}). Otherwise, follow the steps below to configure reporting to NGINX Instance Manager

### Create report for NGINX Instance Manager {#nim}

If you are deploying NGINX Ingress Controller LTS in an "air-gapped" environment you will need to report to [NGINX Instance Manager]({{< ref "/nim/" >}}) instead of the default licensing endpoint.

First, you must specify the endpoint of your NGINX Instance Manager.

{{<tabs name="nim-endpoint">}}

{{%tab name="Helm"%}}

Specify the endpoint using the `controller.mgmt.usageReport.endpoint` helm value.

{{% /tab %}}

{{%tab name="Manifests"%}}

Specify the endpoint in the `usage-report-endpoint` Management ConfigMap key.

{{% /tab %}}

{{</tabs>}}

#### Configure SSL certificates and SSL trusted certificates {#nim-cert}

To configure SSL certificates or SSL trusted certificates, extra steps are necessary.

To use Client Auth with NGINX Instance Manager, first create a Secret of type `kubernetes.io/tls` in the same namespace as the NGINX Ingress Controller LTS pods.

```shell
kubectl create secret tls ssl-certificate --cert=<PATH/TO/YOUR_CLIENT.PEM> --key=<PATH/TO/YOUR_CLIENT.KEY> -n <NAMESPACE>
```

Replace `<PATH/TO/YOUR_CLIENT.PEM>` with the path to your client certificate (PEM) file and `<PATH/TO/YOUR_CLIENT.KEY>` with the path to your client private key file.

To provide a SSL trusted certificate, and an optional Certificate Revocation List, create a Secret of type `nginx.org/ca` in the Namespace that the NIC Pod(s) are in.

```shell
kubectl create secret generic ssl-trusted-certificate \
   --from-file=ca.crt=<PATH/TO/YOUR_CA.CRT> \
   --from-file=ca.crl=<PATH/TO/YOUR_CA.CRL> \ # optional
   --type=nginx.org/ca
```

Replace `<PATH/TO/YOUR_CA.CRT>` with the path to your CA certificate file and `<PATH/TO/YOUR_CA.CRL>` with the path to your certificate revocation list (CRL) file.

Providing an optional CRL (certificate revocation list) will configure the [`ssl_crl`](https://nginx.org/en/docs/ngx_mgmt_module.html#ssl_crl) directive.

{{<tabs name="nim-secret-install">}}

{{%tab name="Helm"%}}

Specify the SSL certificate Secret name using the `controller.mgmt.sslCertificateSecretName` Helm value.

Specify the SSL trusted certificate Secret name using the `controller.mgmt.sslTrustedCertificateSecretName` Helm value.

{{% /tab %}}

{{%tab name="Manifests"%}}

Specify the SSL certificate Secret name in the `ssl-certificate-secret-name` management ConfigMap key.

Specify the SSL trusted certificate Secret name in the `ssl-trusted-certificate-secret-name` management ConfigMap key.

{{% /tab %}}

{{</tabs>}}

Once these Secrets are created and configured, you can now [install NGINX Ingress Controller LTS]({{< ref "/nic/lts/install/" >}}).

## What’s reported and how it’s protected {#telemetry}

NGINX Plus reports the following data every hour by default:

- **NGINX version and status**: The version of NGINX Plus running on the instance.
- **Instance UUID**: A unique identifier for each NGINX Plus instance.
- **Traffic data**:
  - **Bytes received from and sent to clients**: HTTP and stream traffic volume between clients and NGINX Plus.
  - **Bytes received from and sent to upstreams**: HTTP and stream traffic volume between NGINX Plus and upstream servers.
  - **Client connections**: The number of accepted client connections (HTTP and stream traffic).
  - **Requests handled**: The total number of HTTP requests processed.
- **NGINX uptime**: The number of reloads and worker connections during uptime.
- **Usage report timestamps**: Start and end times for each usage report.
- **Kubernetes node details**: Information about Kubernetes nodes.

### Security and privacy of reported data

All communication between your NGINX Plus instances, NGINX Instance Manager, and F5’s licensing endpoint (`product.connect.nginx.com`) is protected using **SSL/TLS** encryption.

Only **operational metrics** are reported — no **personally identifiable information (PII)** or **sensitive customer data** is transmitted.
