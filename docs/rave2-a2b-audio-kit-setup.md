<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 A2B Audio Kit Setup

## Overview

The A2B audio kit adds a four-microphone array and a mono speaker output to any RAVE2 board (Core, Pro or Max) over a single A2B twisted-pair cable. A2B (Automotive Audio Bus) is a digital audio link from Analog Devices. The kit uses an Analog Devices ADAU1860 evaluation board, which you supply. The photos on this page show a RAVE2 Core.

The ADAU1860 codec is configured by the Versal. There is no driver or plugin to install on the Ryzen side. The A2B and codec configuration is part of a Versal image that AMD supplies with the kit; you program it once, as described below.

The A2B kit is not generally available. AMD provides it to selected users on application.

Before you start, RAVE2 Buddy must be installed and Vivado Lab Tools installed; see the [getting started guide](rave2-setup-guide.md).

## Signal chain

![A2B signal chain](attachments/rave2-a2b-audio-kit-setup/a2b-signal-chain-v2.png)

RAVE2 PMOD header → A2B PMOD adapter → A2B twisted-pair cable → A2B ADAU1860 EVB adapter card → ADAU1860 evaluation board → 4-microphone array and speaker. The PMOD adapter is the A2B main node and the adapter card is the subordinate node.

The adapter card needs its own USB Type-C 5 V supply; the RAVE2 board does not power it. The adapter card in turn supplies 5 V to the evaluation board.

## What you need

The kit box, **PMOD ADAU1860 A2B Upgrade Kit**, contains items 2, 3, 4, 6, 7 and 10. The PMOD adapter is packed under the left-hand board. **The box does not contain the Analog Devices evaluation board (item 5)**; order that from Analog Devices or a distributor.

![PMOD ADAU1860 A2B Upgrade Kit](attachments/rave2-a2b-audio-kit-setup/a2b-kit-lid.png)

|     |                                                    |                                      |        |                                                                                                                                                    |
|-----|----------------------------------------------------|--------------------------------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| \#  | Item                                               | Marking on the board                 | Qty    | Source                                                                                                                                             |
| 1   | RAVE2 Core, Pro or Max with power supply           | n/a                                  | 1      | You supply                                                                                                                                         |
| 2   | A2B PMOD adapter                                   | A2B PMOD V1.1                        | 1      | Kit box                                                                                                                                            |
| 3   | A2B twisted-pair cable                             | n/a                                  | 1      | Kit box                                                                                                                                            |
| 4   | A2B ADAU1860 EVB adapter card                      | A2B ADAU1860 EVB ADAPTER CARD REV1.1 | 1      | Kit box                                                                                                                                            |
| 5   | Analog Devices ADAU1860 evaluation board           | ADAU1860 EVB Rev1.0                  | 1      | [Analog Devices: EVAL-ADAU1860EBZ](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/eval-adau1860.html) |
| 6   | 4-microphone DMIC (digital microphone) array board | ADI 4 MIC DMIC ARRAY REV 1.0         | 1      | Kit box                                                                                                                                            |
| 7   | Two jumper wires for 5 V (the flywire)             | n/a                                  | 1 pair | Kit box                                                                                                                                            |
| 8   | USB Type-C 5 V supply (at least 1 A) and cable     | n/a                                  | 1      | You supply                                                                                                                                         |
| 9   | Powered (amplified) speaker with 3.5 mm plug       | n/a                                  | 1      | You supply                                                                                                                                         |
| 10  | JST 2.0 plug removal tools (blue and red)          | n/a                                  | 2      | Kit box                                                                                                                                            |

You also need a display and mouse on the RAVE2 board, or a browser on the same network, to open RAVE2 Buddy.

This is the A2B PMOD adapter. The PMOD header is at the top, which connects to the RAVE2; the A2B connector and the 3.3V LED are at the bottom:

![A2B PMOD adapter](attachments/rave2-a2b-audio-kit-setup/a2b-pmod-adapter-labelled.png)

This is the adapter card, top side. H1 (5 V out) and H2 are at the top corners; USBC1, CN2 Upstream and CN1 Downstream are along the bottom edge; the three power LEDs are on the middle left:

![A2B ADAU1860 EVB adapter card](attachments/rave2-a2b-audio-kit-setup/a2b-adapter-card-top.png)

