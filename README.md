<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Getting Started Documentation

Everything you need to take a RAVE2 board from the box to a tested, up-to-date system, and to start building on it.

<p align="center">
  <img src="images/rave2-core.jpg" alt="RAVE2-CORE, front and rear: AMD Ryzen AI Embedded P100 Series plus Versal AI Edge Series Gen 2" width="760">
</p>

## What is RAVE2?

RAVE2 (Core, Pro and Max) is a compact development platform that combines an AMD Ryzen™ x86 processor with an AMD Versal™ AI Edge Series Gen 2 adaptive SoC in one box. Both processors are managed by **RAVE2 Buddy**, a built-in menu that updates the board, runs diagnostics, programs the Versal and installs ready-made applications, from the board's own screen or from a browser on your network.

## Start here

New board? Follow these in order. Allow about an hour.

1. [Hardware connections](docs/rave2-setup-hardware-connections.md): find the ports.
2. [First-time setup](docs/rave2-setup-first-time-setup.md): write the USB stick, boot it, and install RAVE2 Buddy to the NVMe drive.
3. [Updates, BIOS and support logs](docs/rave2-setup-updates-bios-and-support-logs.md): bring RAVE2 Buddy and the BIOS up to date.
4. [Networking](docs/rave2-setup-networking.md): find the board's IP address so you can use the menu from a browser.
5. [Versal Lab](docs/rave2-setup-versal-lab.md): install Vivado Lab Tools.
6. [Board test](docs/rave2-setup-board-test.md): program and run the board test.

The full guide, with a page for every part of the menu, starts at the [RAVE2 Setup Guide](docs/rave2-setup-guide.md).

## Explore the menu

| Page | What it covers |
|---|---|
| [RAVE2 Buddy overview](docs/rave2-setup-rave2-buddy-overview.md) | The main menu, the web interface and how the NVMe drive is laid out |
| [App Store and Ubuntu](docs/rave2-setup-app-store-and-ubuntu.md) | Installing applications and Ubuntu |
| [Versal Lab](docs/rave2-setup-versal-lab.md) | Programming your own Versal images and the UFS layout |
| [Audio](docs/rave2-setup-audio.md) | Outputs, inputs, metering and Rave Disco |
| [Networking](docs/rave2-setup-networking.md) · [Localisation](docs/rave2-setup-localisation.md) | Wired and WiFi settings, keyboard layout and language |
| [Boot settings](docs/rave2-setup-boot-settings.md) · [Power off and reboot](docs/rave2-setup-power-off-and-reboot.md) | Choosing what the board starts, and restarting it safely |
| [About and hardware reports](docs/rave2-setup-about-and-hardware-reports.md) | Board, display and firmware details |

## Go further

- **[A2B audio kit](docs/rave2-a2b-audio-kit-setup.md)**: add a four-microphone array and a speaker over a single A2B cable. The kit works with any RAVE2 board and is available from AMD on application.
- **[AI agents and the HTTP API](docs/rave2-setup-ai-agents-and-the-http-api.md)**: drive the board from scripts or an AI agent.
- **[SSH, serial consoles and peripherals](docs/rave2-setup-ssh-serial-consoles-and-peripherals.md)**
- **Build your own Versal image** with the two RAVE2 Yocto layers for the AMD Embedded Development Framework: [meta-erica-edf](https://github.com/AMD-Automotive/meta-erica-edf) and [ERICA-H_meta-erica-h-hardware](https://github.com/AMD-Automotive/ERICA-H_meta-erica-h-hardware).
