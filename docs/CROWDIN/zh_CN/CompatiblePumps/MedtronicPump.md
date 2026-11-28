# 美敦力胰岛素泵

该驱动不适用于任何新型号，包括所有以G结尾的型号（530G、600系列[630G、640G、670G]、700系列[770G、780G]等）。

以下型号与固件组合兼容：

- 512/712（任何固件版本）
- 515/715（任何固件版本）
- 522/722（任何固件版本）
- 523/723（固件 2.4A 或更低版本）
- 554/754 欧盟版（固件 2.6A 或更低版本）
- 554/754 加拿大版（固件 2.7A 或更低版本）

您可在[OpenAPS文档](https://openaps.readthedocs.io/en/latest/docs/Gear%20Up/pump.html#how-to-check-pump-firmware-check-for-absence-of-pc-connect)或[LoopDocs](https://loopkit.github.io/loopdocs/build/step3/#medtronic-pump-firmware)中查看如何检查泵的固件版本。

    {contents} 目录
    :depth: 1
    :local: true

## AAPS支持的胰岛素泵功能

* 需要一台 RileyLink 兼容设备来与 **AAPS** 通讯。
* 自动处理夏令时（DST）和时区。

## 硬件和软件要求

- **手机：** 美敦力驱动程序应适用于任何支持蓝牙连接的 Android 手机。**重要提示：手机制造商的蓝牙实现方式可能有所不同，因此每种手机型号的表现也可能不同。例如，某些手机处理启用/禁用蓝牙的方式会有所不同。这可能会影响当AAPS需要重新连接到您的Rileylink类型设备时的用户体验。**
- **RileyLink兼容设备：** 安卓手机无法直接与美敦力泵通讯，需要额外的设备来处理通讯。该设备将通过蓝牙与您的手机连接，并通过兼容的无线连接与您的泵通讯。首个此类设备被称为Rileylink，但现在已有多种其他选择可提供额外功能。
    
    - Rileylink可在[getrileylink.org](https://getrileylink.org/product/rileylink916)获取
    - Orangelink可在[getrileylink.org](https://getrileylink.org/product/orangelink)获取
    - Emalink(多种型号可选)可在[github.com](https://github.com/sks01/EmaLink)获取
    - Gnarl(需要额外DIY)详情请见[github.com](https://github.com/ecc1/gnarl)

各款Rileylink兼容设备的对比图表可在[getrileylink.org](https://getrileylink.org/rileylink-compatible-hardware-comparison-chart)查看

(MedtronicPump-configuration-of-the-pump)=

## 泵的配置

为便于AAPS远程发送指令，需在泵上配置以下设置。美敦力715泵上更改每个设置所需的操作步骤已在各项设置后用括号标出。具体步骤可能因泵型号和/或固件版本而异。

- **启用泵的远程模式**（在泵上按Act键，进入Utilities -> Remote Options，选择On，在下一屏幕选择Add ID并添加任意随机ID如111111）。远程ID列表中必须至少有一个ID，泵才会接收远程通讯。
- **Set Max Basal** (On the pump press Act and go to Basal and then select Max Basal Rate) As an example setting this value to four times your maximum standard basal rate would allow a 400% Temporary Basal Rate. 泵允许的最大值为每小时34.9单位。
- **Set Max Bolus** (On the pump press Act and go to Bolus and then select Max Bolus) This is the largest bolus that the pump will accept. 泵允许的最大值为25单位。
- **将配置文件设为标准**。（在泵上按Act键，进入Basal然后选择Patterns）泵只需一个配置文件，因为AAPS将在您的手机上管理不同的配置文件。无需其他模式。
- **设置临时基础率类型**（在泵上按Act键，进入Basal然后选择Temp Basal Type）。选择绝对量（非百分比）。

## 手机/AAPS的美敦力配置

- **不要通过手机蓝牙菜单配对RileyLink兼容设备。** 若通过手机蓝牙菜单配对，按照以下说明操作时将导致AAPS无法识别您的RileyLink兼容设备。
- 禁用您手机上的自动屏幕旋转功能。在某些设备上，自动屏幕旋转会导致蓝牙会话重新启动，这会给您的美敦力泵带来问题。 
- 在AAPS中有两种配置美敦力泵的方式：

1. 使用新安装时的设置向导
2. 在 **配置** > **胰岛素泵** 中，选择 **Medtronic**
    
    ![配置 > 胰岛素泵，带 Medtronic 插件](../images/v4/Configuration/configuration_pump_list_3.png)
    
    选择后，**Medtronic** 卡片上会显示两个按钮：**设置** 和 **打开插件**：
    
    ![在 配置 > 胰岛素泵 中选择的 Medtronic 插件](../images/v4/Pumps/medtronic_enabled.png)
    
    **设置** 会打开 Medtronic 驱动程序的设置：
    
    ![Medtronic 驱动程序设置](../images/v4/Pumps/medtronic_settings.png)
    
    **打开插件**（或 **管理** > **泵**）会打开 Medtronic 泵界面。配对泵之前，它看起来是这样的：
    
    ![配对前的 Medtronic 泵界面](../images/v4/Pumps/medtronic_pump_screen.png)

使用设置向导配置美敦力泵时，可能会因蓝牙问题（例如无法成功连接泵）而无法完成设置。若发生此情况，您应选择虚拟泵选项以完成配置，并通过使用选项2进行进一步故障排除。

在设置 AAPS 与您的美敦力泵配合使用时，您需要在 **设置** 中设定以下项目（参见上面的设置图片）：

- **泵序列号**：显示在泵背面，以SN开头。只需输入显示的6位数字，无需输入任何字母字符（例如123456）。
- **泵型号**：您正在使用的泵型号（例如522）。 
- **泵频率**：根据泵的原始销售地区有两种选项。 Please check the [FAQ](#MedtronicPump-faq) if you are unsure which option to select: 
    - for US & Canada, frequency used is 916 MHz
    - for Worldwide, frequency used is 868 MHz
- **泵上的最大基础率(U/h)**：必须与泵上的设置保持一致（参见上文“泵的配置”部分）。同样，必须谨慎选择此设置，因为它决定了 AAPS 能通过基础率输注多少胰岛素。这将实际设定临时基础率的最大值。例如，将此值设为标准最大基础率的四倍，将允许400%的临时基础率。泵允许的最大值为每小时34.9单位。
- **泵上的最大大剂量（U）**（每小时）：必须与泵上的设置保持一致（参见上文“泵的配置”部分）。此设置需要慎重考虑，因为它决定了 AAPS 能设置的最大大剂量。
- **启动大剂量之前的延迟**：发出大剂量指令后，到指令真正发送给泵之前等待的秒数。这段时间让用户在错误发送大剂量指令时可以取消该大剂量。无法取消已通过 AAPS 开始的大剂量。取消已开始的大剂量的唯一方法是手动暂停泵，然后再恢复。
- **Medtronic Encoding**: Determines where the Medtronic encoding is carried out (hardware or software). 首选选择硬件编码（即由Rileylink兼容设备执行），这样可减少数据传输量。若出现频繁断开连接的情况，选择软件编码（即由AAPS执行）可能有所帮助。如果您在Rileylink设备上使用0.x版本固件，此设置将被忽略。
- **电池类型 (电源视图)**：为了正确判断剩余电量，您应选择正在使用的 AAA 电池类型。当选择非简易视图时，AAPS将显示计算得出的剩余电量百分比及电压值。可选选项如下：
    
    - 未选择 (简单视图)
    - 碱性电池 (扩展视图)
    - 锂电池(扩展视图)
    - 镍锌电池(扩展视图)
    - 镍氢电池 (扩展视图)
- **使用扫描**：在连接 RileyLink 兼容设备之前启用蓝牙扫描。这将提高设备连接的可靠性。

- **通过OrangeLink/EmaLink/DiaLink报告电池电量**：此功能仅支持较新的 link 设备，例如 EmaLink 或 OrangeLink。该值在 Medtronic 泵界面上显示为 **RileyLink 电池**。
- **设置中性临时基础率**：默认情况下，当临时基础率正在运行时，美敦力泵会在整点发出提示音。启用此选项可通过在整点切换时中断临时基础率来减少提示音次数。

(pairing-your-rileylink-compatible-device)=

### 配对您的 RileyLink 兼容设备

您的 RileyLink 兼容设备是在 Medtronic 泵界面中配对的，而不是在手机的蓝牙菜单中配对：

- 打开泵界面（**管理** > **泵**，或在 **配置** > **胰岛素泵** 中 Medtronic 卡片上的 **打开插件**）。
- 点击 **配对 RileyLink**。 **AAPS** 会搜索附近的 RileyLink 兼容设备。
- 在列表中点击您的设备。当显示 **RileyLink已成功配对** 时，点击 **确定**。

## Medtronic 泵界面

要打开 Medtronic 泵界面，请进入 **管理** > **泵**。泵界面显示当前的泵状态信息，以及一些美敦力专用的操作（参见上面的泵界面图片）。

- **RileyLink状态**：显示手机与Rileylink兼容设备之间的当前连接状态。这应始终显示为"已连接"。任何其他状态都可能需要用户干预。 
- **RileyLink电量**：显示EmaLink或OrangeLink设备的当前电量。仅当在 Medtronic 设置中启用了 **通过OrangeLink/EmaLink/DiaLink报告电池电量** 时显示。
- **泵状态**：显示泵连接的当前状态。由于泵不会持续连接，这里主要会显示睡眠图标。其他可能状态包括：AAPS尝试发送命令时的"正在唤醒"状态，以及其他可能的泵命令状态如"获取时间"、"设置临时基础率"等。
- **电池**：根据 Medtronic 设置中 **电池类型 (电源视图)** 所选的值显示电池状态。
- **上次连接**：显示最近一次成功泵连接发生的时间间隔。
- **上次大剂量**：距离上次成功输注大剂量过了多长时间。
- **基础率**：这是您当前配置文件中泵在此小时运行的基础率。
- **临时基础率**：当前正在输注的临时基础率，可能为 0 单位/小时。
- **储药器**：储药器中的胰岛素量(至少每小时更新一次)。
- **错误**：出现问题时显示的错误字符串(主要显示配置中的错误)。

屏幕底部有以下按钮：

- **刷新**用于刷新泵的当前状态。仅当连接长时间中断时才应使用此功能，因为这将需要完整的数据刷新(检索历史记录、获取/设置时间、获取配置文件、获取电池状态等)。
- **配对 RileyLink**：查找并配对您的 RileyLink 兼容设备（参见[上文](#pairing-your-rileylink-compatible-device)）。
- **泵历史记录**：显示泵历史记录（参见[下文](#MedtronicPump-pump-history)）。
- **RileyLink 统计**：显示 RileyLink 统计（参见[下文](#MedtronicPump-rl-status-rileylink-status)）。
- **唤醒和调整** 和 **重置 RileyLink**：参见下文的[手动操作](#medtronic-actions)。
- **清除大剂量锁定**：仅在大剂量之后短时间内显示，此时 **AAPS** 正在等待泵完成大剂量输注。点击它可结束等待。

(MedtronicPump-pump-history)=

## 泵历史记录

![泵历史记录界面及其筛选按钮](../images/Medtronic03.png)

泵历史记录每5分钟检索一次并存储在本地。仅存储最近24小时的历史记录。这样在需要时可以方便地查看泵的行为。只存储与 AAPS 相关的项目，不包括无关的配置功能。

在泵界面上点击 **泵历史记录** 即可打开。默认选中 **全部**。点击顶部的某个筛选按钮（例如 **大剂量**、**基础率** 或 **告警**），只显示一种类型的条目。

(MedtronicPump-rl-status-rileylink-status)=

## RL状态(RileyLink状态)

![RileyLink 状态 - 设置](../images/Medtronic04.png) ![RileyLink 状态 - 历史记录](../images/Medtronic05.png)

RL状态对话框包含两个标签页：

- **设置**：显示RileyLink兼容设备的设置信息：配置地址、连接设备、连接状态、连接错误和RileyLink固件版本。设备类型始终为美敦力泵，型号即您的泵型号，序列号为配置的序列号，泵频率显示您使用的频率，最后频率为上次使用的频率。
- **历史记录**：显示通讯历史记录，其中带有RileyLink的项目显示RileyLink状态变更，美敦力项目显示发送给泵的指令。

(medtronic-actions)=

## 手动操作

使用 Medtronic 驱动程序时，泵界面（**管理** > **泵**）上有两个额外的操作：

- **唤醒和调整** - 如果 AAPS 长时间未连接到您的泵（本应每 5 分钟连接一次），您可以强制进行调整（Tune Up）。此操作将通过搜索您泵可能使用的所有无线电频率来尝试建立连接。若成功建立连接，该成功频率将被设为默认值。调整运行期间，泵界面上的 RileyLink 状态会显示出来。如果调整失败（例如因为泵超出范围），**AAPS** 会大约每 10 分钟自动重试一次。
- **重置 RileyLink** - 如果您重置了 RileyLink 兼容设备，可能需要使用此操作，以便重新配置该设备（设置频率、设置频率类型、配置编码）。

## 重要说明

### 需要特别注意NS配置

AAPS使用序列号进行同步，且该序列号会暴露给NS。由于掌握旧款美敦力泵的序列号可能被用于远程控制泵，请特别注意强化NS站点防护，防止泵序列号泄露。参见 https://nightscout.github.io/nightscout/security/

### OpenAPS用户

OpenAPS用户须知：AAPS与美敦力泵配合使用的方案与OpenAPS完全不同。使用 AAPS 时，与泵交互的主要方式是通过您的手机。 In normal use cases it is likely that the only time it is required to use the pump menu is when changing reservoirs. 这与使用 OpenAPS 时很不同：在 OpenAPS 中，通常至少有一部分大剂量是通过泵上的快速大剂量按钮输注的。如果用泵手动输注大剂量，而 AAPS 同时也尝试输注，可能会出现问题。系统设有检查机制来预防此类问题，但仍应尽可能避免这种情况。

### 日志记录

如需排查美敦力泵功能问题，请点击屏幕左上角菜单图标，选择"维护"和"日志设置"。排查美敦力问题时，需勾选Pump(泵)、PumpComm(泵通讯)、PumpBTComm(泵蓝牙通讯)日志项。

### 美敦力CGM

美敦力CGM当前不受支持。

### 手动操作泵

应避免在泵上手动输注大剂量或设置临时基础率。所有此类指令均应通过AAPS发送。若必须手动操作，每次操作间隔需至少3分钟以降低风险。

### 时区变更、夏令时(DST)及携带美敦力泵与AAPS出行注意事项

AAPS会自动检测时区变更，并在手机切换至新时间时更新泵的时间。

向东旅行意味着您要在当前时间上增加小时数（例如从 GMT+0 到 GMT+2），这不会导致任何问题，因为时间不会重叠（例如不可能出现同一个小时两次）。但是，向西旅行可能会导致问题，因为实际上时间在倒退，这可能导致 IOB 数据不正确。

开发人员已经知道向西旅行时出现的问题，并正在研究可能的解决方案。详情参见 https://github.com/andyrozman/RileyLinkAAPS/issues/145 。目前请注意该问题可能发生，变更时区时需谨慎监测。

### GNARL是否完全兼容Rileylink设备？

GNARL 代码完全支持 AAPS 中美敦力驱动程序使用的所有功能，这意味着它是完全兼容的。需注意：这需要额外操作，您必须获取兼容硬件并将GNARL代码加载至设备。

**作者说明：** 请注意GNARL软件仍处于实验阶段且测试有限，其安全性暂无法与RileyLink相提并论。

(MedtronicPump-faq)=

## 常见问题解答

(MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)=

### What to do if I lose connection to RileyLink and/or pump?

可尝试以下多种方法解决连接问题。

- 如上所述，在泵界面（**管理** > **泵**）上点击 **唤醒和调整**。
- 禁用手机蓝牙10秒后重新启用。这将强制Rileylink设备重新连接手机。
- 重置Rileylink设备。然后您必须在泵界面（**管理** > **泵**）上点击 **重置 RileyLink**。
- 其他用户发现，当常规方法无效时，以下步骤可有效恢复连接： 
    1. 重新启动手机
    2. *在*手机重启期间同时重启Rileylink设备
    3. 打开AAPS并等待连接恢复

### 如何确定我的泵使用什么频率

![Pump Model](../images/Medtronic06.png)

泵背面标有型号及特殊三字母代码。前两个字母决定频率类型，最后一个字母决定颜色。以下是频率的可能取值：

- NA - 北美地区（频率选择中需选"美国及加拿大(916 MHz)"）
- CA - 加拿大（频率选择中需选"美国及加拿大(916 MHz)"）
- WW - Worldwide (in frequency selection you need to select "Worldwide (868 MHz)")

(MedtronicPump-pump-unreachable)=

### 如何修复“泵无法连接”（pump unreachable）错误

有些美敦力泵在 **AAPS** 更新后会报告“泵无法连接”（pump unreachable）错误。要修复此问题，请更改编码类型：

1. 进入 **配置** > **胰岛素泵**，然后点击 **Medtronic** 卡片上的 **设置**。
2. Set **Medtronic Encoding** to **Hardware 4b6b Encoding**.

## 获取帮助途径

美敦力驱动程序由社区以**志愿**方式开发。在寻求帮助之前，请：

1. **阅读**本文档的相关章节，确认该功能应该如何工作。
2. 在 [Discord](https://discord.gg/4fQUWHZ4Mw) 的 *#AAPS* 频道或其他[社区频道](../GettingHelp/WhereCanIGetHelp.md)中**提问**。
3. **报告问题**：先搜索[现有问题](https://github.com/nightscout/AndroidAPS/issues)；如果您的问题不在其中，请创建一个[新问题](https://github.com/nightscout/AndroidAPS/issues)，并附上您的[日志文件](../GettingHelp/AccessingLogFiles.md)。

寻求帮助时，请提供您的手机品牌和型号、Android 版本、**AAPS** 版本，以及用简单英文写的问题描述（有什么变化，上次正常工作是什么时候）。