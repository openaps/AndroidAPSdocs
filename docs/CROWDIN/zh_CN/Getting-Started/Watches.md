# 智能手表与AAPS

各种智能手表可用于显示**AAPS**中的一些信息或执行远程操作。

使用完整的Android手表（被视为小型[智能手机](./Phones.md)）可以实现智能手表直接控制**AAPS**（泵和传感器）。

一些智能手表可以允许您输入治疗信息或其他更多内容，但**AAPS**的管理仍然需要依靠手机本身。

智能手表在**AAPS**中的应用越来越广泛，无论是对于成人糖尿病患者还是对于儿童糖尿病患者的照料者/父母来说_都是如此_。

## 使用智能手表与**AAPS**结合的一般优势


智能手表-根据型号的不同-可以与**AAPS**以许多不同的方式结合使用。它们可以用来完全或部分控制**AAPS**，或者仅仅用来远程检查血糖水平、活性胰岛素量和其他参数。

在许多情况下，将智能手表与**AAPS**集成在一起都很有用，比如在开车或骑自行（摩托）车以及锻炼期间。有些人觉得看手表（在会议、聚会、餐桌上等）比看手机更不引人注意。从安全的角度看，外出时智能手表也很有用：用户可以把 **AAPS** 手机放在看不见的地方（例如包里），同时仍然用智能手表进行远程控制。

## 对于使用**AAPS**的父母/照料者来说的具体优势

For a child - if their **AAPS** phone is nearby - a caregiver can use a smartwatch to monitor or make modifications without needing to use the **AAPS** phone. 例如，如果**AAPS**手机被藏在泵带中，这一点就非常有用。

智能手表可以作为基于手机的远程控制选项或[仅用于数据跟踪模式](../RemoteFeatures/FollowingOnly.md)的_补充_，或者作为这些选项的_替代_。

此外，与依赖于移动网络或Wi-Fi连接的父母/照料者追踪手机不同，通过蓝牙连接的智能手表可以在偏远地区发挥作用，比如洞穴中、船上或半山腰。如果两个设备（**AAPS** 手机和智能手表）在同一个 Wi-Fi 网络中，它们也可以通过 Wi-Fi 连接。

## 不同类型的智能手表与AAPS交互模式

目前，智能手表与**AAPS**结合使用主要有五种方式。如下表所示： 

