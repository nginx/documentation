---
title: "Changelog"
description: >
  Review F5 WAF for NGINX releases in 2026, including new features and resolved issues.
  Use this changelog to identify changes before you upgrade.
url: /waf/changelog/
canonical: /waf/changelog/
weight: 600
f5-landing-page: true
f5-content-type: reference
f5-product: F5 WAF for NGINX
f5-keywords: "F5 WAF for NGINX, changelog, release notes, 2026, 5.16.4, 5.14.6, resolved issues"
f5-personas: [devops, netops, secops, support]
cascade:
  nollms: true
---

This changelog lists all of the information for F5 WAF for NGINX releases in 2026.

For older releases, check the changelogs for previous years: [2025]({{< ref "/waf/changelog/2025.md" >}}), [2024]({{< ref "/waf/changelog/2024.md" >}}), [2023]({{< ref "/waf/changelog/2023.md" >}}).

## F5 WAF for NGINX 5.16.4

Release date: _December 9, 2026_.

### Important notes

- This is a patch release, not a full feature release.
- This release uses F5 NGINX Plus R37.3 and NGINX Open Source 1.31.11.

### Resolved issues

- Fixed an issue where the enforcer stopped unexpectedly.
  The issue occurred with bot defense, JSON security logs, and large browser version numbers.
- Updated NGINX Open Source to version 1.31.11.

## F5 WAF for NGINX 5.16.3

Release date: _November 23rd, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- Updated NGINX Plus and NGINX Open Source to newer versions.

## F5 WAF for NGINX 5.16.2

Release date: _November 18th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- Fixed a memory leak during request processing under some conditions.
- Reduced CPU usage during security logging.
- Upgraded the Go compiler to version 1.26.11.

## F5 WAF for NGINX 5.16.1

Released _October 28th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- Updated the Brotli package to address a security issue.
- Fixed bugs and security issues.

## F5 WAF for NGINX 5.16.0

Released _October 14th, 2026_.

### New features

- Added support for Device ID.
- Added support for browser challenges, including client-side integrity (JavaScript challenge) and CAPTCHA.

### Important notes

- Starting with F5 WAF for NGINX 5.16.0, the `waf-enforcer` and `waf-config-mgr` Docker images are based on Ubuntu 26.04.

### Resolved issues

- 15874 - Fixed an issue loading gRPC policies after an enforcer restart
- 15928 - Fixed an issue where TLS peer disconnects could terminate the IP reputation daemon
- Fixed bugs and security issues.

## F5 WAF for NGINX 5.15

Released _September 2nd, 2026_.

### New features

- Added support for Alpine 3.24
- Added support for NGINX Plus R37.1

### Important notes

- Debian 11 is no longer supported

### Resolved issues

- 15220 - Fixed an issue where a redirect action configured with a wildcard was not applied as expected
- Upgraded the Go compiler to 1.26.6

### Packages

{{< table >}}

