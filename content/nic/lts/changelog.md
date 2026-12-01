---
title: Changelog
url: /nginx-ingress-controller/lts/changelog
canonical: /nginx-ingress-controller/lts/changelog/
weight: 10200
f5-landing-page: true
f5-content-type: reference
f5-product: NGINX Ingress Controller
nollms: true
---

## New release model {#intro}

Since June 4, 2026, NGINX Ingress Controller follows a new release model: Long-Term Support (LTS) and Continuous Releases (CR).

**NGINX Ingress Controller Long-Term Support (LTS) Releases** are published once a year and focus on stability and security. Each LTS version is supported for up to three years and receives only security and stability bug fixes during this time. New features are delivered through Continuous Releases (CRs) within the LTS release period.

**NGINX Ingress Controller Continuous Releases (CR)** are published multiple times during the life of the latest LTS release and include the newest features and performance improvements

{{< details summary="NGINX Ingress Controller LTS compatibility matrix" open=false >}}

{{< include "/nic/compatibility-tables/nic-lts-k8s.md" >}}

{{< /details >}}

{{< call-out "note" "Important" >}} Since June 3, 2026, NGINX Ingress Controller transitions to a new release model: Long-Term Support Releases (LTS) and Continuous Releases (CR). {{< /call-out >}}

This changelog lists all of the information for F5 NGINX Ingress Controller LTS.

## 2026-lts-r12

23 Nov 2026

### {{% icon arrow-up %}} Dependencies

- Update NGINX Plus to 37.0.9.1 LTS

## 2026-lts-r11

18 Nov 2026

### {{% icon arrow-up %}} Dependencies

- Update NGINX Plus to 37.0.8.1 LTS

## 2026-lts-r10

05 Nov 2026

### {{% icon arrow-up %}} Dependencies

- Update go to 1.27.3
- Update CA certificate packages

## 2026-lts-r9

14 Oct 2026

### {{% icon arrow-up %}} Dependencies

- Update NGINX Plus to 37.0.7.1 LTS

## 2026-lts-r8

16 Sept 2026

### {{% icon arrow-up %}} Dependencies

- Update NGINX Plus to 37.0.6.2 LTS

## 2026-lts-r7

15 Sept 2026

### {{% icon arrow-up %}} Dependencies

- Update NGINX Plus to 37.0.6.1 LTS

## 2026-lts-r6

04 Sept 2026

### {{% icon arrow-up %}} Fixes

- [10795](https://github.com/nginx/kubernetes-ingress/pull/10795) Fix path quoting on v1 ingress

## 2026-lts-r5

02 Sept 2026

### {{% icon arrow-up %}} Dependencies

- Update NGINX Plus to 37.0.5.1 LTS

## 2026-lts-r4

15 Jul 2026

### {{% icon arrow-up %}} Dependencies

- Update NGINX Plus to 37.0.3.1 LTS

## 2026-lts-r3

15 Jul 2026

## 2026-lts-r2

18 Jun 2026

### {{% icon bug %}} Fixes

- [10162](https://github.com/nginx/kubernetes-ingress/pull/10162) Update oidc njs code

### {{% icon arrow-up %}} Dependencies

- Update NGINX Plus to 37.0.2.1 LTS

## 2026-lts-r1

4 Jun 2026

Based on NIC v5.4.3. See [Changelog]({{<ref "/nic/changelog/#543">}}).
