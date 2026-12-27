---
slug: /development/maintainership/device-guidelines
sidebar_position: 2
---
# Device Source Code Guidelines

You can refer to the definitions of the keywords used [here](https://datatracker.ietf.org/doc/html/rfc2119).

## Device Tree and Vendor Tree

Device trees for Halcyon:

- **MUST** have proper commit authorship.  
- **MUST** have clear and descriptive commit titles.  
- **MUST** follow proper formatting for commit titles and descriptions.  
- **MUST** include a working proprietary files list.  
- **MUST NOT** ship any prebuilt APKs that do not come from Halcyon, including Google Camera and GrapheneOS Camera. 
- **MUST NOT** contain any unused overlays.  
- **MUST NOT** include any features that do not exist in the stock ROM.  
- **MUST NOT** remove packages that are included in the ROM by default.  
- **MUST NOT** include overlays unrelated to the device (e.g., QS tile order).  
- **MUST** have enforcing SELinux.  
- **MUST** use **ext4** for **Vanilla** builds (**EROFS** **MAY** be used for **GMS** builds; see [Technical Guidelines](/development/maintainership/tech_guidelines#partition-filesystem)).  
- **MAY** include OEM camera ports.
- **SHOULD** follow **AOSP directory and naming structure**.
- **SHOULD NOT** use **dirty hacks** or hardcoded paths (e.g., `system/etc/hosts` redirection).

## Kernel Source

Kernel sources for Halcyon:

- **MUST** have a complete commit history and proper authorship.  
- **MUST NOT** include any type of blocker (e.g., Boeffla Wakelock Blocker, FS blocker).  
- **MUST NOT** include any type of modification (e.g., KernelSU, APatch).  
- **MUST NOT** include any form of overclocking (e.g., CPU/GPU overclocking, screen overclocking).  
- **MUST** be buildable with AOSP Clang.
- **SHOULD** maintain **consistency with device trees**, including `defconfig`.
- **MUST** be able to boot **without modifications to init or recovery**.
- **MUST** not break **DTBO or recovery boot**.

### Kernel Maintenance and Porting Standards

Halcyon welcomes the responsible use of AI tools in kernel development, provided contributors follow the [AI-Assisted Contribution Guidelines](/development/ai-guidelines). However, kernel trees **MUST** remain clean, verifiable, and maintainable. Automated or ad-hoc changes that prioritize getting a tree to compile over proper kernel engineering are not acceptable.

- **Follow proper porting practices:** When rebasing, updating, or bringing up a kernel, all required downstream and OEM changes (such as device-specific drivers, board files, devicetree adjustments, and vendor hooks) **MUST** be properly ported and preserved. Essential vendor logic **MUST NOT** be dropped, stubbed out, or replaced with speculative rewrites.
- **Respect the target kernel architecture:** Android Common Kernel (ACK) and OEM/SoC vendor trees **MUST NOT** be treated as interchangeable with mainline Linux. Contributions **MUST** account for the differences in kernel interfaces, GKI/KMI requirements, and vendor-specific subsystems rather than applying incompatible mainline assumptions or blind cherry-picks.
- **Avoid hack-driven workarounds:** A kernel tree **MUST NOT** rely on accumulated hacks, forced compatibility shims, or arbitrary workarounds to compile or boot. Every change **SHOULD** address the root cause cleanly and follow standard kernel conventions.
- **Maintainable history:** Kernel commits **MUST** be clean, atomic, and understandable by human maintainers. Large, unexplained, or improvised patchsets generated without full comprehension and verification on hardware **MUST NOT** be submitted.
