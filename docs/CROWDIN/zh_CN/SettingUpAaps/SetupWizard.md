# AAPS 设置向导

```{contents} In this page
:backlinks: entry
:depth: 2
```

当您首次启动 **AAPS** 时，**设置向导** 会引导您一次性快速完成应用程序所有的基本配置。**设置向导** 的目的是为了避免遗漏关键步骤。例如，**权限设置** 对于正确设置 **AAPS** 至关重要。

然而，在首次使用 **设置向导** 时，并不一定要完全配置所有内容，您可以轻松退出向导并在稍后返回。在 **设置向导** 之后，有三种方式可以进一步优化或更改配置。这些内容将在下一节中进行解释。所以，如果您在设置向导中跳过了一些步骤，也没关系，您稍后可以轻松地进行配置。

在使用 **设置向导** 期间和之后，您可能发现**AAPS** 没啥明显的变化。要启用您的 **AAPS** 闭环，您必须按照 **目标** 逐个启用各项功能。您将在 设置向导 结束时开始**目标 1**。您是 **AAPS** 的主人，别搞反了。

```{admonition} Preview Objectives
:class: note
如果您急于了解“目标（Objectives）”都是有哪些，请阅读 [完成目标](../SettingUpAaps/CompletingTheObjectives.md)，但之后请先返回这里运行设置向导。

```

根据以往经验，我们了解到新用户往往急于尽快设置 **AAPS**，这可能会导致挫败感，因为学习曲线可能很陡峭。

因此，请花点时间配置您的闭环，运行良好的 **AAPS** 闭环将带来巨大的好处。

```{admonition} Ask for Help
:class: 注意
如果文档中有错误，或者您有更好的解释方法，您可以按照 [联系其他用户](../GettingHelp/WhereCanIGetHelp.md) 中的说明向社区寻求帮助。
```
## 欢迎信息

设置向导打开时，会先显示一条简短的欢迎信息，并立即在屏幕底部显示“**需要权限**”面板（见下一节）。

授予权限后，面板会关闭，欢迎界面上会显示“**下一步**”按钮。点击“**下一步**”继续：

![欢迎](../images/setup-wizard/Wizard-Welcome.png)

## 所需权限

**AAPS** 需要一些权限才能正常运行。向导把这些权限集中在一个“**需要权限**”面板上，每一项都有自己的“**允许**”按钮。请逐项授予权限——完成后，每一项旁边的图标会变成对勾。

![Permissions](../images/setup-wizard/Wizard-Permissions.png)

### 电池优化

智能手机的电池消耗是一个需要考虑的问题，因为电池的性能仍然相当有限。因此，智能手机上的 Android 操作系统会限制应用程序运行和占用 CPU 时间，从而限制电量消耗。

然而，**AAPS** 需要定期运行，_例如_每几分钟接收一次血糖读数，然后根据您设定的参数应用算法，决定如何调整您的血糖。因此，必须将它排除在电池优化之外。

点击“**电池优化**”旁边的“**允许**”，然后在“要允许应用始终在后台运行吗？”对话框中选择“**允许**”：

![允许后台运行](../images/setup-wizard/Wizard-Permissions-Battery.png)

(SetupWizard-StoragePermission)=

### AAPS Directory

**AAPS** 需要将其设置和日志信息保存在智能手机的永久存储中。永久存储意味着即使在重新启动智能手机后，信息仍然可用。其他信息只是丢失了，因为它们没有被保存到永久存储中。

点击“**AAPS目录**”旁边的“**允许**”。这会打开手机上的文件系统，让您选择 **AAPS** 保存信息的位置。

```{tip}
建议选择默认的 AAPS 目录。</br>
请**不要**选择 AAPS 的子目录。
```

默认目录为**AAPS**，但您可使用任意专用目录。如有需要，请创建该目录，进入该目录，然后选择“**使用此文件夹**”：

![选择文件夹](../images/setup-wizard/Wizard-Permissions-Directory.png)

点击“**允许**”，确认您要允许 **AAPS** 访问所选目录：

![允许访问该文件夹](../images/setup-wizard/Wizard-Permissions-Directory-Allow.png)

### Notifications

如果应用程序想要向您发送通知，Android 需要特殊权限。

关闭某些应用（_例如_社交媒体应用）的通知是一个不错的功能，但您必须允许 **AAPS** 向您发送通知。

