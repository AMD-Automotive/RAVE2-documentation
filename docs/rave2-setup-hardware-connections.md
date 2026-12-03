<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - Hardware connections

Some ports belong to the Ryzen and some to the Versal. In the photo, yellow boxes are Ryzen ports, red boxes are Versal ports and the blue box is the power input. The I/O board, which carries the front-edge connectors, is fitted at the factory. Core and Max have the same rear-panel connections.

## Rear panel connections

![Rear panel connections, numbered](attachments/rave2-setup-hardware-connections/rave2-rear-panel.png)

|     |                                     |            |                                                                                                                                                                           |
|-----|-------------------------------------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| \#  | Port                                | Belongs to | Notes                                                                                                                                                                     |
| 1   | MIPI D-PHY0 camera input (FAKRA)    | Versal     |                                                                                                                                                                           |
| 2   | MIPI C/D-PHY1 camera input (FAKRA)  | Versal     |                                                                                                                                                                           |
| 3   | MIPI C-PHY2 camera input (FAKRA)    | Versal     |                                                                                                                                                                           |
| 4   | CAN FD, four-way terminal block     | Versal     |                                                                                                                                                                           |
| 5   | Mini DisplayPort 2.1, two ports     | Versal     | On the I/O board, above the USB ports.                                                                                                                                    |
| 6   | PMOD expansion header               | Versal     | The A2B audio kit's PMOD adapter plugs in here; see [A2B audio kit setup](rave2-a2b-audio-kit-setup.md). |
| 7   | 10G Ethernet (upper port)           | Versal     |                                                                                                                                                                           |
| 8   | Power input (4-pin DIN)             | Board      | Connect the power supply last.                                                                                                                                            |
| 9   | Mini DisplayPort 2.1, four ports    | Ryzen      | Monitors. Use the one closest to the power connector for the first boot.                                                                                                  |
| 10  | Mini DisplayPort 2.1, marked Versal | Versal     | The Versal's display output.                                                                                                                                              |
| 11  | USB 3.2 Gen 2 (10 Gbps), two ports  | Ryzen      | Keyboard, mouse, USB stick.                                                                                                                                               |
| 12  | USB 3.2 Gen 2, marked Versal        | Versal     |                                                                                                                                                                           |
| 13  | USB4 (USB-C)                        | Ryzen      |                                                                                                                                                                           |
| 14  | 10G Ethernet (lower port)           | Ryzen      | The network connection used for setup.                                                                                                                                    |

## Case USB connections

Both USB connectors on the case belong to the Ryzen:

![Case USB connections](attachments/rave2-setup-hardware-connections/rave2-case-usb.png)

The case USB connectors are blue, but they support USB 2.0 only.
