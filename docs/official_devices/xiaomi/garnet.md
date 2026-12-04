---
slug: /devices/garnet
pagination_next: null
pagination_prev: null
title: "Redmi Note 13 Pro 5G / POCO X6 5G (garnet)"
---

# Redmi Note 13 Pro 5G / POCO X6 5G (garnet)
:::info
## Device Information

- **Device:** Redmi Note 13 Pro 5G / POCO X6 5G 
- **Release Date:** 2023 September
- **Chipset:** 	Qualcomm SM7435 Snapdragon 7s Gen 2
- **RAM:** 8 GB / 12 GB / 16 GB
- **Storage:** 128 GB / 256 GB / 512 GB (UFS 2.2 / 3.1)
- **Battery:** 5100 mAh
- **Display:** 6.67 inches, AMOLED, HDR10+, 120Hz, 1220x2712 pixels
- **Rear Camera:** Triple 200/64 MP (main) + 8 MP (ultrawide) + 2 MP (telephoto macro)
- **Front Camera:** 16 MP (wide)
- **Halcyon Version:** Viola, Bloom, Calla
- **Maintainer:** Sif
:::

<a href="https://get.hlcyn.org/builds/garnet/" class="button button--primary">Get builds</a>

## Installation Guide
:::caution
- Make sure to back up your data before proceeding.
:::

### Method 1: Web Flasher (Recommended)
The easiest way to install Halcyon is via our browser-based Web Flasher. 

1. Reboot your device into **Fastboot mode** (Power + Volume Down).
2. Connect your device to your PC via USB.
3. Open the [Halcyon Web Flasher](https://flash.hlcyn.org) in a Chromium-based browser (Chrome, Edge, or Brave).
4. Select **Redmi Note 13 Pro 5G / POCO X6 5G (garnet)** from the device list.
5. Click **Connect Device** and follow the on-screen instructions to complete the installation.

### Method 2: Fastboot Package (Manual)
If you prefer to flash using a manual script from your computer, you can use the Fastboot package. Refer to [this document](/fastboot-package) for more information on how to flash using Fastboot packages.

### Method 3: Recovery Installation (ADB Sideload)
This method involves flashing a custom recovery first, then sideloading the ROM package.

#### Step 1: Installing Recovery
1. Enter fastboot mode by using a key combination `Power + Vol Down`.
2. Connect your device to your PC via USB.
3. Verify that your PC detects the device with `fastboot devices`.
4. Flash the recovery image onto your device using `fastboot flash recovery recovery.img`.
5. Reboot into recovery mode by typing `fastboot reboot` in the command line then hold `Power + Vol Up`.

#### Step 2: Installing ROM
1. Download the latest release of Halcyon.
2. Reboot into recovery mode.
3. Perform a **Format data**.
4. Return to the main menu.
5. Select **Apply update > Apply from ADB**.
6. Sideload the ROM using the following command:
```bash
adb sideload ota-halcyon_garnet-xxxxx.zip
```

## Troubleshooting

If you encounter any issues during or after the installation, feel free to ask in our chat group for solutions to common problems.
