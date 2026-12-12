(aapsclient-app)=
# AAPSClient 应用

**AAPSClient** 是 **AAPS** 的配套应用：它安装在第二部手机上（通常是照护者的手机），用来**关注**使用 **AAPS** 的人。从 **AAPS** 版本 4 开始，照护者还可以通过已签名的命令远程**控制**闭环。两部手机通过您的 **Nightscout** 网站通讯；两部手机之间不需要直接连接。

```{admonition} Wording used on this page
:class: note
- **客户端** = 运行 **AAPSClient** 的手机。
- **主机** = 连接泵并运行闭环的 **AAPS** 主手机。
```

```{admonition} Which devices can run AAPSClient?
:class: note
从 **AAPS** 版本 4 开始，**AAPSClient** 可以在 Android 手机和平板电脑、Wear OS 手表以及电脑（Windows、Mac 和 Linux）上运行。 iPhone 上没有现成的下载文件：您需要自己构建应用。请参阅[按设备分类的下载表](#aapsclient-platforms)。
```

```{contents} Table of contents
:depth: 2
:local: true
```

## AAPSClient 是什么（以及不是什么）

**AAPSClient** 的外观和使用感受与 **AAPS** 相似，但它**没有自己的闭环**：

- 它**没有 APS 算法**，没有**目标**（Objectives），也**没有泵驱动程序**——它从不自行输注胰岛素。
- 只有主应用使用的插件（**SMS 短信通讯器**、**Tidepool**、**Open Humans**）也不包含在内。
- 它*包含*的内容：**NSClientV3** 同步、血糖来源插件、**xDrip+** 广播，以及 **Wear OS** / **Garmin** 连接器——这些是关注闭环和转发命令所需的全部功能。连接到客户端的 **Garmin** 手表可以显示数据，但它发送的碳水化合物不会被录入，它也不能连接或断开泵：客户端会显示一条消息，您需要改为在 **AAPS** 中输入。

您从 **AAPSClient** 触发的所有操作都会被检查、限制、确认，并**由主机执行**（主机是连接泵的手机）。专门的[主机 ↔ 客户端控制](ClientMasterControl.md)页面说明了它的工作方式：如何配对两部手机，主机如何生成您看到的确认文字，在客户端启动的大剂量如何输注，以及主机离线时会发生什么。

## 版本：AAPSClient、AAPSClient2 和 AAPSClient3