点击“**通知**”旁边的“**允许**”，然后在系统提示中选择“**允许**”：

![允许通知](../images/setup-wizard/Wizard-Permissions-Notifications.png)

### 警报与提醒

在 **Android 14 及更高版本** 上，**AAPS** 需要“**警报与提醒**”权限，这样当 **AAPS** 在后台运行时，警报才能唤醒屏幕，提醒（例如来自 **自动化** 的提醒）才能准时响起。

此项仅在需要时显示。将 **AAPS** 排除在电池优化之外后（见上文），Android 会自动授予精确闹钟权限，此项随即消失。如果此项仍在列表中，请点击“**警报与提醒**”旁边的“**允许**”。这会为 **AAPS** 打开一个系统设置界面；请打开开关，然后返回 **AAPS**。在 Android 13 及更早版本上，此项不会出现，无需任何操作。

当所有权限都显示对勾时（三项，在 Android 14 及更高版本上为四项），“**需要权限**”面板会自动关闭，您可以在欢迎界面上点击“**下一步**”继续。

(setup-wizard-bluetooth-battery-optimisation)=
### 蓝牙电池优化

```{admonition} Extra Android setting, not part of the Wizard
:class: note
以下是在设置向导之外进行的额外 Android 配置。它不属于上面的“允许”按钮，但对于稳定的泵连接很重要。
```

较新版本的 Android 也对系统蓝牙应用加入了电池优化。

除了为 **AAPS** 关闭电池优化外，您很可能还需要为蓝牙系统应用关闭电池优化。如果不这样做，可能会导致泵连接中断和其他问题。

