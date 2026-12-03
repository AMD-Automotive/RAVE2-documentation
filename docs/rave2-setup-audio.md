<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - Audio

Click **Setup Audio** on the main menu. The **Audio** page lists the outputs and inputs and has tools for checking them.

The **Audio** page:

![Audio page](attachments/rave2-setup-audio/core-30-audio.png)

## Outputs

Each output has a round button to make it the default, a play button for a test chime, a mute button and a volume slider. Changing the volume also plays the chime.

- **Versal TDM**: the multi-channel audio link from the Ryzen to the Versal. It carries 15 output slots (0 to 14), shown as one card with a volume for all slots. Click **Show slots** to set the default, volume, mute and test chime per slot. What you hear depends on the Versal image: with the A2B audio kit, the codec mixes all 15 slots into the kit speaker (see [A2B audio kit setup](rave2-a2b-audio-kit-setup.md)).

- **ACP/ACP3X/ACP6x Audio Coprocessor**: the board's own analogue output.

- The HDMI/DisplayPort audio of the connected monitor.

The Versal TDM card with its slots shown:

![Versal TDM slots](attachments/rave2-setup-audio/core-31-audio-slots.png)

## Inputs

- **NAU8822 Analog Mic**: the board's analogue microphone input, with a **PGA Gain** slider and a **+20dB Boost**.

- **ADAU1860 DMIC Array**: the four microphones of the A2B audio kit, carried on the Versal link. It is listed whether or not the kit is connected.

## Check an input (DEBUG)

1.  In the **DEBUG** area, choose the input from the list.

2.  Click **Start Metering** to show its level per channel.

3.  Click **Stop Metering** when you have finished. Metering keeps running after you leave the page.

**Record & Playback** records 5 seconds and plays it back through the board's analogue output. For the microphone array, choose which pair (Ch 1 & Ch 2 or Ch 3 & Ch 4) to hear under **Playback pair**.

Metering the A2B microphones while audio plays:

![Metering the A2B microphones](attachments/rave2-setup-audio/core-32-audio-metering.png)

## Rave Disco

At the bottom of the page, **Rave Disco** is a music visualiser for whatever the default output is playing. Open it, pick a visualisation or tick **Auto-cycle**, and use **Fullscreen** for the full effect. The audio is only captured while the panel is open.

The visualisations are Waveform, Spectrum, Julia Rave, Mandel Dive, Plasma Acid, Tunnel Vision, Milk Warp, RAVE2 Reactor and Buddy Bark. RAVE2 Reactor shows the 15 Versal slot levels in the side vents of a RAVE2 box.

Buddy Bark:

![](attachments/rave2-setup-audio/core-36-disco-buddy.png)

RAVE2 Reactor:

![](attachments/rave2-setup-audio/core-35-disco-reactor.png)
