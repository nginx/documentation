---
f5-content-type: how-to
f5-product: NGINX One Console
title: Add a file to an instance
canonical: /nginx-one-console/nginx-configs/one-instance/add-file/
toc: true
weight: 300
---

## Overview

{{< include "/nginx-one-console/add-file/overview.md" >}}

## Before you start

Before you add files in your configuration, ensure:

- You have [access to the NGINX One Console]({{< ref "/nginx-one-console/rbac/roles.md" >}}).
- NGINX instances are [properly registered]({{< ref "/nginx-one-console/getting-started.md#add-your-nginx-instances-to-nginx-one" >}}) with NGINX One Console.

## Important considerations

If your instance is a member of a Config Sync Group, changes that you make may be synchronized to other instances in that group.
For more information, see how you can [Manage Config Sync Groups]({{< ref "/nginx-one-console/nginx-configs/config-sync-groups/manage-config-sync-groups.md" >}}).

## Add a file

You can use the NGINX One Console to add a file to a specific instance. To do so:

1. Select the instance to manage.
1. Select the **Configuration** tab.

   {{< call-out class="tip" >}}

   {{< include "/nginx-one-console/add-file/edit-config-tip.md" >}}

   {{< /call-out >}}

1. Select **Edit Configuration**.
1. In the **Edit Configuration** window that appears, select **Add File**.

You now have multiple options, described in the sections which follow.

### New Configuration File

Enter the name of the desired configuration file, such as `abc.conf` and select **Add**. The configuration file appears in the **Edit Configuration** window.

### New SSL Certificate or CA Bundle

{{< include "/nginx-one-console/add-file/new-ssl-bundle.md" >}}

  {{< call-out class="tip" >}}

  Make sure to specify the path to your certificate in your NGINX configuration,
  with the `ssl_certificate` and `ssl_certificate_key` directives.

  {{< /call-out >}}

### Existing SSL Certificate or CA Bundle

{{< include "/nginx-one-console/add-file/existing-ssl-bundle.md" >}}

### Existing Log Profile

{{< include "/nginx-one-console/add-file/existing-log-profile.md" >}}

## See also

- [Create and manage data plane keys]({{< ref "/nginx-one-console/connect-instances/create-manage-data-plane-keys.md" >}})
- [Add an NGINX instance]({{< ref "/nginx-one-console/connect-instances/add-instance.md" >}})
- [Manage certificates]({{< ref "/nginx-one-console/nginx-configs/certificates/manage-certificates.md" >}})
