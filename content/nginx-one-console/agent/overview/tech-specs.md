---
title: Technical Specifications
canonical: /nginx-one-console/agent/overview/tech-specs/
toc: false
weight: 200
f5-content-type: reference
f5-product: NGINX Agent
---

NGINX Agent is designed to operate efficiently on any system that meets the standard
hardware requirements for running NGINX itself. This ensures compatibility, stability,
and performance aligned with the NGINX core platform:

### Supported distributions

{{< table >}}

| Distribution                        | Supported on Agent                                                                                         |
|-------------------------------------|------------------------------------------------------------------------------------------------------------|
| AlmaLinux                           | 8 (x86_64, aarch64) <br> 9 (x86_64, aarch64) <br> 10 (x86_64, aarch64)                                     |
| Alpine Linux                        | 3.20 (x86_64, aarch64) <br> 3.21 (x86_64, aarch64) <br> 3.22 (x86_64, aarch64) <br> 3.23 (x86_64, aarch64) |
| Amazon Linux                        | 2023 (x86_64, aarch64)                                                                                     |                       
| Amazon Linux 2                      | LTS (x86_64, aarch64)                                                                                      |                       
| CentOS                              | **Not supported**                                                                                          |                     
| Debian                              | 11 (x86_64, aarch64) <br> 12 (x86_64, aarch64) <br> 13 (x86_64, aarch64) **(new)**                         |
| FreeBSD                             | **Not supported**                                                                                          |
| Oracle Linux                        | 8.1+ (x86_64, aarch64) <br> 9 (x86_64) <br> 10 (x86_64)                                                    |
| Red Hat Enterprise Linux (RHEL)     | 8.1+ (x86_64, aarch64) <br> 9.0+ (x86_64, aarch64) <br> 10.0+ (x86_64, aarch64)                            |
| Rocky Linux                         | 8 (x86_64, aarch64) <br> 9 (x86_64, aarch64) <br> 10 (x86_64, aarch64)                                     |
| SUSE Linux Enterprise Server (SLES) | 15 SP2+ (x86_64) <br> 16 SP2+ (x86_64) **(new)**                                                           |
| Ubuntu                              | 22.04 LTS (x86_64, aarch64) <br> 24.04 LTS (x86_64, aarch64) <br> 25.04 LTS (x86_64, aarch64) <br> 25.10 LTS (x86_64, aarch64) **(new)** |

{{< /table >}}

To see the detailed technical specifications for NGINX Plus, refer to the official
[NGINX Plus documentation]({{< ref "/nginx/technical-specs.md" >}}).

### Supported telemetry

NGINX Agent runs with an embedded OpenTelemetry Collector that provides the following telemetry:

{{< table >}}

| Product               | Metrics | Logs | Traces |
|-----------------------|---------|------|--------|
| **NGINX Open Source** | Yes     | No   | No     |
| **NGINX Plus**        | Yes     | No   | No     |
| **F5 WAF for NGINX** | No      | Yes  | No     |
| **NGINX Agent**       | No      | No   | No     |

{{< /table >}}

### Recommended hardware

For recommended hardware, see the
[Sizing guide for deploying NGINX Plus on bare metal servers](https://www.f5.com/pdf/deployment-guide/Sizing-Guide-for-Deploying-NGINX-Plus-on-Bare-Metal-Servers-2019-11-09.pdf).
