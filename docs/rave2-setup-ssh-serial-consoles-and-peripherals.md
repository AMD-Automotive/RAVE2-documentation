<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - SSH, serial consoles and peripherals

## SSH

The `amd-edf` account has no password and can use `sudo` without one. Set a password with `passwd` when you first log in, and check it again after each RAVE2 Buddy update. A password protects SSH only: the web interface has no login and includes a shell, so keep the board on a trusted network.

Connect to RAVE2 Buddy on the Ryzen with any SSH client: `ssh amd-edf@<board-ip>`. Find the address in [Networking](rave2-setup-networking.md). SSH reaches RAVE2 Buddy, not an installed application or Ubuntu; those have their own logins.

## Versal serial ports

From a shell on the Ryzen, open the Versal console with a terminal program:

`minicom -D /dev/ttyUSB1 -b 115200`

The second port is `/dev/ttyUSB2`. The same consoles are available in the browser as **Serial 1** and **Serial 2** in [Versal Lab](rave2-setup-versal-lab.md). A port open in the web interface is held until 30 seconds after the last viewer closes it, and the web console will not open a port that minicom is using.

To test, click **Reboot Versal** on the main menu and watch the Versal start. Login details on the Versal depend on the image it is running.

## Peripheral support

|             |                                                                                                  |                                                                                                                                                                                                              |
|-------------|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Interface   | Device                                                                                           | Notes                                                                                                                                                                                                        |
| M.2 WiFi    | Intel AX210NGW                                                                                   | Tested.                                                                                                                                                                                                      |
| DisplayPort | Any DisplayPort monitor                                                                          | Update the BIOS for best compatibility. For display problems, see the video report in [About](rave2-setup-about-and-hardware-reports.md). |
| GMSL        | Quad FAKRA breakout                                                                              | Contact your AMD representative.                                                                                                                                                                             |
| GMSL        | Cameras                                                                                          | Depends on your Versal design.                                                                                                                                                                               |
| CAN         | [PCAN-USB FD](https://www.peak-system.com/products/hardware/external-pc-interfaces/pcan-usb-fd/) | Tested.                                                                                                                                                                                                      |
