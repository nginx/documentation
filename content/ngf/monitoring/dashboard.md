---
title: Access the NGINX Plus dashboard
canonical: /nginx-gateway-fabric/monitoring/dashboard/
description: "Access the NGINX Plus dashboard for real-time NGINX Gateway Fabric metrics."
weight: 300
toc: true
f5-content-type: how-to
f5-product: F5 NGINX Gateway Fabric
f5-summary: >
  Open the NGINX Plus dashboard to view real-time metrics for NGINX data plane instances.
  Requires NGINX Plus as the data plane.
f5-keywords: "NGINX Gateway Fabric, NGINX Plus dashboard, metrics, real-time, monitoring"
f5-audience: operator
---

This topic describes how to view the NGINX Plus dashboard to see real-time metrics.

The NGINX Plus dashboard offers a real-time live activity monitoring interface that shows key load and performance metrics of your server infrastructure.

The dashboard is enabled by default for NGINX Gateway Fabric deployments that use NGINX Plus as the data plane, and is available on port 8765.

## Connect to the dashboard

To access the dashboard, you will first need to forward connections to port 8765 on your local machine to port 8765 on the NGINX Plus pod (replace `<NGINX_PLUS_POD>` with the actual name of the pod).

```shell
kubectl port-forward <NGINX_PLUS_POD> 8765:8765 -n <NGINX_PLUS_POD_NAMESPACE>
```

Replace `<NGINX_PLUS_POD_NAMESPACE>` with the namespace of your NGINX Plus Pod.

Afterwards, use a browser to access [http://127.0.0.1:8765/dashboard.html](http://127.0.0.1:8765/dashboard.html) to view the dashboard.

The dashboard will look like this:

{{< img src="/ngf/img/nginx-plus-dashboard.png" alt="">}}

{{< call-out class="note" >}} The [API](https://nginx.org/en/docs/http/ngx_http_api_module.html) used by the dashboard for metrics is also accessible using the `/api` path. {{< /call-out >}}

### Configure dashboard access through NginxProxy

To access the NGINX Plus dashboard from sources than the default `127.0.0.1`, you can use the NginxProxy resource to allow access to other IP Addresses or CIDR blocks.

The following example configuration allows access to the NGINX Plus dashboard from the IP Addresses `192.0.2.8` and
`192.0.2.0` and the CIDR block `198.51.100.0/24`:

```yaml
apiVersion: gateway.nginx.org/v1alpha1
kind: NginxProxy
metadata:
   name: ngf-proxy-config
spec:
   nginxPlus:
      allowedAddresses:
         - type: IPAddress
           value: 192.0.2.8
         - type: IPAddress
           value: 192.0.2.0
         - type: CIDR
           value: 198.51.100.0/24
```

For more information on configuring the NginxProxy resource, visit the [data plane configuration]({{< ref "/ngf/how-to/data-plane-configuration.md" >}}) document.