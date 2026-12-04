---
slug: /devices/gale
pagination_next: null
pagination_prev: null
title: "Redmi 13C/POCO C65 (gale)"
---

# Redmi 13C/POCO C65 (gale)

:::info
## Device Information

- **Device:** Redmi 13C/POCO C65
- **Release Date:** 10 November, 2023
- **Chipset:** 	Mediatek Helio G85
- **RAM:** 4 GB / 6 GB / 8 GB
- **Storage:** 128 GB / 256 GB
- **Battery:** 5000 mAh
- **Display:** 109.7 cm² (6.74 Inches), 450 nits (typ), 600 nits (HBM), 720 x 1600 pixels, 20:9 ratio (~260 ppi density)
- **Rear Camera:** 50MP (main), 2MP (macro)
- **Front Camera:** 8 MP
- **Halcyon Version:** Bloom, Calla
- **Maintainer:** wulan17
:::

<a href="https://get.hlcyn.org/builds/gale" class="button button--primary">Get builds</a>

## Installation Guide
:::caution
- Make sure to back up your data before proceeding.
- Firmware with 4.19 kernel is required for 16.2 and 17.0 (before December 2026) (OS1.0.5.0.UGPMIXM is recommended).
- Firmware with 6.6 kernel is required for 17.0+ (after December 2026) (OS2.0.209.0.VGPMIXM is recommended).
:::

### 6.6 Base ROM

### Method 1: Recovery Installation (ADB Sideload)
This method involves flashing a custom boot, lk and recovery first, then sideloading the ROM package.

#### Step 1: Installing Boot, LK and Recovery
1. Enter fastboot mode by using a key combination `Power + Vol Down`.
2. Connect your device to your PC via USB.
3. Verify that your PC detects the device with `fastboot devices`.
4. Flash the lk onto your device using `fastboot flash lk lk.img`.
5. Flash the boot onto your device using `fastboot flash boot boot.img`.
6. Flash the recovery onto your device using `fastboot flash vendor_boot vendor_boot.img`.
7. Reboot into recovery mode by using `fastboot reboot recovery`.

#### Step 2: Installing ROM
1. Download the latest release of Halcyon.
2. Reboot into recovery mode.
3. Perform a **Format data**.
4. Return to the main menu.
5. Select **Apply update > Apply from ADB**.
6. Sideload the ROM using the following command:
```bash
adb sideload ota-halcyon_gale-xxxxx.zip
```


### 4.19 Base ROM

### Method 1: Recovery Installation (ADB Sideload)
This method involves flashing a custom recovery first, then sideloading the ROM package.

#### Step 1: Installing Recovery
1. Enter fastboot mode by using a key combination `Power + Vol Down`.
2. Connect your device to your PC via USB.
3. Verify that your PC detects the device with `fastboot devices`.
4. Flash the recovery onto your device using `fastboot flash boot boot.img`.
5. Reboot into recovery mode by using `fastboot reboot recovery`.

#### Step 2: Installing ROM
1. Download the latest release of Halcyon.
2. Reboot into recovery mode.
3. Perform a **Format data**.
4. Return to the main menu.
5. Select **Apply update > Apply from ADB**.
6. Sideload the ROM using the following command:
```bash
adb sideload ota-halcyon_gale-xxxxx.zip
```

## Troubleshooting

If you encounter any issues during or after the installation, feel free to ask in our chat group for solutions to common problems.
