<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - Updates, BIOS and support logs

Click **System / Updates / Logs** on the main menu. The button appears only when RAVE2 Buddy runs from NVMe.

The **System Update** page:

![System Update page](attachments/rave2-setup-updates-bios-and-support-logs/max-09-system-update.png)

## Update RAVE2 Buddy

The installed version is shown at the top right of the main menu, and is marked **installed** in the list of releases. If a newer release is listed, install it.

An update is written to the inactive slot and takes effect after a reboot. You cannot choose the slot or roll back to the previous release from the menu. Installed Vivado Lab Tools, localisation, added app stores, boot settings, uploads and support logs are kept. Check your network settings and any password you set after an update; if you reach the board over WiFi or a static address, have a monitor and keyboard to hand.

### From the release server

Use this unless the board has no internet access.

1.  Choose a release from **Available Updates** (newest first). Tick **Show experimental releases** to list experimental builds as well.

2.  Click **Install**. The menu checks free space, downloads and installs.

3.  At "Update installed successfully. Reboot to activate.", click **Reboot Now**, then **Confirm Reboot?** within 5 seconds.

If a download stops with "wget: connection closed prematurely", the network dropped. Start the install again.

### From USB

For a board without internet access, or a release file (`.raucb`, a RAVE2 Buddy update bundle) sent to you by AMD.

1.  Copy the `.raucb` file to the top-level folder of a USB stick (FAT32, exFAT, NTFS or ext4). Files in subfolders are not found. If you have a `.raucb.gz`, extract it first.

2.  Click **Scan USB**, then **Install** next to the bundle. A 2 GB bundle installs in under a minute.

3.  At "Update installed successfully. Reboot to activate.", click **Reboot Now**, then **Confirm Reboot?** within 5 seconds.

A bundle found on a USB stick:

![Scan USB result](attachments/rave2-setup-updates-bios-and-support-logs/core-20-scan-usb.png)

The finished install:

![Update installed](attachments/rave2-setup-updates-bios-and-support-logs/core-22-install-done.png)

### From a URL

Enter an `http` or `https` URL, or a Dropbox share link, to a `.raucb` under **Install from URL** and click the install icon. The rest is the same as for the release server.

### From the command line

Use the menu where you can. From a shell on the board, when booted from NVMe:

1.  Copy the uncompressed `.raucb` to the board with `scp`.

2.  Run `sudo rauc install <file>.raucb`.

3.  Check with `rauc status`, then reboot to switch slots.

## Update the BIOS

RAVE2 boards ship with a BIOS installed. An update is recommended for better DisplayPort compatibility and other fixes. Download the package for your board from the [Sapphire download page](https://www.sapphiretech.com/en/commercial/edge-plus-vpr_7p100#Download):

|                      |                                   |                                          |
|----------------------|-----------------------------------|------------------------------------------|
| Board                | Package                           | BIOS file                                |
| RAVE2 Core, PCB V0.3 | RAVE2-CORE 64MB BIOS              | `G897X211_P132_PCB03_64M.zip`            |
| RAVE2 Core, PCB V0.1 | RAVE2-CORE 32MB BIOS              | `G897X211_P132_PCB01_32M.zip`            |
| RAVE2 Pro            | RAVE2-PRO BIOS                    | `G897X210_P174_P185_PCB03_PCB01_32M.zip` |
| RAVE2 Max            | Not listed at the time of writing | Contact your AMD representative.         |

RAVE2 Core has two packages, one per PCB revision. The board's part number and revision are recorded in its FRU data, which the Versal prints when it starts: open [Versal Lab](rave2-setup-versal-lab.md) → **Serial 1**, click **Reboot Versal**, and look for the lines under "Xilinx I2C FRU format" (**Part Number**, **Revision Number**). The installed BIOS version is shown in BIOS setup under **Main** → **Project Version**.

Before you start: (1) someone must be at the board with a monitor and keyboard for the reboot; (2) note any BIOS settings you have changed, because the update resets them all to defaults; (3) once the flash update starts, **do not turn the power off** until it reports "Flash update completed".

1.  Under **BIOS Update**, give the `.zip` package: paste a URL or Dropbox link, browse a USB stick with the USB icon, or upload it from your computer with the folder icon.

2.  Click **Update BIOS**, read the warning and click **Stage update**.

3.  Wait for "BIOS update staged. Reboot now to apply it." The log shows the board type and the ROM file name. Check that they match your board; nothing has been written yet.

4.  Click **Reboot Now**, then **Confirm Reboot?** within 5 seconds.

The **BIOS Update** panel:

![BIOS Update panel](attachments/rave2-setup-updates-bios-and-support-logs/ese999-10-bios-panel.png)

The warning:

![Stage update confirmation](attachments/rave2-setup-updates-bios-and-support-logs/ese999-12-confirm.png)

The staged update:

![BIOS update staged](attachments/rave2-setup-updates-bios-and-support-logs/ese999-13-staged.png)

### Finish the update at the board

1.  The board starts the AMI Firmware Update Utility once. It checks the new BIOS and asks "System is going to shut down and will restart automatically. Are you ready? (Y/N)". Press `Y`.

2.  The board restarts into a **Recovery** screen. Leave **Reset NVRAM** and **Boot Block Update** enabled, select **Proceed with flash update** and press `Enter`.

3.  The update takes about a minute. When it shows "Flash update completed. Press any key to reset the system", press a key.

4.  The first start after the update takes longer than usual. The board then boots RAVE2 Buddy from NVMe. Set any BIOS settings you had changed again.

The update utility's prompt:

![AMI Firmware Update Utility prompt](attachments/rave2-setup-updates-bios-and-support-logs/core-15-afu-prompt.png)

The **Recovery** screen:

![BIOS Recovery screen](attachments/rave2-setup-updates-bios-and-support-logs/core-16-bios-recovery.png)

The flash update in progress:

![Flash update in progress](attachments/rave2-setup-updates-bios-and-support-logs/core-17b-bios-flashing.png)

The flash update completed:

![Flash update completed](attachments/rave2-setup-updates-bios-and-support-logs/core-18b-bios-flash-done.png)

## Download support logs

**Record support logs** (on by default) keeps a record of what was programmed, installed and changed. Logs stay on the board unless you click **Download support archive**, which you can then send to AMD support.
