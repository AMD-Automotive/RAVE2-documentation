<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - Versal Lab

Click **Versal™ AI Edge Series Gen 2 Lab** on the main menu to open the Lab dialog. It installs Vivado Lab Tools, runs the Vivado hardware server, opens consoles, and programs the Versal.

## Install Vivado Lab Tools

Programming the Versal, the board test and the hardware server all need Vivado Lab Tools on the board. They are not included in RAVE2 Buddy: download the installer from AMD and install it once. Installed releases are kept across RAVE2 Buddy updates.

**Easiest route:** on your own computer, open `http://<board-ip>/vivado-install`, download the installer from AMD in another tab, then use **Upload from browser**.

1.  Open the page: in the Lab dialog, choosing a release that is not installed under **Programming tools** offers to install it. The page is titled **Install Vivado™ Lab Tools**.

2.  Under **Release**, choose **2025.2** first. It is the base release, needed for Versal programming, the board test and the App Store. 2026.1 can be installed alongside it afterwards for the hardware server; the page will not install it until 2025.2 is present.

3.  **Download the installer from AMD**: scan the QR code with a phone, or use **Copy** or **Open here** for the link. You need an AMD account and must accept the licence terms. The page shows the expected file name and SHA-256.

4.  **Select installer**: **Upload from browser** uploads the `.tar` file from the computer you are using. **Found on this device** lists installers on a USB stick or in the board's Downloads folder (where **Open here** saves it); click **Rescan** after a download finishes. **SHA OK** means the file is the expected release.

5.  Click **Install**, read the two licence agreements, tick **I have read and accept the agreements above** and click **Accept and Install**. Installation takes under a minute.

6.  When it shows "Install of 2025.2 complete.", the release is ready to use.

The install page:

![Install Vivado Lab Tools](attachments/rave2-setup-versal-lab/core-40-vivado-install.png)

An installer selected, with its checksum verified:

![Installer selected, checksum OK](attachments/rave2-setup-versal-lab/core-41-vivado-selected.png)

The licence agreements:

![Licence agreements](attachments/rave2-setup-versal-lab/core-42-vivado-eula.png)

The finished install:

![Install complete](attachments/rave2-setup-versal-lab/core-44-vivado-done.png)

You can now run the [board test](rave2-setup-board-test.md). The rest of this page is for developers who program and debug their own Versal images.

## The Lab dialog

- **Programming tools** (title bar): the Vivado release to use, 2025.2 or 2026.1.

- **Vivado™ Hardware & ChipScope™ Servers**: starts `hw_server` (port 3121) and `cs_server` (port 3042) together, so Vivado on your computer can connect to the Versal. The status line lists the address to enter in Vivado for each network interface. The servers do not restart after a reboot. Changing the release under **Programming tools** also stops them and disconnects any Vivado session.

- **x86 Console**: a shell on the Ryzen as `amd-edf`. This account has no password and full `sudo` rights; see [SSH, serial consoles and peripherals](rave2-setup-ssh-serial-consoles-and-peripherals.md).

- **Serial 1** and **Serial 2**: the Versal serial ports (`/dev/ttyUSB1` and `/dev/ttyUSB2`, 115200 baud). Serial 1 carries the Versal's start-up output and Linux console; what appears on Serial 2 depends on the Versal image. Sessions are shared by everyone viewing them.

- **Reboot**, and **Reboot Versal** on the main menu: reset the Versal after asking for confirmation.

**Program Versal and Flash Devices** has three tabs: **Flash Program** and **UFS Layout**, described below, and **Jtag Program**, which loads a `boot.bin` or `.pdi` over JTAG without writing flash.

The **Jtag Program** tab:

![Jtag Program tab](attachments/rave2-setup-versal-lab/max-06-versal-lab-jtag.png)

## Program custom Versal payloads

