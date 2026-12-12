# Что я делал

Язык: Русский | [English](./what_I_did_EN.md.md)

- [Что я делал](#что-я-делал)
  - [Перед началом](#перед-началом)
  - [Начало](#начало)
  - [Нюансы, аномалии, сложности](#нюансы-аномалии-сложности)
    - [Проблема - приложение IntelPowerGadget крашится при запуске](#проблема---приложение-intelpowergadget-крашится-при-запуске)
    - [Проблема - частота процессора не достигает максимальной судя по показаниям IntelPowerGadget](#проблема---частота-процессора-не-достигает-максимальной-судя-по-показаниям-intelpowergadget)
      - [Использовать готовый CPUFriendDataProvider.kext от @Vandroiy](#использовать-готовый-cpufrienddataproviderkext-от-vandroiy)
      - [Сгенерировать CPUFriendDataProvider.kext с помощью ResourceConverter.sh](#сгенерировать-cpufrienddataproviderkext-с-помощью-resourceconvertersh)
    - [Проблема - порты при процедуре USB Mapping определяются некорректно](#проблема---порты-при-процедуре-usb-mapping-определяются-некорректно)
    - [Проблема - включение AppleVTD (а нужно ли?)](#проблема---включение-applevtd-а-нужно-ли)
    - [Проблема - несколько разных способов настройки сетевой карты Intel i225-V (без указания условий работоспособности)](#проблема---несколько-разных-способов-настройки-сетевой-карты-intel-i225-v-без-указания-условий-работоспособности)
      - [Использование кекста AppleIGC.kext](#использование-кекста-appleigckext)
      - [Использование кекста AppleIntelI210Ethernet.kext и SSDT-I225V.aml](#использование-кекста-appleinteli210ethernetkext-и-ssdt-i225vaml)
    - [Проблема - при попытке обновления macOS обновление не устанавливается после скачивания](#проблема---при-попытке-обновления-macos-обновление-не-устанавливается-после-скачивания)
    - [Проблема - нельзя использовать обычный WhateverGreen с iBridged](#проблема---нельзя-использовать-обычный-whatevergreen-с-ibridged)
    - [Проблема - компьютер раз в ~1-2 часа сам просыпается на ~1 минуту и засыпает](#проблема---компьютер-раз-в-1-2-часа-сам-просыпается-на-1-минуту-и-засыпает)
    - [Проблема - macOS периодически/рандомно запускается или просыпается с черным экраном](#проблема---macos-периодическирандомно-запускается-или-просыпается-с-черным-экраном)
      - [Прописать в DeviceProperties и на каждый порт назначить фреймбуфер Henbury](#прописать-в-deviceproperties-и-на-каждый-порт-назначить-фреймбуфер-henbury)
      - [Сделать SSDT-BRG0 поправив в нем пути под свою видеокарту](#сделать-ssdt-brg0-поправив-в-нем-пути-под-свою-видеокарту)
      - [Сделать SSDT-VEGA поправив в нем пути под свою видеокарту](#сделать-ssdt-vega-поправив-в-нем-пути-под-свою-видеокарту)
    - [Проблема - вместо названия процессора в пункте "Об этом Mac" указано слово Unknown](#проблема---вместо-названия-процессора-в-пункте-об-этом-mac-указано-слово-unknown)
    - [Проблема - в Windows в информации о системе/материнской платы указано "Acidanthera"](#проблема---в-windows-в-информации-о-системематеринской-платы-указано-acidanthera)
    - [Проблема - иногда нужно сбрасывать NVRAM, чтобы изменения конфига применялись](#проблема---иногда-нужно-сбрасывать-nvram-чтобы-изменения-конфига-применялись)
    - [Проблема - "Reset NVRAM" не работает в OpenCore\_NO\_ACPI\_Build](#проблема---reset-nvram-не-работает-в-opencore_no_acpi_build)
  - [Как я узнавал о новых кекстах и драйверах](#как-я-узнавал-о-новых-кекстах-и-драйверах)
  - [Как я тестировал систему](#как-я-тестировал-систему)


Многие или все мысли я изложил в [черновиках](./draft_notes.txt), которые я заполнял в вольной форме по мере настройки и исследования хакинтош на своем ПК.

Ниже я постараюсь в более формальной форме изложить историю как я до всего этого дошел.

## Перед началом

У меня не нулевые знания в теме хакинтош, но мои знания далеки от полноценности. Я не специалист, а любитель в теме хакинтош. Раньше я настроил свой компьютер на [платформе x79](https://github.com/Drovosek01/hackintosh-x79-ivy-bridge-opencore), а потом новый компьютер на [платформе x99](https://github.com/Drovosek01/hackintosh-x99). Для этих платформ есть гайд [Sandy and Ivy Bridge-E на dortania](https://dortania.github.io/OpenCore-Install-Guide/config-HEDT/ivy-bridge-e.html), поэтому с настройкой хакинтош в те времена не было большой путаницы и можно было почти слепо следовать инструкциям на dortania не отклоняясь от курса.

## Начало

Но вот я сменил платформу x99 на Intel Z690 с процессором Intel Core i7-14700 у которого новая топология ядер (по сравнению с Intel Xeon для x99). Процессоры Alder Lake вышли несколько лет назад, но на dortania до сих пор последние гайды только для процессоров [Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html) и странно, что там нет гайдов для настройки хакинтош на более современных системах.

Очевидно, то для процессора с другой топологией и архитектурой ядер гайд от процессоров [Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html) не подойдет, поэтому я стал искать пошаговые гайды для настройки хакинтош на Intel Alder Lake и новее и в итоге остановился на [гайде от chriswayg](https://chriswayg.gitbook.io/opencore-visual-beginners-guide/advanced-topics/using-alder-lake). В соей инструкции он писал, что сначала нужно настроить папку EFI и конфиг по инструкции как на [dortania для Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html), а потом внести ряд изменений в конфиг и добавить некоторые кексты.

С первого и со второго раза у меня не получилось даже дойти до этапа окна установки macOS, как минимум потому, что я был невнимателен и не включал квирки, которые нужно было включать (и наоборот не отключал то, что нужно было отключить). А также потому, что я устанавливал macOS 15 Sequoia, а гайд на [dortania для Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html), как я понимаю, рассчитан на установку macOS 11 Big Sur.

Также многие кексты не поддерживали работу на macOS 15 Sequoia, когда я начинал настраивать хакинтош на этом ПК в конце 2025 года. Например проект [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) в своем репозитории имеет последнюю версию v2.3.0 и эти кексты скомпилированы/адаптированы максимум для macOS 14.4 Sonoma и на более новых версиях macOS не будут работать.

Также в разных источниках могли быть разные актуальные версии одних и тех же кекстов. Например в репозитории проекта [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) последняя версия это v2.4.0, но на странице сборок на https://dortania.github.io/builds/?product=IntelBluetoothFirmware&viewall=true последняя версия это v2.5.0, в которой судя по коммитам добавили поддержку macOS 26 Tahoe. Что это и почему? Разработчик [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) просто поленился скомпилировать свою новую версию и выложить в раздел релизов своего репозитория? Почему v2.5.0 нет в первоисточнике?

## Нюансы, аномалии, сложности

Как и во многих других сферах, в теме настройки хакинтош много нюансов. Я бы даже сказал, что нюансов тут дофигища, если вы хотите заставить ваши комплектующие работать максимально совместимо и производительно в macOS, а следовательно, вам необходимо будет проверить способы настройки одних и тех же компонентов разными способами, протестировать все это и сделать собственные выводы. Как минимум это все очень время затратно, а как максимум это еще и поедает нервы, потому что иногда система работает не так как должна.

Вот с какими нюансами и аномалиями столкнулся лично я:

### Проблема - приложение IntelPowerGadget крашится при запуске

Когда я только настроил запуск maOS 15.7.3 на своем ПК - я начал тестировать работу macOS и конечно же начал с установки IntelPowerGadget, чтобы мониторить показатели работу процессора, но Intel Power Gadget крашился сразу при запуске.

Я пытался найти причину начиная с поиска и использовании самой свежей версии программы (оказалось, что на официальном сайте Intel эта программа больше не предоставляется и последние версии IntelPowerGadget v3.7.0 мне сначала удалось найти на стороннем репозитории [nocontent06/Intel-Power-Gadget](https://github.com/nocontent06/Intel-Power-Gadget/releases/download/3.7.0/IntelPowerGadget3.7.0.dmg)).

Также я думал, что проблема в неправильной настройке процессора Intel i7-14700 для работы в macOS. Я пытался донастроить его использованием кекстов CpuTopologySync, CPUFriend, CPUFriendDataProvider  - но это никак не повиляло на ситуацию.

Потом я удалил EnergyDriver.kext (который устанавливается установщиком Intel Power Gadget) из /Library/Extensions и потом выполнил команду `sudo kextcache -i /` и перезапустил компьютер - Intel Power Gadget запустился, но все показатели на нуле и никак не "колыхаются". И даже на [applelife](https://applelife.ru/goto/post?id=1072186#post-1072186) мне никто не смог помочь.

Потом я начал поэтапно перебирать чужие папки EFI и когда с какой-то папкой EFI моя macOS запустилась и в ней заработал IntelPower Gadget - я начал приводить свою папку EFI и config к "минимально рабочему состоянию" (то есть удалять кексты и всякие параметры, без которых macOS может работать), то выяснил странную причину.

Я выяснил, что Intel Power Gadget крашился из-за наличия в `DeviceProperties`:
```
<key>PciRoot(0x0)/Pci(0x14,0x3)</key>
   <dict>
    <key>IOName</key>
    <string>pci14e4,43a0</string>
   </dict>
```

Это нужно было, чтобы замаскировать мой беспроводной сетевой модуль Intel AX211 под BCM4360, чтобы OCLP подумал, что у меня старый Mac и предложил интегрировать рут-патчи.
Например в этой инструкции - https://github.com/sap24601/Native-Wifi-for-Hackintoshes-with-Intel-Wireless-cards-on-macOS-sequoia

Если закомментировать или удалить этот пункт из DeviceProperties - Intel Power Gadget запускается без проблем.

Сейчас для работы сетевого модуля Intel AX211 есть несколько кекстов, которые позволяют работать и WiFi и Bluetooth как на macOS 15, так и на macOS 26, поэтому добавлять в DeviceProperties для этого модуля ничего не нужно.

---

Скачать последний IntelPowerGadget v3.7.0 можно тут:
- https://www.intel.com/content/dam/develop/external/us/en/documents/downloads/intel-power-gadget.dmg
- https://www.intel.com/content/dam/develop/external/us/en/documents/Intel-Power-Gadget-v3.7.0.dmg
- https://github.com/nocontent06/Intel-Power-Gadget/releases/download/3.7.0/IntelPowerGadget3.7.0.dmg

на официальном сайте https://www.intel.com/content/www/us/en/developer/archive/tools/power-gadget.html его запретили из-за каких-то угроз безопасности/уязвимостей? https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-01037.html

### Проблема - частота процессора не достигает максимальной судя по показаниям IntelPowerGadget

Я заметил неприятную особенность:
- когда у меня SMBIOS MacPro7,1, то частота процессора не поднимается выше 4,2 ГГц и в GeekBench результаты буквально в 2 раза меньше (и в Single Core и в Multi Core), чем в Windows 11
- когда у меня SMBIOS iMacPro1,1, то с частотами, вроде бы, все нормально и результаты в GeekBench примерно такие же как и в Windows

Казалось бы, ставь SMBIOS iMacPro1,1 и двигайся дальше, но мне хочется пользоваться хакитошем с SMBIOS MacPro7,1 (2019), а не iMacPro1,1 (2017) потому что у меня есть стойкое ощущение, что macOS может "понимать", что у более свежего компьютера с более свежим процессором как-бы больше возможностей (как в плане энергопотребления, так и функционал/инструкции самого процессора). Я давно запомнил один момент из очень давнего сравнения разных компьютеров Mac и хакинтоша в том числе от блогера "Ай, как просто" (видео называется "Убийство: Hackintosh против топового Mac Pro и MacBook Pro! Результат вас удивит!" и на ютубе я этого видео сейчас не нашел, но судя по посту - https://vk.com/wall-50883936_69545 видео из 2017 года)
https://dzen.ru/video/watch/60c52bb8e6b3e769d4d33712
... там один интересный момент - при рендере в Final Cut на компьютерах Mac Pro - Final Cut для компьютеров на Xeon предлагает дополнительные опции ускорения/оптимизации.

Может быть и тут в каких-то момент под капотом macOS, сама операционка для MacPro7,1 имеет какие-то оптимизации по сравнению с iMacPro1,1. Но это лишь моя гипотеза. К тому же macOS 26 не поддерживает работу на iMacPro1,1 и с этим SMBIOS macOS 26 не запускается (я проверял).

В хакинтош с SMBIOS MacPro7,1 macOS выставляет максимальную частоту процессора - 4,2 ГГц, хотя в характеристиках i7-14700 заявлено 5,4 ГГц (при турбобусте)
https://www.techpowerup.com/cpu-specs/core-i7-14700.c3442
Как не меняя SMBIOS изменить потолок частоты для процессора в macOS?
https://applelife.ru/threads/voprosy.2979513/page-5#post-1072404

Для решения проблемы необходимо использова CPUFriend.kext и сгенерировать для него CPUFriendDataProvider.kext и есть 2 пути получить CPUFriendDataProvider.kext:

#### Использовать готовый CPUFriendDataProvider.kext от @Vandroiy

https://applelife.ru/threads/frequencyvectors-cpufriend.1869656/page-15#post-937613
> CPUFriend + правленный DataProvider. Можешь этот взять. Он делался для 11Gen но прекрасно подойдёт и для 10Gen. Делался на базе векторов от iMac20,1. В нём и HWP включен и убраны лимиты QOS. Тут подробности - https://applelife.ru/threads/ustanovka-macos-big-sur-11-na-intel-pc.2945052/page-547#post-934923
> Ну и SSDT-PLUG обязательно должна быть включена.

Прямая ссылка на скачивание: https://i.applelife.ru/2021/04/487863_CPUFriendDataProvider.kext.zip

#### Сгенерировать CPUFriendDataProvider.kext с помощью ResourceConverter.sh

https://applelife.ru/threads/voprosy.2979513/page-5#post-1072440

У проекта CPUFriend есть утилита ResourceConverter.sh - https://github.com/acidanthera/CPUFriend/blob/master/Tools/ResourceConverter.sh

И документация по ней в общей инструкции по CPUFriend - https://github.com/acidanthera/CPUFriend/blob/master/Instructions.md

Находим FrequencyVectors от iMacPro1,1 в оригинальном X86PlatformPlugin используя board-id от желаемой модели `.../X86PlatformPlugin.kext/Contents/Resources/Mac-7BA5B2D9E42DDD94.plist` и скармливаем этот plist-файл скрипту ResourceConverter:
```sh
./ResourceConverter.sh --kext /path/to/Mac-7BA5B2D9E42DDD94.plist
```
и получаем codeless-кекст CPUFriendDataProvider.kext который по большей части будет состоять из указанного нами plist-файла - https://i.applelife.ru/2025/12/510079_CPUFriendDataProvider_from_board-id_iMacPro11.zip

---

Я пробовал сгенерировать CPUFriendDataProvider.kext с помощью утилиты https://github.com/corpnewt/CPUFriendFriend, указав SMBIOS MacPro7,1 но это не решило проблему. Возможно если указывать SMBIOS iMacPro1,1 то это будет как вариант 2 и решит проблему, но я не проверял.

### Проблема - порты при процедуре USB Mapping определяются некорректно

Сначала я пытался сделать карту USB из под Windows с помощью исходной утилиты USBToolBox https://github.com/USBToolBox/tool и также пробовал чуть более новую версию https://github.com/laobamac/USBToolBox

Но там всплыла проблема - 2 USB порта на системном блоке отображались в 1 USB 2.0 порте в схеме утилиты. Один из этих портов был USB 2.0 с клавиатурой Cougar Vantar, а другой порт с тестовой флешкой USB 3.0 с помощью которой я проверял порты и составлял карту USB.

Не знаю с чем связано такое поведение утилиты USBToolBox на данном ПК, но когда я делал карту USB на платформе x99 - никаких проблем с USBToolBox не было.

Поэтому лучше сначала запустить macOS c кекстом USBInjectAll.kext
- https://github.com/kaoskinkae/USBInjectAll
- https://github.com/kaoskinkae/USBInjectAll/releases/download/v1.0.0/USBInjectAll2.kext.zip

и выполнить маппинг портов с помощью утилиты USBMap
- https://github.com/corpnewt/USBMap
- https://dortania.github.io/OpenCore-Post-Install/usb/intel-mapping/intel.html

или
- https://github.com/benbaker76/Hackintool

или вручную построить карту USB
- https://dortania.github.io/OpenCore-Post-Install/usb/manual/manual.html
- https://aplus.rs/2020/usb-mapping-how/

Также:
- патчи переименований XHCI to XHC, EHCI to EHC и прочее - не нужны с кекстом-картой USB
- обязательно нужен SSDT-RHUB.aml, без него будет мгновенное пробуждение при уходе в сон https://dortania.github.io/Getting-Started-With-ACPI/Universal/rhub.html
- обязательно внутренним портам в материнке задать тип Internal, иначе от них macOS будет просыпаться в рандомные моменты

Также при маппинге с помощью https://github.com/corpnewt/USBMap я обнаружил, что в 2х портах USB 3.0 (синие сзади материнке) при подключении флешки с поддержкой USB 3.0 в USBMap отображалось, что флешка вставлена в порты USB 2.0 со скоростью 480 МБит/с. Наверное что-то не так с материнкой или системой, не знаю почему так было. С другими портами все определялось нормально.

Также для правильной работы питания по USB нужен SSDT-USBX.aml, который утилита USBMap генерирует при генерации конфига, либо можно его взять на dortania - https://dortania.github.io/OpenCore-Post-Install/usb/misc/power.html

### Проблема - включение AppleVTD (а нужно ли?)

Я заметил, что во многих руководствах часто встречается информация, что Apple начиная с macOS Monterey (вероятно именно с v12.3) в очередной раз переработала некоторые внутренности системы и теперь необходимо уделять внимание тому, что работает с `AppleVTD` и `DriverKit`.

Еще со времен настройки хакинтоша на x99 я не понимал, почему во многих инструкциях написано, что нужно отключать Intel VT-d в BIOS/UEFI. Intel VT-d это же технология, которая напрямую или косвенно связана с виртуализацией и доступом системы к компонентам ПК и с отключенным Intel VT-d, как я понимаю, виртуальные машины (типа VMWare или VirtualBox) не будут иметь доступа к видеокарте?

Я не один такого мнения и некоторые люди пишут, что Apple сделала упор на использование AppleVTD еще начиная с macOS 11 Big Sur - https://github.com/dortania/bugtracker/issues/347

В общем нужно:
- включить VT-d в BIOS/UEFI
- в секции Kernel > Quirks
    - DisableIoMapper выставить false
    - DisableIoMapperMapping выставить true при условиях:
      - macOS 13.3+
      - 16GB+ RAM
      - iGPU - disabled
      - DMAR содержит Reserved Memory Regions

Думаю лучше сделать "по феншую" и исправить DMAR, а также добавить SSDT-DMAC:
- https://dortania.github.io/Getting-Started-With-ACPI/Universal/dmar.html
- https://github.com/Stick-Study/Universal-EFI-for-Intel-Hybrid-Architecture/wiki/AppleVTD_English#fixing-the-dmar-table
- https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/00_ACPI/ACPI_Dropping_Tables#example-1-dropping-the-dmar-table
- https://github.com/5T33Z0/OC-Little-Translated/tree/main/Content/01_Adding_missing_Devices_and_enabling_Features/DMA_Controller_(SSDT-DMAC)
- https://elitemacx86.com/threads/how-to-fix-dmar-table-on-macos-memory-mapping.964/
- https://rutube.ru/video/911d7ad2ac4cd7050033e27e4384f173/
- https://olarila.com/topic/39728-how-to-extract-and-edit-dmar-table-on-hackintosh/

Также там говорится, что если используется процессор Intel 12 поколения или новее без встроенной графики и материнская плата 600 серии, то AppleVTD должен работать. В противном случае нужно его "исправлять". И как я понял, там в качестве показателя работы указывается, что в IORegistryExplorer есть пункт с AppleVTD. А если нет, то нужно добавить SSDT-DMAC (если пункта DMAC нет в DSDT или в IORegistryExplorer).

И вроде как для работы сетевой карты Intel i225-V обязательно наличие рабочей функции AppleVTD (но я не проверял работу macOS без AppleVTD по описанным выше причинам).

### Проблема - несколько разных способов настройки сетевой карты Intel i225-V (без указания условий работоспособности)

По гайду с [dortania для Comet Lake](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html#add-2) не удалось завести проводную сеть Ethernet с встроенным Intel i225-V. Вероятно эти инструкции актуальны только для macOS BigSur или старее, потому что у меня в macOS Sequoia 15.7.3 это не сработало и Ethernet-контроллер не был виден системой.

В итоге нашел 2 рабочих пути завести сеть Intel i225-V - https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore

#### Использование кекста AppleIGC.kext

вместе с этим кекстом говорится, что все другие патчи/аргументы/кексты для завода Intel I225-V - нужно убрать

Подробнее:
- https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/I225-V_FIX.md#option-1-add-appleigckext
- https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/Docs/Networking/Enabling_AppleIGC.md

Кекст AppleIGC есть в нескольких реализациях:
- https://github.com/dr0pmead/AppleIGC
  - там в секции релизов есть скрытые бета версии
- https://github.com/SongXiaoXi/AppleIGC
  - возможно лучше версию из комментария https://github.com/SongXiaoXi/AppleIGC/pull/42#issuecomment-6977722099
  - с AppleIGC v1.9 от @SongXiaoXi - не работает Ethernet в macOS 26 при включенном AppleVTD, поэтому лучше использовать реализацию AppleIGC v1.8.2 от @dr0pmead

#### Использование кекста AppleIntelI210Ethernet.kext и SSDT-I225V.aml

Подробнее:
- https://github.com/corpnewt/ProperTree/issues/152#issuecomment-1336002994
- https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/I225-V_FIX.md#option-2-using-a-ssdt-with-corrected-header-description-obsolete
- https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/01_Adding_missing_Devices_and_enabling_Features/Intel_I225-V_Fix_(SSDT-I225V)/README.md#method-2-adding-ssdt-i225-v-obsolete
  - https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/01_Adding_missing_Devices_and_enabling_Features/Intel_I225-V_Fix_(SSDT-I225V)/AII210E.zip
  - https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/Additional_Files/I225-V/SSDT-I225V.aml.zip?raw=true
  - https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/Hardware_Support/I225-V/SSDT-I225V.aml.zip
  - https://github.com/corpnewt/ProperTree/files/10145329/AppleIntelI210Ethernet.kext.zip
  - https://github.com/corpnewt/ProperTree/files/10145334/SSDT-I225V.aml.zip

Хоть в dortania указано, что в DeviceProperties необходимо добавить путь `PciRoot(0x0)/Pci(0x1C,0x1)/Pci(0x0,0x0)`, но Hackintool показал, что к устройству Intel i225-v у меня путь другой - `PciRoot(0x0)/Pci(0x1C,0x3)/Pci(0x0,0x0)` и добавить `device-id	Data	F2150000`.

Также там часто указано про включение VT-d и исправление SSDT-DMAR, но Vt-D в биосе у меня и так включен, а таблицы DMAR я не трогал - все работает и без их исправления. Хотя решил на всякий случай и их исправить.

Также там указаны и другие способы включения сетевой карты Intel i225-v, такие как перепрошивка самой сетевой карты - https://github.com/5T33Z0/Gigabyte-Z490-Vision-G-Hackintosh-OpenCore/blob/main/I225_stock_vs_cstmfw.md или для старых macOS - FakePCIID и другое.

### Проблема - при попытке обновления macOS обновление не устанавливается после скачивания

Как написано в некоторых гайдах - на macOS 14.4+ перед установкой или обновлением macOS нужно в квирке `SecureBootModel` ставить значение `Disabled,` либо использовать iBridged.kext, либо использовать RestrictEvents.kext + revpatch=sbvmm

Подробнее:
- https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/S_System_Updates/OTA_Updates.md
- https://github.com/5T33Z0/OC-Little-Translated/blob/main/Content/W_Workarounds/macOS14.4.md
- https://github.com/dortania/OpenCore-Install-Guide/pull/473
- https://dortania.github.io/OpenCore-Install-Guide/config.plist/security.html
- https://github.com/perez987/Apple-Secure-Boot-and-Vault-with-OpenCore

Я оставил квирк `SecureBootModel` со значением `Default` и использую iBridged.kext

### Проблема - нельзя использовать обычный WhateverGreen с iBridged

Вместе с кекстом iBridged.kext - https://github.com/Carnations-Botanica/iBridged будет конфликтовать кекст WhateverGreen от acidanthera - компьютер будет запускаться с черным экраном или что-то еще (проверено лично на версии кекста v1.0.1).

Чтобы решить проблему нужно использовать WhateverGreen.kext от того же разработчика - https://github.com/Carnations-Botanica/WhateverGreen но он не оставил скомпилированных версий, поэтому я скомпилировал сам и положил тут:
- https://github.com/Carnations-Botanica/iBridged/issues/5
- https://applelife.ru/threads/novye-keksty.2979645/#post-1077891
- https://github.com/user-attachments/files/35512978/WhateverGreen-1.7.1-DEBUG.by.Carnations-Botanica.zip
- https://github.com/user-attachments/files/35512979/WhateverGreen-1.7.1-RELEASE.by.Carnations-Botanica.zip

либо использовать кекст NootRX.kext (но с ним у меня macOS не запускается):
- https://chefkiss.dev/applehax/nootrx/
- https://github.com/ChefKissInc/NootRX
- https://git.chefkiss.dev/api/packages/AppleHax/generic/NootRX/nightly/Artifacts.zip

Либо вообще не использовать ни WhateverGreen.kext, ни NootRX.kext, если видеокарта а все ее функции работают без дополнительных кекстов.

### Проблема - компьютер раз в ~1-2 часа сам просыпается на ~1 минуту и засыпает

В логе по `log show | grep "Wake reason"` были указаны пробуждения по причине `Wake reason: RTC XDCI USBW (User)`. Я начал как гуглить слова "wake rtc" и "wake xdci", так и искать их на форуме applelife и нашел упоминание моей проблемы - https://applelife.ru/goto/post?id=999735#post-999735
> Включите патч от пробуждения по RTC

и пост от @vit9696 - https://applelife.ru/goto/post?id=845803#post-845803
> По поводу просыпания от SU Wake RTC на 10.15 ночью каждые 5-15 минут, как на хаках, так и на маках. Я с этим относительно долго провозился, но пока не нашёл ничего лучше, чем просто отключить возможность просыпаться от RTC для всей операционной системы.
> Патч присутствует в примере конфигурации OpenCore - https://github.com/acidanthera/OpenCorePkg/blob/5b673aa/Docs/Sample.plist#L405-L432
> Надо найти нормальное решение этой проблемы, конечно, и зарепортить её в Apple, так что если у кого есть настоящик, можно собрать логи и создать radar. Но пока так. @Andrey1970, добавь в шапку, пожалуйста.
> 
> Историческая справка:
> - https://applelife.ru/posts/842483
> - https://applelife.ru/posts/842528
> - https://applelife.ru/posts/842541
> - https://applelife.ru/posts/842886
> 
> Для Clover так - https://applelife.ru/posts/879611

включив в конфиге патч "Disable RTC wake scheduling" - проблема со сном/пробуждением, вроде как, полностью решена.

### Проблема - macOS периодически/рандомно запускается или просыпается с черным экраном

При первоначальной настройке хакинтош я заметил, что macOS периодически запускается с черным экраном. Иногда помогает перезагрузка или несколько перезагрузок, а иногда это не помогает и система продолжает запускаться с черным экраном.

На форуме applelife нашел похожий случай и там человек писал, что решил проблему использованием SSDT-BRG0 - https://applelife.ru/threads/ustanovka-macos-sequoia-15-na-intel-pc.2979264/page-149#post-1062331 и `adgpmode=pikera` прописать в DeviceProperties указав видеокарту - https://www.youtube.com/watch?v=auqu3vL2LAE

А здесь https://applelife.ru/threads/ustanovka-macos-sequoia-15-na-intel-pc.2979264/page-163#post-1066141 тот же человек пишет, что проблема с черным экраном появилась при переходе с OpenCore 1.0.4 на 1.0.5 и вызвана она наличием кекста IntelBTPatcher.kext
и решается только откатом версии OpenCore.

Есть как минимум 3 рабочих способа решить проблему:
https://github.com/perez987/macOS-12-13-on-Z390-with-OpenCore

#### Прописать в DeviceProperties и на каждый порт назначить фреймбуфер Henbury

Подробнее - https://github.com/perez987/macOS-12-13-on-Z390-with-OpenCore#amd-rx-6600-on-ventura-with-macpro-or-imacpro-smbios

Это плохой способ, потому что с ним падают показатели производительности в GeekBench, судя по информации в описании этого способа.

#### Сделать SSDT-BRG0 поправив в нем пути под свою видеокарту

Подробнее:
- https://github.com/TylerLyczak/Unsupported-6900XT-Hackintosh-Fix
- https://github.com/acidanthera/OpenCorePkg/blob/master/Docs/AcpiSamples/Source/SSDT-BRG0.dsl
- https://www.tonymacx86.com/threads/guide-macos-13-ventura-on-z390-aorus-elite-with-rx-6600-and-opencore-0-8-6.322865/post-2345103

После использования SSDT-BRG0 путь к видеокарте (к GFX0) должен смениться с примерно такого
`/PCI0@0/PEG1@1/PEGP@0/pci-bridge/GFX0@0` на `/PCI0@0/PEG1@1/PEGP@0/BRG0@0/GFX0@0`

#### Сделать SSDT-VEGA поправив в нем пути под свою видеокарту

Подробнее:
- https://github.com/perez987/macOS-12-13-on-Z390-with-OpenCore
- https://www.tonymacx86.com/threads/guide-macos-13-ventura-on-z390-aorus-elite-with-rx-6600-and-opencore-0-8-6.322865/post-2346227

Я остановился именно на этом способе.

### Проблема - вместо названия процессора в пункте "Об этом Mac" указано слово Unknown

Для исправления слова Unknown на месте названия процессора в окне Об этом Mac необходимо использовать кекст RestrictEvents.kext и добавить в `NVRAM - Add - 4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102` следующие строки:

```
<key>revcpu</key>
<integer>1</integer>
<key>revcpuname</key>
<string>Intel Core i7-14700</string>
<key>revpatch</key>
<string>cpuname,diskread,sbvmm,pci</string>
```

а в `NVRAM - Delete - 4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102`:

```
<string>revcpu</string>
<string>revcpuname</string>
<string>revpatch</string>
```

А в секцию `PlatformInfo - Generic` в пункт ProcessorType указать значение 3841. Оно соответствует hex - 0F01 из https://github.com/acidanthera/OpenCorePkg/blob/master/Include/Apple/IndustryStandard/AppleSmBios.h 
подробнее об этом:
- https://elitemacx86.com/threads/how-to-fix-unknown-cpu-in-about-this-mac-clover-opencore.1028/
- https://github.com/corpnewt/CPU-Name
- https://olarila.com/topic/40943-how-to-fix-unknown-cpu-with-clover-on-hackintosh/
- https://www.youtube.com/watch?v=WyD2R7dltLo

### Проблема - в Windows в информации о системе/материнской платы указано "Acidanthera"

Как я понимял, загрузчик OpenCore "хочет" изначально перед всеми системами представить ваш компьютер как Apple-компьютер и, поэтому, изначально при запуске Windows из OpenCore - OpenCore предоставляет системе информацию, как-будто она запущена из под BootCamp.

Мне не нужно запускать Windows через "прослойку" BootCamp. Как мне кажется - при такой работе через "прослойку" BootCamp у Windows может не иметься доступ ко всем компонентам компьютера.

Как указано в документации OpenCore - https://dortania.github.io/docs/latest/Configuration.html

Если второй системой стоит Windows и вы не хотите, чтобы она считалась как BootCamp, то
```
UpdateSMBIOSMode = Custom
CustomSMBIOSGuid = true
```

Как показала моя первоначальная практика установки хакинтош на LGA1700 это нужно делать после того как macOS установлена. Если выставить эти параметры изначально и начать установку/переустановку macOS и после первой перезагрузки запустится OpenCore с новым пунктом "macOS Installer" в меню - этот пункт не будет полностью доходить до конца и в какой-то момент установки компьютер просто перезагрузится.
Поэтому изначально при установке macOS ставим стандартные значения:
```
UpdateSMBIOSMode = Create
CustomSMBIOSGuid = false
```

Также OpeCore вности другие изменения в загрузку Windows (и наверное Linux), подробнее об этом:
- https://chriswayg.gitbook.io/opencore-visual-beginners-guide/advanced-topics/dual-boot-options

### Проблема - иногда нужно сбрасывать NVRAM, чтобы изменения конфига применялись

Есть ситуации, когда после внесения изменений к конфиг - новые данные не применяются. У меня так было как минимум тогда, когда я настраивал работу кекстов [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm). Там в инструкциях указано, что необходимо соблюсти определенный порядок загрузки кекстов - https://github.com/retropineaple/ForbiddenItlwm/blob/main/docs/INSTALL.md#opencore-setup

Я не сразу заметил, что порядок загрузки этих кекстов важен и изначально загружал их в неправильном порядке. Потом, когда я заметил этот нюанс и изменил порядок в конфиге и запустил macOS - ничего не изменилось, Bluetooth у меня так и не начал работать.

Похоже порядок загрузки кекстов сохранился в NVRAM, потому что после запуска пункта "Reset NVRAM" в меню OpenCore решило это проблему и после этого загрузив macOS - у меня заработал Bluetooth.

Я не помню, чтобы в каких-то инструкциях было указана важность и необходимость и условия при которых нужно использовать сброс NVRAM, поэтому потенциально сбрасывать NVRAM нужно после каждого изменения конфига, а при использовании debug-версии OpenCore это (загрузка меню OpenCore) будет проиходить медленно.

---

Также после сброса NVRAM часто macOS не запускалась с первого раза. Бывало так, что из под Windows я редактивровал конфиг, потом перезапускал компьютер, сбрасывал NVRAM из меню OpenCore (при этом компьютер снова перезапускался) и после этого пытался запустить macOS - но при попытке запуска macOS даже не доходя до ввода пароля, компьютер самостоятельно перезапускался. Но при следующей попытке запуска macOS - запуск происходил без проблем.

Это очень часто вводило меня в заблуждение, потому что когда я еще не осозновал этой особенности - я думал, что macOS не запускается из-за того, что я внес некорректные (не поддерживаемые) изменения в конфиг.

### Проблема - "Reset NVRAM" не работает в OpenCore_NO_ACPI_Build

Если вы хотите, чтобы загрузчик OpenCore вообще не вносил никаких изменений в загрузку Windows или Linux, то вам необходимо использовать модифицированную версию загрузчика OpenCore - https://github.com/wjz304/OpenCore_NO_ACPI_Build

Либо использовать загрузчик Clover :)

Но когда я начал использовать OpenCore_NO_ACPI_Build я заметил, что при запуске "Reset NVRAM" из меню загрузчика - загрчзик или система намертво зависает и приходится принудительно перезапускать компьютер через кнопки на корпусе.

## Как я узнавал о новых кекстах и драйверах

Как вы могли заметить из других файлов с информацией о данном хакинтоше - я использовал много кекстов, о которых вообще ничего не сказано на dortania.

Я узнавал о них случайно разными способами:
1. В разделах "Issues" и "Pull requests" существующих проектов
   - например в репозитории [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) поддержка проекта остановилась на macOS Sonoma и кекст не обновлялся с июня 2024 года и он не работает на современных системах. Но если вы загляните в разделы "Issues" и "Pull requests", то увидите там бурное обсуждение попыток заставить работать Intel Wifi на новых версиях macOS.
     - там в "Issues" и "Pull requests" я узнал о альтернативных кекстах для работы Intel Wifi:
       - https://github.com/retropineaple/ForbiddenItlwm
       - https://github.com/laobamac/itlwm
       - https://github.com/kgp-macPro/AirportItlwm-Tahoe
       - https://github.com/Ersiter/Eric-AirportItlwm
2. Видео на Youtube-каналах, в частности спасибо ему - https://www.youtube.com/@litemint09/videos

Я попытался собрать информацию о всех этих новых кекстах в одном месте на форуме applelife - https://applelife.ru/threads/novye-keksty.2979645/

Это был довольно длительный процесс и сейчас с развитие нейросетей чуть ли не каждые пару дней выходит какой-либо новый кекст для решения какой-либо проблемы

## Как я тестировал систему

Нет какой-то общепринятой "карты" пути тестирования хакинтош-macOS и если macOS на ПК запустилась и приложения запускаются - это не значит, что все работает как надо.

Если вам важна стабильная работы системы в самых разных задачах, то и тестировать ее нужно в самых разных бенчмарках и списках всех возможных бенчмарков macOS я не нашел.

Поэтому я перерыл весь интернет и собрал свой огроменный список бенчмарков на форуме applelife - https://applelife.ru/threads/benchmarki-dlja-macos-benchmarks.2971453/

Помимо тестирования macOS в бенчмарках нужно ее протестировать и в других разнообразных случаях, таких как:
- работа сна в течении 3-4 часов
  - просыпается ли сам компьютер в этот период
  - можно ли разбудь компьютер нажав кнопку мышки или клавиши на клавиатуре или он промыпается только после нажатия кнопки на корпусе
- после пробуждения компьютера все ли оборудование работает корректно
  - я читал о случаях, когда у пользователей хакинтош macOS после пробуждения системы переставал работать Bluetooth или какое-то оборудование ПК и приходилось перезапускать компьютер
- работает ли Thunderbolt (если он есть в вашей материнской плате) и работает ли он на полную скорость
  - вероятно для этого понадобится какое-то устройство для тестирования
- работает ли 10-гигабитная сетевая карта (если он есть в вашей материнской плате) и работает ли он на полную скорость
  - вероятно для этого понадобится какое-то устройство для тестирования
- работает ли звук через HDMI или DisplayPort вашей видеокарты
  - вероятно для этого понадообится подключить телевизор или монитор с колонками к macOS

и так далее...
