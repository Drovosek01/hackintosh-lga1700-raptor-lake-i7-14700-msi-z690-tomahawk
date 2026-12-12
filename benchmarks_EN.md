# Benchmarks

Language: [Русский](./benchmarks_RU.md) | English

- [Benchmarks](#benchmarks)
  - [Foreword](#foreword)
  - [Notes](#notes)
  - [In Windows](#in-windows)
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
  - [In macOS](#in-macos)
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
  - [Local Conclusions](#local-conclusions)


## Foreword

Initially, I ran benchmarks in Windows 11 25H2, and under CPU load, I noticed its clock speed boosting up to ~5.3 GHz for literally 2–3 seconds before dropping to ~2.8–3 GHz and staying at that mark for the remaining time. This seemed strange to me because a 10-year-old Intel Xeon E5-2666 v3 processor without the Turbo Boost unlock maintained roughly the same frequency under sustained load.

Since all my previous motherboards had a legacy "blue BIOS" and lacked overclocking features, I wasn't aware of many of the innovations in modern motherboards with a GUI. The previous motherboard in my PC was on the X99 platform from the Chinese brand Jginyue X99 Titanium D3.

I googled this CPU behavior under load and came across a post where someone described a situation similar to mine - https://www.reddit.com/r/overclocking/comments/1g6xts9/i7_14700_wont_stay_at_max_mhz/

Initially, in the BIOS/UEFI, the `Overclocking -> Advanced CPU Configuration -> Long Duration Power Limit` parameter was set to "Auto" (65 watts). With this setting, the CPU frequency under sustained loads was around ~3 GHz (even though its maximum Turbo Boost frequency is 5.4 GHz). It turns out that under sustained loads, the CPU maintained a frequency low enough not to exceed the 65-watt TDP.

Since the official CPU specifications (for example, on [techpowerup](https://www.techpowerup.com/cpu-specs/core-i7-14700.c3442)) state a maximum TDP of 219 watts, **I set the "Long Duration Power Limit" parameter to 180 watts** so that under sustained loads I would get satisfactory performance rather than the level of a 10-year-old Intel Xeon processor. This is the setting I use for daily work on the PC, and it is the setting I used for the final benchmark testing. I have not done any overclocking or undervolting at this time.

For the DDR5 RAM, I enabled the maximum XMP profile of 6000 MHz.

I did not change any GPU settings and did not flash the BIOS.


## Notes

During testing, I strongly recommend closing all third-party programs, especially browsers. A while ago, I saw examples showing that while Google Chrome is running, it reserves hardware acceleration resources, and if you render a video—for instance, in DaVinci Resolve—with Google Chrome simply running in the background, the video will take longer to render.

I think the situation is similar with benchmarks, though I haven't tested the impact of running browsers on benchmark scores. I simply closed them before starting the tests.

Of course, between running single-core and multi-core tests, you should take a ~5-minute break to give the processor time to cool down.


## In Windows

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

GeekBench testing was conducted both by booting Windows without third-party bootloaders (to rule out their impact on hardware interaction) and with OpenCore.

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



## In macOS

- SMBIOS MacPro7,1 with CPUFriendDataProvider.kext using edited FrequencyVectors based on SMBIOS iMac20,1 by @Vandroiy on [applelife](https://applelife.ru/threads/frequencyvectors-cpufriend.1869656/page-15#post-937613). Without this, the CPU clock speed with SMBIOS MacPro7,1 did not exceed ~4.2 GHz
- CpuTopologyRebuild.kext v2.0.2 with the `ctrsmt=full` boot argument, which gives 8 cores and 28 threads in macOS with the Intel Core i7-14700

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



## Local Conclusions

Changing the "Long Duration Power Limit" parameter in BIOS/UEFI on my PC from 65 watts to 180 watts should be taken into account and kept in mind when comparing my results with those found online.

For example, on [notebookcheck.net on the i7-14700 page](https://www.notebookcheck.net/Intel-Core-i7-14700-Processor-Benchmarks-and-Specs.930220.0.html), the Geekbench 6.5 Multi-Core score is 14,072 points, whereas my results are ~20,000 points. That means their test setup matches having the "Long Duration Power Limit" set to 65 watts.

It turns out that by setting the "Long Duration Power Limit" parameter to 180 watts, my processor's benchmark results are roughly on par with the K-version (with an unlocked multiplier).

---

Storage and memory performance in macOS is noticeably slower than in Windows, though not by much.
On my X99 Hackintosh, by the way, the situation was the same.

---

macOS seems to "like running hardware hot," because under GPU load in Unigine, the RX 6600 temperature according to sensors in the Stats app reached 83 degrees Celsius, while the GPU fans were spinning at only 33% of their maximum speed (according to the readings in the same Stats app).

I don't know if this is normal, but to me it seems abnormal, and ideally, the GPU fan curve should be adjusted to match the heat output.

---

Judging by the test results, the graphics card performs worse in macOS than in Windows. Users on the applelife forum say that a difference in synthetic GPU benchmark scores between macOS and Windows is normal.

I asked Google's free AI: `Is a 20,000-point difference in the OpenCL test for the AMD Radeon RX 6600 between macOS and Windows normal, and not a sign of a defect or an improperly configured Hackintosh?` It replied:

The main reasons for this performance drop are:
- Outdated and unoptimized OpenCL in macOS. Apple officially deprecated the OpenCL API back in macOS 10.14 Mojave in favor of its proprietary Metal API. AMD drivers in macOS do not receive OpenCL optimizations, causing cards to lose around 25–35% of their points in synthetic tests compared to Windows.
- Specifics of working with RDNA 2 (Navi 23). Support for the RX 6000 series arrived in macOS fairly late, and the AMDRadeonX6000 drivers were written with a focus exclusively on Metal. The OpenCL implementation in them works as a software layer with high overhead.
- Differences in power limits (PowerPlay). In Windows, the Adrenalin driver manages clock boosts more aggressively under short-term benchmark loads. In macOS, the card operates according to more conservative power tables hardcoded in the VBIOS or driver.
