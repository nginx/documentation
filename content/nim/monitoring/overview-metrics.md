---
description: Understanding how the NGINX Agent collects and reports metrics
title: 'Overview: NGINX instance metrics'
canonical: /nginx-instance-manager/monitoring/overview-metrics/
toc: true
weight: 100
f5-content-type: reference
f5-product: NGINX Instance Manager
f5-summary: >
  Understand how F5 NGINX Instance Manager collects and reports metrics from NGINX instances.
  NGINX Instance Manager collects two types of data — system metrics and NGINX metrics — through the NGINX Agent running on each instance.
---

## Overview

F5 NGINX Instance Manager collects two types of data:

- **System metrics**: Data about the data plane system, such as CPU and memory usage.
- **Traffic metrics**: Data from processed traffic, including NGINX OSS, NGINX Plus, and NGINX logs.

The NGINX Agent collects metrics every 15 seconds and publishes them every 60 seconds.

For a full list of available metrics, see the [Metrics Catalog Reference]({{< ref "/nim/monitoring/catalogs/metrics.md" >}}).

## How metrics are collected and reported

The NGINX Agent collects metrics every 15 seconds while running on the host. Metrics are then downsampled and sent to the Manager server once per minute.

NGINX Instance Manager stores historical data in an analytics database and applies roll-ups:

- Data up to **8 days old** is stored with **1-minute resolution**.
- Data **8 to 30 days old** is stored with **5-minute resolution**.
- Data **30 days to 15 months old** is stored with **1-hour resolution**.
- Data older than **15 months** is stored with **1-day resolution**.

### F5 NGINX Plus metrics

{{< include "/use-cases/monitoring/enable-nginx-plus-api.md" >}}

### NGINX Open Source metrics

{{< include "/use-cases/monitoring/enable-nginx-oss-metrics.md" >}}

After saving the changes, reload NGINX to apply the new configuration:

```shell
nginx -s reload
```

## Troubleshooting

System metrics are collected automatically by the NGINX Agent. To collect NGINX-specific metrics, additional configuration is required.