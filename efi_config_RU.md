# Настройки конфига

Язык: Русский | [English](./efi_config_EN.md)

- [Настройки конфига](#настройки-конфига)
  - [Внесенные изменения](#внесенные-изменения)


## Внесенные изменения

Вот отличия моего config.plist от стандартного Sample.plist, который поставляется в архивах новых версий OpenCore:

```
ACPI
    Add
        SSDT-AWAC.aml
        SSDT-DMAC.aml
        SSDT-DMAR.aml
        SSDT-EC-USBX-DESKTOP.aml
        SSDT-HPET.aml
        SSDT-PLUG-ALT.aml
        SSDT-USB-Reset.aml
        SSDT-SBUS-MCHC.aml
        SSDT-USBW.aml
        SSDT-VEGA.aml
    Delete
        Drop DMAR Table
    Patch
        Change MC__ to MCHC
        Change MC__ to MCHC (with OemTableId)
        Change ADBG to XDBG
        HPET _STA to XSTA Rename
        HPET _CRS to XCRS Rename
        IPIC IRQ 2 Patch
        RTC IRQ 8 Patch
        TIMR IRQ 0 Patch
Booter
    Quirks
        DevirtualiseMmio - true
        EnableWriteUnprotector - false
        ProtectUefiServices - true
        RebuildAppleMemoryMap - true
        ResizeAppleGpuBars - 0
        SyncRuntimePermissions - true
DeviceProperties
    Add
        # it 3 SSD NVMe and I just enable aspm for it
        PciRoot(0x0)/Pci(0x1A,0x0)/Pci(0x0,0x0)
        PciRoot(0x0)/Pci(0x1B,0x4)/Pci(0x0,0x0)
        PciRoot(0x0)/Pci(0x6,0x0)/Pci(0x0,0x0)
Kernel
    Add
        Lilu.kext
        VirtualSMC.kext
        SMCSuperIO.kext
        SMCProcessor.kext
        AppleIGC.kext
        RestrictEvents.kext
        NVMeFix.kext
        FeatureUnlock.kext
        CpuTscSync.kext
        XHCI-unsupported.kext
        USBPorts.kext
        SMCRadeonSensors.kext
        CPUFriend.kext
        CPUFriendDataProvider.kext
        iBridged.kext
        CpuTopologyRebuild.kext
        WhateverGreen.kext
        IntelBluetoothFirmware.kext
        BlueToolFixup.kext
        BTLEAdvFixup_macos15.kext
        ForbiddenItlwm_macos15.kext
        BTLEAdvFixup_macos26.kext
        ForbiddenItlwm_macos26.kext
    Emulate
        Cpuid1Data - 55060A00000000000000000000000000
        Cpuid1Mask - FFFFFFFF000000000000000000000000
        MinKernel - 19.0.0
    Patch
        Disable RTC wake scheduling - enable
    Quirks
        CustomSMBIOSGuid - true
        DisableIoMapperMapping - true
        PanicNoKextDump - true
        PowerTimeoutKernelPanic - true
        ProvideCurrentCpuInfo - true
Misc
    Boot
        PickerMode - External
        PickerVariant - Acidanthera\GoldenGate
    Debug
        AppleDebug - true
        ApplePanic - true
        DisableWatchDog - true
        Target - 67
    Security
        AllowSetDefault - true
        ScanPolicy - 0
        Vault - Optional
NVRAM
    Add
        4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102
            revcpu - 1
            revcpuname - Intel(R) Core(TM) i7-14700
            revpatch - sbvmm,cpuname
        7C436110-AB2A-4BBB-A880-FE41995C9F82
            bluetoothExternalDongleFailed - 00
            bluetoothInternalControllerInfo - 0000000000000000000000000000
            boot-args - -v debug=0x100 keepsyms=1 agdpmod=pikera -wegnoigpu ctrsmt=full -btleadv
    Delete
        4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102
            revcpu
            revcpuname
            revpatch
        7C436110-AB2A-4BBB-A880-FE41995C9F82
            bluetoothExternalDongleFailed
            bluetoothInternalControllerInfo
PlatformInfo
    Generic
        SystemProductName - MacPro7,1
    UpdateSMBIOSMode - Custom
UEFI
    MinDate - 20200306
    MinVersion - 1412101001000000
    Drivers
        OpenRuntime.efi
        ResetNvramEntry.efi
        HfsPlus.efi
        OpenCanopy.efi
    Quirks
        ResizeGpuBars - 0
```
Более подробные данные смотрите в самих конфигах в разделе релизов.

Если с этим конфигом у вас все работает как надо, то следует убрать из него получение дебаг информации, как описано на [dortania Post Install](https://dortania.github.io/OpenCore-Post-Install/cosmetic/verbose.html).

А именно, вот что изменить по сравнению с изменениями выше:
```
Misc
    Boot
        PickerAttributes - 17
    Debug
        AppleDebug - false
        Target - 1
NVRAM
    Add
        7C436110-AB2A-4BBB-A880-FE41995C9F82
            boot-args
                remove "-v" from boot-args line
```

Также стоит подписать .efi-файлы, например утилитой EFI Signer из под macOS - https://github.com/razvanccr/efisigner, а потом добавить сертификат в хранилище сертификатов в BIOS/UEFI и включить Secure Boot.

Дополнительную информацию, такую как:
- настройки BIOS/UEFI
- какие конкретно кексты использовались (от каких авторов)
- как я дошел до всего этого "дошел"

смотрите в README и в фале ["Что я делал"](./what_I_did_RU.md).
