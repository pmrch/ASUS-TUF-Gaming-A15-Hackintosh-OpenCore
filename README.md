# ASUS TUF Gaming A15 Hackintosh

OpenCore EFI for ASUS TUF Gaming A15 with AMD Ryzen 4000 series.
This model is the FA506IV. And you must place NootedRed kext back
to the kexts folder, because for installation, it would fail to 
display, so for installation, use the EFI without NootedRed otherwise
it won't boot.


![macOS](https://img.shields.io/badge/macOS-Big%20Sur%20%7C%20Monterey-blue)
![OpenCore](https://img.shields.io/badge/OpenCore-Latest-green)
![Status](https://img.shields.io/badge/Status-Stable-success)

## ⚙️ Hardware Specifications

| Component | Model |
|-----------|-------|
| **CPU** | AMD Ryzen 7 4800H |
| **RAM** | 16 GB |
| **Storage** | Intel NVMe 1 TB |
| **iGPU** | AMD Radeon Graphics (Renoir) |
| **dGPU** | NVIDIA GeForce RTX 2060 (Disabled) |
| **Ethernet** | Realtek RTL8111 |
| **WiFi/BT** | Realtek 8822CE (Not Working) |
| **Audio** | ALC Layout 11 |

## ✅ What's Working

- ✅ AMD Radeon iGPU (via NootedRed)
- ✅ Touchpad (I2C)
- ✅ Keyboard with brightness keys
- ✅ Ethernet
- ✅ Audio (Speaker, Microphone, Headphone Jack)
- ✅ USB Ports (Mapped)
- ✅ Sleep/Wake
- ✅ HDMI Output
- ✅ Brightness Control
- ✅ Volume Control
- ✅ Battery Management
- ✅ CPU Power Management

## ❌ What's Not Working

- ❌ **WiFi/Bluetooth** (Realtek 8822CE not supported)
- ❌ **NVIDIA RTX 2060** (Disabled via ACPI)
- ❌ AirDrop, Handoff, Continuity (due to WiFi card)

## 🔧 WiFi Solutions

Since the stock Realtek 8822CE card is not compatible with macOS, you have two options:

### Option 1: USB WiFi Dongle
Use a compatible USB WiFi adapter and install the appropriate kexts.

### Option 2: Replace WiFi Card (Recommended)
Replace the Realtek 8822CE with a compatible card such as:
- Fenvi BCM94360NG
- Intel AX200 (with AirportItlwm/IntelBluetoothFirmware)
- Any Broadcom BCM94352Z or BCM94360CS2 variant

## 📦 Kexts Used

| Kext | Purpose |
|------|---------|
| **Lilu.kext** | Patching engine |
| **NootedRed.kext** | AMD iGPU support |
| **VirtualSMC.kext** | SMC emulation |
| **SMCAMDProcessor.kext** | AMD CPU monitoring |
| **SMCBatteryManager.kext** | Battery status |
| **SMCLightSensor.kext** | Ambient light sensor |
| **SMCRadeonSensors.kext** | GPU temperature monitoring |
| **AppleALC.kext** | Audio support |
| **AppleMCEReporterDisabler.kext** | Disable MCE reports on AMD |
| **AMDRyzenCPUPowerManagement.kext** | CPU power management |
| **AmdTscSync.kext** | CPU core synchronization |
| **RealtekRTL8111.kext** | Ethernet driver |
| **NVMeFix.kext** | NVMe power management |
| **VoodooPS2Controller.kext** | Keyboard support |
| **VoodooI2C.kext** | I2C touchpad support |
| **VoodooI2CHID.kext** | I2C HID devices |
| **VoodooSMBus.kext** | SMBus support |
| **BrightnessKeys.kext** | Brightness key support |
| **ECEnabler.kext** | Embedded controller support |
| **RestrictEvents.kext** | System behavior patches |
| **USBToolBox.kext** | USB mapping utility |
| **UTBMap.kext** | USB port map |

## 🚀 Installation

1. Download the latest release from the [Releases](../../releases) page
2. Copy the EFI folder to your USB installer's EFI partition
3. Generate your own SMBIOS using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
   - Recommended SMBIOS: `MacBookPro16,3` or `iMacPro1,1`
4. Boot from USB and install macOS
5. Copy EFI to your system drive after installation

## ⚠️ Important Notes

- **NVIDIA GPU is disabled** via ACPI patches as Nvidia GPUs are not supported in macOS
- Boot argument `alcid=11` is required for audio to work
- You **must** generate your own serial numbers for iMessage/FaceTime
- This EFI has been tested on **macOS Big Sur** and **macOS Monterey**

## 📖 BIOS Settings

Before installation, configure these BIOS settings:

**Disable:**
- Fast Boot
- Secure Boot
- CSM

**Enable:**
- Above 4G Decoding (if available)
- EHCI/XHCI Hand-off

## 🙏 Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore and most kexts
- [AMD-OSX](https://github.com/AMD-OSX) for AMD kernel patches
- [ChefKissInc](https://github.com/ChefKissInc) for NootedRed
- [Dortania](https://dortania.github.io/) for comprehensive guides

## 📄 License

This project is provided as-is for educational purposes. Use at your own risk.

---

**Disclaimer:** Hackintosh is not supported by Apple. This is for educational purposes only.
