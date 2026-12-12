# What I Did

Language: [Русский](./what_I_did_RU.md) | English

- [What I Did](#what-i-did)
  - [Before Starting](#before-starting)
  - [The Beginning](#the-beginning)
  - [Nuances, Anomalies, and Difficulties](#nuances-anomalies-and-difficulties)
    - [Problem - IntelPowerGadget app crashes on launch](#problem---intelpowergadget-app-crashes-on-launch)
    - [Problem - CPU frequency does not reach maximum according to IntelPowerGadget readings](#problem---cpu-frequency-does-not-reach-maximum-according-to-intelpowergadget-readings)
      - [Use a pre-made CPUFriendDataProvider.kext by @Vandroiy](#use-a-pre-made-cpufrienddataproviderkext-by-vandroiy)
      - [Generate CPUFriendDataProvider.kext using ResourceConverter.sh](#generate-cpufrienddataproviderkext-using-resourceconvertersh)
    - [Problem - ports are detected incorrectly during the USB Mapping procedure](#problem---ports-are-detected-incorrectly-during-the-usb-mapping-procedure)
    - [Problem - enabling AppleVTD (is it even necessary?)](#problem---enabling-applevtd-is-it-even-necessary)
    - [Problem - several different ways to configure the Intel i225-V network card (without specifying working conditions)](#problem---several-different-ways-to-configure-the-intel-i225-v-network-card-without-specifying-working-conditions)
      - [Using the AppleIGC.kext kext](#using-the-appleigckext-kext)
      - [Using the AppleIntelI210Ethernet.kext kext and SSDT-I225V.aml](#using-the-appleinteli210ethernetkext-kext-and-ssdt-i225vaml)
    - [Problem - when attempting to update macOS, the update does not install after downloading](#problem---when-attempting-to-update-macos-the-update-does-not-install-after-downloading)
    - [Problem - regular WhateverGreen cannot be used with iBridged](#problem---regular-whatevergreen-cannot-be-used-with-ibridged)
    - [Problem - the computer wakes up by itself for ~1 minute every ~1-2 hours and goes back to sleep](#problem---the-computer-wakes-up-by-itself-for-1-minute-every-1-2-hours-and-goes-back-to-sleep)
    - [Problem - macOS periodically/randomly boots or wakes up to a black screen](#problem---macos-periodicallyrandomly-boots-or-wakes-up-to-a-black-screen)
      - [Specify in DeviceProperties and assign the Henbury framebuffer to each port](#specify-in-deviceproperties-and-assign-the-henbury-framebuffer-to-each-port)
      - [Create SSDT-BRG0 by adjusting the paths in it for your graphics card](#create-ssdt-brg0-by-adjusting-the-paths-in-it-for-your-graphics-card)
      - [Create SSDT-VEGA by adjusting the paths in it for your graphics card](#create-ssdt-vega-by-adjusting-the-paths-in-it-for-your-graphics-card)
    - [Problem - instead of the processor name in "About This Mac", it says Unknown](#problem---instead-of-the-processor-name-in-about-this-mac-it-says-unknown)
    - [Problem - in Windows, system/motherboard information lists "Acidanthera"](#problem---in-windows-systemmotherboard-information-lists-acidanthera)
    - [Problem - sometimes NVRAM needs to be reset for config changes to take effect](#problem---sometimes-nvram-needs-to-be-reset-for-config-changes-to-take-effect)
    - [Problem - "Reset NVRAM" does not work in OpenCore\_NO\_ACPI\_Build](#problem---reset-nvram-does-not-work-in-opencore_no_acpi_build)
  - [How I learned about new kexts and drivers](#how-i-learned-about-new-kexts-and-drivers)
  - [How I tested the system](#how-i-tested-the-system)


I have laid out most or all of my thoughts in my [drafts](./draft_notes.txt), which I filled out in free form as I configured and researched Hackintosh on my PC.

Below, I will try to tell the story of how I arrived at all of this in a more formal way.

## Before Starting

I don't have zero knowledge about Hackintosh, but my knowledge is far from complete. I am not a specialist, just an enthusiast in the Hackintosh space. Previously, I configured my computer on the [x79 platform](https://github.com/Drovosek01/hackintosh-x79-ivy-bridge-opencore), and later a new computer on the [x99 platform](https://github.com/Drovosek01/hackintosh-x99). For those platforms, there is the [Sandy and Ivy Bridge-E guide on Dortania](https://dortania.github.io/OpenCore-Install-Guide/config-HEDT/ivy-bridge-e.html), so back then there wasn't much confusion with setting up a Hackintosh, and you could follow the instructions on Dortania almost blindly without straying off course.

## The Beginning

Then I switched from the x99 platform to Intel Z690 with an Intel Core i7-14700 processor, which has a new core topology (compared to the Intel Xeon for x99). Alder Lake processors came out several years ago, yet on Dortania the latest guides are still only for [Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html) processors, and it is strange that there are no guides there for setting up Hackintosh on more modern systems.

Obviously, for a processor with a different core topology and architecture, the guide for [Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html) processors wouldn't work, so I started looking for step-by-step guides for setting up Hackintosh on Intel Alder Lake and newer, and eventually settled on the [guide by chriswayg](https://chriswayg.gitbook.io/opencore-visual-beginners-guide/advanced-topics/using-alder-lake). In his instructions, he wrote that you first need to set up the EFI folder and config following the instructions on [Dortania for Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html), and then make a number of changes to the config and add some kexts.

On my first and second attempts, I couldn't even reach the macOS installer window, at the very least because I was inattentive and didn't enable quirks that needed to be enabled (and conversely didn't disable what needed to be disabled). And also because I was installing macOS 15 Sequoia, whereas the guide on [Dortania for Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html), as I understand it, is intended for installing macOS 11 Big Sur.

Also, many kexts did not support working on macOS 15 Sequoia when I started setting up Hackintosh on this PC at the end of 2025. For example, the [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) project in its repository has v2.3.0 as its latest version, and these kexts are compiled/adapted at most for macOS 14.4 Sonoma and will not work on newer versions of macOS.

Also, different sources could have different up-to-date versions of the exact same kexts. For example, in the [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) repository, the latest version is v2.4.0, whereas on the builds page at https://dortania.github.io/builds/?product=IntelBluetoothFirmware&viewall=true, the latest version is v2.5.0, which, judging by the commits, added support for macOS 26 Tahoe. What is this and why? Did the developer of [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) just get lazy about compiling their new version and uploading it to the releases section of their repository? Why isn't v2.5.0 in the original source?

## Nuances, Anomalies, and Difficulties

As in many other areas, there are a lot of nuances in Hackintosh configuration. I would even say there is a ton of nuances here if you want to make your hardware work with maximum compatibility and performance in macOS, and consequently, you will need to check different ways of configuring the same components, test all of it, and draw your own conclusions. At the very least, all of this is very time-consuming, and at worst, it also eats away at your nerves because sometimes the system does not work the way it should.

Here are the nuances and anomalies I personally encountered:

### Problem - IntelPowerGadget app crashes on launch

When I had just set up macOS 15.7.3 to boot on my PC, I started testing how macOS worked and, of course, began by installing IntelPowerGadget to monitor processor performance metrics, but Intel Power Gadget crashed immediately upon launch.

I tried to find the cause, starting by searching for and using the freshest version of the program (it turned out that Intel no longer provides this program on its official website, and I initially managed to find the latest version of IntelPowerGadget v3.7.0 in a third-party repository [nocontent06/Intel-Power-Gadget](https://github.com/nocontent06/Intel-Power-Gadget/releases/download/3.7.0/IntelPowerGadget3.7.0.dmg)).

I also thought the problem was an improper configuration of the Intel i7-14700 processor for macOS. I tried fine-tuning it using the CpuTopologySync, CPUFriend, and CPUFriendDataProvider kexts — but that didn't affect the situation at all.

Then I deleted EnergyDriver.kext (which is installed by the Intel Power Gadget installer) from /Library/Extensions, ran the command `sudo kextcache -i /`, and restarted the computer — Intel Power Gadget launched, but all metrics were at zero and didn't "fluctuate" at all. And even on [applelife](https://applelife.ru/goto/post?id=1072186#post-1072186), nobody could help me.

Then I began going through other people's EFI folders step by step, and when my macOS booted with a certain EFI folder and IntelPowerGadget worked in it, I started stripping my EFI folder and config down to a "minimal working state" (that is, removing kexts and various parameters without which macOS can still run), and discovered a strange cause.

I found out that Intel Power Gadget was crashing due to the presence of the following in `DeviceProperties`:
```
<key>PciRoot(0x0)/Pci(0x14,0x3)</key>
   <dict>
    <key>IOName</key>
    <string>pci14e4,43a0</string>
   </dict>
```

This was needed to spoof my Intel AX211 wireless network module as a BCM4360 so that OCLP would think I had an old Mac and offer to integrate root patches.
For example, as in this guide - https://github.com/sap24601/Native-Wifi-for-Hackintoshes-with-Intel-Wireless-cards-on-macOS-sequoia

If you comment out or remove this entry from DeviceProperties, Intel Power Gadget launches without any issues.

Currently, there are several kexts for the Intel AX211 network module that allow both Wi-Fi and Bluetooth to work on macOS 15 as well as macOS 26, so there is no need to add anything to DeviceProperties for this module.

---

You can download the latest IntelPowerGadget v3.7.0 here:
- https://www.intel.com/content/dam/develop/external/us/en/documents/downloads/intel-power-gadget.dmg
- https://www.intel.com/content/dam/develop/external/us/en/documents/Intel-Power-Gadget-v3.7.0.dmg
- https://github.com/nocontent06/Intel-Power-Gadget/releases/download/3.7.0/IntelPowerGadget3.7.0.dmg

On the official website https://www.intel.com/content/www/us/en/developer/archive/tools/power-gadget.html, was it pulled due to some security threats/vulnerabilities? https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-01037.html

### Problem - CPU frequency does not reach maximum according to IntelPowerGadget readings

I noticed an unpleasant quirk:
- when I use the MacPro7,1 SMBIOS, the CPU frequency does not go above 4.2 GHz, and GeekBench scores are literally 2 times lower (in both Single Core and Multi Core) than in Windows 11
- when I use the iMacPro1,1 SMBIOS, frequencies seem to be completely fine, and GeekBench scores are roughly the same as in Windows

It might seem like you should just set the iMacPro1,1 SMBIOS and move on, but I want to use the Hackintosh with the MacPro7,1 (2019) SMBIOS rather than iMacPro1,1 (2017) because I have a strong feeling that macOS might "understand" that a newer computer with a newer processor has more capabilities (both in terms of power management and the functionality/instructions of the processor itself). I have long remembered one point from a very old comparison of different Mac computers and a Hackintosh, including one by the blogger "Ai, Kak Prosto" (the video is called "Murder: Hackintosh vs. top-end Mac Pro and MacBook Pro! The result will surprise you!" — I couldn't find this video on YouTube right now, but judging by the post - https://vk.com/wall-50883936_69545 the video is from 2017)
https://dzen.ru/video/watch/60c52bb8e6b3e769d4d33712
... there is one interesting moment there — when rendering in Final Cut on Mac Pro computers, Final Cut offers additional acceleration/optimization options for Xeon-based machines.

Maybe here too, at some point under the hood of macOS, the OS itself has some optimizations for MacPro7,1 compared to iMacPro1,1. Though that's just my hypothesis. Besides, macOS 26 does not support running on iMacPro1,1, and macOS 26 will not boot with this SMBIOS (I tested it).

In a Hackintosh with the MacPro7,1 SMBIOS, macOS sets the maximum CPU frequency to 4.2 GHz, even though the i7-14700 specs state 5.4 GHz (with Turbo Boost)
https://www.techpowerup.com/cpu-specs/core-i7-14700.c3442
How do you change the CPU frequency ceiling in macOS without changing the SMBIOS?
https://applelife.ru/threads/voprosy.2979513/page-5#post-1072404

To solve this problem, you need to use CPUFriend.kext and generate a CPUFriendDataProvider.kext for it, and there are 2 ways to get CPUFriendDataProvider.kext:

#### Use a pre-made CPUFriendDataProvider.kext by @Vandroiy

https://applelife.ru/threads/frequencyvectors-cpufriend.1869656/page-15#post-937613
> CPUFriend + patched DataProvider. You can take this one. It was made for 11th Gen, but will work great for 10th Gen too. It was built based on vectors from iMac20,1. It has HWP enabled and QOS limits removed. Details here - https://applelife.ru/threads/ustanovka-macos-big-sur-11-na-intel-pc.2945052/page-547#post-934923
> And SSDT-PLUG must definitely be enabled.

Direct download link: https://i.applelife.ru/2021/04/487863_CPUFriendDataProvider.kext.zip

#### Generate CPUFriendDataProvider.kext using ResourceConverter.sh

https://applelife.ru/threads/voprosy.2979513/page-5#post-1072440

The CPUFriend project has a utility called ResourceConverter.sh - https://github.com/acidanthera/CPUFriend/blob/master/Tools/ResourceConverter.sh

And documentation for it in the general CPUFriend instructions - https://github.com/acidanthera/CPUFriend/blob/master/Instructions.md

We find the FrequencyVectors from iMacPro1,1 in the original X86PlatformPlugin using the board-id of the desired model `.../X86PlatformPlugin.kext/Contents/Resources/Mac-7BA5B2D9E42DDD94.plist` and feed this plist file to the ResourceConverter script:
```sh
./ResourceConverter.sh --kext /path/to/Mac-7BA5B2D9E42DDD94.plist
```
and we get a codeless kext CPUFriendDataProvider.kext which will mostly consist of the plist file we specified - https://i.applelife.ru/2025/12/510079_CPUFriendDataProvider_from_board-id_iMacPro11.zip

---

I tried generating CPUFriendDataProvider.kext using the utility https://github.com/corpnewt/CPUFriendFriend by specifying the MacPro7,1 SMBIOS, but that didn't solve the problem. Perhaps if you specify the iMacPro1,1 SMBIOS, it would act like option 2 and solve the problem, though I haven't tested it.

### Problem - ports are detected incorrectly during the USB Mapping procedure

At first, I tried to create a USB map from Windows using the original USBToolBox utility https://github.com/USBToolBox/tool and also tried a slightly newer version https://github.com/laobamac/USBToolBox

However, a problem popped up there — 2 USB ports on the PC case showed up as 1 USB 2.0 port in the utility's layout. One of these ports was USB 2.0 with a Cougar Vantar keyboard, and the other port had a test USB 3.0 flash drive that I was using to check ports and build the USB map.

I don't know what caused this behavior of the USBToolBox utility on this PC, but when I made a USB map on the x99 platform, there were no issues with USBToolBox at all.

Therefore, it is better to first boot macOS with the USBInjectAll.kext kext
- https://github.com/kaoskinkae/USBInjectAll
- https://github.com/kaoskinkae/USBInjectAll/releases/download/v1.0.0/USBInjectAll2.kext.zip

and perform port mapping using the USBMap utility
- https://github.com/corpnewt/USBMap
- https://dortania.github.io/OpenCore-Post-Install/usb/intel-mapping/intel.html

or
- https://github.com/benbaker76/Hackintool

or build the USB map manually
- https://dortania.github.io/OpenCore-Post-Install/usb/manual/manual.html
- https://aplus.rs/2020/usb-mapping-how/

Also:
- XHCI to XHC, EHCI to EHC, and other rename patches are not needed when using a USB map kext
- SSDT-RHUB.aml is mandatory; without it, there will be instant wake when going to sleep https://dortania.github.io/Getting-Started-With-ACPI/Universal/rhub.html
- internal ports on the motherboard must be set to the Internal type, otherwise macOS will wake up from them at random moments

Also, while mapping with https://github.com/corpnewt/USBMap, I discovered that in 2 USB 3.0 ports (the blue ones on the back of the motherboard), when plugging in a USB 3.0 flash drive, USBMap showed that the flash drive was plugged into USB 2.0 ports at a speed of 480 Mbit/s. Probably something is wrong with the motherboard or the system; I don't know why that happened. With the other ports, everything was detected normally.

Also, for proper USB power management, SSDT-USBX.aml is required, which the USBMap utility generates when creating the config, or you can get it from Dortania - https://dortania.github.io/OpenCore-Post-Install/usb/misc/power.html

### Problem - enabling AppleVTD (is it even necessary?)

I noticed that many guides frequently mention that starting with macOS Monterey (likely specifically v12.3), Apple once again reworked some system internals, and now you need to pay attention to what works with `AppleVTD` and `DriverKit`.

Ever since setting up a Hackintosh on x99, I didn't understand why many instructions said you need to disable Intel VT-d in BIOS/UEFI. Isn't Intel VT-d a technology directly or indirectly related to virtualization and system access to PC components, and with Intel VT-d disabled, as I understand it, virtual machines (like VMWare or VirtualBox) won't have access to the graphics card?

I am not alone in this opinion, and some people write that Apple started emphasizing the use of AppleVTD as early as macOS 11 Big Sur - https://github.com/dortania/bugtracker/issues/347

In general, you need to:
- enable VT-d in BIOS/UEFI
- in the Kernel > Quirks section
    - set DisableIoMapper to false
    - set DisableIoMapperMapping to true under the conditions:
      - macOS 13.3+
      - 16GB+ RAM
      - iGPU - disabled
      - DMAR contains Reserved Memory Regions

I think it's better to do it "by the book" and fix DMAR, as well as add SSDT-DMAC:
- https://dortania.github.io/Getting-Started-With-ACPI/Universal/dmar.html
- https://github.com/Stick-Study/Universal-EFI-for-Intel-Hybrid-Architecture/wiki/AppleVTD_English#fixing-the-dmar-table
- https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/00_ACPI/ACPI_Dropping_Tables#example-1-dropping-the-dmar-table
- https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/01_Adding_missing_Devices_and_enabling_Features/DMA_Controller_(SSDT-DMAC)
- https://elitemacx86.com/threads/how-to-fix-dmar-table-on-macos-memory-mapping.964/
- https://rutube.ru/video/911d7ad2ac4cd7050033e27e4384f173/
- https://olarila.com/topic/39728-how-to-extract-and-edit-dmar-table-on-hackintosh/

It also states there that if you are using a 12th Gen Intel processor or newer without integrated graphics and a 600-series motherboard, AppleVTD should work. Otherwise, it needs to be "fixed." And as I understood it, the indicator that it works is the presence of an AppleVTD entry in IORegistryExplorer. If it's not there, you need to add SSDT-DMAC (if there is no DMAC entry in DSDT or IORegistryExplorer).

And seemingly, for the Intel i225-V network card to work, a working AppleVTD feature is mandatory (though I didn't test running macOS without AppleVTD for the reasons described above).

### Problem - several different ways to configure the Intel i225-V network card (without specifying working conditions)

Following the guide from [Dortania for Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html#add-2), I failed to get wired Ethernet working with the built-in Intel i225-V. Probably these instructions are only relevant for macOS Big Sur or older, because on my macOS Sequoia 15.7.3 it didn't work and the Ethernet controller wasn't visible to the system.

Eventually, I found 2 working ways to get the Intel i225-V network card working - https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore

#### Using the AppleIGC.kext kext

Together with this kext, it is stated that all other patches/boot-args/kexts for enabling Intel I225-V must be removed

More details:
- https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/I225-V_FIX.md#option-1-add-appleigckext
- https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/Docs/Networking/Enabling_AppleIGC.md

The AppleIGC kext exists in several implementations:
- https://github.com/dr0pmead/AppleIGC
  - there are hidden beta versions in the releases section there
- https://github.com/SongXiaoXi/AppleIGC
  - perhaps the version from this comment is better https://github.com/SongXiaoXi/AppleIGC/pull/42#issuecomment-6977722099
  - with AppleIGC v1.9 by @SongXiaoXi, Ethernet does not work in macOS 26 when AppleVTD is enabled, so it is better to use the AppleIGC v1.8.2 implementation by @dr0pmead

#### Using the AppleIntelI210Ethernet.kext kext and SSDT-I225V.aml

More details:
- https://github.com/corpnewt/ProperTree/issues/152#issuecomment-1336002994
- https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/I225-V_FIX.md#option-2-using-a-ssdt-with-corrected-header-description-obsolete
- https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/01_Adding_missing_Devices_and_enabling_Features/Intel_I225-V_Fix_(SSDT-I225V)/README.md#method-2-adding-ssdt-i225-v-obsolete
  - https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/01_Adding_missing_Devices_and_enabling_Features/Intel_I225-V_Fix_(SSDT-I225V)/AII210E.zip
  - https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/Additional_Files/I225-V/SSDT-I225V.aml.zip?raw=true
  - https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/Hardware_Support/I225-V/SSDT-I225V.aml.zip
  - https://github.com/corpnewt/ProperTree/files/10145329/AppleIntelI210Ethernet.kext.zip
  - https://github.com/corpnewt/ProperTree/files/10145334/SSDT-I225V.aml.zip

Even though Dortania states that you need to add the path `PciRoot(0x0)/Pci(0x1C,0x1)/Pci(0x0,0x0)` in DeviceProperties, Hackintool showed that the path to my Intel i225-v device is different — `PciRoot(0x0)/Pci(0x1C,0x3)/Pci(0x0,0x0)` and to add `device-id	Data	F2150000`.

Also, enabling VT-d and fixing SSDT-DMAR is frequently mentioned there, though VT-d was already enabled in my BIOS, and I didn't touch the DMAR tables — everything works even without fixing them. Although I decided to fix them too, just in case.

Other methods for enabling the Intel i225-v network card are also listed there, such as flashing the network card itself - https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/I225_stock_vs_cstmfw.md or for older macOS versions — FakePCIID and others.

### Problem - when attempting to update macOS, the update does not install after downloading

As written in some guides, on macOS 14.4+ before installing or updating macOS, you need to set the `SecureBootModel` quirk to `Disabled,` or use iBridged.kext, or use RestrictEvents.kext + revpatch=sbvmm

More details:
- https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/S_System_Updates/OTA_Updates.md
- https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/W_Workarounds/macOS14.4.md
- https://github.com/dortania/OpenCore-Install-Guide/pull/473
- https://dortania.github.io/OpenCore-Install-Guide/config.plist/security.html
- https://github.com/perez987/Apple-Secure-Boot-and-Vault-with-OpenCore

I left the `SecureBootModel` quirk set to `Default` and use iBridged.kext

### Problem - regular WhateverGreen cannot be used with iBridged

Together with the iBridged.kext kext - https://github.com/Carnations-Botanica/iBridged, the WhateverGreen kext from acidanthera will conflict — the computer will boot to a black screen or something similar (personally verified on kext version v1.0.1).

To solve the problem, you need to use WhateverGreen.kext from the same developer - https://github.com/Carnations-Botanica/WhateverGreen, but they didn't leave precompiled versions, so I compiled it myself and put it here:
- https://github.com/Carnations-Botanica/iBridged/issues/5
- https://applelife.ru/threads/novye-keksty.2979645/#post-1077891
- https://github.com/user-attachments/files/35512978/WhateverGreen-1.7.1-DEBUG.by.Carnations-Botanica.zip
- https://github.com/user-attachments/files/35512979/WhateverGreen-1.7.1-RELEASE.by.Carnations-Botanica.zip

or use the NootRX.kext kext (though macOS does not boot for me with it):
- https://chefkiss.dev/applehax/nootrx/
- https://github.com/ChefKissInc/NootRX
- https://git.chefkiss.dev/api/packages/AppleHax/generic/NootRX/nightly/Artifacts.zip

Or don't use either WhateverGreen.kext or NootRX.kext at all, if the graphics card and all its features work without additional kexts.

### Problem - the computer wakes up by itself for ~1 minute every ~1-2 hours and goes back to sleep

In the log from `log show | grep "Wake reason"`, wakes were listed with the reason `Wake reason: RTC XDCI USBW (User)`. I started googling both "wake rtc" and "wake xdci", as well as searching for them on the applelife forum, and found a mention of my problem - https://applelife.ru/goto/post?id=999735#post-999735
> Enable the RTC wake patch

and a post by @vit9696 - https://applelife.ru/goto/post?id=845803#post-845803
> Regarding waking from SU Wake RTC on 10.15 at night every 5-15 minutes, on both Hacks and real Macs. I spent quite a long time messing with this, and so far haven't found anything better than simply disabling the ability to wake from RTC for the entire operating system.
> The patch is present in the sample OpenCore configuration - https://github.com/acidanthera/OpenCorePkg/blob/5b673aa/Docs/Sample.plist#L405-L432
> Of course, a proper solution to this problem needs to be found and reported to Apple, so if anyone has a real Mac, you can collect logs and file a radar. But for now, it is what it is. @Andrey1970, please add this to the OP.
> 
> Historical reference:
> - https://applelife.ru/posts/842483
> - https://applelife.ru/posts/842528
> - https://applelife.ru/posts/842541
> - https://applelife.ru/posts/842886
> 
> For Clover, it's like this - https://applelife.ru/posts/879611

By enabling the "Disable RTC wake scheduling" patch in the config, the sleep/wake issue seems to be completely resolved.

### Problem - macOS periodically/randomly boots or wakes up to a black screen

During the initial Hackintosh setup, I noticed that macOS periodically boots to a black screen. Sometimes a reboot or a few reboots help, and sometimes that doesn't help and the system continues booting to a black screen.

On the applelife forum, I found a similar case where a person wrote that they solved the problem by using SSDT-BRG0 - https://applelife.ru/threads/ustanovka-macos-sequoia-15-na-intel-pc.2979264/page-149#post-1062331 and adding `adgpmode=pikera` in DeviceProperties specifying the graphics card - https://www.youtube.com/watch?v=auqu3vL2LAE

And here https://applelife.ru/threads/ustanovka-macos-sequoia-15-na-intel-pc.2979264/page-163#post-1066141 the same person writes that the black screen problem appeared when upgrading from OpenCore 1.0.4 to 1.0.5 and is caused by the presence of IntelBTPatcher.kext
and is solved only by rolling back the OpenCore version.

There are at least 3 working ways to solve the problem:
https://github.com/perez987/macOS-12-13-on-Z390-with-OpenCore

#### Specify in DeviceProperties and assign the Henbury framebuffer to each port

More details - https://github.com/perez987/macOS-12-13-on-Z390-with-OpenCore#amd-rx-6600-on-ventura-with-macpro-or-imacpro-smbios

This is a bad method because GeekBench performance scores drop with it, judging by the information in the description of this method.

#### Create SSDT-BRG0 by adjusting the paths in it for your graphics card

More details:
- https://github.com/TylerLyczak/Unsupported-6900XT-Hackintosh-Fix
- https://github.com/acidanthera/OpenCorePkg/blob/master/Docs/AcpiSamples/Source/SSDT-BRG0.dsl
- https://www.tonymacx86.com/threads/guide-macos-13-ventura-on-z390-aorus-elite-with-rx-6600-and-opencore-0-8-6.322865/post-2345103

After using SSDT-BRG0, the path to the graphics card (to GFX0) should change from something like
`/PCI0@0/PEG1@1/PEGP@0/pci-bridge/GFX0@0` to `/PCI0@0/PEG1@1/PEGP@0/BRG0@0/GFX0@0`

#### Create SSDT-VEGA by adjusting the paths in it for your graphics card

More details:
- https://github.com/perez987/macOS-12-13-on-Z390-with-OpenCore
- https://www.tonymacx86.com/threads/guide-macos-13-ventura-on-z390-aorus-elite-with-rx-6600-and-opencore-0-8-6.322865/post-2346227

This is the exact method I settled on.

### Problem - instead of the processor name in "About This Mac", it says Unknown

To fix the word Unknown in place of the processor name in the About This Mac window, you need to use RestrictEvents.kext and add the following lines to `NVRAM - Add - 4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102`:

```
<key>revcpu</key>
<integer>1</integer>
<key>revcpuname</key>
<string>Intel Core i7-14700</string>
<key>revpatch</key>
<string>cpuname,diskread,sbvmm,pci</string>
```

and in `NVRAM - Delete - 4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102`:

```
<string>revcpu</string>
<string>revcpuname</string>
<string>revpatch</string>
```

And in the `PlatformInfo - Generic` section, set ProcessorType to 3841. It corresponds to hex - 0F01 from https://github.com/acidanthera/OpenCorePkg/blob/master/Include/Apple/IndustryStandard/AppleSmBios.h 
More details on this:
- https://elitemacx86.com/threads/how-to-fix-unknown-cpu-in-about-this-mac-clover-opencore.1028/
- https://github.com/corpnewt/CPU-Name
- https://olarila.com/topic/40943-how-to-fix-unknown-cpu-with-clover-on-hackintosh/
- https://www.youtube.com/watch?v=WyD2R7dltLo

### Problem - in Windows, system/motherboard information lists "Acidanthera"

As I understand it, the OpenCore bootloader initially "wants" to present your computer as an Apple computer to all operating systems, and therefore, initially when booting Windows from OpenCore, OpenCore provides the system with information as if it were booted under BootCamp.

I don't need to run Windows through a BootCamp "layer." It seems to me that when running through such a BootCamp "layer," Windows might not have access to all the computer's hardware components.

As stated in the OpenCore documentation - https://dortania.github.io/docs/latest/Configuration.html

If Windows is installed as a second OS and you don't want it to be treated as BootCamp, then:
```
UpdateSMBIOSMode = Custom
CustomSMBIOSGuid = true
```

As my initial experience installing Hackintosh on LGA1700 showed, this must be done after macOS has been installed. If you set these parameters initially and start installing/reinstalling macOS, and after the first reboot OpenCore launches with the new "macOS Installer" entry in the menu, this entry will not finish completely and at some point during installation the computer will simply reboot.
Therefore, initially during macOS installation, set the standard values:
```
UpdateSMBIOSMode = Create
CustomSMBIOSGuid = false
```

OpenCore also makes other changes to booting Windows (and probably Linux); more details on this:
- https://chriswayg.gitbook.io/opencore-visual-beginners-guide/advanced-topics/dual-boot-options

### Problem - sometimes NVRAM needs to be reset for config changes to take effect

There are situations when, after making changes to the config, the new data is not applied. This happened to me at least when I was configuring the [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) kexts. The instructions there state that a specific kext loading order must be followed - https://github.com/retropineaple/ForbiddenItlwm/blob/main/docs/INSTALL.md#opencore-setup

I didn't notice right away that the loading order of these kexts mattered and initially loaded them in the wrong order. Later, when I noticed this nuance, changed the order in the config, and booted macOS — nothing changed, and my Bluetooth still didn't start working.

It seems the kext loading order was cached in NVRAM, because running the "Reset NVRAM" option in the OpenCore menu solved this problem, and after booting macOS following that, Bluetooth started working.

I don't recall any instructions mentioning the importance, necessity, and conditions under which NVRAM reset must be used, so potentially you need to reset NVRAM after every config change, and when using the debug version of OpenCore, this (loading the OpenCore menu) will happen slowly.

---

Also, after resetting NVRAM, macOS often wouldn't boot on the first try. It used to happen that I would edit the config from Windows, then reboot the computer, reset NVRAM from the OpenCore menu (which caused the computer to reboot again), and after that try to boot macOS — yet when trying to boot macOS, without even reaching the password prompt, the computer would reboot on its own. However, on the next attempt to boot macOS, it booted without any issues.

This very often misled me, because before I realized this quirk, I thought macOS wasn't booting due to incorrect (unsupported) changes I had made to the config.

### Problem - "Reset NVRAM" does not work in OpenCore_NO_ACPI_Build

If you want the OpenCore bootloader to make no changes at all when booting Windows or Linux, you need to use a modified version of the OpenCore bootloader - https://github.com/wjz304/OpenCore_NO_ACPI_Build

Or use the Clover bootloader :)

However, when I started using OpenCore_NO_ACPI_Build, I noticed that when running "Reset NVRAM" from the bootloader menu, the bootloader or system freezes completely, and you have to force-restart the computer using the physical buttons on the case.

## How I learned about new kexts and drivers

As you may have noticed from other files with information about this Hackintosh, I used many kexts that aren't mentioned on Dortania at all.

I found out about them by chance in various ways:
1. In the "Issues" and "Pull requests" sections of existing projects
   - for example, in the [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) repository, project support stopped at macOS Sonoma, the kext hasn't been updated since June 2024, and it doesn't work on modern systems. However, if you look into the "Issues" and "Pull requests" sections, you will see lively discussions trying to get Intel Wi-Fi working on newer macOS versions.
     - there, in "Issues" and "Pull requests", I learned about alternative kexts for Intel Wi-Fi:
       - https://github.com/retropineaple/ForbiddenItlwm
       - https://github.com/laobamac/itlwm
       - https://github.com/kgp-macPro/AirportItlwm-Tahoe
       - https://github.com/Ersiter/Eric-AirportItlwm
2. Videos on YouTube channels, in particular thanks to him - https://www.youtube.com/@litemint09/videos

I tried to gather information about all these new kexts in one place on the applelife forum - https://applelife.ru/threads/novye-keksty.2979645/

It was quite a lengthy process, and now with the development of neural networks, some new kext to solve one issue or another comes out almost every couple of days.

## How I tested the system

There is no universally accepted "roadmap" for testing a Hackintosh macOS setup, and just because macOS boots on a PC and apps launch doesn't mean everything works as it should.

If stable system operation across a wide variety of tasks matters to you, you need to test it in a wide variety of benchmarks, and I couldn't find a list of all possible macOS benchmarks.

So I scoured the entire internet and compiled my own huge list of benchmarks on the applelife forum - https://applelife.ru/threads/benchmarki-dlja-macos-benchmarks.2971453/

Besides testing macOS in benchmarks, you also need to test it in other diverse scenarios, such as:
- sleep behavior over 3-4 hours
  - whether the computer wakes up on its own during this period
  - whether the computer can be woken up by clicking a mouse button or pressing a key on the keyboard, or if it only wakes up after pressing the power button on the case
- whether all hardware works properly after waking the computer
  - I have read about cases where Hackintosh macOS users had Bluetooth or some PC hardware stop working after waking the system, requiring a computer reboot
- whether Thunderbolt works (if your motherboard has it) and whether it operates at full speed
  - you will likely need some device for testing this
- whether the 10-gigabit network card works (if your motherboard has it) and whether it operates at full speed
  - you will likely need some device for testing this
- whether audio works through HDMI or DisplayPort on your graphics card
  - you will likely need to connect a TV or a monitor with speakers to macOS

and so on...
