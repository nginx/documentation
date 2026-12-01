---
title: Install the WAF compiler
canonical: /nginx-instance-manager/waf-integration/configuration/install-waf-compiler/install/
description: Install the WAF compiler on the F5 NGINX Instance Manager host to precompile security configurations for F5 WAF for NGINX.
toc: true
weight: 100
f5-content-type: how-to
f5-product: NGINX Instance Manager
f5-summary: >
  Install the WAF compiler on the F5 NGINX Instance Manager host so you can precompile security configurations before deployment.
  Install the WAF compiler before you create or deploy security policies and log profiles for F5 WAF for NGINX instances.
---

Use the WAF compiler to precompile security configurations in F5 NGINX Instance Manager before you deploy them to F5 WAF for NGINX instances.  
Precompiling configurations improves performance and reduces the risk of runtime errors.

Install the WAF compiler on the NGINX Instance Manager host only if you plan to compile configurations on the management plane.  
If you compile on the data plane, you can skip this step.

Each version of F5 WAF for NGINX has a corresponding WAF compiler version.  
If you manage multiple versions, install the matching compiler for each one on the NGINX Instance Manager host.

The WAF compiler installs to the `/opt` directory.  
Make sure this directory has the correct permissions so the owner can write to it. A typical permission setting of `0755` is sufficient.

To organize instances running the same version, you can create [instance groups]({{< ref "/nim/nginx-instances/manage-instance-groups" >}}).

For an overview of how the compiler works, see [Security bundle compilation]({{< ref "/nim/waf-integration/overview#security-bundle" >}}).

## Before you begin

{{< include "/nim/waf/nim-waf-before-you-begin.md" >}}

## WAF compiler version support

Use the following table to find the correct WAF compiler version for each release of F5 WAF for NGINX:

{{< include "/waf/waf-nim-compiler-support.md" >}}

{{< call-out class="note" >}}
Beginning with version 5.9.0, both the virtual machine and container installation packages are categorized under the 5.x.x tag.  
Earlier releases used 4.x.x for VM packages (for example, NAP 4.15.0, NAP 4.16.0) and 5.x.x for container packages (for example, NAP 5.7.0, NAP 5.8.0).
{{< /call-out >}}

## Install the WAF compiler

{{< tabs name="install-waf-compiler" >}}

{{% tab name="Debian/Ubuntu" %}}

1. Install the WAF compiler:

   ```shell
   sudo apt-get install nms-nap-compiler-v5.777.6
   ```

1. Append the `--force-overwrite` option after the first installation to install multiple compiler versions on the same system:

   ```shell
   sudo apt-get install nms-nap-compiler-v5.777.6 -o Dpkg::Options::="--force-overwrite"
   ```

1. {{< include "nim/waf/restart-nms-integrations.md" >}}

{{% /tab %}}

{{% tab name="RHEL/Oracle/Rocky 8" %}}

1. Download the `dependencies.repo` file to `/etc/yum.repos.d`:

   ```shell
   sudo wget -P /etc/yum.repos.d https://cs.nginx.com/static/files/dependencies.repo
   ```

1. Enable the CodeReady Builder repository:

   On RHEL 8, run:

   ```shell
   sudo dnf config-manager --set-enabled codeready-builder-for-rhel-8-rhui-rpms
   ```

   On Oracle Linux 8, run:

   ```shell
   sudo dnf config-manager --set-enabled ol8_codeready_builder
   ```

   On Rocky Linux 8, run:

   ```shell
   sudo dnf config-manager --set-enabled powertools
   ```

1. Install the WAF compiler:

   ```shell
   sudo dnf install nms-nap-compiler-v5.777.6
   ```

1. {{< include "nim/waf/restart-nms-integrations.md" >}}

{{% /tab %}}

{{% tab name="RHEL/Rocky 9" %}}

1. Download the `dependencies.repo` file to `/etc/yum.repos.d`:

   ```shell
   sudo wget -P /etc/yum.repos.d https://cs.nginx.com/static/files/dependencies.repo
   ```

1. Enable the CodeReady Builder repository:

   On RHEL 9, run:

   ```shell
   sudo dnf config-manager --set-enabled codeready-builder-for-rhel-9-rhui-rpms
   ```

   On Rocky Linux 9, run:

   ```shell
   sudo dnf config-manager --set-enabled crb
   ```

1. Install the WAF compiler:

   ```shell
   sudo dnf install nms-nap-compiler-v5.777.6
   ```

1. {{< include "nim/waf/restart-nms-integrations.md" >}}

{{% /tab %}}

{{% tab name="RHEL/Rocky 10" %}}

1. Download the `dependencies.repo` file to `/etc/yum.repos.d`:

   ```shell
   sudo wget -P /etc/yum.repos.d https://cs.nginx.com/static/files/dependencies.repo
   ```

1. Enable the CodeReady Builder repository:

   On RHEL 10, run:

   ```shell
   sudo dnf config-manager --set-enabled codeready-builder-for-rhel-10-rhui-rpms
   ```

   On Rocky Linux 10, run:

   ```shell
   sudo dnf config-manager --set-enabled crb
   ```

1. Install the WAF compiler:

   ```shell
   sudo dnf install nms-nap-compiler-v5.777.6
   ```

1. {{< include "nim/waf/restart-nms-integrations.md" >}}


{{< call-out class="important" title="Known issue for nms-nap-compiler-v5.690.0" >}}
If the log contains the `Can't locate JSON/XS.pm` error message during policy compilation, install the `perl-JSON-XS` package manually.

   ```shell
   sudo yum install perl-JSON-XS
   ```
{{< /call-out >}}

{{% /tab %}}

{{< /tabs >}}

{{< call-out class="important" title="Known issue for auto-downloaded nms-nap-compiler-v5.690.0" >}}
If you see the following error message in the UI:
```text
<instance_name>: failed building config payload: policy compilation failed for deployment <deployment_id> due to integrations service error: compiler controller error: exit status 1
```

And the log contains one of the following error messages:

For Debian or Ubuntu-based systems:

```text
/usr/bin/perl: symbol lookup error: /opt/nms-nap-compiler/app_protect-5.690.0/bin/../lib/perl/auto/F5/PatternMatching/PatternMatching.so: undefined symbol: _ZN3re23RE2C1ESt17basic_string_viewIcSt11char_traitsIcEERKNS0_7OptionsE
```

For RHEL-based systems:

```text
Can't load '/opt/nms-nap-compiler/app_protect-5.690.0/bin/../lib/perl/auto/F5/PatternMatching/PatternMatching.so' for module F5::PatternMatching: libre2.so.11: cannot open shared object file: No such file or directory at /usr/lib64/perl5/DynaLoader.pm
```

**Workaround**: Run the following command:
   ```shell
   sudo bash -c '
   cd /opt/nms-nap-compiler/app_protect-5.690.0/lib && \
   ln -sfn libre2.so.11.0.0 libre2.so.11 && \
   ln -sfn libprotobuf.so.3.21.12.0 libprotobuf.so.32 && \
   ln -sfn libprotobuf.so.32 libprotobuf.so
   '
   ```
{{< /call-out >}}
