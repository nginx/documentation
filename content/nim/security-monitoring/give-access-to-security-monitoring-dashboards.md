---
title: Add user access to Security Monitoring dashboards
canonical: /nginx-instance-manager/security-monitoring/give-access-to-security-monitoring-dashboards/
weight: 200
toc: true
f5-content-type: how-to
f5-product: NGINX Instance Manager
description: "Grant users access to Security Monitoring dashboards in F5 NGINX Instance Manager using role-based access control."
f5-summary: >
  Grant users access to the Security Monitoring dashboards in F5 NGINX Instance Manager by assigning the required RBAC permissions.
  Security Monitoring tracks activity on F5 WAF for NGINX instances; the dashboards show threat insights and help improve security policies.
---

## Overview

Security Monitoring tracks activity on F5 WAF for NGINX instances. The dashboards and logs show insights, detect threats, and help improve security policies.

This guide explains how to create a role to give users access to Security Monitoring and assign it to users or groups.

{{< call-out class="note" >}}
This guide follows the principle of least privilege, so users only get access to Security Monitoring. You can create roles with different permissions if needed.
{{< /call-out >}}

---

## Before you begin

Make sure you have the following:

- Your account must have access to User Management in F5 NGINX Instance Manager. Minimum permissions are:

  - **Module**: Settings
  - **Feature**: User Management
  - **Access**: `READ`, `CREATE`, `UPDATE`

- Use the following table to find the permissions you need:

  {{<table>}}

  | Module(s)                         | Feature(s)            | Access                     | Description                                                                                              |
  |-----------------------------------|-----------------------|----------------------------|----------------------------------------------------------------------------------------------------------|
  | Instance&nbsp;Manager <hr> Security&nbsp;Monitoring | Analytics <hr> Security&nbsp;Monitoring | `READ` <hr> `READ`            | Gives read-only access to Security Monitoring dashboards. Users cannot access NGINX Instance Manager or Settings. |
  | Instance&nbsp;Manager <hr> Security&nbsp;Monitoring <hr> Settings | Analytics <hr> Security&nbsp;Monitoring <hr> User Management | `READ` <hr> `READ` <hr> `CREATE`,&nbsp;`READ`,&nbsp;`UPDATE` | Users can view dashboards and manage accounts and roles.<br><br>{{< icon "lightbulb" >}} Best for "super-users" who manage dashboard access. Doesn't allow deleting accounts. |

  {{</table >}}

---

## Create a role

{{< include "nim/rbac/create-roles.md" >}}

---

## Assign the role

Assign the Security Monitoring role to users or groups.

---

### Assign the role to users

{{< include "nim/rbac/assign-roles-to-users.md" >}}

---

### Assign the role to user groups

{{< include "nim/rbac/assign-roles-to-user-groups.md" >}}