| Distribution name              | NGINX Open Source (5.15)                                                | NGINX Plus (5.15)                                                    | NGINX Plus (5.15)                                         |
| ------------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| Alpine 3.22                    | _app-protect-module-oss-1.31.4+5.715.0-r1.apk_                         | _app-protect-module-plus-37.1.5.715.0-r1.apk_                       | _app-protect-37.1.5.715.0-r1.apk_                        |
| Alpine 3.24                    | _app-protect-module-oss-1.31.4+5.715.0-r1.apk_                         | _app-protect-module-plus-37.1.5.715.0-r1.apk_                       | _app-protect-37.1.5.715.0-r1.apk_                        |
| Amazon Linux 2023              | _app-protect-module-oss-1.31.4+5.715.0-1.amzn2023.ngx.x86_64.rpm_      | _app-protect-module-plus-37.1+5.715.0-1.amzn2023.ngx.x86_64.rpm_    | _app-protect-37.1+5.715.0-1.amzn2023.ngx.x86_64.rpm_     |
| Debian 12                      | _app-protect-module-oss_1.31.4+5.715.0-1\~bookworm_amd64.deb_          | _app-protect-module-plus_37.1+5.715.0-1\~bookworm_amd64.deb_        | _app-protect_37.1+5.715.0-1\~bookworm_amd64.deb_         |
| Debian 13                      | _app-protect-module-oss_1.31.4+5.715.0-1\~trixie_amd64.deb_            | _app-protect-module-plus_37.1+5.715.0-1\~trixie_amd64.deb_          | _app-protect_37.1+5.715.0-1\~trixie_amd64.deb_           |
| Ubuntu 22.04                   | _app-protect-module-oss_1.31.4+5.715.0-1\~jammy_amd64.deb_             | _app-protect-module-plus_37.1+5.715.0-1\~jammy_amd64.deb_           | _app-protect_37.1+5.715.0-1\~jammy_amd64.deb_            |
| Ubuntu 24.04                   | _app-protect-module-oss_1.31.4+5.715.0-1\~noble_amd64.deb_             | _app-protect-module-plus_37.1+5.715.0-1\~noble_amd64.deb_           | _app-protect_37.1+5.715.0-1\~noble_amd64.deb_            |
| Ubuntu 26.04                   | _app-protect-module-oss_1.31.4+5.715.0-1\~resolute_amd64.deb_          | _app-protect-module-plus_37.1+5.715.0-1\~resolute_amd64.deb_        | _app-protect_37.1+5.715.0-1\~resolute_amd64.deb_         |
| Oracle Linux 8                 | _app-protect-module-oss-1.31.4+5.715.0-1.el8.ngx.x86_64.rpm_           | _app-protect-module-plus-37.1+5.715.0-1.el8.ngx.x86_64.rpm_         | _app-protect-37.1+5.715.0-1.el8.ngx.x86_64.rpm_          |
| RHEL 8 and Rocky Linux 8       | _app-protect-module-oss-1.31.4+5.715.0-1.el8.ngx.x86_64.rpm_           | _app-protect-module-plus-37.1+5.715.0-1.el8.ngx.x86_64.rpm_         | _app-protect-37.1+5.715.0-1.el8.ngx.x86_64.rpm_          |
| RHEL 9 and Rocky Linux 9       | _app-protect-module-oss-1.31.4+5.715.0-1.el9.ngx.x86_64.rpm_           | _app-protect-module-plus-37.1+5.715.0-1.el9.ngx.x86_64.rpm_         | _app-protect-37.1+5.715.0-1.el9.ngx.x86_64.rpm_          |
| RHEL 10 and Rocky Linux 10     | _app-protect-module-oss-1.31.4+5.715.0-1.el10.ngx.x86_64.rpm_          | _app-protect-module-plus-37.1+5.715.0-1.el10.ngx.x86_64.rpm_        | _app-protect-37.1+5.715.0-1.el10.ngx.x86_64.rpm_         |

{{< /table >}}

## F5 WAF for NGINX 5.14.6

Release date: _December 9, 2026_.

### Important notes

- This is a patch release, not a full feature release.
- This release uses NGINX Plus R37.0 and NGINX Open Source 1.31.11.

### Resolved issues

- Fixed an issue where the enforcer stopped unexpectedly.
  The issue occurred with bot defense, JSON security logs, and large browser version numbers.
- Updated NGINX Open Source to version 1.31.11.

## F5 WAF for NGINX 5.14.5

Release date: _November 23rd, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- Updated NGINX Plus and NGINX Open Source to newer versions.

## F5 WAF for NGINX 5.14.4

Release date: _November 18th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- Fixed a memory leak during request processing under some conditions.
- Reduced CPU usage during security logging.
- Upgraded the Go compiler to version 1.26.11.

## F5 WAF for NGINX 5.14.3

Released _October 28th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- Updated the Brotli package to address a security issue.
- Fixed bugs and security issues.

## F5 WAF for NGINX 5.14.2

Released _October 14th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- Fixed bugs and security issues.

## F5 WAF for NGINX 5.14.1

Released _September 2nd, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- 15004 - Fixed an issue where a security violation could report an incorrect parameter value in its details
- Upgraded the Go compiler to 1.26.6

## F5 WAF for NGINX 5.14

Released _July 31st, 2026_.

### New features

- Added support for Rocky Linux 10
- Added support for Ubuntu 26.04 (Resolute Raccoon)
- Upgraded the Go compiler to 1.26.5

