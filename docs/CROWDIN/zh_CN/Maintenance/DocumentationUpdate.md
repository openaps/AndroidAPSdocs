- - -
tocdepth: 1
- - -

# 文档更新与变更

## 2026年10月

- [使用 AAPS Builder 进行浏览器构建](#aaps-builder)：构建工作流版本 8，现在由 AAPS 开发者在 [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) 仓库中维护。设置少了一步：[设置页面](#aaps-builder-setup)的[第 1 步](#aaps-builder-step1)会把您的私有仓库创建为该仓库的副本，其中已经包含构建工作流，因此不再需要添加工作流。从现在起，构建步骤会自动为您更新：每次构建时，您的仓库都会运行 AAPS 开发者发布的版本，您无需做任何更改（仍然没有自动构建）。构建本身没有变化，您现有的仓库仍然可以使用。要获得这些自动更新，请按照[更新 AAPS](#aaps-builder-updates) 中的说明，替换一次您的 `.github/workflows/build.yml`。您的 `KEYSTORE_SET` secret 保持不变。可选的[Google Drive 步骤](#aaps-builder-google-drive)现在直接在设置页面上完成，在手机或电脑上都可以：无需准备文件 @psonnera
- [智能手表与AAPS](#watches-external-companion-apps)：**Samsung Tizen** 部分改为**外部配套应用**，并列出读取 **AAPS** 广播的应用（WatchDrip+、GlucoDataHandler、G-Watch）。 [WatchDrip+](#watches-xiaomi-amazfit) 0.5 及更高版本无需 xDrip+ 即可直接连接 **AAPS**：新增了设置步骤，并在[配置](#external-companion-apps)、[Wear OS](../WearOS/WearOsSmartwatch.md) 和[远程监控](../RemoteFeatures/RemoteMonitoring.md)中提供了摘要。 Bluejay 手表：GTS 已停产，更新了当前型号 @psonnera
- [使用 AAPS Builder 进行浏览器构建](#aaps-builder)：构建工作流版本 6。构建步骤现在使用 GitHub 工具和构建机器的确切且经过审核的版本；如果在 `KEYSTORE_SET` secret 中粘贴了错误的文本，构建会清楚地说明。[设置页面](#aaps-builder-setup)现在是文档的一部分并已翻译，它会检查您的 GitHub 用户名，并对 secret、“Page not found”（404）和 GitHub 应用提供更清楚的帮助。如果您的 `.github/workflows/build.yml` 显示版本 5 或更早，请按照[更新 AAPS](#aaps-builder-updates) 中的说明替换它 @psonnera
- [AAPS 网页安装器](#web-installer)：现在是一个文档页面，和其他页面一样会被翻译。旧地址仍然可用 @psonnera
- [使用 AAPS Builder 进行浏览器构建](#aaps-builder)：构建工作流版本 3 新增 `aapsclient3Release` 变体（**AAPSClient3**，AAPS 4.0 及更高版本）。要构建它，请按照[更新 AAPS](#aaps-builder-updates) 中的说明替换您的 `.github/workflows/build.yml` @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md)：移除了修改版 Dexcom G7 应用（DiaKEM），它已无法用于新安装 @psonnera
- [使用 AAPS Builder 进行浏览器构建](#aaps-builder)：构建工作流版本 2。移除了每周自动构建（不再有计划任务，不再有 `AUTO_BUILD` / `AUTO_VARIANT` 变量，不再有 `built/…` 标签）：每次构建都由您启动，使用您选择的版本和变体，并且工作流对您的仓库只有读取权限。如果您的 `.github/workflows/build.yml` 显示版本 1，请按照[更新 AAPS](#aaps-builder-updates) 中的说明替换它。为每一步添加了截图 @psonnera
- [使用 AAPS Builder 进行浏览器构建](#aaps-builder)：构建工作流现在是本文档的一部分。不再使用模板仓库：您创建一个空的私有仓库，并从设置页面添加工作流（新的第 2 步）。工作流不再检查外部仓库的更新。如果您是从早期的模板创建的仓库，请按照[更新 AAPS](#aaps-builder-updates) 中的说明，用设置页面中的工作流替换 `.github/workflows/build.yml` @psonnera
- 新页面[使用 AAPS Builder 进行浏览器构建](#aaps-builder)：通过本站托管的设置页面在 Android 手机上构建 AAPS，支持每周自动构建，无需准备文件。它取代了浏览器构建中的 Android 说明（已移除 File Manager Plus 相关页面）。 AAPS Builder 由 @dio99 创建，文档由 @psonnera 编写

## 2026年8月

- [在智能手机上传输和安装AAPS](../SettingUpAaps/TransferringAndInstallingAaps.md)：将 *Android 开发者验证* 页面合并到安装指南中，新增了[网页安装器](#android-developer-verification-web)（直接从浏览器安装 APK，不受验证要求限制）和无线 ADB @psonnera

## 2026年7月

- [APS和AAPS简介](../Getting-Started/Introduction.md)：对 APS 部分进行了准确性审核。更正了 Frontiers 引文的标题和链接，将其改为背景资料而不是当前的市场指南，更新了关于双激素和全闭环的说明，说明了控制器并不总是手机应用，移除了商业品牌名称和没有来源的用户数量，并将 OS-AID 更正为 *Open-Source Automated Insulin Delivery*（开源自动胰岛素输注） @psonnera
- [术语表](../UsefulLinks/Glossary.md)：新增 **AID**、**FCL**、**HCL** 和 **OS-AID** 词条，并从 **APS** 和 **Closed Loop** 词条交叉链接 @psonnera
- 新页面[Android 开发者验证](#android-developer-verification)：Google 即将推出的验证要求对安装自建应用的影响，以及免费的安装方法（ADB、高级流程、有限分发帐号） @psonnera

## 2026年6月

- [浏览器构建](#browser-build)：重组为“先做选择”的多页流程（Fork → 密钥库选项 1/选项 2，每种设备有单独的页面 → Google Drive → 构建 → 故障排除）；移除了嵌套标签页，并把安装 File Manager Plus 设为醒目的步骤 @psonnera
- [APS和AAPS简介](../Getting-Started/Introduction.md)：术语从 *DIY* 改为 *OS-AID*（开源自动胰岛素输注），新增 Trio 和 Stelo，更新了泵/CGM 兼容性表格 @tmhastings

## March 2026

- [新增命令行构建（CLI Build）选项](../SettingUpAaps/CLIBuild.md) @je-l
- 将 *电脑构建* 重命名为 *Android Studio 构建*。保留 URL 使用的文件名。

## 2025年1月

- [3.4](#version3400) 版本发布及文档更新汇总（向导、电脑构建版本、配置构建器）
- CGM 列表更新。已移除 Dexcom G5、Tomato、Glimp。
- [部位轮换界面](#Aapsscreens-site-rotation)
- [Running mode](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## December 2025

- [配置文件调优](../GettingHelp/ProfileTuning.md)，来自 @robrub

## October 2025

- DiaKEM：服务器升级后，新安装无法使用 @psonnera
- 移除了 Libre 2 修改版应用（已过时）：它不适用于新传感器 @psonnera
- 重写了 Omnipod DASH 页面 @XiTatiON

## August 2025

- 更新了版本和 Android Studio 的前提条件
- 新增 [3.3.2.1](#version3321) 版本，移除了 Android 16 相关内容（已修复）
- 新增[浏览器构建](#browser-build) @Angus

## 2025年5月

- 添加 [3.2.0.4 升级页面](#update-aaps-3204) @psonnera

## 2025年1月

- 快速向导[长按功能](#Preferences-quick-wizard) 由@emilise添加
- [DynamicISF](../DailyLifeWithAaps/DynamicISF.md)页面已由@emilise重构

## 2024年12月

- [3.3 版本](#version3300)的文档 @emilise

## 2024年11月

- [您的 AAPS 配置文件](../SettingUpAaps/YourAapsProfile.md)更新 @emilise
- 重新组织了[Wear OS 智能手表](../WearOS/BuildingAapsWearOS.md)的内容 @psonnera

## 2024年10月

- 多个页面更新：
  - [需要多长时间](#preparing-how-long-will-it-take)、[组件概述](../Getting-Started/ComponentOverview.md)、[完成目标](../SettingUpAaps/CompletingTheObjectives.md)、[您的 AAPS 配置文件](../SettingUpAaps/YourAapsProfile.md)、[配置构建器](../SettingUpAaps/ConfigBuilder.md)与[首选项](../SettingUpAaps/Preferences.md)、[AAPS 界面](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [活性碳水（COB）计算](../DailyLifeWithAaps/CobCalculation.md)、[动态ISF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Android Studio Ladybug的构建说明](../SettingUpAaps/BuildingAaps.md) @tanja
- 技术工作（文档的部署流程、文件组织……）@psonnera 和 @emilise

***

（注：缺失2022年3月至2024年9月的历史记录）

伴随3.2版本的重新设计，一些过时信息已被移除。您可以在旧版文档中找到这些信息：

AAPS 3.1版文档[在此处](https://androidaps.readthedocs.io/en/3.1/index.html)可查阅。

***

```{dropdown} Older updates (2019 to 2022)
**2022年2月**

- [血糖质量警告标志](#aaps-screens-bg-warning-sign) @tanja
- [Medtronic 泵更新](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [更新至 AAPS 3.0 后的必要检查](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- 更新 AAPS 3.0 的文档（部分）@xJoe
- [AAPS 3.0 的 Wear OS](../WearOS/WearOsSmartwatch.md) @peterleimbach

**2022年1月**

- [Android Studio 故障排除](../GettingHelp/TroubleshootingAndroidStudio.md) - 更新 @tanja

**2021年12月**

- [构建 APK](../SettingUpAaps/BuildingAaps.md) - 更新为 Android Studio Arctic Fox | 2020.3.1 @tanja
- 新增 [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) 信息 @MilosKozak

**2021年11月**

- 校准 Libre 2 传感器的最佳做法
- 重新表述 [ISF](../UsefulLinks/FAQ.md) 的影响
- 更新 [Android Studio 故障排除](../GettingHelp/TroubleshootingAndroidStudio.md)
- 移除了已过时的修改版 [Dexcom](../CompatibleCgms/DexcomG6.md) 应用

**2021年10月**

- AAPS 3.0 beta 的[发布说明](ReleaseNotes.md)

**2021年9月**

- [构建 AAPS 应用](#Building-APK-recommended-specification-of-computer-for-building-apk-file)的推荐电脑配置

**2021年6月**

- [表盘侧载](../WearOS/WearOsSmartwatch.md)

**2021年4月**

- 适用于 Omnipod 和 Medtronic 泵的[通讯设备](#CompatiblePumps-additional-communication-device)列表
- [Nightscout](#Nightscout-manual-nightscout-setup) 中的 AAPS 预测

**2021年3月**

- 开发者交流从 gitter 迁移到 [discord](https://discord.gg/4fQUWHZ4Mw)

**2021年2月**

- 新的导航栏和[语言切换](../NavigateDoc/ChangeLanguageVersion.md)

**2021年1月**

- [手动操作标签页](#screens-action-tab) - “AAPS 屏幕”页面中有更多细节
- 使用[自建 Dexcom 应用（BYODA）](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)的 Dexcom G6
- Libre 智能读取器的[电池电量](#screens-sensor-level-battery)
- [目标](#objectives-objective3) - 新的问题
- 其他 [AAPS 2.8.0 新功能](#Releasenotes-version-2-8-0)

**2020年12月**

- [Libre 2](../CompatibleCgms/Libre2.md) - 修改版应用不适用于美国传感器
- [OpenAPS 硬编码限制](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3 手动安装 Google Play 服务

**2020年10月**

- Accu-Chek Combo - 更新[夏令时时间调整](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight - [上传绝对值](#Accu-Chek-Insight-Pump-settings-in-aaps)的选项
- 日志 - 关于[文件夹位置](../GettingHelp/AccessingLogFiles.md)的更多细节
- Omnipod Eros - 状态更新
- [短信指令 - 时间同步](../RemoteFeatures/SMSCommands.md)

**2020年9月**

- 新版 AAPS 2.7 的重大更新
- 详情请参阅[发布说明](#Releasenotes-version-2-7-0)

**2020年6月**

- Libre 2 - 关于修改版 Libre Link 应用和蓝牙发射器使用的更多细节
- 使用 Libre 2 时的[时区旅行](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md)

**2020年5月**

- [扩展大剂量仅适用于 Dana 和 Insight 泵](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight 关闭振动](#Accu-Chek-Insight-Pump-vibration)（仅限固件 3.x）
- [最小请求变化](#Preferences-minimal-request-change)，用于减少开环模式下的通知数量
- 修改版 Libre Link 应用 - 检查是否正确修改
- [预测线](#aaps-screens-prediction-lines) - 更多细节

**2020年4月**

- 补记胰岛素（例如用注射器注射的胰岛素）
- 下一个 master 版本将不再支持 Android 6

**2020年3月**

- [使用 Android Studio 3.6.1 构建 apk](../SettingUpAaps/BuildingAaps.md)
- [固件 v3 的 DanaRS](../CompatiblePumps/DanaRS-Insulin-Pump.md) **目前无法与 AAPS 一起使用！**
- [扩展大剂量与切换到开环](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [使用 Android Studio 3.6.1 更新 apk](../Maintenance/UpdateToNewVersion.md)

**2020年2月**

- 自动化的注意事项
- [Autosens](#Open-APS-features-autosens) - 简短说明
- 护理记录的替代方案
- [扩展大剂量](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)功能 - 闭环将被禁用
- 新的[本地配置文件插件](../SettingUpAaps/ConfigBuilder.md)
- 示例设置 - 更新 Dexcom G6
- [版本 2.6.0](#Releasenotes-version-2-6-0) - 重要的新功能
- [Wear 小工具](../WearOS/WearOsSmartwatch.md)

**2020年1月**

- 针对错误碳水化合物输入的[手动碳水化合物校正](#screens-bolus-carbs)
- 编辑文档时的[图片大小](../SupportingAaps/HowToEditTheDocs.md)

**2019年12月**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) - 带截图的设置说明
- [Accu-Chek Insight 与 Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) - 使用时的变通方法
- [Glimp](#Config-Builder-bg-source) - 支持 4.15.57 及更新版本
- [表盘](../WearOS/WearOsSmartwatch.md) - 重大更新，更多细节
- [表盘小工具](#Watchfaces-complications) - 在您喜欢的表盘上使用 AAPS 数据

**2019年11月**

- [自动化 - 禁用闭环时停用](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 更换发射器更新](#xdrip-replace-transmitter)
- [扩展大剂量 - 为什么在闭环中不起作用](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [常见问题 - 运动](#FAQ-sports)
- [主界面 - 图表中的线条](#aaps-screens-main-graph)
- [Insight - 在 NS Client 中禁用绝对值](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Medtronic 泵 - 可能出现重复记录](../CompatiblePumps/MedtronicPump.md)
- [新的 Freestyle Libre 2 教程](../CompatibleCgms/Libre2.md)
- [按百分比切换配置文件 - 示例](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [短信指令更新](../RemoteFeatures/SMSCommands.md)
- [Android Studio 故障排除](../GettingHelp/TroubleshootingAndroidStudio.md)
- [故障排除 - 链接合集](../GettingHelp/GeneralTroubleshooting.md)
- 更新 - 为有经验用户提供的快速指南
- 文档 - 更新[编辑](#edit-the-docs-code-syntax)和[翻译](#translations-translation-of-the-documentation)。

**2019年10月**

- [AAPS 2.5 版本](#Releasenotes-version-2-5-0)更新（特别是[更新页面](../Maintenance/UpdateToNewVersion.md)）
- [Accu-Chek Insight - 日志选项](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [在单独页面中介绍 COB 计算](../DailyLifeWithAaps/CobCalculation.md)
- [COB - 检测错误的 COB 值](#CobCalculation-detection-of-wrong-cob-values)
- [Dexcom G6 专门的故障排除](#DexcomG6-troubleshooting-g6)
- [目标更新（2.5 版本）](../SettingUpAaps/CompletingTheObjectives.md)
- [首选项更新](../SettingUpAaps/Preferences.md)
- [SGLT-2 抑制剂 - 闭环时请勿使用](#PreparingForAaps-no-sglt-2-inhibitors)
- [短信指令故障排除](#SMSCommands-troubleshooting)
- [xDrip - 更新 G6 发射器更换](#xdrip-replace-transmitter)

**2019年9月**

- [自动化](../DailyLifeWithAaps/Automations.md)
- [大剂量计算器](#AapsScreens-wrong-cob-detection) - 碳水化合物缓慢吸收
- [Nightscout 安全](#Nightscout-security-considerations)
- [配置文件时间偏移](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile)（更多细节）
- [远程监控](../RemoteFeatures/RemoteMonitoring.md)
- [什么是闭环系统？](#Introduction-what-does-hybrid-closed-loop-mean)

**2019年8月**

- Dexcom G6 修改版应用的区域
- [Dexcom G6 新发射器](#xdrip-connect-g6-transmitter-for-the-first-time)（“firefly” / 8G...）
- 我需要什么？ - 新结构与补充信息
- 新结构
```