The A2B twisted-pair cable:

![A2B twisted-pair cable](attachments/rave2-a2b-audio-kit-setup/a2b-cable-v2.png)

The plug removal tools:

![JST 2.0 plug removal tools](attachments/rave2-a2b-audio-kit-setup/a2b-jst-removal-tools.png)

The microphone array, top side. This side faces up when fitted:

![4-microphone DMIC array](attachments/rave2-a2b-audio-kit-setup/a2b-dmic-top.png)

The two jumper wires:

![5 V flywire](attachments/rave2-a2b-audio-kit-setup/a2b-flywire.png)

The ADAU1860 evaluation board from above. S1, boxed, is the slide switch you check in step 1:

![ADAU1860 evaluation board](attachments/rave2-a2b-audio-kit-setup/a2b-evb-top.png)

## Before you start

Connect and disconnect everything with the power off: unplug both the RAVE2 power supply and the USB Type-C cable from the adapter card first. Never plug or unplug the A2B cable while either end is powered.

- Power order: the kit first (USB Type-C), then the RAVE2 board. To power down, shut down the RAVE2 board and unplug its supply, then unplug the USB Type-C cable from the adapter card.

- Power the evaluation board only from the adapter card, through the jumper wires in step 4. Leave the evaluation board's own micro-USB connector (P22) empty and connect no other supply to it.

- The boards are bare and ESD sensitive. Work on an ESD mat and wear a wrist strap.

- The A2B cable is fragile. Push the plugs in by the plastic body. To remove one, use a removal tool from the kit to ease the plug out. Never pull on the wires.

- Two steps can damage hardware if done wrong: seating the adapter card (step 2) and the 5 V jumper wires (step 4). Each has a check; do not skip it.

## Assemble the kit

### 1. Prepare the evaluation board

The adapter card plugs onto four 3-pin headers next to slide switch S1, so their jumpers have to come off. Remove the jumpers from these four headers only, and keep them in the kit box; you need them to return the evaluation board to stand-alone use. Leave every other jumper in its factory position.

|        |                    |
|--------|--------------------|
| Header | Label on the board |
| P6     | SDA/MISO           |
| P5     | SCL/SCLK           |
| P1     | ADDR1              |
| P4     | ADDR0              |

The four headers to clear are boxed in yellow: P6, P5, P1 and P4, each with a jumper fitted. Slide switch S1, boxed in blue, is in the down position, at the end marked SPI:

![Jumpers to remove from P6, P5, P1 and P4, and S1 in the SPI position](attachments/rave2-a2b-audio-kit-setup/a2b-jumpers-s1.png)

Then check slide switch S1, beside these headers: it must be in the down position, at the end marked **SPI**. This is the factory default.

### 2. Fit the adapter card

The adapter card has five sockets on its underside: a row of four 3-pin sockets near the H1/H2 end, and one 2x5 socket near the middle.

The adapter card, underside:

![A2B ADAU1860 EVB adapter card, underside](attachments/rave2-a2b-audio-kit-setup/a2b-adapter-card-underside.png)

|                                                                   |                                                           |                         |
|-------------------------------------------------------------------|-----------------------------------------------------------|-------------------------|
| Adapter card socket (underside)                                   | Lands on evaluation board header                          | Carries                 |
| Four 3-pin sockets (marked MISO, SCLK, MOSI, SEL on the top side) | P6, P5, P1 and P4, the four headers you cleared in step 1 | SPI codec configuration |
| 2x5 socket (marked SDO, SDI, FSK, BCK, MCLK on the top side)      | P2 (I2S_0)                                                | Audio data and clocks   |

The connector numbers printed on the adapter card are its own and do not match the evaluation board's numbers. Go by position and by the signal markings, not by number.

Lower the card so that all five sockets meet their headers, then press it home evenly, close to the sockets. The card only fits one way round.

The card can seat one pin off. Do not apply power until you have looked along each of the five headers from the side: every pin must be inside a socket, with no pin visible at either end, and the card must sit level.

### 3. Fit the microphone array

Hold the array with the printed side ("ADI 4 MIC DMIC ARRAY", MIC1 to MIC4) facing up. Its two sockets land on P44 (DMIC_INTERFACE_1) and P23 (DMIC_INTERFACE_2). Press down over the sockets until the board sits level, and check from the side that both sockets have engaged all of their pins.