### Resolved issues

- 14828 - Added `SECURITY_WAF_VIOLATION_TRANSPARENT` to the `$app_protect_outcome_reason` access log variable for parity with the security log
- 14924 - Fixed an out-of-memory condition when logging to a file on a memory-backed (tmpfs) mount
- 14990 - Fixed defunct (zombie) `cp` processes and race conditions during NGINX configuration reload
- Security hardening across the BD core and parsers

### Packages

{{< table >}}

| Distribution name              | NGINX Open Source (5.14)                                                | NGINX Plus (5.14)                                                    | NGINX Plus (5.14)                                         |
| ------------------------------ | ----------------------------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| Alpine 3.22                    | _app-protect-module-oss-1.31.3+5.690.0-r1.apk_                         | _app-protect-module-plus-37.0.5.690.0-r1.apk_                       | _app-protect-37.0.5.690.0-r1.apk_                        |
| Amazon Linux 2023              | _app-protect-module-oss-1.31.3+5.690.0-1.amzn2023.ngx.x86_64.rpm_      | _app-protect-module-plus-37.0+5.690.0-1.amzn2023.ngx.x86_64.rpm_    | _app-protect-37.0+5.690.0-1.amzn2023.ngx.x86_64.rpm_     |
| Debian 11                      | _app-protect-module-oss_1.31.3+5.690.0-1\~bullseye_amd64.deb_          | _app-protect-module-plus_37.0+5.690.0-1\~bullseye_amd64.deb_        | _app-protect_37.0+5.690.0-1\~bullseye_amd64.deb_         |
| Debian 12                      | _app-protect-module-oss_1.31.3+5.690.0-1\~bookworm_amd64.deb_          | _app-protect-module-plus_37.0+5.690.0-1\~bookworm_amd64.deb_        | _app-protect_37.0+5.690.0-1\~bookworm_amd64.deb_         |
| Debian 13                      | _app-protect-module-oss_1.31.3+5.690.0-1\~trixie_amd64.deb_            | _app-protect-module-plus_37.0+5.690.0-1\~trixie_amd64.deb_          | _app-protect_37.0+5.690.0-1\~trixie_amd64.deb_           |
| Ubuntu 22.04                   | _app-protect-module-oss_1.31.3+5.690.0-1\~jammy_amd64.deb_             | _app-protect-module-plus_37.0+5.690.0-1\~jammy_amd64.deb_           | _app-protect_37.0+5.690.0-1\~jammy_amd64.deb_            |
| Ubuntu 24.04                   | _app-protect-module-oss_1.31.3+5.690.0-1\~noble_amd64.deb_             | _app-protect-module-plus_37.0+5.690.0-1\~noble_amd64.deb_           | _app-protect_37.0+5.690.0-1\~noble_amd64.deb_            |
| Ubuntu 26.04                   | _app-protect-module-oss_1.31.3+5.690.0-1\~resolute_amd64.deb_          | _app-protect-module-plus_37.0+5.690.0-1\~resolute_amd64.deb_        | _app-protect_37.0+5.690.0-1\~resolute_amd64.deb_         |
| Oracle Linux 8                 | _app-protect-module-oss-1.31.3+5.690.0-1.el8.ngx.x86_64.rpm_           | _app-protect-module-plus-37.0+5.690.0-1.el8.ngx.x86_64.rpm_         | _app-protect-37.0+5.690.0-1.el8.ngx.x86_64.rpm_          |
| RHEL 8 and Rocky Linux 8       | _app-protect-module-oss-1.31.3+5.690.0-1.el8.ngx.x86_64.rpm_           | _app-protect-module-plus-37.0+5.690.0-1.el8.ngx.x86_64.rpm_         | _app-protect-37.0+5.690.0-1.el8.ngx.x86_64.rpm_          |
| RHEL 9 and Rocky Linux 9       | _app-protect-module-oss-1.31.3+5.690.0-1.el9.ngx.x86_64.rpm_           | _app-protect-module-plus-37.0+5.690.0-1.el9.ngx.x86_64.rpm_         | _app-protect-37.0+5.690.0-1.el9.ngx.x86_64.rpm_          |
| RHEL 10 and Rocky Linux 10     | _app-protect-module-oss-1.31.3+5.690.0-1.el10.ngx.x86_64.rpm_          | _app-protect-module-plus-37.0+5.690.0-1.el10.ngx.x86_64.rpm_        | _app-protect-37.0+5.690.0-1.el10.ngx.x86_64.rpm_         |

