# Omnipod DASH

本说明用于配置 **Omnipod DASH** 这一代的泵**（不是 Omnipod Eros）**。 DASH 驱动程序是使用 Omnipod 进行闭环的一种成熟方式。

```{contents} Table of contents
:depth: 1
:local: true
```

## Omnipod DASH 规格说明

**Omnipod DASH**（简称“DASH”）的主要特点：

- DASH Pod 可通过**蓝色针帽**识别（较旧的 EROS Pod 是透明针帽）。除此之外，两种 Pod 的物理尺寸完全相同。
- DASH 无需蓝牙连接/桥接设备（不需要 RileyLink、OrangeLink 或 EmaLink）。
- DASH 只在发送指令（例如大剂量）时才使用蓝牙连接，发出指令后会立即断开连接。
- **AAPS** 会等到 Pod 可以连接时再发送指令。
- 激活 Pod 时，**AAPS** 会查找并连接新的 DASH Pod。
- 与手机的预期距离：5-10 米（因情况而异）。

(omnipod-dash-constraints)=

## Omnipod DASH 在 AAPS 中的已知限制和问题
- 一般建议在 Android 14 或 16 上运行 **AAPS**。社区报告了 Android 15 上的许多[问题](https://github.com/nightscout/AndroidAPS/issues/3471)。不过，如果您确实在 Android 15 上运行，很可能需要打开**蓝牙配对**（在 [Dash 设置](#omnipod-dash-advanced-settings)的**高级设置**部分中），才能成功激活和使用 Pod。关于配对设置的更多信息，请参见[常规故障排除](../GettingHelp/GeneralTroubleshooting.md)。
- 夏令时和时区的变化不会自动生效。时钟变化后，您必须手动更新 Pod：在 DASH 泵界面上按**刷新**，然后按**设置时间**（当 Pod 和手机的时区不同时显示），或者执行一次**配置文件切换**（参见[Omnipod Dash 的时区变化](#timezone-traveling-with-pumps)）。
- Dash 只支持以 0.05 U/h 为步长的基础率。如果您在 **AAPS 配置文件**中以 0.01 为步长设置基础率，AAPS 不会给出警告，但 Pod 会把基础率向上取整到 0.05 的步长。如果您在 DASH 泵界面上打开 **Pod 历史**，会显示设置的基础率是 0.05。这也意味着，在 **AAPS** 中 DASH 允许的最低基础率是 0.05 U/h。
- 设置文件中包含当前的 Pod 使用周期。每次激活 Pod 后都请导出设置，并在导入设置之前阅读[导出和导入设置](#omnipod-dash-export-import)。
- 设置新的基础率配置文件时，DASH 会先暂停输注，然后再设置新的基础率**配置文件**。如果出现通讯中断或错误，输注可能会一直暂停，直到 **AAPS** 再次设置基础率配置文件（每 15 分钟一次）或您手动恢复输注。详情请参见[恢复胰岛素输注](#omnipod-dash-resuming-insulin-delivery)一节。
- 如果已配置警报，而 Pod 即将过期，Pod 会一直蜂鸣，直到警报被静默为止。详情请参见[静默 Pod 警报](#omnipod-dash-silencing-pod-alerts)。
- 蓝牙有一些已知问题，可能导致 Pod 激活出现问题。关于这些问题的已知原因和解决方法，请参见[蓝牙故障排除](../GettingHelp/BluetoothTroubleshooting.md)。

(hardware-software-requirements)=

(omnipod-dash-hardware-software-requirements)=
## 硬件和软件要求

- Omnipod DASH 可通过蓝色针帽识别。

![Omnipod Pod](../images/DASH_images/Omnipod_Pod.png)

- **一台兼容的 Android 手机**，支持低功耗蓝牙（BLE）（更多信息请参见[手机](../Getting-Started/Phones.md)）。此外，以下信息将帮助您了解在兼容手机上成功激活和使用 DASH 时需要注意的其他要点：
    -  **AAPS** 的 Omnipod Dash 驱动程序通过蓝牙与 DASH Pod 连接。  
      每次需要发送指令（例如大剂量）时，**AAPS** 都会自动与 Pod 建立新的蓝牙连接；指令发送后，蓝牙连接会立即断开。
       - **注意：**
         - 蓝牙连接可能会被连接到运行 **AAPS** 的手机上的其他蓝牙设备（例如耳机等）中断或干扰。在某些型号的手机上，这类设备可能导致连接错误或 Pod 激活问题。为 Omnipod DASH 选择手机时，最好查看[已测试的硬件配置](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vScCNaIguEZVTVFAgpv1kXHdsHl3fs6xT6RB2Z1CeVJ561AvvqGwxMhlmSHk4J056gMCAQE02sAWJvT/pubhtml?gid=683363241&single=true)列表，了解已知可用的配置。
         - 蓝牙有一些已知问题，可能导致 Pod 激活出现问题（其他蓝牙问题的建议请参见[故障排除](#omnipod-dash-troubleshooting)），特别是[蓝牙相关问题](#omnipod-dash-bluetooth-related-issues)一节。
    - 手机必须运行 **Android 12 或更高版本**，并按照[**构建 APK**](../SettingUpAaps/BuildingAaps.md)的说明构建和安装 **AAPS**。请始终使用最新发布的版本。
- 一台支持的[**连续血糖监测仪（CGM）**](../Getting-Started/CompatiblesCgms.md)

下面的说明介绍如何使用 **AAPS** 激活新的 Pod 使用周期。您应该等到当前的 Pod 快要过期时再开始，因为您需要用 **AAPS** 激活一个新的 Pod。 Pod 一旦停用，就不能再使用或重新激活，停用是不可撤销的。

## 在您开始前

请确保您已阅读并理解整个指南，已阅读并理解**开始之前**一节，以及**[Omnipod 和 AAPS 的限制与问题](#omnipod-dash-constraints)**，以免遇到已知问题。

### **安全第一** - 如果没有准备好以下全部物品，您**不应**首次尝试将 **AAPS** 连接到 Pod：
1. 备用 Pod（3 个或更多）
2. 备用胰岛素和每日多次注射（MDI）用具
3. 一台可正常工作的 Omnipod PDM（以防 **AAPS** 出现故障）
4. 必须使用受支持的手机！（参见[硬件/软件要求](#hardware-software-requirements)）
5. 已构建并安装正确版本的 AAPS

### AAPS Dash 驱动程序激活您的 Pod 后，您的 Omnipod Dash PDM 就不能再用于该 Pod。
- 在使用 **AAPS** 之前，您或您的照护者是用 Omnipod PDM（在某些地区是手机应用）管理 Pod，并向 DASH 发送指令（例如大剂量）。
- DASH 只能与一个蓝牙设备（例如 PDM 或手机）连接，由它来管理 Pod 并发送指令。
- 成功激活 Pod 的设备，从此就是唯一可以与该 Pod 通讯的设备。这意味着，一旦您通过 **AAPS** 用 Android 手机激活了 DASH，**您就不能再用 PDM 控制该 Pod 了！**在该 Pod 使用期间，您 Android 手机上运行的 **AAPS** Dash 驱动程序就是这个 Pod 的新 PDM。
- **不要扔掉您的 PDM！**建议保留它作为备用，以备紧急情况，例如手机丢失或 **AAPS** 无法正常工作时。

### Pod 与 AAPS 断开连接时，**不会**停止输注胰岛素。
激活时，Pod 中会写入默认基础率，即当前生效的[**配置文件**](../SettingUpAaps/YourAapsProfile.md)中定义的基础率。  
只要 **AAPS** 正常运行，它就会发送调整基础率的指令，每条指令最多运行 120 分钟。  
如果 Pod 由于某种原因没有收到任何新指令（例如因为 Pod 与手机距离太远而失去通讯），Pod 会自动回到您的[**配置文件**](../SettingUpAaps/YourAapsProfile.md)中定义的默认基础率。

### AAPS 配置文件不支持以 30 分钟为时间段的基础率
如果您是 **AAPS** 新用户，并且第一次设置基础率[**配置文件**](../SettingUpAaps/YourAapsProfile.md)，请注意：不支持从半点开始的基础率。例如，在 Omnipod PDM 上，如果您有一个 1.1 单位的基础率，从 09:30 开始，持续 2 小时，到 11:30 结束，那么在 **AAPS** 中无法完全照样设置这个基础率**配置文件**。  
您需要把这个 1.1 单位的基础率的时间段改为 9:00-11:00 或 10:00-12:00。虽然 DASH 硬件本身支持以 30 分钟为单位设置基础率**配置文件**，但 **AAPS** 不支持此功能。

### AAPS 不支持 0 U/h 的配置文件基础率
虽然 DASH 支持零基础率，但 **AAPS** 是以用户**配置文件**基础率的倍数来决定自动治疗的，因此无法在零基础率下工作。  
您可以使用“断开泵连接”功能，或者组合使用“禁用闭环/临时基础率”或“暂停闭环/临时基础率”，来实现临时的零基础率。  
**注意：**在 **AAPS** 中 DASH 允许的最低基础率是 0.05 U/h。

## 在AAPS中选择Dash

在 **AAPS** 中选择 Omnipod DASH 驱动程序有**两种**方式：

### Option 1: New installations

第一次安装 **AAPS** 时，**设置向导**会引导您了解 **AAPS** 的主要功能和安装要求。到达**胰岛素泵**步骤时，选择 **Omnipod Dash**。

![设置向导中选择了 Omnipod Dash 的胰岛素泵步骤](../images/setup-wizard/Wizard-Pump-Omnipod.png)

如果您还不确定，可以先选择**虚拟泵**，等设置好 **AAPS** 之后再选择 **Omnipod Dash**（参见方式二）。

(omnipod-dash-option-2-config-builder)=
### 方式二：配置界面

在已有的安装中，您可以在**配置**界面中选择 **Omnipod Dash** 泵：

1. 打开主界面左上角的**菜单**（☰），选择**配置**。
2. 点击**胰岛素泵**，选择 **Omnipod Dash** 的单选按钮（*“Omnipod Dash的泵集成（支持蓝牙的新型号，带蓝色针帽）。”*）。

3. 选择后，**Omnipod Dash** 卡片上会显示两个按钮：
   - **设置**：打开 [Dash 设置](#omnipod-dash-settings)。
   - **打开插件**：打开 [DASH 泵界面](#omnipod-dash-tab)。

   ![在“配置 > 胰岛素泵”中启用的 Omnipod Dash 插件](../images/v4/Pumps/dash_enabled.png)

### Verification of Omnipod Driver Selection

要检查是否已选择 **Omnipod Dash**，请打开**管理**（主界面底部导航栏），然后点击**胰岛素泵**。 DASH 泵界面会打开，如下一节所示。

(omnipod-dash-tab)=

## DASH 泵界面

DASH 泵界面是管理 Pod 的地方：激活和停用 Pod、刷新 Pod 状态、静默警报以及查看 Pod 历史。打开方式：**管理** > **胰岛素泵**，或者在**配置** > **胰岛素泵**中，按 **Omnipod Dash** 卡片上的**打开插件**。

这是没有活动 Pod 时的界面：

![没有活动 Pod 时的 DASH 泵界面](../images/v4/Pumps/dash_pump_screen.png)

这是有活动 Pod 时的界面：

![有活动 Pod 时的 DASH 泵界面](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

右上角的**设置**（齿轮）图标会打开 [Dash 设置](#omnipod-dash-settings)。

***注意：**如果泵界面上的某个字段显示（不确定），请按**刷新**来更新 Pod 状态。*

### Fields

- **蓝牙地址：**Pod 的蓝牙地址。

- **连接质量：****AAPS** 与 Pod 连接的可靠程度，显示为*成功连接次数 / 全部连接尝试次数 :: 成功率*，例如 `412/420 :: 98.10 %`。成功连接超过 50 次后，数值低于 90 % 时变为黄色，低于 70 % 时变为红色。数值低说明存在蓝牙问题（参见[蓝牙相关问题](#omnipod-dash-bluetooth-related-issues)）。

- **输注状态：**Pod 报告的原始输注状态。此字段只在工程模式的构建版本中显示。

- **唯一 ID：**激活时 **AAPS** 为 Pod 分配的唯一 ID。

- **批号：**Pod 的生产批号。

- **序号：**Pod 的序列号。

- **固件版本：**Pod 的固件版本和蓝牙版本。

- **Pod上的时间：**Pod 上的当前时间及其时区。当 Pod 的时区与手机的时区不同时，文字变为红色；当 Pod 时间偏差超过 10 分钟时，文字变为黄色。

- **Pod有效期限：**Pod 过期的日期和时间（激活后 72 小时）。在此时间之前的最后 4 小时内，文字变为黄色。它不会变为红色，因为过了这个时间 Pod 仍会继续输注胰岛素。

- **Pod 硬性终止：**Pod 宽限期的结束时间（**Pod有效期限**之后 8 小时，Pod 最长使用时间为 80 小时）。宽限期开始时（即到达 **Pod有效期限**时）文字变为黄色，在硬性终止前的最后 4 小时内变为红色。在宽限期内，它还会显示剩余时间，例如*（剩余 17 分钟）*。到达硬性终止时间时，Pod 会停止输注胰岛素，必须更换。

  ![硬性终止前不到一小时：Pod有效期限显示为黄色，Pod 硬性终止显示为红色](../images/v4/Pumps/dash_pump_screen_grace_period.png)

- **Pod状态：**Pod 的状态：**没有活动的 Pod**、**正在设置**、**正在运行**、**已暂停**，或在 Pod 故障后显示 **ALARM**。

- **上次连接：****AAPS** 上次与 Pod 通讯是多久以前。

  - *刚刚* - 指10秒内的时间。

  - *不到一分钟前* - 10 到 60 秒之前。

  - *XX 分钟前* - 超过 1 分钟之前（超过 1 小时后显示 *X 小时 XX 分钟前*）。

- **上次大剂量：**最近一次发送到 Pod 的大剂量的数量，以及是多久以前输注的。未确认的大剂量会标记为（不确定）。

- **基础率：**您的基础率**配置文件**中当前时间设定的基础率。

- **临时基础率：**当前正在运行的临时基础率（TBR），以及它的开始时间和持续时间。此字段只在 TBR 运行时显示。

- **储药器：**当储药器中剩余超过 50 单位时，显示*剩余超过 50 U*。低于 50 单位时，显示准确的剩余量。低于 20 单位时，数值变为红色。

- **输注总量：**从储药器输注的胰岛素总量。其中包括充盈时使用的胰岛素。

- **当前 Pod 警报：**Pod 上当前生效的警报，例如*Pod 将很快过期*或*低药量*。

- **错误：**如果 Pod 已失效，这里会以红色显示 Pod 故障：*Pod 故障:*，后面是故障代码和名称，例如 *Pod 故障: 020 ALARM_OCCLUDED*。请查看 [Pod 历史](#omnipod-dash-view-pod-history)和日志文件，了解过去的错误和更详细的信息。参见 [Pod 故障](#omnipod-dash-pod-failures)。

- **PDM 通知：**只在 Pod 故障后显示。它以 Omnipod PDM 的方式显示故障：一个标题（例如*检测到堵塞*、*储药器空了*或 *Pod 已过期*）、发生了什么（例如*胰岛素输注已停止。请立即更换 Pod。*），以及一个 *参考:* 代码。

### Buttons

泵界面底部的按钮会随 Pod 的状态而变化。只显示当时有意义的按钮。

- **刷新：**向 Pod 查询当前状态。
  - *用它来更新 Pod 状态，并清除显示（不确定）的字段。*
  - *更多信息请参见下面的[故障排除](#omnipod-dash-troubleshooting)一节。*

- **静默警报：**停止 Pod 的警报蜂鸣（例如 Pod 过期或低药量）。只在 Pod 有生效的警报时显示。参见[静默 Pod 警报](#omnipod-dash-silencing-pod-alerts)。

- **恢复输注：**在已暂停的 Pod 上恢复胰岛素输注。只在输注暂停时显示。参见[恢复胰岛素输注](#omnipod-dash-resuming-insulin-delivery)。
  - *没有**暂停**按钮。如需暂时停止胰岛素输注，请使用主界面上[闭环图标](#AapsScreens-loop-status)中的**断开泵连接**：参见[断开泵连接](#pumps-cannulas-disconnecting)。*

- **设置时间：**通过重新发送您的基础率**配置文件**，把 Pod 更新为手机的时区。只在 Pod 的时区与手机的时区不同时显示。

- [**激活Pod**](#omnipod-dash-activate-pod)：充盈并激活新的 Pod。在没有活动 Pod 时显示。

- [**停用Pod**](#omnipod-dash-deactivate-pod)：停用当前活动的 Pod。 Pod 一与 **AAPS** 配对就会显示，激活中途停止时（例如 Pod 在激活过程中失效）也会显示。 **AAPS** 在停用 Pod 之前会要求您确认。

- **播放Beep测试音：**让 Pod 发出一声测试蜂鸣。

- [**Pod 历史**](#omnipod-dash-view-pod-history)：显示当前活动 Pod 的操作历史。

- **丢弃Pod：**从 **AAPS** 中移除未完成激活的 Pod。只在 Pod 激活中途停止时显示。 **AAPS** 会要求您确认。丢弃后，**AAPS** 将无法再与该 Pod 通讯：请把它从身上取下。

(omnipod-dash-activate-pod)=

## Activate Pod

1. 打开 DASH 泵界面（**管理** > **胰岛素泵**），然后按**激活Pod**。激活向导会打开。

   ![Activate_Pod_2](../images/DASH_images/Activate_Pod/Activate_Pod_2.png)

   如果您之前从未在 **AAPS** 中激活过**配置文件**，向导会先显示**需要配置文件**步骤：选择激活时要使用的配置文件，然后继续。

2. 显示**填充 Pod**步骤。往新的 Pod 中注入足够 3 天使用的胰岛素，**至少 80 单位**。注意听 Pod 发出的两声蜂鸣：这表示已经注入了最少 80 单位。即使听到了两声蜂鸣，也要把注药针筒完全推空。暂时不要取下 Pod 的针帽。

   ***注意：**计算 3 天所需的胰岛素量时，请记住 Pod 充盈会用掉约 3-10 单位。*

   ![Activate_Pod_3](../images/DASH_images/Activate_Pod/Activate_Pod_3.png)

   ![Activate_Pod_4](../images/DASH_images/Activate_Pod/Activate_Pod_4.jpg)

   确保新的 Pod 和运行 **AAPS** 的手机彼此靠近，然后按**下一步**。

3. 如果您在 **AAPS** 中使用不止一种胰岛素，会显示**选择胰岛素**步骤。它会显示**当前已激活**的胰岛素。如果您在 Pod 中注入的是另一种胰岛素，请按**更改**并选择它。激活完成后，**AAPS** 会用这种胰岛素执行一次**配置文件切换**。按**下一步**。

   ![选择胰岛素步骤](../images/v4/Pumps/dash_wizard_select_insulin.png)

4. 在**初始化Pod**步骤中，**AAPS** 会与新的 Pod 配对并进行充盈。 Pod 充盈时，您会听到一声咔哒声，然后是一连串滴答声。成功完成后，会出现**下一步**按钮。按**下一步**。

   ![Activate_Pod_5](../images/DASH_images/Activate_Pod/Activate_Pod_5.jpg)    ![Activate_Pod_6](../images/DASH_images/Activate_Pod/Activate_Pod_6.jpg)

   ***注意**：如果出现错误信息，例如_扫描失败_或_'Could not find an available pod for activation'_（找不到可激活的 Pod）（这种情况可能发生），请不要慌张。按**重试**。大多数情况下，激活随后会成功继续。*

   ![Activate_Pod_3](../images/DASH_images/Activate_pod_error.png)

   如果 Pod 已失效（例如因为超过了激活时限），会显示**停用Pod**，而不是**重试**。请使用它，然后用新的 Pod 重新开始。

   如果您在激活完成前按**取消**，**AAPS** 会要求您确认是否要退出。按**确定**离开向导，或按**取消**留下。

   ![退出确认](../images/v4/Pumps/dash_wizard_exit_confirm.png)

5. 如果您在 **AAPS** 中管理泵部位轮换（[部位轮换](#Aapsscreens-site-rotation)设置中的**管理泵部位轮换**），会显示**安装位置**步骤。在身体示意图上选择您要放置 Pod 的位置，然后按**下一步**，或者按**跳过**。

   ![安装位置步骤](../images/v4/Pumps/dash_wizard_site_location.png)

6. 接下来，为新的 Pod 准备输注部位。洗手，以避免任何感染风险。用肥皂和水或酒精棉片清洁输注部位，并让皮肤完全自然晾干后再继续。如果胶贴刺激您的皮肤，可以考虑使用皮肤保护膜湿巾或保护喷雾。

   在**贴上 Pod**步骤中，取下 Pod 的蓝色塑料针帽。如果输注导管或其他东西从 Pod 中伸出来，或者 Pod 看起来不正常，请**停止**：按**取消**，然后用新的 Pod 重新开始。如果一切看起来**正常**，撕下胶贴上的白色衬纸，把 Pod 贴在身上选好的部位。

   完成后，按**下一步**。

   ![Activate_Pod_8](../images/DASH_images/Activate_Pod/Activate_Pod_8.jpg)

7. 会出现一个确认对话框：*当您按下确定时，将插入输注导管。***只有在您准备好插入输注导管时才按确定！**

   ![Activate_Pod_9](../images/DASH_images/Activate_Pod/Activate_Pod_9.jpg)

8. 在**植入输注导管**步骤中，**AAPS** 会设置您的基础率时间表，Pod 会插入输注导管。这可能需要一些时间（最多 1-2 分钟）。**请耐心等待！**

   ***注意：**在插入输注导管之前，最好捏起导管插入点附近的皮肤。这有助于针头顺利刺入，并降低堵塞的可能性。*

   ![Activate_Pod_10](../images/DASH_images/Activate_Pod/Activate_Pod_10.png)    ![Activate_Pod_11](../images/DASH_images/Activate_Pod/Activate_Pod_11.jpg)

9. 输注导管成功插入后，会出现**下一步**按钮。按**下一步**。

   ![Activate_Pod_12](../images/DASH_images/Activate_Pod/Activate_Pod_12.jpg)

10. 显示 **Pod 已激活**步骤。检查输注导管是否已正确插入；如果您认为没有插好，请更换 Pod。

    按**完成**。

    恭喜！您已开始新的 Pod 使用周期。

    ![Activate_Pod_13](../images/DASH_images/Activate_Pod/Activate_Pod_13.jpg)

11. 您会回到 DASH 泵界面。现在它会显示当前活动 Pod 的信息，包括当前基础率、储药器余量、已输注的胰岛素、Pod 错误和警报。**激活Pod**会被**停用Pod**替代：必须先停用当前活动的 Pod，才能激活另一个 Pod。

    ***注意：**关于所显示信息的更多细节，请参见 [DASH 泵界面](#omnipod-dash-tab)。*

    ![Activate_Pod_15](../images/DASH_images/Activate_Pod/Activate_Pod_15.jpg)

    ***注意：**最好在激活 Pod 之后导出您的设置。每次更换 Pod 后以及每月一次导出您的设置。把导出的设置文件复制到云存储（例如 Google Drive）或手机以外的其他地方，以防手机丢失（参见[**导出设置**](../Maintenance/ExportImportSettings.md)）。*

如果之前的激活在 Pod 充盈之后停止，按**激活Pod**会从**贴上 Pod**步骤继续。

(omnipod-dash-deactivate-pod)=

## Deactivate Pod

正常情况下，一个 Pod 可使用三天（72 小时），在 Pod 过期警告之后还有 8 小时的宽限期：总共 80 小时。

停用 Pod（无论是因为过期还是因为失效）：

1. 打开 DASH 泵界面（**管理** > **胰岛素泵**），然后按**停用Pod**。

   ![DASH 泵界面上的停用Pod按钮](../images/DASH_images/DASH_Tab/DASH_Tab_1.png)

2. 在**停用Pod**步骤中，按**下一步**。会出现一个对话框，询问*已停用的 Pod 无法再次使用。是否立即停用此 Pod？*按**确定**开始停用 Pod，或按**取消**保留它。停用会暂停所有胰岛素输注，并且无法撤销。

   ![Deactivate_Pod_3](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_3.jpg)

   ![停用 Pod 前的确认](../images/v4/Pumps/dash_deactivate_confirm.png)

3. **AAPS** 停用 Pod 期间，会显示**正在停用 Pod**步骤。 Pod 会发出蜂鸣，确认停用成功。

   ![Deactivate_Pod_4](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_4.jpg)

   ```{admonition} Older screenshot
   :class: note
   上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，向导在顶部用一排圆点显示进度，而不是进度条。
   ```

   停用成功完成后，会出现**下一步**按钮。按**下一步**。

   ![Deactivate_Pod_5](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_5.jpg)

   如果停用失败，会显示错误信息和**丢弃Pod**按钮。使用它之前，请先阅读下面的[丢弃 Pod](#omnipod-dash-discard-pod)。您也可以按**取消**，稍后再试一次**停用Pod**。

4. 显示 **Pod 已停用**步骤。把 Pod 从身上取下，然后按**完成**。

   ![Deactivate_Pod_6](../images/DASH_images/Deactivate_Pod/Deactivate_Pod_6.jpg)

5. 您会回到 DASH 泵界面。检查 **Pod状态**字段是否显示**没有活动的 Pod**，以及是否重新显示了**激活Pod**按钮。

   ![显示“没有活动的 Pod”的 DASH 泵界面](../images/DASH_images/Enable_Dash/Enable_Dash_4.jpg)

(omnipod-dash-discard-pod)=

### 丢弃 Pod

只有在与 Pod 的所有通讯一直失败时，才丢弃 Pod。如果 **AAPS** 仍能与 Pod 通讯，请改用**停用Pod**。

- **AAPS** 在丢弃 Pod 之前会要求您确认。
- 之后，**AAPS** 将无法再与该 Pod 通讯。
- **胰岛素输注并没有暂停**，因为 Pod 没有被正确停用。**请把 Pod 从身上取下！**
- **Pod 已丢弃**步骤确认 Pod 的状态已被丢弃。按**完成**。现在您可以激活新的 Pod。

(omnipod-dash-silencing-pod-alerts)=

## 静默 Pod 警报

本节介绍当 Pod 接近使用期限时，如何停止 Pod 的蜂鸣。这些蜂鸣何时开始，取决于**警报**设置（参见 [Dash 设置](#omnipod-dash-settings)）：

- **到期前的小时提醒 (72小时)：**在 72 小时到期前多少小时，Pod 开始蜂鸣。
- **泵到期前几小时发出警报 (80小时)：**在 80 小时关闭前多少小时，Pod 再次蜂鸣。

Pod 的最长使用时间是 80 小时（3 天 8 小时）。不过，Pod 制造商建议不要超过 72 小时（3 天）。

***注意**：只有当 Pod 有生效的警报时（例如 Pod 过期或低药量），DASH 泵界面上才会显示**静默警报**按钮。如果没有显示**静默警报**按钮，但您听到 Pod 在蜂鸣，请按**刷新**。*

1. 到达提醒时间时，Pod 会发出蜂鸣，告诉您它即将过期，需要更换。在 DASH 泵界面上，**Pod有效期限 (1)**字段显示 Pod 过期的确切时间（激活后 72 小时）。在此时间之前 4 小时，文字变为黄色。过了这个时间后，**Pod 硬性终止**变为黄色，并显示 Pod 停止输注胰岛素之前的剩余时间。**当前 Pod 警报 (2)**字段显示 **Pod 将很快过期**，并显示**静默警报 (3)**按钮。

   ![ACK_alerts_1](../images/DASH_images/ACK_Alerts/ACK_ALERTS_1.png)

2. 按**静默警报**。 **AAPS** 向 Pod 发送指令，停止过期蜂鸣。

   ![ACK_alerts_2](../images/DASH_images/ACK_Alerts/ACK_ALERTS_2.png)

   ```{admonition} Older screenshot
   :class: note
   上面的截图来自较早的 **AAPS** 版本，当时这个界面是 **DASH** 标签页。在 **AAPS** 4 中，**静默警报** 按钮在 DASH 泵界面上（**管理** > **胰岛素泵**）。
   ```

3. 警报被静默后，**当前 Pod 警报**字段中不再显示该警报，**静默警报**按钮消失，Pod 停止过期蜂鸣。

   ![ACK_alerts_3](../images/DASH_images/ACK_Alerts/ACK_ALERTS_3.png)

   ```{admonition} Older screenshot
   :class: note
   上面的截图来自较早的 **AAPS** 版本，当时会显示一个确认对话框。在 **AAPS** 4 中，您在 DASH 泵界面上确认结果：该警报已从 **当前 Pod 警报** 字段中消失。
   ```

   如果指令失败，**AAPS** 会显示一个以*静默警报失败*开头的警告对话框。按**刷新**，然后再试一次。

低药量警报的工作方式相同。当 Pod 中剩余的胰岛素降到**警报**设置中的**警报的单位数值**时，Pod 会发出蜂鸣。**储药器**字段显示剩余量，**当前 Pod 警报**字段显示**低药量**，并显示**静默警报**按钮。按**静默警报**停止蜂鸣，并计划下一次更换 Pod。

![显示低药量警报的 DASH 泵界面](../images/v4/Pumps/dash_low_reservoir_alert.png)

(omnipod-dash-view-pod-history)=

## View Pod History

本节介绍如何查看当前活动 Pod 的历史，并按操作类型进行筛选。 Pod 历史显示在 Pod 三天（72 - 80 小时）的使用期内发送到当前活动 Pod 的指令及其结果。

它可以用来检查发送到 Pod 的大剂量、TBR 和基础率指令。其他类别有助于故障排除，并显示导致故障的事件顺序。

**注意：** **仅最后一条指令可能显示不确定状态**。在**最后一条“不确定”的指令变为“已确认”或“已否认”**之前，新的指令*不会被发送*。要“修复”不确定的指令，请在 DASH 泵界面上按**刷新**。

1. 打开 DASH 泵界面，按 **Pod 历史**。

   ![Pod_history_2](../images/DASH_images/Pod_History/Pod_history_2.jpg)

   ```{admonition} Older screenshot
   :class: note
   上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，**Pod 历史** 是 DASH 泵界面上的一个按钮，而不是在 **Pod 管理** 菜单中。
   ```

2. **Pod 历史**界面打开时，选中的是**全部**筛选。它按天分组列出每条指令及其时间和结果，最新的在最前面。使用顶部的筛选按钮（例如**大剂量**或**基础率**），只显示一种类型的指令。按返回箭头回到 DASH 泵界面。

   ![Pod 历史筛选按钮](../images/DASH_images/Pod_History/Pod_history_3.jpg) ![包含 TBR、一次 SMB 和一次基础率校正的 Pod 历史列表](../images/v4/Pumps/dash_pod_history_list.png)

   对于大剂量，如果不是普通大剂量，数量后面会显示大剂量类型，例如 *0.05 U (SMB)* 或 *0.05 U (基础率校正)*。基础率校正是驱动程序自行发送的一个非常小的大剂量（一个 Pod 脉冲，0.05 U）；这不是您要求的。

   ```{admonition} Why basal corrections happen
   :class: note
   Pod 以 0.05 U 的脉冲输注基础胰岛素，由内部时钟控制时间。每次基础率改变时（例如闭环设置新的 **TBR** 时），Pod 都会重新启动这个时钟，正在累计的那个脉冲就丢失了。由于闭环经常改变基础率（尤其是在夜间），Pod 最终输注的基础胰岛素可能少于预期。

   **AAPS** 会把 Pod 报告的已输注基础胰岛素与应输注的量进行比较。当不足量达到半个脉冲或更多时，驱动程序会额外输注一个脉冲作为基础率校正，这样您仍能得到配置文件和闭环所要求的基础胰岛素。 Pod 处于暂停状态时，或零 **TBR** 正在运行时，不会发送校正。
   ```

(omnipod-dash-settings)=

## DASH设置

打开 Dash 驱动程序设置有两种方式：

- 按 [DASH 泵界面](#omnipod-dash-tab)右上角的**设置**（齿轮）图标。
- 打开主界面左上角的**菜单**（☰），选择**配置** > **胰岛素泵**。在 **Omnipod Dash** 卡片上，按**设置**。

设置分为四个可展开的部分：**确认蜂鸣音**、**警报**、**通知**和**高级设置**。点击某个部分将其展开：

![Dash 设置](../images/v4/Pumps/dash_settings.png)

大多数设置是开/关开关。

### 确认蜂鸣音

![Dash_settings_4](../images/DASH_images/Dash_settings/Dash_settings_4.jpg)

Pod 在输注和更改大剂量、基础率、SMB 和 TBR 时发出的确认蜂鸣。

**大剂量蜂鸣音已启用：**    输注大剂量时 Pod 发出蜂鸣。默认开启。

**基础率蜂鸣音已启用：**    设置新的基础率，或取消、更改当前基础率时，Pod 发出蜂鸣。默认关闭。

**SMB蜂鸣音已启用：**  输注 SMB 时 Pod 发出蜂鸣。默认开启。

**临时基础率蜂鸣音已启用：**  设置或取消 TBR 时 Pod 发出蜂鸣。默认关闭。

### Alerts

![Dash_settings_5](../images/DASH_images/Dash_settings/Dash_settings_5.jpg)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，这些设置位于可展开的 **警报** 部分。
```

关于 Pod 过期、关闭和低药量的 Pod 警报。如果您在 Pod 使用期间更改这些设置，**AAPS** 会把新的警报设置发送到 Pod。

***注意：**警报触发后，只要 **AAPS** 与 Pod 进行了通讯，就一定会为任何警报显示一条 **AAPS** 通知。关闭通知并不会停止 Pod 警报。要停止警报，请打开 DASH 泵界面并按**静默警报**。*

**已启用过期提醒：**    开启后，到达提醒时间时 Pod 会发出蜂鸣。默认开启。

**到期前的小时提醒 (72小时)：**在 Pod 72 小时到期前多少小时开始提醒（1 至 24 小时；默认 4）。

**已启用过期警报：**   开启后，到达警报时间时 Pod 会发出蜂鸣，并在关闭前 1 小时再次蜂鸣。默认开启。

**泵到期前几小时发出警报 (80小时)：**  在 Pod 80 小时关闭前多少小时开始警报（1 至 8 小时；默认 8）。

**低药量警报已启用：**    当储药器中剩余的胰岛素降到**警报的单位数值**中设定的值时，Pod 会向您发出警报。默认开启。

**警报的单位数值：**    触发低药量警报的单位数（5 至 50 单位；默认 20）。

### Notifications

![Dash_settings_6](../images/DASH_images/Dash_settings/Dash_settings_6.jpg)

选择当 **AAPS** 不确定 TBR、SMB 或大剂量是否已输注时，以及输注暂停时，是否在通知中播放声音。

***注意：**这些只是手机通知；Pod 本身不会蜂鸣。*

**临时基础率TBR不确定时启用声音通知：**  当 **AAPS** 不确定 TBR 是否已设置时，在通知中播放声音。

**微型大剂量SMB不确定时启用声音通知：**  当 **AAPS** 不确定 SMB 是否已输注时，在通知中播放声音。

**常规大剂量不确定时启用声音通知：**    当 **AAPS** 不确定大剂量是否已输注时，在通知中播放声音。

**输注暂停时开启声音通知：**     胰岛素输注暂停时，在通知中播放声音。

(omnipod-dash-advanced-settings)=

### Advanced Settings

![高级设置部分](../images/v4/Pumps/dash_settings_advanced.png)

**蓝牙配对：**  通过蓝牙将 Pod 与手机绑定（bonding）。只有在 Pod 无法保持稳定连接时才尝试使用，例如在 Android 15 上（参见 [Omnipod DASH 在 AAPS 中的已知限制和问题](#omnipod-dash-constraints)）。开启后，手机会显示配对请求，您必须接受。如果 Pod 连接正常，请保持关闭。在低于 Android 15 的系统上它不起作用。默认关闭。

## 胰岛素和输注导管使用时间

主界面上的[状态行](#screens-sensor-level-battery)显示胰岛素和输注导管的使用时间。对于 Omnipod，这些功能的工作方式与有管路的泵略有不同：输注导管这一行叫作**贴片泵**。

每次激活 Pod 时，**AAPS** 都会自动记录一次输注导管更换和一次胰岛素更换。这样每次更换 Pod 后，**贴片泵**和**胰岛素**的使用时间都会重置为零。您不需要自己用**充盈/填充**来记录它们。这是因为 Pod 在贴附的位置直接把输注导管插入皮肤：Omnipod 没有输注管。

不会报告**泵电池**使用时间：电池和胰岛素储药器都内置在每个 Pod 中，而且电池的寿命总是比 Pod 本身更长（最长 80 小时）。

![展开的 Omnipod DASH 状态面板：贴片泵和胰岛素使用时间，没有泵电池一行](../images/v4/Pumps/dash_status_panel.png)

### Level

**胰岛素储药量**

显示的胰岛素量是 Pod 报告的量。不过，Pod 只有在储药器余量低于 50 单位时才报告实际余量。在此之前，显示*剩余超过 50 U*。报告的量并不准确：当 Pod 报告“空”时，大多数情况下储药器中仍剩有几个单位的胰岛素。

DASH 泵界面按以下方式显示余量：

  * **剩余超过 50 U** - Pod 报告储药器中有超过 50 单位。
  * **低于 50 单位** - Pod 报告的储药器中剩余胰岛素的准确量。

补充说明：
  * **SMS** - 在短信回复中返回该值，超过 50 单位时返回 50+U。
  * **Nightscout** - Uploads 50 units with the label *50+ U* when over 50 units: Nightscout shows *50+ U*. Apps that only read the number show 50.

(omnipod-dash-troubleshooting)=

## 故障排除

本节介绍在 AAPS 中使用 Omnipod DASH 时常见的已知问题及解决方法。文档中还有[常规故障排除](../GettingHelp/GeneralTroubleshooting.md)一节，也请阅读，因为其中的内容也涉及一些 Pod 问题。

---

(omnipod-dash-bluetooth-related-issues)=

## 蓝牙相关问题

关于蓝牙连接、泵/Pod 掉线以及激活和连接方面的已知问题，请参见[蓝牙故障排除](../GettingHelp/BluetoothTroubleshooting.md)

---

(omnipod-dash-delivery-suspended)=

### Delivery suspended

  - DASH 泵界面上没有**暂停**按钮。如需暂时停止胰岛素输注，请按主界面上的[闭环图标](#AapsScreens-loop-status)，选择**断开泵连接**以及您需要的时长。 **AAPS** 会在 Pod 上设置零 **TBR**，并保持您的 **IOB** 正确。参见[断开泵连接](#pumps-cannulas-disconnecting)。
  - 在执行**配置文件切换**时，DASH必须在设置新的基础率**配置文件**前暂停胰岛素输注。若两条指令间通讯失败，输注可能保持暂停状态。当发生此情况时：
     - 胰岛素输注将完全停止，包括基础率、超微大剂量(SMB)、手动大剂量等所有输注功能。
     - 系统可能显示某条指令未确认的通知（具体取决于通讯失败发生的时机）。
     - **AAPS**将每15分钟尝试设置新的基础率配置文件。
     - 若输注仍处于暂停状态（恢复输注失败），**AAPS**将每15分钟显示一次输注暂停的提醒通知。
     - 如果您想手动恢复输注，DASH 泵界面上会显示[**恢复输注**](#omnipod-dash-resuming-insulin-delivery)按钮。
     - 如果 **AAPS** 无法自行恢复输注（例如 Pod 无法连接、声音被静音等），Pod 会开始蜂鸣：3 分钟内每分钟蜂鸣 4 次；如果输注暂停超过 20 分钟，之后每 15 分钟重复一次。
  - 对于未确认的指令，请在 DASH 泵界面上按**刷新**来确认或否认它们。

*****注意：**听到 Pod 发出蜂鸣时，不要不看手机就认为输注会继续。输注可能仍处于暂停状态，***所以您必须检查！******

(omnipod-dash-resuming-insulin-delivery)=

#### Resuming Insulin Delivery

胰岛素输注暂停后，您需要让 Pod 恢复胰岛素输注。指令成功处理后，Pod 会按照您当前生效的基础率**配置文件**中当前时间的基础率，重新开始输注胰岛素。 Pod 会重新接受大剂量、**TBR** 和 **SMB** 的指令。

1. 打开 DASH 泵界面，检查 **Pod状态**字段是否显示**已暂停**。按**恢复输注**，让 Pod 恢复正常的胰岛素输注。

   ![Resume_1](../images/DASH_images/Resume/Resume_1.jpg)

2. 指令成功后，**Pod状态**字段显示**正在运行**，**恢复输注**按钮消失。

   如果指令失败，**AAPS** 会显示一个以*恢复输注失败*开头的警告对话框。按**刷新**，然后再试一次。

   ![“恢复输注失败”警告](../images/v4/Pumps/dash_resume_failed.png)

---
(omnipod-dash-pod-failures)=

### Pod Failures

- Pod 偶尔会因各种问题而失效，包括 Pod 本身的硬件问题。
- 最好不要向 Insulet 提出支持或更换申请，因为 AAPS 不是经过批准的 Pod 使用方式。
- 故障代码列表可[**在此查阅**](https://github.com/openaps/openomni/wiki/Fault-event-codes)以帮助判断故障原因。

Pod 失效时，会停止输注胰岛素并持续蜂鸣。 **AAPS** 会在主界面上显示一条通知，其中包括故障代码和名称以及 *参考:* 代码，例如 *Pod 故障: 020 ALARM_OCCLUDED*。按**关闭**关闭通知。这不会停止 Pod 的蜂鸣。

![Pod 故障通知](../images/v4/Pumps/dash_pod_fault_notification.png)

在 DASH 泵界面上，**Pod状态**字段显示 **ALARM**，**错误**字段显示 Pod 故障，**PDM 通知**字段对其进行说明，例如*检测到堵塞。胰岛素输注已停止。请立即更换 Pod。检查您的血糖*。

![Pod 故障后的 DASH 泵界面](../images/v4/Pumps/dash_pump_screen_pod_fault.png)

已失效的 Pod 不能再使用。请检查您的血糖，然后[停用该 Pod](#omnipod-dash-deactivate-pod)，并激活一个新的 Pod。

---
### 预防 49 号 Pod 故障

该故障与某条指令执行时 Pod 状态不正确，或与胰岛素输注指令执行出错有关。此时驱动程序和 Pod 对实际状态的判断不一致。出于内置的安全机制，Pod 随后会报出不可恢复的 49 号错误代码（0x31），最终变成所谓的“尖叫器”（screamer）：一种持续、恼人的长鸣，只能在 Pod 背面相应的位置扎一个孔才能停止。 “49 号 Pod 故障”的确切原因通常很难查明。这种情况可能发生在应用崩溃后、运行开发版本时或重新安装后。

---

### 泵无法连接警报

如果在预设的时间内无法与 Pod 建立通讯，将发出“泵无法连接”警报。要配置泵无法连接警报，请按主界面右上角的**设置**（齿轮）图标，然后选择**本地警报** ➜ **泵无法连接阈值**。建议将警报阈值设置为**120**分钟后触发。

---
(omnipod-dash-export-import)=
### 导出和导入设置

导出 **AAPS** 设置后，您可以恢复所有设置和目标（Objectives），例如在重新安装 **AAPS** 之后或在新手机上。**请在每次激活 Pod 后立即导出设置**，并把文件复制到手机以外的安全位置（例如 Google Drive），这样当前活动的 Pod 也能被恢复。参见[创建和恢复备份](#ExportImportSettings-Settings-Export)。

```{admonition} Importing settings can end your active Pod
:class: warning
在已经运行该 Pod 的手机上，请不要勾选 **同时替换泵设置**：Pod 使用周期会被保留，只导入其他设置。只有在新手机上，并且使用的是在您现在佩戴的 Pod 使用期间导出的文件时，才勾选它。参见[无管路泵](#ExportImportSettings-tubeless-pumps)。
```

如果导入的设置中包含一个已不再活动的 Pod，请参见下一节。

---
### 导入包含已停用 Pod 状态的设置

导入包含已停用 Pod 数据的设置时，AAPS 会尝试连接该 Pod，这显然会失败。这种情况下，您无法激活新的 Pod。

要移除旧的 Pod 使用周期：
1. 在 DASH 泵界面上，按**停用Pod**。停用很可能会失败。
2. 失败后，按**丢弃Pod**并确认（参见[丢弃 Pod](#omnipod-dash-discard-pod)）。
3. 旧 Pod 被移除后，您就可以激活新的 Pod。

### Generic error: java.lang.IllegalStateException: Trying to set a Bluetooth Address to ***, but it is already set to ***.

如果您在尝试初始化新 Pod 时收到此错误，原因是 **AAPS** 的配置中仍保存着旧 Pod 的设置，所以操作失败。

![omnipod_address_in_use](../images/DASH_images/Errors/omnipod_address_in_use.png)

这可能发生在您从备份恢复之后，或 Pod 停用失败时。

要解决这个问题，请按**取消**退出激活。在 DASH 泵界面上，如果显示了**丢弃Pod**，请按它。否则按**停用Pod**，停用失败后再按**丢弃Pod**（参见[丢弃 Pod](#omnipod-dash-discard-pod)）。

现在您应该可以激活新的 Pod 了。

---
### Reinstalling AAPS

卸载 **AAPS** 时，您会丢失所有设置、目标（Objectives）和当前的 Pod 使用周期。**为了能够恢复它们，请确保您有一个最近导出的设置文件！**

在 Pod 使用期间，请使用在当前 Pod 使用周期内导出的文件（参见[导出和导入设置](#omnipod-dash-export-import)）。

1. 导出您的设置，并把副本保存在安全的地方（例如 Google Drive）。
2. 卸载**AAPS**并重启您的手机。
3. 安装新版本的**AAPS**。
4. 导入您的设置文件。
5. 请核对所有首选项（可选择重新导入设置文件）。
6. 激活新的 Pod。
7. 操作完成后：请导出当前设置文件。

---
### Updating AAPS to a newer version

多数情况下无需卸载旧版本。您可直接安装新版本进行"就地升级"。在 Pod 使用期间也可以这样做。

1. 请导出您的设置文件。
2. 安装新版**AAPS**。
3. 请确认安装是否成功
4. 恢复该 Pod 的输注（RESUME），或激活新的 Pod。
5. 操作完成后：请导出当前设置文件。

---
### Omnipod driver alerts

Omnipod Dash 驱动程序会在**主界面**上显示各种特有的警报，其中大多数只是提示信息，可以关闭；有些则需要用户进行操作，以解决引发警报的原因。

以下是您可能会遇到的主要警报摘要：

- *Pod 故障: XXX 名称*，后面跟着*参考: ...*：Pod 已失效，并已停止输注胰岛素。请更换 Pod。参见 [Pod 故障](#omnipod-dash-pod-failures)。
- *没有活动的 Pod*：没有找到 Pod 使用周期。在您激活新的 Pod 之前，此通知会反复出现。激活 Pod 后，它会自动消失。
- *胰岛素输注已暂停*：Pod 已暂停胰岛素输注。参见[恢复胰岛素输注](#omnipod-dash-resuming-insulin-delivery)。
- *设置基础率配置文件可能已失败。输注可能已暂停！输注可能已暂停！请在泵屏幕上手动刷新 Pod 状态，并在需要时恢复输注。* 在 Pod 上设置基础率**配置文件**可能已失败。在 DASH 泵界面上按**刷新**，如果显示了**恢复输注**，请按它。
- *无法确认 SMB（X U）是否成功。请刷新 Pod 状态以确认或否认该命令。* **AAPS** 无法确认 **SMB** 是否已输注。在 DASH 泵界面上按**刷新**，并检查**上次大剂量**字段。
- *大剂量输注状态不确定。请刷新 Pod 状态以确认或否认。* 普通大剂量也一样：在 DASH 泵界面上按**刷新**。
- *Pod 上的时区与手机上的时区不同。基础率不正确。请切换配置文件以解决问题* 请参见 [Omnipod DASH 在 AAPS 中的已知限制和问题](#omnipod-dash-constraints)中关于夏令时和时区的说明。

(omnipod-dash-where-to-get-help-for-dash)=

## 获取帮助途径

DASH系统的所有开发工作均由社区**志愿者**无偿完成；在请求协助前，请谨记以下准则：

-  **第0级：**查阅本文档相关章节，确保您已理解遇到问题的功能模块的正确运作方式。
-  **第1级：**若参照本文档仍无法解决问题，请通过[此邀请链接](https://discord.gg/4fQUWHZ4Mw)加入**Discord**平台的*#AAPS*频道寻求帮助。您也可以在许多 Facebook 群组和其他群组中提问（参见[**获取帮助**](../GettingHelp/WhereCanIGetHelp.md)）
-  **第 2 级：**在 [Issues](https://github.com/nightscout/AndroidAPS/issues) 中搜索已有的问题，看看您的问题是否已经有人报告过。如果已经存在，请确认、评论或补充关于您的问题的信息。如果没有，请创建一个[新问题](https://github.com/nightscout/AndroidAPS/issues)并附上[您的日志文件](../GettingHelp/AccessingLogFiles.md)。
-  **请保持耐心——我们社区成员多为热心志愿者，问题的解决往往需要用户和开发者双方投入时间与耐心。**

请求帮助时，请准备好以下信息，以便社区成员帮助您解决具体的问题：
- Android 手机的品牌和型号
- Android 系统版本（例如 15 或 16）
  - 您最近是否升级了 Android 系统版本？
- 您正在使用的 **AAPS** 版本
- 用简单的语言描述您遇到的问题，并考虑以下几点
   - 之前它是否正常工作？
   - 它什么时候正常工作，什么时候不正常？
   - 您是否更改过配置或配置文件设置？
   - 您是否配对了新的蓝牙设备？
   - 您是否升级或安装过新的应用？
   - 它在停止工作之前正常工作了多长时间？
