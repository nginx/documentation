---
title: Command-line reference guide
canonical: /nginx-gateway-fabric/reference/cli-help/
description: "Reference the command-line options for the NGINX Gateway Fabric container executable."
weight: 100
toc: true
f5-content-type: reference
f5-product: F5 NGINX Gateway Fabric
f5-summary: >
  Look up flags and commands available on the NGINX Gateway Fabric control plane executable.
  Use this when configuring container args or troubleshooting startup options.
f5-keywords: "NGINX Gateway Fabric, CLI, command-line, flags, nginx-gateway, reference"
f5-audience: operator
---

## Overview

Learn about the commands available for the executable file of the NGINX Gateway Fabric container.

---

## Controller

This command runs the NGINX Gateway Fabric control plane.

*Usage*:

```shell
  gateway controller [flags]
```

---

### Flags

| Name                                | Type     | Description                                                                                                                                                                                                                                                                                                                                                                              |
|-------------------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| _gateway-ctlr-name_                 | _string_ | The name of the Gateway controller. The controller name must be in the form: `DOMAIN/PATH`. The controller's domain is `gateway.nginx.org`.                                                                                                                                                                                                                                              |
| _gatewayclass_                      | _string_ | The name of the GatewayClass resource. Every NGINX Gateway Fabric must have a unique corresponding GatewayClass resource.                                                                                                                                                                                                                                                                |
| _nginx-plus_                        | _bool_   | Enable support for NGINX Plus.                                                                                                                                                                                                                                                                                                                                                           |
| _gateway-api-experimental-features_ | _bool_   | Enable the experimental features of Gateway API which are supported by NGINX Gateway Fabric. Requires the Gateway APIs installed from the experimental channel.                                                                                                                                                                                                                          |
| _config_                            | _string_ | The name of the NginxGateway resource to be used for this controller's dynamic configuration. Lives in the same namespace as the controller.                                                                                                                                                                                                                                             |
| _service_                           | _string_ | The name of the service that fronts this NGINX Gateway Fabric pod. Lives in the same namespace as the controller.                                                                                                                                                                                                                                                                        |
| _metrics-disable_                   | _bool_   | Disable exposing metrics in the Prometheus format (Default: `false`).                                                                                                                                                                                                                                                                                                                    |
| _metrics-port_                      | _int_    | Sets the port where the Prometheus metrics are exposed. An integer between 1024 - 65535 (Default: `9113`)                                                                                                                                                                                                                                                                                |
| _metrics-secure-serving_            | _bool_   | Configures if the metrics endpoint should be secured using https. Note that this endpoint will be secured with a self-signed certificate (Default `false`).                                                                                                                                                                                                                              |
| _health-disable_                    | _bool_   | Disable running the health probe server (Default: `false`).                                                                                                                                                                                                                                                                                                                              |
| _health-port_                       | _int_    | Set the port where the health probe server is exposed. An integer between 1024 - 65535 (Default: `8081`).                                                                                                                                                                                                                                                                                |
| _leader-election-disable_           | _bool_   | Disable leader election, which is used to avoid multiple replicas of the NGINX Gateway Fabric reporting the status of the Gateway API resources. If disabled, all replicas of NGINX Gateway Fabric will update the statuses of the Gateway API resources (Default: `false`).                                                                                                             |
| _leader-election-lock-name_         | _string_ | The name of the leader election lock. A lease object with this name will be created in the same namespace as the controller (Default: `"nginx-gateway-leader-election-lock"`).                                                                                                                                                                                                           |
| _leader-election-lease-duration_    | _duration_ | The duration that non-leader candidates will wait to force acquire leadership. Must be parsable by [`time.ParseDuration`](https://pkg.go.dev/time#ParseDuration). Must be greater than the renew deadline. If not set, defaults to controller-runtime's built-in default (`15s`).                                                                                                       |
| _leader-election-renew-deadline_    | _duration_ | The duration that the acting leader will retry refreshing leadership before giving up. Must be parsable by [`time.ParseDuration`](https://pkg.go.dev/time#ParseDuration). Must be greater than the retry period and less than the lease duration. Increase this value if leader election is failing due to slow Kubernetes API server responses. If not set, defaults to controller-runtime's built-in default (`10s`). |
| _leader-election-retry-period_      | _duration_ | The duration the leader election clients should wait between action tries. Must be parsable by [`time.ParseDuration`](https://pkg.go.dev/time#ParseDuration). Must be less than the renew deadline. If not set, defaults to controller-runtime's built-in default (`2s`).                                                                                                               |
| _product-telemetry-disable_         | _bool_   | Disable the collection of product telemetry (Default: `false`).                                                                                                                                                                                                                                                                                                                          |
| _nginx-docker-secret_               | _list_   | The name of the NGINX docker registry Secret(s). Must exist in the same namespace that the NGINX Gateway Fabric control plane is running in (default namespace: nginx-gateway). |
| _plm-storage-url_                   | _string_ | The URL of the Policy Lifecycle Manager (PLM) storage service (HTTP or HTTPS). |
| _plm-storage-credentials-secret_    | _string_ | The name of the Secret containing the PLM storage S3 secret access key (`seaweedfs_admin_secret`). Must exist in the same namespace as the NGINX Gateway Fabric control plane (default: `nginx-gateway`), unless prefixed with `<NAMESPACE>/`. |
| _plm-storage-ca-secret_             | _string_ | The name of the Secret containing the CA certificate (`ca.crt`) for verifying the PLM storage TLS server certificate. Must exist in the same namespace as the NGINX Gateway Fabric control plane (default: `nginx-gateway`), unless prefixed with `<NAMESPACE>/`. |
| _plm-storage-client-ssl-secret_     | _string_ | The name of the Secret containing the client certificate and key (`tls.crt`/`tls.key`) for mutual TLS with PLM storage. Must exist in the same namespace as the NGINX Gateway Fabric control plane (default: `nginx-gateway`), unless prefixed with `<NAMESPACE>/`. |
| _plm-storage-skip-verify_           | _bool_   | Disable TLS certificate verification for PLM storage connections. Use for testing only (Default: `false`). |
| _usage-report-secret_               | _string_ | The name of the Secret containing the JWT for NGINX Plus usage reporting. Must exist in the same namespace that the NGINX Gateway Fabric control plane is running in (default namespace: nginx-gateway)                                                                                                                                                                                                                                                                                              |
| _usage-report-endpoint_           | _string_ | The endpoint of the NGINX Plus usage reporting server.                                                                                                                                                                                                                                                                                                                            |
| _usage-report-resolver_         | _string_ | The nameserver used to resolve the NGINX Plus usage reporting endpoint. Used with NGINX Instance Manager.                                                                                                                                                                                                                                                                                                     |
| _usage-report-skip-verify_          | _bool_   | Disable client verification of the NGINX Plus usage reporting server certificate.                                                                                                                                                                                                                                                                                                        |
| _usage-report-ca-secret_               | _string_ | The name of the Secret containing the NGINX Instance Manager CA certificate. Must exist in the same namespace that the NGINX Gateway Fabric control plane is running in (default namespace: nginx-gateway)                                                                                                                                                                                                                                                                                              |
| _usage-report-client-ssl-secret_               | _string_ | The name of the Secret containing the client certificate and key for authenticating with NGINX Instance Manager. Must exist in the same namespace that the NGINX Gateway Fabric control plane is running in (default namespace: nginx-gateway)                                                                                                                                                                                                                                                                                              |
| _usage-report-enforce-initial-report_          | _bool_   | Enables or disables the 180-day grace period for sending the initial usage report.                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| _snippets_                  | _bool_   | Enable Snippets feature through SnippetsFilter and SnippetsPolicy APIs. SnippetsFilters allow inserting NGINX configuration into the generated NGINX config for HTTPRoute and GRPCRoute resources. SnippetsPolicies allow inserting NGINX configuration into the generated NGINX config for Gateway resources. |
| _nginx-scc_                         | _string_ | The name of the SecurityContextConstraints to be used with the NGINX data plane Pods. Only applicable in OpenShift.                                                                                                                                                                                                                               |
| _nginx-one-dataplane-key-secret_    | _string_ | The name of the secret which holds the dataplane key that is required to authenticate with the NGINX One Console. Secret must exist in the same namespace that the NGINX Gateway Fabric control plane is running in (default namespace: nginx-gateway). |
| _nginx-one-telemetry-endpoint-host_ | _string_ | The endpoint host that the NGINX One Console telemetry metrics will be sent to. |
| _nginx-one-telemetry-endpoint-port_ | _int_    | The endpoint port that the NGINX One Console telemetry metrics will be sent to. |
| _nginx-one-tls-skip-verify_         | _bool_   | Skip TLS verification for NGINX One Console connections. |
| _nim-telemetry-endpoint-host_ | _string_ | The endpoint host that the NGINX Instance Manager telemetry metrics will be sent to. |
| _nim-telemetry-endpoint-port_ | _int_    | The endpoint port that the NGINX Instance Manager telemetry metrics will be sent to. |
| _gateway-api-inference-extension_   | _bool_   | Enable Gateway API Inference Extension support. Allows for configuring InferencePools to route traffic to AI workloads. (Default: `false`) |
| _external-load-balancer_            | _bool_   | Enable ExternalLoadBalancer support. Allows for fronting a Gateway with an external load balancer. Supported load balancers: F5 BIG-IP, through F5 Container Ingress Services. (Default: `false`) |
| _agent-tls-secret_                  | _string_ | The name of the base Secret containing TLS CA, certificate, and key for the NGINX Agent to securely communicate with the NGINX Gateway Fabric control plane. Must exist in the same namespace that the NGINX Gateway Fabric control plane is running in (default namespace: nginx-gateway). (Default `agent-tls`) |
| _endpoint-picker-disable-tls_       | _bool_   | Disables TLS when connecting to the EndpointPicker. Set to true only for development/testing or when using a service mesh for encryption. (Default: `false`) | 
| _endpoint-picker-tls-skip-verify_   | _bool_   | Disables server certificate verification when connecting to the EndpointPicker, if TLS is enabled. REQUIRED: Must be true until Gateway API Inference Extension EndpointPicker supports mounting certificates. (Default `true`) |
| _watch-namespaces_                  | _list_   | Comma-separated list of namespaces to watch for resources. If not set, all namespaces are watched. The controller's own namespace is always included. |
| _watch-secret-label-selector_       | _string_ | Label selector to restrict which Secrets are watched and cached by the controller (e.g. "gateway.nginx.org/watch=true"). If not set, all Secrets in the watch scope are watched. Users must label all Gateway-relevant Secrets (TLS certificates, etc.) with the chosen label before enabling this option to avoid breaking existing Gateway configurations. |
| _payload-processor_                 | _bool_   | Enable the PayloadProcessor API. PayloadProcessors enable declarative, ordered processing of HTTP request and response payloads by attaching to a Gateway or HTTPRoute, and are used to implement features such as Guardrails for AI workloads. |
| _cluster-domain_                    | _string_ | The DNS domain of your Kubernetes cluster. |

## Sleep

This command sleeps for specified duration, then exits.

_Usage_:

```shell
  gateway sleep [flags]
```

| Name     | Type            | Description                                                                                                                   |
| -------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| duration | `time.Duration` | Set the duration of sleep. Must be parsable by [`time.ParseDuration`](https://pkg.go.dev/time#ParseDuration). (default `30s`) |