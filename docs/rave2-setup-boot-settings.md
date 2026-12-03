<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - Boot settings

When RAVE2 Buddy runs from NVMe, the board shows a boot menu at start-up. It lists **RAVE2 Buddy**, an application entry (named after the installed application, or **Application A** if none is installed), and Ubuntu if installed. By default it boots RAVE2 Buddy after a 5-second countdown.

Click **Boot settings** on the main menu to change both:

- **Default boot**: **Buddy (menu)**, **Ubuntu** (if installed), or the installed application, listed by name.

- **Menu countdown**: 1 to 3600 seconds.

Changes apply on the next boot.

**Boot settings**:

![Boot settings](attachments/rave2-setup-boot-settings/max-03-boot-settings.png)

## Get back to RAVE2 Buddy

RAVE2 Buddy and its web interface are only available while the board is booted into the RAVE2 Buddy entry. From an application or Ubuntu, restart the board and select **RAVE2 Buddy** in the boot menu, with a keyboard and monitor at the board. Then set **Default boot** back to **Buddy (menu)** if you want it to stay.

If you work remotely, prefer [Reboot once](rave2-setup-power-off-and-reboot.md) to try an application or Ubuntu: the next restart returns to the default entry by itself. Before you make an application or Ubuntu the default, make sure you can reach a keyboard and monitor.
