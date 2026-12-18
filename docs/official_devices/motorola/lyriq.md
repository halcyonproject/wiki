---
slug: /devices/lyriq
pagination_next: null
pagination_prev: null
title: "Motorola Edge 40 (lyriq)"
---

# Motorola Edge 40 (lyriq)

:::info
## Device Information

- **Device:** Motorola Edge 40
- **Release Date:** 2023, May 04
- **Chipset:** MediaTek Dimensity 8020 (6 nm)
- **RAM:** 8 GB
- **Storage:** 128 GB / 256 GB
- **Battery:** 4400 mAh
- **Display:** 6.55 inches, P-OLED, 144Hz, 1080x2400 pixels
- **Rear Camera:**
  - 50 MP (wide)
  - 13 MP (ultrawide)
- **Front Camera:** 32 MP (wide)
- **Halcyon Version:** Calla
- **Maintainer:** [Rex](https://github.com/rexix01)
:::

<a href="https://get.hlcyn.org/builds/lyriq/" class="button button--primary">Get builds</a>

## Installation Guide

:::caution
Make sure to back up your data before proceeding.  
Make sure to flash the required firmware to avoid bricks.
:::

### Method 3: Recovery Installation (ADB Sideload)
This method involves flashing a custom recovery first, then sideloading the ROM package.

#### Step 1: Installing Recovery
1. Enter bootloader mode by holding **Power + Volume Down**.
2. Connect your device to your PC via USB.
3. Verify that your PC detects the device using `fastboot devices`.
4. Flash the boot image onto your device using `fastboot flash boot boot.img`.
5. Flash the vendor boot image onto your device using `fastboot flash vendor_boot vendor_boot.img`.
6. Reboot into recovery mode by typing `fastboot reboot recovery` in the command line or navigate through bootloader and choose `Reboot to recovery`.

#### Step 2: Installing the ROM
1. Download the latest Halcyon build.
2. Reboot into recovery mode.
3. Perform a **Format Data**.
4. Return to the main menu.
5. Select **Apply update > Apply from ADB**.
6. Sideload the ROM using the following command:
```bash
adb sideload ota-halcyon_lyriq-xxxxx.zip
```

## Troubleshooting
If you encounter any issues during or after installation, feel free to ask in our chat group for help and solutions to common problems.
