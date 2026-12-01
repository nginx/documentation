---
title: NGINX Agent
url: /nginx-agent/
canonical: /nginx-agent/
cascade:
  logo: NGINX-Agent-product-icon.svg
  f5-banner:
    enabled: true
    type: deprecation
    start-date: 2025-05-29
    end-date: 2026-09-09
    md: /_banners/agent-v2-note.md
# The subtitle displays directly underneath the heading of a given page
f5-subtitle:
# Indicates that this is a custom landing page
f5-landing-page: true
# Types have a 1:1 relationship with Hugo archetypes, so you shouldn't need to change this
f5-content-type: landing-page
# Intended for internal catalogue and search, case sensitive:
# Agent, N4Azure, NIC, NIM, NGF, NAP-DOS, NAP-WAF, NGINX One, NGINX+, Solutions, Unit
f5-product: NGINX Agent
---

## About

NGINX Agent is a companion daemon for your NGINX Open Source or NGINX Plus instance. It enables remote management of NGINX
configurations, collection and reporting of real-time NGINX performance and operating system metrics, and notifications of NGINX events.

[//]: # "This initial section introduces the product to a reader: give a short 1-2 sentence summary of what the product does and its value to the reader."
[//]: # "Name specific functionality it provides: avoid ambiguous descriptions such as 'enables efficiency', focus on what makes it unique."

## Featured content
[//]: # "You can add a maximum of three cards: any extra will not display."
[//]: # "One card will take full width page: two will take half width each. Three will stack like an inverse pyramid."
[//]: # "Some examples of content could be the latest release note, the most common install path, and a popular new feature."

{{<card-section showAsCards="true" isFeaturedSection="true">}}
  {{<card title="About" titleUrl="about/" icon="info">}}
    Learn everything you need to know about NGINX Agent
  {{</card>}}
  <!-- The titleURL and icon are both optional -->
  <!-- Lucide icon names can be found at https://lucide.dev/icons/ -->
  {{<card title="Getting started" titleUrl="installation-upgrade/getting-started/" icon="unplug">}}
    Install NGINX Agent and run a mock control plane
  {{</card>}}
{{</card-section>}}

{{<card-section showAsCards="true" isFeaturedSection="true">}}
  {{<card title="Upgrade" titleUrl="installation-upgrade/upgrade/" icon="circle-fading-arrow-up">}}
  {{</card>}}
  {{<card title="Configuration" titleUrl="configuration/" icon="cog">}}
  {{</card>}}
  {{<card title="Support" titleUrl="support/" icon="hand-helping">}}
  {{</card>}}
{{</card-section>}}