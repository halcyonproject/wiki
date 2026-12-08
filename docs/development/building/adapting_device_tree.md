---
slug: /development/building/adapting_device_tree
sidebar_position: 2
title: "Adapting Your Device Tree"
---

# Adapting Your Device Tree

If you are bringing up Halcyon from an existing LineageOS (or AOSP-based) device tree, update your product makefiles so the build system recognizes your target as a Halcyon device.

## 1. Rename the Product Makefile & `PRODUCT_NAME`

Rename your device's product makefile from `lineage_<codename>.mk` to `halcyon_<codename>.mk` (for example, `lineage_rodin.mk` → `halcyon_rodin.mk`), and update `AndroidProducts.mk` to point to the renamed file.

Inside `halcyon_<codename>.mk`, update `PRODUCT_NAME` accordingly:

```makefile
PRODUCT_NAME := halcyon_rodin
```

## 2. Inherit the Common Halcyon Configuration

Replace the LineageOS common product inheritance with Halcyon's common configuration:

```makefile
# Inherit some common halcyon stuff.
$(call inherit-product, vendor/halcyon/config/common.mk)
```

## 3. Optional Device Properties

Halcyon provides a few system properties you can set (for example, via `PRODUCT_PRODUCT_PROPERTIES` or `product.prop`) to tailor behavior to your device's hardware and form factor:

| Property | Default | Description |
|---|---|---|
| `ro.halcyon.device.lowend` | `false` | Set to `true` on low-end devices or devices with weak computing power. Enables lightweight animations instead of AOSP's heavier default animations, and disables app open/close animation blur and recent tasks/overview blur by default (users can still re-enable blur from the toggle in Launcher settings). |
| `ro.halcyon.device.large` | `false` | Set to `true` when building for large-screen devices such as tablets. |
| `ro.surface_flinger.blur_scale` | `0.5` | Sets the SurfaceFlinger blur scale (`0.5` = 50% by default). You can tune this value manually to find the best balance between smooth performance and visual quality for your device. |

Example:

```makefile
PRODUCT_PRODUCT_PROPERTIES += \
    ro.halcyon.device.lowend=true \
    ro.surface_flinger.blur_scale=0.5
```

## 4. Shipping GMS / GApps

By default, `WITH_GMS` is set to `false` (building a Vanilla image). To include GMS / GApps in your Halcyon build, export `WITH_GMS=true` before building:

```bash
export WITH_GMS=true
```
