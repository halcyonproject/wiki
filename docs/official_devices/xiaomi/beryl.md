---
slug: /devices/beryl
pagination_next: null
pagination_prev: null
title: "Redmi Note 14 5G / 14 SE / 15R Pro / POCO M7 Pro 5G (beryl)"
---

# Redmi Note 14 5G / 14 SE / 15R Pro / POCO M7 Pro 5G (beryl)
:::info
## Device Information

- **Device:** Redmi Note 14 5G / 14 SE / 15R Pro / POCO M7 Pro 5G
- **Other codenames**: citrine
- **Release Date:** 2024, September 26
- **Chipset:** Mediatek Dimensity 7025 Ultra
- **RAM:** 6GB / 8GB / 12GB
- **Storage:** 128GB / 256GB / 512GB
- **Battery:** 5110 mAh
- **Display:** 6.67 inches, AMOLED, HDR10+, 120Hz, 1080x2400 pixels
- **Rear Camera:** 108 MP (Wide Global) / 64 MP (Wide India, CN, & POCO) + 8 MP (UltraWide (non-POCO & non-CN)) + 2 MP (Macro Non-CN / SE / 15R Pro)
- **Front Camera:** 20 MP (Wide non-CN) / 16MP (wide CN)
- **Halcyon Version:** Bloom, Calla
- **Maintainer:** naokoshoto
:::

<a href="https://get.hlcyn.org/builds/beryl/" class="button button--primary">Get builds</a>

## Installation Guide
:::caution
- Make sure to back up your data before proceeding.
- ***BREAKING CHANGES!!!*** Builds from August 2026 and onwards will be moving to **6.12 kernel base / OS 3.0.3xx**.
- **Firmware version 3.0.302.0 WOQMIXM** is required for builds from August 2026 and onwards.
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
```bash
adb sideload ota-halcyon_beryl-xxxxx.zip
```

## Troubleshooting

If you encounter any issues during or after the installation, feel free to ask in our chat group for solutions to common problems.
