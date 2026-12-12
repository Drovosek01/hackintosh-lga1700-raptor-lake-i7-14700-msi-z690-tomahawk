# Мой хакинтош (репозиторий еще в процессе добавления информации)

Язык: Русский | [English](README.md)

- [Мой хакинтош (репозиторий еще в процессе добавления информации)](#мой-хакинтош-репозиторий-еще-в-процессе-добавления-информации)
  - [🧮 Краткие итоги](#-краткие-итоги)
  - [🖥️ Комплектующие ПК](#️-комплектующие-пк)
    - [Подробно о железе](#подробно-о-железе)
  - [📊 Что протестировано](#-что-протестировано)
    - [Операционные системы](#операционные-системы)
    - [Что работает или не работает в macOS](#что-работает-или-не-работает-в-macos)
    - [Что не проверено](#что-не-проверено)
  - [🔨 Какие кексты использовались](#-какие-кексты-использовались)
  - [🛠️ Какие SSDT использовались](#️-какие-ssdt-использовались)
  - [⚙️ Настройки BIOS/UEFI](#️-настройки-biosuefi)
  - [📊 Результаты тестирования в бенчмарках](#-результаты-тестирования-в-бенчмарках)
  - [Настройки конфига](#настройки-конфига)
  - [Что я делал](#что-я-делал)
  - [С чего начать вам](#с-чего-начать-вам)
    - [Если у вас точно такие-же комплектующие как у меня](#если-у-вас-точно-такие-же-комплектующие-как-у-меня)
    - [Если у вас другие комплектующие](#если-у-вас-другие-комплектующие)
  - [А также...](#а-также)
  - [Благодарности](#благодарности)


## 🧮 Краткие итоги

Итоговый результат мне понравился.

Но мне не понравилось сколько времени пришлось потратить на его достижение и выяснение всех подводных камней (нюансов настройки) хакитоша.

## 🖥️ Комплектующие ПК

- Материнская плата
  - [MSI MAG Z690 Tomahawk WIFI](https://www.msi.com/Motherboard/MAG-Z690-TOMAHAWK-WIFI)
    - Чипсет: Intel Z690
    - Сокет: LGA 1700
    - Аудио кодек: Realtek ALC4080
    - Проводная сеть: Intel I225-V 2.5Gbps LAN controller
    - Беспроводная сеть: Intel AX211 - Wi-Fi 6E + Bluetooth 5.3
- Процессор
  - [Intel Core i7-14700](https://www.intel.com/content/www/us/en/products/sku/236781/intel-core-i7-processor-14700-33m-cache-up-to-5-40-ghz/specifications.html)
    - Raptor Lake-R
    - 20 ядер - 28 потоков
- ОЗУ
  - 2 x [32 GB DDR5 6000 MHz Corsair CMK64GX5M2B6000C36](https://www.corsair.com/us/en/p/memory/cmk64gx5m2b6000c30/w_608)
- Видеокарта
  - [PowerColor AMD Radeon RX 6600](https://www.powercolor.com/product-detail23.htm)
    - Название графического процессора: Navi 23
    - Архитектура: RDNA2
- Накопители
  - WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)
  - Samsung PM9A1 1TB - SSD NVMe (SAMSUNG MZVL21T0HCLR-00B00)
  - WD Black SN730 1TB - SSD NVMe (WDC PC SN730 SDBQNTY-1T00-1001)
  - 2 Western Digital HDD
- Кулер
  - [ID-Cooling SE 224 XT Black](https://idcooling.com/product/detail?id=210&name=SE-224-XT%20BLACK)
- Блок питания
  - Be Quiet 600W
- Мониторы
  - Digma (1920x1080) - через HDMI
  - HP Z23n (1920x1080) - через DisplayPort

### Подробно о железе

[Здесь](https://github.com/Drovosek01/hackintosh-lga1700-raptor-lake-i7-14700-msi-z690-tomahawk/releases/tag/computer-hardware-data) я сохранил архив с отчетом из AIDA64 (на английском и русском) и извлеченные данные ACPI - DSDT и SSDT файлы разными способами.

По информации из файлов из этого архива вы сможете более подробно проанализировать комплектующие компьютера.

## 📊 Что протестировано

### Операционные системы

Работают на компьютере:
- macOS
  - macOS Tahoe 26.7.3
  - macOS Sequoia 15.8.3
- Windows
  - Windows 11 Pro 26H2

У меня нет iPhone, но есть Macbook Air на M1. Я не заядлый "яблочный пользователь" и, вероятно, не знаю каких-то фишек экосистемы Apple. Что знал и что могло не работать из-за особенностей настройки хакинтоша - я протестировал.

Также здесь есть интересный чек лист, если будете проверять работу своего хакинтош - https://chriswayg.gitbook.io/opencore-visual-beginners-guide/step-by-step/hackintosh-checklist

### Что работает или не работает в macOS

SMBIOS: [MacPro7,1](https://everymac.com/systems/apple/mac_pro/specs/mac-pro-12-core-3.3-xeon-w-silver-tower-workstation-2019-specs.html)

| Компонент | Статус | Примечания |
| - | - | - |
| USB 2.0 / USB 3.0 | ✅ Работает | Сначала использовал [USBInjectAll.kext](https://github.com/kaoskinkae/USBInjectAll), а потом настроил 15 портов через утилиту [USBMap от corpnewt](https://github.com/corpnewt/USBMap) |
| Сон и пробуждение | ✅ Работает | С помощью грамотно настроенной карте USB + SSDT-EC-USBX-DESKTOP.aml + SSDT-RHUB.aml + патч "Disable RTC wake scheduling" |
| Аудио | ✅ Работает | ALC4080 работает через шину USB и ему не нужны никакие кексты (ни AppleALC ни VoodooHDA) |
| LAN / Ethernet | ✅ Работает | В итоге использую [AppleIGC.kext от dr0pmead](https://github.com/dr0pmead/AppleIGC) потому что этот кекст работает с включенным AppleVTD |
| WiFi | ✅ Работает | В итоге использую [ForbiddenItlwm.kext](https://github.com/retropineaple/ForbiddenItlwm) |
| Bluetooth | ⚠️ Работает частично | Пока что использую [ForbiddenItlwm.kext](https://github.com/retropineaple/ForbiddenItlwm), но бывают моменты когда Bluetooth перестает работать и помогает только перезагрузка ПК |
| Управление питанием | ✅ Работает | SSDT-PLUG-ALT.aml + CpuTopologyRebuild.kext + CPUFriend.kext + кастомный CPUFriendDataProvider.kext от @Vandroiy. В IntelPowerGadget частота процессора "гуляет" между 700 МГц и 5,3 ГГц - SpeedStep, HWP и прочие технологии, вероятно, работают без проблем |
| AirDrop | ⚠️ Работает частично | Пока что использую [ForbiddenItlwm.kext](https://github.com/retropineaple/ForbiddenItlwm), но бывают моменты когда Bluetooth перестает работать и помогает только перезагрузка ПК и без работающего Bluetooth не работает и AirDrop |
| Аппаратное ускорение H.264, HEVC | ✅ Работает | Моя видеокарта AMD Radeon RX 6600 работает и без каких-либо кекстов, но я все равно на всякий случай добавил [WhateverGreen.kext от Carnations-Botanica](https://github.com/Carnations-Botanica/WhateverGreen) |
| Обновление macOS | ✅ Работает | Я использую [iBridged.kext](https://github.com/Carnations-Botanica/iBridged) и без проблем обновился с macOS 15.8.3 на macOS 26.7.3 без редактирования конфига перед обновлением |
| Датчики оборудования | ✅ Работает | SMCProcessor.kext + SMCSuperIO.kext + SMCRadeonSensors.kext |
| AppleVTD | ✅ Работает | в связке с блокировкой штатной таблицы DMAR и добавлением SSDT-DMAR с исправленными путями для своей платформы |

- очевидно, все что будет подключено по USB - также будет работать, потому то я корректно выполнил настройку USB
- графическое ядро, встроенное в процессор Intel - отключено аргументом загрузки `-wegnoigpu` и оно не работает в macOS, но работает в Windows
  - уже есть кексты (такие как [WhateverXe от @b00t0x](https://github.com/b00t0x/WhateverXe) или [WhateverXe от @macintelk](https://github.com/macintelk/WhateverXe) или [WhateverXe от @retropineaple](https://github.com/retropineaple/WhateverXe) или [WTLIntelGfx от @watchthelight-labs](https://github.com/watchthelight-labs/WTLIntelGfx)), которые позволяют включить работу встроенной графики Intel, но, как я понял, с их помощью не получится заставить работать Intel iGPU как вторую видеокарту для помощи в кодировании/декодировании и замаскировать хакинтош вместо MacPro на iMac

### Что не проверено

- iMessage, Continuity, Handoff, Universal Clipboard и прочее связанное с iOS - потому что у меня нет ни iPhone ни iPad
- DRM (Apple TV+, Netflix 4K) - я не смотрю фильмы в Apple TV и Netflix
- звук через HDMI и DisplayPort - в моих мониторах нет динамиков

## 🔨 Какие кексты использовались

| Название | Разработчик + ссылка | Примечания |
| - | - | - |
| Lilu | [acidanthera](https://github.com/acidanthera/Lilu) | Основа основ |
| VirtualSMC | [acidanthera](https://github.com/acidanthera/VirtualSMC) | Эмуляция SMC |
| AppleIGC | [dr0pmead](https://github.com/dr0pmead/AppleIGC) | Для работы LAN/Ethernet сетевой карты Intel I225-V. Есть еще [AppleIGC.kext от @SongXiaoXi](https://github.com/SongXiaoXi/AppleIGC) но как минимум последняя v1.9 не работает с включенным AppleVTD |
| CPUFriend | [acidanthera](https://github.com/acidanthera/CPUFriend) | + кастомный [CPUFriendDataProvider.kext](https://i.applelife.ru/2021/04/487863_CPUFriendDataProvider.kext.zip) от [@Vandroiy](https://applelife.ru/threads/frequencyvectors-cpufriend.1869656/page-15#post-937613) чтобы процессор при нагрузке мог поднимать частоту до заявленных 5,3 ГГЦ. Без этих 2х кекстов частота процессора не поднимается выше 4 ГГц судя по показаниям в IntelPowerGadget |
| CpuTopologyRebuild | [b00t0x](https://github.com/b00t0x/CpuTopologyRebuild) | Для корректной передачи системе топологии ядер процессора |
| CpuTscSync | [acidanthera](https://github.com/acidanthera/CpuTscSync) | Для синхронизации счетчиков тактов (TSC — Time Stamp Counter) между ядрами процессора Intel в macOS. *Хотя, вроде бы, и без этого кекста система работает без проблем* |
| FeatureUnlock | [acidanthera](https://github.com/acidanthera/FeatureUnlock) | Для разблокировки функций экосистемы Apple, которые официально заблокированы на старых моделях Mac и многих конфигурациях Хакинтоша. Хотя, поскольку у меня нет устройств iOS и в системе указан современный SMBIOS - наверное мне этот кекст не нужен |
| NVMeFix | [acidanthera](https://github.com/acidanthera/NVMeFix) | Для исправления управления питанием и повышения совместимости сторонних NVMe SSD-накопителей в macOS. *Хотя, вроде бы, и без этого кекста система работает без проблем* |
| RestrictEvents | [acidanthera](https://github.com/acidanthera/RestrictEvents) | Для блокировки системных уведомлений и процессов macOS, вызывающих ошибки на нестандартном железе, а также для подмены информации о процессоре и получения обновлений |
| USBPorts | [corpnewt](https://github.com/corpnewt/USBMap) | Индивидуально сгенерированный кекст, который описывает точную карту 15 USB-портов выбранных мной при настройке конкретной материнской платы для macOS и отключающий работу всех прочих USB-портов в macOS. В принципе система запускается и с [USBInjectAll.kext](https://github.com/kaoskinkae/USBInjectAll) но с ним некорректно работает сон. Изначально я пытался создать карту 15 USB с помощью утилиты [USBToolBox от @laobamac](https://github.com/laobamac/USBToolBox), но эта утилита на данном компьютере почему-то выдавала странное поведение и при подключении флешки к 1 из портов USB 3.0 показывала, что флешка подключена к порту USB 2.0 тому же, к которому сейчас подключена клавиатура. Поэтому я отказался от использования USBToolBox и сначала запускал macOS с [USBInjectAll.kext](https://github.com/kaoskinkae/USBInjectAll) поа не настроил карту 15 USB портов с помощью [USBMap](https://github.com/corpnewt/USBMap) в работающей macOS |
| XHCI-unsupported | [kaoskinkae](https://github.com/kaoskinkae/USBInjectAll) | Заставляет стандартный USB-драйвер macOS (AppleUSBXHCIPCI) распознавать USB 3.0 контроллеры, не имеющие нативной поддержки от Apple |
| iBridged | [Carnations-Botanica](https://github.com/Carnations-Botanica/iBridged) | Для восстановления работы стандартных [OTA-обновлений macOS ("по воздуху")](https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/S_System_Updates/OTA_Updates.md) на Хакинтошах с профилями SMBIOS от Mac с чипом безопасности Apple T2. [На macOS 14.4+](https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/W_Workarounds/macOS14.4.md) перед установкой или обновлением macOS, чтобы новая версия macOS установилась, нужно в конфиге в пункте [SecureBootModel ставить значение Disabled](https://github.com/perez987/Apple-Secure-Boot-and-Vault-with-OpenCore), а потом после установки обновления или новой версии macOS - возвращать значение Default у параметра SecureBootModel в конфиге. iBridged.kext как раз решает эту проблему и с его использованием можно не трогать SecureBootModel при обновлении/установки macOS |
| WhateverGreen | [Carnations-Botanica](https://github.com/Carnations-Botanica/WhateverGreen) | Для корректной инициализации, стабильной работы и исправления графических артефактов видеокарт (AMD, Intel, NVIDIA) в macOS. *Хотя, вроде бы, и без этого кекста система работает без проблем*. Я использую немного модифицированную версию этого кекста, потому что оригинальный кекст от acidanthera не работает (macOS не запускается) в паре с кекстом iBridged. В репозитории с этим кекстом WhateverGreen нет скомпилированных версий и раздела issues там тоже нет, поэтому я сам скомпилировал этот кекст и опубликовал его [в разделе issues репозитория iBridged](https://github.com/Carnations-Botanica/iBridged/issues/5) |
| ForbiddenItlwm | [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) | Для работы WiFi с модулем Intel AX211 в macOS 14,15,26. Есть альтернативные кексты для работы этого Wifi модуля - [Eric-AirportItlwm от @Ersiter](https://github.com/Ersiter/Eric-AirportItlwm) или [AirportItlwm-Tahoe от @kgp-macPro](https://github.com/kgp-macPro/AirportItlwm-Tahoe) или [itlwm от @laobamac](https://github.com/laobamac/itlwm) или [itlwm от @OpenIntelWireless](https://github.com/OpenIntelWireless/itlwm) (но кексты v2.4.0 от @OpenIntelWireless работают максимум на macOS 14). Я использую ForbiddenItlwm.kext только потому что в репозитории проекта есть кексты для работы AirDrop вместе с кекстами проекта |
| IntelBluetoothFirmware | [lshbluesky](https://github.com/lshbluesky/IntelBluetoothFirmware) | Для загрузки микропрограммы (прошивки) в модули Intel Bluetooth при старте macOS, без чего беспроводной адаптер физически не может включиться. Изначальная версия есть в репозитории [OpenIntelWireless](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) но там кекст давно не обновлялся и, если я правильно помню, в моих тестах он не заработал на macOS 15 и macOS 26, поэтому я использую кекст от @lshbluesky |
| BlueToolFixup | [acidanthera](https://github.com/acidanthera/BrcmPatchRAM) | Для работы сторонних Bluetooth-модулей (Broadcom, Intel, Cypress и др.) в macOS 12 Monterey и новее |
| BTLEAdvFixup | [retropineaple](https://github.com/retropineaple/ForbiddenItlwm) | Для исправления работы Bluetooth Low Energy (BLE) анонсов и функций экосистемы Apple (AirDrop, Continuity, Handoff) на сторонних беспроводных адаптерах |
| SMCProcessor | [acidanthera](https://github.com/acidanthera/VirtualSMC) | Информация с датчиков процессора. *Хотя, вроде бы, и без этого кекста система работает без проблем* |
| SMCSuperIO | [acidanthera](https://github.com/acidanthera/VirtualSMC) | Информация с датчиков оборудования. *Хотя, вроде бы, и без этого кекста система работает без проблем* |
| SMCRadeonSensors | [chefkiss/AppleHax](https://git.chefkiss.dev/AppleHax/SMCRadeonSensors) | Информация с датчиков видеокарты. *Хотя, вроде бы, и без этого кекста система работает без проблем* |

- графическое ускорение видеокарты у меня работает и без WhateverGreen.kext, но в качестве эксперимента я пробовал использовать [NootRX.kext](https://github.com/ChefKissInc/NootRX) но с ним у меня macOS не запускается
- если не нужна работа AirDrop, то вместо кекстов ля работы Bluetooth из репозитория [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) можно использовать [IntelBTUnified от @laguillo](https://github.com/laguillo/IntelBTUnified) или [IntelBTUnified от @macintelk](https://github.com/macintelk/IntelBTUnified)
- для работы Bluetooth еще необходимо добавить в конфиг 2 "параметра" - bluetoothExternalDongleFailed и bluetoothInternalControllerInfo с данными из нулей, но в репозиториях с кекстами для Bluetooth про это, почему-то ничего не сказано
- потенциально [IntelHybridCores.kext](https://github.com/rodgod-rr/IntelHybridCores) может решить какие-то проблемы работы macOS (или создать новые проблемы) с процессорами с необычной топологией ядер. Я попробовал этот кекст и не заметил каких-то изменений. Наверное это актуально на мобильных системах, чтобы более грамотно использовать заряд аккумулятора и я вернулся на использование CpuTopologyRebuild.kext

## 🛠️ Какие SSDT использовались

| Название | Разработчик + ссылка | Примечания |
| - | - | - |
| SSDT-PLUG-ALT | [dortania](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-PLUG-DRTNIA.aml) | Для включения нативного управления питанием процессора (XCPM) на современных платформах Intel (12-го поколения Alder Lake, 13-го Raptor Lake, 14-го и новее), где ядра в ACPI материнской платы объявлены как обычные устройства (Device), а не как процессорные объекты (Processor) |
| SSDT-EC-USBX-DESKTOP | [dortania](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-EC-USBX-DESKTOP.aml) | Для корректной загрузки macOS Catalina (10.15) и новее за счет создания фейкового встроенного контроллера (Embedded Controller), а также для правильного управления питанием и током USB-портов |
| SSDT-AWAC | [dortania](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-AWAC.aml) | Для отключения новых системных часов AWAC и принудительного включения классических часов реального времени (RTC), без которых macOS не может загрузиться и зависает на раннем этапе запуска |
| SSDT-RHUB | [dortania](https://github.com/dortania/Getting-Started-With-ACPI/blob/master/extra-files/compiled/SSDT-RHUB.aml) | Для принудительного сброса и переинициализации корневых USB-хабов (Root Hub) материнской платы в macOS, чтобы система смогла заново обнаружить все физические USB-порты |
| SSDT-SBUS-MCHC | Сгенерировал в [SSDTTime](https://github.com/corpnewt/ssdttime) | Для корректной инициализации контроллера системной шины управления (SMBus) и контроллера памяти (MCHC) в macOS. Подробнее информация об этом [от @5T33Z0](https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/01_Adding_missing_Devices_and_enabling_Features/System_Management_Bus_and_Memory_Controller_(SSDT-SBUS-MCHC)/README.md) и [от dortania](https://dortania.github.io/Getting-Started-With-ACPI/Universal/smbus-methods/manual.html#edits-to-the-sample-ssdt). *Хотя, вроде бы, и без этого SSDT система работает без проблем* |
| SSDT-HPET | Сгенерировал в [SSDTTime](https://github.com/corpnewt/ssdttime) | Для исправления конфликтов прерываний (IRQ) и принудительного включения высокоточного таймера событий (HPET) в macOS, от которого зависит работа встроенного звука, USB-портов и системных шин. *Хотя, вроде бы, и без этого SSDT система работает без проблем* |
| SSDT-DMAR | вручную по [шаблону от @5T33Z0](https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/00_ACPI/ACPI_Dropping_Tables) | (в связке с блокировкой штатной таблицы DMAR) нужно для исправления работы технологии Intel VT-d (IOMMU) в macOS, чтобы завести сетевые контроллеры Intel, Thunderbolt и устранить паники ядра при включенной виртуализации ввода-вывода. Подробнее информация об этом [от @Stick-Study](https://github.com/Stick-Study/Universal-EFI-for-Intel-Hybrid-Architecture/wiki/AppleVTD_English#fixing-the-dmar-table) или [от olarila](https://olarila.com/topic/39728-how-to-extract-and-edit-dmar-table-on-hackintosh/) или [от elitemacx86](https://elitemacx86.com/threads/how-to-fix-dmar-table-on-macos-memory-mapping.964/) |
| SSDT-DMAC | вручную по [шаблону от @5T33Z0](https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/01_Adding_missing_Devices_and_enabling_Features/DMA_Controller_(SSDT-DMAC)) | Для добавления в ACPI описания классического контроллера прямого доступа к памяти (DMAC, идентификатор PNP0200) на шину LPCB, чтобы приблизить структуру устройств системы к настоящим компьютерам Mac. *Хотя, вроде бы, и без этого SSDT система работает без проблем* |
| SSDT-VEGA | вручную по [шаблону от @perez987](https://github.com/perez987/macOS-12-13-on-Z390-with-OpenCore) | Для корректной инициализации видеокарты, вывода звука по HDMI/DisplayPort и управления энергопотреблением (PowerPlay) в macOS. Мне это помогло исправить проблему, когда macOS иногда запускалась с черным экраном (как-будто выключенным). Эту проблему можно исправить также с помощью SSDT-BRG0 из того же репозитория с инструкцией |

## ⚙️ Настройки BIOS/UEFI

По сравнению с стандартными настройками BIOS/UEFI я внес в него такие изменения:
- Fast Boot: Disabled
- CFG Lock: Disabled
- Re-Size BAT Support: Enabled
- Short Duration Power Limit: 250
- Long Duration Power Limit: 180
- XMP Profile: тот, что дает 6000 MHz

Остальные настройки я не трогал и многие параметры в нем и так уже включены (например Hyper Threading, STAT Mode: AHCI, EHCI/XHCI Hand-off и прочее).

## 📊 Результаты тестирования в бенчмарках

В [отдельном файле](./benchmarks_RU.md)

## Настройки конфига

В [отдельном файле](./efi_config_RU.md)

## Что я делал

В [отдельном файле](./what_I_did_RU.md)

## С чего начать вам

### Если у вас точно такие-же комплектующие как у меня

Если у вас точно такие-же комплектующие как у меня, то, наверное, вам достаточно будет полностью использовать мою папку EFI со всеми моими настройками.

А также в BIOS/UEFI отключить Secure Boot, либо включить квирк `DisableSecurityPolicy`.

Единственное, что, возможно, вам понадобится изменить:
- USBPorts.kext - возможно вам понадобитя создать карту USB под вашу конфигурацию/задачи
- SSDT-DMAC.aml - поправить путь под вашу конфигурацию
- SSDT-DMAR.aml - поправить путь под вашу конфигурацию
- SSDT-HPET.aml - поправить путь под вашу конфигурацию
- SSDT-USB-Reset.aml - поправить путь под вашу конфигурацию
- SSDT-SBUS-MCHC.aml - поправить путь под вашу конфигурацию
- SSDT-USBW.aml - поправить путь под вашу конфигурацию
- SSDT-VEGA.aml - поправить путь под вашу конфигурацию

### Если у вас другие комплектующие

Нет однозначного пути настройки хакинтош. Сейчас с развитием нейросетей чуть ли не каждую неделю появляется/обновляется какой-либо новый кекст или драйвер, которые решают какую-то проблему и те кексты, которые сейчас используются в моей сборке могут быть устаревшими к тому моменту как вы читаете этот текст.

Если вам не сильно важен идеальный результат - начните с создания EFI под ваше железо с использования утилиты [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify).

Если вы хотите осознавать каждый шаг настройки хакинтош, который вы делаете, то выделите неделю времени на познание темы хакинтош, затем начните с прочтение файла ["Что я делал"](what_I_did_RU.md), а после его прочтения - читайте информацию на всех ссылках, которые есть на той странице. Сверху вниз.

## А также...

- в macOS 14 Sonoma и более старых версий macOS - Wifi с помощью [AirportItlwm.kext](https://github.com/OpenIntelWireless/itlwm) будет работать без [OCLP](https://github.com/dortania/OpenCore-Legacy-Patcher/), но время идет и скоро эта версия macOS не будет считаться современной, поэтому я решил поставить macOS 15, т.к. она новее и есть уже стабильные версии
- отсутствие AirDrop не проблема, вместо него можно использовать [LocalSend](https://localsend.org/) или [Blip](https://blip.net/) или аналоги
- у меня нет и не было iOS устройств - работа iMassage и FaceTime для меня не имеет никакого значения, я ими не пользуюсь

## Благодарности

Благодарности стоит адресовать абсолютно всем, кто причастен к становлению темы хакинтош, чьи инструкции я читал и чьи кексты, драйвера и прочие файлы я скачивал. Подробно и немного беспорядочно об этом можно узнать в файле с [черновыми заметками](./draft_notes.txt)
