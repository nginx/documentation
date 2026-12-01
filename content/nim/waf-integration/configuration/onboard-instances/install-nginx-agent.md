---
title: Install NGINX Agent
canonical: /nginx-instance-manager/waf-integration/configuration/onboard-instances/install-nginx-agent/
description: Install NGINX Agent on each F5 WAF for NGINX instance to connect it to F5 NGINX Instance Manager.
toc: true
weight: 100
f5-content-type: how-to
f5-product: NGINX Instance Manager
f5-summary: >
  Install NGINX Agent on each F5 WAF for NGINX instance to connect it to F5 NGINX Instance Manager.
  NGINX Agent enables the instance to receive security policy deployments and send event data to the NGINX Instance Manager control plane.
---

To onboard your F5 WAF for NGINX instances to F5 NGINX Instance Manager, install and configure NGINX Agent on each instance.

1. Use SSH to connect to an F5 WAF for NGINX instance.
   Repeat these steps for each instance you want to onboard.

1. Download the NGINX Agent package from your NGINX Instance Manager host and run the installation script.

   You can group instances that use the same version of F5 WAF for NGINX by including the optional `--instance-group` flag in the install command.

   {{< include "agent/installation/install-agent-api.md" >}}

{{< call-out class="note" title="Next steps" >}}
- [Configure NGINX Agent]({{< ref "/nim/waf-integration/configuration/onboard-instances/configure-nginx-agent.md" >}})
{{< /call-out >}}