The microphone array, underside, with its two sockets:

![4-microphone DMIC array, underside](attachments/rave2-a2b-audio-kit-setup/a2b-dmic-underside.png)

The two DMIC headers. P23 is DMIC_INTERFACE_2 and P44 is DMIC_INTERFACE_1:

![DMIC headers P23 and P44](attachments/rave2-a2b-audio-kit-setup/a2b-dmic-headers.png)

The microphone array seated on both headers:

![DMIC array seated](attachments/rave2-a2b-audio-kit-setup/a2b-dmic-seated.png)

### 4. Connect 5 V to the evaluation board

Use the two jumper wires to connect header H1 on the adapter card to header P47 on the evaluation board. H1 is at the corner of the adapter card marked "5v Power to ADI EVB (EXT_5V)". Follow the markings:

|                            |                                |
|----------------------------|--------------------------------|
| Adapter card H1            | Evaluation board P47           |
| Pin marked GND (top pin)   | Pin marked GND (top pin)       |
| Pin marked 5V (bottom pin) | Pin marked EXT_5V (bottom pin) |

H1 on the adapter card, with GND above 5V:

![Adapter card H1](attachments/rave2-a2b-audio-kit-setup/a2b-adapter-card-h1.png)

Crossing the two wires puts reverse polarity on the evaluation board and can damage it. Use P47, the header marked **EXT_5V**, and not the similar header marked EXT_AVDD beside it. Check both wires against the markings before you apply power.

The matching header at the other corner of the adapter card, H2, is marked "ADI RST To P28". Ignore that marking and leave H2 unconnected.

P47, boxed in yellow, is the header marked EXT_5V. Do not use the neighbouring P42 (EXT_AVDD), boxed in red:

![Evaluation board P47](attachments/rave2-a2b-audio-kit-setup/a2b-p47-ext5v.png)

The adapter card seated, with the two jumper wires running from H1 to P47:

![Jumper wires fitted](attachments/rave2-a2b-audio-kit-setup/a2b-assembled-top.png)

### 5. Connect the speaker

Plug the powered speaker's 3.5 mm line in plug into jack P30 on the evaluation board. The three jacks marked AIN0, AIN1 and AIN2 are inputs; do not use them. The speaker must have its own amplifier and power: P30 cannot drive a passive speaker.

The speaker plug in jack P30:

![Speaker in P30](attachments/rave2-a2b-audio-kit-setup/a2b-speaker-p30.png)

### 6. Connect the A2B cable

1.  Plug one end of the cable into the PMOD adapter's A2B connector.

2.  Plug the other end into the adapter card connector marked **CN2 Upstream**, next to the USB Type-C connector.

Leave the adapter card connector marked **CN1 Downstream** empty. The link does not work from that connector.

CN2 Upstream (left) and CN1 Downstream (right) on the adapter card:

![Adapter card CN2 Upstream and CN1 Downstream](attachments/rave2-a2b-audio-kit-setup/a2b-adapter-card-cn2.png)

### 7. Plug the PMOD adapter into the RAVE2 board

Plug the PMOD adapter into the PMOD expansion header on the RAVE2 board, with its white A2B connector facing up.

The adapter must cover the whole header: both rows, with no pins visible at either end. An offset adapter connects power to the wrong pins. Check before you power the board.

The A2B PMOD adapter plugged into the PMOD header (a RAVE2 Core is shown):

![PMOD adapter fitted](attachments/rave2-a2b-audio-kit-setup/a2b-assembly-angle.png)

## Power up and program the A2B image

1.  Switch the speaker on and set its volume mid way.

2.  Connect the USB Type-C 5 V supply to **USBC1** on the adapter card. The three LEDs marked **5v**, **3v3** and **1v8** light green.

3.  Power up the RAVE2 board. The LED marked **3.3V** on the PMOD adapter lights green. Let the board boot the default **RAVE2 Buddy** entry.

4.  The first time only, program the Versal image supplied with the kit: open **Versal™ AI Edge Series Gen 2 Lab** → **Program Versal and Flash Devices** → **Flash Program**, give the supplied OSPI image and root filesystem image, and click **Program**. See [Program custom Versal payloads](rave2-setup-versal-lab.md). This replaces whatever is on the Versal, including the board-test image.

