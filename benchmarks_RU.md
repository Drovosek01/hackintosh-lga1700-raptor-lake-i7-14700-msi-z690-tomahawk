# Бенчмарки

Язык: Русский | [English](./benchmarks_EN.md)

- [Бенчмарки](#бенчмарки)
  - [Предисловие](#предисловие)
  - [Заметки](#заметки)
  - [В Windows](#в-windows)
    - [Windows 11 26H2](#windows-11-26h2)
      - [GeekBench 7.1.0](#geekbench-710)
      - [NovaBench](#novabench)
      - [Passmark PerformanceTest 12.0.3](#passmark-performancetest-1203)
      - [Cinebench 2026.1.3](#cinebench-202613)
      - [AIDA64 (Memory test)](#aida64-memory-test)
      - [CrystalDiskMark 9.0.3](#crystaldiskmark-903)
      - [Unigine Heaven Benchmark 4.0](#unigine-heaven-benchmark-40)
    - [Windows 11 25H2](#windows-11-25h2)
      - [GeekBench 6.5.0](#geekbench-650)
      - [CPU-Z v2.17.0](#cpu-z-v2170)
      - [NovaBench](#novabench-1)
      - [Passmark PerformanceTest 11.0.1](#passmark-performancetest-1101)
      - [Cinebench 2024](#cinebench-2024)
      - [Cinebench R23](#cinebench-r23)
      - [AIDA64 (Memory test)](#aida64-memory-test-1)
      - [CrystalDiskMark 9.0.1](#crystaldiskmark-901)
      - [BlackmagicDesign RAW Speed Test](#blackmagicdesign-raw-speed-test)
  - [В macOS](#в-macos)
    - [macOS 26.7.3 Sequoia](#macos-2673-sequoia)
      - [GeekBench 7.1.0](#geekbench-710-1)
      - [NovaBench](#novabench-2)
      - [Passmark PerformanceTest 11.0.1](#passmark-performancetest-1101-1)
      - [Cinebench 2026.1.3](#cinebench-202613-1)
      - [AmorphousMemoryMark](#amorphousmemorymark)
      - [AmorphousDiskMark](#amorphousdiskmark)
      - [BlackmagicDesign Disk Speed Test](#blackmagicdesign-disk-speed-test)
      - [BlackmagicDesign RAW Speed Test](#blackmagicdesign-raw-speed-test-1)
      - [AJA System Test Lite](#aja-system-test-lite)
      - [Unigine Heaven 4.0](#unigine-heaven-40)
    - [macOS 15.8.3 Sequoia](#macos-1583-sequoia)
      - [GeekBench 7.1.0](#geekbench-710-2)
    - [macOS 15.7.3 Sequoia](#macos-1573-sequoia)
      - [GeekBench 6.5.0](#geekbench-650-1)
      - [NovaBench](#novabench-3)
      - [Passmark PerformanceTest 11.0.1](#passmark-performancetest-1101-2)
      - [Cinebench 2024](#cinebench-2024-1)
      - [Cinebench R23](#cinebench-r23-1)
      - [AmorphousMemoryMark](#amorphousmemorymark-1)
      - [AmorphousDiskMark](#amorphousdiskmark-1)
      - [BlackmagicDesign Disk Speed Test](#blackmagicdesign-disk-speed-test-1)
      - [Unigine](#unigine)
      - [Intel Power Gadget graphics](#intel-power-gadget-graphics)
  - [Локальные выводы](#локальные-выводы)


## Предисловие

Изначально я запускал бенчмарки в Windows 11 25H2 и при нагрузке на процессор я наблюдал, что его частота повышается до ~5.3 ГГц буквально на 2-3 секунды, а потом падает до ~2.8-3 ГГц и держится на этой отметке все оставшееся время. И это мне показалось странным, потому что процессор 10-летней давности Intel Xeon E5-2666 v3 без разблокировки турбобуста держал примерно такую же частоту при длительной нагрузке.

Поскольку у меня все предыдущие материнские платы были с "синим биосом" и без функций оверклокинга, я не знал о многих новшествах современных материнских плат с GUI. Предыдущая материнская плата в моем компьютере была на платформе x99 с китайским брендом Jginyue x99 Titanium D3.

Я погуглил такое поведение процессора под нагрузкой и наткнулся на пост, в котором человек описывает схожую с моей ситуацию - https://www.reddit.com/r/overclocking/comments/1g6xts9/i7_14700_wont_stay_at_max_mhz/

Изначально в BIOS/UEFI параметр `Overclocking -> Advanced CPU Configuration -> Long Duration Power Limit` был выставлен на "Авто" (65 ватт) и при такой настройке при длительных нагрузках частота процессора была около ~3 ГГц (хотя его максимальная частота в турбобусте - 5.4 ГГц). Получается при длительных нагрузках поддерживалась такая частота процессора, чтобы не превышать TDP в 65 ватт.

Поскольку в официальных характеристиках процессора (например на [techpowerup](https://www.techpowerup.com/cpu-specs/core-i7-14700.c3442)) заявлен максимальный TDP в 219 ватт, **я в параметре "Long Duration Power Limit" выставил значение 180 ватт**, чтобы при длительных нагрузках иметь удовлетворительную производительность, а не уровень 10-летнего процессора Intel Xeon. И с такой настройкой я работаю за компьютером и с такой настройкой проводил итоговое тестирование в бенчмарках. Никакого разгона или андервольтинга я на текущий момент не проводил.

Для оперативной памяти DDR5 я выставил максимальный XMP-профиль 6000 MHz.

Настройки видеокарты я никак не менял и биос никак не перепрошивал.


## Заметки

Во время тестирования настоятельно рекомендую выключить все сторонние программы, особенно браузеры. Я давно где-то видел примеры того, чтобы во время работы Google Chrome для его работы резервируются ресурсы графического ускорения и если вы рендерите видео ролик, например в Davinci - с просто запущенным Google Chrome в фоне, видео будет рендерится дольше.

С бенчмарками, думаю, аналогичная ситуация, но я не проверял влияние запущенных браузеров на результаты бенчмарков. Просто завершил их работу до начала тестирования.

Разумеется между выполнениями тестирования работы в однопоточном и мультипоточном режимах нужно делать паузу ~5 минут - дать процессору время остыть.


## В Windows

### Windows 11 26H2

#### GeekBench 7.1.0

- CPU: https://browser.geekbench.com/v7/cpu/1018876
- GPU AMD RX 6600 (OpenCL): https://browser.geekbench.com/v7/gpu/466277
- GPU AMD RX 6600 (Vulkan): https://browser.geekbench.com/v7/gpu/466306

#### NovaBench

https://novabench.com/result/524520eb-e08c-41a5-955b-df357587a5fe

#### Passmark PerformanceTest 12.0.3

https://www.passmark.com/baselines/V12/display.php?id=1203365338814

#### Cinebench 2026.1.3

![cinebench 2026.1.3 results](https://github.com/user-attachments/assets/34b709c8-b2cb-4e8a-966c-288153d21d18)
![cinebench 2026.1.3 results](https://github.com/user-attachments/assets/be2f8119-7e4f-4620-a639-d8683c5c2551)
![cinebench 2026.1.3 results](https://github.com/user-attachments/assets/4cb8a135-eaab-4a7e-9312-204ebbe6b223)
![cinebench 2026.1.3 results](https://github.com/user-attachments/assets/62c366df-a106-4008-b82a-5da93f1789c2)
![cinebench 2026.1.3 results](https://github.com/user-attachments/assets/3e05053f-6392-4599-808f-c68c7e3db2ca)

#### AIDA64 (Memory test)

![aida64 screenshot](https://github.com/user-attachments/assets/925411af-ba2b-4333-9de3-ee10e2c1cda1)

#### CrystalDiskMark 9.0.3

For WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)

![crystal disk mark 9 results](https://github.com/user-attachments/assets/234d5609-4924-4cc9-bc64-d1d9a936093b)

#### Unigine Heaven Benchmark 4.0

![Unigine Heaven Benchmark 4.0 results](https://github.com/user-attachments/assets/b41fdcfa-c884-4efd-9d02-8d2bca2c4004)

### Windows 11 25H2

#### GeekBench 6.5.0

Тестирование GeekBench проводилось как с запуском Windows без сторонних загрузчиков, чтобы исключить их влияние на взаимодействие с комплектующими компьютера, так и с OpenCore.

- CPU: https://browser.geekbench.com/v6/cpu/15662858, https://browser.geekbench.com/v6/cpu/15664747
- iGPU Intel UHD 770 (OpenCL): https://browser.geekbench.com/v6/compute/5434090, https://browser.geekbench.com/v6/compute/5434836
- iGPU Intel UHD 770 (Vulkan): https://browser.geekbench.com/v6/compute/5434080, https://browser.geekbench.com/v6/compute/5434846
- GPU AMD RX 6600 (OpenCL): https://browser.geekbench.com/v6/compute/5434058, https://browser.geekbench.com/v6/compute/5487150
- GPU AMD RX 6600 (Vulkan): https://browser.geekbench.com/v6/compute/5434065, https://browser.geekbench.com/v6/compute/5487163

#### CPU-Z v2.17.0

- https://valid.x86.fr/2wc61c
- https://valid.x86.fr/qr9vd5

#### NovaBench

https://novabench.com/result/8ad2358a-8891-453e-9cb1-b05974c58e4e

#### Passmark PerformanceTest 11.0.1

https://www.passmark.com/baselines/V11/display.php?id=317161134007

#### Cinebench 2024

![cinebench 2024 results](https://github.com/user-attachments/assets/ac3e8ea6-f976-40c1-b890-378fd6b01bae)

#### Cinebench R23

![cinebench R23 multi core results](https://github.com/user-attachments/assets/5e845fa0-5798-4e8a-b5a3-baa7923731de)
![cinebench R23 single core results](https://github.com/user-attachments/assets/07f43742-f1ae-41d6-9ffc-cb35f84811be)
![cinebench R23 MP ratio results](https://github.com/user-attachments/assets/39b64771-ffe2-4021-8ceb-560ff0a50081)

#### AIDA64 (Memory test)

![aida64 screenshot](https://github.com/user-attachments/assets/687a712d-51a6-4c9d-8544-b72ccf5133a3)

#### CrystalDiskMark 9.0.1

For WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)

![crystal disk mark 9 results](https://github.com/user-attachments/assets/65eb3605-8ac3-4635-a4b0-74065acf63b3)

#### BlackmagicDesign RAW Speed Test

![BlackmagicDesign RAW Speed Test results](https://github.com/user-attachments/assets/7941a299-1b4f-4dc9-9092-1f2ef8de4245)



## В macOS

- SMBIOS MacPro7,1 с CPUFriendDataProvider.kext с отредактированными FrequencyVectors на основе SMBIOS iMac20,1 от @Vandroiy на [applelife](https://applelife.ru/threads/frequencyvectors-cpufriend.1869656/page-15#post-937613). Без этого с SMBIOS MacPro7,1 частота процессора не превышала ~4.2 ГГц
- CpuTopologyRebuild.kext v2.0.2 с аргументом загрузки `ctrsmt=full`, что с Intel Core i7-14700 дает 8 ядер и 28 потоков в macOS

### macOS 26.7.3 Sequoia

#### GeekBench 7.1.0

- CPU: https://browser.geekbench.com/v7/cpu/1012133, https://browser.geekbench.com/v7/cpu/1062946
- GPU AMD RX 6600 (OpenCL): https://browser.geekbench.com/v7/gpu/463039
- GPU AMD RX 6600 (Metal): https://browser.geekbench.com/v7/gpu/463044

#### NovaBench

![NovaBench results](https://github.com/user-attachments/assets/750800a1-3d9e-4e24-a939-8d60317317aa)

#### Passmark PerformanceTest 11.0.1

https://www.passmark.com/baselines/V11/display.php?id=512998501602

#### Cinebench 2026.1.3

![cinebench 2026.1.3 results](https://github.com/user-attachments/assets/e48b28d2-2f89-4c3a-a50b-696289233bc7)
![cinebench 2026.1.3 results](https://github.com/user-attachments/assets/afd3b82c-a273-4065-920f-85c2f845f606)
![cinebench 2026.1.3 results](https://github.com/user-attachments/assets/2cf5e313-0d92-40dd-9d1e-a1e6046ea146)

#### AmorphousMemoryMark

![AmorphousMemoryMark results](https://github.com/user-attachments/assets/6608faae-5b43-4eb8-bc78-8c09e1d4b8d7)

#### AmorphousDiskMark

WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)

![AmorphousDiskMark results](https://github.com/user-attachments/assets/47f96ea4-d923-4563-b0bc-a11ff44fda32)

#### BlackmagicDesign Disk Speed Test

WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)

![BlackmagicDesign Disk Speed Test results](https://github.com/user-attachments/assets/81a7b183-b920-4ecf-8b6d-6967f1ed3cb0)

#### BlackmagicDesign RAW Speed Test

WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)

![BlackmagicDesign RAW Speed Test results](https://github.com/user-attachments/assets/f841f2e8-f30d-4fb0-98fd-e0628e5b8027)

#### AJA System Test Lite

WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)

![AJA System Test Lite results](https://github.com/user-attachments/assets/16cb86d6-0a58-4a13-a56d-0283db4ba151)

#### Unigine Heaven 4.0

![Unigine Heaven results](https://github.com/user-attachments/assets/7670c600-f340-4bce-9fb4-b3c03deaf722)

### macOS 15.8.3 Sequoia

#### GeekBench 7.1.0

- CPU: https://browser.geekbench.com/v7/cpu/1009854
- GPU AMD RX 6600 (OpenCL): https://browser.geekbench.com/v7/gpu/461931
- GPU AMD RX 6600 (Metal): https://browser.geekbench.com/v7/gpu/461941

### macOS 15.7.3 Sequoia

#### GeekBench 6.5.0

- CPU: https://browser.geekbench.com/v6/compute/5457037
- GPU AMD RX 6600 (OpenCL): https://browser.geekbench.com/v6/compute/5490287
- GPU AMD RX 6600 (Metal): https://browser.geekbench.com/v6/compute/5490299

#### NovaBench

https://novabench.com/result/a4bc9c86-80f9-44ba-bae7-02f77a67b822

#### Passmark PerformanceTest 11.0.1

https://www.passmark.com/baselines/V11/display.php?id=511039212573

#### Cinebench 2024

![cinebench 2024 results](https://github.com/user-attachments/assets/fb35c6c4-6fba-41a5-95ed-d2271566169d)

#### Cinebench R23

![cinebench r23 single core results](https://github.com/user-attachments/assets/7fd287cc-56d4-43d6-9ed7-876a14de87ab)
![cinebench r23 multi core results](https://github.com/user-attachments/assets/1ad94eb9-2262-4add-99c7-f058e99dd0bc)
![cinebench r23 MP ratio results](https://github.com/user-attachments/assets/4d125f0e-6fab-4bce-92c5-b17233fbf67e)

#### AmorphousMemoryMark

![AmorphousMemoryMark results](https://github.com/user-attachments/assets/17696de0-3768-48ac-bd26-dab7b3ebb625)

#### AmorphousDiskMark

WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)

![AmorphousDiskMark results](https://github.com/user-attachments/assets/aee7c389-3c47-4871-a388-6b63a52f1b4e)

#### BlackmagicDesign Disk Speed Test

WD Black SN850 1TB - SSD NVMe (WDS100T1X0E-00AFY0)

![BlackmagicDesign Disk Speed Test results](https://github.com/user-attachments/assets/adf14458-aad9-4c23-abff-723cba386ce9)

#### Unigine

Valley 1.0

![Unigine Valley results](https://github.com/user-attachments/assets/23282a02-341b-4100-9f70-173e4753534a)

Heaven 4.0

![Unigine Heaven results](https://github.com/user-attachments/assets/58270068-269b-4e7b-93bb-b8bad80c946b)

#### Intel Power Gadget graphics

![Intel Power Gadget graphic 1](https://github.com/user-attachments/assets/e9d649df-b93a-4149-aa73-55b56db15615)
![Intel Power Gadget graphic 2](https://github.com/user-attachments/assets/aad4247e-f53a-4dfa-b9e2-084e57c9a70a)



## Локальные выводы

Изменение параметра "Long Duration Power Limit" в BIOS/UEFI на моем компьютере с 65 ватт на 180 ватт стоит учитывать и помнить, при сравнении моих результатов с результатами из интернета.

Например на сайте [notebookcheck.net на странице с i7-14700](https://www.notebookcheck.net/Intel-Core-i7-14700-Processor-Benchmarks-and-Specs.930220.0.html) результаты Geekbench 6.5 - Geekbench 6.5 Multi-Core - 14072 points, а мои результаты ~20000 points. То есть их параметр такой же, как при "Long Duration Power Limit" установленном на 65 ватт.

Получается с установкой параметра "Long Duration Power Limit" на 180 ватт, результаты работы моего процессора в бенчмарках примерно такие же, как у K-версии (с разблокированным множителем).

---

Взаимодействие с накопителями и памятью в macOS заметно медленнее, чем в Windows, но не сильно.
В хакинтоше на платформе x99, кстати, ситуация была такая же.

---

macOS, похоже, "любит прогревать оборудование", потому что при нагрузке видеокарты в Unigine температура RX 6600 по датчикам в приложении Stats доходила до 83 градусов по Цельсия, а вентиляторы на видеокарте при этом крутились всего лишь на 33% от максимальной мощности (по показателям в том же приложении Stats).

Не знаю нормально ли это, но мне кажется это не нормальным и по хорошему нужно будет отредактировать кривую работы кулера видеокарты в соответствии с нагревом.

---

Судя по результатам тестов - видеокарта в macOS работает менее производительней, чем в Windows. На форуме applelife пишут, что разница в результатах в синтетических тестах видеокарты в macOS и Windows - это нормально.

Я спросил бесплатную нейронку от Google: `Разница в 20 000 баллов в тесте OpenCL для AMD Radeon RX 6600 между macOS и Windows является нормой, а не признаком неисправности или неправильной настройки хакинтоша`. Он ответил:

Основные причины такого падения производительности:
- Устаревший и неоптимизированный OpenCL в macOS. Apple официально объявила API OpenCL устаревшим (deprecated) ещё в macOS 10.14 Mojave в пользу собственного Metal. Драйверы AMD в macOS не получают оптимизаций под OpenCL, из-за чего в синтетических тестах карты теряют около 25–35% баллов по сравнению с Windows.
- Особенности работы с RDNA 2 (Navi 23). Поддержка серии RX 6000 появилась в macOS достаточно поздно, и драйверы AMDRadeonX6000 написаны с упором исключительно на Metal. Реализация OpenCL в них работает как программная прослойка с высокими накладными расходами.
- Разница в лимитах питания (PowerPlay). В Windows драйвер Adrenalin агрессивнее управляет бустом частот под кратковременной нагрузкой в бенчмарках. В macOS карта работает по более консервативным таблицам питания, зашитым в VBIOS или драйвер.