{{< /table >}}

## F5 WAF for NGINX 5.13.4

Released _July 15st, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- 15048 - Upgrade NGINX OSS to 1.31.3
- 15033 - Upgrade Go compiler to 1.26.5
- 15036 - Improved local security log handling on memory-backed mounts
- 15035 - Fixed NGINX reload race conditions during configuration reload

## F5 WAF for NGINX 5.13.3

Released _July 1st, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- 14800 - Fixed an issue in response handling after configuration reload
- 14870 - Fixed an issue in request parsing for specific malformed input scenarios
- 14878 - Fixed a cookie parsing issue

## F5 WAF for NGINX 5.13.2

Released _June 18th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- Upgrade NGINX OSS to 1.31.2
- Upgrade Go compiler to 1.26.4

## F5 WAF for NGINX 5.13.1

Released _May 21th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- 14197 - Upgrade Go compiler to 1.26.3
- 14546 - Fixed an issue and improved traffic handling with rule override

## F5 WAF for NGINX 5.13

Released _May 14th, 2026_.

### New features

- Added support for Debian 13
- Added support for NGINX Plus R37.0

### Resolved issues

- 14197 - Upgrade Go compiler to 1.26.2
- 14043 - Wrong value in total memory used under bd-socket-plugin
- 14078 - Remove Mojolicious test files from the product
- 14147 - Fix recompilation race condition 
- 14002 - The bd_cfg_manifest consumed with a corrupted record length header

### Packages

{{< table >}}

| Distribution name        | NGINX Open Source (5.13)                                          |  NGINX Plus (5.13)                                               | NGINX Plus (5.13)                                    |
| ------------------------ | ----------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------- |
| Alpine 3.22              | _app-protect-module-oss-1.29.8.5.635.0-r1.apk_                    | _app-protect-module-plus-37.0.5.635.0-r1.apk_                    | _app-protect-37.0.5.635.0-r1.apk_                    |
| Amazon Linux 2023        | _app-protect-module-oss-1.29.8+5.635.0-1.amzn2023.ngx.x86_64.rpm_ | _app-protect-module-plus-37.0+5.635.0-1.amzn2023.ngx.x86_64.rpm_ | _app-protect-37.0+5.635.0-1.amzn2023.ngx.x86_64.rpm_ |
| Debian 11                | _app-protect-module-oss_1.29.8+5.635.0-1\~bullseye_amd64.deb_     | _app-protect-module-plus_37.0+5.635.0-1\~bullseye_amd64.deb_     | _app-protect_37.0+5.635.0-1\~bullseye_amd64.deb_     |
| Debian 12                | _app-protect-module-oss_1.29.8+5.635.0-1\~bookworm_amd64.deb_     | _app-protect-module-plus_37.0+5.635.0-1\~bookworm_amd64.deb_     | _app-protect_37.0+5.635.0-1\~bookworm_amd64.deb_     |
| Debian 13                | _app-protect-module-oss_1.29.8+5.635.0-1\~trixie_amd64.deb_       | _app-protect-module-plus_37.0+5.635.0-1\~trixie_amd64.deb_       | _app-protect_37.0+5.635.0-1\~trixie_amd64.deb_       |
| Ubuntu 22.04             | _app-protect-module-oss_1.29.8+5.635.0-1\~jammy_amd64.deb_        | _app-protect-module-plus_37.0+5.635.0-1\~jammy_amd64.deb_        | _app-protect_37.0+5.635.0-1\~jammy_amd64.deb_        |
| Ubuntu 24.04             | _app-protect-module-oss_1.29.8+5.635.0-1\~noble_amd64.deb_        | _app-protect-module-plus_37.0+5.635.0-1\~noble_amd64.deb_        | _app-protect_37.0+5.635.0-1\~noble_amd64.deb_        |
| Oracle Linux 8           | _app-protect-module-oss-1.29.8+5.635.0-1.el8.ngx.x86_64.rpm_      | _app-protect-module-plus-37.0+5.635.0-1.el8.ngx.x86_64.rpm_      | _app-protect-37.0+5.635.0-1.el8.ngx.x86_64.rpm_      |
| RHEL 8 and Rocky Linux 8 | _app-protect-module-oss-1.29.8+5.635.0-1.el8.ngx.x86_64.rpm_      | _app-protect-module-plus-37.0+5.635.0-1.el8.ngx.x86_64.rpm_      | _app-protect-37.0+5.635.0-1.el8.ngx.x86_64.rpm_      |
| RHEL 9 and Rocky Linux 9 | _app-protect-module-oss-1.29.8+5.635.0-1.el9.ngx.x86_64.rpm_      | _app-protect-module-plus-37.0+5.635.0-1.el9.ngx.x86_64.rpm_      | _app-protect-37.0+5.635.0-1.el9.ngx.x86_64.rpm_      |
| RHEL 10 and Rocky Linux 10 | _app-protect-module-oss-1.29.8+5.635.0-1.el10.ngx.x86_64.rpm_     | _app-protect-module-plus-37.0+5.635.0-1.el10.ngx.x86_64.rpm_     | _app-protect-37.0+5.635.0-1.el10.ngx.x86_64.rpm_     |

