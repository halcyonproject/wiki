---
slug: /devices/lime
pagination_next: null
pagination_prev: null
title: "Redmi 9T/9T NFC/9 Power/Note 9 4G (lime)"
---

# Redmi 9T/9T NFC/9 Power/Note 9 4G (lime)
:::info
## Device Information

- **Device:** Redmi 9T/9T NFC/9 Power/Note 9 4G
- **Release Date:** January 08, 2021
- **Chipset:** 	Qualcomm SM6115 Snapdragon 662
- **RAM:** 4 GB / 6 GB
- **Storage:** 64 GB / 128 GB
- **Battery:** 6000 mAh
- **Display:** 6.53 inches, IPS LCD, 1080 x 2340 pixels
- **Rear Camera:** Quad 48 MP (main) + 8 MP (ultrawide) + 2 MP (macro) + 2 MP (depth)
- **Front Camera:** 8 MP
- **Halcyon Version:** Tithonia, Ursinia, Viola, Bloom
- **Maintainer:** herobuxx
:::

<a href="https://get.hlcyn.org/builds/lime/" class="button button--primary">Get builds</a>

## Installation Guide
:::caution
- Make sure to back up your data before proceeding.
- Firmware version 14.0.5.0.SJQMIXM is required.
:::

### Method 1: Web Flasher (Recommended)
The easiest way to install Halcyon is via our browser-based Web Flasher. 

1. Reboot your device into **Fastboot mode** (Power + Volume Down).
2. Connect your device to your PC via USB.
3. Open the [Halcyon Web Flasher](https://flash.hlcyn.org) in a Chromium-based browser (Chrome, Edge, or Brave).
4. Select **Redmi 9T/9T NFC/9 Power/Note 9 4G (lime)** from the device list.
5. Click **Connect Device** and follow the on-screen instructions to complete the installation.

### Method 2: Fastboot Package (Manual)
If you prefer to flash using a manual script from your computer, you can use the Fastboot package. Refer to [this document](/fastboot-package) for more information on how to flash using Fastboot packages.

### Method 3: Recovery Installation (ADB Sideload)
This method involves flashing a custom recovery first, then sideloading the ROM package.

#### Step 1: Installing Recovery
1. Enter fastboot mode by using a key combination `Power + Vol Down`.
2. Connect your device to your PC via USB.
3. Verify that your PC detects the device with `fastboot devices`.
4. Flash the recovery onto your device using `fastboot flash recovery recovery.img`.
5. Reboot into recovery mode by holding `Power + Vol Up`.

#### Step 2: Installing ROM
1. Download the latest release of Halcyon.
2. Reboot into recovery mode.
3. Perform a **Format data**.
4. Return to the main menu.
5. Select **Apply update > Apply from ADB**.
6. Sideload the ROM using the following command:
```bash
adb sideload ota-halcyon_lime-xxxxx.zip
```

## Troubleshooting

If you encounter any issues during or after the installation, feel free to ask in our chat group for solutions to common problems.