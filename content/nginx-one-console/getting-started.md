---
title: Get started
canonical: /nginx-one-console/getting-started/
toc: true
weight: 100
f5-content-type: how-to
f5-product: NGINX One Console
---

The F5 NGINX One Console makes it easy to manage NGINX instances across locations and environments. The console lets you monitor and control your NGINX fleet from one place—you can check configurations, track performance metrics, identify security vulnerabilities, manage SSL certificates, and more. 

This guide provides step-by-step instructions to activate and use F5 NGINX One Console. For a list of the latest changes, see our [changelog]({{< ref "/nginx-one-console/changelog.md" >}})

## Benefits and key features

NGINX One offers the following key benefits:

- **Centralized control**: Manage all your NGINX instances from a single console.
- **Enhanced monitoring and risk detection**: Automatically detect critical vulnerabilities (CVEs), verify SSL certificate statuses, and identify security issues in NGINX configurations.
- **Performance optimization**: Track your NGINX versions and receive recommendations for tuning your configurations for better performance.
- **Graphical Metrics Display**: Access a dashboard that shows key metrics for your NGINX instances, including instance availability, version distribution, system health, and utilization trends.
- **Real-time alerts**: Receive alerts about critical issues.

## Before you begin 

**You need access to F5 Distributed Cloud**.