{{< /table >}}

## F5 WAF for NGINX 5.12.1

Released _March 31th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- 14052 - Upgrade Go compiler to 1.26.1
- 14036 - Fix a cookie parser issue

### Packages

{{< table >}}

| Distribution name        | NGINX Open Source (5.12)                                           |  NGINX Plus (5.12)                                              | NGINX Plus (5.12)                                |
| ------------------------ | ----------------------------------------------------------------- | -------------------------------------------------------------- |----------------------------------------------------|
| Alpine 3.22              | _app-protect-module-oss-1.29.3+5.607.1-r1.apk_                    | _app-protect-module-plus-36+5.607.1-r1.apk_                    | _app-protect-36.5.607.1-r1.apk_                    |
| Amazon Linux 2023        | _app-protect-module-oss-1.29.3+5.607.1-1.amzn2023.ngx.x86_64.rpm_ | _app-protect-module-plus-36+5.607.1-1.amzn2023.ngx.x86_64.rpm_ | _app-protect-36+5.607.1-1.amzn2023.ngx.x86_64.rpm_ |
| Debian 11                | _app-protect-module-oss_1.29.3+5.607.1-1\~bullseye_amd64.deb_     | _app-protect-module-plus_36+5.607.1--1\~bullseye_amd64.deb_    | _app-protect_36+5.607.1-1\~bullseye_amd64.deb_     |
| Debian 12                | _app-protect-module-oss_1.29.3+5.607.1-1\~bookworm_amd64.deb_     | _app-protect-module-plus_36+5.607.1--1\~bookworm_amd64.deb_    | _app-protect_36+5.607.1-1\~bookworm_amd64.deb_     |
| Oracle Linux 8           | _app-protect-module-oss-1.29.3+5.607.1-1.el8.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.607.1-1.el8.ngx.x86_64.rpm_      | _app-protect-36+5.607.1-1.el8.ngx.x86_64.rpm_      |
| Ubuntu 22.04             | _app-protect-module-oss_1.29.3+5.607.1-1\~jammy_amd64.deb_        | _app-protect-module-plus_36+5.607.1--1\~jammy_amd64.deb_       | _app-protect_36+5.607.1-1\~jammy_amd64.deb_        |
| Ubuntu 24.04             | _app-protect-module-oss_1.29.3+5.607.1-1\~noble_amd64.deb_        | _app-protect-module-plus_36+5.607.1--1\~noble_amd64.deb_       | _app-protect_36+5.607.1-1\~noble_amd64.deb_        |
| RHEL 8 and Rocky Linux 8 | _app-protect-module-oss-1.29.3+5.607.1-1.el8.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.607.1-1.el8.ngx.x86_64.rpm_      | _app-protect-36+5.607.1-1.el8.ngx.x86_64.rpm_      |
| RHEL 9 and Rocky Linux 9 | _app-protect-module-oss-1.29.3+5.607.1-1.el9.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.607.1-1.el9.ngx.x86_64.rpm_      | _app-protect-36+5.607.1-1.el9.ngx.x86_64.rpm_      |
| RHEL 10                  | _app-protect-module-oss-1.29.3+5.607.1-1.el10.ngx.x86_64.rpm_     | _app-protect-module-plus-36+5.607.1-1.el10.ngx.x86_64.rpm_     | _app-protect-36+5.607.1-1.el10.ngx.x86_64.rpm_     |

