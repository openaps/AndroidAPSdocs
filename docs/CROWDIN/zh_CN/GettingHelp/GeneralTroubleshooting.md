(generaltroubleshooting)=

# 故障排除

**当某些功能不正常时，请从这里开始。**故障排除信息分布在文档的许多页面中。本页把这些信息汇总在一起：它是一个按主题排序的链接集合，帮助您解决最常见的问题。

如果在下面没有找到答案，还可以查看：

* [闭环常见问题（FAQ）](../UsefulLinks/FAQ.md)，其中有常见问题的解答，以及
* [配置文件调整指南](ProfileTuning.md)，如果您的闭环在运行，但血糖控制需要改善。

```{admonition} Still stuck?
:class: tip
如果这些链接都无法解决您的问题，请参阅 [在哪里可以获得帮助](WhereCanIGetHelp.md) 向社区（Facebook、Discord）提问，或将您的 [日志文件](AccessingLogFiles.md) 发送给开发人员。
```

---

(generaltroubleshooting-aaps-app)=

## AAPS 应用

### 构建与更新

* 如果构建失败，请参阅 [如果构建失败](#building-aaps-troubleshooting)：其中列出了每种构建方法的故障排除部分：
  * [AAPS Builder](#aaps-builder-troubleshooting)
  * [AAPS 浏览器构建指南](#aaps-ci-troubleshooting)
  * [Android Studio](TroubleshootingAndroidStudio.md)
* 密钥库丢失或使用新的密钥库：[重新安装 AAPS](#reinstall-aaps)
* 更新 **AAPS**：[使用 AAPS Builder](#aaps-builder-updates)、[使用浏览器构建（复刻）](#update-browser-build-troubleshooting)、[使用 Android Studio](#update-computer-build-troubleshooting)

### 安装

* [Google Play 保护机制警告](#transferring-installing-play-protect-warning)：应用被报告为不安全。
* 安装被**阻止**，并显示有关未经验证的开发者的消息：请参阅 [Android 开发者验证](#android-developer-verification)，了解免费的安装方法。

### 设置

* [配置文件：“基础率与当前泵不兼容”](#your-aaps-profile-basal-not-compatible)
* [泵：“数据来自不同的胰岛素泵”](#config-builder-wrong-pump-data)
* [Nightscout 客户端](TroubleshootingNsClient.md)
* **"AAPS settings cannot be read"** at start: the settings are encrypted with a key that Android keeps for **AAPS**, and that key does not open them any more, for example after the key store of the phone was reset. While this screen is shown, **AAPS** is not running and does not control the pump. Tap **Retry**: it closes and restarts **AAPS**. If that does not help, restart the phone. Use **Start fresh** only when nothing else helps: it sets the unreadable settings file aside (it is renamed and kept) and starts **AAPS** with empty settings. Then import your last [settings export](../Maintenance/ExportImportSettings.md).

### 使用

* [碳水化合物数值错误（碳水化合物缓慢吸收）](#CobCalculation-detection-of-wrong-cob-values)
* [自动化](#automations-troubleshooting)
* [全闭环](#full-closed-loop-troubleshooting)

---

(generaltroubleshooting-bluetooth-related-issues)=


## 蓝牙相关问题

关于蓝牙连接、泵/Pod 掉线以及激活和连接方面的已知问题，请参见[蓝牙故障排除](../GettingHelp/BluetoothTroubleshooting.md)

---

(generaltroubleshooting-android-related-issues)=

## Android 相关问题

### 电池优化

**AAPS** 可以帮助您找到适合您手机的设置：打开**菜单**（☰）> **关于**，然后点击**不要关闭我的应用？**。它会在 [Don't kill my app](https://dontkillmyapp.com/) 网站上打开适用于您手机品牌的说明。[设置向导](#setup-wizard-bluetooth-battery-optimisation)也会要求您为 **AAPS** 和蓝牙关闭电池优化。

Android 实现了默认启用的省电设置。 These settings automatically suspend/pause applications that are not required for the system to function to help conserve the amount of battery energy used by apps that don't always need to be running.

如果启用了电池优化，很可能会给 **AAPS** 和其他辅助应用（例如 **xDrip**）带来问题。

务必确保您已禁用电池优化，以保证 **AAPS** 和其他辅助应用一直保持运行。

Depending on your phone model and make there may be more than one location and setting which needs to have this disabled.

***注意：**如果您的手机有此选项，请按照以下步骤为蓝牙服务禁用电池优化。同样的步骤也可用于为 **AAPS** 和其他应用禁用电池优化，但截图只展示如何为蓝牙服务操作。*

#### Pixel手机（原生安卓系统）

* Go to the Android settings, select "Apps".

  ![Android 设置 > 应用](../images/troubleshooting/pixel/01_androidsettings.png)

* 选择"查看所有应用"

  ![查看所有应用](../images/troubleshooting/pixel/02_apps.png)

* 在右侧菜单中选择"显示系统"应用

  ![显示系统应用](../images/troubleshooting/pixel/03_allapps.png)

* 现在搜索并选择"蓝牙"应用

  ![蓝牙应用](../images/troubleshooting/pixel/03_bluetooth.png)

* 点击“应用的电池用量”，然后选择“无限制”（在一些较旧的 Android 版本中叫“未优化”）。

  ![蓝牙电池优化](../images/troubleshooting/pixel/04_btunrestricted.png)


#### 三星手机

* 进入 Android 设置，选择"应用"

* 在疑似改变排序算法的图标处（1），选择"显示系统应用"（2）

  ![应用过滤器](../images/troubleshooting/samsung/Samsung01_Apps.png)

  ![显示系统应用](../images/troubleshooting/samsung/Samsung02_ShowSystemApps.png)

* 现在搜索蓝牙应用，并选择它以查看其设置。

  ![蓝牙应用](../images/troubleshooting/samsung/Samsung03_BtApp.png)

* 选择"电池"

  ![电池设置](../images/troubleshooting/samsung/Samsung04_Battery.png)

* 将其设为“无限制”（在一些较旧的 Android 版本中叫“未优化”）。

  ![无限制](../images/troubleshooting/samsung/Samsung05_NotOptimized.png)

#### Huawei phones

请参阅这份指南：[华为手机的蓝牙和电池优化](../CompatiblePhones/Huawei.md)

---

(generaltroubleshooting-cgm)=

## 持续血糖监测仪（CGM）

Useful links to known issues and steps to resolve for CGMs.

* [常规](#general-cgm-troubleshooting)
* [Dexcom G6](#DexcomG6-troubleshooting-g6)
* [Libre 2 与 Minimal Looper](#minimallooper-troubleshooting)
* [Libre 3](#libre3-experiences-and-troubleshooting)
* [xDrip - 无 CGM 数据](#xdrip-identify-receiver)
* [xDrip - Dexcom 故障排除](#xdrip-troubleshooting-dexcom-g5-g6-and-xdrip)

---

(generaltroubleshooting-pumps)=

## 胰岛素泵

Useful links to known issues and steps to resolve for Pumps

* [Accu-Chek Combo](#combov2-tips-for-basic-usage)
* [Accu-Chek Insight](#Accu-Chek-Insight-Pump-insight-specific-errors)
* [CareLevo](#carelevo-alarms-and-notifications)
* [DanaRS](#DanaRS-Insulin-Pump-dana-rs-specific-errors)
* [Diaconn G8](#diaconn-g8-bluetooth-troubleshooting)
* [EOPatch2](#eopatch2-alarms-and-warnings)
* [Medtronic + RileyLink](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)
* [Medtrum Nano](#medtrum-nano-troubleshooting)
* [Omnipod DASH](#omnipod-dash-troubleshooting)
* [Omnipod Eros](#OmnipodEros-troubleshooting)

---

(generaltroubleshooting-phones)=

## 手机

Useful links to known issues and steps to resolve for Phones

* [List of tested phone and device setups](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true)
* [Jelly](../CompatiblePhones/Jelly.md)
* [华为手机的蓝牙和电池优化](../CompatiblePhones/Huawei.md)

---

(generaltroubleshooting-remote-control)=

## 远程控制

* [AAPSClient 和远程控制（配对、收不到指令）](#client-master-control-troubleshooting)
* [“Nightscout 访问令牌”问题](#remotecontrol-nightscout-access-token)
* [短信指令](#SMSCommands-troubleshooting)
* [Android Auto](#android-auto-troubleshooting)

---

(generaltroubleshooting-smartwatches)=

## 智能手表

Useful links to known issues and steps to resolve for Smartwatches

* [穿戴应用故障排除](#Watchfaces-troubleshooting-the-wear-app)
* [手表和手机无法通讯](#wear-os-watch-phone-communication)
* [Wear OS 5](#wear-os-5-troubleshooting)
* [构建 Wear 应用](#building-aaps-wear-os-troubleshooting)
