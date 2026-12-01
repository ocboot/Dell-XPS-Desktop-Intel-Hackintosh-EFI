# Dell XPS Desktop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Dell XPS Desktop Intel** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Dell XPS 8930** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-XPS-Desktop-Intel-Hackintosh-EFI/releases/download/latest/Dell-XPS-8930-EFI.7z) · [Details](https://ocboot.com/dell-xps-8930-efi/) |

## Model Notes & BIOS Settings

### Dell XPS 8930

Notes: The original build comes with a dGPU that must be physically removed to install using the iGPU; the iGPU may only support the HDMI port without adapters.

Alternatively, you can replace it with a supported native/OOB AMD GPU for Hackintosh installation.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Dell-XPS-Desktop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
