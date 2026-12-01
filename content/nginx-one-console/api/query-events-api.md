---
f5-content-type: reference
f5-product: NGINX One Console
title: Query security events through the API
canonical: /nginx-one-console/api/query-events-api/
description: "List F5 WAF for NGINX security events and run analytics queries through the NGINX One Console API."
weight: 200
toc: true
f5-keywords: "security events API, analytics API, F5 WAF for NGINX, app-protect, NGINX One Console API"
f5-summary: >
  Use the NGINX One Console API to list F5 WAF for NGINX security events and run analytics queries against the same data store the security dashboard uses.
  This article lists the available operations and points to the API reference for request and response details.
  The same filter fields and group-by dimensions used by the dashboard apply to every operation here.
f5-audience: developer
---

## Overview

Use the NGINX One Console API to query F5 WAF for NGINX security events programmatically. The API exposes the same security event store the security monitoring dashboard reads from, so any view you can build in the dashboard can also be reproduced through the API. Use the API to integrate WAF activity into your own dashboards, automated reports, Security Information and Event Management (SIEM) enrichment pipelines, or alerting workflows.

For the full request and response schema of each operation, including the supported filter fields and group-by dimensions, see the [API reference guide]({{< ref "/nginx-one-console/api/api-reference-guide.md" >}}).

## Operations

| Category | Operation | Purpose |
|---|---|---|
| Events | [List security events]({{< ref "/nginx-one-console/api/api-reference-guide/#operation/listSecurityEvents" >}}) | Returns a paginated list of F5 WAF for NGINX security events. Accepts `filter_fields`, a time range, and standard pagination parameters. |
| Events | [Get security event details]({{< ref "/nginx-one-console/api/api-reference-guide/#operation/getSecurityEvent" >}}) | Returns the full detail for a single security event by ID, including all triggered violations, signatures, threat campaign matches, and the raw matched request when available. |
| Attack analytics | [Query attack analytics]({{< ref "/nginx-one-console/api/api-reference-guide/#operation/queryAttackAnalytics" >}}) | Returns event counts grouped by an event-level dimension (`request_status`, `ip`, `country`, `policy`, `url`, `hostname`, and others). Supports filter fields, time range, group-by, and limit. |
| Attack analytics | [Query attack analytics time series]({{< ref "/nginx-one-console/api/api-reference-guide/#operation/queryAttackAnalyticsTimeSeries" >}}) | Returns the same counts bucketed over time. Use this to drive time-series widgets and trend reports. |
| Signature analytics | [Query signature analytics]({{< ref "/nginx-one-console/api/api-reference-guide/#operation/querySignatureAnalytics" >}}) | Returns event counts grouped by a signature-level dimension (`signature`, `accuracy`, `risk`, `cve`, `request_status`). Filtering on signature-level fields narrows results to events whose matching signatures pass the filter. |
| Signature analytics | [Query signature analytics time series]({{< ref "/nginx-one-console/api/api-reference-guide/#operation/querySignatureAnalyticsTimeSeries" >}}) | Returns the same counts bucketed over time. |
| Violation analytics | [Query violation analytics]({{< ref "/nginx-one-console/api/api-reference-guide/#operation/queryViolationAnalytics" >}}) | Returns event counts grouped by a violation-level dimension (`violation`, `sub_violation`, `context`, `context_key`, `context_value`). |

---

## References

For more information, see:

- [API reference guide]({{< ref "/nginx-one-console/api/api-reference-guide.md" >}})
- [Authentication]({{< ref "/nginx-one-console/api/authentication.md" >}})
- [Dashboard metrics reference]({{< ref "/nginx-one-console/waf-integration/waf-security-dashboard/dashboard-metrics-reference.md" >}})
- [Security monitoring overview]({{< ref "/nginx-one-console/waf-integration/waf-security-dashboard/security-monitoring-overview.md" >}})