---
title: Configuring NGINX repo Connect
weight: 800
toc: true
f5-content-type: how-to
f5-product: NGINX Instance Manager
description: ''
f5-summary: >
  To connect to the NGINX repository and access resources like App Protect Attack Signatures, BOT Signatures and Threat Campaigns, download any additional compilers you need to add your NGINX repo certificate and key files
---

## Overview

To connect to the NGINX repository and access resources like App Protect Attack Signatures, BOT Signatures and Threat Campaigns, download any additional  Security policy compilers, you need to add your NGINX repo certificate and key files.

Here are the steps to add them in NGINX Instance Manager UI

1. Log in to [MyF5](https://account.f5.com/myf5).

2. Go to **My Products and Plans > Subscriptions**.

3. Download these files from your subscription:
   - `nginx-repo.crt` (certificate)
   - `nginx-repo.key` (private key) 

4. Login to NGINX Instance Manager's UI and click on the 'settings' gear icon on the upper right corner.

5. Navigate "NGINX Repo Connect" the left menu and click on 'Add certificate'.

6. Once the drawer is opened, paste the contents of nginx-repo.crt in to 'Public Cert' text box and nginx-repo.key in to 'Public Key' text box. click on 'Add certificate' option in the drawer. It validates the contents and adds the certificate.

7. Alternatively, user can create a '.pem' file from nginx-repo.crt and nginx-repo.key files and upload it using the 'Select PEM Files' option present in the same drawer and click 'Add Certificate'.

8. Once above steps are completed, user needs to restart the nms service to complete the NGINX Repo Connect configuration.

  ```shell
    sudo systemctl restart nms
    ```