***注意：xDrip 文档在这里说明了如何操作：[xDrip 文档](https://navid200.github.io/xDrip/docs/BluetoothBatteryOpt.html)***

以下是 Android 16 上的步骤；其他版本与所提供的截图会略有不同：

1. 请打开 Android 设置，搜索 **应用**，然后打开应用设置。

   ![settings_apps](../images/setup-wizard/settings_apps.png)

2. 您会看到应用设置，但需要展开才能看到所有应用，请点击 **查看全部应用** 展开。

   ![settings_apps](../images/setup-wizard/apps_not_expanded.png)

3. 蓝牙应用是系统应用，默认是隐藏的，所以我们需要显示系统应用。点击右上角的 **三个点**（⋮）(1)。然后点击 **显示系统应用** (2)。

   ![settings_apps](../images/setup-wizard/show_system.png)

4. 搜索 `蓝牙` 应用，然后点击 `蓝牙` 和/或 `旧版蓝牙`（Legacy Bluetooth）；如果两者都有，请对两者都执行此步骤。

   ***注意：可以忽略 `蓝牙 MIDI 服务`（Bluetooth MIDI Service），AAPS 不使用它。***

   ![settings_apps_1](../images/setup-wizard/apps_search_blue_13-14.png)    ![settings_apps_2](../images/setup-wizard/apps_search_blue_12.png)    ![settings_apps_3](../images/setup-wizard/apps_search_blue_15.png)

   1. On Android 12 click on `Battery`, on Android 13+ click on `App battery usage`.

   ![settings_apps_16](../images/setup-wizard/app_bluetooth.png)   ![settings_apps_12](../images/setup-wizard/app_bluetooth_12.png)

5. 在 Android 12 及更高版本上，请选择 `不受限制` 选项；在 Android 15 及更高版本上，您需要展开 `允许后台使用` 设置：点击红色标出的区域将其展开，然后按照第 6 步完成设置。

   ![bluetooth_settings_apps_12](../images/setup-wizard/app_bluetooth_unrestricted_12-14.png)    ![bluetooth_settings_apps_15](../images/setup-wizard/app_bluetooth_allow_background.png)

6. 在 Android 16 上，请选择 `不受限制`

   ![settings_apps](../images/setup-wizard/app_bluetooth_allow_background_unrestrict.png)

## 许可协议

在最终用户许可协议中，有关于使用 **AAPS** 的法律方面的重要信息。请仔细阅读。

如果您不理解或不能同意最终用户许可协议，请不要使用 **AAPS**！

如果您理解并同意，请点击“**我理解并同意**”按钮，然后按照设置向导继续：

![最终用户许可协议](../images/setup-wizard/Wizard-EULA.png)

您同意后，会出现“**下一步**”按钮。点击“**下一步**”。

下一个界面“**权限**”会再次列出这些权限。它们应该都显示对勾，因为您在开始时已经授予了这些权限。如果缺少某一项，请点击它旁边的“**允许**”。点击“**下一步**”继续：

![已授予权限](../images/setup-wizard/Wizard-Permissions-Granted.png)

## 主密码

由于 **AAPS** 的配置中包含一些敏感数据（_例如_ Nightscout 服务器的访问令牌），这些配置会用您在这里设置的密码加密。

向导显示“**密码未设置**”。点击“**设置**”：

![未设置主密码](../images/setup-wizard/Wizard-MasterPassword-NotSet.png)

这会打开“**保护**”界面。点击“**主密码**”（显示为“密码未设置”）：

![保护（Protection）](../images/setup-wizard/Wizard-Protection.png)

在两个输入框中输入相同的密码，然后点击“**确定**”：

![Password](../images/setup-wizard/Wizard-Password.png)

点击左上角的箭头返回。向导现在显示“**密码已设置！**”：

![已设置主密码](../images/setup-wizard/Wizard-MasterPassword-Set.png)

```{admonition} Do not lose your Master Password
:class: danger
请**不要丢失您的主密码**。请把它记下来，_例如_ 记在 Google Drive 上，这是一个好地方，因为 Google 会为您备份。您的智能手机或电脑可能会崩溃，而您可能没有实际备份。如果您忘记了主密码，以后可能会很难恢复您的配置文件设置和您在 **目标** 中的进度。 See [How to reset the master password?](#FAQ-reset-master-password)
```

完成后，点击“**下一步**”进入下一个界面。

(setup-wizard-import-settings)=
## 导入配置

只有当 **AAPS** 在 **AAPS** 目录中找到以前导出的设置时（“发现曾经保存过的设置”），才会显示此界面，例如当您重新安装应用或换用新手机时。

- To restore your previous configuration, press "**Import settings**" — see [Export & import settings](../Maintenance/ExportImportSettings.md). After a successful import the Setup Wizard closes: the imported settings replace the remaining steps.
- 如果要使用新配置开始，请点击“**下一步**”，继续使用向导。

![导入配置](../images/setup-wizard/Wizard-ImportSettings.png)

## 单位（mg/dL <-> mmol/L）

请选择您的血糖值单位是 mg/dL 还是 mmol/L，然后点击“**下一步**”按钮：

![单位](../images/setup-wizard/Wizard-Units.png)

## 显示设置

在这里，您可以为传感器血糖显示设置“**低值标记**”和“**高值标记**”。介于这两个标记之间的血糖值会显示为“在范围内”。您可以暂时保留默认值（72 和 180 mg/dL），以后再修改。

您选择的值仅影响图表的图形表示，而不影响其他内容。

_例如_，您的血糖目标是在您的配置文件中单独配置的。

用于分析 TIR（入框时间）的范围在您的报告服务器上单独配置。

如有需要，请用“−”/“+”按钮调整标记，然后点击“**下一步**”按钮：

![显示设置](../images/setup-wizard/Wizard-Display.png)

(SetupWizard-synchronization-with-the-reporting-server-and-more)=
## 通讯

“**通讯**”界面列出了用于上传、同步和广播数据的插件：

- **SMS短信通讯器** – 使用短信指令远程控制 **AAPS**
- **NSClientV3** – 使用 v3 API 将您的数据与 Nightscout 同步
- **Tidepool** – 将数据上传到 Tidepool
- **xDrip** – 将数据发送到 xDrip
- **Open Humans** – 上传您的糖尿病数据，并捐赠给科研项目
- **手表** – 通过 Wear OS 手表监控和控制 **AAPS**
- **外部配套应用** – 向各种外部应用广播数据
- **Garmin** – 连接 Garmin 设备

![通讯](../images/setup-wizard/Wizard-Communication.png)

向下滚动可查看列表的其余部分：

![通讯（更多）](../images/setup-wizard/Wizard-Communication-More.png)

您现在可以配置其中的几个，但第一次运行时，我们只关注报告服务器。如果您现在无法设置，请先跳过——以后可以再配置。

在本例中，我们使用 Nightscout 作为报告服务器。勾选“**NSClientV3**”右侧的方框以启用它。对于 Tidepool 来说更简单，因为您只需要个人登录信息。

启用后，点击 NSClientV3 下方的“**设置**”进行配置：

![NSClientV3](../images/setup-wizard/Wizard-Communication-NSClient.png)

在这里配置 Nightscout 报告服务器。 NSClientV3 设置显示为一个可以滚动的页面：

![NSClientV3 设置](../images/setup-wizard/Wizard-NSClientV3.png)

点击“**Nightscout URL(网址)**”，输入您个人的 Nightscout 服务器地址（您自己设置的 URL，或服务提供商给您的 URL）。点击“**确定**”确认。

点击“**Nightscout 访问令牌**”，输入您的 Nightscout 服务器的访问令牌。没有这个令牌，将无法访问。如果您还没有访问令牌，请查看设置报告服务器的文档。

Leave "**Use websockets**" enabled for real-time communication with Nightscout. Websockets are **mandatory** for remote control from **AAPSClient**, on both phones.

其余部分暂时可以保留默认值。这里介绍它们，是为了让您以后知道在哪里找到它们：

**警报选项** — Nightscout 警报、通告和失效数据的阈值。暂时请让开关保持关闭；我们打开这些设置只是为了让您了解这些选项。

**连接设置** — 选择数据的传输方式。照护者必须启用“**使用蜂窝数据**”，否则被照护者（_例如_孩子）的手机在 Wi-Fi 范围之外（_例如_在上学路上）将无法上传数据。其他用户可以关闭蜂窝数据传输，以节省流量或电量。如果不确定，请让所有选项保持启用。

![连接设置](../images/setup-wizard/Wizard-NSClientV3-Connection.png)

**高级设置** — 如果您想在 Nightscout 中看到应用何时重新启动（对照护者很有用），请启用“**记录应用启动事件**”。请保持“**创建错误通知**”和“**需补充碳水时生成通知**”启用。请让“**使用缓慢同步**”保持关闭；只有当 Nightscout 服务器处理大量数据很慢时，您才需要使用它。

![高级设置](../images/setup-wizard/Wizard-NSClientV3-Advanced.png)

返回插件列表，然后点击“**下一步**”进入下一个界面。

## 客户端控制

从 **AAPS** 版本 4 开始，运行 **AAPSClient** 的客户端设备可以与这部手机（**主机**）**配对**，并通过 Nightscout 发送签名指令来控制它。这是远程控制 **AAPS** 的新推荐方式——完整说明和设置方法请参见 [主机 ↔ 客户端控制](../RemoteFeatures/ClientMasterControl.md)。

您现在无需在此界面上进行任何配置；以后您可以随时在 **管理 → 已授权的客户端** 中配对客户端。在那里，您可以用 **二维码**（它也会在客户端上设置 Nightscout）或 **PIN** 添加客户端，并为它分配一个 **角色**。

- “**已授权的客户端**”— 管理允许控制这部主机的已配对客户端设备。
- “**Nightscout 数据接收**”— 接受直接在 Nightscout 中输入的治疗和数据（旧的、安全性较低的方式）现在默认是关闭的。只有在您仍然需要时才打开这些设置，_例如_通过 Nightscout 或第三方应用输入数据。

当客户端控制已经开启时（在 [简单模式](#preferences-simple-mode) 中总是开启），这部手机处于 [强化模式](#client-master-control-hardened-mode)：它只接受已配对客户端的更改，因此界面上会说明强化模式，而不是提供“**Nightscout 数据接收**”设置。

![客户端控制](../images/setup-wizard/Wizard-ClientControl.png)

“**Nightscout 数据接收**”会打开“**同步**”设置，在那里，从 Nightscout 接收的每种数据都有自己的开关：

![Nightscout 数据接收设置](../images/setup-wizard/Wizard-ClientControl-Synchronization.png)

点击“**下一步**”进入下一个界面。

(setup-wizard-instance-name)=
## 谁在使用此手机？

在这里输入使用这部手机的人的名字。它用于在报告中和同步时把这个 **AAPS** 实例与其他实例区分开，例如当您家里有两个孩子都使用 **AAPS** 时。它还会用在导出的设置文件名中，并显示在手表上。

这可能是任何原因。您以后可以在 **设置 → 一般 → 实例名称** 中更改它。

点击“**下一步**”进入下一个界面。

![名称](../images/setup-wizard/Wizard-Name.png)

## 患者类型

在这里，您选择“患者类型”，这很重要，因为 **AAPS** 根据患者的年龄有不同的限制。出于安全原因，这一点非常重要。

在这里，您还可以配置**餐时大剂量的最大上限**。也就是说，这是你需要用来应对日常餐食的最大剂量。这是一项安全功能，可以帮助您在为进餐输注大剂量时避免意外过量。

第二个限制在概念上类似，但与您预期的最大碳水化合物摄入量有关。

设置好这些值后，点击“**下一步**”进入下一个界面：

![Patient](../images/setup-wizard/Wizard-PatientType.png)

## 胰岛素

在这里配置您的泵中使用的胰岛素。新的胰岛素配置要求 **DIA 至少为 5 小时**。

点击“**胰岛素**”按钮，打开胰岛素编辑器：

![胰岛素](../images/setup-wizard/Wizard-Insulin.png)

在编辑器中，您可以为胰岛素起一个 **昵称**，并设置它的 **峰值**（以分钟为单位）和 **DIA**（以小时为单位）。最快的方法是用“**载入峰值来源**”载入一个预设——选择 **Novorapid**、**Fiasp** 或 **Lyumjev**——峰值就会自动填好。底部的图表会预览由此得到的胰岛素活性曲线。

![胰岛素编辑器](../images/setup-wizard/Wizard-Insulin-Novorapid.png)

请选择与您的胰岛素相符的预设，例如 **Fiasp**：

![胰岛素 Fiasp](../images/setup-wizard/Wizard-Insulin-Fiasp.png)

```{admonition} Use your insulin brand's preset peak
:class: danger
除非您是专家，否则请不要更改峰值——通常每种品牌胰岛素的预设值效果都很好。
```

如果您是 **AAPS** 新用户，请将 **DIA** 设置为 9 小时——原因请参见 [胰岛素作用持续时间（DIA）和峰值](#Config-Builder-insulin-dia)。

```{admonition} "Insulin configuration changed" dialog
:class: note
如果已配对的客户端（_例如_ 另一部手机）更改了胰岛素配置，会弹出一个对话框。点击 **确定** 载入对方的更改，或点击 **取消** 继续编辑（您下次保存时会覆盖对方的更改）。
```

![胰岛素已更改](../images/setup-wizard/Wizard-Insulin-Changed.png)

点击保存图标（右上角），然后点击“**下一步**”进入下一个界面。

## 血糖数据来源

在这里选择 **AAPS** 从哪里获取血糖数据。请阅读您 [血糖数据源](../Getting-Started/CompatiblesCgms.md) 的文档。

可用的来源有很多——请滚动列表，选择您使用的来源：

![血糖数据源](../images/setup-wizard/Wizard-BGSource.png)

选择一个来源后，它的卡片会展开，并显示两个按钮：“**设置**”用于调整数据的接收方式，“**打开插件**”用于打开该来源自己的界面。在下面的例子中，选择的是 **BYODA**。有些来源在这一步无需配置，所以您通常可以直接进入下一个界面：

![血糖来源设置](../images/setup-wizard/Wizard-BGSource-Settings.png)

选择完成后，点击“**下一步**”进入下一个界面。

(setup-wizard-profile)=
## 配置文件

现在，我们进入设置向导的一个非常重要的部分。

在接下来的屏幕上输入您的配置文件详细信息之前，请先阅读有关 [配置文件](../SettingUpAaps/YourAapsProfile.md) 的文档。

```{admonition} Working profile required - no exceptions here !
:class: danger
准确的配置文件是确保 **AAPS** 安全运行的必要条件。

您必须与医生共同制定并讨论您的治疗方案，且通过基础率、胰岛素敏感系数（ISF）及碳水化合物比率（IC）测试验证其有效性！

如果机器人输入错误，它将始终无法正常工作。 **AAPS** 只能根据给定的信息工作。如果您的配置方案太猛，您可能会面临低血糖的风险；而如果方案太柔，则可能会面临高血糖的风险。 
```

点击“**配置文件**”按钮，打开配置文件编辑器：

![配置文件](../images/setup-wizard/Wizard-Profile.png)

编辑器打开时是空的（“当前暂无记录”）。点击底部的“**+**”按钮，创建一个新的配置文件：

![空配置文件](../images/setup-wizard/Wizard-Profile-Empty.png)

如果需要，长期来看你可以拥有多个配置文件。我们在这里只创建一个。

```{admonition} Profile only for tutorial - not for your usage
:class: note
这里的示例配置文件只是为了向您展示如何输入数据。

它并不是一个准确的配置文件，也没有经过很好的优化，因为每个人的需求差别很大。

不要用它来实际配置闭环！
```

新的配置文件（例如“**LocalProfile1**”）有四个选项卡：**IC**、**ISF**、**BAS** 和 **TARG**。点击配置文件名称旁边的铅笔图标，可以重命名配置文件。请填写每个选项卡——在填入有效值之前，选项卡会一直显示为红色，并显示错误信息：

![带有错误的新配置文件](../images/setup-wizard/Wizard-Profile-New-Error.png)

点击“**IC**”，输入您的 [IC](#your-aaps-profile-insulin-to-carbs-ratio) 值。使用“**+**”按钮添加更多时间段：

![碳水系数（IC）](../images/setup-wizard/Wizard-Profile-IC.png)

点击“**ISF**”，输入您的 [ISF 值](#your-aaps-profile-insulin-sensitivity-factor)：

![ISF](../images/setup-wizard/Wizard-Profile-ISF.png)

点击“**BAS**”，输入您的 [基础率值](#your-aaps-profile-basal-rates)：

![BAS](../images/setup-wizard/Wizard-Profile-BAS.png)

点击“**TARG**”，输入您的血糖目标值。

对于开环，这里的目标范围可以设置得宽一些，否则**AAPS**会不断提示您更改临时基础率或其他设置，有时候可能挺烦人。

之后，对于闭环系统，你通常只会有一个上限值和下限值。这样，**AAPS**更容易达到目标值，并为您提供更好的糖尿病整体控制。

![TARG](../images/setup-wizard/Wizard-Profile-TARG.png)

当四个选项卡都有效时，**保存图标**（右上角）就会变为可用。点击它保存配置文件：

![保存图标](../images/setup-wizard/Wizard-Profile-SaveIcon.png)

点击左上角的“**X**”关闭编辑器。然后，配置文件摘要会显示它的名称、每日基础率总量（∑）、单位，以及 IC 和 ISF 值及其图表：

![Save](../images/setup-wizard/Wizard-Profile-Save.png)

```{admonition} Several defined but only one active profile
:class: note
您可以定义多个配置文件，但任何时候都只能有一个已激活的配置文件在运行。
```

点击右下角的“**▶**”（激活）按钮。“**激活**”界面会打开。由于目前还没有使用任何胰岛素，它会先要求您选择正在使用的胰岛素，以便配置文件切换可以记录下来。在您选择之前，“**激活**”按钮会一直显示为灰色：

![请先选择胰岛素](../images/setup-wizard/Wizard-Profile-Switch-NoInsulin.png)

点击“**选择胰岛素**”，然后选择您之前配置的胰岛素。将百分比保持为 100%，然后点击“**激活**”：

![激活](../images/setup-wizard/Wizard-Profile-Activate.png)

会弹出一个配置文件切换对话框。在这种情况下，请保持预设值不变，并点击“**确定**”确认：

```{admonition} Profile switch dialog
:class: note
以后您将学习如何使用这个通用对话框来应对生病或运动等情况，在这些情况下，您需要根据实际情况更改配置文件。
```

![切换](../images/setup-wizard/Wizard-Profile-Switch.png)

您的配置文件现在已激活。点击“**下一步**”进入下一个界面。

## 胰岛素泵

现在选择您的胰岛素泵。请阅读您的[胰岛素泵](../Getting-Started/CompatiblePumps.md)文档。

滚动列表，选择您的泵。在本例中，我们使用“**虚拟泵**”，在您还在学习、尚未连接真正的泵时，它很有用：

![胰岛素泵](../images/setup-wizard/Wizard-Pump.png)

支持的泵有很多——向下滚动找到您的泵：

![泵（更多）](../images/setup-wizard/Wizard-Pump-More.png)

当您选择一个真正的泵时，**AAPS** 会要求您确认，因为它会把您配置文件中的基础率复制到泵中，并覆盖泵中保存的基础率。只有当您的 **AAPS** 配置文件中的基础率正确时，才点击“**确定**”；否则请点击“**取消**”，以后再切换到这个泵：

![选择硬件泵时的确认](../images/setup-wizard/Wizard-Pump-Confirmation.png)

If the pump you select communicates over Bluetooth, **AAPS** asks for permission to connect to nearby devices once you finish the Wizard (see [Bluetooth permission](#setup-wizard-bluetooth-permission)).

如果您已经设置好配置文件，并且知道如何连接泵，现在就可以连接。否则请暂时保留 **虚拟泵**——您可以随时更改，也可以点击左上角的箭头离开设置向导，先让 **AAPS** 显示一些血糖值。

点击“**下一步**”进入下一个界面。

## APS算法

使用OpenAPS SMB算法作为您的APS算法。虽然名称中有 SMB，但在您熟悉 AAPS 并完成前几个目标之前，算法的 SMB 功能是禁用的。无论如何，OpenAPS SMB 都比 OpenAPS AMA 更新，通常也更好。

SMB 在开始时被禁用，是因为 SMB 功能对血糖升高的反应更快：它使用微型大剂量（Super Micro Bolus），而不是提高基础率百分比。由于刚开始时您的配置文件通常不如积累一些经验后那样好，所以这个功能一开始是禁用的。

```{admonition} Only use the older algorithm **OpenAPS AMA** if you know what you are doing
:class: note
OpenAPS AMA 是最基本的算法，它不支持用微型大剂量来纠正高血糖。在某些情况下，使用此算法可能更好，但它不是推荐选项。
```

选择“**OpenAPS SMB**”，然后点击“**设置**”查看详细信息：

![APS算法](../images/setup-wizard/Wizard-APS.png)

这里唯一的选项是“**启用动态灵敏度**”。暂时请让它保持关闭，不要更改任何内容——只需阅读说明文字。

由于**目标（Objectives）**所带来的限制，您目前反正无法使用“闭环”或“SMB功能”。

返回，然后点击“**下一步**”进入下一个界面：

![APS 设置](../images/setup-wizard/Wizard-APS-Settings.png)

## 灵敏度检测

请保持选择“**灵敏度 Oref1**”作为标准灵敏度插件：

![Sensitivity](../images/setup-wizard/Wizard-Sensitivity.png)

如果点击“**设置**”，您可以查看吸收设置；默认值（_例如_ 6 小时的吸收截止时间）暂时就可以。

![灵敏度设置](../images/setup-wizard/Wizard-Sensitivity-Settings.png)

点击“**下一步**”进入下一个界面。

## 开始目标1

现在您将进入目标（Objectives）——这是使用更多 **AAPS** 功能的资格考核。

点击“**打开目标**”：

![目标](../images/setup-wizard/Wizard-Objectives.png)

在这里，我们开始目标1，即使目前我们的设置还没有完全准备好成功完成这个目标。但这是开始。

Press the "**Start**" button of **Objective 1**:

![目标列表](../images/setup-wizard/Wizard-Objectives-List.png)

该目标会展开，显示其中的各项检查。您可以看到，您已经取得了一些进展，而其他项目还需要完成：

![目标已开始](../images/setup-wizard/Wizard-Objectives-Started.png)

返回，然后点击“**完成**”，完成设置向导：

![完成](../images/setup-wizard/Wizard-Objectives-Finish.png)

点击“**完成**”后，您会进入 **AAPS** 的主界面。可能会打开一个“**通知**”面板，显示一些信息，例如关于您刚刚进行的配置文件切换——点击每条信息下方的“**关闭**”即可清除。

如果您在任何时候意外退出了设置向导，您可以简单地重新启动向导，或者手动更改[AAPS闭环的配置](../SettingUpAaps/ChangeAapsConfiguration.md)。

(setup-wizard-bluetooth-permission)=
## 蓝牙权限

如果您选择通过蓝牙连接的泵（例如 **Omnipod Dash**），会有一个横幅提醒您 **AAPS** 需要蓝牙权限。您现在可以点击“**关闭**”——完成向导后再授予该权限：

![需要蓝牙](../images/setup-wizard/Wizard-Pump-Bluetooth.png)

设置向导完成后，**AAPS** 主界面会显示“**需要权限**”面板。其他权限都已授予；请点击“**蓝牙**”旁边的“**允许**”：

![授予蓝牙权限](../images/setup-wizard/Wizard-Bluetooth-Permission.png)

选择“**允许**”，让 **AAPS** 可以找到并连接您的泵：

![允许蓝牙](../images/setup-wizard/Wizard-Bluetooth-Allow.png)

如果您的**AAPS**闭环已经全部设置完成，请继续阅读下一节[“完成目标”](../SettingUpAaps/CompletingTheObjectives.md)。