{{< /table >}}

## F5 WAF for NGINX 5.12

Released _March 23th, 2026_.

### New features

- Added support for RHEL 10

### Resolved issues

- 13383 - gRPC disable signatures and meta chars scan on byte fields
- 13952 - The ip-address-lists feature doesn't work when processed by the express compiler
- 13845 - Fix perl toolchain inclusions for RHEL 8+
- 13466 - Make SOCK_RCV_BUF_SIZE_MAX_SIZE configurable
- 13948 - Discrepancy in schema generation for dynamic object fields that are stored as JSON

### Packages

{{< table >}}

| Distribution name        | NGINX Open Source (5.12)                                           |  NGINX Plus (5.12)                                              | NGINX Plus (5.12)                                |
| ------------------------ | ----------------------------------------------------------------- | -------------------------------------------------------------- |----------------------------------------------------|
| Alpine 3.22              | _app-protect-module-oss-1.29.3+5.607.0-r1.apk_                    | _app-protect-module-plus-36+5.607.0-r1.apk_                    | _app-protect-36.5.607.0-r1.apk_                    |
| Amazon Linux 2023        | _app-protect-module-oss-1.29.3+5.607.0-1.amzn2023.ngx.x86_64.rpm_ | _app-protect-module-plus-36+5.607.0-1.amzn2023.ngx.x86_64.rpm_ | _app-protect-36+5.607.0-1.amzn2023.ngx.x86_64.rpm_ |
| Debian 11                | _app-protect-module-oss_1.29.3+5.607.0-1\~bullseye_amd64.deb_     | _app-protect-module-plus_36+5.607.0--1\~bullseye_amd64.deb_    | _app-protect_36+5.607.0-1\~bullseye_amd64.deb_     |
| Debian 12                | _app-protect-module-oss_1.29.3+5.607.0-1\~bookworm_amd64.deb_     | _app-protect-module-plus_36+5.607.0--1\~bookworm_amd64.deb_    | _app-protect_36+5.607.0-1\~bookworm_amd64.deb_     |
| Oracle Linux 8           | _app-protect-module-oss-1.29.3+5.607.0-1.el8.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.607.0-1.el8.ngx.x86_64.rpm_      | _app-protect-36+5.607.0-1.el8.ngx.x86_64.rpm_      |
| Ubuntu 22.04             | _app-protect-module-oss_1.29.3+5.607.0-1\~jammy_amd64.deb_        | _app-protect-module-plus_36+5.607.0--1\~jammy_amd64.deb_       | _app-protect_36+5.607.0-1\~jammy_amd64.deb_        |
| Ubuntu 24.04             | _app-protect-module-oss_1.29.3+5.607.0-1\~noble_amd64.deb_        | _app-protect-module-plus_36+5.607.0--1\~noble_amd64.deb_       | _app-protect_36+5.607.0-1\~noble_amd64.deb_        |
| RHEL 8 and Rocky Linux 8 | _app-protect-module-oss-1.29.3+5.607.0-1.el8.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.607.0-1.el8.ngx.x86_64.rpm_      | _app-protect-36+5.607.0-1.el8.ngx.x86_64.rpm_      |
| RHEL 9 and Rocky Linux 9 | _app-protect-module-oss-1.29.3+5.607.0-1.el9.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.607.0-1.el9.ngx.x86_64.rpm_      | _app-protect-36+5.607.0-1.el9.ngx.x86_64.rpm_      |
| RHEL 10                  | _app-protect-module-oss-1.29.3+5.607.0-1.el10.ngx.x86_64.rpm_     | _app-protect-module-plus-36+5.607.0-1.el10.ngx.x86_64.rpm_     | _app-protect-36+5.607.0-1.el10.ngx.x86_64.rpm_     |

