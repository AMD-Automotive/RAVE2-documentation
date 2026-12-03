<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - First-time setup

This page takes a new board to RAVE2 Buddy installed on its NVMe drive: write the USB stick, connect the board, boot from USB and install to NVMe. Updating RAVE2 Buddy and the BIOS comes afterwards, from the menu.

## Write the USB stick

1.  On another computer, download the latest stable RAVE2 Buddy image: [rave2-buddy.wic.gz](https://rave2.cicdstorage.com/welcome/rave2-buddy.wic.gz).

2.  Write it to a blank USB stick of at least 16 GB with balenaEtcher or a similar tool.

balenaEtcher extracts the `.wic.gz` itself. With `dd` or Win32 Disk Imager, extract the `.gz` first and write the `.wic`. Do not use balenaEtcher's flash-from-URL option.

## Connect the hardware

See [Hardware connections](rave2-setup-hardware-connections.md) for where each port is.

**Connect the board only to a network you trust.** Out of the box, anyone on the same network can open the RAVE2 Buddy menu without a login, and can log in over SSH as `amd-edf` with no password. They can reprogram, reboot or power off the board.

- **Required:** Fit an M.2 NVMe drive of at least 512 GB.

- **Required:** Insert the USB stick into one of the Ryzen USB ports.

- **Required:** Connect a monitor to the Ryzen Mini DisplayPort connector on the far left, closest to the power connector.

- **Required:** Connect a keyboard and mouse to the Ryzen USB ports.

- **Required:** Connect a trusted network with direct internet access to the Ryzen 10G Ethernet port on the rear panel (lower port). A USB Ethernet adapter or the WiFi module also work. The internet connection is used for updates, the App Store, Ubuntu and the Vivado Lab Tools download; the board-test images are already included in RAVE2 Buddy.

- **Required:** Check that JP6 is set to Internal (pins 1 and 2 linked; pin 1 has a white box on the PCB). This is the factory position.

- **Optional:** Connect a second monitor to the Versal Mini DisplayPort connector, furthest to the right. The board test uses it.

- **Optional:** Fit a WiFi module (M.2, under the NVMe drive). The tested module is the Intel AX210NGW. External antennas are recommended.

- **Last:** Connect the power supply to the DIN power connector at the far left of the rear panel.

## Boot from USB

1.  Power on with the front-panel switch and press `DELETE` repeatedly until BIOS setup appears.

2.  Set the USB stick as the first boot device: **Boot** → **Boot Option \#1**, then select the USB stick.

3.  Press `F10` and confirm to save and exit.

The **Boot** tab:

![BIOS Boot tab](attachments/rave2-setup-first-time-setup/core-07-bios-boot.png)

To boot the stick once without changing the boot order, use **Save & Exit** → **Boot Override** and select the USB stick instead.

The **Save & Exit** tab:

![BIOS Save &amp; Exit tab](attachments/rave2-setup-first-time-setup/core-08-bios-save-exit.png)

The board shows a boot menu with a 5-second countdown, then starts **RAVE2 Buddy**, the default entry. The second entry, **Install to NVME**, is used by the installer described below.

The USB boot menu:

![USB boot menu](attachments/rave2-setup-first-time-setup/core-01-grub-usb.png)

When booted from USB, the main menu shows **Install to NVMe**. **System / Updates / Logs** and **Boot settings** appear only once RAVE2 Buddy runs from NVMe. If the NVMe drive has no RAVE2 data partition yet, a banner also warns: "Bulk storage unavailable. Uploads and installers are using limited menu storage."

The main menu when booted from USB:

![Main menu, booted from USB](attachments/rave2-setup-first-time-setup/core-02-menu-usb.png)

The keyboard layout and menu language default to UK English. To change them, see [Localisation](rave2-setup-localisation.md).

## Install to NVMe

**All data on the NVMe drive is erased.** The installer replaces the whole drive. Make sure the NVMe drive is fitted before you click **Install**.

1.  On the main menu, click **Install to NVMe**.

2.  Click **Install**. The board reboots into the installer.

3.  At the prompt "Type YES to continue, or anything else to abort", type `YES` and press `Enter`.

4.  Wait for "Installation complete!" (about a minute). Remove the USB stick, then press `Enter` to reboot. The board does not reboot by itself.

The **Install to NVMe** page:

![Install to NVMe page](attachments/rave2-setup-first-time-setup/core-03-install-nvme.png)

The installer prompt:

![Installer prompt](attachments/rave2-setup-first-time-setup/core-04-installer-prompt.png)

The installer when it has finished:

![Installation complete](attachments/rave2-setup-first-time-setup/core-05-install-complete.png)

If you abort at the prompt, or no NVMe drive is fitted, the installer stops at a rescue shell and the USB stick keeps starting the installer. To get back to the menu, power-cycle the board and select **RAVE2 Buddy** in the boot menu during the 5-second countdown. A completed install resets the stick.

The installer adds a **RAVE2 Buddy** entry for the NVMe drive at the top of the BIOS boot order, so the board boots from NVMe from now on. **Install to NVMe** no longer appears on the main menu.

The main menu when booted from NVMe:

![Main menu, booted from NVMe](attachments/rave2-setup-first-time-setup/core-09-menu-nvme.png)

The installer creates five partitions, about 133 GiB in total, and leaves the rest of the drive free for Ubuntu:

|             |         |                               |
|-------------|---------|-------------------------------|
| Partition   | Size    | Use                           |
| EFI         | 512 MiB | Bootloader                    |
| Menu A      | 16 GiB  | RAVE2 Buddy (active slot)     |
| Menu B      | 16 GiB  | RAVE2 Buddy (update slot)     |
| Application | 50 GiB  | One App Store application     |
| Data        | 50 GiB  | Uploads, downloads and caches |

## Next steps

1.  Update RAVE2 Buddy to the latest release, then update the BIOS: see [Updates, BIOS and support logs](rave2-setup-updates-bios-and-support-logs.md).

2.  Note the board's IP address if you want to use the menu from a browser: see [Networking](rave2-setup-networking.md).

3.  Install Vivado Lab Tools: see [Versal Lab](rave2-setup-versal-lab.md).

4.  Run the [board test](rave2-setup-board-test.md).

## Update the BIOS manually

Use this only if you cannot use RAVE2 Buddy, for example if the monitor stays blank until the BIOS is updated. Otherwise update the BIOS from the menu after installing; see [Updates, BIOS and support logs](rave2-setup-updates-bios-and-support-logs.md), which also lists the BIOS package for each board.

1.  Download the BIOS package for your board and extract the ZIP file to the root folder of a FAT32-formatted USB stick.

2.  Insert the stick into a Ryzen USB port, power on and press `DELETE` to enter BIOS setup. The **Main** tab shows the installed version under **Project Version**.

3.  Note any BIOS settings you have changed, then select **Save & Exit** → **Load Optimized Defaults**.

4.  Select **Launch EFI Shell from filesystem device** on the **Save & Exit** tab, and press `ESC` quickly to stop the auto launcher.

5.  Type `fs0:` (or `fs1:`, `fs2:`) and press `Enter`. Run `ls`. If you see a `flash` folder, run `cd flash`. Check that the `.rom` file and `flash.nsh` are listed.

6.  Run `flash.nsh` and follow the instructions on screen. Do not turn the power off.

7.  Power-cycle if asked, then check the new version in BIOS setup.

The BIOS **Main** tab:

![BIOS Main tab](attachments/rave2-setup-first-time-setup/core-06-bios-main.png)