| 手表设置   | 功能                   | 要求                                                                                                                                                                                                                                         |
| ------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 独立使用   | 无手机AAPS              | 完整 Android 智能手表（请检查最低 Android 版本）</br>运行 **app-fullRelease**                                                                                                                                                                               |
| 完全远程控制 | 大多数AAPS功能            | Android **Wear OS** 手表（请检查 Android/API 版本）</br>运行 **wear-fullRelease**                                                                                                                                                                     |
| 远程控制   | AAPSClient 功能        | Android **Wear OS** 手表（请检查Android/API版本）</br>运行**[wear-aapsclientRelease](https://github.com/nightscout/AndroidAPS/releases)**版本                                                                                                           |
| 远程控制   | 部分AAPSClient功能       | Garmin 手表</br>（仅限较旧的 Samsung Tizen 和 Fitbit 设置，不推荐）</br>见下文。                                                                                                                                                                               |
| 显示     | 血糖、趋势、IOB、COB、闭环和泵状态 | 很多智能手表都可以通过 **AAPS** 手机上的配套应用来显示数据，这些应用使用[外部配套应用](#watches-external-companion-apps)广播的数据：[WatchDrip+](https://bigdigital.home.blog/)（小米、Amazfit）、[GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler)（Wear OS）、G-Watch</br>见下文。 |

## 在购买智能手表之前…

您购买的智能手表的具体型号取决于所需的功能。您可以在[手机页面](#Phones-list-of-tested-phones)上找到有用的信息，包括一份已测试手机的列表，其中也有一些智能手表。

常见的手表品牌有 Samsung Galaxy、Garmin、Fossil 和小米手环（Mi band）。上表中总结的不同选项将在下文进行更详细的解释，以帮助您决定哪种智能手表适合您的情况。

如果您打算将智能手表与手机上的**AAPS**集成，以便与**AAPS**进行远程交互，您还需要考虑这两个设备是否兼容，特别是如果您的手机较旧或型号不常见时。

一般来说，如果您只想追踪血糖数值，而不与**AAPS**进行交互，那么您可以选择范围更广、价格更实惠且更简单的手表。

选择智能手表的最佳方式是在Discord或Facebook的**AAPS**群组中搜索“手表”相关的帖子。请阅读其他人的经验；如果以前的帖子没有回答您的问题，可以发帖提问。

## 完整 Android

这听起来是一个很有吸引力的选择，对吧？ However, at present, only a few enthusiasts are experimenting with **AAPS** on a stand-alone watch. 界面合理、又能很好地独立运行 **AAPS** 和 CGM 应用的智能手表数量有限。常见的型号有 LEMFO LEM 15 Pro 和 16。您需要将**AAPS**“完整”版本的apk（通常安装在智能手机上的apk）而不是**AAPS**“穿戴”版本的apk加载到手表上。

虽然没有明确的规格可以帮助您了解一款手表是否适合独立使用**AAPS**，但以下参数将有所帮助：

1）Android 12或更高版本。 2）能够将手表表盘从“方形”模式切换出来，以使文字更大、更易阅读。 3）电池续航非常出色。 4）良好的蓝牙连接范围。

大多数关于独立**AAPS**手表的困扰都来自于与一个小屏幕的交互，以及当前的AAPS完整应用程序界面尚未为手表设计的事实。 You may prefer to use a stylus to edit **AAPS** settings on the watch, due to the restricted screen size, and some AAPS buttons may not be visible on the watch screen.

额外的挑战是很难获得足够的电池续航时间，并且拥有足够电池续航的手表通常体积庞大且厚重。用户报告说，他们在操作系统和省电设置上遇到了困难，很难在手表上启动传感器，蓝牙连接范围较差（无法同时与传感器和泵保持连接），并且防水性能也令人质疑。以下照片展示了相关示例。

![image](../images/watches/watch_standalone_aaps_and_xdrip.png)

If you are interested in setting up a standalone watch, read the posts and comments on the **AAPS** Facebook group (good search options are “standalone” and “Lemfo”) and Discord for more information.

## Wear OS

**AAPS**代码中包含一个可安装在[**Wear OS**智能手表](https://wearos.google.com/#oem-carousel)上的应用程序扩展。

![配置 > 通讯，已启用 Wear](../images/v4/Configuration/configuration_communication_wear.png)

请确认您的智能手表满足**AAPS**的[先决条件](#maintenance-android-version-aaps-version)。

### Wear OS_是_什么？

前三款智能手表选项都要求智能手表必须安装**Wear OS**。

**Wear OS**是运行在一些现代Android智能手表上的操作系统。如果智能手表的描述中仅表明其与Android和iOS_兼容_，这并不意味着它运行的是Wear OS。它可能是某种其他特定于供应商的操作系统，该操作系统与**AAPS**不兼容。要安装和使用任何版本的 **AAPS** 或 **AAPSClient**，智能手表必须运行 **Wear OS 3.0、3.2 或 3.5**（Android 11，API 级别 30）**或更新版本**。每个 Wear OS 版本都基于一个 Android 版本：**Wear OS 3** 是 Android 11（API 级别 30），**Wear OS 4** 是 Android 13（API 级别 33），**Wear OS 5** 是 Android 14（API 级别 34），**Wear OS 6** 是 Android 16（API 级别 36）。运行 Wear OS 2 的手表不能运行 **AAPS**。

如果您在**Wear OS**手表上安装**AAPS**的wear.apk，则可以选择一系列不同的自定义**AAPS**表盘。或者，您也可以使用普通的智能手机表盘，把 **AAPS** 信息放在表盘上称为“小工具”（complications）的小区域中显示。除了时间之外，表盘上显示的任何功能都被称为“小工具（complication）”。

```{note}
最近的 **Wear OS** 更新正在逐步破坏自定义的 **AAPS** 表盘（Wear OS 版本越高，问题越严重），但 **小工具** 仍然可以正常工作。购买或更新手表之前，请阅读 [Wear OS 表盘的变化](#wearos-watchface-changes)。
```


### 我的智能手表可能是什么样的？

在[将**AAPS**安装到您的手表上](../WearOS/WearOsSmartwatch.md)之后，您将能够自动从这些专为**AAPS**设计的表盘中选择您喜欢的表盘。在大多数手表上，您只需长按主屏幕，直到屏幕缩小，然后向右滑动以选择其他屏幕：

![image](../images/watches/watchfaces_aaps_selection.png)

这些是**AAPS**中嵌入的基本屏幕，还有[更多表盘](#WearOS_changing-to-AAPS-watchface)可供选择，您还可以使用[小工具](#Watchfaces-complications)。

### 我日常该如何操作Wear OS手表？

有关表盘以及日常使用的更多详细信息，包括如何制作（和分享）您自己的自定义表盘，可以在[在智能手表上操作Wear AAPS](../WearOS/WearOsSmartwatch.md)部分中找到。

(Watchfaces-tizen)= (watches-external-companion-apps)=

## 外部配套应用

**AAPS** 可以把它的状态广播给同一部手机上安装的其他应用：血糖和趋势、IOB、COB、基础率和临时基础率、配置文件名称、闭环状态、手机和泵的电量、储药器剩余量和大剂量进度。有几个手表配套应用会读取这个广播，并在 **AAPS** 不直接支持的手表上显示这些数据。要发送数据，请在 **配置** > **通讯** 中启用 **外部配套应用**（请参阅配置页面上的[外部配套应用](#external-companion-apps)）。每次有新读数时都会发送广播，无法主动请求：配套应用中的刷新按钮对 **AAPS** 没有作用。

![配置 > 通讯：外部配套应用卡片](../images/v4/Configuration/configuration_external_companion_apps.png)

已知使用这个广播的配套应用：

- [WatchDrip+](https://bigdigital.home.blog/)，用于小米和 Amazfit 手表，请参阅下文的[小米和 Amazfit 手表](#watches-xiaomi-amazfit)。
- [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler)，用于 Wear OS 手表，以小工具或小部件的形式显示。在 **AAPS** 表盘不可靠的 Wear OS 版本上，它是一个有用的备选方案，请参阅[在您的 Wear OS 手表上设置 AAPS](../WearOS/WearOsSmartwatch.md)。它的配套应用 GlucoDataAuto 可以通过 Android Auto 在汽车中显示相同的数据。
- [G-Watch 应用](https://play.google.com/store/apps/details?id=sk.trupici.g_watch)，用于 Samsung Tizen 手表，以及它后来的 Wear OS 版本。在早期的 **AAPS** 版本中，这个插件以该应用命名，叫做 **Samsung Tizen**。

```{warning}
**G-Watch 应用** 及其 **Wear OS** 版本已不再维护，而且 Samsung 已把它的智能手表从 Tizen 改为 Wear OS。 G-Watch 只适用于现有的旧设置，不推荐用于新安装。最新消息请查看专门的 [Facebook 群组](https://www.facebook.com/groups/gwatchapp)。
```

(Watchfaces-garmin)=

## Garmin（佳明）

Garmin ConnectIQ 商店中有一些可以与 [AAPS](https://apps.garmin.com/search?keywords=androidaps) 集成的 Garmin 表盘。

![配置 > 通讯：Garmin 卡片](../images/v4/Configuration/configuration_garmin.png)

[AAPS Glucose Watch](https://apps.garmin.com/apps/3d163641-8b13-456e-84c3-470ecd781fb1)与**AAPS**实现了直接集成。它除了显示葡萄糖读数外，还显示闭环状态数据（如活性胰岛素和临时基础率），并将心率读数发送到**AAPS**。它可以在 ConnectIQ 商店中获取；请在 **配置 → 通讯** 中启用 **Garmin** 插件。 ![带编号字段的 AAPS Glucose Watch 表盘](../images/watches/Garmin_WF-annotated.png)

1. 图表上的最高和最低血糖值
2. 每分钟的血糖变化
3. 活性胰岛素（IOB）
4. 距上次血糖读数的时间（分:秒）
5. 临时基础率，以配置文件基础率的百分比表示
6. 过去 2 小时的血糖图表
7. 当前血糖值



## Fitbit

```{warning}
Google 正在把 Fitbit 并入 Google Health，并正在从欧盟的 Fitbit 手表上移除第三方应用和表盘。因此，Fitbit 表盘 **不再是推荐的选择**，也不建议为了配合 **AAPS** 使用而购买 Fitbit。
```

对于现有的 Fitbit 手表，[Nightscout 网页](https://nightscout.github.io/nightscout/wearable/#fitbit)列出了一些仅用于监控的选择，例如 [Glance](https://glancewatchface.com/)。这些也是第三方表盘，所以同样受欧盟的限制。

## 仅跟踪（Following only）模式

这些智能手表将显示一些**AAPS**信息，有些则需要其他应用程序。

有各种各样价格实惠的智能手表仅能提供显示功能。如果您正在使用Nightscout，那么对所有选项的一个很好的概述是[在这里](https://nightscout.github.io/nightscout/wearable/#)

以下是**AAPS**用户中一些广受欢迎的仅跟踪（follow-only）手表选项：

(watches-xiaomi-amazfit)=
### 小米和Amazfit手表

**WatchDrip+** 是一个由社区开发的配套应用，可以在多种智能手表上显示血糖和闭环数据，主要是小米（_例如_小米手环）和 Amazfit 品牌：

![image](../images/watches/watch_watchdrip_plus.png)

从 0.5 版本开始，**WatchDrip+** 直接从 **AAPS** 读取数据，不再需要 xDrip+ 中转。在 **AAPS** 手机上：

1. 在 **配置** > **通讯** 中启用 **外部配套应用**，请参阅[上文](#watches-external-companion-apps)。它提供当前血糖、增量、趋势箭头、IOB 和泵状态。
2. 在 **配置** > **通讯** 中启用 **xDrip** 插件，并在它的设置中打开 **发送状态至 xDrip+**。它提供 IOB/COB 状态行；几次读数之后，手表上的血糖图表就会填满。
3. 如果手机上安装了 xDrip+，请关闭它的 **Broadcast Service API**（xDrip+ > 设置 > 应用间设置），以免手表收到两次数据。如果 xDrip+ 只是用来把数据转发到手表，您可以卸载它。

WatchDrip+ 的刷新按钮对 **AAPS** 没有作用：每次有新读数时数据就会到达。


您可以在 [WatchDrip+ 网站](https://bigdigital.home.blog/)上了解更多信息，包括如何设置。这些手表的优点是体积小且相对实惠。它们是一种广受欢迎的选择，特别是适合孩子和手腕较小的人佩戴。

### Pebble watch

![image](../images/watches/watch_pebble.png)

![image](../images/watches/watch_pebble_watchface.png)


Pebble手表（[现已停产](https://en.wikipedia.org/wiki/Pebble_(watch))）在2013年至2016年期间公开销售，现在可能仍有二手产品可供购买。 Fitbit收购了Pebble。 Pebble用户可以使用Urchin表盘来查看Nightscout数据。显示的数据选项包括活性胰岛素（IOB）、当前活动的临时基础率和预测值。 If open looping you can use IFTTT to create an applet that says if a Notification has been received from **AAPS** then send either an SMS or pushover notification.

### [Bluejay 手表](https://bluejay.website/)


![BlueJay U3 手表](../images/watches/bluejay_u3.png)


这些独特的技术设备能够**直接**从Dexcom发射器接收血糖数据。很少有人知道，Dexcom G6/G7 发射器实际上通过_两个_独立的通道广播当前血糖数据：一个手机通道和一个医疗通道。 Bluejay 手表可以设置为从任一通道接收血糖数据，所以如果 **AAPS** 使用手机通道，Bluejay 手表就可以使用医疗通道。

主要优点是手表既不依赖手机，也不依赖闭环系统。例如，如果您在海滩或主题公园把泵和 **AAPS** 手机断开，并且超出了 **AAPS** 手机的范围，您仍然可以通过 Bluejay 手表直接获取 Dexcom 的读数。

最初的 **Bluejay GTS** 已停产，而且不能读取 Dexcom G7。后来的型号（U1，以及目前的 **U3**，在撰写本文时以抢先体验的方式销售）是运行 xDrip 的完整 Android 手表，可以直接从 Dexcom G6 和 G7 读取数据。厂商把这款手表描述为研究工具，不用于医疗用途。用户报告的缺点是：它不一定每 5 分钟都能收到一个读数，而且电池需要经常充电。请查看 [Bluejay 网站](https://bluejay.website/)，了解当前型号和供货情况。

### Apple watch

参见[手表上的Nightscout](https://nightscout.github.io/nightscout/wearable/#)

Apple Watch现在支持G7直接连接，并且可以同时与**AAPS**一起使用。