{{< /table >}}

## F5 WAF for NGINX 5.11.2

Released _February 13th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- 13840 - Upgrade Go compiler to 1.24.13

## F5 WAF for NGINX 5.11.1

{{< call-out class="note" >}}

The patch fix is also included in versions 5.9.1 and 5.10.1.

{{< /call-out >}}

Released _February 11th, 2026_.

### Important notes

- This is a patch release, not a full feature release

### Resolved issues

- 13720 - Fixed a case where reloading NGINX in WAF deployments can interrupt in‑flight requests.

## F5 WAF for NGINX 5.11

Released _January 13th, 2026_.

### New features

- Added support for the Brotli data compression algorithm

### Important notes

- Upgrade Go compiler to 1.24.11

### Resolved issues

- 13340 - F5 WAF for NGINX leaked sockets and terminated on-going requests during graceful reload of NGINX (SIGHUP)
- 12728 - Fixing a scenario under memory pressure, causing NGINX to return HTTP 503 and log SECURITY_WAF_BYPASS
- 13592 – Increased signature compiler capacity to support larger signature sets and avoid legacy signature count limits.

### Packages

{{< table >}}

| Distribution name        | NGINX Open Source (5.11)                                           |  NGINX Plus (5.11)                                              | NGINX Plus (5.11)                                |
| ------------------------ | ----------------------------------------------------------------- | -------------------------------------------------------------- |----------------------------------------------------|
| Alpine 3.22              | _app-protect-module-oss-1.29.3+5.575.0-r1.apk_                    | _app-protect-module-plus-36+5.575.0-r1.apk_                    | _app-protect-36.5.575.0-r1.apk_                    |
| Amazon Linux 2023        | _app-protect-module-oss-1.29.3+5.575.0-1.amzn2023.ngx.x86_64.rpm_ | _app-protect-module-plus-36+5.575.0-1.amzn2023.ngx.x86_64.rpm_ | _app-protect-36+5.575.0-1.amzn2023.ngx.x86_64.rpm_ |
| Debian 11                | _app-protect-module-oss_1.29.3+5.575.0-1\~bullseye_amd64.deb_     | _app-protect-module-plus_36+5.575.0--1\~bullseye_amd64.deb_    | _app-protect_36+5.575.0-1\~bullseye_amd64.deb_     |
| Debian 12                | _app-protect-module-oss_1.29.3+5.575.0-1\~bookworm_amd64.deb_     | _app-protect-module-plus_36+5.575.0--1\~bookworm_amd64.deb_    | _app-protect_36+5.575.0-1\~bookworm_amd64.deb_     |
| Oracle Linux 8         | _app-protect-module-oss-1.29.3+5.575.0-1.el8.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.575.0-1.el8.ngx.x86_64.rpm_      | _app-protect-36+5.575.0-1.el8.ngx.x86_64.rpm_      |
| Ubuntu 22.04             | _app-protect-module-oss_1.29.3+5.575.0-1\~jammy_amd64.deb_        | _app-protect-module-plus_36+5.575.0--1\~jammy_amd64.deb_       | _app-protect_36+5.575.0-1\~jammy_amd64.deb_        |
| Ubuntu 24.04             | _app-protect-module-oss_1.29.3+5.575.0-1\~noble_amd64.deb_        | _app-protect-module-plus_36+5.575.0--1\~noble_amd64.deb_       | _app-protect_36+5.575.0-1\~noble_amd64.deb_        |
| RHEL 8 and Rocky Linux 8 | _app-protect-module-oss-1.29.3+5.575.0-1.el8.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.575.0-1.el8.ngx.x86_64.rpm_      | _app-protect-36+5.575.0-1.el8.ngx.x86_64.rpm_      |
| RHEL 9 and Rocky Linux 9 | _app-protect-module-oss-1.29.3+5.575.0-1.el9.ngx.x86_64.rpm_      | _app-protect-module-plus-36+5.575.0-1.el9.ngx.x86_64.rpm_      | _app-protect-36+5.575.0-1.el9.ngx.x86_64.rpm_      |

{{< /table >}}
