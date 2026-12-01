---
title: Check publication status
canonical: /nginx-instance-manager/waf-integration/policies-and-logs/publish/check-publication-status/
description: Verify the deployment status of published F5 WAF for NGINX security policies, log profiles, and related updates in F5 NGINX Instance Manager.
toc: true
weight: 200
f5-content-type: how-to
f5-product: NGINX Instance Manager
f5-summary: >
  Check the deployment status of published F5 WAF for NGINX security updates in F5 NGINX Instance Manager using the REST API.
  These endpoints confirm whether policies, log profiles, and other security configurations were successfully applied to instances or instance groups.
---

After you publish security updates, you can check their deployment status using the F5 NGINX Instance Manager REST API.

These endpoints help you verify whether security policies, log profiles, and other configurations were successfully deployed to instances or instance groups.

{{< call-out class="note" title="Access the REST API" >}}
{{< include "nim/how-to-access-nim-api.md" >}}
{{< /call-out >}}

---

### Check publication status for a security policy

To view deployment status for a specific policy, send a `GET` request to the Security Deployments Associations API using the policy name.

| Method | Endpoint                                                           |
|--------|--------------------------------------------------------------------|
| GET    | `/api/platform/v1/security/deployments/associations/{policy-name}` |

Example:

```shell
curl -X GET "https://<NIM_FQDN>/api/platform/v1/security/deployments/associations/ignore-xss" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Replace `<NIM_FQDN>` with the fully qualified domain name (FQDN) of your NGINX Instance Manager host and `<ACCESS_TOKEN>` with your access token.

In the response, check the `lastDeploymentDetails` field under `instance` or `instanceGroup.instances` for deployment results.

---

### Check publication status for a security log profile

| Method | Endpoint                                                                            |
|--------|-------------------------------------------------------------------------------------|
| GET    | `/api/platform/v1/security/deployments/logprofiles/associations/{log-profile-name}` |

Example:

```shell
curl -X GET "https://<NIM_FQDN>/api/platform/v1/security/deployments/logprofiles/associations/default-log" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

The response includes a `lastDeploymentDetails` field for each instance or instance group.

---

### Check status for a specific instance

To view deployment status for a specific instance, provide the system UID and instance UID.

| Method | Endpoint                                                         |
|--------|------------------------------------------------------------------|
| GET    | `/api/platform/v1/systems/{system_uid}/instances/{instance_uid}` |

Example:

```shell
curl -X GET "https://<NIM_FQDN>/api/platform/v1/systems/{system_uid}/instances/{instance_uid}" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Replace `{system_uid}` with the unique identifier (UID) of the system and `{instance_uid}` with the unique identifier (UID) of the instance.

In the response, the `lastDeploymentDetails` field shows deployment status, timestamps, and any related error messages.

---

### Check deployment result by deployment ID

When you use the Publish API to [publish security content](#publish-policy), NGINX Instance Manager assigns a deployment ID to the request.  
You can use this ID to check the final result of the publication.

| Method | Endpoint                                                         |
|--------|------------------------------------------------------------------|
| GET    | `/api/platform/v1/systems/instances/deployments/{deployment_id}` |

Example:

```shell
curl -X GET "https://<NIM_FQDN>/api/platform/v1/systems/instances/deployments/{deployment_id}" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Replace `{deployment_id}` with the ID of the deployment.

The response includes detailed deployment information, including success or failure status and any compiler error messages.
