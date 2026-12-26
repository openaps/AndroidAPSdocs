# 在您的 Wear OS 手表上设置 AAPS

以下说明适用于您需要自己构建的 **AAPS Wear** apk。如果您还没有构建它，请参阅[此处](../WearOS/BuildingAapsWearOS.md)的指南。构建时，请务必使用与手机 **AAPS** apk 相同的密钥库（keystore）文件。

其中部分信息也适用于 **AAPSClient** 和 **PumpControl** 的 **Wear** apk。每个 **Wear** 应用都会与其对应的手机应用通讯。例如：**AAPSClient Wear** 应用可用于显示 **AAPSClient** 的数据，而不是 **AAPS** 的数据。当同时安装了多个客户端版本（**AAPSClient**、**AAPSClient2**、**AAPSClient3**）时，每个版本的卡片上都有一个使用该版本强调色的小标题，这样您在滑动时就能区分它们。

## Wear OS版本与兼容性

(wearos-watchface-changes)=

### Wear OS 表盘的变化（对 AAPS 表盘的影响）

```{admonition} Why newer Wear OS watches break AAPS watchfaces
:class: warning

2025 年 6 月，Google [宣布了变更](https://android-developers.googleblog.com/2025/06/upcoming-changes-to-wear-os-watch-faces.html)：逐步淘汰旧的表盘引擎（AndroidX / Wearable Support Library，即 “WSL” 引擎），改用较新的声明式 **Watch Face Format**（表盘格式）。 **AAPS** 自定义表盘是基于旧引擎构建的，因此 Wear OS 版本越新，AAPS 表盘出现异常或停止工作的可能性就越大。

这只影响**表盘**本身，AAPS **小工具**、卡片和远程控制功能不受影响。这也是为什么 **Wear OS 手表的固件/系统更新可能会使 AAPS 表盘无法使用**，而且更新后手表无法回退到旧的 Wear OS 版本。如果您的 AAPS 表盘目前工作正常，请**关闭手表的自动更新**。
```

下表按 Wear OS 版本总结了 Google 的变更对 AAPS（旧引擎）表盘的影响：

