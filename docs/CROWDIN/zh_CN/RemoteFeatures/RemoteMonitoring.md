# 远程监控

![监控儿童](../images/remote_control_and_following/KidsMonitoring.png)

__AAPS__ 提供了多种功能，用于远程监控患 1 型糖尿病的孩子，还支持远程指令，可以远程向 __AAPS__ 发送指示。同样，__AAPSClient__ 也可以用于远程监控，以跟踪您的伴侣或朋友的 __AAPS__。

## 功能

- 孩子的泵由孩子手机上的 __AAPS__ 控制。
- 照护者可以在自己的 Android 手机上使用 **AAPSClient apk** 远程跟踪并查看所有相关数据，例如血糖水平、活性碳水化合物、活性胰岛素等（**AAPSClient** 的 iPhone 版本正在开发中，请参阅 [AAPSClient 应用](AapsClient.md)）。在 __AAPS__ 中修改的设置会同步到 __AAPSClient__，反之亦然。
- 如果设置了 xDrip 配套模式，照护者可以在自己的 Android 手机上使用**关注者模式下的 xDrip 应用**接收警报。
- 使用 [短信指令](../RemoteFeatures/SMSCommands.md) 远程控制 __AAPS__ 时，有双重身份验证保护。
- 通过 __AAPSClient__ 进行远程控制时，使用的是 **AAPS** 4 中引入的签名指令通道：客户端必须先与主机**配对**（使用二维码或 PIN 码），并且每条指令都由主机确认和执行。每部照护者手机都可以有自己的[角色](#client-master-control-roles)，从只读到完全控制，请参阅 [主机 ↔ 客户端控制](#client-master-control)。

## 远程监控的工具和应用程序

- [Nightscout](https://nightscout.github.io/) in web browser (data display only).
- [__AAPSClient__](AapsClient.md) 是 __AAPS__ 的精简版本，可以跟踪主机上的 __AAPS__，并且在**配对**后可以发送远程指令：碳水化合物、__临时目标__、__配置文件切换__，甚至大剂量（请参阅 [主机 ↔ 客户端控制](#client-master-control)）。共有 3 个应用：[可下载 AAPSClient、AAPSClient2 和 AAPSClient3](https://github.com/nightscout/AndroidAPS/releases/)，因此一名照护者可以在同一部手机上跟踪最多三个不同的人（例如两个患 1 型糖尿病的孩子，每人都有自己的 Nightscout 账户和主机 __AAPS__）。
- 如果您使用原版 Dexcom 应用，可以使用 Dexcom Follow（仅血糖值）。
- 关注者模式下的 [xDrip](../CompatibleCgms/xDrip.md)（主要是血糖值和**警报**）。
- iOS 上的 [Sugarmate](https://sugarmate.io/) 或 [Spike](https://spike-app.com/)（主要是血糖值和**警报**）。
- 一些用户发现使用完整的远程访问工具（如[TeamViewer](https://www.teamviewer.com/)）有助于高级远程故障排除。

## 智能手表选项

对于有 1 型糖尿病孩子的家庭，智能手表可以是帮助管理 __AAPS__ 的非常有用的工具。有几种不同的选项：

- 选项 1 - 如果照护者的手机上安装了 __AAPSClient__，可以在与照护者手机连接的兼容智能手表上安装 [AAPSClient Wear OS 应用](https://github.com/nightscout/AndroidAPS/releases/)。 This will show current __BG__, loop status and bolus history. If the client is **paired** with the master, the watch also allows carb entry, __Temp Targets__, __Profile__ changes and a **bolus**: the command is relayed through the client to the master, which confirms and delivers it (see [Master ↔ Client control](#client-master-control)).
- 选项 2 - 也可以构建 [AAPS Wear OS 应用](../WearOS/WearOsSmartwatch.md)，并安装在兼容的智能手表上。手表与孩子的手机连接，但由照护者佩戴。它包括上面列出的所有功能，还可以直接输注大剂量胰岛素，无需从孩子身上取出手机。
- 选项 3 - 仅显示：**AAPS** 不直接支持的手表（小米、Amazfit，或显示小工具的 Wear OS 手表）可以通过 WatchDrip+ 或 GlucoDataHandler 等配套应用显示血糖、IOB、COB 和闭环状态。数据来自与手表连接的 **AAPS** 或 **AAPSClient** 手机上的**外部配套应用**插件。请参阅 [外部配套应用](#watches-external-companion-apps)。

## 需要考虑的事项

- 请考虑主机和关注者之间的时间差：上传和下载都需要时间，而且主机手机上的 __AAPS__ 只会在闭环运行后才上传数据。
- 当远程控制无法工作时（_例如_网络问题或蓝牙连接丢失），您的应急计划是什么？始终考虑如果您突然无法发送新指令，**AAPS**会发生什么。 **AAPS**会用当前配置值覆盖泵的基础率、胰岛素敏感因子（ISF）和碳水化合物比率（ICR）。如果切换到更强的胰岛素配置，则只使用临时配置文件切换（_即_，设置持续时间），以防远程连接中断。然后，当时间到期时，泵将恢复为原始配置。
