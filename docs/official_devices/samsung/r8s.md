---
slug: /devices/r8s
pagination_next: null
pagination_prev: null
title: "Samsung Galaxy S20 FE (Exynos) (r8s)"
---

# Samsung Galaxy S20 FE (Exynos) (r8s)

:::danger ⚠️ ATTENTION: Check Your Processor!
This build is **ONLY** for the **Exynos 990** variant (**r8s** / G780F). 
Flashing this on a Snapdragon device will cause a hard brick.

If your device has a **Snapdragon 865** processor (G780G / G781B), you need the **r8q** build.
**[Click here to go to the r8q (Snapdragon) page](/devices/r8q)**
:::


:::info

## Device Information

- **Device:** Samsung Galaxy S20 FE (Exynos) (r8s)
- **Release Date:** 2020, October 02
- **Chipset:** Exynos 990
- **RAM:** 6GB / 8GB
- **Storage:** 128GB
- **Battery:** 4500 mAh
- **Display:** 6.5 inches, AMOLED, 120Hz, 1080x2400 pixels
- **Rear Camera:** 12MP (wide), 12MP (ultrawide), 8MP (telephoto)
- **Front Camera:** 32 MP (wide)
- **Halcyon Version:** Bloom
- **Maintainer:** [CmdCtrlDevic3](https://github.com/CmdCtrlDevic3)
  :::

<a href="https://get.hlcyn.org/builds/r8s/" class="button button--primary">Get builds</a>

## Installation Guide

:::caution
Before proceeding, please remove all lockscreen security (PIN, password, pattern, and fingerprint) and ensure you have backed up your data. Keeping any lockscreen credentials active while switching ROMs can cause the partition responsible for FRP to get corrupted, which in turn locks you out once you move back to One UI. In such a case, bypassing it might be illegal in your country/region. We are not responsible for any malfunction resulting from not following these steps.
:::

### Requirements
1. A Windows/Linux/macOS PC with ADB and Heimdall installed

### Installing Recovery
1. Power off the device.
2. Enter Download mode by pressing and holding `Volume Up + Vol Down` keys and connect your device to your PC via USB.
3. Press `Volume Up` key.
4. Flash the recovery image onto your device.
```
heimdall flash --RECOVERY recovery.img
```
5. As soon as the device reboots, keep the USB cable connected and press and hold the `Power + Volume Up` keys in order to boot into the newly flashed recovery.

### Installing ROM

1. Download the latest release of Halcyon.
2. Reboot into recovery mode.
3. Perform a Format data.
4. Return to the main menu.
5. Select Apply update > Apply from ADB.
6. Now you can start sideloading with this command:

```
adb sideload ota-halcyon_r8s-xxxxx.zip
```

## Troubleshooting

If you encounter any issues during or after the installation, feel free to ask in our chat group for solutions to common problems.
