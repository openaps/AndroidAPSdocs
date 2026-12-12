# Omnipod Eros

本说明用于配置 Omnipod Eros 系列泵（**不是 Omnipod Dash**）。

```{admonition} Omnipod Eros is being phased out
:class: note

[Omnipod 系统](https://www.omnipod.com/current-podders/resources/omnipod-system)（最初的 Omnipod，包括个人糖尿病管理器（PDM）和 Pod）正在停产，停产日期因国家而异。例如，在加拿大，2026 年 6 月 30 日之后将不再提供。如果您依赖 Eros 泵，请提前计划，换用一款受支持的泵。
```

**本软件属于人工胰腺系统的DIY解决方案，并非商业产品，需要用户自行研习并全面掌握系统操作原理。使用后果由您自行承担。**

```{contents} Table of contents
:depth: 1
:local: true
```

## 硬件和软件要求

- **Pod 通讯设备**

> 该组件实现AAPS手机端与Eros系列储药器间的通讯桥接功能。
> 
> > - ![OrangeLink](../images/omnipod/OrangeLink.png)  [OrangeLink Website](https://getrileylink.org/product/orangelink)
> > - ![RileyLink](../images/omnipod/RileyLink.png) [433MHz RileyLink](https://getrileylink.org/product/rileylink433)
> > - ![EmaLink](../images/omnipod/EmaLink.png)  [Emalink 网站](https://github.com/sks01/EmaLink) - [联系方式](mailto:getemalink@gmail.com)
> > - ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [联系方式](mailto:Boshetyn@ukr.net)
> > - ![LoopLink](../images/omnipod/LoopLink.png)  [LoopLink官网](https://www.getlooplink.org/) - [联系方式](https://jameswedding.substack.com/) - 未经测试

- ![Android_phone](../images/omnipod/Android_phone.png)  **移动电话设备**

> 该组件负责运行AAPS并向 Pod 通讯设备发送控制指令。
> 
> > - 已安装并设置好 **AAPS** 及相关组件的受支持 [Android 手机](#Phones-list-of-tested-phones)。

- ![Omnipod_Pod](../images/omnipod/Omnipod_Pod.png)  **胰岛素输注设备**

> 该组件负责解释从 Pod 通讯设备收到的、来自运行 AAPS 的手机的命令。
> 
> > - 全新 Omnipod Pod（Eros系列 - **非DASH型号**）

本说明假设您要开始一个新的 Pod 会话。如果不是这样，请耐心等待，在下次更换 Pod 时再开始此过程。

在本页中，**RileyLink** 指上面列出的任何一种 Pod 通讯设备。

## 在您开始前

**安全第一** - 请勿在无法处理突发故障的环境中操作（必须备有备用储药器、胰岛素、电量充足的RileyLink及手机设备）。

**AAPS Omnipod驱动激活 Pod 后，您的Omnipod PDM将无法继续使用**。此前您通过Omnipod PDM向Eros Pod 发送指令。 Eros Pod 仅允许单一设备与其建立通讯连接。成功激活 Pod 的设备将成为此后唯一获准与其通讯的设备。这意味着当您通过AAPS Omnipod驱动使用RileyLink激活Eros Pod 后，**PDM将无法再控制该 Pod**。配备RileyLink的AAPS Omnipod驱动现已成为您的实际控制设备。*这并不意味着您应该扔掉 PDM。建议保留它作为备用，在 AAPS 无法正常工作的紧急情况下使用。*

**同一时间只能有一个 RileyLink 与 Pod 通讯。****AAPS** 只记住一个已配对的 RileyLink。如果您配对另一个，它会替换之前的那个。

**当RileyLink超出通讯范围时，Pod 不会停止工作。**若RileyLink超出有效距离或信号受阻无法与当前 Pod 通讯，Pod 仍将持续输注基础胰岛素。激活 Pod 时，AAPS中设定的基础率配置文件将被写入新 Pod。若与 Pod 通讯中断，设备将自动切换至此预设基础率方案运行。在RileyLink重新进入通讯范围并恢复连接前，您将无法发送新指令。

**AAPS不支持30分钟间隔的基础率配置。** 若您初次使用AAPS并设置基础率，请注意系统不支持半点起始的基础率方案，需调整为整点起始的配置模式。例如：若您设有1.1单位的基础率方案，起始时间为09:30并持续2小时至11:30结束，此配置将无法生效。您需将该1.1单位基础率的时间范围调整为9:00-11:00或10:00-12:00。虽然Omnipod硬件本身支持30分钟间隔的基础率配置，但AAPS算法目前无法兼容此类设置。

## 在AAPS中启用Omnipod驱动

您可通过**两种方式**在AAPS中启用Omnipod驱动：

### 选项一：通过设置向导启用

安装新版本的 AAPS 后，**设置向导**会自动启动。如果您已从以前的安装中导出过设置，可以在向导中导入它们。如果是新安装，请继续阅读下文。

按照 [AAPS 设置向导](../SettingUpAaps/SetupWizard.md) 进行操作，直到 **胰岛素泵** 步骤，然后选择 **Omnipod Eros**（说明文字为“Omnipod Eros的泵集成”）。

![设置向导中的胰岛素泵步骤，已选择 Omnipod Eros](../images/setup-wizard/Wizard-Pump-Omnipod.png)

设置向导不会配对您的 RileyLink。完成向导后，打开 Omnipod 泵界面，按照 [RileyLink 设置部分](#OmnipodEros-rileylink-setup) 的说明进行配对。

**或**

### 方式二：配置界面

打开左上角的 **菜单**（☰）> **配置** > **胰岛素泵**，然后选择 **Omnipod Eros** 的 **单选按钮**。

选中后，**Omnipod Eros** 卡片会显示两个按钮：**设置** 和 **打开插件**：

![在“配置 > 胰岛素泵”中选中 Omnipod Eros 插件](../images/v4/Pumps/omnipod_enabled.png)

**设置** 会打开 Omnipod 驱动程序的设置（参见 [Omnipod 设置](#OmnipodEros-omnipod-settings)）：

![Omnipod 驱动程序设置](../images/v4/Pumps/omnipod_settings.png)

**打开插件** 会打开 Omnipod 泵界面。您也可以随时在主界面通过 **管理** > **胰岛素泵** 打开它。本页称其为 **Omnipod 泵界面**。在配对 RileyLink 并激活 Pod 之前，它是这样的：

![配对前的 Omnipod 泵界面](../images/v4/Pumps/omnipod_pump_screen.png)

### Verification of Omnipod Driver Selection

要确认您已启用 Omnipod 驱动程序，请在主界面打开 **管理** > **胰岛素泵**。您应该看到上图所示的 **Omnipod Eros** 泵界面。如果您还没有配对 RileyLink，**RileyLink 状态** 显示 **未开始**，**Pod状态** 显示 **没有活动的 Pod**。

## Omnipod配置

所有 Pod 和 RileyLink 功能都是 [Omnipod 泵界面](#OmnipodEros-omnipod-pod-tab)（**管理** > **胰岛素泵**）上的按钮。有些按钮只在特定情况下显示，例如 Pod 处于活动状态时。

> ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png) 刷新 Pod 连接状态
> 
> ![pod_management](../images/omnipod/ICONS/omnipod_overview_pod_management.png) Pod 管理（激活/停用设备、播放测试提示音、查看RileyLink统计及输注历史）

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，没有 **POD MGMT** 按钮，也没有 Pod 管理菜单：**刷新** 和所有 Pod 管理操作都是 Omnipod 泵界面上的按钮。
```

(OmnipodEros-rileylink-setup)=

### RileyLink 设置

如果您已经配对了 RileyLink，请继续阅读下面的 [激活 Pod 部分](#OmnipodEros-activating-a-pod)。

*注意：RileyLink 未连接的一个明显标志是，主界面上的治疗按钮（快速启动器工具栏）会消失。 AAPS启动后约30秒内也会出现此现象，此时系统正在主动连接RileyLink。*

1. 请确保 RileyLink 已充满电并已开机。

2. 将 RileyLink 放在 [靠近手机的位置](#OmnipodEros-optimal-omnipod-and-rileylink-positioning)（约 30 厘米以内）。

3. 打开 Omnipod 泵界面（**管理** > **胰岛素泵**），然后点击 **配对 RileyLink**。

4. **配对 RileyLink** 界面会立即开始扫描蓝牙设备。在找到的设备列表中点击您的 RileyLink。

   ![正在扫描设备的“配对 RileyLink”界面](../images/omnipod/eros_pair_rileylink_scanning.png)

5. 当显示 **RileyLink已成功配对** 以及您设备的名称和地址时，点击 **确定**。

6. 回到 Omnipod 泵界面，检查 **RileyLink 状态** 是否变为 **已连接**。 **Pod状态** 应显示 **没有活动的 Pod**。如果 RileyLink 无法连接，请点击 **重置 RileyLink**，或重新启动 **AAPS**。

![RileyLink_Setup_1](../images/omnipod/RileyLink_Setup_1.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_3](../images/omnipod/RileyLink_Setup_3.png) ![RileyLink_Setup_4](../images/omnipod/RileyLink_Setup_4.png)

![RileyLink_Setup_5](../images/omnipod/RileyLink_Setup_5.png)

![RileyLink_Setup_6](../images/omnipod/RileyLink_Setup_6.png)

```{admonition} Older screenshot
:class: note
上面的六张截图（第 6 步之后）来自较早的 **AAPS** 版本。在 **AAPS** 4 中，您使用 Omnipod 泵界面上的 **配对 RileyLink** 按钮配对 RileyLink，而不是 Omnipod 设置中的 **RileyLink 配置**，并且扫描会自动开始。
```

```{note}
要切换到另一个 RileyLink（例如备用设备），请再次点击 **配对 RileyLink** 并选择新设备。它会替换之前配对的设备。您不需要先移除旧设备。
```

(OmnipodEros-activating-a-pod)=

### 激活 Pod

激活 Pod 之前，请确保您的 RileyLink 已配对，并且 **RileyLink 状态** 显示 **已连接**。在 RileyLink 准备就绪之前，**激活Pod** 按钮一直不可用。

*重要提示：出于安全防护机制，Pod 激活配对时的通讯距离存在严格限制。配对前 Pod 射频信号较弱，但成功配对后将恢复全功率信号传输。在这些操作过程中，请确保您的 Pod* [离 RileyLink 很近](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) *（约 30 厘米以内），但不要放在 RileyLink 上面或紧挨着它。*

01. 打开 Omnipod 泵界面（**管理** > **胰岛素泵**），然后点击 **激活Pod**。

    如果您从未激活过配置文件，会先出现 **需要配置文件** 步骤。选择激活时应用的配置文件。

    > ![Activate_Pod_1](../images/omnipod/Activate_Pod_1.png) ![Activate_Pod_2](../images/omnipod/Activate_Pod_2.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**激活Pod** 是 Omnipod 泵界面上的一个按钮，而不在 **POD MGMT** 菜单中。
    > ```

02. 此时将显示**填充 Pod**界面。在新 Pod 中注入足够 3 天使用的胰岛素，并注意听两声蜂鸣音。这表示已经注入了最少 80 单位的胰岛素。即使听到了两声蜂鸣，也要把注药针筒完全推空。计算3天所需胰岛素总量时，请注意 Pod 初始化将消耗12至15单位胰岛素。暂时不要取下 Pod 的针帽。

    > ![Activate_Pod_3](../images/omnipod/Activate_Pod_3.png)
    > 
    > 确保新 Pod 和 RileyLink 彼此靠近（约 30 厘米以内），然后点击 **下一步**。

03. **选择胰岛素**（仅当您配置了多种胰岛素时显示）：选择您注入 Pod 的胰岛素，然后点击 **下一步**。激活后会应用一次使用此胰岛素的配置文件切换。

04. 在**初始化 Pod**界面，Pod 将开始自检（您会听到"咔嗒"一声，随后是一连串滴答声，表明 Pod 正在进行自检程序）。若RileyLink超出待激活 Pod 的有效范围，您将收到**Pod 无响应**的错误提示。如果出现这种情况，请将 RileyLink [移近](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) Pod（约 30 厘米以内），但不要放在 Pod 上面或紧挨着它，然后点击 **重试**。

    > ![Activate_Pod_4](../images/omnipod/Activate_Pod_4.png) ![Activate_Pod_5](../images/omnipod/Activate_Pod_5.png)

05. 充盈成功后，会显示绿色勾号，**下一步** 按钮变为可用。按**下一步**。

    > ![Activate_Pod_6](../images/omnipod/Activate_Pod_6.png)

06. **安装位置**（仅当在 [部位轮换](#Aapsscreens-site-rotation) 中启用了 **管理泵部位轮换** 时显示）：选择 Pod 在您身体上的放置位置，然后点击 **下一步**。

07. 显示 **贴上 Pod** 界面。准备好新 Pod 的输注部位。取下 Pod 的塑料针帽和粘胶上的白色背纸，然后将 Pod 贴在您选择的身体部位上。如果输注导管伸出来了，请点击 **取消** 并丢弃该 Pod。完成后，按**下一步**。

    > ![Activate_Pod_7](../images/omnipod/Activate_Pod_7.png)

08. 会出现一个确认对话框：“当您按下确定时，将插入输注套管”。**只有在您准备好插入输注导管时才点击确定**。

    > ![Activate_Pod_8](../images/omnipod/Activate_Pod_8.png)

09. 在 **植入输注导管** 界面，Omnipod 可能需要一些时间才会响应并插入输注导管（最多 1-2 分钟），请耐心等待。

    > 若RileyLink超出待激活 Pod 的有效范围，您将收到**Pod 无响应**的错误提示。如果出现这种情况，请将 RileyLink 移近 Pod（约 30 厘米以内），但不要放在 Pod 上面或紧挨着它，然后点击 **重试**。
    > 
    > 若RileyLink超出蓝牙范围或未与手机保持有效连接，您将收到**RileyLink无响应**的错误提示。如果出现这种情况，请将 RileyLink 移近手机，然后点击 **重试**。
    > 
    > *注意：在插入导管前，建议捏起导管插入点附近的皮肤。这能确保针头顺利插入，并降低导管堵塞的发生概率。*
    > 
    > ![Activate_Pod_9](../images/omnipod/Activate_Pod_9.png)
    > 
    > ![Activate_Pod_10](../images/omnipod/Activate_Pod_10.png) ![Activate_Pod_11](../images/omnipod/Activate_Pod_11.png)

10. 导管成功插入后会出现绿色勾选标记，**下一步**按钮将变为可点击状态。按**下一步**。

    > ![Activate_Pod_12](../images/omnipod/Activate_Pod_12.png)

11. 显示 **Pod 已激活** 界面。检查输注导管是否已正确插入；如果您认为没有，请更换 Pod。按**完成**。恭喜！您已成功开启新的 Pod 使用会话。

    > ![Activate_Pod_13](../images/omnipod/Activate_Pod_13.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     第 2 至 11 步的截图来自较早的 **AAPS** 版本，在 **AAPS** 4 中可能看起来不同。**选择胰岛素** 和 **安装位置** 步骤没有截图。
    > ```

12. 您会回到 Omnipod 泵界面。**激活Pod** 按钮被 **停用Pod** 取代，因为必须先停用当前活动的 Pod，才能激活另一个 Pod。

    泵界面现在显示活动 Pod 的信息，包括当前基础率、储药器余量、已输注的胰岛素、Pod 错误和警报。更多详情请参见 [Omnipod 泵界面](#OmnipodEros-omnipod-pod-tab) 部分。

    ![Activate_Pod_14](../images/omnipod/Activate_Pod_14.png) ![Activate_Pod_15](../images/omnipod/Activate_Pod_15.png)

    ```{admonition} Older screenshot
    :class: note
    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中没有 Pod 管理菜单：您会直接回到 Omnipod 泵界面，在那里 **停用Pod** 取代了 **激活Pod**。
    ```

```{note}
如果激活在充盈后被中断（例如应用被关闭），请再次点击 **激活Pod**。向导会从插入输注导管的步骤继续。
```

### 停用 Pod

正常情况下，Pod 使用寿命为3天（72小时），触发过期警告后仍可延长使用8小时，总使用时长达80小时。

要停用 Pod（无论是因到期还是故障）：

1. 打开 Omnipod 泵界面（**管理** > **胰岛素泵**），然后点击 **停用Pod**。

   > ![Deactivate_Pod_1](../images/omnipod/Deactivate_Pod_1.png) ![Deactivate_Pod_2](../images/omnipod/Deactivate_Pod_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**停用Pod** 是 Omnipod 泵界面上的一个按钮，而不在 **POD MGMT** 菜单中。
   > ```

2. 在 **停用Pod** 界面上，首先确保 RileyLink 离 Pod 很近，但不要放在 Pod 上面或紧挨着它。然后点击 **下一步**。会出现一个对话框，询问*已停用的 Pod 无法再次使用。是否立即停用此 Pod？*按**确定**开始停用 Pod，或按**取消**保留它。停用会暂停所有胰岛素输注，并且无法撤销。

   > ![Deactivate_Pod_3](../images/omnipod/Deactivate_Pod_3.png)

3. 出现 **正在停用 Pod**界面，Pod 会发出一声确认蜂鸣，表示停用成功。

   > ![Deactivate_Pod_4](../images/omnipod/Deactivate_Pod_4.png)
   > 
   > **如果停用失败**，并且您没有听到确认蜂鸣，您可能会收到 **RileyLink 没有响应** 或 **Pod无响应** 消息。点击 **重试** 再次尝试停用。如果停用一直失败，请点击 **丢弃Pod** 并确认。然后 **AAPS** 会忘记这个 Pod。胰岛素输注 **没有** 暂停，所以请将 Pod 从身上取下。如果您的 Pod 发出持续尖叫警报，您可能需要手动让它静音（使用大头针或回形针），因为 **丢弃Pod** 不会让它静音。
   > 
   > > ![Deactivate_Pod_5](../images/omnipod/Deactivate_Pod_5.png)  ![Deactivate_Pod_6](../images/omnipod/Deactivate_Pod_6.png)

4. 停用成功后会出现绿色勾号。点击 **下一步** 显示 **Pod 已停用** 界面。当前使用周期已终止，您现在可以移除 Pod。

   > ![Deactivate_Pod_7](../images/omnipod/Deactivate_Pod_7.png)

5. 点击 **完成** 返回 Omnipod 泵界面。

   > ![Deactivate_Pod_8](../images/omnipod/Deactivate_Pod_8.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    第 2 至 5 步的截图来自较早的 **AAPS** 版本，在 **AAPS** 4 中可能看起来不同。
   > ```

6. 在 Omnipod 泵界面上，检查 **RileyLink 状态** 是否显示 **已连接**，以及 **Pod状态** 是否显示 **没有活动的 Pod**。

   > ![Deactivate_Pod_9](../images/omnipod/Deactivate_Pod_9.png)  ![Deactivate_Pod_10](../images/omnipod/Deactivate_Pod_10.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**完成** 会直接带您回到 Omnipod 泵界面；没有 Pod 管理菜单，也没有 **Omnipod (POD)** 标签页。
   > ```

### 暂停和恢复胰岛素输注

下面的过程说明如何暂停和恢复胰岛素输注。

*注意：如果您看不到 **暂停** 按钮*，这是因为它默认是隐藏的。在 [Omnipod 设置](#OmnipodEros-omnipod-settings) 的 **其他** 下启用 **在泵屏幕上显示‘暂停输注’按钮**。

#### 暂停胰岛素输注

使用此命令将活动中的pod置于暂停状态。在此暂停状态下，pod将停止输送任何胰岛素。此命令模拟原装Omnipod PDM对活动pod发出的暂停功能。

1. 打开 Omnipod 泵界面（**管理** > **胰岛素泵**），然后点击 **暂停**。暂停命令会通过 RileyLink 发送到活动 Pod。

2. 当 Pod 停止了所有胰岛素输注后，**Pod状态** 显示 **已暂停**，**暂停** 按钮会被 **恢复输注** 取代。

   > ![Suspend_Insulin_Delivery_1](../images/omnipod/Suspend_Insulin_Delivery_1.png) ![Suspend_Insulin_Delivery_2](../images/omnipod/Suspend_Insulin_Delivery_2.png)
   > 
   > ![Suspend_Insulin_Delivery_3](../images/omnipod/Suspend_Insulin_Delivery_3.png)
   > 
   > ![Suspend_Insulin_Delivery_4](../images/omnipod/Suspend_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，这些步骤在 Omnipod 泵界面上进行，而不是在 **Omnipod (POD)** 标签页上，结果显示在 **Pod状态** 中。
   > ```

如果命令失败，会出现 **警告** 对话框，显示“暂停输注失败”及原因。检查 RileyLink 连接，然后再试一次。

#### Resuming Insulin Delivery

此指令用于命令当前暂停中的 Pod 恢复胰岛素输注。命令成功处理后，胰岛素将根据当前时间从活动基础配置文件中恢复使用当前基础率进行正常输注。 Pod将重新接受大剂量、临时基础率和超微大剂量的指令。

1. 打开 Omnipod 泵界面，检查 **Pod状态** 是否显示 **已暂停**。点击 **恢复输注**。

2. 命令成功后，**Pod状态** 再次显示 **正在运行**，**恢复输注** 按钮消失（如果您启用了 **暂停** 按钮，它会再次显示）。

   > ![Resume_Insulin_Delivery_1](../images/omnipod/Resume_Insulin_Delivery_1.png) ![Resume_Insulin_Delivery_2](../images/omnipod/Resume_Insulin_Delivery_2.png)
   > 
   > ![Resume_Insulin_Delivery_3](../images/omnipod/Resume_Insulin_Delivery_3.png)
   > 
   > ![Resume_Insulin_Delivery_4](../images/omnipod/Resume_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，这些步骤在 Omnipod 泵界面上进行，而不是在 **Omnipod (POD)** 标签页上，结果显示在 **Pod状态** 中。
   > ```

如果命令失败，会出现 **警告** 对话框，显示“恢复输注失败”及原因。检查 RileyLink 连接，然后再试一次。

### 静默 Pod 警报

*注意：只有当 Pod 有活动警报（例如 Pod 到期或储药器药量低警报），并且 **Pod 警报自动静音** 已禁用时，**静默警报** 按钮才会显示在 Omnipod 泵界面上。*

下面的过程说明，当 Pod 到达到期前的警告时间并开始蜂鸣时，如何让 Pod 的蜂鸣音静音。此警告时间通过 Omnipod **警报** 设置中的 **泵到期前几小时发出警报 (80小时)** 来设置。 Pod最长使用寿命为80小时(3天8小时)，但Insulet建议不要超过72小时(3天)的限制。

*注意：如果您在 Omnipod **警报** 设置中启用了 **Pod 警报自动静音**，**AAPS** 会在下一次与 Pod 通讯时自动让警报静音，您无需手动操作。*

1. 到达警告时间时，Pod 会发出蜂鸣，告诉您它即将到期，需要更换。在 Omnipod 泵界面上，**Pod有效期限** 显示 Pod 到期的确切时间（激活后 72 小时）；到期前 4 小时它会变成 **黄色**。 **Pod 硬性终止** 显示 Pod 停止输注胰岛素的时间。**当前 Pod 警报** 显示 **Pod 将很快过期**，并出现 **静默警报** 按钮。 **AAPS** 还会显示一条关于 Pod 即将到期的通知。

   > ![Acknowledge_Alerts_1](../images/omnipod/Acknowledge_Alerts_1.png) ![Acknowledge_Alerts_2](../images/omnipod/Acknowledge_Alerts_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**ACK ALERTS** 按钮名为 **静默警报**，位于 Omnipod 泵界面上。
   > ```

2. 按**静默警报**。 RileyLink 将命令发送到 Pod，停止到期警告蜂鸣音。

   > ![Acknowledge_Alerts_3](../images/omnipod/Acknowledge_Alerts_3.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，此按钮名为 **静默警报**。
   > ```

3. 警报静音后，Pod 会蜂鸣两声。**当前 Pod 警报** 不再显示该警告，**静默警报** 按钮消失，Pod 停止到期警告蜂鸣音。

   > ![Acknowledge_Alerts_4](../images/omnipod/Acknowledge_Alerts_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，结果显示在 Omnipod 泵界面上：警告从 **当前 Pod 警报** 中消失。
   > ```

如果命令失败（例如 RileyLink 超出了 Pod 的通讯范围），会出现 **警告** 对话框，显示“静默警报失败”及原因。将 RileyLink 移近 Pod，然后再试一次。

![Acknowledge_Alerts_5](../images/omnipod/Acknowledge_Alerts_5.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**警告** 对话框会显示“静默警报失败”及原因。
```

(OmnipodEros-view-pod-history)=

### View Pod History

本部分将向您展示如何查看活动pod的历史记录，并按不同操作类别进行筛选。 Pod历史记录工具可让您查看当前活动pod在其3天(72-80小时)生命周期内执行的操作及结果。

此功能可用于验证已执行但您不确定是否完成的大剂量、临时基础率和基础率变更。其余类别通常有助于故障排查，并确定导致故障的事件发生顺序。

*注意：* **不确定**指令会显示在pod历史记录中，但由于其特性，您无法确保其准确性。

1. 打开 Omnipod 泵界面（**管理** > **胰岛素泵**），然后点击 **Pod 历史**。

   > ![Pod_History_1](../images/omnipod/Pod_History_1.png) ![Pod_History_2](../images/omnipod/Pod_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**Pod 历史** 是 Omnipod 泵界面上的一个按钮，而不在 **POD MGMT** 菜单中。
   > ```

2. **Pod 历史** 界面列出所有 Pod 操作及其结果，最新的在前，按天分组。默认选中 **全部**。点击顶部的一个筛选按钮，只显示一个类别。使用左上角的返回箭头回到 Omnipod 泵界面。

   > ![带有筛选按钮的 Pod 历史界面](../images/omnipod/Pod_History_3.png)

   > ![Pod_History_4](../images/omnipod/Pod_History_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    第二张截图来自较早的 **AAPS** 版本，在 **AAPS** 4 中可能看起来不同。
   > ```

### 查看RileyLink设置与历史记录

**RileyLink 统计** 界面显示您的 RileyLink 和活动 Pod 的设置，以及两者的通讯历史。它有两个标签页：**设置** 和 **历史**。

**RileyLink 统计** 按钮默认是隐藏的。要在 Omnipod 泵界面上显示它，请在 [Omnipod 设置](#OmnipodEros-omnipod-settings) 的 **其他** 下启用 **在 Pod 管理菜单中显示 RileyLink 统计按钮**。

#### 手动重建Pod通讯设备蓝牙连接

如果您的 Pod 通讯设备有一段时间超出了手机的蓝牙范围，Omnipod 泵界面上的 **RileyLink 状态** 可能会显示 **无法访问 RileyLink**。设备回到范围内后，**AAPS** 通常会自动重新连接。如果没有：

1. 确保 RileyLink 已开机、已充电并靠近您的手机。

2. 在 Omnipod 泵界面上，点击 **重置 RileyLink**。会出现一条消息确认 **RileyLink配置重置**。请参见下面的 [重置 RileyLink 说明](#OmnipodEros-reset-rileylink-config-notes)。

3. 若**蓝牙连接**未能恢复，请尝试手动**关闭**手机蓝牙功能，然后重新**开启**。

4. 如果仍然无法重新连接，请点击 **配对 RileyLink**，然后再次选择您的 RileyLink。

5. 重新连接成功后，**RileyLink 状态** 显示 **已连接**。您也可以在 **RileyLink 统计** 界面的 **设置** 标签页上查看 **连接状态**。恭喜！您已成功将配置的pod通讯设备重新连接至AAPS系统！

![RileyLink_Bluetooth_Reset_1](../images/omnipod/RileyLink_Bluetooth_Reset_1.png) ![RileyLink_Bluetooth_Reset_2](../images/omnipod/RileyLink_Bluetooth_Reset_2.png)

![RileyLink_Bluetooth_Reset_3](../images/omnipod/RileyLink_Bluetooth_Reset_3.png)

![RileyLink_Bluetooth_Reset_4](../images/omnipod/RileyLink_Bluetooth_Reset_4.png)

![RileyLink_Bluetooth_Reset_5](../images/omnipod/RileyLink_Bluetooth_Reset_5.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，您通过 Omnipod 泵界面上的 **重置 RileyLink** 或 **配对 RileyLink** 重新连接，而不是使用 RileyLink 设置界面上的刷新按钮。
```

#### Pod通讯设备与活动Pod设置

此界面显示当前已配对的 Pod 通讯设备和当前活动的 Omnipod Eros Pod 的信息和状态。信息会自动刷新。

1. 打开 Omnipod 泵界面（**管理** > **胰岛素泵**），然后点击 **RileyLink 统计**。**设置** 标签页显示您当前已配对的 **RileyLink** 和活动 Pod（**设备**）。

   > ![RileyLink_Statistics_Settings_1](../images/omnipod/RileyLink_Statistics_Settings_1.png) ![RileyLink_Statistics_Settings_2](../images/omnipod/RileyLink_Statistics_Settings_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**RileyLink 统计** 是 Omnipod 泵界面上的一个按钮，而不在 **POD MGMT** 菜单中。
   > ```

   > ![RileyLink_Statistics_Settings_3](../images/omnipod/RileyLink_Statistics_Settings_3.png)

##### RileyLink 字段

> - **地址：**已配对的 Pod 通讯设备的 MAC 地址。
> - **名称：**已配对的 Pod 通讯设备的蓝牙名称。
> - **电池电量：**已连接的 Pod 通讯设备的当前电池电量。仅当启用了 **通过OrangeLink/EmaLink/DiaLink报告电池电量** 时才显示。
> - **连接状态**：pod通讯设备与运行AAPS的手机之间的当前蓝牙连接状态。
> - **连接错误：**如果 Pod 通讯设备的蓝牙连接出错，详细信息会显示在这里。
> - **固件版本：** 当前连接的pod通讯设备上安装的固件版本。

##### 设备字段 - 有活动 Pod 时

> - **设备类型：**与 Pod 通讯设备通讯的设备类型（Omnipod (Eros)）。
> - **配置的设备型号：**配置为与 Pod 通讯设备通讯的设备型号。
> - **连接的设备型号：**当前正在与 Pod 通讯设备通讯的设备型号。
> - **泵序列号：**当前已激活 Pod 的序列号。
> - **泵频率：**与 Pod 通讯所用的无线电频率。
> - **上次使用频率：**Pod 与 Pod 通讯设备通讯时最后已知使用的无线电频率。
> - **最后设备联系时间：** pod与pod通讯设备最后一次建立联系的具体日期和时间。

(omnipod-eros-rileylink-and-active-pod-history)=
#### RileyLink与活动Pod历史记录

此标签页按最新在前的顺序，列出 RileyLink 或当前已连接 Pod 的每个状态或操作。历史记录仅适用于当前活动的 Pod。更换 Pod 后，此历史记录会被清除，只记录和显示新激活 Pod 的事件。

1. 打开 Omnipod 泵界面（**管理** > **胰岛素泵**），点击 **RileyLink 统计**，然后点击 **历史** 标签页。

   > ![RileyLink_Statistics_History_1](../images/omnipod/RileyLink_Statistics_History_1.png) ![RileyLink_Statistics_History_2](../images/omnipod/RileyLink_Statistics_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**RileyLink 统计** 是 Omnipod 泵界面上的一个按钮，而不在 **POD MGMT** 菜单中。
   > ```

   > ![RileyLink_Statistics_History_3](../images/omnipod/RileyLink_Statistics_History_3.png)

##### Fields

每个条目显示：

> - **设备：**该操作或状态所属的设备。
> - **时间：**事件发生的时间。
> - **状态或操作：**设备的状态或它执行的操作。

(OmnipodEros-omnipod-pod-tab)=

## Omnipod 泵界面

下面说明 **Omnipod 泵界面**（**管理** > **胰岛素泵**，或 **配置** > **胰岛素泵** > **打开插件**）上的状态字段和按钮。

右上角的齿轮图标会打开 [Omnipod 设置](#OmnipodEros-omnipod-settings)。

*注意：如果任何状态字段显示（不确定），请点击 **刷新** 刷新 Pod 状态并清除它。*

![Omnipod 泵界面](../images/v4/Pumps/omnipod_pump_screen.png)

![Omnipod_Tab](../images/omnipod/Omnipod_Tab.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本，当时此界面是 **Omnipod (POD)** 标签页。在 **AAPS** 4 中，它是 Omnipod 泵界面，部分字段名称和按钮有所不同。
```

### Fields

- **RileyLink 状态：**显示 RileyLink 当前的连接状态。错误以红色显示。

- *未开始* - 尚未配对 RileyLink，或连接尚未开始。
- *无法访问 RileyLink* - Pod 通讯设备不在手机的蓝牙范围内、已关机，或出现故障，无法进行蓝牙通讯。
- *RileyLink 就绪* - Pod 通讯设备已开机，正在初始化蓝牙连接。
- *已连接* - pod通讯设备已开机、连接并可通过蓝牙进行主动通讯。

- **唯一 ID：**显示活动 Pod 的地址。

- **批号：**显示活动 Pod 的批号（LOT）。

- **序号：**显示 Pod 的序列号（TID）。

- **固件版本：**显示当前活动pod的固件版本。

- **Pod时间：**显示当前活动pod的时间。当它与手机时间相差超过 5 分钟时，会突出显示。

- **Pod有效期限：**显示活动 Pod 到期的日期和时间。在此时间之前的最后 4 小时内，文字变为黄色。它不会变为红色，因为过了这个时间 Pod 仍会继续输注胰岛素。

- **Pod 硬性终止：**显示 Pod 宽限期的结束时间（**Pod有效期限** 之后 8 小时，Pod 最长使用时间为 80 小时）。宽限期开始时（即到达 **Pod有效期限**时）文字变为黄色，在硬性终止前的最后 4 小时内变为红色。在宽限期内，它还会显示剩余时间，例如*（剩余 17 分钟）*。到达硬性终止时间时，Pod 会停止输注胰岛素，必须更换。

- **Pod状态：**显示活动 Pod 的状态（例如 **没有活动的 Pod**、**正在运行** 或 **已暂停**）。

- **上次连接：**显示最后一次成功与活动 Pod 通讯的时间。超过 [泵无法连接阈值](#OmnipodEros-troubleshooting) 时，文字会变成红色。

- *刚刚* - 指20秒内的时间。
- *不到一分钟前* - 超过20秒但不足60秒。
- *1分钟前* - 超过60秒但不足120秒（2分钟）
- *XX分钟前* - 超过2分钟，具体时间由XX值确定

- **上次大剂量：**显示最后一次发送到活动 Pod 的大剂量剂量，括号中显示它是多久以前发出的。

- **基础率：**显示基础率配置文件中为当前时间设定的基础率。

- **临时基础率：**仅在临时基础率运行时显示。按以下格式显示：

- 单位/小时 @ 临时基础率设定时间（已运行分钟数/临时基础率总运行分钟数）
- *示例：* 0.00U/h @18:25 (90/120分钟)

- **储药器：**当储药器中剩余超过 50 单位时，显示 **剩余超过 50 U**。低于此值时，显示大约的单位数。低于 [警报设置](#OmnipodEros-omnipod-settings) 中设定的低药量阈值时，文字会变成红色。

- **输注总量：**显示从储药器输注的胰岛素总单位数。*请注意这是近似值，因为pod的灌注和填充并非精确过程。*

- **当前 Pod 警报：**用于显示活动 Pod 上当前正在运行的警报。通常用于当pod超过72小时有效期且设备原生蜂鸣警报正在运行时。

- **错误：**显示最近遇到的错误（以红色显示）。 Review the [Pod history](#OmnipodEros-view-pod-history), [RileyLink history](#omnipod-eros-rileylink-and-active-pod-history) and log files for past errors and more detailed information.

### Buttons

泵界面底部的按钮会根据情况而变化。当前不能使用的按钮显示为灰色，例如在 RileyLink 未连接时。

**Pod 状态按钮**（Pod 处于活动状态时显示）：

- **刷新：**向活动 Pod 发送刷新命令，更新其状态。用它来刷新 Pod 状态，并清除包含（不确定）文字的状态字段。 See the [Troubleshooting section](#OmnipodEros-troubleshooting) below for additional information.

  ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，这是 Omnipod 泵界面上一个名为 **刷新** 的文字按钮。
  ```

- **静默警报：**让 Pod 到期和储药器药量低的蜂鸣音和通知静音。仅当 Pod 有活动警报，并且 **Pod 警报自动静音** 已禁用时显示。警报静音后，此按钮会消失。

  ![ack_alerts](../images/omnipod/ICONS/omnipod_overview_ack_alerts.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，此按钮名为 **静默警报**。
  ```

- **设置时间：**用手机上的当前时间更新 Pod 上的时间。仅当 Pod 上的时间与手机时间相差超过 5 分钟时显示。

  ![set_time](../images/omnipod/ICONS/omnipod_overview_set_time.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，这是 Omnipod 泵界面上一个名为 **设置时间** 的文字按钮。
  ```

- **暂停：**暂停活动 Pod 的胰岛素输注。仅当在设置中启用后才显示（**在泵屏幕上显示‘暂停输注’按钮**）。

  ![暂停](../images/omnipod/ICONS/omnipod_overview_suspend.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，这是 Omnipod 泵界面上一个名为 **暂停** 的文字按钮。
  ```

- **恢复输注：**恢复当前已暂停的活动 Pod 的胰岛素输注。仅在 Pod 暂停时显示。

  ![恢复](../images/omnipod/ICONS/omnipod_overview_resume.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，这是 Omnipod 泵界面上一个名为 **恢复输注** 的文字按钮。
  ```

**Pod 和 RileyLink 管理按钮：**

![Omnipod_Tab_Pod_Management](../images/omnipod/Omnipod_Tab_Pod_Management.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中没有 Pod 管理菜单：这些操作是直接位于 Omnipod 泵界面上的按钮。
```

- **激活Pod：**充盈并激活新的 Pod。在没有活动 Pod 时显示。仅当 RileyLink 已连接时才可用。

  ![activate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_activate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**激活Pod** 是 Omnipod 泵界面上的一个按钮，而不在 Pod 管理菜单中。
  ```

- **停用Pod：**停用当前活动的 Pod。一旦 Pod 已配对就会显示，激活中途停止时也会显示（例如 Pod 在激活过程中出现故障）。仅当 RileyLink 已连接时才可用。 **AAPS** 在停用 Pod 之前会要求您确认。

- 使用此命令可停用发出警报声的pod（错误代码49）。
- 如果停用失败，停用向导会提供 **丢弃Pod** 选项。

  ![deactivate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_deactivate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**停用Pod** 是 Omnipod 泵界面上的一个按钮，而不在 Pod 管理菜单中。
  ```

- **播放Beep测试音：**按下后，Pod 会播放一声测试蜂鸣音。 Pod 已配对时显示。

  ![play_test_beep](../images/omnipod/ICONS/omnipod_overview_pod_management_play_test_beep.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**播放Beep测试音** 是 Omnipod 泵界面上的一个按钮，而不在 Pod 管理菜单中。
  ```

- **Pod 历史：**显示活动 Pod 的活动历史。请参见 [查看 Pod 历史](#OmnipodEros-view-pod-history)。

  ![pod_history](../images/omnipod/ICONS/omnipod_overview_pod_management_pod_history.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**Pod 历史** 是 Omnipod 泵界面上的一个按钮，而不在 Pod 管理菜单中。
  ```

- **配对 RileyLink：**扫描您的 Pod 通讯设备并与之配对。请参见 [RileyLink 设置](#OmnipodEros-rileylink-setup)。

- **RileyLink 统计：**打开有两个标签页的 RileyLink 统计界面。仅当在设置中启用后才显示（**在 Pod 管理菜单中显示 RileyLink 统计按钮**）。

- **设置** - 显示RileyLink和活动pod的设置信息
- **历史记录** - 显示RileyLink与Pod的通讯历史

  ![rileylink_stats](../images/omnipod/ICONS/omnipod_overview_pod_management_rileylink_stats.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**RileyLink 统计** 是 Omnipod 泵界面上的一个按钮，而不在 Pod 管理菜单中。
  ```

- **重置 RileyLink：**重置当前已连接的 Pod 通讯设备的配置。开始通讯时，会向 RileyLink 发送并设置特定数据：

- 设置内存寄存器
- 设置通讯协议
- 设置调谐的无线电频率
  > 
  > 请参见下面的 [补充说明](#OmnipodEros-reset-rileylink-config-notes)。

  ![reset_rileylink_config](../images/omnipod/ICONS/omnipod_overview_pod_management_reset_rileylink_config.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，此按钮名为 **重置 RileyLink**，位于 Omnipod 泵界面上。
  ```

- **丢弃Pod：**确认后，丢弃无响应 Pod 的状态。仅当 Pod 已启动但未完全配对时显示，因为此时已无法正常停用：

- 一个**pod未完全配对**，因此会忽略停用命令。
- **Pod 卡在** 配对过程的两个步骤之间。
- 一个**pod完全无法配对。**
  > 
  > 丢弃 Pod 后，**AAPS** 就无法再与它通讯。将 Pod 从身上取下。

  ![discard_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_discard_pod.png)

  ```{admonition} Older screenshot
  :class: note
  上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**丢弃Pod** 是 Omnipod 泵界面上的一个按钮，而不在 Pod 管理菜单中。
  ```

(OmnipodEros-reset-rileylink-config-notes)=

#### *重置 RileyLink 说明*

- 此功能主要用于当前活动的pod通讯设备无响应且通讯处于卡死状态时。
- 如果 Pod 通讯设备关机后又重新开机，请点击 **重置 RileyLink**，以便在 Pod 通讯设备中重新设置这些通讯参数。
- 如未执行此操作，则在pod通讯设备完成电源循环后必须重新启动AAPS。
- 在不同的 Pod 通讯设备之间切换时，**无需**点击此按钮。

(OmnipodEros-omnipod-settings)=

## Omnipod设置

要打开 Omnipod 驱动程序设置，可以：

- 点击 Omnipod 泵界面（**管理** > **胰岛素泵**）右上角的齿轮图标，或
- 打开左上角的 **菜单**（☰）> **配置** > **胰岛素泵**，然后点击 **Omnipod Eros** 卡片上的 **设置**。

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，您通过 **Omnipod Eros** 卡片上的 **设置** 或 Omnipod 泵界面上的齿轮图标打开设置，而不是使用 **配置** 中的设置齿轮或三点菜单。
```

设置按下面列出的方式分组。点击一个分组即可展开。大多数条目是可以启用或禁用的开关：

![Omnipod 驱动程序设置](../images/v4/Pumps/omnipod_settings.png)

*注意：星号(*)表示该设置的默认状态为启用。*

### RileyLink

Pod 通讯设备的设置。设备本身通过泵界面上的 **配对 RileyLink** 按钮配对（参见 [RileyLink 设置](#OmnipodEros-rileylink-setup)）。

- **使用扫描：**连接 OrangeLink 之前先进行扫描。这可以改善连接。如有需要，也可以用于其他 RileyLink 克隆设备。

- **通过OrangeLink/EmaLink/DiaLink报告电池电量：**报告 OrangeLink/EmaLink/DiaLink 的实际电池电量。**强烈建议**所有OrangeLink/EmaLink/DiaLink用户启用此设置。

- 不适用于原始RileyLink。
- 可能不适用于RileyLink替代设备。
- 启用 - 报告支持的pod通讯设备的当前电池电量。
- 禁用 - 报告值为"不适用"。

- **在操作中启用电池更改记录：**仅当上面的电池报告设置已启用时可用。有些 Pod 通讯设备使用可以更换的普通电池。启用此设置后，您可以记录一条 **泵电池更换** [护理记录条目](#aaps-screens-careportal)，以记下更换并重置电池使用时间。

### 确认蜂鸣音

提供 Pod 对大剂量注射、基础率、超微大剂量(SMB)和临时基础率(TBR)输送及变更的确认提示音。

- ***启用大剂量提示音：** 设置是否在大剂量给药时播放确认提示音。
- **基础率蜂鸣音已启用：**启用或禁用以下情况的确认蜂鸣音：设置新基础率、取消活动基础率或更改当前基础率。
- ***超微大剂量提示音启用：** 设置是否在超微大剂量给药时播放确认提示音。
- **启用临时基础率提示音：** 控制设置或取消临时基础率(TBR)时是否发出确认提示音。

### Alerts

当 Pod 到期、关机或根据设定的阈值单位检测到储药器药量不足时，提供AAPS警报和Nightscout通知。

*请注意：自警报触发后与 Pod 首次通讯时，AAPS将始终针对任何警报发出通知。关闭通知不会让警报静音，除非已启用 **Pod 警报自动静音**。要手动让警报静音，请打开 Omnipod 泵界面并点击 **静默警报**。*

- **\*已启用过期提醒：**启用后，到达下面设置的时间时，Pod 会发出蜂鸣。
- **泵到期前几小时发出警报 (80小时)：**在 Pod 关闭（激活后 80 小时）之前多少小时触发到期提醒（1 至 8 小时，默认 8）。
- ***启用低药量警报：** 设置当pod剩余药量达到"单位数"字段中定义的低药量限制时是否触发警报。
- **警报的单位数值：**触发 Pod 储药器药量低警报的单位数（5 至 50，默认 20）。
- **Pod 警报自动静音：**启用后，仍会发出通知，但在警报开始后与 Pod 的下一次通讯时，警报会自动静音。

### Notifications

当不确定临时基础率(TBR)、超微大剂量(SMB)或大剂量给药是否成功时，提供AAPS通知和手机声音警报。

*注：这些仅为手机通知，不会触发储药器声音提示。*

- **\*临时基础率TBR不确定时启用声音通知：**启用或禁用此设置。启用后，当 AAPS 不确定 TBR 是否设置成功时，会触发声音警报和可视通知。
- ***不确定超微大剂量通知的声音已启用:** 启用或禁用此设置，当AAPS不确定是否成功输注超微大剂量时，触发声音警报和视觉通知。
- ***不确定大剂量通知的声音已启用:** 启用或禁用此设置，当AAPS不确定是否成功输注大剂量时，触发声音警报和视觉通知。

### 其他

提供高级设置以协助调试。

- **在泵屏幕上显示‘暂停输注’按钮：**在 Omnipod 泵界面上隐藏或显示 **暂停** 按钮。
- **在Pod管理菜单中显示Pulse日志按钮：**此设置仍然列出，但当前版本的泵界面上没有 **Pulse 日志** 按钮。

- **在Pod管理菜单中显示RileyLink统计按键：**在 Omnipod 泵界面上隐藏或显示 **RileyLink 统计** 按钮。
- **\*夏令时或时区检测已启用：**如果在实行夏令时（DST）的地区使用手机，允许自动检测时区变化。

### 切换或移除正在使用的Pod通讯设备(RileyLink)

原始 RileyLink 有许多替代型号（例如 OrangeLink 或 EmaLink），或者您需要同一种 Pod 通讯设备的多个或备用设备，因此您可能需要切换到另一台设备。

要切换，请打开 Omnipod 泵界面（**管理** > **胰岛素泵**），点击 **配对 RileyLink** 并选择新设备，如 [RileyLink 设置](#OmnipodEros-rileylink-setup) 中所述。新设备会替换之前配对的设备。

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_Add_1](../images/omnipod/RileyLink_Setup_Add_1.png)

![RileyLink_Setup_Add_2](../images/omnipod/RileyLink_Setup_Add_2.png)

![RileyLink_Setup_Add_3](../images/omnipod/RileyLink_Setup_Add_3.png) ![RileyLink_Setup_Add_4](../images/omnipod/RileyLink_Setup_Add_4.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，您通过 Omnipod 泵界面上的 **配对 RileyLink** 添加设备，而不是 Omnipod 设置中的 **RileyLink 配置**，并且扫描会自动开始。
```

没有单独用于移除已配对设备的按钮。如果您不再使用某个 RileyLink，只需在需要时配对新的设备即可。

![RileyLink_Setup_Remove_1](../images/omnipod/RileyLink_Setup_Remove_1.png)

![RileyLink_Setup_Remove_2](../images/omnipod/RileyLink_Setup_Remove_2.png)

![RileyLink_Setup_Remove_3](../images/omnipod/RileyLink_Setup_Remove_3.png)

![RileyLink_Setup_Remove_4](../images/omnipod/RileyLink_Setup_Remove_4.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中没有 **删除** 按钮：配对新的 RileyLink 会替换之前的那个。
```

## 状态行和护理记录

Omnipod Pod 与带导管的泵有一些不同之处，特别是在贴上新 Pod 之后。

主界面 [状态行](#screens-sensor-level-battery) 中的 **胰岛素** 和 **输注导管** 使用时间会在 **每次更换 Pod 后** **重置** 为 0 天 0 小时。这是由于Omnipod胰岛素泵的构造和工作原理决定的。**泵电池**和**胰岛素储药器**均内置于每个 Pod 内部。由于 Pod 在敷贴时会直接将输注套管插入皮肤，Omnipod泵不使用传统导管。*因此更换 Pod 后，这些数值的使用时长会自动归零。* **泵电池使用时长**不显示报告，因为 Pod 内置电池的寿命始终超过 Pod 使用期限（最长80小时）。

![贴片泵的展开状态面板：更换 Pod 后，输注导管和胰岛素使用时间为 0h，没有泵电池行](../images/omnipod/Actions_Tab.png)

### 余量水平

**胰岛素储药量**

Omnipod Eros Pod中的胰岛素量报告不精确。这是因为无法确切知道 Pod 中注入了多少胰岛素，只知道在填充 Pod 时听到 2 声蜂鸣后，至少已注入 80 单位。单个Pod最多可容纳200单位胰岛素。充盈也可能带来偏差，因为它不是一个精确的过程。基于这两个因素，Omnipod驱动程序的编写旨在提供储药器中剩余胰岛素的最佳估算值。

> - **超过50单位** - 当储药器中当前胰岛素量超过50单位时，显示为50+U。
> - **低于50单位** - 显示储药器中剩余胰岛素的估算值。
> - **短信查询** - 短信回复将返回实际数值或"50+单位"
> - **Nightscout** - 当药量超过50单位时，会向Nightscout上传50的数值（14.07及更早版本）。较新版本在药量超过50单位时将报告"50+"的数值。

**电池电量**

电池电量报告是一项可启用的设置，用于返回Pod通讯设备（如OrangeLink、EmaLink或DiaLink）的当前电池电量。  RileyLink硬件无法报告其电池电量。电池电量会在每次与Pod通讯后更新，因此充电时可能不会观察到线性增长。手动刷新将更新当前电池电量。当支持的Pod通讯设备断开连接时，将报告0%电量值。

> - **RileyLink硬件无法报告电池电量**
> - **必须在Omnipod设置中启用"显示OrangeLink/EmaLink/DiaLink报告的电池电量"选项才能获取电池电量数值**
> - **电池电量报告仅适用于OrangeLink、EmaLink和DiaLink设备**
> - **电池电量报告可能适用于其他设备(RileyLink除外)**
> - **SMS** - 当存在实际电量时返回当前电池电量作为响应，不会返回n/a值
> - **Nightscout** - 当存在实际电量时报告电池电量，不会报告n/a值

(OmnipodEros-troubleshooting)=

## 故障排除

### Pod Failures

Pod 偶尔会因各种问题而失效，包括 Pod 本身的硬件问题。最佳做法是不要向Insulet公司报修，因为AAPS并非官方认可的使用方案。故障代码列表可[在此处](https://github.com/openaps/openomni/wiki/Fault-event-codes)查看，以帮助确定原因。

### 预防 49 号 Pod 故障

该故障与某条指令执行时 Pod 状态不正确，或与胰岛素输注指令执行出错有关。 We used to recommend setting Nightscout synchronization to *upload only* to prevent possible failures. From **AAPS** 4.0.2 this is always so, and there is nothing to set (see [Nightscout](../SettingUpAaps/Nightscout.md)).

### 泵无法连接警报

我们建议将泵无法连接警报设置为 **120 分钟**。点击主界面右上角的 **设置**（齿轮）图标，选择 **本地警报** > **泵无法连接阈值**，并将其设置为 **120**。

(OmnipodEros-import-settings-from-previous-aaps)=
### 从之前的AAPS导入设置

```{admonition} Importing settings can end your active Pod
:class: warning
在已经运行该 Pod 的手机上，请不要勾选 **同时替换泵设置**：Pod 使用周期会被保留，只导入其他设置。只有当文件是在您当前佩戴的 Pod 期间导出时，才勾选此项。参见[无管路泵](#ExportImportSettings-tubeless-pumps)。
```

重新安装 **AAPS** 最安全的方法是在两个 Pod 之间进行：

1. 停用您当前的Pod会话。确认您没有正在使用的Pod会话。
2. 请导出您的设置文件并妥善保存副本。
3. 卸载旧版AAPS并重启手机。
4. 安装新版AAPS并确认没有正在使用的Pod会话。
5. 导入您的设置并激活新Pod。

### Omnipod driver alerts

请注意，Omnipod 驱动程序会在 **主界面** 上显示多种特有的警报，其中大多数是提示信息，可以关闭；有些则会告诉用户需要采取什么操作来解决触发警报的原因。以下是您可能会遇到的主要警报摘要：

#### 无活动Pod

未检测到活动的Pod会话。该警报可通过点击**延后**临时关闭，但在新 Pod激活前将持续触发。该警报激活后将自动静音。

#### Pod已暂停

提示性警报：Pod已暂停。

#### 基础率配置文件设置失败。输注可能已暂停！请在泵界面上手动刷新 Pod 状态，如有需要，恢复输注。

提示性警报：Pod 基础率配置文件设置失败。打开 Omnipod 泵界面并点击 **刷新**，如有需要，再点击 **恢复输注**。

#### 无法确认超微大剂量是否成功输注。若确认大剂量未成功输注，请手动从治疗记录中删除该条超微大剂量记录。

警报：无法确认 SMB 是否输注成功。在 Omnipod 泵界面上查看 **上次大剂量** 字段，确认 SMB 是否成功。如果没有成功，请从治疗记录中删除该条目。

#### 无法确认"任务大剂量/临时基础率/超微大剂量"是否完成，请人工核验操作结果。

由于RileyLink与Omnipod的通讯特性，可能出现*无法确定*指令是否成功执行的情况。必须告知用户存在这种不确定性。

以下是可能触发不确定通知的几种情况示例。

- **大剂量** - 无法自动验证不确定的大剂量输注。该通知将持续到下次大剂量输注，但手动刷新Pod可清除该消息。*默认情况下，此类通知会启用警报提示音，因为需要用户手动进行确认。*
- **临时基础率、Pod状态、配置文件切换、时间变更** - 手动刷新Pod可清除该消息。
- **Pod 时间偏差 -** 当 Pod 上的时间与手机上的时间相差太大时，AAPS 闭环很难正常工作，也很难做出准确的预测和剂量建议。如果 Pod 与手机之间的时间差超过 5 分钟，Omnipod 泵界面上会出现 **设置时间** 按钮。点击 **设置时间**，使 Pod 上的时间与手机上的时间同步。如果之后 **Pod状态** 显示 **已暂停**，请点击 **恢复输注** 以继续正常的 Pod 操作。

## 最佳实践

(OmnipodEros-optimal-omnipod-and-rileylink-positioning)=

### Omnipod与RileyLink的最佳摆放位置

RileyLink用于与Omnipod Pod通讯的天线是433 MHz螺旋天线。由于其结构特性，它辐射出全向信号，就像一个三维环形，z轴代表垂直立式天线。这意味着RileyLink存在最佳摆放位置，特别是在Pod激活和停用过程中。

![Toroid_w_CS](../images/omnipod/Toroid_w_CS.png)

> *（图1. 螺旋天线全向辐射模式图示*）

出于安全和保密考虑，Pod*激活*操作需在*较近距离（约30厘米以内）*完成，该距离要求比其他操作（如输注大剂量、设置临时基础率或单纯刷新Pod状态）更为严格。由于RileyLink天线的信号传输特性，不建议将Pod直接放置在RileyLink正上方或紧贴其旁边。

下图展示了Pod激活和停用过程中RileyLink的最佳摆放方式。 Pod在其他位置也可能激活，但采用下图所示位置的成功率最高。

*注：若在最佳摆放位置下仍出现Pod与RileyLink通讯失败，可能是电池电量不足导致天线传输范围缩小。为避免此问题，请确保RileyLink在此过程中电量充足或直接连接充电线。*

![Omnipod_pod_and_RileyLink_Position](../images/omnipod/Omnipod_pod_and_RileyLink_Position.png)

## 获取帮助途径

Omnipod驱动的所有开发工作均由社区志愿者完成；请您在寻求帮助时遵循以下准则并保持体谅：

- **第0级：**查阅本文档相关章节，确保您已理解遇到问题的功能模块的正确运作方式。
- **第一级：** 若使用本文档仍无法解决问题，请通过[此邀请链接](https://discord.gg/4fQUWHZ4Mw)加入**Discord**平台的*#androidaps*频道寻求帮助。
- **第二级：** 请先搜索现有问题，确认您的问题是否已被报告；若未发现相同问题，请新建[问题报告](https://github.com/nightscout/AndroidAPS/issues)并附上[日志文件](../GettingHelp/AccessingLogFiles.md)。
- **请保持耐心——我们社区成员多为热心志愿者，问题的解决往往需要用户和开发者双方投入时间与耐心。**
