<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - Networking

**Find the board's IP address:** click **Setup WiFi/Networking** on the main menu to open **Network Settings**. The table at the top lists each network interface with its status and IP address. Open `http://<that address>/` in a browser on the same network to use the web interface.

**Network Settings**:

![Network Settings](attachments/rave2-setup-networking/max-04-network-settings.png)

**If you are using the board remotely, do not turn off every network interface.** The web interface, SSH and AI agents all use the network. With every interface off, you need a monitor and keyboard at the board to turn one back on. Take the same care when you change the address of the interface you are connected through.

Below the table you can:

- switch each interface on or off;

- set a wired interface to **DHCP** or a **Static** address, then click **Apply**;

- join a WiFi network: click **Scan WiFi**, choose the network, enter the password and click **Connect WiFi**. 802.1X (enterprise) networks are supported. The tested WiFi module is the Intel AX210NGW.

Saved connections are kept across reboots.

RAVE2 Buddy's own downloads (updates, the App Store, Ubuntu) need direct internet access. Where **Proxy settings** and **Inspection CA certificate** are shown, they do not apply to those downloads.
