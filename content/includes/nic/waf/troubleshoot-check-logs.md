---
f5-product: F5 NGINX Ingress Controller
f5-files:
- content/nic/integrations/waf/current/troubleshoot.md
- content/nic/integrations/waf/legacy/troubleshoot.md
---

F5 WAF for NGINX logs appear in the NGINX Ingress Controller logs when the F5 WAF for NGINX module is on. To view them, follow the steps in [Check NGINX Ingress Controller logs]({{< ref "/nic/troubleshooting/troubleshoot-common.md#check-nginx-ingress-controller-logs" >}}).

For F5 WAF for NGINX logs, look for messages starting with `APP_PROTECT`, for example:

```shell
2020/07/10 11:13:20 [notice] 17#17: APP_PROTECT { "event": "configuration_load_success", "software_version": "2.52.1", "completed_successfully":true,"attack_signatures_package":{"revision_datetime":"2020-06-18T10:11:32Z","version":"2020.06.18"}}
```
