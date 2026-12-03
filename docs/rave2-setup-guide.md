<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup Guide

This guide takes a new RAVE2 board (Core, Pro or Max) from the box to a tested, up-to-date system, and then describes every part of its built-in menu, **RAVE2 Buddy**: the **B**oard **U**pdate, **D**iagnostics and **D**eployment s**Y**stem.

A RAVE2 board combines an AMD Ryzen x86 processor with an AMD Versal AI Edge Series Gen 2 adaptive SoC. This guide calls them **the Ryzen** and **the Versal**. RAVE2 Buddy runs on the Ryzen and programs the Versal for you.

![RAVE2 Buddy](attachments/rave2-setup-guide/rave2-buddy-banner-v2.png)

## What you need

- A RAVE2 board and its power supply.

- A monitor, keyboard and mouse. They are needed for the first boot and the installer; afterwards a browser on the same network can replace them.

- A second computer, to download the RAVE2 Buddy image and write it to a USB stick.

- A USB stick of at least 16 GB.

- An M.2 NVMe drive of at least 512 GB. You can boot RAVE2 Buddy from the USB stick to look around, but installing it, updates, the App Store and Ubuntu all need the NVMe drive. RAVE2 Buddy uses about 133 GiB.

- A wired connection to a **trusted** network with direct internet access.

- A free AMD account, to download Vivado Lab Tools. The board test and all Versal programming need them.

**Connect the board only to a network you trust.** Out of the box, anyone on the same network can open the RAVE2 Buddy menu without a login, and can log in over SSH as `amd-edf` with no password. They can reprogram, reboot or power off the board.

## Start here

For a new board, follow these steps in order. Allow about an hour.

1.  [Hardware connections](rave2-setup-hardware-connections.md): find the ports.

2.  [First-time setup](rave2-setup-first-time-setup.md): write the USB stick, boot it and install RAVE2 Buddy to the NVMe drive.

3.  [Updates, BIOS and support logs](rave2-setup-updates-bios-and-support-logs.md): update RAVE2 Buddy, then the BIOS.

4.  [Networking](rave2-setup-networking.md): note the board's IP address, so you can use the menu from a browser.

5.  [Versal Lab](rave2-setup-versal-lab.md), first section: install Vivado Lab Tools.

6.  [Board test](rave2-setup-board-test.md): program and run the board test.

## Menu reference

One page for each part of the RAVE2 Buddy menu. Read them as you need them.

- [RAVE2 Buddy overview](rave2-setup-rave2-buddy-overview.md)

- [App Store and Ubuntu](rave2-setup-app-store-and-ubuntu.md)

- [Board test](rave2-setup-board-test.md)

- [Versal Lab](rave2-setup-versal-lab.md)

- [Networking](rave2-setup-networking.md)

- [Audio](rave2-setup-audio.md)

- [Localisation](rave2-setup-localisation.md)

- [Updates, BIOS and support logs](rave2-setup-updates-bios-and-support-logs.md)

- [Boot settings](rave2-setup-boot-settings.md)

- [Power off and reboot](rave2-setup-power-off-and-reboot.md)

- [About and hardware reports](rave2-setup-about-and-hardware-reports.md)

## Going further

- [AI agents and the HTTP API](rave2-setup-ai-agents-and-the-http-api.md): drive the board from scripts or an AI agent.

- [SSH, serial consoles and peripherals](rave2-setup-ssh-serial-consoles-and-peripherals.md).

- [A2B audio kit setup](rave2-a2b-audio-kit-setup.md): an optional microphone-array and speaker kit for any RAVE2 board, supplied by AMD on request.