同一部关注者手机上最多可以同时安装三个客户端应用，每个应用关注**不同**的人：**AAPSClient**（黄色猫头鹰图标）、**AAPSClient2**（蓝色猫头鹰），以及 **AAPS** 版本 4 中新增的 **AAPSClient3**（绿色猫头鹰）。它们的功能完全相同。只有名称和颜色不同（应用图标、小部件背景和主界面上的状态区域），这样您可以区分它们。每个应用与它自己的主机配对。详情请参阅[关于 AAPSClient、AAPSClient2 和 AAPSClient3](#remotecontrol-aapsclient-versions)。

(aapsclient-platforms)=
## 获取应用

所有现成的文件都在 [GitHub](https://github.com/nightscout/AndroidAPS/releases/) 上最新发布版本的 *Assets* 列表中（点击发布版本底部的 *Assets* 将其展开）。在表格中，*x.y.z* 代表版本号。请选择与您的设备相符的文件：

| 设备                   | 要下载的文件                              | 备注                                                                                                                        |
| -------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Android 手机或平板电脑      | `app-aapsclient-release_x.y.z.apk`  | 像安装主应用一样安装：请参阅[AAPSClient 的下载和安装](#RemoteControl_aapsclient)以及[传输和安装](../SettingUpAaps/TransferringAndInstallingAaps.md)。 |
| Wear OS 手表           | `wear-aapsclient-release_x.y.z.apk` | 与手机上的 AAPSClient 应用配合使用。请参阅 [Wear OS 智能手表](../WearOS/WearOsSmartwatch.md)。                                                |
| Windows 电脑           | `AAPSClient-x.y.z.msi`              | 打开该文件即可安装。                                                                                                                |
| Mac                  | `AAPSClient-x.y.z.dmg`              | 请参阅表格下方关于 macOS 的说明。                                                                                                      |
| Linux（Debian、Ubuntu） | `aapsclient_x.y.z_amd64.deb`        | 使用您的软件包管理器安装。                                                                                                             |
| iPhone               | 无                                   | 没有 App Store 版本，也没有下载文件。您需要自己构建应用，请参阅[iPhone 上的 AAPSClient](#aapsclient-iphone)。                                          |

**要关注两个人？**上面的每个文件也都有 *aapsclient2* / *AAPSClient2* 版本。它是第二个客户端应用，可以安装在第一个应用旁边，这样一台设备就可以关注两个人（请参阅[关于 AAPSClient、AAPSClient2 和 AAPSClient3](#remotecontrol-aapsclient-versions)）。 **AAPSClient3** 不在发布文件（Assets）中：请自己构建（[构建变体](#browserbuild-variant)）。

**要忽略的文件：***pumpcontrol* 文件（`app-pumpcontrol-release_…`、`wear-pumpcontrol-release_…`）不是客户端。请不要使用它们。

**Mac：首次启动。**该应用没有经过 Apple 公证（notarized），所以第一次打开时 macOS 会阻止它。点击*完成*，然后打开*系统设置 → 隐私与安全性*，向下滚动并点击*仍要打开*。

**电脑：如何连接。**电脑没有摄像头，所以无法扫描二维码。在客户端中设置好 **Nightscout**，然后在主机上用 **PIN 码**添加客户端，并在客户端中（**与主机配对**）输入 8 位 PIN 码。请参阅[与主机配对](#aapsclient-pairing-with-the-master)。

**所有设备使用相同版本。**主机和它的所有客户端必须运行相同的 **AAPS** 版本。更新主机时，也请更新客户端。

(aapsclient-iphone)=
### iPhone 上的 AAPSClient

App Store 中没有 **AAPSClient**，也没有现成的文件可下载，所以您需要自己构建应用：

- 您需要一台装有 **Xcode** 的 Mac 和一个 Apple 开发者账户。
- 项目位于 [GitHub 上的 AndroidAPS 仓库](https://github.com/nightscout/AndroidAPS/tree/master/ios)的 `ios` 文件夹中。
- 用于真实 iPhone 的构建版本需要用您自己的 Apple 开发者团队签名。用于 iPhone 模拟器的构建版本不需要签名。
- 目前还没有分步指南。有了指南后，本页会更新。

iPhone 版本与其他版本一样与主机配对。与电脑版本不同，iPhone 可以用摄像头扫描主机的二维码。

## 首次启动：更短的设置向导

首次启动时，**AAPSClient** 会运行您在 **AAPS** 中熟悉的同一个**设置向导**，但步骤少得多——关注者手机上没有配置文件、胰岛素、泵、APS 或目标的设置：

1. **欢迎**、**许可协议**、**权限**和**主密码**——与主应用相同，请参阅 [AAPS 设置向导](../SettingUpAaps/SetupWizard.md)。
2. 客户端**不会**询问**单位**或**低值/高值标记**：一旦连接到 Nightscout，它就会从主手机获取这些设置。之后您可以在**设置**中看到它们，一个小的**手机图标**表示它们[与主手机同步](#client-master-config-prefs)。只有在能连接到主机时，才能编辑这些设置。
3. **Set up from the master** — on the master, open **Manage → Authorized clients**, turn on **Allow client control**, add this phone with a **QR code** and tap **Scan the QR code** here. 扫描一次即可用这部手机自己的令牌设置好 Nightscout；如果二维码带有配对功能，还会同时完成手机配对。手机还会把在主机上添加它时使用的名称作为它的实例名称（带重音的字母会变成普通字母，“Miloš”会变成“Milos”）。**扫描后，设置即完成**：向导会关闭，因为后面的步骤只会显示二维码已经完成的设置。如果没有二维码，请跳过这一步。（电脑上不行：电脑没有摄像头，请参阅[获取应用](#aapsclient-platforms)。）

   ![带有“扫描该二维码”按钮的“从主机进行设置”步骤](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **通讯**——插件列表只提供关注者需要的插件（NSClientV3、xDrip+、Wear、外部配套应用、Garmin）。 If you did not scan a QR code, enable **NSClientV3** and enter the **same Nightscout URL** as on the main phone and an access token — exactly as described in [Synchronization](#RemoteControl_aapsclient). **AAPSClient** always uses a websocket, which remote control needs.

   ![客户端上的“通讯”步骤](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **与主机配对**——这一步**只**在客户端上出现。它使用 PIN 码，通过安全的命令通道把这部设备连接到主机，并像二维码一样，使用在主机上添加手机时的名称。**配对后，设置即完成。**您也可以跳过这一步，之后随时在**管理 → 与主机配对**中配对。

   ![客户端向导中的“与主机配对”步骤](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **谁在使用此手机？**——只在您没有在向导中配对时出现：填写使用这部手机的人的名字。它用来在报告和同步中区分这个实例。

(aapsclient-pairing-with-the-master)=

## 与主机配对

On the **master**, open **Manage → Authorized clients**, turn on **Allow client control** (it is off by default) and add a client. 配对有两种方式：

- **使用二维码**（如果手机有摄像头，这是最快的方式）：在向导步骤“**从主机进行设置**”中，或在**管理 → 与主机配对 → 扫描二维码**中扫描二维码，然后点击“**使用**”确认。它也会设置好 Nightscout。
- **使用 PIN 码**：在**客户端**上打开上述向导步骤（或**管理 → 与主机配对**），输入主机上显示的一次性 PIN 码，然后点击“**配对**”。然后客户端会显示它将要信任的设备——请点击“**配对**”确认：

![完成配对前客户端上的确认界面](../images/v4/AapsClient/aapsclient_pair_confirm.png)

在向导中，配对成功后设置即完成，并打开主界面。在主机上，该客户端会在[已授权的客户端](#client_master_master_setup)列表中显示为**已激活**。 Afterwards, **Manage → Pair with master** shows "*Already paired*" and the phone's role:

![Manage → Pair with master on a paired client: Already paired, Role: Caregiver](../images/v4/ClientMaster/pair_with_master_client.png) 完整的配对步骤、安全细节和故障排除请参阅[主机 ↔ 客户端控制](#client_master_client_setup)。

配对后，客户端会从主机获得它自己的 Nightscout 令牌（如果主机有管理员令牌），这个令牌只有客户端需要的权限；之后客户端不再使用您之前可能输入的令牌。 **AAPSClient** 从不自己向 Nightscout 写入治疗或血糖数据：它所做的一切都会发送给主机，由主机写入。请参阅[客户端自己的 Nightscout 令牌](#client-master-control-own-token)。

主机通过这部手机的**[角色](#client-master-control-roles)**（只读、餐食、照护者或管理员）决定它可以做什么。**管理 → 与主机配对**会显示手机的角色。

## 主界面

客户端的主界面显示所关注闭环的内容：

![AAPSClient 主屏幕](../images/v4/AapsClient/aapsclient_home.png)

- **血糖、图表、IOB/COB 和配置文件**来自 Nightscout，与主机上传的内容完全一致。
- 显示的**闭环状态**是**主机的**闭环状态（客户端没有自己的闭环）。在客户端从 Nightscout 收到主机的运行模式之前，运行模式标签会显示一个**问号**（未知）。
- **状态卡片**显示**所关注的泵**的储药器和电池，以及上传器的电池，这些数据来自 Nightscout 的设备状态——客户端没有泵，所以应用中没有本地泵状态，也没有任何泵管理功能。
- 客户端配对后，底部栏提供**治疗**、**情景**和**管理**（配对前只有**管理**）——没有泵或目标选项卡。

## 治疗和操作

**管理**下的所有功能与主应用相同，但有一个重要区别：在客户端上，会改变治疗的操作（大剂量、碳水化合物、临时目标、情景……）**在设备配对之前是隐藏的**；配对后，这些操作会**转发给主机**进行确认和执行——请参阅[使用远程控制](#client-master-control)。

**配置文件**入口是例外：即使在**未配对**的客户端上也会显示，但以**只读**方式打开——客户端显示它通过 Nightscout 收到的配置文件（它自己的计算需要这些配置文件），但没有编辑或激活按钮。客户端**配对**后，配置文件列表会与主机同步，您可以像其他远程操作一样，在客户端上编辑和激活配置文件。

在**未配对**的客户端上，**管理**只提供**配置文件**和**与主机配对**：

![未配对客户端上的“管理”界面：只有“配置文件”和“与主机配对”](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

红色横幅“*主机设备无法访问。连接恢复前编辑功能已禁用。*”在未配对的客户端上也会出现。这是正常的：此时还没有可以连接的主机。客户端配对且主机在线后，横幅就会消失。

客户端配对后，治疗操作就会出现：

![已配对客户端上的“管理”界面，包括“与主机配对”入口](../images/v4/AapsClient/aapsclient_manage.png)

**没有泵入口**——客户端没有泵。

如果无法连接到主机，已配对的客户端上也会出现同样的横幅：治疗操作会变灰，您尝试的任何操作在发送前都会被阻止。当您尝试一个操作时，客户端会发现主机离线；主机重新在线后，客户端会重新启用这些操作。

![主机离线时已配对客户端上的“管理”界面：横幅下方的操作变灰](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## 与主机同步的设置

主机与已配对的客户端之间会保持当前插件**配置**和许多**首选项**同步；同步的项目会用一个小的**手机图标**标记，在无法连接到主机时会被禁用（并显示“*主机设备无法访问*”横幅）。这在[更改配置和首选项](#client-master-config-prefs)中有说明。

## 智能手表上的 AAPSClient

Wear OS 手表可以与**客户端**手机配对；手表上的操作会通过客户端转发给主机。请参阅 [Wear OS](../WearOS/WearOsSmartwatch.md) 和[远程控制中的智能手表选项](#RemoteControl_smartwatches)。
