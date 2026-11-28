- - -
tocdepth: 1
- - -

# 文档更新与变更

## 2026年10月

- [Browser build with AAPS Builder](#aaps-builder): build workflow version 8, now maintained by the AAPS developers in the [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) repository. Setting up is one step shorter: [step 1](#aaps-builder-step1) of the [setup page](#aaps-builder-setup) creates your private repository as a copy of that repository, with the build workflow already in it, so there is no workflow to add any more. From now on the build steps are updated for you: your repository runs the version released by the AAPS developers at every build, without any change on your side (and still no automatic build). The build itself does not change, and your existing repository keeps working. To get these automatic updates, replace your `.github/workflows/build.yml` once as explained in [Updating AAPS](#aaps-builder-updates). Your `KEYSTORE_SET` secret stays as it is. The optional [Google Drive step](#aaps-builder-google-drive) now works on the setup page itself, on a phone or a computer: no preparation file needed @psonnera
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

- [3.4](#version3400) release and documentation update roll-up (Wizard, Computer build versions, Config Builder)
- CGM 列表更新。已移除 Dexcom G5、Tomato、Glimp。
- [部位轮换界面](#Aapsscreens-site-rotation)
- [Running mode](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## December 2025

- [配置文件调优](../GettingHelp/ProfileTuning.md)，来自 @robrub

## October 2025

- DiaKEM：服务器升级后，新安装无法使用 @psonnera
- 移除了 Libre 2 修改版应用（已过时）：它不适用于新传感器 @psonnera
- Reworked Omnipod DASH page @XiTatiON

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
- Reorganization of [Wear OS Smartwatches](../WearOS/BuildingAapsWearOS.md) content @psonnera

## 2024年10月

- 多个页面更新：
  - [How long will it take](#preparing-how-long-will-it-take), [Component Overview](../Getting-Started/ComponentOverview.md), [Completing the objectives](../SettingUpAaps/CompletingTheObjectives.md), [Your AAPS Profile](../SettingUpAaps/YourAapsProfile.md), [Config Builder](../SettingUpAaps/ConfigBuilder.md) & [Preferences](../SettingUpAaps/Preferences.md), [AAPS screens](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [活性碳水（COB）计算](../DailyLifeWithAaps/CobCalculation.md)、[动态ISF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Android Studio Ladybug的构建说明](../SettingUpAaps/BuildingAaps.md) @tanja
- Technical work (deployment process for the documentation, files organization...) @psonnera & @emilise

***

（注：缺失2022年3月至2024年9月的历史记录）

伴随3.2版本的重新设计，一些过时信息已被移除。您可以在旧版文档中找到这些信息：

AAPS 3.1版文档[在此处](https://androidaps.readthedocs.io/en/3.1/index.html)可查阅。

***

```{dropdown} Older updates (2019 to 2022)
**February 2022**

- [BG quality warning sign](#aaps-screens-bg-warning-sign) @tanja
- [Medtronic pump update](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [Necessary checks after update to AAPS 3.0](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- Update docs for AAPS 3.0 (partly) @xJoe
- [Wear OS for AAPS 3.0](../WearOS/WearOsSmartwatch.md) @peterleimbach

**January 2022**

- [Troubleshooting Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md) - update @tanja

**December 2021**

- [Building the APK](../SettingUpAaps/BuildingAaps.md) - update Android Studio Arctic Fox | 2020.3.1 @tanja
- [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) information added @MilosKozak

**November 2021**

- Best practices for calibrating a Libre 2 sensor
- [ISF](../UsefulLinks/FAQ.md) reformulation of impact
- Update [troubleshooting Android studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- Removed patched [Dexcom](../CompatibleCgms/DexcomG6.md) app as it is obsolete

**October 2021**

- [Release notes](ReleaseNotes.md) AAPS 3.0 beta

**September 2021**

- Recommended computer specification to [build AAPS app](#Building-APK-recommended-specification-of-computer-for-building-apk-file)

**June 2021**

- [Watchface sideload](../WearOS/WearOsSmartwatch.md)

**April 2021**

- List of [communication devices](#CompatiblePumps-additional-communication-device) for Omnipod and Medtronic pumps
- AAPS predictions in [Nightscout](#Nightscout-manual-nightscout-setup)

**March 2021**

- Dev communication moved from gitter to [discord](https://discord.gg/4fQUWHZ4Mw)

**February 2021**

- New navigation bar and [language switch](../NavigateDoc/ChangeLanguageVersion.md)

**January 2021**

- [Action tab](#screens-action-tab) - more details on page 'AAPS screens'
- Dexcom G6 with [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)
- Libre smart reader [battery level](#screens-sensor-level-battery)
- [Objectives](#objectives-objective3) - new questions
- Other [new AAPS 2.8.0 functions](#Releasenotes-version-2-8-0)

**December 2020**

- [Libre 2](../CompatibleCgms/Libre2.md) - patched app does not work with US sensors
- [OpenAPS hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3 Manual Installation of Google Play Service

**October 2020**

- Accu-Chek Combo - update [time adjustment daylight savings time](#time-adjustment-daylight-savings-time-dst)
- Accu-Chek Insight - Option to [upload absolute values](#Accu-Chek-Insight-Pump-settings-in-aaps)
- Logs - more details about [folder location](../GettingHelp/AccessingLogFiles.md)
- Omnipod Eros - status update
- [SMS commands - time sync](../RemoteFeatures/SMSCommands.md)

**September 2020**

- Major update for new AAPS version 2.7
- For details see the [release notes](#Releasenotes-version-2-7-0)

**June 2020**

- Libre 2 - more details patched Libre Link app & use of Bluetooth transmitters
- [Time zone traveling](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) with Libre 2

**May 2020**

- [Extended bolus only for Dana + Insight pumps](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight deactivate vibration](#Accu-Chek-Insight-Pump-vibration) (firmware 3.x only)
- [Minimal request rate](#Preferences-minimal-request-change) to reduce number of notifications in open loop mode
- Patched Libre Link app - check if correctly patched
- [Prediction lines](#aaps-screens-prediction-lines) - more details

**April 2020**

- Backdate insulin (i.e. given by syringe)
- Android 6 support will be discontinued in next master version

**March 2020**

- [Build apk with Android Studio 3.6.1](../SettingUpAaps/BuildingAaps.md)
- [DanaRS with firmware v3](../CompatiblePumps/DanaRS-Insulin-Pump.md) **cannot currently be used with AAPS!**
- [Extended bolus and switch to open loop](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Update apk with Android Studio 3.6.1](../Maintenance/UpdateToNewVersion.md)

**February 2020**

- Automation caveats
- [Autosens](#Open-APS-features-autosens) - short explanation
- Careportal alternatives
- [Extended bolus](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) feature - closed loop will be disabled
- New [Local Profile plugin](../SettingUpAaps/ConfigBuilder.md)
- Sample Setup - update Dexcom G6
- [Version 2.6.0](#Releasenotes-version-2-6-0) - major new features
- [Wear complications](../WearOS/WearOsSmartwatch.md)

**January 2020**

- [Manual carb correction](#screens-bolus-carbs) for faulty carb entries
- [Image size](../SupportingAaps/HowToEditTheDocs.md) when editing docs

**December 2019**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) - setup with screenshots
- [Accu-Chek Insight & Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) - workaround for usage
- [Glimp](#Config-Builder-bg-source) - version 4.15.57 and newer supported
- [Watchfaces](../WearOS/WearOsSmartwatch.md) - major update, way more details
- [Watchface complications](#Watchfaces-complications) - use your favorite watchface with AAPS data

**November 2019**

- [Automation - deactivate when disabling loop](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 replace transmitter update](#xdrip-replace-transmitter)
- [Extended bolus - why they do not work in a loop context](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [FAQ - sports](#FAQ-sports)
- [Homescreen - lines on graph](#aaps-screens-main-graph)
- [Insight - Disable absolute values in NS Client](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Medtronic pump - possible double entries](../CompatiblePumps/MedtronicPump.md)
- [New Freestyle Libre 2 tutorial](../CompatibleCgms/Libre2.md)
- [Profile switch with percentage - example](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [SMS commands update](../RemoteFeatures/SMSCommands.md)
- [Troubleshooting Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)
- [Troubleshooting - link collection](../GettingHelp/GeneralTroubleshooting.md)
- Update - quick walk-through for experienced users
- Docs - update [edit](#edit-the-docs-code-syntax) and [translation](#translations-translation-of-the-documentation).

**October 2019**

- [AAPS version 2.5](#Releasenotes-version-2-5-0) updates (especially on [update page](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight - log options](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [COB calculation on separate page](../DailyLifeWithAaps/CobCalculation.md)
- [COB - wrong COB value detection](#CobCalculation-detection-of-wrong-cob-values)
- [Dexcom G6 specific troubleshooting](#DexcomG6-troubleshooting-g6)
- [Objectives update version 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [Preferences update](../SettingUpAaps/Preferences.md)
- [SGLT-2 inhibitors - do not use when looping](#PreparingForAaps-no-sglt-2-inhibitors)
- [SMS Commands Troubleshooting](#SMSCommands-troubleshooting)
- [xDrip - update G6 transmitter replacement](#xdrip-replace-transmitter)

**September 2019**

- [Automate](../DailyLifeWithAaps/Automations.md)
- [Bolus calculator](#AapsScreens-wrong-cob-detection) - slow carb absorption
- [Nightscout security](#Nightscout-security-considerations)
- [Profile timeshift](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (more details)
- [Remote monitoring](../RemoteFeatures/RemoteMonitoring.md)
- [What is a closed loop system?](#Introduction-what-does-hybrid-closed-loop-mean)

**August 2019**

- Dexcom G6 patched app region
- [Dexcom G6 new transmitter](#xdrip-connect-g6-transmitter-for-the-first-time) ("firefly" / 8G...)
- What do I need? - new structure & additional information
- New structure
```
