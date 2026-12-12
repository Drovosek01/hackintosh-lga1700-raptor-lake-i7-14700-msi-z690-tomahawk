# My Hackintosh

Language: [Русский](./README_RU.md) | English

- [My Hackintosh](#my-hackintosh)
  - [🧮 Quick Summary](#-quick-summary)
  - [🖥️ PC Hardware](#️-pc-hardware)
    - [Hardware Details](#hardware-details)
  - [📊 What has been tested](#-what-has-been-tested)
    - [Operating Systems](#operating-systems)
    - [What works or doesn't work in macOS](#what-works-or-doesnt-work-in-macos)
    - [What hasn't been tested](#what-hasnt-been-tested)
  - [🔨 Which Kexts were used](#-which-kexts-were-used)
  - [🛠️ Which SSDTs were used](#️-which-ssdts-were-used)
  - [⚙️ BIOS/UEFI Settings](#️-biosuefi-settings)
  - [📊 Benchmark test results](#-benchmark-test-results)
  - [Config settings](#config-settings)
  - [What I did](#what-i-did)
  - [Where to start for you](#where-to-start-for-you)
    - [If you have the exact same hardware as mine](#if-you-have-the-exact-same-hardware-as-mine)
    - [If you have different hardware](#if-you-have-different-hardware)
  - [Also...](#also)
  - [Credits](#credits)


## 🧮 Quick Summary

I liked the final result.

However, I didn't like how much time I had to spend achieving it and figuring out all the pitfalls (configuration nuances) of Hackintosh.

## 🖥️ PC Hardware

- Motherboard
  - [MSI MAG Z690 Tomahawk WIFI](https://www.msi.com/Motherboard/MAG-Z690-TOMAHAWK-WIFI)
    - Chipset: Intel Z690
    - Socket: LGA 1700
    - Audio codec: Realtek ALC4080
    - Wired network: Intel I225-V 2.5Gbps LAN controller
    - Wireless network: Intel AX211 - Wi-Fi 6E + Bluetooth 5.3
- Processor
  - [Intel Core i7-14700](https://www.intel.com/content/www/us/en/products/sku/236781/intel-core-i7-processor-14700-33m-cache-up-to-5-40-ghz/specifications.html)
    - Raptor Lake-R
    - 20 cores - 28 threads
- RAM
  - 2 x [32 GB DDR5 6000 MHz Corsair CMK64GX5M2B6000C36](https://www.corsair.com/us/en/p/memory/cmk64gx5m2b6000c30/w_608)
- Graphics Card
  - [PowerColor AMD Radeon RX 6600](https://www.powercolor.com/product-detail23.htm)
    - GPU name: Navi 23
    - Architecture: RDNA2
- Storage
  - WD Black SN850 1TB - NVMe SSD (WDS100T1X0E-00AFY0)
  - Samsung PM9A1 1TB - NVMe SSD (SAMSUNG MZVL21T0HCLR-00B00)
  - WD Black SN730 1TB - NVMe SSD (WDC PC SN730 SDBQNTY-1T00-1001)
  - 2 Western Digital HDDs
- Cooler
  - [ID-Cooling SE 224 XT Black](https://idcooling.com/product/detail?id=210&name=SE-224-XT%20BLACK)
- Power Supply
  - Be Quiet 600W
- Monitors
  - Digma (1920x1080) - via HDMI
  - HP Z23n (1920x1080) - via DisplayPort

### Hardware Details

[Here](https://github.com/Drovosek01/hackintosh-lga1700-raptor-lake-i7-14700-msi-z690-tomahawk/releases/tag/computer-hardware-data) I saved an archive with an AIDA64 report (in English and Russian) and extracted ACPI data — DSDT and SSDT files obtained in different ways.

Using the information from the files in this archive, you can analyze the computer components in more detail.

## 📊 What has been tested

### Operating Systems

Working on the computer:
- macOS
  - macOS Tahoe 26.7.3
  - macOS Sequoia 15.8.3
- Windows
  - Windows 11 Pro 26H2

I don't have an iPhone, but I do have an M1 MacBook Air. I'm not a die-hard "Apple user" and probably don't know some Apple ecosystem features. Whatever I knew and whatever might not work due to Hackintosh configuration quirks — I tested.

There is also an interesting checklist here if you're going to check how your Hackintosh works - https://chriswayg.gitbook.io/opencore-visual-beginners-guide/step-by-step/hackintosh-checklist

### What works or doesn't work in macOS

SMBIOS: [MacPro7,1](https://everymac.com/systems/apple/mac_pro/specs/mac-pro-12-core-3.3-xeon-w-silver-tower-workstation-2019-specs.html)

| Component | Status | Notes |
| - | - | - |
| USB 2.0 / USB 3.0 | ✅ Working | First I used [USBInjectAll.kext](https://github.com/kaoskinkae/USBInjectAll), and then configured 15 ports using the [USBMap utility by corpnewt](https://github.com/corpnewt/USBMap) |
| Sleep and Wake | ✅ Working | With a properly configured USB map + SSDT-EC-USBX-DESKTOP.aml + SSDT-RHUB.aml + the "Disable RTC wake scheduling" patch |
| Audio | ✅ Working | ALC4080 works over the USB bus and doesn't need any kexts (neither AppleALC nor VoodooHDA) |
| LAN / Ethernet | ✅ Working | In the end I use [AppleIGC.kext by dr0pmead](https://github.com/dr0pmead/AppleIGC) because this kext works with AppleVTD enabled |
| WiFi | ✅ Working | In the end I use [ForbiddenItlwm.kext](https://github.com/retropineaple/ForbiddenItlwm) |
| Bluetooth | ⚠️ Partially working | For now I use [ForbiddenItlwm.kext](https://github.com/retropineaple/ForbiddenItlwm), but there are times when Bluetooth stops working and only a PC reboot helps |
| Power Management | ✅ Working | SSDT-PLUG-ALT.aml + CpuTopologyRebuild.kext + CPUFriend.kext + custom CPUFriendDataProvider.kext by @Vandroiy. In IntelPowerGadget, CPU frequency "floats" between 700 MHz and 5.3 GHz — SpeedStep, HWP, and other technologies probably work without issues |
| AirDrop | ⚠️ Partially working | For now I use [ForbiddenItlwm.kext](https://github.com/retropineaple/ForbiddenItlwm), but there are times when Bluetooth stops working and only a PC reboot helps, and without working Bluetooth AirDrop doesn't work either |
| Hardware Acceleration H.264, HEVC | ✅ Working | My AMD Radeon RX 6600 graphics card works even without any kexts, but I still added [WhateverGreen.kext by Carnations-Botanica](https://github.com/Carnations-Botanica/WhateverGreen) just in case |
| macOS Updates | ✅ Working | I use [iBridged.kext](https://github.com/Carnations-Botanica/iBridged) and updated smoothly from macOS 15.8.3 to macOS 26.7.3 without editing the config before updating |
| Hardware Sensors | ✅ Working | SMCProcessor.kext + SMCSuperIO.kext + SMCRadeonSensors.kext |
| AppleVTD | ✅ Working | paired with blocking the stock DMAR table and adding SSDT-DMAR with fixed paths for my platform |

- obviously, anything connected via USB will also work, because I properly configured USB
- the integrated graphics core in the Intel processor is disabled via the `-wegnoigpu` boot argument and does not work in macOS, though it works in Windows
  - there are already kexts (such as [WhateverXe by @b00t0x](https://github.com/b00t0x/WhateverXe) or [WhateverXe by @macintelk](https://github.com/macintelk/WhateverXe) or [WhateverXe by @retropineaple](https://github.com/retropineaple/WhateverXe) or [WTLIntelGfx by @watchthelight-labs](https://github.com/watchthelight-labs/WTLIntelGfx)) that allow enabling Intel integrated graphics, but as I understand it, they won't let you make the Intel iGPU work as a second GPU to help with encoding/decoding and spoof the Hackintosh as an iMac instead of MacPro

### What hasn't been tested

- iMessage, Continuity, Handoff, Universal Clipboard, and other iOS-related features — because I have neither an iPhone nor an iPad
- DRM (Apple TV+, Netflix 4K) — I don't watch movies on Apple TV and Netflix
- audio via HDMI and DisplayPort — my monitors don't have speakers

## 🔨 Which Kexts were used

| Name | Developer + Link | Notes |
| - | - | - |
| Lilu | [acidanthera](https://github.com/acidanthera/Lilu) | The foundation of foundations |
| VirtualSMC | [acidanthera](https://github.com/acidanthera/VirtualSMC) | SMC emulation |
| AppleIGC | [dr0pmead](https://github.com/dr0pmead/AppleIGC) | For the Intel I225-V LAN/Ethernet network card. There is also [AppleIGC.kext by @SongXiaoXi](https://github.com/SongXiaoXi/AppleIGC), but at least the latest v1.9 doesn't work with AppleVTD enabled |
| CPUFriend | [acidanthera](https://github.com/acidanthera/CPUFriend) | + custom [CPUFriendDataProvider.kext](https://i.applelife.ru/2021/04/487863_CPUFriendDataProvider.kext.zip) by [@Vandroiy](https://applelife.ru/threads/frequencyvectors-cpufriend.1869656/page-15#post-937613) so the processor can boost up to the advertised 5.3 GHz under load. Without these 2 kexts, CPU frequency doesn't go above 4 GHz according to IntelPowerGadget |
| CpuTopologyRebuild | [b00t0x](https://github.com/b00t0x/CpuTopologyRebuild) | For properly passing CPU core topology to the system |
| CpuTscSync | [acidanthera](https://github.com/acidanthera/CpuTscSync) | For synchronizing Time Stamp Counters (TSC) between Intel CPU cores in macOS. *Although, it seems the system works fine without this kext too* |
| FeatureUnlock | [acidanthera](https://github.com/acidanthera/FeatureUnlock) | For unlocking Apple ecosystem features that are officially locked on older Mac models and many Hackintosh configurations. Although, since I don't have iOS devices and a modern SMBIOS is set in the system, I probably don't need this kext |
| NVMeFix | [acidanthera](https://github.com/acidanthera/NVMeFix) | For fixing power management and improving compatibility of third-party NVMe SSDs in macOS. *Although, it seems the system works fine without this kext too* |
| RestrictEvents | [acidanthera](https://github.com/acidanthera/RestrictEvents) | For blocking macOS system notifications and processes that cause errors on non-standard hardware, as well as spoofing CPU info and receiving updates |
| USBPorts | [corpnewt](https://github.com/corpnewt/USBMap) | Individually generated kext that describes the exact map of 15 USB ports I selected when configuring this specific motherboard for macOS and disables all other USB ports in macOS. In principle, the system boots with [USBInjectAll.kext](https://github.com/kaoskinkae/USBInjectAll) too, but sleep works incorrectly with it. Initially I tried creating a 15-USB map using the [USBToolBox utility by @laobamac](https://github.com/laobamac/USBToolBox), but for some reason that utility showed strange behavior on this computer and, when plugging a flash drive into one of the USB 3.0 ports, showed that the flash drive was connected to the same USB 2.0 port the keyboard was connected to. So I gave up on USBToolBox and first booted macOS with [USBInjectAll.kext](https://github.com/kaoskinkae/USBInjectAll) until I configured the 15-USB-port map using [USBMap](https://github.com/corpnewt/USBMap) inside a running macOS |
| XHCI-unsupported | [kaoskinkae](https://github.com/kaoskinkae/USBInjectAll) | Makes the standard macOS USB driver (AppleUSBXHCIPCI) recognize USB 3.0 controllers that lack native support from Apple |
| iBridged | [Carnations-Botanica](https://github.com/Carnations-Botanica/iBridged) | For restoring standard [macOS OTA ("over-the-air") updates](https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/S_System_Updates/OTA_Updates.md) on Hackintoshes using SMBIOS profiles from Macs with the Apple T2 security chip. [On macOS 14.4+](https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/W_Workarounds/macOS14.4.md), before installing or updating macOS, for the new macOS version to install, you need to set [SecureBootModel to Disabled](https://github.com/perez987/Apple-Secure-Boot-and-Vault-with-OpenCore) in the config, and then after installing the update or new macOS version — set SecureBootModel back to Default in the config. iBridged.kext solves this exact issue, and with it you don't have to touch SecureBootModel when updating/installing macOS |
| WhateverGreen | [Carnations-Botanica](https://github.com/Carnations-Botanica/WhateverGreen) | For proper initialization, stable operation, and fixing graphics artifacts on GPUs (AMD, Intel, NVIDIA) in macOS. *Although, it seems the system works fine without this kext too*. I use a slightly modified version of this kext because the original kext from acidanthera doesn't work (macOS fails to boot) paired with the iBridged kext. There are no compiled versions or an issues tab in that WhateverGreen repository, so I compiled this kext myself and published it [in the issues section of the iBridged repository](https://github.com/Carnations-Botanica/iBridged/issues/5) |
| ForbiddenItlwm | [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) | For WiFi with the Intel AX211 module on macOS 14, 15, 26. There are alternative kexts for this WiFi module — [Eric-AirportItlwm by @Ersiter](https://github.com/Ersiter/Eric-AirportItlwm) or [AirportItlwm-Tahoe by @kgp-macPro](https://github.com/kgp-macPro/AirportItlwm-Tahoe) or [itlwm by @laobamac](https://github.com/laobamac/itlwm) or [itlwm by @OpenIntelWireless](https://github.com/OpenIntelWireless/itlwm) (though v2.4.0 kexts by @OpenIntelWireless work up to macOS 14 max). I use ForbiddenItlwm.kext only because the project's repository has kexts for AirDrop along with the project's kexts |
| IntelBluetoothFirmware | [lshbluesky](https://github.com/lshbluesky/IntelBluetoothFirmware) | For loading firmware into Intel Bluetooth modules at macOS startup, without which the wireless adapter physically cannot turn on. The original version is in the [OpenIntelWireless](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) repository, but the kext hasn't been updated there for a long time and, if I remember correctly, in my tests it didn't work on macOS 15 and macOS 26, so I use the kext by @lshbluesky |
| BlueToolFixup | [acidanthera](https://github.com/acidanthera/BrcmPatchRAM) | For third-party Bluetooth modules (Broadcom, Intel, Cypress, etc.) on macOS 12 Monterey and newer |
| BTLEAdvFixup | [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) | For fixing Bluetooth Low Energy (BLE) advertisements and Apple ecosystem features (AirDrop, Continuity, Handoff) on third-party wireless adapters |
| SMCProcessor | [acidanthera](https://github.com/acidanthera/VirtualSMC) | CPU sensor information. *Although, it seems the system works fine without this kext too* |
| SMCSuperIO | [acidanthera](https://github.com/acidanthera/VirtualSMC) | Hardware sensor information. *Although, it seems the system works fine without this kext too* |
| SMCRadeonSensors | [chefkiss/AppleHax](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors) | GPU sensor information. *Although, it seems the system works fine without this kext too* |

- graphics acceleration on my GPU works even without WhateverGreen.kext, though as an experiment I tried using [NootRX.kext](https://github.com/ChefKissInc/NootRX), and with it macOS wouldn't boot for me
- if you don't need AirDrop, instead of the Bluetooth kexts from the [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) repository you can use [IntelBTUnified by @laguillo](https://github.com/laguillo/IntelBTUnified) or [IntelBTUnified by @macintelk](https://github.com/macintelk/IntelBTUnified)
- for Bluetooth to work, you also need to add 2 "parameters" to the config — bluetoothExternalDongleFailed and bluetoothInternalControllerInfo with data made of zeros, though the repositories with Bluetooth kexts don't mention this for some reason
- potentially [IntelHybridCores.kext](https://github.com/rodgod-rr/IntelHybridCores) might solve some macOS issues (or create new ones) with processors that have an unusual core topology. I tried this kext and didn't notice any changes. It's probably relevant on mobile systems to use battery charge more efficiently, so I went back to using CpuTopologyRebuild.kext

## 🛠️ Which SSDTs were used

| Name | Developer + Link | Notes |
| - | - | - |
| SSDT-PLUG-ALT | [dortania](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-PLUG-DRTNIA.aml) | For enabling native CPU power management (XCPM) on modern Intel platforms (12th-gen Alder Lake, 13th-gen Raptor Lake, 14th-gen and newer), where cores in the motherboard's ACPI are declared as regular devices (Device) rather than processor objects (Processor) |
| SSDT-EC-USBX-DESKTOP | [dortania](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-EC-USBX-DESKTOP.aml) | For proper booting of macOS Catalina (10.15) and newer by creating a fake Embedded Controller, as well as for proper power and current management of USB ports |
| SSDT-AWAC | [dortania](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-AWAC.aml) | For disabling the new AWAC system clock and forcing the classic Real-Time Clock (RTC), without which macOS cannot boot and hangs early during startup |
| SSDT-RHUB | [dortania](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-RHUB.aml) | For forcing a reset and re-initialization of the motherboard's USB Root Hubs in macOS so the system can re-detect all physical USB ports |
| SSDT-SBUS-MCHC | Generated in [SSDTTime](https://github.com/corpnewt/ssdttime) | For proper initialization of the System Management Bus controller (SMBus) and memory controller (MCHC) in macOS. More details about this [from @5T33Z0](https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/01_Adding_missing_Devices_and_enabling_Features/System_Management_Bus_and_Memory_Controller_(SSDT-SBUS-MCHC)/README.md) and [from dortania](https://dortania.github.io/Getting-Started-With-ACPI/Universal/smbus-methods/manual.html#edits-to-the-sample-ssdt). *Although, it seems the system works fine without this SSDT too* |
| SSDT-HPET | Generated in [SSDTTime](https://github.com/corpnewt/ssdttime) | For fixing interrupt conflicts (IRQ) and forcing the High Precision Event Timer (HPET) in macOS, on which built-in audio, USB ports, and system buses depend. *Although, it seems the system works fine without this SSDT too* |
| SSDT-DMAR | manually using the [template by @5T33Z0](https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/00_ACPI/ACPI_Dropping_Tables) | (paired with blocking the stock DMAR table) needed to fix Intel VT-d (IOMMU) in macOS in order to get Intel network controllers and Thunderbolt working and eliminate kernel panics with I/O virtualization enabled. More details about this [from @Stick-Study](https://github.com/Stick-Study/Universal-EFI-for-Intel-Hybrid-Architecture/wiki/AppleVTD_English#fixing-the-dmar-table) or [from olarila](https://olarila.com/topic/39728-how-to-extract-and-edit-dmar-table-on-hackintosh/) or [from elitemacx86](https://elitemacx86.com/threads/how-to-fix-dmar-table-on-macos-memory-mapping.964/) |
| SSDT-DMAC | manually using the [template by @5T33Z0](https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/01_Adding_missing_Devices_and_enabling_Features/DMA_Controller_(SSDT-DMAC)) | For adding a description of the classic Direct Memory Access Controller (DMAC, ID PNP0200) on the LPCB bus to ACPI to bring the system's device structure closer to real Macs. *Although, it seems the system works fine without this SSDT too* |
| SSDT-VEGA | manually using the [template by @perez987](https://github.com/perez987/macOS-12-13-on-Z390-with-OpenCore) | For proper GPU initialization, HDMI/DisplayPort audio output, and power management (PowerPlay) in macOS. This helped me fix an issue where macOS would sometimes boot to a black screen (as if turned off). This issue can also be fixed with SSDT-BRG0 from the same repository with instructions |

## ⚙️ BIOS/UEFI Settings

Compared to default BIOS/UEFI settings, I made the following changes:
- Fast Boot: Disabled
- CFG Lock: Disabled
- Re-Size BAT Support: Enabled
- Short Duration Power Limit: 250
- Long Duration Power Limit: 180
- XMP Profile: the one that gives 6000 MHz

I didn't touch the rest of the settings, and many options are already enabled by default (for example, Hyper Threading, SATA Mode: AHCI, EHCI/XHCI Hand-off, etc.).

## 📊 Benchmark test results

In a [separate file](./benchmarks.md)

## Config settings

In a [separate file](./efi_config.md)

## What I did

In a [separate file](./what_I_did.md)

## Where to start for you

### If you have the exact same hardware as mine

If you have the exact same hardware as mine, then you probably just need to use my entire EFI folder with all my settings.

And in BIOS/UEFI, disable Secure Boot or enable the `DisableSecurityPolicy` quirk.

The only things you might need to change:
- USBPorts.kext — you may need to create a USB map for your configuration/tasks
- SSDT-DMAC.aml — adjust the path for your configuration
- SSDT-DMAR.aml — adjust the path for your configuration
- SSDT-HPET.aml — adjust the path for your configuration
- SSDT-USB-Reset.aml — adjust the path for your configuration
- SSDT-SBUS-MCHC.aml — adjust the path for your configuration
- SSDT-USBW.aml — adjust the path for your configuration
- SSDT-VEGA.aml — adjust the path for your configuration

### If you have different hardware

There is no single path to configuring a Hackintosh. Nowadays, with the development of neural networks, almost every week a new kext or driver appears/updates that solves some issue, and the kexts currently used in my build might be outdated by the time you read this text.

If you don't care too much about an ideal result — start by creating an EFI for your hardware using the [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify) utility.

If you want to understand every Hackintosh configuration step you take, dedicate a week to learning about the Hackintosh topic, then start by reading the ["What I Did"](what_I_did_RU.md) file, and after reading it — read the information at all the links on that page. From top to bottom.

## Also...

- on macOS 14 Sonoma and older versions of macOS — WiFi with [AirportItlwm.kext](https://github.com/OpenIntelWireless/itlwm) will work without [OCLP](https://github.com/dortania/OpenCore-Legacy-Patcher/), but time moves on and soon that version of macOS won't be considered modern, so I decided to install macOS 15 since it's newer and already has stable versions
- the lack of AirDrop isn't a problem; instead of it you can use [LocalSend](https://localsend.org/) or [Blip](https://blip.net/) or similar apps
- I haven't had any iOS devices — iMessage and FaceTime don't matter to me at all, I don't use them

## Credits

Thanks should go to everyone involved in the development of the Hackintosh scene whose guides I read and whose kexts, drivers, and other files I downloaded. You can read about this in detail and a bit chaotically in the [draft notes](./draft_notes.txt) file
