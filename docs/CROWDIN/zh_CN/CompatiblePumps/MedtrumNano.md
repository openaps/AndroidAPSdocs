(medtrum-nano-300u)=
# Medtrum Nano 200U / 300U

本说明用于配置移宇（Medtrum）胰岛素泵。

```{contents} Table of contents
:depth: 1
:local: true
```

## AAPS支持的胰岛素泵功能
* 支持所有闭环功能（包括SMB、TBR等）
* 自动处理夏令时（DST）及时区
* AAPS驱动程序不支持扩展大剂量功能

## 硬件和软件要求
* **兼容的移宇（Medtrum）泵底座与储药器贴片**
    - 当前支持：
        - 移宇 TouchCare Nano 200U，泵底座型号：**MD0201** 和 **MD8201**。
        - 移宇 TouchCare 300U，泵底座型号：**MD8301**。
        - 若您持有不受支持的型号，并愿意捐赠硬件或协助测试，请通过Discord[此处](https://discordapp.com/channels/629952586895851530/1076120802476441641)联系我们。
* 已按照 [构建（Building）AAPS](../SettingUpAaps/BuildingAaps.md) 的说明**构建并安装 AAPS**。
* **兼容的Android手机**（需具备BLE蓝牙连接功能）
    - 请参阅 AAPS [发布说明](../Maintenance/ReleaseNotes.md)

## 在您开始前

**安全第一** 请勿在无法从错误中恢复的环境中进行此操作（必须备有额外的贴片、胰岛素及泵控制设备）。

**经AAPS激活的贴片将无法与PDM及移宇应用程序兼容。** 此前您可能使用过PDM或移宇应用程序向胰岛素泵发送指令。出于安全考虑，已激活的贴片仅限用于激活时使用的设备或应用程序。

*这并不意味着您应当丢弃您的PDM设备。建议将其妥善保管作为应急备用，例如当手机遗失或AAPS运行异常时。*

**当未连接AAPS时，您的胰岛素泵不会停止输注胰岛素** 泵中已按当前激活的配置文件设定了默认基础率。只要AAPS处于运行状态，就会发送最长持续120分钟的临时基础率指令。若因某些原因（如因胰岛素泵与手机距离过远导致通讯中断）泵体未能接收到新指令，临时基础率结束后将自动恢复为泵体预设的基础率。

**AAPS 配置文件不支持以 30 分钟为单位的基础率时间段** 如果您是 AAPS 新用户，第一次设置基础率配置文件，请注意：不支持从半点开始的基础率，您需要调整基础率配置文件，让每个时间段都从整点开始。例如，若您设置了09:30开始、持续2小时至11:30结束的1.1单位基础率，该设置将无法生效。您需要将这个1.1单位的基础率时间段调整为9:00-11:00或10:00-12:00。尽管移宇胰岛素泵硬件本身支持30分钟基础率间隔设置，但AAPS当前算法尚无法兼容此类设置。

**AAPS 不支持 0 U/h 的配置文件基础率** 虽然移宇胰岛素泵支持零基础率，但 AAPS 使用配置文件基础率的倍数来决定自动治疗，因此无法在零基础率下工作。配置文件的最低基础率为 0.05 U/h。

可以通过“断开泵连接”功能，或者组合使用“禁用闭环/临时基础率”或“暂停闭环/临时基础率”，实现临时零基础率。

## 设置

```{caution}
当您用 **AAPS** 激活贴片时，**必须**关闭所有其他能与移宇泵底座通讯的设备，例如正在使用的 PDM 或移宇应用。
```

### 步骤1：选择移宇胰岛素泵

#### 方式一：全新安装

如果您是第一次安装 **AAPS**，**设置向导**会引导您完成设置。到达 **胰岛素泵** 步骤时，请选择 **移宇**。

如果不确定，您也可以先选择 **虚拟泵**，在设置好 **AAPS** 之后再选择 **移宇**（见方法 2）。

![设置向导的胰岛素泵步骤](../images/setup-wizard/Wizard-Pump.png)

#### 方式二：配置界面

在已有的安装中，您可以在 [配置 > 胰岛素泵](#Config-Builder-pump) 中选择 **移宇** 泵：

打开左上角的 **菜单**（☰），点击 **配置** > **胰岛素泵**，然后选择 **移宇** 卡片。同一时间只能启用一个泵。

![配置 > 胰岛素泵，其中有移宇插件](../images/v4/Configuration/configuration_pump_list_4.png)

选中后，**移宇** 卡片会显示两个按钮：**设置** 和 **打开插件**：

![在配置 > 胰岛素泵中选中的移宇插件](../images/v4/Pumps/medtrum_enabled.png)

**打开插件**（或 **管理 → 胰岛素泵**）会打开移宇泵界面。您可以用它更换贴片和查看泵的状态。激活贴片之前，界面如下：

![配对前的移宇泵界面](../images/v4/Pumps/medtrum_pump_screen.png)

(medtrum-step-2)=
### 步骤2：调整移宇设置

在 **配置** > **胰岛素泵** 中，点击 **移宇** 卡片上的 **设置**。您也可以点击移宇泵界面右上角的齿轮图标。这会打开 **Medtrum 泵设置**：

![移宇驱动程序设置](../images/v4/Pumps/medtrum_settings.png)

```{note}
现在已经没有 **序列号** 设置了。第一次激活贴片时，**AAPS** 会通过蓝牙扫描找到您的泵底座（见[步骤 3](#medtrum-activate-patch)），并记住它的序列号。要使用其他泵底座，请参阅[取消配对](#medtrum-unpair)。
```

#### 警报设置

***默认设置：蜂鸣声。***

此设置决定出现警告或错误时泵如何提醒您。

- **蜂鸣声**：出现警报和警告时，贴片会发出蜂鸣声。
- **静音**：出现警报和警告时，贴片不会提醒您。

注意：在静音模式下，**AAPS** 仍会发出警报，具体取决于手机的音量设置。如果您不响应警报，贴片最终会发出蜂鸣声。

#### 泵警告通知

***默认状态：启用。***

此设置决定 **AAPS** 如何显示非紧急的泵警告通知。启用后，出现泵警告时手机上会显示通知，包括：
- 电量不足
- 储药器药量低（20 单位）
- 贴片即将到期

当泵警报设置为 **静音** 时，我们建议保持此设置为启用。无论哪种情况，这些警告也会显示在移宇泵界面的 [活动提醒](#medtrum-active-alarms) 下。

(medtrum-patch-expiration)=
#### 贴片到期

***默认状态：启用。***

此设置将改变贴片的工作模式。启用后，贴片在 3 天后到期；如果您启用了声音，它会发出声音警告。 3 天 8 小时后，贴片停止工作。

如果禁用此设置，贴片在停止工作前不会警告您。使用较新的泵底座固件时，一个贴片最多运行 5 天。

#### 泵到期警告[小时]

***默认值：72小时。***

此设置决定到期警告的时间。当 [贴片到期](#medtrum-patch-expiration) 已启用时，**AAPS** 会在激活后经过这么多小时时显示通知。

#### 每小时最大胰岛素量[单位]

***默认值：25单位。***

此设置将修改每小时的最大胰岛素输注量。如果超过此限制，贴片会暂停输注并发出警报。您可以用泵界面上的 **重置警报** 按钮重置警报，请参阅 [重置警报](#nano-reset-alarms)。

请根据您的胰岛素需求设置合理数值。

#### 每日最大胰岛素量[单位]

***默认值：80单位。***

此设置将修改每日最大胰岛素输注量。如果超过此限制，贴片会暂停输注并发出警报。您可以用泵界面上的 **重置警报** 按钮重置警报，请参阅 [重置警报](#nano-reset-alarms)。

请根据您的胰岛素需求设置合理数值。

Both maximums are in units of insulin (U), also when you use a concentrated insulin such as U200. **AAPS** converts them for the patch. The highest value you can set depends on the patch and on the concentration: with U100 insulin, a Nano 200U patch takes up to 40 U per hour and 180 U per day.

If you use U200 insulin and you set these values in **AAPS** 4.0.1 or older: the patch stopped at twice the value you had set. It now stops at the value you see. Check that both values still fit your needs.

#### 连接错误时扫描

***默认状态：关闭。***

位于**高级设置**项下。

只有在遇到连接问题时才启用此设置。启用后，驱动程序会在尝试重新连接泵之前再次扫描泵。请确保 **AAPS** 的位置信息权限设置为“始终允许”。

### 步骤 2b：AAPS 警报设置

这些设置不属于移宇驱动程序。请通过主界面右上角的 **设置**（齿轮）图标打开它们。更多信息请参阅 [设置](../SettingUpAaps/Preferences.md)。

#### 蓝牙看门狗

打开 **设置** > **胰岛素泵**：

![设置 > 胰岛素泵](../images/preferences/settings_pump.png)

如果 **AAPS** 无法连接泵，**蓝牙看门狗** 会把手机的蓝牙关闭一秒钟。这对某些蓝牙会卡住的手机可能有帮助。

如果您经常遇到与泵的连接问题，请启用此设置。

#### 本地警报

打开 **设置** > **本地警报**：

![设置 > 本地警报](../images/preferences/settings_local_alerts.png)

##### 如果无法连接泵，则发出警报

***默认状态：启用。***

启用移宇驱动程序时，此设置会被强制开启。当无法连接泵时，它会提醒您。当泵超出范围，或者因为贴片或泵底座故障而没有响应时（例如水渗入泵底座和贴片之间），就可能发生这种情况。

出于安全考虑，此设置不可禁用。

##### 泵无法连接阈值

***默认值：30分钟。***

此设置决定 **AAPS** 在提醒您无法连接泵之前等待多长时间。

使用移宇泵时可以更改此设置，但出于安全考虑，我们建议保持为 30 分钟。

(medtrum-activate-patch)=
### 步骤3：激活贴片

**操作前须知：**
- 请准备好您的移宇泵底座和一个新的储药器贴片。
- 请关闭其他能与移宇泵通讯的设备（PDM 和移宇应用）。
- 最好先确保 **AAPS** 已经设置好，并且已[激活配置文件](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)。如果没有激活的配置文件，激活会从 **需要配置文件** 步骤开始，您在这一步选择要激活的配置文件。

#### 开始激活

打开 [移宇泵界面](#nano-overview)（**管理 → 胰岛素泵**），然后点击 **更换贴片**。如果您设置了[设置保护](#Preferences-protection)，必须先输入密码或 PIN 码。

如果已有激活的贴片，系统会先要求您停用它，请参阅 [停用贴片](#nano-deactivate-patch)。

激活过程是一个分步向导。请按照提示操作，完成新贴片的填充和激活。在任何步骤点击 **取消** 都可以停止。

```{important}
只有在向导提示时（充盈完成后），才把贴片贴到身上并插入输注导管。
```

您看到的前几个步骤取决于您的设置：

1. **需要配置文件**：仅在没有激活的配置文件时出现。选择要使用的配置文件，然后继续。
2. **查找泵**：仅在第一次，或在您使用 [取消配对](#medtrum-unpair) 之后出现。把泵底座连接到一个新的贴片上，使它通电。 **AAPS** 会扫描附近的移宇泵底座（它们的名称以 `MT` 开头）。在列表中点击您的泵底座。 **AAPS** 会保存它的序列号，然后直接进入填充贴片步骤。

   ![查找泵步骤正在扫描移宇泵底座](../images/medtrum/activation/FindPump.png)

3. **激活贴片**：仅在 **AAPS** 已经知道您的泵底座时出现。屏幕显示“无有效贴片。按 **下一步** 开始激活过程。”请确保泵底座**还没有**连接到贴片，然后点击 **下一步**。

![开始激活](../images/medtrum/activation/StartActivation.png)

#### 连接并填充贴片

![填充贴片](../images/medtrum/activation/FillPatch.png)

把泵底座连接到贴片，排尽残余空气，然后给贴片填充胰岛素。激活至少需要 70 单位。屏幕会显示储药器中的药量。现在还不要把贴片贴到身上。

检测到贴片并完成填充后，会出现 **下一步** 按钮。点击它。

#### 选择胰岛素

只有当您在 **AAPS** 中设置了不止一种胰岛素时，才会出现此步骤。 Select the insulin you are filling the patch with, then tap **Next**. If you chose another insulin than the one in use, **AAPS** switches to it now, before the prime. If **AAPS** cannot make the switch, the wizard stays on this step and a message tells you why.

#### 充盈贴片

![半按](../images/medtrum/activation/HalfPress.png)

**不要**取下安全锁。半按贴片上的针头按钮，然后点击 **下一步** 开始充盈。

![充盈进度](../images/medtrum/activation/PrimeProgress.png)

请等待充盈完成。

![充盈完成](../images/medtrum/activation/PrimeComplete.png)

充盈完成后，点击 **下一步** 继续。

#### 部位轮换

只有当您使用 [部位轮换](#Aapsscreens-site-rotation) 管理输注部位时（设置 **管理泵部位轮换**），才会出现此步骤。选择您把贴片贴在身体的哪个部位，或者跳过此步骤。

#### 安装贴片

![安装贴片](../images/medtrum/activation/AttachPatch.png)

清洁皮肤并撕下贴纸。取下安全锁，把贴片贴到身上，然后按下针头按钮插入输注导管。

点击 **下一步** 激活贴片。

#### 激活贴片

![激活贴片](../images/medtrum/activation/ActivatePatch.png)

**AAPS** 会激活泵并设置初始基础率。请稍候。激活完成后，会出现以下界面：

![激活完成](../images/medtrum/activation/ActivationComplete.png)

```{admonition} Older screenshot
:class: note
除了 **查找泵** 之外，上面的激活截图来自较早的 **AAPS** 版本，在 **AAPS** 4 中可能看起来不同。
```

它显示贴片中还剩多少单位。点击 **确定** 返回泵界面。

If the patch stopped insulin delivery by itself during the activation, this screen says so in red, with the reason, for example *daily max suspended*. The patch is active. Find the cause, for example a maximum insulin setting that is too low, then tap **Reset alarms** on the pump screen, see [Reset alarms](#nano-reset-alarms).

```{tip}
新的激活完成后，请[导出您的设置](../Maintenance/ExportImportSettings.md)。这样您以后可以恢复这次贴片会话，例如在新手机上。
```

(nano-deactivate-patch)=

### 停用贴片

要停用当前的贴片，请打开 [移宇泵界面](#nano-overview)（**管理 → 胰岛素泵**），然后点击 **更换贴片**。

![停用贴片](../images/medtrum/activation/DeactivatePatch.png)

系统会要求您确认要停用当前的贴片。**此操作无法撤销。**点击 **下一步** 停用，或点击 **取消** 返回泵界面。

![停用进度](../images/medtrum/activation/DeactivateProgress.png)

如果 **AAPS** 无法停用贴片（例如泵底座已经从贴片上取下），请点击 **丢弃** 忘记当前的贴片会话。然后您就可以激活新的贴片。

![停用完成](../images/medtrum/activation/DeactivateComplete.png)

停用完成后，收回针头，并把贴片从身上取下。取下泵底座，并处理掉用过的贴片。点击 **确定** 返回泵界面，或点击 **下一步** 开始激活新的贴片。

(nano-resume-interrupted-activation)=

### 继续中断的激活

如果贴片激活被中断（例如手机电池没电），您可以继续激活。打开 [移宇泵界面](#nano-overview)（**管理 → 胰岛素泵**），然后点击 **更换贴片**。

![继续中断的激活](../images/medtrum/activation/ActivationInProgress.png)

点击 **下一步** 继续激活。点击 **丢弃** 重置激活状态，这样您就可以激活新的贴片。

![正在读取激活状态](../images/medtrum/activation/ReadingActivationStatus.png)

```{admonition} Older screenshot
:class: note
**停用贴片** 和 **继续中断的激活** 中的截图来自较早的 **AAPS** 版本，在 **AAPS** 4 中可能看起来不同。
```

驱动程序会从泵读取激活状态。如果读取成功，向导会从中断的步骤继续。

(nano-overview)=

## 泵界面

移宇泵界面（**管理 → 胰岛素泵**）显示移宇贴片的当前状态。它还有更换贴片、重置警报和刷新状态的按钮。顶部的横幅显示重要状态，例如 **贴片未激活** 或 **泵暂停了**。

![贴片已激活的移宇泵界面](../images/v4/Pumps/medtrum_pump_screen_active.png)

界面可以显示以下几行。有些行只在有值时才显示。

- **上次连接**：**AAPS** 上次连接泵是多久以前。
- **上次大剂量**：最近一次输注的大剂量。
- **电池**：贴片当前的电池电压。
- **储药器**：储药器中当前的药量。
- **序列号**：您的泵底座的序列号。
- **泵状态**：泵当前的状态。例如 **已激活**（贴片已激活并正常运行）或 **已停止**（贴片未激活）。
- **基础率**：您的配置文件中当前正在运行的基础率。
- **临时基础率**：正在运行的临时基础率（如果有）。
- **活性大剂量**：当前正在输注的大剂量。
- **活动提醒**：请参阅[下文](#medtrum-active-alarms)。
- **泵类型**：您的泵底座的型号。
- **固件版本**：泵底座的固件版本。
- **贴片编号**：已激活贴片的序号。每次激活新的贴片，它都会加 1。
- **激活**：贴片激活的日期和时间，以及距今多久。
- **贴片过期**：贴片到期的日期和时间。如果 [贴片到期](#medtrum-patch-expiration) 已关闭，则显示 **未启用**。

(medtrum-active-alarms)=
### 活动提醒

这一行显示当前所有活动的警报，例如储药器药量低或贴片即将到期。

### 刷新

此按钮刷新贴片的状态。只有当有激活的贴片，并且 **AAPS** 此时没有连接泵时，才能使用它。

### 更换贴片

此按钮启动更换贴片的向导。详见[激活贴片](#medtrum-activate-patch)获取更多信息。

(medtrum-unpair)=
### 取消配对

只有当 **AAPS** 知道一个泵底座时，才会显示此按钮。它会清除保存的泵底座序列号并断开连接。下次激活贴片时，**AAPS** 会再次扫描泵底座（**查找泵** 步骤）。如果您要换用其他泵底座，请使用此按钮。只有在没有激活的贴片时才这样做。

(nano-reset-alarms)=

### 重置警报

只有当贴片自己暂停输注时（例如出现每日最大胰岛素量警报之后），泵界面上才会显示 **重置警报** 按钮。点击它可以重置警报并恢复胰岛素输注。

![重置警报](../images/medtrum/ResetAlarms.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中泵界面看起来不同，但 **重置警报** 按钮的作用相同。
```

## 切换手机，导出/导入设置

换用新手机时，请按以下步骤操作：
* 在旧手机上[导出设置](../Maintenance/ExportImportSettings.md)。
* 把设置文件从旧手机传到新手机，然后导入到 **AAPS** 中。在导入界面上勾选 **同时替换泵设置**，否则贴片会话不会转移到新手机。

导入的设置文件必须来自您现在使用的贴片会话，否则贴片无法连接（请参阅[无管泵](#ExportImportSettings-tubeless-pumps)）。

导入设置后，驱动程序会与泵同步历史记录。这可能需要一段时间，取决于设置文件有多旧。同步进度（“正在同步记录，剩余……条”）会显示在主界面上：

![同步进度](../images/medtrum/SyncProgress.png)

(medtrum-nano-troubleshooting)=

## 故障排除

### 连接问题

如果您遇到连接超时或其他连接问题：
- 在 **AAPS** 的 Android 应用设置中，把位置信息权限设置为“始终允许”。
- 尝试启用 **连接错误时扫描**（Medtrum 泵设置 > **高级设置**）和 **蓝牙看门狗**（**设置** > **胰岛素泵**），请参阅[步骤 2](#medtrum-step-2)。

### 蓝牙问题
关于蓝牙连接、泵/Pod 掉线以及激活和连接方面的已知问题，请参见[蓝牙故障排除](../GettingHelp/BluetoothTroubleshooting.md)

### 激活中断

如果激活被中断（例如手机电池没电或手机崩溃），您可以继续激活。点击泵界面上的 **更换贴片**，然后按照 [继续中断的激活](#nano-resume-interrupted-activation) 中的步骤操作。

### 预防贴片故障

贴片可能出现多种故障。为避免频繁出现故障：
- 请确保泵底座已正确安装在贴片中，并且看不到缝隙。
- 填充贴片时请勿对推杆施加过大压力。请勿超过您所用型号的最大填充量进行填充。

## 获取帮助途径

移宇驱动程序的所有开发工作均由社区**志愿者**完成；请您在寻求帮助前谨记这一事实并遵循以下准则：

-  **第0级：**查阅本文档相关章节，确保您已理解遇到问题的功能模块的正确运作方式。
-  **第一级：**若您遇到的问题无法通过本文档解决，请通过[此邀请链接](https://discord.gg/4fQUWHZ4Mw)加入**Discord**平台的*#Medtrum*频道寻求帮助。
-  **第二级：**请在 [Issues](https://github.com/nightscout/AAPS/issues) 中搜索现有问题，看看您的问题是否已经有人报告过。如果已经存在，请确认、评论或补充关于您的问题的信息。如果没有，请创建一个[新问题](https://github.com/nightscout/AndroidAPS/issues)并附上[您的日志文件](../GettingHelp/AccessingLogFiles.md)。
-  **请保持耐心——我们社区成员多为热心志愿者，问题的解决往往需要用户和开发者双方投入时间与耐心。**