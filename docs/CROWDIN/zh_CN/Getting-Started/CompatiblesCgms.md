# 兼容的CGM设备

本节简要概述了所有与**AAPS**兼容的**持续血糖监测系统（CGMs）/扫描式血糖监测系统（FGMs）**。

*提示*：如果您可以在 xDrip 应用中显示血糖数据，就可以在 **AAPS** 中选择 xDrip 作为**血糖**来源。

<!-- List of hidden pages to avoid overcrowding the table of contents -->

```{toctree}
:hidden:

../CompatibleCgms/GeneralCGMRecommendation.md
../CompatibleCgms/SmoothingBloodGlucoseData.md
../CompatibleCgms/xDrip.md
../CompatibleCgms/CgmNightscoutUpload.md
../CompatibleCgms/DexcomG6.md
../CompatibleCgms/DexcomG7.md
../CompatibleCgms/Juggluco.md
../CompatibleCgms/Libre1.md
../CompatibleCgms/Libre2.md
../CompatibleCgms/Libre2MinimalL00per.md
../CompatibleCgms/Libre3.md
../CompatibleCgms/Eversense.md
../CompatibleCgms/MM640g.md
../CompatibleCgms/PocTech.md
../CompatibleCgms/OttaiM8.md
../CompatibleCgms/SyaiTagX1.md
../CompatibleCgms/Caresens.md
```

* [一般建议](../CompatibleCgms/GeneralCGMRecommendation.md)
* [数据平滑](../CompatibleCgms/SmoothingBloodGlucoseData.md)
* [xDrip 设置](../CompatibleCgms/xDrip.md)
* [将Nightscout作为血糖来源](../CompatibleCgms/CgmNightscoutUpload.md)：虽然可以将Nightscout用作闭环胰岛素输注的血糖来源，但**并不推荐这种方法**，因为它依赖于稳定的移动数据或Wi-Fi连接。这意味着，只有当您与Nightscout站点在线连接时，您的**CGM（持续葡萄糖监测系统）**数据才会被**AAPS**接收。为了获得更可靠的设置，最好使用能从接收器（如下表所列）在本地将数据广播给 **AAPS** 的 CGM。

