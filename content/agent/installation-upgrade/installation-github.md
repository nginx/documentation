---
title: Installation from GitHub release
canonical: /nginx-agent/installation-upgrade/installation-github/
weight: 200
toc: true
f5-content-type: how-to
f5-product: NGINX Agent
---

## Overview

Learn how to install NGINX Agent from a GitHub Release.

## Install NGINX

NGINX Agent interfaces directly with an NGINX server process installed on the same system. If you don't have it already, follow these steps to install [NGINX Open Source](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/) or [NGINX Plus](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-plus/). Once installed, ensure the NGINX instance is running.

## Install NGINX Agent from Package Files

To install NGINX Agent on your system, go to [GitHub Releases](https://github.com/nginx/agent/releases) and download the latest package supported by your OS distribution and CPU architecture.

Use your system's package manager to install the package. Some examples:

- Debian, Ubuntu, and other distributions using the `dpkg` package manager.

  ```shell
  sudo dpkg -i nginx-agent-<AGENT_VERSION>.deb
  ```

  Replace `<AGENT_VERSION>` with the NGINX Agent version you downloaded.

- RHEL, CentOS RHEL, Amazon Linux, Oracle Linux, and other distributions using the `yum` package manager

  ```shell
  sudo yum localinstall nginx-agent-<AGENT_VERSION>.rpm
  ```

- RHEL and other distributions using the `rpm` package manager

  ```shell
  sudo rpm -i nginx-agent-<AGENT_VERSION>.rpm
  ```

- Alpine Linux

  ```shell
  sudo apk add nginx-agent-<AGENT_VERSION>.apk
  ```

- FreeBSD

  ```shell
  sudo pkg add nginx-agent-<AGENT_VERSION>.pkg
  ```
