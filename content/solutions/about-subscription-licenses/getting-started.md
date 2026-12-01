---
title: Getting started
canonical: /solutions/about-subscription-licenses/getting-started/
toc: true
weight: 200
f5-content-type: how-to
f5-product: Solutions
f5-resource: https://lucid.app/lucidchart/0abcb9d3-b36e-40af-b56a-e74771b384d5/edit?invitationId=inv_8ccda3dc-2306-468c-9cb6-b4684be1360f&page=0_0#
---

NGINX Plus R33 and later require a valid JSON Web Token (JWT) license.  

The license:

- Is tied to your subscription (not to individual instances).  
- Checks your subscription and reports usage either to F5’s licensing endpoint (`product.connect.nginx.com`) or, in disconnected environments, through [NGINX Instance Manager]({{< ref "nim/licensing-and-reporting/report-usage-disconnected-deployment.md" >}}).  

{{< call-out class="note" title="If you have multiple subscriptions" >}}

If you have multiple subscriptions, you’ll also have multiple JWT licenses. You can assign each NGINX Plus instance to the license you prefer. NGINX combines usage reporting across all licensed instances. 

Combining licenses with NGINX Instance Manager requires version **2.20 or later**.
{{</ call-out >}}  

## Important changes

NGINX Plus requires a valid license and regular usage reporting to run. The sections below explain the requirements and what happens if they aren’t met.  

{{< call-out class="note" title="Licensing workflows" >}}
For flowcharts that show how these requirements work in practice, see [NGINX Plus licensing workflows]({{< ref "/solutions/about-subscription-licenses/nginx-plus-licensing-workflows.md" >}}).
{{< /call-out >}}

### Starting NGINX Plus

Starting NGINX Plus requires a valid, unexpired license. If the license has expired, NGINX Plus can still start during the 90-day grace period.