| CGM                                                                          | 可用的[血糖数据源](#Config-Builder-bg-source)                                                                                                         |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| [德康 G7](../CompatibleCgms/DexcomG7.md)                                       | BYODA, [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) or [Notification Reader](#DexcomG7-notification-reader) |
| [Dexcom ONE+](../CompatibleCgms/DexcomG7.md)                                 | [xDrip](../CompatibleCgms/xDrip.md), [Juggluco](../CompatibleCgms/Juggluco.md) or [Notification Reader](#DexcomG7-notification-reader)        |
| [Dexcom Stelo](../CompatibleCgms/DexcomG7.md)                                | [xDrip](../CompatibleCgms/xDrip.md) or [Notification Reader](#DexcomG7-notification-reader)                                                   |
| [Dexcom G6](../CompatibleCgms/DexcomG6.md)                                   | BYODA, [xDrip](../CompatibleCgms/xDrip.md) or [Notification Reader](#DexcomG6-notification-reader)                                            |
| [Dexcom ONE](../CompatibleCgms/DexcomG6.md)                                  | [xDrip](../CompatibleCgms/xDrip.md) or [Notification Reader](#DexcomG6-notification-reader)                                                   |
| [Libre 3/3+](../CompatibleCgms/Libre3.md)                                    | [Juggluco](../CompatibleCgms/Juggluco.md)（使用或不使用 xDrip）                                                                                       |
| [Libre 2/2+](../CompatibleCgms/Libre2.md)                                    | [xDrip](../CompatibleCgms/xDrip.md)（仅限欧盟）或 [Juggluco](../CompatibleCgms/Juggluco.md)（使用或不使用 xDrip）                                            |
| [Libre 1](../CompatibleCgms/Libre1.md)                                       | [xDrip](../CompatibleCgms/xDrip.md)（Diabox 通过 xDrip 来源发送读数）、Glimp 或 Tomato（MiaoMiao）。需要发射器                                                    |
| [Eversense](../CompatibleCgms/Eversense.md)                                  | [xDrip](../CompatibleCgms/xDrip.md)、ESEL/Eversense 修改版应用或通知读取器                                                                                |
| [Enlite (MM640G/MM630G)](../CompatibleCgms/MM640g.md)                        | [xDrip](../CompatibleCgms/xDrip.md) 或 MM640g + 600SeriesAndroidUploader 应用                                                                    |
| [PocTech](../CompatibleCgms/PocTech.md)                                      | PocTech app                                                                                                                                   |
| Glunovo                                                                      | Glunovo App                                                                                                                                   |
| Intelligo                                                                    | Intelligo App                                                                                                                                 |
| [Ottai](../CompatibleCgms/OttaiM8.md)、[Syai](../CompatibleCgms/SyaiTagX1.md) | Syai/Ottai（使用 Ottai 或 Syai Tag 应用）                                                                                                            |
| 硅基 CGM                                                                       | [Juggluco](../CompatibleCgms/Juggluco.md) 或 SI 应用（使用修改版 SI 应用或 Sibionics 应用）                                                                  |
| 三诺 (Sinocare)                                                                | Sino 应用（使用修改版 Sino 应用）                                                                                                                        |
| MicroTech（Aidex、LinX、LinX Vista、Equil G. Smart 2、Diaexpert 2）                | 微泰 CGM 应用                                                                                                                                     |
| Instara                                                                      | Instara（使用 Instara 应用）                                                                                                                        |
| [Caresens](../CompatibleCgms/Caresens.md)、Simplera、iCan、LinX、SmartGuide      | xDrip 配套应用或 [Juggluco](../CompatibleCgms/Juggluco.md)                                                                                         |
| 任何官方应用会在通知中显示血糖值的 CGM（Dexcom、Medtronic、Eversense……）                          | 通知读取器                                                                                                                                         |

(GettingStarted-TrustedBGSource)=

## 可信血糖数据源

经监管部门批准的**持续葡萄糖监测系统（CGM）**，在商用混合闭环系统中被视为可信**血糖**数据源。

为了使**AAPS**正确识别它们，发送**血糖**读数的应用必须能够提供传感器信息。

可信数据源支持**SMB**全天候输注。

**AAPS** checks the sensor named in the latest **BG** reading it received, whichever **BG** source delivered it. After you change your **BG** source, the **SMB** "always" settings appear only once the first reading from the new source has arrived.

| 传感器             |                                                                                  CGM 应用                                                                                  |
| --------------- |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Dexcom G6       |                             BYODA, xDrip (**Direct, Native**), <br/>Dexcom app ([Notification Reader](#DexcomG6-notification-reader))                              |
| 德康 G7           | BYODA, xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** without xDrip), <br/>Dexcom app ([Notification Reader](#DexcomG7-notification-reader)) |
| Dexcom ONE+     |    xDrip (**Direct, Native**), <br/>Juggluco (**xDrip broadcast** without xDrip), <br/>Dexcom app ([Notification Reader](#DexcomG7-notification-reader))     |
| Dexcom ONE      |                                 xDrip (**Direct, Native**), <br/>Dexcom app ([Notification Reader](#DexcomG6-notification-reader))                                 |
| Dexcom Stelo    |                                 xDrip (**Direct, Native**), <br/>Dexcom app ([Notification Reader](#DexcomG7-notification-reader))                                 |
| Libre 2/2+ (EU) |                                  xDrip (OOP2), <br/>Juggluco (**xDrip broadcast** without xDrip, or **Patched Libre** with xDrip)                                  |
| Libre 2/2+/3/3+ |                                                Juggluco（不使用 xDrip 时用 **xDrip broadcast**，或与 xDrip 一起使用 **Patched Libre**）                                                |
| Syai, Ottai     |                      Syai or Ottai app (**Syai/Ottai** source or **Notification Reader**), <br/>Juggluco (**xDrip broadcast** without xDrip)                       |

**Note: xDrip Companion apps, Medtronic, Eversense and all other sensors are not trusted data sources.**

```{admonition} Online BG sources are not recommended for closed looping
:class: warning
Some sources that need an internet connection can also be trusted:
- xDrip **Dexcom Share follower** (any Dexcom sensor)
- the **Nightscout** BG source (**AAPSClient**, or **AAPS** following your Nightscout site), when the uploader names one of the sensors above

These sources are **not recommended** for a closed loop. When your phone or the CGM uploader loses its connection, **AAPS** receives no **BG** readings and cannot loop. Readings also arrive late, after the delay of the cloud service. Use a CGM app that sends its readings to **AAPS** directly on the phone (as listed in the table above) whenever possible.

Other follower modes (xDrip Nightscout or Web follower, CareLink follower, Juggluco Nightscout) are never trusted.
```
