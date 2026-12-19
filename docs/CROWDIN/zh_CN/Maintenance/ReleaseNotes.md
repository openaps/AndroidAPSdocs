
# 发布说明

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

要更新到新版本，请按照[更新手册](UpdateToNewVersion.md)中的说明操作。故障排除部分也涵盖了在**AAPS**更新手册页面上更新时遇到的最常见问题。

```{admonition} Upgrading from AAPS v3?
:class: tip
有关值得注意的行为变化（已移动、已重命名或已删除的功能），请参见 [AAPS v4 的变化](V4Changes.md)。
```

当有新的更新可用时，您会收到类似这样的通知：

![Update info](../images/AAPS_LoopDisable90days.png)

如果在到期日之前未更新，**AAPS**将切换至开环模式。

有关 AAPS 各版本的终止日期，请参见[版本终止日期](EndOfLife.md)。

**不要忽略该通知。**新版本的 **AAPS** 提供重要的安全修复。因此，每位 **AAPS** 用户都必须尽快更新到最新版本。这是为了努力提高每位 **AAPS** 用户和 DIY 社区的安全。感谢您的理解。

(maintenance-android-version-aaps-version)=

## Android版本与AAPS版本

如果您的智能手机使用的 Android 版本低于 Android 12，您将无法使用 AAPS v3.4 及更高版本，因为它至少需要 Android 12。

为允许旧版Android用户继续使用旧版AAPS，我们推送了仅修改版本验证的新版本，不包含其他改进。不包含其他改进。

在下表中找到您的 Android 版本，并使用对应的 **AAPS** 版本。代码从 <https://github.com/nightscout/AndroidAPS> 下载，使用表中所示的分支。

| 您的 Android 版本     | 应使用的 AAPS 版本 | 要下载的分支                                                           |
| ----------------- | ------------ | ---------------------------------------------------------------- |
| Android 12 and up | 最新版本         | [master](https://github.com/nightscout/AndroidAPS)（默认）           |
| Android 11        | **3.3.2.1**  | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1) |
| Android 9、10      | **3.2.0.4**  | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4) |
| Android 8         | **2.8.2.1**  | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1) |
| Android 7         | **2.6.2**    | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)     |

## WearOS版本

- AAPS 需要 WearOS 3.0、3.2 或 3.5（Android 11，API 级别 30）或更新版本。不支持 WearOS 2 手表。

```{tip}
WearOS 5（API级别34，基于Android 14）存在[限制](#BuildingAapsWearOs-WearOS5)。
```

带标题的版本是每个 Android 版本的最新版本（参见上表）。其他版本排在它们之间，附有说明，或附有指向 GitHub 上说明的链接。

(latestrelease)=

(version402)=

## Version 4.0.2

Release date: XX-12-2026

4.0.2 changes how the main phone uses Nightscout. Please read [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only) before you update.