After startup, you can check your license status in the [error log](#log-monitoring). Ensure that the error log is configured at the notice level or a more verbose level.

### Processing traffic {#processing-traffic}

Processing traffic requires:  

- A successful initial usage report. If the F5 licensing endpoint does not receive the initial report, NGINX Plus will not process traffic until the report is received. To add a grace period, see [Postpone reporting enforcement](#postpone-reporting-enforcement).
- Ongoing usage reports, at least every 180 days. If reporting stops, NGINX Plus keeps running but stops processing traffic once 180 days have passed without a report. To avoid disruption, send usage reports regularly instead of waiting until the 180-day cutoff.

## Download your license from MyF5 {#download-jwt}

{{< include "licensing-and-reporting/download-jwt-from-myf5.md" >}}

## Deploy the license {#deploy-jwt}

After you download the JWT license, deploy it to your NGINX Plus instances in one of two ways:

- **Use a group sync feature (recommended):**  
  - In the [NGINX One Console]({{< ref "/nginx-one-console/getting-started.md" >}}), use a **Config Sync Group** to keep instances consistent, avoid manual copying, and apply license updates automatically.  
  - In [NGINX Instance Manager]({{< ref "/nim/nginx-instances/manage-instance-groups.md" >}}), use an **instance group**, which works the same way as a Config Sync Group.  
- **Copy the license manually:** Place the license file on each NGINX Plus instance yourself.  

Choose the option that fits your environment:  

{{% details summary="Deploy with a group sync feature (recommended)" %}}

### Deploy with a group sync feature

{{< include "/licensing-and-reporting/deploy-jwt-with-csgs.md" >}}

{{< call-out class="note" >}}
In NGINX Instance Manager, **instance groups** provide the same sync functionality as Config Sync Groups in the NGINX One Console.  
See [Manage instance groups]({{< ref "/nim/nginx-instances/manage-instance-groups.md" >}}) for setup instructions.
{{< /call-out >}}

{{% /details %}}

{{% details summary="Deploy manually" %}}

### Deploy manually

Copy the JWT license file to each NGINX Plus instance.  

{{< include "/licensing-and-reporting/apply-jwt.md" >}}  

{{% /details %}}

{{% details summary="Use custom paths" %}}

### Custom paths {#custom-paths}

{{< include "licensing-and-reporting/custom-paths-jwt.md" >}}

{{% /details %}}

## Prepare your environment for reporting {#set-up-environment}

NGINX Plus R33 and later must send usage reports.  

Choose the setup steps that match your environment:

{{% details summary="Configure reporting in internet-connected environments" %}}

### Internet-connected environments {#internet-connected}

In connected environments, NGINX Plus sends usage reports directly to the F5 licensing endpoint. 

Allow the necessary outbound traffic so reports can reach F5.

1. Allow NGINX Plus instances to connect to the F5 licensing endpoint (`product.connect.nginx.com`) over HTTPS (TCP `443`). Allow the following IP addresses:

   - `3.135.72.139`  
   - `3.133.232.50`  
   - `52.14.85.249`  

1. *(R34 and later)* If your company restricts outbound traffic, configure NGINX Plus instances to connect through an outbound proxy. Update the [`proxy`](https://nginx.org/en/docs/ngx_mgmt_module.html#proxy) directive in the [`mgmt`](https://nginx.org/en/docs/ngx_mgmt_module.html) block of (`/etc/nginx/nginx.conf`) to point to your proxy server:

   ```nginx
   mgmt {
       proxy          PROXY_ADDR:PORT; # can be http or https
       proxy_username USER;            # optional
       proxy_password PASS;            # optional
   }
   ```

{{% /details %}}

{{% details summary="Configure reporting in network-restricted environments" %}}

### Network-restricted environments {#network-restricted}

In environments without internet access, NGINX Plus sends usage reports to NGINX Instance Manager. NGINX Instance Manager collects the reports and later forwards them to F5. 

To configure NGINX Plus to send usage reports to NGINX Instance Manager:

{{< include "/licensing-and-reporting/configure-nginx-plus-report-to-nim.md" >}}

{{< call-out class="note" title="Forwarding reports in network-restricted environments" >}} For instructions on forwarding usage reports from NGINX Instance Manager to F5, see [Report usage data to F5 (disconnected)]({{< ref "/nim/licensing-and-reporting/report-usage-disconnected-deployment.md" >}}).{{< /call-out >}}

{{% /details %}}

### Postpone reporting enforcement {#postpone-reporting-enforcement}

By default, NGINX Plus requires a successful initial usage report before it continues processing traffic.  

If you need to delay this requirement, you can set [`enforce_initial_report`](https://nginx.org/en/docs/ngx_mgmt_module.html#enforce_initial_report) to `off`. This starts a 180-day grace period where NGINX Plus keeps running while it continues trying to report.

```nginx
# Modify this directive to start the 180-day grace period for initial reporting.
mgmt {
  enforce_initial_report off;
}
```

{{< call-out class="important" title="Important" >}}
After 180 days without usage reporting, NGINX Plus stops processing traffic.
{{< /call-out >}}

## Update the license {#update-license}

How you update the JWT license depends on your NGINX Plus release and environment:

- In R35 and later, the license is updated automatically when the subscription renews (if reporting is configured).  
- In earlier releases or disconnected environments, you need to update the license manually.  

{{< include "licensing-and-reporting/fcp-renewal-caution.md" >}}

{{% details summary="Update the license automatically (R35 and later)" %}}

### Automatic update (R35 and later) {#automatic-renewal}

Starting in NGINX Plus R35, [JWT licenses are updated automatically](#automatic-renewal) for instances that report directly to the F5 licensing endpoint. NGINX Plus downloads the new license and applies it without requiring a reload or restart.

Here’s how the automatic update works:  

- Beginning 30 days before the current license expires, NGINX Plus notifies the licensing endpoint as part of usage reporting.  
- The licensing endpoint checks for a renewed subscription with F5.  
- After the subscription is renewed, the licensing endpoint sends the updated JWT license to the instance.  
- NGINX Plus applies the updated license automatically and stores it as **nginx-mgmt-license** in the [`state_path`](https://nginx.org/en/docs/ngx_mgmt_module.html#state_path) directory.  
- The original JWT license file at `/etc/nginx/license.jwt` (or a custom path set by [`license_token`](https://nginx.org/en/docs/ngx_mgmt_module.html#license_token)) is not modified. You can replace the original file manually if needed, but this does not affect NGINX Plus operation.  
- This process also applies if the license has already expired but is still within the 90-day grace period.  
- Traffic continues without interruption.  

{{< call-out class="important" title="Important" >}}  
Automatic updates only work if:  
- License reporting is configured, and  
- At least one usage report has already been sent successfully.  

If these conditions aren’t met, you must [update the JWT license manually](#manually-update-license).  
{{< /call-out >}}
{{% /details %}}

{{% details summary="Update the license manually (all releases)" %}}

### Manual update (all releases) {#manually-update-license}

If automatic updates are not available (for example, in disconnected environments), update the license manually:

1. [Download the new JWT license](#download-jwt) from MyF5.  
1. [Deploy the JWT license](#deploy-jwt) to your NGINX Plus instances.

{{< call-out class="note" title="Note for internet-connected environments" >}}
If you manually updated your JWT license after subscription renewal, you may see this [error log message](#log-monitoring): `[notice] renewed license does not match the original one; using original license`. You don't need to take action. You can safely ignore this message. For details, see [K000159013](https://my.f5.com/manage/s/article/K000159013).
{{< /call-out >}}

{{% /details %}}

{{% details summary="Deferred license update" %}}

### Deferred license update {#deferred-update-license}

Some organizations may need to update their NGINX Plus license at a specific date and time to comply with corporate update policies. In these cases, the license update can be deferred and performed manually.

The renewed JWT license token can be saved to a specified file without being applied immediately. It can later be copied as the `license.jwt` file specified by the [`license_token`](https://nginx.org/en/docs/ngx_mgmt_module.html#license_token) directive, or applied via the NGINX Plus API by sending a `PUT` request to the `/api/10/license` endpoint.

1. Configure the  [`license_pending_token`](https://nginx.org/en/docs/ngx_mgmt_module.html#license_pending_token) with the path where the renewed license token will be saved. The path is relative to the path specified by the [`state_path`](https://nginx.org/en/docs/ngx_mgmt_module.html#state_path) directive.

2. After the renewed license is saved, you can:

   - Manually copy it to `/etc/nginx/license.jwt` or to the custom path specified by the [`license_token`](https://nginx.org/en/docs/ngx_mgmt_module.html#license_token) directive.

   - use the NGINX Plus API v.10 to apply the renewed and saved locally license token:


   ```shell
   curl --request PUT \
        --header "Content-Type: application/jwt"    \
        --data-binary @/path/to/pending-license.jwt \
                      http://localhost:8080/api/10/license
   ```

{{< call-out class="note" title="Note for internet-connected environments" >}}
If you manually updated your JWT license after subscription renewal, you may see this [error log message](#log-monitoring): `[notice] renewed license does not match the original one; using original license`. You don't need to take action. You can safely ignore this message. For details, see [K000159013](https://my.f5.com/manage/s/article/K000159013).
{{< /call-out >}}

{{% /details %}}

## Error log location and monitoring {#log-monitoring}

{{< include "licensing-and-reporting/log-location-and-monitoring.md" >}}

## Reported usage metrics {#usage-metrics}

{{< include "licensing-and-reporting/reported-usage-data.md" >}}

## What's Next

- [Watch instructional videos]({{< ref "/solutions/about-subscription-licenses/instructional-videos.md" >}}) on how to upgrade to R33 or later, and how to submit usage reports