**Flash Program** writes your own Versal images: boot firmware to the Versal's OSPI flash, and the operating system and root filesystem to its UFS storage. To build your own image, use the two RAVE2 Yocto layers for the AMD Embedded Development Framework (EDF): [meta-erica-edf](https://github.com/AMD-Automotive/meta-erica-edf) and [meta-erica-h-hardware](https://github.com/AMD-Automotive/ERICA-H_meta-erica-h-hardware). The meta-erica-edf README explains how to build a payload.

1.  Open the Lab dialog → **Program Versal and Flash Devices** → **Flash Program**.

2.  Fill in **OSPI Image** and/or **Rootfs WIC**. Each field takes a URL, a Dropbox share link or a local path, or use the icons: clock = previously uploaded files, folder = upload from your computer, USB stick = browse USB media or an installed Ubuntu.

3.  Click **Program** and confirm. This erases what is on the Versal.

4.  Wait for "ALL OPERATIONS COMPLETED SUCCESSFULLY!" and "\[payload\] Done." A 2 GB root filesystem with its OSPI image takes about 2 minutes.

The **Flash Program** tab:

![Flash Program tab](attachments/rave2-setup-versal-lab/max-05-versal-lab-flash.png)

- Rootfs WIC: the UFS WIC output of the build (`.wic.ufs`, optionally `.gz` or `.zst`). SD-card WICs do not work, because the UFS uses 4096-byte sectors.

- OSPI image: a `boot.bin`, optionally `.gz` or `.zst`.

- Filling in only one field updates only that part, after a warning that OSPI and root filesystem could mismatch.

- **Bmap (Optional)** speeds up WIC programming and reveals **Advanced** options (erase first, program individual partitions). These are experimental and can lose data.

## UFS Layout

The Versal's UFS storage is divided into logical units (LUNs). LUN 0 holds the Versal root filesystem and is what **Flash Program** writes; other LUNs are optional. Most users never need this tab: the factory layout works with the board test and App Store applications.

The **UFS Layout** tab:

![UFS Layout tab](attachments/rave2-setup-versal-lab/core-50-ufs-tab.png)

### Read the layout

1.  Click **Read layout from target**. The Versal restarts into a recovery mode, the menu reads the UFS device, then the Versal boots normally again. This takes about 30 seconds and changes nothing.

2.  When it shows "Target read. Nothing has been changed.", **Current Layout** lists each LUN with its size, allocation units and device name, and the UFS part, allocation unit size and total allocatable capacity.

Reading the layout:

![Reading the layout](attachments/rave2-setup-versal-lab/core-51-ufs-reading.png)

The current layout. Layouts differ between boards; this one has four LUNs:

![Current Layout](attachments/rave2-setup-versal-lab/core-52-ufs-current.png)

### Plan a new layout

**Modify Layout** starts from the current layout. Tick **used** to bring the next LUN into service, set sizes (they snap to whole allocation units), mark one LUN as **remainder** to give it whatever is left, and tick **boot** for up to two boot LUNs. Nothing is written while you edit; **Reset** discards your changes.

**Modify Layout**:

![Modify Layout](attachments/rave2-setup-versal-lab/core-53-ufs-modify.png)

The same view after bringing a fifth LUN into service:

![Modify Layout with a new LUN](attachments/rave2-setup-versal-lab/core-54-ufs-modify-edit.png)

### Write the layout

**Writing a layout erases the whole UFS device**, including the Versal root filesystem. The Versal will not boot afterwards until you program an image with **Flash Program**. If the tab shows "PROVISIONING LOCKED", the device's layout was permanently frozen and cannot be changed.

1.  Click **Overwrite UFS Layout**, or **Restore Factory Default** to go back to the device's factory layout.

2.  Read the confirmation, which lists the new layout. Click **Erase and re-provision** to write it, or **Cancel**.

3.  Program an image from **Flash Program** before booting the Versal.

The confirmation:

![Overwrite confirmation](attachments/rave2-setup-versal-lab/core-55-ufs-confirm.png)
