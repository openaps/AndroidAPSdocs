# 远程控制AAPS

```{contents} In this page
:backlinks: entry
:depth: 2
```

有四种高度有效的工具可用于远程管理**AAPS**：

1) [SMS commands](#RemoteControl_SMS-Commands) (follower phone can be either Android or iOS), 2) [AAPSClient](#RemoteControl_aapsclient) (follower device is an Android phone or tablet, or a Windows, Mac or Linux computer; on an iPhone you [build the app yourself](#aapsclient-iphone)) 3) [Nightscout](#RemoteControl_nightscout) (Android, iOS or other computer/device), mainly for following: see the note on [client control](#client-master-control) in that section.  
4) [Smartwatches](#RemoteControl_smartwatches) (Android)

前三种大多适用于照护者/家长，但智能手表对照护者/家长**以及**成人糖尿病患者本身都非常有用。

![image](../images/remote_control_and_following/AAPS_overview_remote_control_01.png)

(RemoteControl_SMS-Commands)=

## 1) 短信指令

请参见专门的[短信指令](../RemoteFeatures/SMSCommands.md)页面。

(RemoteControl_aapsclient)=
## 2) AAPSClient

**AAPSClient** 的外观与 **AAPS** 本身非常相似，为照护者提供相同的界面和按钮，用于向 **AAPS** 远程发送命令：

![AAPSClient 主屏幕](../images/v4/AapsClient/aapsclient_home.png)

(remotecontrol-aapsclient-versions)=
### 关于 AAPSClient、AAPSClient2 和 AAPSClient3

客户端应用有 3 个版本：**AAPSClient**、**AAPSClient2** 和 **AAPSClient3**。它们的工作方式相同。唯一的区别是，它们可以同时安装在同一部关注者手机上。

只关注一个人的照护者只需要 **AAPSClient**。如果要关注并远程控制第二个人（此人有自己的 **Nightscout** 网站和自己的 **AAPS** 手机），请再安装 **AAPSClient2**；第三个人则安装 **AAPSClient3**。每个应用都要单独设置，并单独与所关注的人的 **Nightscout** 网站和 **AAPS** 手机[配对](#aapsclient-pairing-with-the-master)。

为了区分这些应用，有些元素使用不同的颜色：**AAPSClient** 为黄色，**AAPSClient2** 为蓝色，**AAPSClient3** 为绿色。这些元素是应用图标、小部件背景，以及应用主屏幕上的 **AAPS** 状态部分。 <br/> 注意：小部件背景的不透明度可以在小部件配置中设置。不透明度较低时，很难看清颜色。

![AAPSClient、AAPSClient2 和 AAPSClient3 的小部件和状态部分颜色](../images/remote_control_and_following/AAPSClient_and_AAPSClient2.png)

### 下载与安装

**AAPSClient**可以安装在单个手机或多个跟随者手机上（即家长1的跟随者手机和家长2的跟随者手机），以便两位护理人员都能获得访问权限并远程控制患者的**AAPS**手机。

To download **AAPSClient**, navigate to the [GitHub repository](https://github.com/nightscout/AndroidAPS/releases/) and click on the asset **“app-AAPSClient-release_x.x.x.x”** (it may be a newer version to that shown in the screenshot below):

![image](../images/remote_control_and_following/AAPSClient_download_02.png)

然后转到计算机上的_downloads_。 On Windows, _downloads_ will show in the right hand ribbon:

![image](../images/remote_control_and_following/AAPSClient_download_folder_03.png)

下载完成后，点击_在文件夹中显示_以定位文件。

**AAPSClient** apk现在可以通过以下方式传输：

通过USB数据线传输到跟随者手机上；或者， 拖动到Google Drive文件夹中，然后点击“app-AAPSClient-release”文件将其添加到跟随者手机。

Should you be needing **AAPS** for yourself, and **AAPSClient** for monitoring someone else, you will need to build **AAPSClient** yourself instead of downloading it from the GitHub repository as described above. 原因是您无法在同一部手机上安装由不同密钥签名的**AAPS**与**AAPSClient**应用。 <br/> 自行构建 **AAPSClient** 时，请遵循与[常规 AAPS 构建](../SettingUpAaps/BuildingAaps.md)相同的流程。在**生成已签名的应用捆绑包或APK**页面时，请选择**aapsclientRelease**而非**fullRelease**。

当您在一部关注者手机上安装多个客户端应用（**AAPSClient**、**AAPSClient2**、**AAPSClient3**）时，也适用同样的规则：它们都必须用**同一个密钥**签名。否则 Android 会拒绝安装第二个应用（错误 `INSTALL_FAILED_DUPLICATE_PERMISSION`）。

### 同步：AAPSClient 和 AAPS 的设置

Once the __AAPSClient__ apk is installed on the follower phone, make sure **NSClientV3** is set up the same way on both phones for Nightscout 15 (see the [update notes](../Maintenance/UpdateToNewVersion.md)). 下面的示例显示了使用 NSClientV3 和 Nightscout 15 的同步设置；__AAPS__ 中也有其他数据来源（例如 xDrip）。

在 **配置** > **通讯** 中，用户通过 __NSClientV3__（使用 v3 API）将数据与 Nightscout 同步，__AAPS__ 和关注者手机的设置方式相同。

![配置 > 通讯，已选择 NSClientV3](../images/v4/Configuration/configuration_communication.png)

用户必须在两部手机上都设置 NSClientV3，确保 AAPS 手机和 AAPS Client 手机__两者__互相同步。在关注者手机上，也可以改为扫描 **AAPS** 显示的二维码来完成，请参阅下文的[将 AAPSClient 与 AAPS 配对](#remotecontrol-pairing)：

- 在 NSClientV3 的 **设置** 中输入您的 **Nightscout URL(网址)**

- 在同一设置中输入您的 **Nightscout 访问令牌**。请按照[此处](https://nightscout.github.io/nightscout/security/#create-a-token)的说明操作。在 **AAPS** 手机上使用**管理员令牌**：有了它，**AAPS** 会为每部关注者手机生成一个自己的令牌。

- Enable **Use websockets** on **both** phones. Websockets are **mandatory** for remote control from **AAPSClient**, on both phones. Without them, **AAPSClient** can follow **AAPS** but cannot control it. 在两部手机上，它们还能加快同步，代价是电池消耗略高一些。

  Your Nightscout host must support websockets. If the websocket connection keeps dropping, remote control does not work. See [Troubleshooting NSClient](../GettingHelp/TroubleshootingNsClient.md).

![设置 > NSClientV3，包括 Nightscout URL、Nightscout 访问令牌和使用 websockets](../images/preferences/settings_nsclient.png)


用户应确认 __AAPSClient__ 和 __AAPS__ 在各自手机的 **NSClientV3** 界面中都显示“已连接”。此时 **AAPSClient** 会跟随 **AAPS**（血糖、治疗、配置文件），但还不能控制它：请按下文所述将两部手机配对。

(remotecontrol-pairing)=
### 将 AAPSClient 与 AAPS 配对（远程控制）

从 **AAPS** 版本 4 开始，**AAPSClient** 通过安全的**已配对**连接控制 **AAPS**。仅有同步是不够的：在手机配对之前，**AAPSClient** 只显示 **管理**，其中只有只读的 **配置文件** 和 **与主机配对**。

1. 在 **AAPS** 手机上，打开 **管理 → 已授权的客户端**，然后打开 **允许客户端控制**（默认关闭，在简单模式下始终开启）。
2. 点击 **+**，输入关注者手机的名称，选择设置方式，并选择它的**角色**：
   - **二维码：Nightscout 和配对** — **AAPS** 显示一个二维码，扫描一次即可在关注者手机上设置 Nightscout 并完成配对。这需要在 **AAPS** 手机的 NSClientV3 设置中使用管理员令牌。
   - **PIN** — 适用于没有摄像头、并且已经连接到 Nightscout 的关注者手机：请记下一次性 **PIN** 码（有效期约两分钟）。
3. 在 **AAPSClient** 手机上扫描二维码（在设置向导中，或在 **管理 → 与主机配对 → 扫描二维码** 中），或者打开 **管理 → 与主机配对** 并输入 PIN 码。确认。

然后关注者手机会在 **已授权的客户端** 列表中显示为 **已激活**，**AAPSClient** 会显示 **治疗**、**情景** 和 **管理**。关注者手机会获得自己的 Nightscout 令牌，只带有它需要的权限。完整的步骤（包括截图和故障排除）请见[主机 ↔ 客户端控制](#client_master_master_setup)。

检查设置是否有效：在 **AAPSClient** 上输入碳水化合物，确认显示的数量，然后检查这条记录是否出现在两部手机的 **治疗** 中。

(remotecontrol-nightscout-access-token)=

### “Nightscout 访问令牌”配置问题的故障排除

“Nightscout 访问令牌”的具体配置可能有所不同，取决于您的 Nightscout 是否是付费托管的网站。

如果 **AAPS** 无法接受“Nightscout 访问令牌”，而您使用的是付费托管的 Nightscout 网站，您可以先联系您的 Nightscout 服务商，询问如何解决“Nightscout 访问令牌”的问题。否则，请联系**AAPS**小组，但在这样做之前，请仔细检查您是否已正确按照[此处](https://nightscout.github.io/nightscout/security/#create-a-token)的说明操作。

### AAPSClient 提供的功能

配对后，**AAPSClient** 为照护者提供的界面与 **AAPS** 本身几乎相同：

- **治疗**：胰岛素大剂量、碳水化合物和大剂量向导。
- **情景**：启动和停止[情景](../DailyLifeWithAaps/Scenes.md)。
- **管理**：配置文件、胰岛素设置、临时目标、快速向导、自动化、食物、部位轮换、配对以及正在运行的临时基础率。
- **主菜单**：治疗历史、历史浏览、统计、维护、配置。

**AAPSClient** 上没有泵，也没有目标（Objectives）。详细说明请见 [AAPSClient 应用](AapsClient.md)。

**AAPSClient** 让照护者可以通过移动网络或互联网远程完成大多数可直接在 **AAPS** 中进行的调整，**包括胰岛素大剂量**。每个命令都会签名，并通过 Nightscout 发送到 **AAPS** 手机；AAPS 手机会对照自己的数据检查命令、对其进行限制、显示自己的确认界面，然后才执行。 **AAPSClient** _可以_比[短信指令](../RemoteFeatures/SMSCommands.md)快得多，尤其是对于需要身份验证的命令。

客户端控制开启时，通过其他方式（例如 Nightscout 网站）在 Nightscout 中输入的治疗不会被执行：这时 **AAPS** 处于[强化模式](#client-master-control-hardened-mode)，只接受来自已配对客户端的更改。客户端控制关闭时，只有在 [NSClient 首选项的同步部分](#Preferences-nsclient-synchronization) 中启用了相应的 **接收** 选项，这些治疗才会被执行。

只有在您的同步运行良好时（_即_您没有看到不需要的数据变化，例如临时目标、临时基础率等自行改变），才建议通过 **AAPSClient** 进行远程控制。

### AAPSClient与智能手表选项

智能手表是帮助管理孩子**AAPS**的非常有用的工具。有几种不同的配置可选。如果照护者的手机上安装了 **AAPSClient**，可以下载 [**AAPSClient WearOS** 应用](https://github.com/nightscout/AndroidAPS/releases/)，并安装在与家长手机连接的兼容智能手表上。它会显示当前血糖和闭环状态。 **AAPSClient** 与 **AAPS** 配对后，手表上的操作（包括大剂量、碳水化合物、临时目标和配置文件更改）会通过 **AAPSClient** 转发给 **AAPS**，由 AAPS 确认并执行：请参阅[客户端上的 Wear OS](#clientmastercontrol-wear-os-on-a-client)。您可以在[此处](#remotecontrol-smartwatches)阅读有关智能手表的更多信息。

(RemoteControl_nightscout)=
## 3) Nightscout

Nightscout不仅是“云”中的服务器，还有专用的**Nightscout**应用，可以直接从iPhone的App Store下载。 If you have an Android follower phone, there is not a dedicated Nightscout app and it is better to use [**AAPSClient**](#RemoteControl_aapsclient), or, if you only want to follow, and not send treatments you can download and install the [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) app from the Playstore.

在iPhone上安装**Nightscout**应用后，打开应用并按照设置提示操作，输入您的Nightscout地址（见下方左侧）。此形式可能因您的Nightscout托管方式而异。（_例如_ http://youraddresshere.herokuapp.com ） 然后输入您的Nightscout API密钥（见下方右侧）。如果没有提示您输入API密码，则需要点击应用顶部的挂锁来输入：

![image](../images/remote_control_and_following/remote-control-24.png)

有关设置的更多信息可直接从[Nightscout](https://nightscout.github.io/nightscout/discover/)获取

首次登录时，您将看到一个非常简单的显示。通过选择右上角的“汉堡菜单”并向下滚动来自定义显示选项：

![image](../images/remote_control_and_following/remote-control-25.png)

向下滚动到“设置”。您可能希望将“刻度”更改为“线性”，因为BG显示的坐标轴默认值刻度是对数刻度，并在“使用基础率”下选择“default”，以便显示泵基础量。

![image](../images/remote_control_and_following/remote-control-25b.png)

选择您所需的选项。如果您使用其他应用进行警报，请取消选中警报。

![image](../images/remote_control_and_following/remote-control-26.png)

继续向下滚动，直到到达“显示插件”。

您需要确保选中了“护理面板（careportal）”，并且还可以选择各种其他指标（最有用的是：IOB、care portal、pump、cannula age、insulin age、basal profile和OpenAPS）。

重要的是，您现在需要点击底部的“保存”以使这些更改生效。

![image](../images/remote_control_and_following/remote-control-27.png)

点击“保存”后，应用将返回您的主Nightscout屏幕，看起来像这样：

1. 当前血糖值
2. AAPS系统状态信息- 点击屏幕上的各个选项卡以显示更多详细信息。使用汉堡菜单添加或删除这些显示选项。
3. 最近的血糖曲线，并显示治疗（碳水化合物、大剂量）
4. 较长期的血糖轨迹
5. “汉堡菜单”用于设置显示选项、生成报告、编辑配置文件和Nightscout管理工具
6. 用于输入治疗的“**+**”菜单（**AAPS** 何时执行它们，请见[下文](#RemoteControl_nightscout-treatments)）。
7. 选择不同的时间段进行显示
8. 基础胰岛素配置文件
9. 绿色线=历史血糖 蓝色线=预测血糖

![image](../images/remote_control_and_following/remote-control-28.png)

详细查看 Nightscout 应用左上角的菜单：

1. 护理记录回顾性编辑
2. 打开/关闭警报
3. 汉堡菜单-用于设置首选项
4. 护理记录 - 记录治疗（**AAPS** 何时执行这些记录，请见[下文](#RemoteControl_nightscout-treatments)）

![Nightscout top bar](../images/remote_control_and_following/remote-control-29.png)

灰色选项卡（如果您点击选项卡，则会显示更多信息）上的屏幕上有大量关于**AAPS**系统状态的信息：

1. 5分钟血糖趋势
2. 大剂量向导预览
3. 点击“基础率”查看当前配置文件和基础信息
4. 距离AAPS最新一次CGM读数的时间
5. **泵**：胰岛素、电池电量和AAPS最后一次连接到它的时间
6. AAPS最后一次刷新时间- 如果超过5分钟，可能表明AAPS手机与泵/CGM之间的连接存在问题
7. 点击“IOB”查看基础率胰岛素和大剂量胰岛素的分配
8. 储药器中胰岛素的使用时间
9. 管路使用时间
10. AAPS手机的电池状态
11. 数据库大小。如果它变得太大（仅限DIY Nightscout-托管服务会忽略），您可能会开始遇到连接问题。您可以通过汉堡菜单中的管理工具菜单删除数据来清理数据库。

![image](../images/remote_control_and_following/remote-control-30.png)

![image](../images/remote_control_and_following/remote-control-31.png)

点击页面底部的“刷新”以关闭弹出窗口。

(RemoteControl_nightscout-treatments)=
### 通过Nightscout应用向AAPS发送治疗

In **AAPS** 4 the supported way to control **AAPS** remotely is a **paired AAPSClient**, see [Master ↔ Client control](#client-master-control): each client has a [role](#client-master-control-roles) that limits what it may do, and every command is signed by the client, then checked and confirmed by the **AAPS** phone. 客户端控制开启时，**AAPS** 手机处于[强化模式](#client-master-control-hardened-mode)：在 Nightscout 网站或 Nightscout 应用中输入的治疗、临时目标和配置文件切换**不会**被执行。这时 Nightscout 应用只是一个用于跟随的工具。

```{admonition} Only when client control is off
:class: warning
如果在 **管理 → 已授权的客户端** 中关闭了 **允许客户端控制**（并且简单模式也已关闭），**AAPS** 只会对您在 [NSClientV3 设置的同步部分](#Preferences-nsclient-synchronization) 的 **接收** 下打开的数据类型，执行来自 Nightscout 的护理记录：碳水化合物、临时目标、配置文件切换和其他护理记录。胰岛素永远不会通过这种方式输注：在 Nightscout 中输入的“Correction bolus”（矫正大剂量）只是*记录*，**AAPS** 会把它计入活性胰岛素，但不会输注。不建议使用这种设置进行远程控制；请改用已配对的 **AAPSClient**。
```

阅读[此处](https://nightscout.github.io/)有关**Nightscout**选项的更多信息

### 充分利用Nightscout应用的技巧

1). 如果您停留在某个页面并希望再次看到主屏幕，只需点击“refresh”（底部中间），这将带您回到显示BG图的**Nightscout**主页。

要查看当前在手机上运行的配置文件，请点击屏幕上方图表上的各种图标。通过点击“basal”可以查看更多信息（当前的碳水化合物比例、敏感性和时区等）。 “OpenAPS”提供了有关配置文件和当前目标等信息。还可以监控手机和泵的电池。 BWP提供了有关算法根据IOB和COB对未来情况的看法的信息。

#### 菜单中的其他图标：铅笔（编辑）是什么意思？

您可以使用编辑铅笔（从技术上讲）来移动或删除过去48小时内的大剂量或校正治疗。

有关此功能的更多信息请见[此处](https://nightscout.github.io/nightscout/discover/#edit-mode-edit)

虽然这在删除已录入（但未输注大剂量）的碳水化合物时可能有用，但实际上它目前与**AAPS**配合得并不好，我们建议您直接通过**AAPS**应用进行此类更改。

(RemoteControl_smartwatches)= (remotecontrol-smartwatches)=

## 4) 智能手表

### 选项1) 从Wear OS手表控制AAPS

![Wear Remote 1](../images/remote_control_and_following/Wear_Remote1.png)

一旦您在手表上[设置了**AAPS**](../WearOS/BuildingAapsWearOS.md)，您可以在[智能手表上操作Wear AAPS的详细信息](../WearOS/WearOsSmartwatch.md)中找到有关智能手表表盘及其功能的广泛信息。

简而言之，可以从智能手表触发以下功能：

* 设置临时目标

* 使用大剂量计算器（计算变量可以在手机设置中定义）

* 输入扩展碳水（eCarbs）

* 输注大剂量（胰岛素 + 碳水化合物）

* 手表设置

* 状态

* 检查泵状态

* 检查闭环状态

* 检查和更改配置文件、CPP（Circadian Percentage Profile=时间偏移+百分比）

* 显示 TDD（每日总剂量 = 每日大剂量 + 基础率）

* 远程输注大剂量，即照护者和 1 型糖尿病儿童不在同一地点（只要 **AAPS** 手表和 **AAPS** 手机都连接到网络，就可以做到）

#### 使用其他应用（如WhatsApp）从护理人员到手表的通讯

可以在手表上添加其他应用，如WhatsApp，用于（例如）护理人员和孩子之间的消息通讯。重要的是，手机只能关联一个Google账户，否则手表将无法传输这些数据。您需要年满13岁才能拥有Samsung账户，并且这需要在与Android手机相同的电子邮件地址中设置。

一个视频展示了如何在Galaxy 4手表上设置WhatsApp进行消息传递（你无法获得WhatsApp的全部功能），[点击此处](https://gorilla-fitnesswatches.com/how-to-get-whatsapp-on-galaxy-watch-4/)查看。

通过在 **AAPS** 手机上的 **Galaxy Wearable** 应用和手表上进行调整，可以让 WhatsApp 消息以轻微震动提醒，并在当前表盘上显示 WhatsApp 消息。

### 选项2）手表上的**AAPS**，用于远程控制手机上的**AAPS**

与通过 **AAPSClient** 或短信指令使用关注者手机类似（见上文各部分），智能手表也可以用来远程控制 **AAPS**，并提供完整的配置文件数据。与使用关注者手机的一个主要区别是：智能手表与 **AAPS** 手机之间通过蓝牙连接，不需要 Nightscout，也不需要验证码。另外，如果通过蓝牙连接的智能手表和 **AAPS** 手机都连接到 Wi-Fi 或移动数据网络，手表也会与 **AAPS** 手机交互，从而扩大通讯距离。这包括在照护者（戴着 **AAPS** 手表）和 1 型糖尿病儿童（带着 **AAPS** 手机）不在同一地点时远程输注大剂量，这在孩子上学时可能很有用。

因此，遥控智能手表在以下任何情况下通常都很有用：

a) **AAPSClient** 或 **短信**指令无法使用；或

b) 用户希望不用输入验证码（短信指令需要输入）。

智能手表需要 **Wear OS 3 或更新版本** 才能控制 **AAPS**。请查看手表的技术规格，并参阅[智能手表页面](../Getting-Started/Watches.md)。 Search, or ask in the **AAPS** Facebook/Discord groups if unsure.

Specific How-to guides for setting up **AAPS** on the popular Samsung Galaxy Watch 4 (40mm) are given below. [佳明（Garmin）](https://apps.garmin.com/en-US/apps/a2eebcac-d18a-4227-a143-cd333cf89b55?fbclid=IwAR0k3w3oes-OHgFdPO-cGCuTSIpqFJejHG-klBTm_rmyEJo6gdArw8Nl4Zc#0)手表也是一个受欢迎的选择。如果您有设置其他智能手表的经验，并且认为这对其他人有帮助，请将这些信息添加到这些页面中[编辑文档](../SupportingAaps/HowToEditTheDocs.md)，以便与更广泛的**AAPS**社区分享您的发现。

### 选项3）手表上的AAPSClient用于远程控制手机上的**AAPS**

![Wear Remote 2](../images/remote_control_and_following/Wear_Remote2.png)

The software for the watch, **AAPSClient** Wear apk, can be downloaded directly from [GitHub](https://github.com/nightscout/AndroidAPS/releases/).

要下载软件，请点击与手机上客户端应用对应的手表应用：**wear-aapsclient-release_**_版本_ 对应 **AAPSClient**，**wear-aapsclient2-release_**_版本_ 对应 **AAPSClient2**（请参阅[关于 AAPSClient、AAPSClient2 和 AAPSClient3](#remotecontrol-aapsclient-versions)）：

![image](../images/remote_control_and_following/github_release_wear_aapsclient_apk.png)


然后点击“另存为”，并将文件保存到计算机上的方便位置：


![image](../images/remote_control_and_following/save_as_wear_aapsclient_apk.png)






**AAPSClient** wear apk可以通过与**AAPS** Wear应用相同的方式传输到您的手机并传输到手表上，具体操作详见[将手机上的AAPS Wear应用传输到您的AAPS手机](#remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)。  









