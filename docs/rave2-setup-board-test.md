<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - Board test

The board test programs a diagnostic image onto the Versal and runs a set of hardware tests. **Program board test** and **Run board test** are on the main menu.

## Before you start: install Vivado Lab Tools

**Program board test needs Vivado Lab Tools on the board.** They are not included in RAVE2 Buddy. Without them, programming fails with "Cannot find Vivado/HW Server settings". Install release 2025.2 first: see [Versal Lab](rave2-setup-versal-lab.md).

## Program the board test

This replaces whatever image is on the Versal.

1.  Click **Program board test**.

2.  Confirm "Reprogramming the Versal OSPI/UFS will erase current contents. Are you sure?" with **Continue**.

3.  Follow progress in the terminal. The tabs **Program OSPI**, **OSPI Log**, **Program filesystem**, **FS Log** and **Summary** show each stage. Programming takes about 2 minutes.

4.  Wait for "ALL OPERATIONS COMPLETED SUCCESSFULLY!", "\[payload\] Versal PCIe endpoint detected." and "\[payload\] Done.", with status `exited:0`. Close the terminal with **X**.

5.  **Wait at least 20 seconds** before you open **Run board test**. The Versal is still starting up.

The confirmation:

![Program board test confirmation](attachments/rave2-setup-board-test/max-14-program-confirm.png)

The terminal when programming has finished:

![Program board test complete](attachments/rave2-setup-board-test/max-16-program-done-masked.png)

If the tests are started before the Versal has finished starting, it can stop in its bootloader and the test page finds no tests. Always wait the 20 seconds.

## Run the board test

1.  Click **Run board test**.

2.  On the **Board System Test** page, click **Run all tests**. A full run takes about 30 seconds; a test that hangs is stopped after 60 seconds.

3.  Click a test to see its console output, or the arrow on its card to run it again.

The results:

![Board test results](attachments/rave2-setup-board-test/max-18-board-test-results.png)

The output of one test:

![Test output](attachments/rave2-setup-board-test/max-19-board-test-output.png)

If the Versal is not running the board-test image, the page shows "Board test image not detected" with a link to **Program board test**:

![Board test image not detected](attachments/rave2-setup-board-test/max-13-board-test-before.png)

## What a healthy board shows

The test list is read from the Versal image when the page opens. With nothing extra connected, the CAN, iperf and PMOD tests fail because they need external test hardware, and the TPM test depends on the board revision. All other tests should pass. That result means the board is good.

|                        |                                                                                                            |                                                                    |
|------------------------|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| Test (card title)      | What it checks                                                                                             | Needs                                                              |
| Can test               | CAN bus loopback.                                                                                          | An external CAN device or loopback. Fails without one.             |
| Dp test                | Shows a test pattern on the Versal DisplayPort output.                                                     | A monitor on the Versal Mini DisplayPort connector.                |
| Ethernet test          | Link between the Versal and the on-board Ethernet switch.                                                  | Nothing.                                                           |
| Iperf test             | iperf3 throughput to a server. Defaults: server 192.168.0.10, at least 80 Mbps; both editable on the card. | A PC running `iperf3 -s`. Fails without one.                       |
| Iperf10g test          | As above over the 10G port, at least 8000 Mbps.                                                            | A 10G iperf3 server. Fails without one.                            |
| Pmod test              | GPIO loopback on four pin pairs of the PMOD expansion header.                                              | The PMOD loopback test harness on the I/O board. Fails without it. |
| Rave2 i2c iob tests    | Scans the I2C devices on the I/O board.                                                                    | Nothing.                                                           |
| Swprom test            | PMC_GPIO 1-Wire EEPROM.                                                                                    | Nothing.                                                           |
| Tpm test               | Versal TPM device.                                                                                         | Passes or fails depending on the board revision.                   |
| Ufs test               | Versal UFS storage.                                                                                        | Nothing.                                                           |
| Usb test               | Versal USB interface.                                                                                      | Nothing.                                                           |
| Versal2 mmi pcie check | PCIe link between the Ryzen and the Versal.                                                                | Nothing.                                                           |
| Versal2 power test     | All Versal power rails are in range.                                                                       | Nothing.                                                           |