| Wear OS 版本              | 基础 Android 版本 | API 级别 | 对 AAPS（旧版）表盘的影响                                                                                                                                                                                                    |
| ----------------------- | ------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Wear OS 6               | Android 16    | 36     | **Legacy watchfaces no longer available** — AAPS installs a [Watch Face Format watchface](#wearos-aaps-v4-watchface) instead: your custom watchface, the AAPS V4 complications watchface or the Overview watchface |
| Wear OS 5               | Android 14    | 34     | **严重** - 活动（交互）模式经常失败，小工具停止更新，动画停止                                                                                                                                                                                 |
| Wear OS 4               | Android 13    | 33     | **中等** - 被限速、漏掉更新、部分功能失败                                                                                                                                                                                           |
| Wear OS 3.0 / 3.2 / 3.5 | Android 11    | 30     | **低** - 仍支持旧引擎                                                                                                                                                                                                     |

如果您的手表运行的版本上 AAPS 表盘不可靠，您可以改为在兼容的表盘上通过**小工具**显示 AAPS 数据，或者使用 [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) 配合小工具，数据由 **AAPS** 的[外部配套应用](#external-companion-apps)插件提供。在 **Wear OS 6 及更新版本**上，AAPS 会安装一个用新格式构建的替代表盘，见下文。

(wearos-aaps-v4-watchface)=

### Wear OS 6 及更新版本：AAPS 安装的表盘

运行 **Wear OS 6 或更新版本**的手表无法把经典的 AAPS 表盘作为表盘运行。 For these watches the AAPS watch app brings three watchfaces built in Google's new **Watch Face Format**. Wear OS lets an app install only **one** watchface, so you choose which one is on the watch:

- **自定义表盘**（默认）：显示您在手机上用**加载表盘**加载的自定义表盘（见[更改为 AAPS 表盘](#WearOS_changing-to-AAPS-watchface)）。手表把您的设计作为一张图片绘制，因此所有现有的自定义表盘都能使用。自定义表盘可能定义的小工具位置在这张图片中**不可用**，因为 Wear OS 只向真正的表盘提供小工具数据。长按表盘可进入它唯一的设置：息屏显示时显示普通时钟，还是显示调暗的您自己的设计。
- **小工具表盘**（**AAPS V4** 表盘）：它的**七个小工具位置**已**预先配置好 AAPS 数据**：血糖值、IOB、COB、[血糖图表小工具](#Watchfaces-complications)、基础率 / 临时目标，以及左上角位置的**运行模式**图标（点击它可以在手表上更改闭环模式）。点击顶部的时间可以打开手表的闹钟应用。您可以在表盘编辑器中更改每个位置显示的内容。
- **Overview watchface** {bdg-info}`AAPS 4.0.2+`: a simple watchface that is easy to read and looks like the overview on the phone. It shows the BG circle, IOB, COB and one line for what the loop does with insulin now. See [Overview watchface](#wearos-overview-watchface).

You choose on the phone: open the **Wear** plugin and look under **Watchface installed on watch**. 只有在连接了 Wear OS 6 或更新版本的手表时，才会显示此卡片。

{bdg-info}`AAPS 4.0.2+` Each watchface has a card with a preview picture and a short description. Swipe sideways to see the other cards. The card of the watchface that is on the watch has a frame and the text **On the watch**. To change the watchface, tap **Use on watch** on another card. (**AAPS** 4.0.1 and older show a list with the first two watchfaces.)

![Wear plugin with the watchface cards, the Overview watchface is on the watch](../images/wearos/wear_plugin_watchface_cards.png)

**AAPS** 会要求您确认，因为手表会立即更换表盘。 When you change from the **Complications watchface** or the **Overview watchface** to another watchface, the complications you changed in the watch face editor go back to the defaults. The confirmation says so. The buttons for a custom watchface (**Load Watchface** and the others) are shown only while the **Custom watchface** card is in view. If you load a custom watchface while another watchface is on the watch, **AAPS** reminds you to select **Custom watchface**.

A card can show **Update AAPS on the watch to use this watchface** in the place of the button. Then the **AAPS** app on the watch is older than the one on the phone. Install the same version of **AAPS Wear** on the watch.

- AAPS 手表应用第一次在这类手表上运行时，所选的表盘会**自动安装并激活**，并会随手表应用一起**自动更新**。
- 如果您删除了表盘，手表上 AAPS **主菜单**的底部会出现**安装表盘**一项，点击它即可重新安装。

连接的是运行 Wear OS 5 或更旧版本的手表时，**表盘已安装到手表**卡片完全不会显示（它所依赖的机制需要 Wear OS 6）；经典表盘在那里照常运行。

(wearos-complications-watchface-setup)=

### 小工具表盘：推荐设置

**小工具表盘**有七个小工具位置。长按表盘，点击**自定义**，然后为每个位置选择一个数据来源。位置的编号与表盘编辑器中相同：**1** 左，**2** 中，**3** 右，**4** 图表，**5** 底部，**6** 左上，**7** 右上。

| 默认设置                                                                | 备选设置                                                                    |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| ![小工具表盘，默认设置](../images/wearos/complications_watchface_default.png) | ![小工具表盘，备选设置](../images/wearos/complications_watchface_alternative.png) |

| 位置 | 位置 | 默认                              | 备选                   |
| -- | -- | ------------------------------- | -------------------- |
| 1  | 左  | IoB 图标                          | CoB & IoB            |
| 2  | 中  | 血糖                              | 血糖                   |
| 3  | 右  | CoB 图标                          | 基础率 & 目标             |
| 4  | 图表 | 血糖图表                            | 血糖图表                 |
| 5  | 底部 | 基础率 & 目标                        | 上传器/手机电池             |
| 6  | 左上 | 运行模式                            | 运行模式                 |
| 7  | 右上 | 上传器/手机电池，或 **AAPS 警报延后**的应用快捷方式 | **AAPS 警报延后**的应用快捷方式 |

**AAPS 警报延后**快捷方式要从手表自带的**应用快捷方式**小工具中选择。点击它会延后手机上正在响的警报。

```{tip}
在手表上打开 **息屏显示**（**设置** > **显示**）。这样，手腕放下时表盘仍会显示您的血糖，而不是黑屏或普通时钟。
```

```{admonition} No complication data while the watch is locked
:class: note
如果在 **设置** > **安全和隐私** 下设置了 **锁定类型**，手表锁定时会隐藏小工具数据，表盘上的位置会显示为空，直到您解锁。要让数据保持可见，请在同一菜单中关闭 **隐藏信息**。
```

(wearos-overview-watchface)=

### Overview watchface

{bdg-info}`AAPS 4.0.2+`

The **Overview watchface** is a simple watchface that is easy to read. It looks like the overview on the phone, so you do not have to learn two pictures. To put it on the watch, see [the watchface AAPS installs](#wearos-aaps-v4-watchface).

| Watchface                                                      | Carbs for later                                                                                 | Always-on display                                                                                 |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| ![Overview watchface](../images/wearos/overview_watchface.png) | ![Overview watchface with carbs for later](../images/wearos/overview_watchface_carbs_later.png) | ![Overview watchface on the always-on display](../images/wearos/overview_watchface_always_on.png) |

What it shows:

- **The BG circle** of the overview: the glucose value, the delta, the age of the reading and the trend. The running mode arrow and the SMB mark are on the ring, as on the phone.
- **IOB** and **COB** below the circle. Carbs that you entered for a later time show in the place of the name **COB**, for example "32 g later".
- **Insulin now**: one line for what the loop does with insulin now. It shows the temp basal in % and the last SMB. While the loop does not run (suspended, disconnected or disabled), it shows the time left. For a mode without an end it shows the name of the mode.
- **Two side bars** at the edge of the screen. By default the left bar shows the battery of the **AAPS** phone and the right bar shows the insulin left in the reservoir.

A tap opens the related screen of the watch app:

| Tap on                 | Opens                 |
| ---------------------- | --------------------- |
| The BG circle          | _血糖图表_                |
| The running mode arrow | _Running mode picker_ |
| IOB                    | _大剂量_                 |
| COB                    | _Wizard_              |
| The insulin now line   | _Loop Status_         |

These are the taps with **Complication Tap Action** left at **Default**, see [Complication related settings](#WearOsSmartwatch-complication-settings). While **Wear control** is off on the phone, the running mode arrow, IOB and COB open the main menu.

**Side bars.** Long-press the watchface, tap **Customize** and pick a data source for **Left of the circle** and **Right of the circle**. A side bar shows a complication that has a gauge, such as [Uploader/Phone Battery or Reservoir](#Watchfaces-complications). A gauge of the watch itself, for example the watch battery, also works. Only the two side bars can be changed. The other parts of the watchface are fixed.

**Always-on display.** The always-on display shows the time and the same BG circle, dimmer, with the reading in white. Two switches in the watch face editor show or hide the other parts: **Always-on: IOB and COB** and **Always-on: insulin now**. Both are on by default. The side bars are not shown on the always-on display. The age of the reading counts up by itself, also while the watch sleeps.

**Old data.** A reading that is older than 12 minutes has a line through it. When the watch got no data from the phone for 12 minutes, the running mode arrow and the SMB mark go. The insulin now line is then empty, and IOB and COB show "--".

### Wear OS 3

使用[Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV)、Easy Fire Tools（下文介绍）或ADB安装**AAPS Wear​** APK。  
**AAPS Wear**功能无限制。

(BuildingAapsWearOs-WearOS5)=

### Wear OS 4 和 Wear OS 5

例如：**尚未**更新到 Wear OS 6 的 Galaxy Watch 4、5、6、7 和 Ultra，或 Pixel Watch。请在 **设置** > **关于手表** > **软件** 下查看版本。

使用 [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) 安装 **AAPS Wear** apk（Wear OS 5 请参考[此视频](https://www.youtube.com/watch?v=yef_qGvcCnk)）。所有 **AAPS Wear** 功能都可以使用，但经典的 **AAPS** 表盘会受到上表所述的限制：在 Wear OS 4 上被限速，在 Wear OS 5 上经常失败。

```{admonition} Wear OS 5
:class: warning
在 Wear OS 5 上，必须在安装 Wear 应用后立即用 Wear Installer 2 选择 AAPS 表盘：安装结束时，安装程序会提供 **AAPS（自定义）** 表盘。如果您不小心切换到了其他表盘，请重新安装一次。可能无法更改表盘设置（深色、匹配分隔线等）。

如果经典表盘目前可以正常使用，请**关闭手表的自动更新**：下一次固件更新很可能会使它无法使用。如果您仍然更新到了 Wear OS 6，请阅读上面的部分：**AAPS** 随后会安装它自己的新格式表盘。
```

如果表盘太不可靠，可以考虑改用 [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler) 配合小工具。它需要在 **AAPS** 中启用[外部配套应用](#external-companion-apps)插件。

### Wear OS 6 及更新版本

例如：使用 One UI 8 Watch 的 Galaxy Watch 4 及更新型号，2025 年更新后的 Pixel Watch。大多数 Galaxy 和 Pixel 手表都已收到此更新。

使用 [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) 安装 **AAPS Wear** apk。经典表盘不可用；**AAPS** 会自动安装在手机上选择的表盘，见 [AAPS 安装的表盘](#wearos-aaps-v4-watchface)。 **AAPS Wear** 功能无限制。

## 如何将 Samsung Galaxy Watch 4 智能手表与 **AAPS** 配合设置

本节假设您完全不了解智能手表，并为您提供有关热门手表**Galaxy Watch 4**的基本指导，随后是逐步在手表上安装**AAPS**的指南。

_本指南是针对运行 Wear OS 3 的 Galaxy Watch 编写的。_在 Wear OS 4 及更新版本上，当手机或电脑通过 ADB 连接时，手表会要求输入**配对码**。 Wear Installer 2 和[下文](#BuildingAapsWearOs-WearOS5-TShoot)的终端步骤都支持这一点。

这里是针对[Galaxy Watch 5](https://www.youtube.com/watch?v=Y5upzOIxwTU)和[Galaxy Watch 6](https://www.youtube.com/watch?v=D6bq20KzPW0)的基本设置指南。

## 智能手表基本操作

按照上面的视频完成手表的基本设置后，在手机上进入 Play 商店并下载以下应用： “Galaxy Wearable”、“Samsung”，以及 “Easy Fire tools” 或 “Wear Installer 2” 二者之一。

YouTube上有许多第三方视频可以帮助您熟悉新智能手表，例如：

[https://www.youtube.com/watch?v=tSVkqWNmO2c](https://www.youtube.com/watch?v=tSVkqWNmO2c)

“Galaxy Wearable”应用中也包含有说明手册部分。在手机上打开Galaxy Wearable，搜索手表，尝试将手表与手机配对。根据您的版本，系统可能会提示您从 Play 商店再安装一个应用 “galaxy watch 4 plugin”（下载需要一段时间）。在手机上安装此应用，然后再次尝试在Wearable应用中配对手表和手机。完成一系列菜单并勾选各种偏好设置。

## 设置Samsung账户

您需要确保用于设置Samsung账户的电子邮件账户的出生日期表明用户年满13岁，否则Samsung权限将非常难以批准。如果您为未满13岁的孩子提供了一个Gmail账户，并且正在使用该电子邮件地址，则不能简单地将其更改为成人账户。一种解决方法是修改当前出生日期，使其当前年龄为12岁364天。第二天，账户将转换为成人账户，您可以继续设置Samsung账户。

(remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)=

## 将**AAPS** Wear应用传输到您的**AAPS**手机上。

您可以通过以下方式之一将Wear.apk从Android Studio加载到手机上：

a) 使用 USB 数据线将 **AAPS** wear apk 文件放到手机上，然后“侧载”到手表上。将Wear.apk通过USB传输到手机的下载文件夹中；或

b) 将Wear.apk从Android Studio剪切并粘贴到您的Gdrive上。


您可以使用以下任一工具将 AAPS 侧载到手表上： 1) Wear Installer 2 2) Easy Fire tools 3) Android Debug Bridge（ADB） 这里我们推荐 Wear Installer 2，因为视频中的说明和流程非常清楚，讲解得很好。如果 Wear Installer 2 对您不起作用，请尝试 Easy Fire Tools 或 ADB，两者在下文中都有介绍。

### 使用Wear Installer 2将手机上的**AAPS** Wear侧载到手表上

 ![Wear Installer 2 应用图标](../images/wearos/wear_installer2_icon.png)

Wear Installer 2由[Malcolm Bryant](https://www.youtube.com/@Freepoc)开发，可以从Google Play下载到您的手机上，并可用于将AAPS Wear应用侧载到手表上。该应用包含一个方便的“如何侧载”的[视频](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV)。

```{tip}
对于Wear OS 5手表，请参考[此视频](https://www.youtube.com/watch?v=yef_qGvcCnk)。故障排查见[下文](#BuildingAapsWearOs-WearOS5-TShoot)。
```

视频提供了所有需要的细节（最好在另一台设备上打开视频，这样您可以边看边设置手机）。

如视频中所述，完成后，请关闭手表上的ADB调试，以避免耗尽智能手表的电池。

Wear OS 5以下设备可选方案：

### 使用 Easy Fire tools 将 **AAPS** wear 侧载到手表上

1)   从 Play 商店将 _[Easy Fire Tools](https://play.google.com/store/apps/details?id=de.agondev.easyfiretools&hl=en)_ 下载到手机上

![image](../images/wearos/easyfire01.png)

2)  在手表上开启开发者模式（手表设置完成并连接到手机之后）：

进入 **设置** > **系统** > **关于** > **版本**（不同品牌手表的菜单名称不同，在某些手表上是 **关于手表** > **软件信息** > **软件版本**）。

![image](../images/wearos/easyfire02.png)

快速点击 **版本号**（或 **软件版本**）几次，直到出现提示，告诉您已处于开发者模式。

![image](../images/wearos/easyfire03.png)

返回 **设置** > **系统**：现在会显示一个新的 **开发者选项** 菜单。

在 **开发者选项** 中，打开 **ADB 调试** 和 **无线调试**，并确认提示。随后，无线调试会显示手表的 **IP 地址和端口**，类似于：**192.168.1.214** : 5555。您只需要 IP 地址（这里是 **192.168.1.214**），不需要冒号后面的端口号。请注意，IP 地址可能会变化，例如每次您为 AAPS 换用新手机时。

![image](../images/wearos/easyfire04.png)

第 3 步）在手机上的 Easy Fire tools 中输入 IP 地址，_例如_ **192.168.1.214**（打开左侧的汉堡菜单，进入设置并输入 IP 地址）。

![image](../images/wearos/easyfire05.png)

然后点击右上角的插头插座图标。连接成功后会变成绿色。

![image](../images/wearos/easyfire06.png)


第 4 步）按照[此处](https://wearablestouse.com/blog/2022/01/04/install-apps-apk-samsung-galaxy-watch-4/?utm_content=cmp-true)的说明，使用 Easy Fire tools 将 aaps-wear.apk 侧载（即传输）到智能手表上


![image](../images/wearos/easyfire07.png)


(BuildingAapsWearOs-WearOS5-TShoot)=

### 使用终端
将智能手表和电脑连接到同一个 Wi-Fi 网络。

- 安装 ADB，请从以下地址下载： https://developer.android.com/tools/releases/platform-tools
- 打开终端。
- 在 Windows 上，在 `C:` 盘下新建一个名为 `adb` 的文件夹。打开您在上面下载的 `platform-tools-latest-windows.zip` 文件。将 `platform-tools` 中的所有文件复制到 `C:\adb`，并用命令提示符打开此文件夹（右键点击，选择“在终端中打开”）。输入以下命令，将路径设置为 ADB 所在的文件夹： `setx PATH "%PATH%;C:\adb"`
- 在 Mac 上，您可以使用 homebrew，而不必手动安装： `brew install android-platform-tools`

在手表上：
- 进入 设置 → 关于手表 → **软件信息**
- 点击 软件版本 7 次，直到看到已开启开发者模式的提示。
- 进入 设置 → 开发者选项。启用 **ADB 调试**
- 进入 设置 → 开发者选项 → 无线调试 → **配对新设备**

您会看到出现 Wi-Fi 配对码以及 IP 地址和端口：

![手表屏幕显示 Wi-Fi 配对码以及 IP 地址和端口](../images/wearos/watch_wifi_pairing_code.png)

- 在终端中输入： `adb pair ipaddress:port` 例如： `adb pair 10.10.1.125:36299`
- 系统会要求您输入配对码。输入配对码。
- 您会看到如下回应：<br> `Successfully paired to 10.10.1.125:36299 [guid=adb-RXXXW20LMKJY-eh5zBj]`<br>
- 在终端中输入：<br>`adb devices`。<br>您应该会看到类似以下内容：<br> `List of devices attached`<br> `10.10.1.125:36299  offline`<br> `adb-RFAW20LMKJY-eh5zBj._adb-tls-connect._tcp   device`<br>

- 现在进入电脑上存放 Wear apk 的文件夹，然后输入<br> `adb install wear-full.apk` <br>并将 wear-full.apk 替换为您的 apk 文件名。
- 您会看到：<br> `Performing Streamed Install`<br> `Success`


(wear-os-5-troubleshooting)=

### Wear OS 5通用故障排查

- 请勿使用Wi-Fi热点共享。该方式无法使用。
- 无需在手机上启用ADB调试（仅需在手表端开启）。请在手机设置中关闭ADB调试功能。
- 确保设备处于同一局域网（避免使用访客网络）
- 请确保手表和手机处于同一Wi-Fi网络下，特别注意使用Wi-Fi中继器或接入点可能引发连接问题。
- 确保设备靠近主路由器，必要时重启设备。

**配对流程:**

- 手表端：记录无线调试显示的IP地址
- Wear Installer：在 Wear Installer 应用中输入 IP。
- 选择"新配对"，记录配对码与端口号
- Wear Installer：输入配对码 + 空格 + 端口号。
- Wear Installer应显示"配对成功"。若未显示，请退出Wear Installer后重新尝试。

完成配对后即可安装AAPS wear apk：

- 退出/关闭后重新启动Wear Installer。
- 进行无线调试时，请记录IP地址与端口号，并确保在Wear Installer中核对并输入该IP地址及端口号。
- 注：此端口号与配对所用端口号不同！

## 从**AAPS**设置手表与手机的连接

最后一步是在手机上配置 **AAPS**，使它能与手表上的 **Wear.apk** 交互。为此，请启用手表（Wear）插件：

* 打开手机上的**AAPS**

* 打开左上角的**菜单**（☰），进入 **配置** > **通讯**

* 勾选 **手表**（Wear）复选框

![配置 > 通讯，已启用 Wear](../images/v4/Configuration/configuration_communication_wear.png)

要从手表输注大剂量或执行其他操作，还需要在[设置 > 手表](#preferences-wear)中打开**穿戴控制**。

要更换为其他 **AAPS** 表盘，请在手表主屏幕上长按 表盘，然后点击 **自定义**。然后向右滑动，直到您看到所有**AAPS**表盘。

如果已成功将**AAPS** Wear.apk侧载到智能手表上，它将如下所示：


![手表插件显示已连接的 Galaxy Watch，以及手表上的 AAPS 应用](../images/wearos/wear_apk_installed.png)


对于某些智能手表（例如 Samsung Galaxy），必须**打开** Samsung Galaxy 高级功能下的“远程连接”，才能通过 Wi-Fi 远程使用 **Wear.apk** 和 **AAPS**。

![Galaxy Wearable，高级功能，远程连接已打开](../images/wearos/galaxy_wearable_remote_connection.png)

(wear-os-watch-phone-communication)=

### 排查**AAPS**手表与**AAPS**手机之间的通讯问题

1.  如果EasyFire tools无法连接或您收到“授权失败”>检查IP地址是否正确输入。
2.  检查智能手表是否已连接到互联网（而不仅仅是通过蓝牙连接到手机）。
3.  检查**AAPS**手机和智能手表是否已在Samsung应用中配对或链接。
4.  重启手机和智能手表（即关闭并重新打开）也可能有所帮助。
5.  如果您已经把 Wear.apk 下载到手机上，但没有收到任何血糖数据，请_检查_您侧载到手表上的 **AAPS** Wear apk 是否正确：浏览器构建的手表应用是 `aaps-wear-….apk` 文件，见[构建 AAPS Wear OS 应用](../WearOS/BuildingAapsWearOS.md)。如果您安装的文件是以下任一种： a) **AAPSClient** Wear apk（而手机上运行的是 **AAPS**）； b) `.aab` 文件；或 c) 文件名中带有 ‘debug’ 的文件， 说明您在构建时没有选择正确的 Wear OS apk。
6.  检查您的路由器是否将设备彼此隔离。

更多故障排除提示请见[此处](https://freepoc.org/wear-installer-help-page/#:~:text=If%20you%20are%20having%20problems,your%20phone%20and%20your%20watch.)。

(WearOS_changing-to-AAPS-watchface)=

## 在您的WearOS手表上更改为AAPS表盘

在标准构建的AAPS Wear OS APK中有多个表盘可供选择。一旦您在手表上安装了AAPS Wear APK，它们将可用。以下是选择表盘的步骤：

1. 在您的手表上（假设是 WearOS），长按当前表盘以调出表盘选择器屏幕，并一直向右滚动，直到您看到“添加表盘”按钮，然后选择它

![表盘选择器和“添加表盘”按钮](../images/wearos/watchface_add.png)

2. 在列表中滚动，直到找到“AAPS（自定义）”（根据手表不同，已安装应用的表盘会列在“已下载”部分下，或按应用分组），然后点击图片中间，把它添加到当前表盘的快捷列表中。不用担心“AAPS（自定义）”表盘的当前外观，我们将在下一步中选择您喜欢的皮肤。

![AAPS 表盘列表，包含 AAPS（自定义）](../images/wearos/watchface_list_aaps.png)

3. 现在在手机上打开 AAPS，并打开手表插件：**配置** > **通讯** > **手表** > **打开插件**（如果 **手表** 尚未启用，请先勾选它）。

![带有自定义表盘卡片的手表插件](../images/wearos/wear_plugin_custom_watchface.png)

4. 点击“加载表盘”按钮，并选择你喜欢的表盘。

![选择自定义表盘列表](../images/wearos/select_custom_watchface.png)

5. 检查您的手表，“AAPS（自定义）”表盘现在应该显示您选择的皮肤。给它几秒钟刷新。现在手机上的 **手表** 屏幕会显示已加载表盘的名称及其预览。**信息表盘** 列出表盘的详细信息和其中包含的字段，**更多表盘** 会打开[交换网站](../ExchangeSiteCustomWatchfaces/index.md)，您可以在那里下载其他自定义表盘。您现在可以长按表盘，然后点击表盘图像上的“自定义”按钮，来自定义小工具等。

```{admonition} Complications on a custom watchface
:class: note
使用 3.0 或更新版本的自定义表盘格式制作的自定义表盘最多可包含五个小工具位置，其位置和大小由表盘定义（**小工具布局**）。在手表上长按表盘，点击 **自定义**，然后点击 **小工具 1** 到 **小工具 5**，为每个位置选择显示的数据来源。手表上的 AAPS 应用在 **设置** > **AAPS（自定义）** 下也列出了相同的行；在那里点击其中一行会打开同一个选择器。**小工具类型优先级** 决定当数据来源提供多种类型时，一个位置优先显示数值或仪表、文字，还是图标。更改后的优先级只在您下次为该位置选择数据来源时生效。

这些位置只在运行 **Wear OS 5 或更旧版本** 的手表上有效，因为在那里自定义表盘作为真正的表盘运行。在 **Wear OS 6 及更新版本** 上，自定义表盘以图片形式显示，没有小工具位置，也不需要上面的第 1 步和第 2 步：请确保在手机 **手表** 插件的 **表盘已安装到手表** 下选择了 **自定义表盘**（见 [AAPS 安装的表盘](#wearos-aaps-v4-watchface)）。
```

## AAPSv2 表盘 - 图例

![AAPSv2 表盘图例](../images/wearos/Watchface_Legend.png)

A - 上次闭环运行以来的时间

B - 持续葡萄糖监测（CGM）读数

C - 自上次CGM读数以来的分钟数

D - 与上一次 CGM 读数相比的变化（单位为 mmol 或 mg/dL）

E - 过去15分钟内CGM读数的平均变化

F - 手机电量

G - 基础率（标准速率期间以U/h显示，临时基础率（TBR）期间以%显示）

H - 血糖影响（BGI） -> 仅根据胰岛素活性，血糖“应该”上升或下降的程度。

I - 碳水化合物（活性碳水化合物|未来的e-carbs）

J - 活性胰岛素（来自大剂量|来自基础量）
