---
slug: /devices/tanzanite
pagination_next: null
pagination_prev: null
title: "Redmi Note 14 4G (tanzanite)"
---

# Redmi Note 14 4G (tanzanite)

:::info

## Device Information

- **Device:** Redmi Note 14 4G
- **Release Date:** 2025, January 15
- **Chipset:** MediaTek Helio G99 (MT6789)
- **RAM:** 6 GB / 8 GB
- **Storage:** 128 GB / 256 GB
- **Battery:** 5500 mAh
- **Display:** 6.67 inches, AMOLED, 120Hz, 1080x2400 pixels
- **Rear Camera:** Triple 108 MP (wide) + 2 MP (macro) + 2 MP (depth)
- **Front Camera:** 20 MP (wide)
- **Halcyon Version:** Bloom, Calla
- **Maintainer:** Nathan
  :::

<a href="https://get.hlcyn.org/builds/tanzanite/" class="button button--primary">Get builds</a>


## Installation Guide

:::caution
- Make sure to back up your data before proceeding.
- Make sure you are on HyperOS **OS2.0.214.0.VOGEUXM** before flashing. If you are on HyperOS 3 and up, it's mandatory to downgrade.
:::

### Installing Recovery
1. Enter fastboot mode by using a key combination `Power + Vol Down`.
2. Connect your device to your PC via USB.
3. Verify that your PC detects the device with `fastboot devices`.
4. Flash the vendor boot image onto your device using `fastboot flash vendor_boot --slot=all vendor_boot.img`.
5. Reboot into recovery mode by typing `fastboot reboot` in the command line then hold `Power + Vol Up`.

### Installing ROM
1. Download the latest release of Halcyon.
2. Reboot into recovery mode.
3. Perform a **Format data**.
4. Return to the main menu.
5. Select **Apply update > Apply from ADB**.
6. Sideload the ROM using the following command:

```
adb sideload ota-halcyon_tanzanite-xxxxx.zip
```

## Troubleshooting

If you encounter any issues during or after the installation, feel free to ask in our chat group for solutions to common problems.
