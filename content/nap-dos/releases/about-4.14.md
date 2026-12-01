---
title: F5 DoS for NGINX 4.14
canonical: /nginx-app-protect-dos/releases/about-4.14/
description: "Release notes for F5 DoS for NGINX 4.14, which adds support for NGINX Plus PLS.37.3.1.1 CR and includes bug fixes."
f5-keywords: "F5 DoS for NGINX, release notes, 4.14, NGINX Plus PLS.37.3.1.1 CR"
toc: true
weight: 2
f5-content-type: reference
f5-product: F5 DoS for NGINX
f5-summary: >
  Review what changed in F5 DoS for NGINX 4.14 and check whether your platform and NGINX Plus version are supported.
  Version 4.14 adds support for NGINX Plus PLS.37.3.1.1 CR and includes bug fixes.
---

F5 DoS for NGINX provides behavioral protection against denial-of-service (DoS) attacks for your web applications.

## Release 4.14

November 18, 2026

### New features

- NGINX Plus PLS.37.3.1.1 CR support

### Resolved issues

- Fixed an issue where the F5 DoS for NGINX service failed to start while NGINX was running.

### Supported packages

| Distribution name          | Package file                                                 |
| -------------------------- | ------------------------------------------------------------ |
| Alpine 3.22                | _app-protect-dos-37+4.14.0-r1.apk_                           |
| Amazon Linux 2023          | _app-protect-dos-37+4.14.0-1.amzn2023.ngx.x86_64.rpm_        |
| RHEL 8 and Rocky Linux 8   | _app-protect-dos-37+4.14.0-1.el8.ngx.x86_64.rpm_             |
| RHEL 9 and Rocky Linux 9   | _app-protect-dos-37+4.14.0-1.el9.ngx.x86_64.rpm_             |
| RHEL 10 and Rocky Linux 10 | _app-protect-dos-37+4.14.0-1.el10.ngx.x86_64.rpm_            |
| Debian 12                  | _app-protect-dos_37+4.14.0-1\~bookworm_amd64.deb_            |
| Debian 13                  | _app-protect-dos_37+4.14.0-1\~trixie_amd64.deb_              |
| Ubuntu 22.04               | _app-protect-dos_37+4.14.0-1\~jammy_amd64.deb_               |
| Ubuntu 24.04               | _app-protect-dos_37+4.14.0-1\~noble_amd64.deb_               |
| NGINX Plus                 | _NGINX Plus PLS.37.3 CR (based on NGINX Open Source 1.31.8)_ |

### Important notes

- F5 DoS for NGINX 4.14 is for the NGINX Plus PLS.37 [Continuous Release (CR)]({{< ref "nginx/releases.md#cr" >}}) track (37.3.x). It requires NGINX Plus **PLS.37.3**, whereas 4.13 requires **PLS.37.0**, a [Long-Term Support (LTS)]({{< ref "nginx/releases.md#lts" >}}) release. NGINX supports only the latest CR, so use the latest 37.3.x release. For more information about release tracks, see the [NGINX Plus release tracks]({{< ref "nginx/releases.md#release-tracks" >}}). Each `nginx-plus-module-appprotectdos` package depends on a virtual package named `nginx-plus-r<RELEASE>`. `<RELEASE>` is the NGINX Plus release number. Only the matching NGINX Plus release provides that package, so update F5 DoS for NGINX and NGINX Plus together.
- F5 DoS for NGINX 4.14 doesn't support Alpine 3.21. NGINX Plus PLS.37.3 no longer provides packages for that end-of-life release.
- On Debian and Ubuntu, `apt` installs only the newest `nginx-plus` and won't choose an older one. When you install a specific F5 DoS for NGINX version, pin `nginx-plus` too. Otherwise, the install fails with "Unable to correct problems, you have held broken packages". For the exact commands, see the [F5 DoS for NGINX Deployment Guide]({{< ref "/nap-dos/deployment-guide/learn-about-deployment.md" >}}).
- If you use L4 accelerated mitigation, pin `app-protect-dos-ebpf-manager` to the same version as `app-protect-dos`. An unpinned package installs the newest version, which can differ from your other packages.
