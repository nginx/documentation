---
title: "Add an NGINX instance"
canonical: /nginx-instance-manager/nginx-instances/add-instance/
weight: 100
toc: false
f5-content-type: how-to
f5-product: NGINX Instance Manager
description: "Add NGINX Open Source and NGINX Plus instances to F5 NGINX Instance Manager by installing NGINX Agent for centralized management."
f5-summary: >
  Add NGINX Open Source and NGINX Plus instances to F5 NGINX Instance Manager by installing NGINX Agent on each instance.
  NGINX Agent registers the instance with NGINX Instance Manager automatically after installation.
---

This guide shows you how to add NGINX Open Source and NGINX Plus instances to F5 NGINX Instance Manager so you can manage them from a central dashboard.

## Before you begin

Make sure you have:

- One or more instances running [NGINX Open Source]({{< ref "nginx/admin-guide/installing-nginx/installing-nginx-open-source.md" >}}) or [NGINX Plus]({{< ref "nginx/admin-guide/installing-nginx/installing-nginx-plus.md" >}}).
- Admin access to NGINX Instance Manager.

## Add instances

1. Open the NGINX Instance Manager web interface and log in.
2. In the **Manage** section on the left, select **Instances**.
3. Select **Add**.
4. Copy the `curl` command.
5. On the host where your NGINX instance is running, run the `curl` command to install NGINX Agent:

   ```shell
   curl https://<NIM_FQDN>/install/nginx-agent | sudo sh
   ```

   Replace `<NIM_FQDN>` with the fully qualified domain name (FQDN) of your NGINX Instance Manager host.

6. On the same host, run the following command to start NGINX Agent:

   ```shell
   sudo systemctl start nginx-agent
   ```

## Set up metrics reporting

### Enable NGINX Plus API

{{< include "/use-cases/monitoring/enable-nginx-plus-api.md" >}}

### Enable NGINX Open Source Metrics

{{< include "/use-cases/monitoring/enable-nginx-oss-metrics.md" >}}

## Next steps

- [Add instances to instance groups]({{< ref "nim/nginx-instances/manage-instance-groups.md" >}})
- [Add managed certificates]({{< ref "nim/nginx-instances/manage-certificates.md" >}})