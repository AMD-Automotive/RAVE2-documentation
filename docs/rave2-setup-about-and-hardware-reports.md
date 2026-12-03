<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - About and hardware reports

Click **About**, at the bottom right of the main menu, to see a summary of the board and the RAVE2 Buddy version. The dialog also has detailed hardware and display reports, and links to the documentation for scripts and AI agents.

**About RAVE2**, at the top of the menu, is different: it opens the Sapphire product page in the browser. On the board's own screen, press `F11` to leave full-screen mode and come back.

The **About** dialog:

![About](attachments/rave2-setup-about-and-hardware-reports/core-60-about.png)

## Summary

The top of the dialog shows the product name and board revision, processor, BIOS vendor and date, memory, and each connected display with its resolution, refresh rate and monitor name. Below them is the RAVE2 Buddy version, the same string as at the top right of the main menu. Quote it when you report a problem.

## Full hardware report

Click **Full hardware report** to expand the board's firmware and hardware information:

|                         |                                                                  |
|-------------------------|------------------------------------------------------------------|
| Section                 | Contents                                                         |
| BIOS / Firmware         | BIOS vendor, version and release date.                           |
| System                  | Manufacturer, product name, family, SKU, serial number and UUID. |
| Baseboard               | Manufacturer, board name, revision, serial number and asset tag. |
| Processor               | Model, core and thread count.                                    |
| Memory                  | Each memory device with size, type, speed and part number.       |
| TPM                     | TPM vendor, specification version and firmware revision.         |
| Firmware Inventory      | BIOS and TPM firmware versions.                                  |
| Network (MAC addresses) | The MAC address of each network interface.                       |
| OEM / Component Strings | Vendor-defined strings.                                          |

The hardware report:

![Full hardware report](attachments/rave2-setup-about-and-hardware-reports/core-61-about-hardware.png)

## Full video report

Click **Full video report** to see every display output: whether it is connected, the sink type (DisplayPort or HDMI), the monitor's name, manufacturer and EDID details, the active mode and the modes the monitor offers. Look here first if a monitor stays blank or runs at the wrong resolution.

The video report:

![Full video report](attachments/rave2-setup-about-and-hardware-reports/core-62-about-video.png)

Identifiers such as MAC addresses and serial numbers are hidden in these screenshots; the dialog shows them in full.

## Documentation links

**HTTP API reference**, **Agent orientation** and **llms.txt** open the documentation that RAVE2 Buddy serves for scripts and AI agents; see [AI agents and the HTTP API](rave2-setup-ai-agents-and-the-http-api.md).