If you already have accessed F5 Distributed Cloud and have NGINX instances available, you can skip these sections and start to [Add your NGINX instances to NGINX One](#add-your-nginx-instances-to-nginx-one). Otherwise, take these steps to "onboard" yourself to NGINX One Console.

{{% details summary="Register for a trial" %}}

### Register for a trial subscription

If you want to register for a trial, navigate to https://account.f5.com/myf5. If needed, select **Sign up** to get an account. Then follow these steps:

1. Navigate to https://account.f5.com/myf5 and log in.
1. Select trials
1. Find **F5 NGINX**. Sign up for the trial. 
1. The trial may require approval. 

{{% /details %}}

{{% details summary="Confirm access to the F5 Distributed Cloud" %}}

### Confirm access to the F5 Distributed Cloud

{{< include "/nginx-one-console/cloud-access.md" >}}

{{% /details %}}

{{% details summary="Confirm access to NGINX One Console" %}}

### Confirm access to NGINX One Console

{{< include "/nginx-one-console/cloud-access-nginx.md" >}}

{{% /details %}}

{{% details summary="Install an NGINX instance" %}}

### Install an instance of NGINX

{{< include "/nginx-one-console/install-nginx.md" >}}

{{% /details %}}

{{% details summary="Check you're running a supported Linux distribution" %}}

### NGINX Agent installation script: supported distributions

| Distribution                 | Version              | Architecture    |
|------------------------------|----------------------|-----------------|
| AlmaLinux                    | 8, 9                 | x86_64, aarch64 |
| Alpine Linux                 | 3.16 - 3.18          | x86_64, aarch64 |
| Amazon Linux                 | 2023                 | x86_64, aarch64 |
| Amazon Linux 2               | LTS                  | x86_64, aarch64 |
| CentOS                       | 7.4+                 | x86_64, aarch64 |
| Debian                       | 11, 12               | x86_64, aarch64 |
| Oracle Linux                 | 7.4+, 8.1+, 9        | x86_64          |
| Red Hat Enterprise Linux     | 7.4+, 8.1+, 9        | x86_64, aarch64 |
| Rocky Linux                  | 8, 9                 | x86_64, aarch64 |
| Ubuntu                       | 20.04 LTS, 22.04 LTS | x86_64, aarch64 |

{{% /details %}}

## Add your NGINX instances to NGINX One

Add your NGINX instances to NGINX One. You'll need to create a data plane key and then install NGINX Agent on each instance you want to monitor.

The following instructions include minimal information, sufficient to "get started." See the following links for detailed instructions:

- [Prepare - Create and manage data plane keys]({{< ref "/nginx-one-console/connect-instances/create-manage-data-plane-keys.md" >}})
- [Add an NGINX instance]({{< ref "/nginx-one-console/connect-instances/add-instance.md" >}})
- [Connect NGINX Plus container images]({{< ref "/nginx-one-console/connect-instances/connect-nginx-plus-container-images-to-nginx-one.md" >}})

### Generate a data plane key {#generate-data-plane-key}

{{< include "/nginx-one-console/how-to/generate-data-plane-key.md" >}}

[Revoking a data plane key]({{< ref "/nginx-one-console/connect-instances/create-manage-data-plane-keys.md#revoke-data-plane-key" >}}) disconnects all instances that were registered with that key.

### Add an instance

Depending on whether this is your first time using NGINX One Console or you've used it before, follow the appropriate steps to add an instance:

- **For first-time users:** On the welcome screen, select **Add Instance**.
- **For returning users:** If you've added instances previously and want to add more, select **Instances** on the left menu, then select **Add Instance**.

### Install NGINX Agent

After entering your data plane key, you'll see a `curl` command similar to the one below. Copy and run this command on each NGINX instance to install NGINX Agent. Once installed, NGINX Agent typically registers with NGINX One within a few seconds.

{{<call-out class="important" title="Connecting to NGINX One" >}}
NGINX Agent must be able to establish a connection to NGINX One Console's Agent endpoint (`agent.connect.nginx.com`). Ensure that any firewall rules you have in place for your NGINX hosts allows network traffic to port `443` for all of the following IP address ranges:

- `3.135.72.139/32`
- `3.133.232.50/32`
- `52.14.85.249/32`
- `2600:1f16:19c8:d400::/62`
{{</call-out>}}

To install NGINX Agent on an NGINX instance:

1. **Check if NGINX is running and start it if it's not:**

    First, see if NGINX is running:

    ```shell
    sudo systemctl status nginx
    ```

    If the status isn't `Active`, go ahead and start NGINX:

    ```shell
    sudo systemctl start nginx
    ```

2. **Install NGINX Agent:**

    Next, use the `curl` command provided to you to install NGINX Agent:

    ``` shell
    curl https://agent.connect.nginx.com/nginx-agent/install | DATA_PLANE_KEY="YOUR_DATA_PLANE_KEY" sh -s -- -y
    ```

   - Replace `YOUR_DATA_PLANE_KEY` with your actual data plane key.
   - The `-y` option automatically confirms any prompts during installation.

The `install` script writes an `nginx-agent.conf` file to the `/etc/nginx-agent/` directory, with the [data plane key](#generate-data-plane-key) that you generated. You can find this information in the `nginx-agent.conf` file:

{{< include "/nginx-one-console/conf/nginx-agent-conf.md" >}}

{{<call-out class="note" title="Note: NGINX Agent poll interval" >}} We recommend keeping `dataplane.status.poll_interval` between `30s` and `60s` in the NGINX Agent config (`/etc/nginx-agent/nginx-agent.conf`). If the interval is set above `60s`, NGINX One Console may report incorrect instance statuses.{{</call-out>}}

{{<call-out class="note" title="Note: Instance display names" >}} To assign a display name that's easier to recognize than the hostname, set the `display-name` NGINX Agent label. For details, see [Assign a display name to an instance]({{< ref "/nginx-one-console/agent/configure-instances/configure-instance-display-name.md" >}}).{{</call-out>}}

<br>

---

## Enable NGINX metrics reporting {#enable-nginx-metrics-reporting}

The NGINX One Console dashboard relies on APIs for NGINX Plus and NGINX Open Source Stub Status to report traffic and system metrics. The following sections show you how to enable those metrics.

### Enable NGINX Plus Metrics

{{<tabs name="enable-nginx-metrics" >}}

{{<tab name="without SSL">}}
{{< include "/use-cases/monitoring/enable-nginx-plus-api.md" >}}

{{< /tab >}}
{{<tab name="with SSL">}}

{{< include "/use-cases/monitoring/enable-nginx-plus-api-with-ssl.md" >}}

{{< /tab >}}
{{< /tabs >}}

### Enable NGINX Open Source Metrics

{{< include "/use-cases/monitoring/enable-nginx-oss-metrics.md" >}}

---

## View instance metrics with the NGINX One dashboard

After connecting your NGINX instances to NGINX One, you can monitor their performance and health. The NGINX One dashboard is designed for this purpose, offering an easy-to-use interface.

### Log in to NGINX One

1. Log in to [F5 Distributed Console](https://www.f5.com/cloud/products/distributed-cloud-console).
1. Select **NGINX One > Visit Service**.

### Overview of the NGINX One dashboard

{{< include "/use-cases/monitoring/n1c-dashboard-overview.md" >}}
