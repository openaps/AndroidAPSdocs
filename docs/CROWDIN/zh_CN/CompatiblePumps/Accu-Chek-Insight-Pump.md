# Accu-Chek Insight

**本软件是 DIY 人工胰腺解决方案的一部分，不是商业产品， 需要您自己阅读、学习并理解这个系统，包括如何使用它。它不会替您完成全部的糖尿病管理， 但如果您愿意投入必要的时间， 它可以帮助您改善糖尿病控制和生活质量。不要急于求成， 请给自己留出学习的时间。您要为自己使用它的一切行为 独自承担责任。**

```{admonition} Accu-Chek Insight 正在逐步停用 :class: note

罗氏（Roche）正在退出胰岛素泵市场，把糖尿病业务重点重新放在 Accu-Chek SmartGuide CGM 上。罗氏已宣布停止销售 Accu-Chek Combo 和 Accu-Chek Insight 两款泵；剩下的 Accu-Chek Solo 微型泵也在逐步停用（德国的最后供货在 2025 年底）。这一变化按地区推行，从德国开始，其他欧洲市场预计随后跟进。 Insight 的支持已被列为已结束（请参阅[不再销售的泵](./Future-possible-Pump-Drivers.md)）。如果您依赖这款泵，请提前计划换用一款受支持的泵。

    <br />```{note}
    在 **AAPS** 拥有自己的 Insight 驱动程序之前，Insight 是通过单独的 [SightRemote](https://github.com/TebbeUbben/SightRemote) 应用控制的。现在已不需要 SightRemote，它也不再维护：如果您手机上还装着当时的 SightRemote，请将其卸载，改用当前版本的 **AAPS**。
    

```{contents} 目录 :depth: 1 :local: true

    <br />## 泵与 AAPS 配合使用时的功能
    
    * 通过手机自带的蓝牙与 **AAPS** 通讯，不需要额外的通讯设备。
    * 自动处理夏令时（DST）和时区。
    
    ## 硬件和软件要求
    
    * 一台罗氏 Accu-Chek Insight 泵（任何固件版本都可以使用）
    
    注意：AAPS 始终将数据写入 **泵中的第一个基础率配置文件**。
    
    * 一部运行 Android 12 或更高版本的 Android 手机（请参阅[手机](../Getting-Started/Phones.md)）
    * 手机上已安装 AAPS 应用
    
    ## 设置
    
    * Insight 泵同一时间只能连接一台设备。如果您以前使用过 Insight 遥控器（血糖仪），必须先从泵的已配对设备列表中删除该血糖仪：**Menu**（菜单）> **Settings**（设置）> **Communication**（通讯）> **Remove device**（删除设备）。
    
       ![Screenshot of Remove Meter Insight](../images/Insight_RemoveMeter.png)
    
    * 在[配置 > 胰岛素泵](#Config-Builder-pump)中，选择 **Accu-Chek Insight** 卡片。同一时间只能启用一个泵。
    
       ![配置 > 胰岛素泵，带有 Accu-Chek Insight 插件](../images/v4/Configuration/configuration_pump_list_1.png)
    
       选中后，**Accu-Chek Insight** 卡片会显示两个按钮：**设置** 和 **打开插件**：
    
       ![在配置 > 胰岛素泵中已选中的 Accu-Chek Insight 插件](../images/v4/Pumps/accu_chek_insight_enabled.png)
    
       **设置** 打开 Accu-Chek Insight 驱动程序的设置（请参阅 [AAPS 中的设置](#Accu-Chek-Insight-Pump-settings-in-aaps)）。
    
       **打开插件**（或 **管理 → 胰岛素泵**）打开 Accu-Chek Insight 泵界面。泵配对之前，界面如下所示：
    
       ![配对前的 Accu-Chek Insight 泵界面](../images/v4/Pumps/accu_chek_insight_pump_screen.png)
    
    (accu-chek-insight-pairing)=
    ### 配对
    
    * 在泵界面上，点击 **Insight 配对**。配对向导打开，并搜索附近的蓝牙设备（下图上部）。
    * 在 Insight 泵上，进入 **Menu**（菜单）> **Settings**（设置）> **Communication**（通讯）> **Add Device**（添加设备）。泵会显示下面的界面（下图下部），其中有泵的序列号。
    
       ![Screenshot of Insight Pairing 1](../images/Insight_Pairing1.png)
    
    * 回到手机上，在蓝牙设备列表中点击泵的序列号。如果 Android 要求您确认配对，请点击 **配对**。
    
       ![Screenshot of Insight Pairing 2](../images/Insight_Pairing2.png)
    
    * 泵和手机都会显示一个代码。请检查两台设备上的代码是否相同。在泵上确认，然后在手机上点击 **是**。（如果代码不一致，请点击 **否**。）
    
       ![Screenshot of Insight Pairing 3](../images/Insight_Pairing3.png)
    
    * 手机显示 **配对已完成**。点击 **退出** 返回泵界面。
    
       ![Screenshot of Insight Pairing 4](../images/Insight_Pairing4.png)
    
    * 要检查一切是否正常，请查看泵界面（**管理 → 胰岛素泵**）。泵配对后，界面会显示泵的信息，例如 **序列号**、**生产日期**、**发行软件版本** 和 **蓝牙地址**。
    
       ![Screenshot of Insight Pairing Information](../images/Insight_PairingInformation.png)
    
       ```{admonition} 旧截图
       :class: note
       除第一张图的上部以外，上面的配对截图来自较早的 **AAPS** 版本，在 **AAPS** 4 中可能看起来不同。
       ```
    
    * 要删除配对，请在泵界面上点击 **取消配对**，然后确认 **重置配对信息？**。之后会再次出现 **Insight 配对** 按钮。
    
    注意：泵和手机之间没有持续的连接。 **AAPS** 只在需要时才连接（例如设置临时基础率、输注大剂量或读取泵的历史记录时）。否则手机和泵的电池都会耗电太快。
    
    (Accu-Chek-Insight-Pump-settings-in-aaps)=
    ## AAPS 中的设置
    
    要打开设置，请在 **配置** > **胰岛素泵** 中点击 **Accu-Chek Insight** 卡片上的 **设置**，或点击泵界面右上角的齿轮图标。
    
    ![Accu-Chek Insight driver settings](../images/v4/Pumps/accu_chek_insight_settings.png)
    
    In the Insight settings in **AAPS** you can enable the following options:
    
    * **Log reservoir changes**: automatically records an insulin cartridge change when you change the cartridge in the pump.
    
    * **记录管路更换**：当您在泵上运行“tube filling”（管路充盈）程序时，在 **AAPS** 数据库中添加一条备注。
    
    * **记录位置更换**：当您在泵上运行“cannula filling”（导管充盈）程序时，在 **AAPS** 数据库中添加一条备注。**注意：更换输注部位也会重置 Autosens。**
    
    * **记录电池更换**：当您给泵装入新电池时，记录一次电池更换。
    
    * **记录操作模式更改**：每当您启动、停止或暂停泵时，在 **AAPS** 数据库中添加一条备注。
    
    * **记录报警**：每当泵发出警报时，在 **AAPS** 数据库中添加一条备注（提醒、大剂量取消和 TBR 取消除外，它们不会被记录）。
    
    * **启用 TBR (临时基础率) 模拟**：Insight 泵设置的临时基础率（TBR）最高只能到 250%。为了绕过这个限制，当请求的 TBR 超过 250% 时，TBR 模拟会让泵用扩展大剂量输注额外的胰岛素。
    
      **注意：同一时间只能使用一个扩展大剂量。同时使用多个扩展大剂量可能会导致错误。**
    
    * **在手动输注大剂量时禁用振动**：Insight 泵输注手动大剂量（或扩展大剂量）时不再振动。仅适用于 Insight 固件 3.x。
    
    * **在自动输注大剂量时禁用振动**：Insight 泵输注自动大剂量（SMB 或使用 TBR 模拟的临时基础率）时不再振动。仅适用于 Insight 固件 3.x。
    
    * **最小恢复持续时间 [s]** 和 **最大恢复时间 [s]**：连接尝试失败后，**AAPS** 等待多久再重试。可设置0至20秒的间隔时间。如果您遇到连接问题，请选择更长的等待时间。
        <br><br>示例：最小恢复时间 = 5，最大恢复时间 = 20
        <br><br>无连接 -> 等待 <b>5</b> 秒。
          <br>  重试 -> 无连接 -> 等待 <b>6</b> 秒。
          <br>  重试 -> 无连接 -> 等待 <b>7</b> 秒。
          <br>  重试 -> 无连接 -> 等待 <b>8</b> 秒。
          <br>……
          <br>重试 -> 无连接 -> 等待 <b>20</b> 秒。
          <br>重试 -> 无连接 -> 等待 <b>20</b> 秒。
          <br>……
    
    * **断开连接延迟 [s]**：操作完成后，**AAPS** 等待多久（以秒为单位）再与泵断开连接。可设置0至15秒的间隔时间。默认值为 5 秒。
    
    在泵停止的时间段内，**AAPS** 会记录 0% 的临时基础率。
    
    ### 泵界面
    
    Accu-Chek Insight 泵界面（**管理 → 胰岛素泵**）显示泵的当前状态，例如 **状态**、**上次连接**、**操作模式**、**电池**、**储药器量**、今天的每日总剂量（**大剂量日总量**、**基础日总量**）、基础率和最后一次大剂量。泵配对后，界面上有这些按钮：
    
    * **刷新**：刷新泵的状态。
    * **启用 TBR (临时基础率) 结束通知 (泵设置)** / **禁用TBR (临时基础率) 结束通知 (泵设置)**：标准的 Insight 泵在 TBR 结束时会发出警报。这个按钮可以打开或关闭该警报，不需要配置软件。
    * **取消配对**：删除与泵的配对（请参阅[配对](#accu-chek-insight-pairing)）。
    
    ![Screenshot of Insight Status](../images/Insight_Status2.png)
    
    ```{admonition} 旧截图
    :class: note
    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，泵界面看起来不同，并且还有一个 **取消配对** 按钮。
    

## 泵体参数设置

按以下方式配置泵体警报：

* Menu（菜单）> Settings（设置）> Device settings（设备设置）> Mode settings（模式设置）> Quiet（静音）> Signal（信号）> Sound（声音）
* Menu（菜单）> Settings（设置）> Device settings（设备设置）> Mode settings（模式设置）> Quiet（静音）> Volume（音量）> 0（删除所有条）
* Menu（菜单）> Modes（模式）> Signal mode（信号模式）> Quiet（静音）

该设置将静默所有泵体警报，由AAPS判定警报相关性。若AAPS未确认警报，泵体将逐级提升提示强度（先鸣响后震动）。

(Accu-Chek-Insight-Pump-vibration)=

### 振动

根据泵的固件版本不同，Insight 每次输注大剂量时都会短暂振动（例如 AAPS 发出 SMB 时，或 TBR 模拟输注扩展大剂量时）。

* 固件 1.x：设计上没有振动。
* 固件 2.x：无法禁用振动。
* 固件3.x版本：AAPS执行静默大剂量输注。

固件版本信息可通过菜单查询。

## 更换电池

Battery life for Insight when looping ranges from 10 to 14 days, maximum 20 days. 该数据由使用劲量锂电池的用户提供。

Insight泵体内置微型电池，可在更换可拆卸电池时维持时钟等核心功能运行。若更换电池耗时过长导致内置电池耗尽，时钟将重置，插入新电池后需重新输入时间日期。若发生此情况，因时间戳无法正确识别，电池更换前所有AAPS记录将不再参与计算。

(Accu-Chek-Insight-Pump-insight-specific-errors)=

## Insight专属错误代码

### 扩展大剂量(方波)

同一时间只使用一个扩展大剂量，因为同时运行多个扩展大剂量可能会导致错误。

### 超时

有时在 **AAPS** 建立连接时，Insight 泵没有应答。这时 **AAPS** 会显示通知“握手时超时-重启蓝牙”。

![Insight Reset Bluetooth](../images/Insight_ResetBT.png)

如果出现这种情况，请把泵和手机上的蓝牙都关闭约 10 秒钟，然后再打开。

## 携带Insight泵跨时区注意事项

跨时区操作指南请参阅[泵体时区切换](#timezone-traveling-insight)章节。

## 获取帮助途径

Insight 驱动程序由社区**志愿**开发。在寻求帮助之前，请：

1. **阅读**本文档的相关章节，确认该功能应该如何工作。
2. 在 [Discord](https://discord.gg/4fQUWHZ4Mw) 的 *#AAPS* 频道或其他[社区频道](../GettingHelp/WhereCanIGetHelp.md)中**提问**。
3. **报告问题**：先搜索[现有问题](https://github.com/nightscout/AndroidAPS/issues)；如果您的问题不在其中，请创建一个[新问题](https://github.com/nightscout/AndroidAPS/issues)，并附上您的[日志文件](../GettingHelp/AccessingLogFiles.md)。

寻求帮助时，请提供您的手机品牌和型号、Android 版本、**AAPS** 版本，以及用简单英文写的问题描述（有什么变化，上次正常工作是什么时候）。