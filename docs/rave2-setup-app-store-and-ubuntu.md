<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - App Store and Ubuntu

The **App Store** installs pre-built applications for the combined Ryzen and Versal system, and Ubuntu. It needs RAVE2 Buddy running from NVMe and internet access.

The App Store:

![App Store](attachments/rave2-setup-app-store-and-ubuntu/max-08-app-store-populated.png)

## Install an application

1.  Click **App Store** on the main menu.

2.  Find the application and click **Install** on its card, then confirm.

3.  Wait for the install to finish. An application with the **Versal** badge also programs the Versal.

4.  To start the application, select it in [Boot settings](rave2-setup-boot-settings.md), or use [Power Off Board](rave2-setup-power-off-and-reboot.md) → **Reboot once**.

- Only one application can be installed at a time. Installing another replaces it; there is no separate uninstall.

- An application with the **Versal** badge replaces whatever is on the Versal, including the board-test image, and needs Vivado Lab Tools installed first (see [Versal Lab](rave2-setup-versal-lab.md)). To run the board test again afterwards, use **Program board test**.

- Some applications make themselves the default boot entry when installed. To return to RAVE2 Buddy, see [Boot settings](rave2-setup-boot-settings.md).

The installed application is shown at the top of the page. If it includes a Versal image, **Reprogram Versal** programs that image again.

## Badges

Applications can carry these badges:

- **Versal**: also programs the Versal.

- **Jumbo**: needs more storage than the application partition; the store asks you to allocate it from the free space on the drive.

- **Encrypted**: comes from a store that was added with a key.

- **Experimental**: not yet a stable release.

## Other stores and manual install

- **Manage app stores** adds further catalogues by URL. For an encrypted store, paste the full URL including the `#key=...` part you were given; the key is sealed in the board's TPM.

- **Manual install** installs a `.rave2app` file from a URL, a Dropbox link or a local path. Only install bundles you trust.

## Install Ubuntu

The App Store can install **Ubuntu Desktop 26.04 LTS** into the free space on the NVMe drive, alongside RAVE2 Buddy. Ubuntu is downloaded during the install.

1.  On the **Install Ubuntu** card, click **NVMe Install**.

2.  Choose the options on the install page (below), then start the install.

- Ubuntu takes all the free space on the drive except what you reserve for Jumbo applications (150 GiB by default; change it or turn it off on the install page). At least 56 GiB must remain for Ubuntu.

- RAVE2 Buddy's five partitions are not touched. Any other partitions in the free space, such as an earlier Ubuntu install, are deleted.

- Ubuntu becomes the default boot entry unless you turn off **Ubuntu is the default boot option**. To return to RAVE2 Buddy, see [Boot settings](rave2-setup-boot-settings.md).

- The installer creates a user `amd` with password `amd`, with `sudo` rights and automatic login. Change the password after the first login with `passwd`.

- **Uninstall Ubuntu** on the same card deletes it and makes RAVE2 Buddy the default again.
