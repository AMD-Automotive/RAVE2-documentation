<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - RAVE2 Buddy overview

RAVE2 Buddy is the board's built-in tool for setup, testing and maintenance. It updates itself, programs the Versal without an external JTAG cable, and installs pre-built applications from the App Store. It appears on the monitor connected to the board, full-screen, and in a browser over the network.

The main menu:

![RAVE2 Buddy main menu](attachments/rave2-setup-rave2-buddy-overview/max-01-main-menu.png)

|                                  |                                                                     |                                                                                                                                                   |
|----------------------------------|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Button                           | What it does                                                        | Details                                                                                                                                           |
| About RAVE2                      | Opens the Sapphire product page in the browser.                     | [About and hardware reports](rave2-setup-about-and-hardware-reports.md)        |
| App Store                        | Installs pre-built applications and Ubuntu.                         | [App Store and Ubuntu](rave2-setup-app-store-and-ubuntu.md)                    |
| Program board test               | Programs the Versal with the board-test image.                      | [Board test](rave2-setup-board-test.md)                                        |
| Run board test                   | Runs the Versal diagnostic tests.                                   | [Board test](rave2-setup-board-test.md)                                        |
| Versal™ AI Edge Series Gen 2 Lab | Vivado Lab Tools, hardware server, consoles and Versal programming. | [Versal Lab](rave2-setup-versal-lab.md)                                        |
| Reboot Versal                    | Resets the Versal.                                                  | [Versal Lab](rave2-setup-versal-lab.md)                                        |
| Setup WiFi/Networking            | Shows the IP address; wired and WiFi settings.                      | [Networking](rave2-setup-networking.md)                                        |
| Setup Audio                      | Outputs, inputs, metering and Rave Disco.                           | [Audio](rave2-setup-audio.md)                                                  |
| Localisation                     | Sets the keyboard layout and menu language.                         | [Localisation](rave2-setup-localisation.md)                                    |
| Install to NVMe                  | Shown only when booted from USB. Fit an NVMe drive first.           | [First-time setup](rave2-setup-first-time-setup.md)                            |
| System / Updates / Logs          | RAVE2 Buddy updates, BIOS update, support logs. NVMe only.          | [Updates, BIOS and support logs](rave2-setup-updates-bios-and-support-logs.md) |
| Boot settings                    | Sets the default boot entry and countdown. NVMe only.               | [Boot settings](rave2-setup-boot-settings.md)                                  |
| Power Off Board                  | Powers off, reboots, or reboots once into another entry.            | [Power off and reboot](rave2-setup-power-off-and-reboot.md)                    |
| About                            | Hardware summary and reports, version, documentation links.         | [About and hardware reports](rave2-setup-about-and-hardware-reports.md)        |

## Web interface

The same menu is available from a browser on the same network at `http://<board-ip>/`. Find the board's IP address in [Networking](rave2-setup-networking.md). There is no hostname, so use the IP address. Scripts and AI agents can use the same interface; see [AI agents and the HTTP API](rave2-setup-ai-agents-and-the-http-api.md).

**The web interface has no login.** Anyone on the same network can reprogram, reboot or power off the board, and open a shell on it. Keep the board on a trusted network.

## Leaving a full-screen page

On the board's own screen the menu runs full-screen in Chromium. **About RAVE2**, **Watch video** links in the App Store and the AMD download link on the Vivado install page open external sites with no way back. Press `F11` to leave full-screen mode, then navigate back.

## NVMe layout

RAVE2 Buddy keeps two copies of itself on the NVMe drive, slot A and slot B. An update is written to the inactive slot and takes effect after a reboot. There is one application slot; installing an application replaces the previous one. An application can include a Versal image: boot firmware for the Versal's OSPI flash and an operating system for its UFS storage.

How the NVMe drive is divided:

![NVMe layout](attachments/rave2-setup-rave2-buddy-overview/rave2-nvme-layout.png)