4.0.2 needs **Nightscout 15.0.9** or newer. Please update Nightscout first, see [Food is shared through Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
The main phone no longer takes treatments, temp targets, profile changes or running mode changes that were entered on the Nightscout website or in other apps. To make changes from another phone, use a paired [AAPSClient](../RemoteFeatures/ClientMasterControl.md) and turn on **Allow client control** on the main phone.
```

**Changed**

- Nightscout @MilosKozak:
  - The main phone always uploads all its data, BG included. The settings for upload, for receiving data from Nightscout and for websockets are removed ([Preferences](#Preferences-nsclient-synchronization))
  - The main phone takes from Nightscout only BG (when Nightscout is the BG source), the food list and the data of a Full sync. What was called hardened mode is now always on ([What the master takes from Nightscout](#client-master-control-hardened-mode))
  - **Allow client control** is off by default, also in Simple Mode. It is in **Manage → Authorized clients** and in the NSClient settings. A main phone with paired clients keeps it on
  - The main phone keeps a websocket open only while client control is on or Nightscout is the BG source; otherwise it checks Nightscout every 5 minutes
  - Full sync takes only the data that an AAPS master wrote. The file `full_sync_all` in `AAPS/extra` makes one Full sync take everything ([Troubleshooting NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - A notification explains the change once after the update, on the main phone and on AAPSClient
  - Nightscout 15.0.9 or newer is necessary. With an older Nightscout, AAPS shows a notice ([Food is shared through Nightscout](#v4changes-food-sync))
- Food @MilosKozak:
  - A food that is added or changed in Nightscout comes to AAPS without a Full sync (#5675)
  - The main phone uploads its food changes to Nightscout. A paired AAPSClient with the role Caregiver changes food through the main phone ([Food is shared through Nightscout](#v4changes-food-sync))
- [Scenes](../DailyLifeWithAaps/Scenes.md): the profile percentage of a running scene moves in steps of 5 @MilosKozak

**贡献者**

@MilosKozak

Full changelog: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Version 4.0.1

Release date: 30-11-2026

4.0.1 is mostly a fix release for 4.0.0. Please update.

**New**

- [Main screen](#the-homescreen): a calmer design. BG stays at the top, basal, SMBs and treatments are drawn on the BG graph, quieter lines and a dotted grid @MilosKozak
- [Global search](../DailyLifeWithAaps/GlobalSearch.md): recent searches, each can be deleted @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (outside the US) through the Notification Reader @BernhardRo
- xDrip: the Libre 3 source is recognized as Libre 3 @ahaarrestad
- [Statistics](../Maintenance/Reviewing.md): eA1c and GMI also in mmol/mol; PGR uses the formula of the paper @MilosKozak
- Pumps: a pump that does not answer any more can be removed @MilosKozak
- DanaR: low reservoir option @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Prime/Fill is back @MilosKozak
- [Scenes](../DailyLifeWithAaps/Scenes.md): temp target in the Sleep template @MilosKozak
- Language: Hebrew added @MilosKozak

**Fixes**

- Pumps @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: a bolus, temp basal or extended bolus whose answer was lost is checked on the pump, and a stopped bolus counts only what was given
  - Dana RS/i: pairing no longer fails on an old bond or a second pump check answer
  - Omnipod DASH: a bolus of 16.15 U is no longer refused
  - Profile write: a write the pump did not do is not reported as done
  - [Insulin change](../AdvancedOptions/InsulinConcentration.md): alarm, and no doses, until the pump has the new concentration
  - Combo: every pump error lockout ends after its timeout
- [Carelevo](../CompatiblePumps/CareLevo.md): the insulin fill guide uses 1 mL, as in the official app @Kisu-Choi
- Loop and calculation @MilosKozak:
  - [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md): a TDD of 0 no longer stops the loop
  - An error in a graph step or in the AMA log no longer skips the loop run
  - AutoISF: the SMB delivery ratio BG range is shown in the profile unit
  - Autotune: fixes for extended boluses, days with no glucose, and ISF points with no insulin acting
- Nightscout and clients @MilosKozak:
  - One bad treatment no longer stops the sync, and "no end" durations stay
  - A space in the Nightscout address no longer crashes the app
  - An upgraded AAPSClient keeps the DIA of its records
  - A client that stopped uploading no longer shows its last battery level
  - The reservoir can be "unknown", instead of 0, on Nightscout, the watch and in automation
- Protection and settings @MilosKozak:
  - One prompt for all requests, the master password always works, fingerprint is asked again when the system stopped it
  - Settings store: safer writes and Keystore handling
  - Switching a plugin asks for the settings password, also from search (see [Configuration](../SettingUpAaps/ConfigBuilder.md))
  - SMS Communicator stays enabled after an upgrade from 3.x
  - Import: the insulin of a 3.x backup is added to the insulin list
- Notifications: the sound stops when an urgent alarm without actions is swiped away @jbr7rr
- Automation: a new glucose condition starts at the lowest value, and a pick in the trigger editor is shown at once @sashasochka @olorinmaia
- Graphs: the graphs below BG follow the BG zoom also with little history @olorinmaia; the newest reading is no longer missing @MilosKozak
- Site picker: the location names are translated @olorinmaia
- Main screen: status level colours, input buttons with scrolling, Samsung Now bar text @premnirmal
- No white flash between screens @mcnelson
- NS food: a decimal value no longer loses the whole food list @Philoul
- Right-to-left languages: graphs stay left to right, the delta keeps its sign in front @MilosKozak
- BG values are rounded, not truncated @MilosKozak
- Many smaller fixes on the screens: short windows, long names, landscape, light theme @MilosKozak
- Translations: thanks to all translators on Crowdin

**贡献者**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Full changelog: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**版本 4.0.0**

发布日期：2026年10月31日

**新功能**

- 新的用户界面：手机应用使用 Jetpack Compose 重新构建 @MilosKozak
- [全局搜索](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Kotlin Multiplatform 迁移，适用于 Windows、Mac、Linux 桌面和 iOS 的客户端 @MilosKozak
- [情景](../DailyLifeWithAaps/Scenes.md)：保存一组操作并一起运行 @MilosKozak
- [主机 ↔ 客户端控制](../RemoteFeatures/ClientMasterControl.md)：从客户端手机向主机发送指令 @MilosKozak
  - [客户端角色](#client-master-control-roles)：为每个客户端设置只读、餐食、照护者或管理员 @MilosKozak
  - [强化模式](#client-master-control-hardened-mode)：开启客户端控制后，主机只接受来自已配对客户端的更改 @MilosKozak
  - 使用二维码配对（同时在客户端上设置 Nightscout），或使用 PIN 码配对；配对密钥在配对后立即更换 @MilosKozak
  - 每个客户端使用[自己的 Nightscout 令牌](#client-master-control-own-token)，只具有客户端所需的权限 @MilosKozak
- 在泵、向导和配置文件中支持[胰岛素浓度](../AdvancedOptions/InsulinConcentration.md)（U200、U500） @Philoul @MilosKozak
- 胰岛素管理：胰岛素目录、昵称，以及在配置文件和向导中选择胰岛素 @Philoul
- 校准插件 @MilosKozak
- [平滑](../CompatibleCgms/SmoothingBloodGlucoseData.md)：无迹卡尔曼滤波器（UKF） @piecycle
- 新的[自动化动作](#automations-automation-action)：**更改平滑** @olorinmaia，以及**运行**、**开启**或**禁用**情景 @MilosKozak
- [部位轮换](#Aapsscreens-site-rotation)：记录并轮换输注部位 @Philoul @MilosKozak
- 重写 [Autotune](../AdvancedOptions/Autotune.md) @Philoul
- 新的[小部件](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- 无障碍：手机应用可与屏幕阅读器配合使用，包括有名称的控件、朗读状态、图表描述以及便于快速浏览的标题 @MilosKozak
- [设置导入](../Maintenance/ExportImportSettings.md)：可以保留泵设置 @MilosKozak
- 常驻通知使用 Android 实时更新（live updates），支持 Samsung Now bar，并显示增量 @premnirmal
- 血糖图表：在主界面的每个图表上[长按](#aaps-screens-graph-press-and-hold)，即可查看某个读数处的数值 @t1dude @olorinmaia
- 性能改进 @MilosKozak
- 大剂量向导中的自动扩展碳水（eCarbs） @MilosKozak

**新设备**

- **CareLevo**：新的[泵驱动程序](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**：新增支持 @MilosKozak
- **Instara**：新的 CGM 血糖来源 @leohunt

**泵驱动程序改进**

- 重新构建了 Insight、Medtronic、Medtrum、Omnipod、Dana、Diaconn 和 Equil 的泵概览界面 @MilosKozak
- **Omnipod DASH**：PDM 风格的 Ref 代码和易读的故障描述，漂移补偿始终开启，更好的大剂量类型报告 @nl-ruud
- **Omnipod**：Dash 和 Eros 的硬性截止时间 @mcnelson
- **DanaR, RS**：用于测试的泵模拟器 @MilosKozak
- **Equil**：用于测试的泵模拟器 @MilosKozak
- 许多泵和闭环修复 @MilosKozak 及其他人

**Wear OS**

- [手表应用](../WearOS/WearOsSmartwatch.md)使用 Compose 重新构建，新的卡片和小工具，在 Wear OS 6+ 上自动安装表盘（Watch Face Push） @olorinmaia @Philoul
- CustomWatchface 现已可用于 WearOS 6.0（GW7、GW8、GW9...），使用专用的 WFF 表盘 @Philoul @olorinmaia
- CustomWatchface 现在可以包含 5 个可自定义的小工具位置（新功能仅适用于较旧的手表） @Philoul
- 新的[基于 AAPS 小工具的 WFF 表盘](#wearos-complications-watchface-setup) @olorinmaia
- 修正了大剂量向导和快速向导的结果 @olorinmaia
- 主菜单中新增血糖图表和运行模式界面 @olorinmaia
- 大剂量向导：新增[餐食类型](#WearOsSmartwatch-wizard-meal-type)页面，像手机向导一样分配碳水化合物；新增[碳水时间](#WearOsSmartwatch-wizard-carb-time)，并在手表上提供*吃饭时间*提醒 @olorinmaia
- [手表上的手机警报](#WearOsSmartwatch-phone-alarms)：手表显示警报，并提供“静音”和“静音 5 分” @olorinmaia

**构建**

- 用于标签/分支构建的 CI 工作流，JDK 版本映射 @Angus-repo

**贡献者**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

完整更新日志：<https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## 版本 3.4.2.6

- Equil：提高稳定性 @MilosKozak

---

(version3425)=

**版本 3.4.2.5**

- Equil：修复竞态条件 @MilosKozak

---

(version3424)=

**版本 3.4.2.4**

- Equil 修复 @MilosKozak
- NS 配置文件同步修复 @MilosKozak

---

(version3423)=

**版本 3.4.2.3**

- Dash：解决时间漂移问题 @nl-ruud
- NSClientV3：修复重新连接后的数据缺口 @MilosKozak
- 自动化：修复反序列化 @MilosKozak
- Equil：修复电池报告 @MilosKozak
- 清理工作流 @vanelsberg
- Equil：改进错误恢复 @MilosKozak
- DanaRS：修复国内版泵的通讯 @MilosKozak
- Insight：修复 TBR 同步 @MilosKozak
- Dash：修复激活错误 @nl-ruud

---

(version3422)=

**版本 3.4.2.2**

- 修复 Equil 和 Medtronic 的问题
- 提高 Medtrum 的安全性

---

(version3421)=

**版本 3.4.2.1**

- Equil：修复配对和进度对话框 @MilosKozak

---

(version3420)=

**版本 3.4.2.0**

发布日期：2026年4月2日

- Equil：修复不同型号的阻力问题 @hhfcvmars
- Tidepool：修复会话 @MilosKozak
- Medtrum：通过防止重复充盈修复激活流程 @MilosKozak
- COB：修复 COB 计算（涉及一种危险的边界情况） @MilosKozak

---

(version3410)=

**版本 3.4.1.0**

发布日期：2026年3月8日

**核心**

- 修复夏令时（DST）处理 @MilosKozak
- 改进并统一正常目标的识别（mgdl > 99，mmol > 5.5） @MilosKozak
- 短信：用 PIN 码保护 RESTART @MilosKozak
- 维护：选择了错误的目录时发出警告 @MilosKozak

**泵驱动程序改进**

- **Omnipod DASH**：把 BLE 驱动代码重构到 omnipod/common 模块 @jwoglom
- **Omnipod DASH**：尝试修复连接状态 @MilosKozak
- **Omnipod**：激活 Pod 前验证配置文件，以免浪费 Pod（#4534） @brianV
- **Medtronic**：修复设置对话框中显示相同编码类型的问题 @mifi100
- **Medtronic**：准备泵的通用类（为 Tandem 做准备） @andy-rozman
- **RileyLink**：编码修复（#4519） @mifi100
- **Equil**：通过序列号前缀扩大胰岛素泵的兼容范围（#4510） @hhfcvmars
- **Equil**：添加日志记录 @MilosKozak
- **Diaconn G8**：修复日志同步错误，并新增对固件 3.58+ 的支持 @miyeongkim
- **Diaconn**：修复 TBR 持续时间的单位换算 @miyeongkim
- **Diaconn**：使用 commandQueue.loadEvents() 进行历史同步 @miyeongkim
- 允许在闭环暂停但泵可用时输注胰岛素 @cschuijt

**云 / 备份**

- 新增备份到 Google Drive @Angus-repo
- 云存储错误状态变化时通知界面 @Angus-repo
- 允许同时使用本地存储和云存储 @Angus-repo

**Tidepool**

- 改进 Tidepool OAuth2 迁移 @MilosKozak
- 修复 Tidepool 无限期处于 BLOCKED 状态的问题，修复拒绝空 SSID 的问题 @michaeln-synapse

**NSClient**

- NSCv3：改进重新连接 @MilosKozak

**Wear OS**

- 如果计算中使用了 IOB，则在向导结果中显示新的 IOB @olorinmaia
- 修复 Wear 上大剂量进度（BolusProgress）的总量显示 @Philoul

**用户界面**

- 改进部位轮换的 ic_none 图标 @Philoul
- 修复“管理泵部位轮换”设置没有生效的问题 @samfundev

**贡献者**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**版本 3.4.0.0**

发布日期：2025年12月31日

**升级前：**

* 此版本需要 Google Android 12.0 或更高版本。尝试更新之前，请先检查您的手机版本。
* 请更新到最新的 Android Studio，或者最好使用浏览器构建。

**新功能**

* 运行模式 @MilosKozak
  * 在治疗标签页中显示[闭环状态历史](#AapsScreens-running-mode)
  * 显示并允许[从 AAPSClient 更改闭环状态](#RemoteControl_aapsclient)。<br>注意：需要启用设置[NSClient > 同步 > 从 Nightscout（NS）接收运行模式](#Preferences-nsclient-synchronization)
* [新的 CGM](../Getting-Started/CompatiblesCgms.md)：Glunovo、Intelligo、Sinocare
* 支持[部位轮换](#Aapsscreens-site-rotation) @Philoul
* 新的[自动化动作](#automations-automation-action)：启用或禁用 SMB @MilosKozak
* Syai CGM 是[可信来源](#GettingStarted-TrustedBGSource)，并支持高级过滤 @MilosKozak

**Wear OS 改进**

* 大幅降低电池消耗 @MilosKozak
* 界面改进和修复 @olorinmaia
* 几乎完全重写了代码，以适配当前版本的库（以前是 WearOS 2） @MilosKozak
* 2 个用于扩展数据的新小工具 @Philoul
* 迁移到使用 DataStore 的新式小工具提供程序 @MilosKozak

**内存泄漏修复**

* 修复了代码中的内存泄漏 @MilosKozak
* 新增 LeakCanary，将内存泄漏报告到 Firebase Crashlytics @MilosKozak

**泵驱动程序改进**

* **DanaI**：修复断开连接的问题 @MilosKozak
* **RileyLink**：通过尽量减少延迟加快通讯 @mifi100
* **Medtrum**：新增贴片激活时间和使用时间显示 @vanelsberg，修复密码大写问题 @MilosKozak
* **Combo**：修复测试中的竞态条件 @MilosKozak @dv1
* **Equil**：优化连接，降低电池消耗 @MilosKozak

**Nightscout 同步**

* 改进 NS 故障时的去重 @MilosKozak

**UI/UX 改进**

* 多项改进 @MilosKozak @Philoul @olorinmaia

**自动化**

* 新的 SMB 控制动作：通过自动化启用/禁用 SMB @MilosKozak

**测试**

* 为 Equil、Eopatch、Dana 和 Medtronic 泵新增全面的单元测试 @MilosKozak
* 提高了多个模块的测试稳定性和覆盖率 @MilosKozak

**Tidepool**

* Tidepool OAUTH2（支持新的 Tidepool 认证方式） @MilosKozak

---

(version3321)=

## Version 3.3.2.1

发布日期：2025年8月13日

- 修复了 Android 16 上 Omnipod 的蓝牙连接
- CI 流程（浏览器构建）
- 修复 mmol-mgdl 转换
- 修复了某些时区中对话框里时间选择错误的问题
- 修复简单模式下读取设置项（keys）的问题
- 修复手表上预测缺失的问题
- 改进配置构建器
- 改进 NSCv3 完全同步

---

(version3300)=

**版本 3.3.2.0**

发布日期：2025年3月27日

**如何升级**

* 需使用[Android Studio "Meerkat"版本](#Building-APK-recommended-specification-of-computer-for-building-apk-file)或更高。若已构建过3.3.x版本，需升级Android Studio。

(version-enforcement)=

**从此版本开始，通知和版本强制已简化并放宽，工作方式如下：**

*  设备离线时（无网络连接）不会过期，即取消60天和90天的宽限期。
*  过期后强制进入LGS模式
*  减少通知频率：
   - 剩余28天以上：每7天提醒
   - 剩余14-27天：每3天提醒
   - 剩余不足14天：每天提醒
   - 通知将在中午后生成，避免夜间打扰
* 仅保留两种通知类型：
   - 新版本可用（不影响AAPS运行）
   - 应用即将/已过期（未过期时不影响AAPS运行，过期后进入LGS模式）

**新功能**

* SMS RESTART命令 @MilosKozak
* 手表上的配置文件切换参数 @olorinmaia
* AAPS V2表盘暗色模式 @olorinmaia
* G7数据传输改进 @olorinmaia
* 小部件配置 @MilosKozak
* 单选按钮UI优化 @olorinmaia
* 自动化：通过地图选择位置 @MilosKozak
* 主屏幕显示版本号 @MilosKozak
* 强制使用现有的 git 系统进行编译（不能下载 zip）
* 主界面显示版本 @MilosKozak
* Tidepool上传优化 @ConstantinMatheis

**问题修复**

* Dash解绑修复 @Andreas
* Garmin修复 @robertbuessow @suside
* 对话框IOB显示修复 @olorinmaia
* 目标拼写与验证改进 @MilosKozak
* 模拟TBR渲染修复 @MilosKozak
* 安全绕过修复 @tdrkDev

---

**版本 3.3.1.3**

发布日期：2025年1月21日

**问题修复**

* Dash：绑定改为可选（默认关闭）@MilosKozak
* Equil：修复 10 U 以上的大剂量，改进警报 @EquilHack
* Garmin：手表功能改进 @swissalpine
* 手表功能优化 @olorinmaia
* 通过手表控制闭环状态 @tdrkDev
* 稳定性提升

*  **可能需要重新[设置身份验证器](#sms-commands-authenticator-setup)。**

---

**版本 3.3.1.2**

发布日期：2025年1月15日

**如何升级**

* 构建此版本需要[Android Studio "Ladybug Feature Drop"版本](#Building-APK-recommended-specification-of-computer-for-building-apk-file)或更高。**这与普通的“Ladybug”版本不同。** 如果您已构建过3.3.x版本，需要再次升级Android Studio。

**问题修复**

* Dash：在Android 15+使用绑定
* 恢复主界面上的 Dexcom 按钮
* Equil：允许移除故障泵
* 当DynISF 调整系数为零时提示
* NSCv3：解决时间不同步设备的Websocket通讯
* 短信指令：修复一次性密码。**可能需要重新[设置身份验证器](#sms-commands-authenticator-setup)。**
* 修复部分首选项无法再编辑的问题。
* 修复虚拟泵的主密码重置
* 修复大设置备份文件的导入

---

**版本 3.3.1.0**

发布日期：2025年1月6日

**UI变更**

* [为AAPSClient和AAPSClient2添加区分颜色](#RemoteControl_aapsclient) @MilosKozak
* 优化用户操作布局与图标

**其他功能**

* 新增自动化触发条件：[步数统计](#screen-heart-rate-steps) @Roman Rihter
* NSCv3 完全同步时允许接收所有数据（包括以前未同步的数据，例如 TBR） @MilosKozak
* NSClient v3：使通告功能可用（_即_从 AAPSClient 发送到 AAPS） @MilosKozak

**技术调整与修复**

* 修复Insight崩溃 @philoul
* 修复Nightscout中过多deviceStatus条目生成 @MilosKozak
* 修复碳水吸收计算 @MilosKozak
* 修复单选按钮与复选框颜色 @MilosKozak
* 修复DynISF百分比迁移错误 @MilosKozak
* 解决DynISF通知错位问题 @MilosKozak
* 修复表盘显示问题 @philoul

---

**版本 3.3.0.0**

发布日期：2024年12月29日

**主要功能**

* **[动态 ISF](../DailyLifeWithAaps/DynamicISF.md)**功能不再是单独的插件，而是作为 [OpenAPS SMB](#Config-Builder-aps) 插件的一个选项，其行为也有一些变化：
  * **配置文件切换**和**配置文件百分比**现已被纳入**动态ISF**的计算中，用于调整动态敏感度的应用强度。
  * 系统会计算过去 24 小时的平均 **ISF**，并把这个值用于大剂量向导和 **COB** 计算。不再使用**配置文件ISF**（历史数据缺失时除外）
  * 动态 ISF 文档页面已重写。请务必阅读[启用动态ISF的注意事项](#dyn-isf-things-to-consider-when-activating-dynamicisf)。
* 为FreeStyle Libre 2/3用户启用[“始终SMB”和“碳水后SMB”](#Open-APS-features-enable-smb-always)
  * 注：需使用最新版xDrip+或Juggluco
* 新增**自动化**触发条件
* 无人值守设置导出

**如何升级**

* 升级前：
  * **<span style="color:red">此版本需要 Google Android 11.0 或更高版本</span>**。尝试更新之前，请先检查您的手机版本。
  * 如果您使用带 ruffy 设备的“旧”Combo 驱动程序，请在更新前迁移到[原生 Combo 驱动程序](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
  * 升级时您会丢失主界面上的[附加图表](#AapsScreens-section-g-additional-graphs)：如有需要，请手动记下当前的配置，以便升级后重新创建。
  * 此版本**没有**解决[部分用户在 Android 15 上遇到的蓝牙连接问题](../Getting-Started/Phones.md)（这是 Android 的问题，不是 **AAPS** 的问题）。 3.3.1.2 中提供了修复。
  * 由于 Android 的限制，主界面上的 BYODA 按钮不再可用。此问题已在 3.3.1.2 中修复。
* 更新说明：请按照[更新到新版本或分支](../Maintenance/UpdateToNewVersion.md)指南操作。
  * 构建此版本需要[Android Studio “Ladybug” 版本](#Building-APK-recommended-specification-of-computer-for-building-apk-file)或更高版本。如果您已经安装了旧版本的 Android Studio，可能需要<span style="color:red">把 JVM 版本配置为 21</span>。请参见[Android Studio 故障排除 > Gradle JVM 不兼容](#incompatible-gradle-jvm)。
  * 提示：如果您不想丢失 **AAPS** 历史记录，请始终选择“更新”，而不是“卸载/安装”。为防万一，请备份您当前的 **AAPS** 设置和旧的 APK，以便出现问题时恢复到旧版本。
* 升级后：
  * 在维护标签页中设置新的[“AAPS目录”设置](#preferences-maintenance-logdirectory)。

**详细变更**

**CGM与泵驱动**

* 为FreeStyle Libre 2/3用户[启用“始终SMB”和“碳水后SMB”](#Open-APS-features-enable-smb-always) @MilosKozak
* [Medtrum驱动](../CompatiblePumps/MedtrumNano.md)改进 @jbr77rr
  * 通讯改进，包括新增一个设置，用于解决部分智能手机上的问题
  * 激活时显示储药量
  * 修复激活会回到开头、用户无法完成激活的错误
  * 同步状态反馈及其他说明
* 新增支持泵型：[Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* 新增支持CGM：[Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer 和 [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Insight驱动重写为Kotlin @Philoul
* 移除旧版依赖ruffy的Combo驱动

**UI变更**

* 新安装时默认启用[简单模式](#preferences-simple-mode) @MilosKozak
* 新的[快速向导](#Preferences-quick-wizard)选项 @radicalb
  * 快速向导现在使用与计算器相同的逻辑来计算和显示大剂量。现在您可以使用快速向导中的“碳水时间”字段来提前输注大剂量。
* 新的[图表比例菜单](#aaps-screens-main-graph)；[附加图表菜单](#AapsScreens-activate-optional-information)的界面改进 @Philoul
* [配置构建器布局](../SettingUpAaps/ConfigBuilder.md)改进 @MilosKozak
  * 各部分现在默认折叠。使用箭头展开。
* AAPSClient中显示动态敏感度
* 大剂量向导界面改进 @kenzo44
* 浅色主题下泵选项卡文本显示修复 @jbr77rr

**其他功能**

* [无人值守设置导出](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* 新增[自动化触发条件](#automations-automation-triggers) @vanelsberg
  * Pod激活（仅限贴片泵）
* 新增[自动化触发条件](#automations-automation-triggers) @jbr77rr
  * 管路使用时间、胰岛素使用时间、泵电池使用时间、传感器使用时间、储药器量、泵电池电量
* 允许输入负碳水 @MilosKozak
* 新增[“AAPS目录”](#preferences-maintenance-settings)参数，可自定义存储路径
* 泵暂停时允许[胰岛素记录](#aaps-screens-buttons-insulin) @jbr77rr
* 更新[目标2](#objectives-objective2) @MilosKozak
  * 检查是否已设置主密码，并且您知道它
* 测试模式支持随机碳水 @MilosKozak
* 修复TDD计算错误 @MilosKozak
* 短信指令：允许对来自 NS 的配置文件更改[**不**发送短信](#sms-commands-too-many-messages) @MilosKozak

**智能手表**

* Wear与表盘功能改进 @Philoul @MilosKozak @olorinmaia
* 来自自动化动作的手表卡片 @Philoul
* 整合AAPS、AAPSClient、AAPSClient2表盘以监控多患者 @Philoul @MilosKozak
* EXTRA：show\_user\_actions\_on\_watch\_only @MilosKozak

**技术调整**

* [日志路径变更](#Accessing-logfiles-accessing-logfiles)
* 新模块结构 @MilosKozak
* 分离持久层与主代码 @MilosKozak
* 构建文件转用kts格式 @MilosKozak
* 算法转用Kotlin提升性能 @MilosKozak
* 新增大量单元测试 @MilosKozak等
* 更多代码转为Kotlin @MilosKozak
* 新的首选项管理，xml \-\> kotlin @MilosKozak
* 新CI配置，自有服务器运行 @MilosKozak
* 库更新至最新版，toml配置 @MilosKozak
* 迁移至Kotlin 2.0，Java 21 @MilosKozak

---

(version3204)=

## [版本 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

发布日期：2024年02月27日

这是最后一个支持Android 10的版本。如果您无法升级到 Android 11，[请将 AAPS 更新到 3.2.0.4](#update-aaps-3204)。

**变更内容**

- 支持xDrip G7
- Medtrum 修复
- 修复自动化图标
- 修复完成目标 1 的问题

---

(version3200)=

**版本 3.2.0.0 致敬 @Philoul**

发布日期：2023年10月23日

**重要提示**

- 需要NS 15
- 使用NS v3插件时，通过NS界面（+按钮）或其他v1 API应用输入的治疗不会同步至AAPS。这将在NS的未来版本中得到修复。在NS全面转用v3前，请确保AAPS与AAPSClient使用相同客户端（v1或v3） 同样适用于AAPS和AAPSClient本身。
- v3插件的Websocket工作方式类似v1。未启用WebSocket时，AAPS会定期从NS调度下载数据，这应该会降低功耗，因为NS不需要保持永久连接。反之，这会导致数据交换出现延迟。使用前请阅读[开发团队重要说明](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)！
- 如果您使用 xDrip 作为 CGM 来源，由于内部变化，更新后必须重新选择它
- 可以用 Tidepool 代替 NS 来完成第一个目标
- 发送数据至xDrip+需配置xDrip同步插件。要在 xDrip 中接收来自 AAPS 的血糖，必须选择“xDrip+ Sync Follower”作为来源
- 如果您想切换到 ComboV2 驱动程序，必须卸载 Ruffy，并将泵重新与 AAPS 配对
- 要使用 DynISF 插件，您必须开始目标 11（之前的所有目标都必须已完成，才能开始目标 11）

**变更内容**

- EOPatch2/GlucomenDay泵驱动 @jungsomyeonggithub @MilosKozak
- ComboV2驱动（无需Ruffy）@dv1
- Medtrum Nano驱动 @jbr7rr
- 韩国版DanaI支持 @MilosKozak
- Glunovo CGM支持 @christinadamianou
- G7支持 @MilosKozak @rICTx-T1D @khskekec
- NSClient v3插件 @MilosKozak
- Tidepool支持 @MilosKozak
- 平滑插件 @MilosKozak, @justmara, 指数平滑@nichi (Tsunami)，平均平滑@jbr7rr
- DynamicISF插件 @Chris Wilson @tim2000s
- Garmin表盘与心率支持 @buessow
- 新徽标 @thiagomsoares
- 新表盘 @Philoul
- 修复3.1版本大量问题
- 更多位置支持添加备注 @Sergey Zorchenko
- UI修复 @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- 新增SMS命令LOOP LGS/CLOSED @pzadroga
- Wear翻译 @Andries-Smit
- xDrip通信模块分离 @MilosKozak
- 内部调整：库更新，Rx3迁移，模块结构调整 @MilosKozak
- Diaconn驱动修复 @miyeongkim
- 数据库维护选项扩展 @MilosKozak
- AAPSClient 会显示主手机是否已接通电源 @MilosKozak
- 大剂量向导的变化。如果 CGM 不可用，则忽略百分比（即使用 100%）
- 迁移至kts构建系统 @MilosKozak
- CI集成改进 @MilosKozak @buessow
- 测试清理 @ryanhaining @MilosKozak
- 新增11万行代码，修改24万行，涉及6884个文件

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)= **关于在 AAPS 中使用 Nightscout v3 与 v1 API 的重要说明**

v1 是用于在 NS 网站和 NS 服务器之间交换数据的旧协议。它有许多限制
- v1仅发送2天的数据
- v1 每次重新连接时都会发送全部 2 天的数据
- 必须使用 websockets = 永久连接，耗电更多
- 当与Nightscout频繁断连时，连接将暂停15分钟以防止数据用量过高。

v3 是新协议。更加安全高效
- 在使用令牌时，您可以更好地定义访问权限
- 协议在双方（AAPS和NS）都更高效
- 可以从NS读取最多3个月的数据
- 您可以在每台设备上选择使用或不使用 websockets（使用意味着更新更快；不使用意味着耗电更低，但更新更慢，即以分钟计）
- NSClient在断开连接时不会暂停

限制：
- AAPS 3.2需搭配NS 15使用
- v3 看不到通过 v1 协议所做的更新（这可能会在 NS 的某个未来版本中解决）
- 反过来，由于旧的低效变更跟踪方法，v1 能看到 v3 所做的更改
- 请记住：目前 NS 内部仍使用 v1，因此如果您使用 v3，就无法通过 NS 网页界面输入数据。如果您想远程输入数据，必须使用 AAPSClient 或短信

推荐设置：
- 由于以上所有原因，您应只选择一种方式，并在所有设备上使用它（请记住，在撰写本文时，其他所有上传器都使用 v1）。如果您决定使用v3，请在AAPS和所有AAPSClient中选择v3
- 优先选择v3以提高效率
- 是否在v3中使用Websockets取决于您的偏好
- 强烈建议让 AAPS 收集所有数据，然后作为唯一的上传器上传到 NS。其他所有设备及应用应仅从NS读取数据，禁止写入。遵循此方案可有效避免数据冲突与同步错误。​ 这同样适用于通过 Dexcom Share 连接器等方式把血糖数据传到 NS 的情况

---

(version3100)=

**版本 3.1.0**

发布日期：2022年7月19日

[发布说明](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**版本 3.0.0**

发布日期：2022年1月31日

[发布说明](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## 版本 2.8.2.1

发布日期：2021年10月5日

这是最后一个支持Android 8的版本。[发布说明](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**版本 2.8.2**

发布日期：2021年1月23日

[发布说明](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)= (important-hints-2-8-1-1)=

**版本 2.8.1.1**

发布日期：2021年1月12日

[发布说明](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**版本 2.8.0**

发布日期：2021年1月1日

[发布说明](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**版本 2.7.0**

发布日期：2020年9月24日

[发布说明](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**版本 2.6.1.4**

发布日期：2020年5月4日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**版本 2.6.1.3**

发布日期：2020年5月3日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**版本 2.6.1.2**

发布日期：2020年4月19日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**版本 2.6.1.1**

发布日期：2020年4月6日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**版本 2.6.1**

发布日期：2020年3月21日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**版本 2.6.0**

发布日期：2020年2月29日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**版本 2.5.1**

发布日期：2019年10月31日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**版本 2.5.0**

发布日期：2019年10月26日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**版本 2.3**

发布日期：2019年4月25日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**版本 2.2.2**

发布日期：2019年4月7日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**版本 2.2**

发布日期：2019年3月29日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**版本 2.1**

发布日期：2019年3月3日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**版本 2.0**

发布日期：2018年11月3日

[发布说明](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Version 1.0**

```{admonition} First version of **AAPS**
:class: note

第一个测试版本于 2015 年开始，第一个正式版本于 2016 年发布。

这些版本的确切时间顺序目前无法提供，但由于这个问题已被问过多次，我们在这里记录下来。

```
![AAPS 1.0](../images/update/AAPS1.0.png)
