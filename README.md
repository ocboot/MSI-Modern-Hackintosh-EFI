# MSI Modern — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **MSI Modern** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **MSI Modern 14 a10m MS-14B3** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Modern-Hackintosh-EFI/releases/download/latest/MSI-Modern-14-a10m-MS-14B3-EFI.7z) · [Details](https://ocboot.com/msi-modern-14-a10m-ms-14b3-efi/) |

## Model Notes & BIOS Settings

### MSI Modern 14 a10m MS-14B3

Likely an overseas variant of an MSI laptop—not a common model. It is somewhat tricky to install, though overall hardware support is decent and mostly functional, including trackpad and Wi-Fi. For this 10th Gen CPU, Monterey 12.4 was chosen and runs with decent performance.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/MSI-Modern-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