The finished assembly, powered:

![Assembly, powered](attachments/rave2-a2b-audio-kit-setup/a2b-assembly-powered.png)

## Check it works

1.  Listen when the Versal starts (at power-up, after programming, or after **Reboot Versal** on the main menu): it plays a short tune through the kit speaker. This shows that the A2B image is running and the link to the codec works.

2.  Open **Setup Audio** on the main menu and click the play button on the **Versal TDM** card. A test chime plays through the kit speaker.

3.  In the **DEBUG** area, choose **ADAU1860 DMIC Array** from the list and click **Start Metering**. Speak or tap near the array: all four meters, **Ch 1** to **Ch 4**, move together. While audio plays through the kit speaker they rise clearly above their quiet-room level.

4.  Click **Stop Metering** when you have finished. Metering keeps running after you leave the page.

The Versal TDM card with its slots shown:

![Versal TDM slots](attachments/rave2-a2b-audio-kit-setup/core-31-audio-slots.png)

The microphone meters while audio plays:

![Metering the A2B microphones while audio plays](attachments/rave2-a2b-audio-kit-setup/core-32-audio-metering.png)

**ADAU1860 DMIC Array** is listed whether or not the kit is connected, so seeing it in the list is not a check. Only moving meters show that the microphones work. **Record & Playback** plays through the board's own analogue output, not through the kit speaker.

### Use the kit

To play other audio through the kit, make a Versal slot the default output: click the round button at the left of the **Versal TDM** card, or of a single slot under **Show slots**. See [Audio](rave2-setup-audio.md).

## Troubleshooting

Work down the table and stop at the first symptom that matches. **Power down the RAVE2 board and then the kit before you reseat anything.**

|                                           |                                                                                                                                  |                                                                                                               |
|-------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Symptom                                   | Likely cause                                                                                                                     | What to do                                                                                                    |
| No LEDs on the adapter card               | No 5 V.                                                                                                                          | Try another USB Type-C supply and cable.                                                                      |
| Some but not all of 5v, 3v3, 1v8 lit      | A fault on the stack.                                                                                                            | Unplug the supply at once. Check the jumper wires against step 4 and the adapter card seating against step 2. |
| PMOD adapter 3.3V LED off                 | PMOD adapter not seated, or the board is off.                                                                                    | Reseat the PMOD adapter (step 7).                                                                             |
| All LEDs lit, no start-up tune            | The A2B image is not programmed; the speaker is not in P30, not switched on or turned down; the kit was powered after the board. | Program the image. Check the speaker. Power down, then power the kit first and the board second.              |
| Tune plays, no test chime                 | Versal TDM muted or at zero volume.                                                                                              | Check the mute button and slider on the **Versal TDM** card.                                                  |
| Tune and chime play, all four meters flat | A jumper from step 1 still fitted; S1 not in the SPI position; adapter card one pin off; A2B cable in CN1 Downstream.            | Check each in turn.                                                                                           |
| One or two meters flat                    | Microphone array not fully seated.                                                                                               | Reseat it on both P44 and P23 (step 3).                                                                       |
| Meters go flat after **Reboot Versal**    | Expected: the Versal stops the audio clock while it restarts.                                                                    | Click **Start Metering** again.                                                                               |

## Reference

|                                        |                                 |                                   |
|----------------------------------------|---------------------------------|-----------------------------------|
| From                                   | To                              | Carries                           |
| USB Type-C 5 V supply                  | Adapter card USBC1              | Power                             |
| RAVE2 PMOD header                      | PMOD adapter                    | A2B transceiver interface         |
| PMOD adapter A2B connector             | Adapter card CN2 Upstream       | A2B bus                           |
| Adapter card 3-pin sockets (underside) | Evaluation board P6, P5, P1, P4 | SPI                               |
| Adapter card 2x5 socket (underside)    | Evaluation board P2 (I2S_0)     | Audio data and clocks             |
| Adapter card H1                        | Evaluation board P47            | 5 V                               |
| Microphone array                       | Evaluation board P44, P23       | Digital microphone clock and data |
| Speaker                                | Evaluation board P30            | Analogue audio out                |
