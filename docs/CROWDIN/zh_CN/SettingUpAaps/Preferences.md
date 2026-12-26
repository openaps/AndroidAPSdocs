# 设置

在 **AAPS** v4 中，首选项位于 **设置** 界面。有三种方法可以打开它们，详见[修改 AAPS 配置](../SettingUpAaps/ChangeAapsConfiguration.md)：

1. 点击主界面右上角的 **设置**（齿轮）图标：显示所有设置，按可展开的部分分组。
2. 在 **配置** 中，点击已启用插件下方的“**设置**”：只显示该插件的设置。
3. 使用主界面顶部的 **搜索栏**：只需输入您要找的文字的一部分。它可以找到单个设置（甚至是设置界面中看不到的设置）、对话框和文档。

![搜索 "target" 的结果](../images/preferences/settings_search.png)

- 点击 **部分** 可以展开或收起它。您看到哪些部分，取决于您启用的插件和[简单模式](#preferences-simple-mode)。

![带有可展开部分的“设置”界面](../images/v4/Configuration/settings_overview.png)

```{contents}
:backlinks: entry
:depth: 2
```

(Preferences-general)=
## 常规

![设置 > 一般](../images/preferences/settings_general.png)

**单位**

- 根据您的习惯，把单位设置为 mmol/L 或 mg/dL。

**语言**

- 默认情况下，**AAPS** 跟随手机的语言（推荐）。

- 如果您希望 **AAPS** 使用与手机不同的语言，请在这里选择。在 Android 13 及更新版本上，**AAPS** 会把它注册为 Android 中自己的应用语言，因此它的所有界面、主界面、小部件以及数字的写法都会跟随这个语言。
- 这个设置始终叫做 **Language**（语言），每种语言都以它自己的名称列出（例如 *Deutsch*、*Français* 或 *Polski*）。这样，即使 **AAPS** 被设置成您看不懂的语言，您也能再次找到自己的语言。

- 更改语言后，**AAPS** 的文字会立即切换为新语言。如果有些文字仍然显示旧语言，请重新启动 **AAPS**。
- 在 Android 12 上不显示此设置：**AAPS** 始终使用手机的语言。
- 该设置在[简单模式](#preferences-simple-mode)下被隐藏。

(preferences-simple-mode)= **简单模式**

**简单模式**在首次安装**AAPS**时默认启用。在**简单模式**下，大量设置项将被隐藏，首选项将替换为预设值。当您熟悉**AAPS**界面及设置后，应关闭简单模式。

While Simple mode hides something in a settings list, a banner at the top of the list says "*Simple mode is on, so some settings are hidden*". Tap the banner to go to the switch in **General**.

**胰岛素浓度支持**

- 启用对不同胰岛素浓度（U50、U200 等）的支持。只有当您真的使用 U100 以外的浓度时才启用此功能，并请仔细阅读警告。
- 该设置在[简单模式](#preferences-simple-mode)下被隐藏。

**保持屏幕常亮**

- 强制 Android 让屏幕一直保持常亮。这对于演示等场景很有用但它会消耗大量电池电量。因此，建议将手机连接到充电线。

**实例名称**

- 使用这部手机的人的名字。它在报告和同步中用来区分这个 **AAPS** 实例，例如您家里有两个 1 型糖尿病儿童都在使用 **AAPS**。
- 用于导出的设置文件的文件名中。
- 显示于[双表盘](../WearOS/WearOsSmartwatch.md)界面。

(Preferences-skin)=
### 皮肤

**AAPS** 3.x 中的皮肤选择（Original、Low resolution、Large display 等）在 **AAPS** 4 中已不再存在。新界面会自动适应您的屏幕，配色方案可以在[外观](#preferences-appearance)中更改。

(preferences-appearance)=
## 外观

![设置 > 外观](../images/preferences/settings_appearance.png)

(Preferences-range-for-visualization)=
### 可视化范围

选择 **AAPS** 主界面和智能手表上血糖图的高值标记和低值标记。这只是可视化，不是你的血糖目标范围。例如：70 - 180 mg/dL 或 3.9 - 10 mmol/L

(Preferences-show-notes-field-in-treatments-dialogs)=
### 在对话框中显示备注

允许您为自己的治疗方案（大剂量向导、碳水、胰岛素...）添加简短的文本备注。

该设置在[简单模式](#preferences-simple-mode)下被隐藏。

### App颜色主题

可以选择浅色主题、深色主题，或跟随手机的系统设置。

(Preferences-protection)=
## 保护（Protection）

![设置 > 保护](../images/preferences/settings_protection.png)

无论您选择哪种保护（自定义密码、PIN 码或生物识别），提示框也接受您的 **主密码**。如果您忘记了自定义密码或 PIN 码，请改为输入主密码。

从未输入过的自定义密码或 PIN 码等于没有保护：**AAPS** 不会要求输入它。

(Preferences-master-password)=
### 主密码

必须设置主密码才能[导出设置](../Maintenance/ExportImportSettings.md)，因为从版本2.7开始，设置是加密的。

如果您忘记了主密码，请参阅[如何重置主密码？](#FAQ-reset-master-password)

**生物识别保护功能可能在一加手机上无法正常工作。这是一些一加手机上已知的问题。**

![设置主密码](../images/preferences/master_password_dialog.png)

(Preferences-settings-protection)=
### 设置保护

- 使用密码或手机的生物识别身份验证（例如，[孩子正在使用**AAPS**](../RemoteFeatures/RemoteMonitoring.md)）来保护你的设置。如果启用此功能，每次打开任何与设置相关的界面时，都会要求您进行身份验证。

- 此时管理界面（**配置文件**、**胰岛素设置**、**临时目标**、**快速向导**）会以 **只读** 方式打开。您仍然可以激活或使用某个条目，但在解锁设置之前，添加、编辑、克隆和删除功能是隐藏的。请参阅[设置保护现在也会锁定管理界面](#v4changes-read-only-management)。

- 如果您只想用主密码保护[导出的设置](../Maintenance/ExportImportSettings.md)，而编辑设置时使用另一个密码，请使用自定义密码。

- 如果使用自定义密码，请点击“设置密码”这一行，按照[上面](#Preferences-master-password)的说明设置主密码。

### 应用保护

如果应用受到保护，您必须输入密码或使用手机的生物识别验证才能打开 **AAPS**；在[保护超时](#Preferences-password-and-pin-retention)之后回到应用时，也需要再次验证。在您完成验证之前，屏幕会一直被遮住：提示框后面的血糖、IOB 和图表都无法看到。

如果您取消提示或验证失败，**AAPS** 会显示 *授权失败* 并关闭它的界面。如果它之前已经成功打开过，它仍然会在后台运行。

### 大剂量安全验证

- 如果**AAPS**由小孩使用，并且你通过[短信输注大剂量](../RemoteFeatures/SMSCommands.md)，大剂量安全验证可能很有用。

- 只有设置了 **设置保护**（第 2 级）后，才能选择 **大剂量安全验证**。

- 在下面的例子中，大剂量安全验证使用 **主密码**：在打开 **胰岛素** 等治疗对话框之前，**AAPS** 会要求输入主密码。选择 **生物识别** 时，如果生物识别验证无法使用，您可以改为输入主密码。

![要求输入主密码的身份验证提示](../images/preferences/bolus_protection_prompt.png)

(Preferences-password-and-pin-retention)=
### 密码和PIN保留时间

**保护超时** 定义了在您成功输入密码后，设置或大剂量功能保持解锁的时间（以秒为单位）。

## 治疗安全

![设置 > 安全性](../images/preferences/settings_safety.png)

(preferences-patient-type)=
### 病人年龄

- 安全限制是根据你在这里选择的年龄来设置的。
- 如果你开始触及这些硬性限制（比如最大剂量），那就是时候更进一步了。
- 选择高于实际年龄的设置是不好的做法，因为在胰岛素对话框中输入错误的值时（例如漏掉了小数点），可能会导致过量输注。
- 要了解这些硬性安全限制的具体数值，请在[此页面](../DailyLifeWithAaps/KeyAapsFeatures.md)上按您正在使用的算法来找。

(Preferences-maximum-bolus)=
### 最大大剂量限制

- 定义**AAPS**一次输注所允许的最大胰岛素量（以胰岛素单位计算）。
- 此设置作为安全限制存在，以防止因意外输入或用户错误而注入大量胰岛素。
- 建议将此设置为一个合理的数值，该数值大致对应于您一餐或校正剂量所需的最大胰岛素量。
- 此限制也适用于大剂量计算器的结果。

### 最大允许碳水

- 定义**AAPS**大剂量计算器计算结果所允许覆盖的最大碳水化合物量（以克计算）。
- 此设置作为安全限制存在，以防止因意外输入或用户错误而注入大量胰岛素。
- 建议将其设置为一个合理的量，大致对应于你一顿饭可能摄入的最大碳水化合物量。

## 血糖来源

您所选的[血糖来源](#Config-Builder-bg-source)的设置会显示为单独的一个部分。例如使用 **xDrip+ 血糖** 时：

![设置 > xDrip+ 血糖](../images/preferences/settings_xdrip.png)

- **记录传感器更换**：植入传感器时，自动创建一条传感器更换的治疗事件。

## 主界面

在 **AAPS** 3.x 中，这些设置归在“Overview”（概览）部分。在 **AAPS** 4 中，它们直接在所属的主界面元素上进行配置。

(Preferences-buttons)=
### 快速启动器按钮

定义主界面上显示哪些操作按钮：点击主界面底部中间的小 **齿轮**（“配置快速启动器”），然后 **添加** 您想快速使用的操作（治疗、CGM 操作、护理记录条目等）。

![配置快速启动器](../images/preferences/quicklaunch_config.png)

(Preferences-quick-wizard)=
### 快速向导

为某些标准餐或零食创建自定义按钮，这些按钮会显示在主界面上。适用于经常吃的标准餐食。

对于每个按钮，你定义碳水化合物和计算大剂量的方法。然后，您定义按钮在哪个时间段显示在主界面上，每个时间段只能有一个按钮。如果当前时间不在指定的时间范围内，或者你的体内活性胰岛素（IOB）足以覆盖快速向导按钮中定义的碳水化合物，则按钮将不会显示。如果为不同的餐设置了不同的时间，主界面上会根据一天中的时间，始终显示合适的标准餐按钮。

要管理快速向导预设，请在主界面搜索栏中输入“QuickWizard”，然后打开 **快速向导 - 管理快速向导预设**。

如果你点击快速向导按钮，**AAPS**将根据当前比率计算并给出一个大剂量建议（参考血糖值和设置的活性胰岛素IOB）。

点OK确认之后才会按照建议进行输注。

(Preferences-default-temp-targets)=
### 默认临时目标

[临时目标（TT）](../DailyLifeWithAaps/TempTargets.md)允许你为特定的时间段更改血糖目标。设置默认TT时，你可以轻松地更改活动、即将进食等情况下的目标。

点击主界面上的 **目标范围**，打开 **临时目标** 界面。滑动浏览预设卡片（马上吃饭、活动、低血糖），在 **预设设置** 下更改每个预设的目标和持续时间。预设值为：

* 马上吃饭：目标 90 mg/dL / 5.0 mmol/L，持续时间 45 分钟
* 活动：目标 140 mg/dL / 7.8 mmol/L，持续时间 90 分钟
* 低血糖：目标 160 mg/dL / 8.9 mmol/L，持续时间 60 分钟

![临时目标预设](../images/preferences/temp_target_presets.png)

在这里了解如何[启用临时目标](#TempTargets-where-can-i-select-a-temp-target)。

### 充盈/填充标准胰岛素剂量

如果您想通过 **AAPS** 充盈管路或输注导管，可以使用主界面展开的状态面板中的 **充盈/填充** 按钮。

三个充盈按钮的默认剂量可以在 **充盈/填充** 设置中定义，具体取决于您的导管长度。在主界面搜索栏中输入“prime”即可打开这些设置。

![充盈/填充标准剂量](../images/preferences/settings_prime_fill.png)

(Preferences-status-lights)=
### 状态指示灯

状态指示灯为以下情况提供视觉警告：

- 探头使用时间
- 胰岛素使用时间（储药器使用天数）
- 储药器药量（单位）
- 管路使用时间
- 泵电池使用时间
- 泵电池电量（%）

如果超过警告阈值，数值将以黄色显示。如果超过临界阈值，数值将以红色显示。

要更改阈值，请展开主界面上的状态面板（状态行右侧的箭头），然后点击“状态”旁边的小 **设置** 图标：

![状态指示灯](../images/preferences/status_lights.png)

点击一个项目（**输注导管**、**胰岛素**、**传感器** 或 **泵电池**），打开它的警告阈值和临界阈值：

![输注导管的状态指示灯阈值](../images/preferences/status_lights_cannula.png)

最后一个选项允许您从Nightscout导入那些设置（如果在Nightscout中已定义）。更多信息请参阅[Nightscout文档](https://nightscout.github.io/nightscout/setup_variables/#age-pills)。

(Preferences-deliver-this-part-of-bolus-wizard-result)=
### 大剂量向导设置

在主界面搜索栏中输入“bolus”，打开 **大剂量向导** 设置：

![大剂量向导设置](../images/preferences/settings_bolus_wizard.png)

**大剂量百分比** 设置使用大剂量向导时，计算出的大剂量的[默认百分比](#AapsScreens-section-j)。

默认值为100%：不进行校正。即使在这里设置了不同的值，你每次使用大剂量向导时仍然可以更改它。如果这里设置为75%，并且你需要输注10U，大剂量向导将仅建议7.5单位的餐时大剂量。

在使用[SMB](#objectives-objective9)时，许多人不会输注所需胰岛素的100%，而只是其中的一部分（例如75%），并让SMB与UAM（无人值守用餐检测）完成其余部分。下面这些情况使用低于100%的值可能很有用：
* 对于消化缓慢的人：提前输送所有大剂量可能会导致低血糖，因为胰岛素的作用比消化快。
* 为**AAPS**自己处理**血糖升高**留下更多空间。在这两种情况下，如果认为合适，**AAPS**将通过SMB补偿缺失的部分大剂量。

**使用大剂量顾问**

启用后，如果您在高血糖时使用大剂量向导，会收到一条警告，询问您是否要先输注大剂量，等 **血糖** 回到目标范围后再进餐。

(Preferences-advanced-settings-overview)=
### 超级大剂量Superbolus

**AAPS** 3.x 中的超级大剂量（Superbolus）选项在 **AAPS** 4 中不再作为设置提供。

## 闭环（Loop）

现在要更改闭环模式，请参阅 [AAPS 界面 > 主界面 > 闭环状态](#AapsScreens-loop-status)。

(Preferences-minimal-request-change)=
### 开环模式最小调整值

在**开环**模式下，每次**AAPS**建议调整基础率，你都会收到通知。为了减少通知的数量，您可以使用[更宽的血糖目标范围](#profile-glucose-targets)，或者提高“**开环模式最小调整值**”设置的百分比。这定义了触发通知所需的相对变化量（如果建议的基础率变化低于这个值，AAPS会忽略掉，也就不会通知你）。

![设置 > 闭环](../images/preferences/settings_loop.png)

## 高级膳食助手（AMA）或超级微小大剂量（SMB）

根据您在[配置 > APS](../SettingUpAaps/ConfigBuilder.md) 中的设置，可以在两种算法之间选择：

- [高级膳食助手（OpenAPS AMA）](#Open-APS-features-advanced-meal-assist-ama) - 发布于2017年的算法
- [超级微小大剂量（OpenAPS SMB）](#Open-APS-features-super-micro-bolus-smb) - 推荐给初学者的最新算法

从 [**AAPS** 3.3 版本](#version3300)起，[动态 ISF](../DailyLifeWithAaps/DynamicISF.md) 功能已移入 OpenAPS SMB。

### OpenAPS AMA（高级膳食助手）

OpenAPS AMA的所有设置均在[AAPS关键功能>高级膳食助手（AMA）](#Open-APS-features-advanced-meal-assist-ama)中有专栏描述。

(Preferences-openaps-smb-settings)=
### OpenAPS SMB（超级微小大剂量）

OpenAPS SMB的所有设置均在[AAPS关键功能>超级微小大剂量（SMB）](#Open-APS-features-super-micro-bolus-smb)中有专栏描述。

您看到的设置列表取决于您在[目标](../SettingUpAaps/CompletingTheObjectives.md)中的进度和[简单模式](#preferences-simple-mode)。新安装时只显示 **启用动态灵敏度**。完成目标后，这一部分如下图所示：

![设置 > OpenAPS SMB，第一部分](../images/preferences/settings_openaps_smb_1.png)

![设置 > OpenAPS SMB，SMB 选项](../images/preferences/settings_openaps_smb_2.png)

![设置 > OpenAPS SMB，UAM 和所需碳水化合物](../images/preferences/settings_openaps_smb_3.png)

这一部分底部的 **高级设置** 包含通常不需要更改的值：

![设置 > OpenAPS SMB > 高级设置](../images/preferences/settings_openaps_smb_advanced.png)

![设置 > OpenAPS SMB > 高级设置（续）](../images/preferences/settings_openaps_smb_advanced_2.png)

## 碳水吸收率设置

![设置 > 食物吸收设置](../images/preferences/settings_absorption.png)

(Preferences-min_5m_carbimpact)=
### SMB 最小 5 分钟碳水影响（min_5m_carbimpact）

该设置在[简单模式](#preferences-simple-mode)下被隐藏。

该算法使用BGI（血糖影响）来确定[碳水化合物何时被吸收](../DailyLifeWithAaps/CobCalculation.md)。

有时，基于血糖反应无法动态计算出碳水化合物的吸收情况，**AAPS**会为你的碳水化合物插入一个默认衰减。基本上，它是一个故障保护机制。这个值只在两种情况下起效，一是**CGM**读数缺失时，二是运动“消耗了”本该由**AAPS**的COB来覆盖的血糖时。

简而言之：算法“知道”在当前剂量胰岛素等的影响下，你的血糖*应该*如何变化。每当血糖相对于预期出现正偏差时，就认为有一些碳水化合物被吸收/衰减。数值越大=吸收越多的碳水化合物。

The min_5m_carbimpact is the minimum effect of carbs on your BG, in mg/dL per 5 minutes (also when you use mmol/L). While you have COB, **AAPS** takes at least this much away from COB every 5 minutes, even when your BG does not show it.

To see what the value means in grams of carbs, divide it by your carb sensitivity and multiply by 12. The carb sensitivity is your ISF divided by your IC: it tells how much 1 g of carbs raises your BG. The result is the minimum amount of carbs that leaves COB per hour.

For example, with an ISF of 40 mg/dL per unit and an IC of 10 g per unit, 1 g of carbs raises BG by 4 mg/dL. A value of 8 then means that COB goes down by at least 8 ÷ 4 × 12 = 24 g per hour.

There are two settings, each with its own default. Both take values from 1 to 12:

- **SMB min 5m carbs impact**, default 8: used with the sensitivity plugin **Sensitivity Oref1**.
- **AMA min 5m carbs impact**, default 3: used with the other sensitivity plugins.

You do not need to change one of them by hand when you change the sensitivity plugin or the algorithm. The defaults were chosen by the developers of the algorithm as a failsafe. They are not clinically tested values. The source is [OpenAPS's preferences and safety settings documentation](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html?highlight=carbimpact#min-5m-carbimpact).

```{admonition} Be careful when you change this value
:class: warning
- A value that is **too high** brings COB to zero too early. The loop then gives less insulin, and your BG can stay high for some time.
- A value that is **too low** keeps COB for hours after the carbs are absorbed. The loop then gives insulin for carbs that are no longer there, which can cause hypoglycemia. This is the more dangerous side.

Change the value in small steps, and watch your COB and BG after meals for several days.
```

If COB often goes to zero too early, or if you often see the orange dots described below, check your IC and ISF first: see [Why does the algorithm not detect COB correctly?](#cob-calculation-why-not-detected). For a meal that is absorbed slowly, [extended carbs](../DailyLifeWithAaps/ExtendedCarbs.md) spread the carbs over several hours.

主界面上的 COB 图会在 COB 曲线顶部显示橙色圆点，表示正在使用 min_5m_carbimpact。

![COB图](../images/main/cob_graph_min_5m_carbimpact.png)

### 吸收截止时间

超过这个时间后，任何一餐都被认为已吸收完毕，剩余的碳水化合物会被截止。如果你经常吃高脂肪或高蛋白膳食，则需要增加膳食吸收时间。

### 高级设置 - Autosens 比率

![食物吸收高级设置](../images/preferences/settings_absorption_advanced.png)

- 定义最小和最大 [Autosens](#Open-APS-features-autosens) 比率。
- 通常，不应更改标准值（最大1.2，最小0.7）。

## 胰岛素泵

![设置 > 胰岛素泵](../images/preferences/settings_pump.png)

### 蓝牙看门狗

如有必要请激活蓝牙看门狗（例如，对于Dana泵）。如果无法连接到泵，它会把蓝牙关闭一秒钟。这可能对某些蓝牙协议栈会卡死的手机有帮助。

## 泵设置

这里的选项取决于您在[配置 > 胰岛素泵](#Config-Builder-pump)中选择的泵驱动程序。请按照[泵的相关说明](../Getting-Started/CompatiblePumps.md)配对和设置您的泵。

例如使用 **虚拟泵** 时，这一部分叫做 **虚拟泵设置**。 You choose the **Pump type** the virtual pump imitates. The pump status is always uploaded to Nightscout, so the switch "Upload pump status to NS" is gone:

![设置 > 虚拟泵设置](../images/preferences/settings_virtual_pump.png)

## Tidepool

在[Tidepool](../SettingUpAaps/Tidepool.md)页面上有更多信息。

(Preferences-nsclient)=
## NSClientV3

![设置 > NSClientV3](../images/preferences/settings_nsclient.png)

NSClient 插件（在配置菜单中显示为 **NSClientV3**）把您的数据与 Nightscout 同步。它使用 Nightscout API v3。

```{admonition} Data uploaders
:class: warning

使用 NSClientV3 时，所有上传器都必须使用 Nightscout API v3。如果其他上传器（例如您的 CGM 应用）不兼容 API v3，请**让 AAPS 上传所有数据**（血糖、治疗等）到 Nightscout，并禁用那个上传器。
```

- 设置您的*Nightscout网址*（例如<https://yoursitename.yourplatform.dom>）。
- **确保网址末尾没有 /api/v1/。**
- 在 Nightscout 中创建一个*[管理员令牌](https://nightscout.github.io/nightscout/security/#create-a-token)*（使用 V3 API 需要 [Nightscout 15](https://nightscout.github.io/update/update/)，而 **AAPS** 4.0.2 需要 Nightscout 15.0.9 或更高版本），并将其输入到 **Nightscout 访问令牌**中（不是您的 API 密钥！）。在 **AAPSClient** 上，您也可以扫描主手机的二维码，这样会为客户端设置一个它自己的令牌。用 PIN 码配对的客户端，在配对后会从主手机获得自己的令牌。请参阅[客户端自己的 Nightscout 令牌](#client-master-control-own-token)。
- 如果您在目标1中遇到了问题，请仔细检查此处是否有拼写错误。

(Preferences-nsclient-synchronization)=
### 同步

从 **AAPS** 4.0.2 起，没有同步设置。 **AAPS** 把所有数据上传到 Nightscout，并且只从中接收血糖（当 Nightscout 是您的血糖来源时）、食物列表以及**完全同步**的数据。请参阅[主机从 Nightscout 接收什么](#client-master-control-hardened-mode)。

websocket 会保持与 Nightscout 的连接，因此数据和命令会立即到达。 **AAPSClient** 始终使用 websocket。主手机仅在**允许客户端控制**开启或 Nightscout 是其血糖来源时使用 websocket；否则它每 5 分钟检查一次 Nightscout。

### 警报选项

![警报选项](../images/preferences/settings_nsclient_alarms.png)

- “警报选项”允许您选择要通过该应用程序使用的Nightscout警报。当Nightscout警报触发时，**AAPS**将会发出警报。
- 为了使警报响起，您需要在您的[Nightscout变量](https://nightscout.github.io/nightscout/setup_variables/#alarms)中设置紧急高血糖、高血糖、低血糖和紧急低血糖警报值。
- 它们只在您与 Nightscout 保持连接时才有效，主要供家长/照护者使用。
- 在主手机上，只有**允许客户端控制**开启或 Nightscout 是血糖来源时，它们才有效，因为只有这样手机才会保持 websocket 连接。
- 如果您的手机上有 **CGM** 来源（例如 xDrip 或 BYODA），请使用这些应用的警报，而不是 Nightscout 警报。
- NS 通知会把 Nightscout 的[通告](https://nightscout.github.io/nightscout/discover/#announcement)显示在 **AAPS** 的通知中。
- Nightscout alarms and announcements arrive through the websocket connection. On a main phone they only work while **Allow client control** is on or Nightscout is the BG source; otherwise a note under both switches says so.
- 当一段时间没有从Nightscout接收到数据时，您可以更改数据超时警报和紧急数据超时警报的阈值。

### 远程控制

**允许客户端控制**允许已配对的 **AAPSClient** 手机向此手机发送命令。它默认关闭，在简单模式下也是如此。**管理 → 已授权的客户端**的顶部也有同一个开关，您可以在那里管理已配对的客户端。它开启时，手机会保持与 Nightscout 的 websocket 连接，耗电量会略有增加。 **AAPSClient** 上不显示该开关。请参阅专门的[主机 ↔ 客户端控制](../RemoteFeatures/ClientMasterControl.md)页面。

### 连接设置

![NSClient 连接设置](../images/preferences/settings_nsclient_connection.png)

- 连接设置定义了何时启用与Nightscout的连接。
- 将Nightscout上传限制为仅通过Wi-Fi进行，甚至限制为特定的Wi-Fi SSID。
- 如果您只想使用特定的Wi-Fi网络，可以输入其Wi-Fi SSID。
- 多个SSID可以用分号分隔。
- 要在字段中删除所有SSID，请输入一个空格。

(Preferences-advanced-settings-nsclient)=
### 高级设置（NSClientV3）

![NSClient 高级设置](../images/preferences/settings_nsclient_advanced.png)

高级设置中的选项都是一看就能明白。

## SMS短信通讯器

有关更多信息，请访问专门的[短信指令](../RemoteFeatures/SMSCommands.md)页面。

(preferences-wear)=
## 手表

在[配置 > 通讯](#Config-Builder-wear)中启用 **手表** 插件后，会显示这一部分。更多信息请参阅专门的[Wear OS 智能手表](../WearOS/WearOsSmartwatch.md)页面和[通过您的 Wear OS 智能手表操作 AAPS](../RemoteFeatures/RemoteControlWearOS.md)页面。

![设置 > 手表](../images/preferences/settings_wear.png)

- **穿戴控制**：允许从手表发送治疗和其他操作。如果不启用，手表只显示数据：手机会拒绝来自手表的任何命令；点击本来会打开控制界面的小工具时，手表上会改为打开 **AAPS** 菜单。

**Wear 向导设置** 定义手表上大剂量向导的结果包含哪些计算。在手表上您只输入碳水化合物；这些开关代替了您在手机上的大剂量向导中所做的选择：

- **向导中包含血糖值**：加入针对当前血糖与目标之间差值的校正。
- **向导中包含临时目标**：在这个校正中使用正在运行的临时目标，而不是配置文件中的目标。
- **向导中包含趋势**：考虑当前的血糖趋势。
- **向导中包含COB**：为仍在体内的碳水化合物加上胰岛素。
- **向导中包含 IOB**：减去仍在体内的胰岛素。

![设置 > 手表 > Wear 向导设置](../images/preferences/settings_wear_wear_wizard.png)

**自定义表盘设置** 中包含 **授权自定义表盘**。自定义表盘文件中可以包含一些手表设置的值。开启此开关时，加载这样的表盘可以更改手表上的这些设置；关闭时，表盘会被加载，但设置保持不变：

![设置 > 手表 > 自定义表盘设置](../images/preferences/settings_wear_custom_watchface.png)

**常规设置** 中包含 **SMB 输注时通知**，每次输注 SMB 时都会在手表上收到一条通知：

![设置 > 手表 > 常规设置](../images/preferences/settings_wear_general.png)

## Autotune

在[配置 > 一般](#Config-Builder-autotune)中启用 **Autotune** 插件后，会显示这一部分。这些设置在专门的 [Autotune](../AdvancedOptions/Autotune.md) 页面中有说明。

![设置 > Autotune](../images/preferences/settings_autotune.png)

## 自动化

![设置 > 自动化](../images/preferences/settings_automation.png)

选择要使用的定位服务：

- 使用被动位置：只有当其他应用请求时，**AAPS**才会获取位置信息。
- 使用网络位置：您的Wi-Fi位置
- 使用GPS位置（注意！可能会导致电池电量飞降！）

## 本地警报

![设置 > 本地警报](../images/preferences/settings_local_alerts.png)

设置一看就能明白。

**覆盖勿扰模式**（默认开启）：即使手机处于静音或勿扰模式，**AAPS** 的警报也会响起。如果 **AAPS** 应该遵守这些模式，请关闭它：这时警报不会响，在勿扰模式下手机和手表上只会振动。在勿扰模式期间收到的闭环建议会无声显示。

警报响起时，警报界面提供 **静音 5 分钟**、**静音警报**（界面保持打开，您可以阅读消息）和 **静音并关闭**。在通知栏中滑走警报通知，会使警报静音。之后打开 **AAPS** 时，您没有回应的警报会再次显示。

(preferences-alarm-sound-volume-vibration)=
### 警报声音、音量和振动

- **声音**：**AAPS** 的警报声音是内置的，不能更改。
- **音量**：**AAPS** 没有自己的音量设置。开启 **覆盖勿扰模式** 时，警报跟随手机的闹钟音量。关闭时，警报跟随通知音量。
- **逐步提高通知音量**（默认开启）：警报开始时声音很小，然后逐渐变大。关闭它，警报会立即以最大音量响起。
- **振动**：在手机设置中，进入 **应用** > **AAPS** > **通知**。第一次警报之后，那里会出现 **AAPS 警报** 列表。点击一个警报，打开或关闭它的 **振动**。请保持这些警报为开启状态。

![手机通知设置中的 AAPS 警报](../images/preferences/settings_alarm_channels.png) ![一个 AAPS 警报的振动设置](../images/preferences/settings_alarm_channel.png)

- 血糖警报（高、低、无数据）来自您的 CGM 应用或 Nightscout：请在那里设置它们的声音和振动。

(preferences-maintenance-settings)=
## 维护设置

![设置 > 维护](../images/preferences/settings_maintenance.png)

**邮件接收地址**：日志的标准接收地址为<logs@aaps.app>。

**要发送的日志数**：发送日志时附上多少个最新的日志文件。

**数据选择**

![数据选择](../images/preferences/settings_data_choices.png)

您可以通过向开发者发送崩溃报告来帮助**AAPS**进一步发展。

**无人值守设置导出**<br/> 启用此功能后，您将允许**AAPS**自动执行设置导出操作，无需用户手动干预。为此，主密码会在下一次手动导出时 安全地存储在您的手机上（仅存储在手机上）。存储的密码将有效期长达4周。 4周后，您将收到密码即将到期的通知。在为期 1 周的宽限期内，您可以通过从维护菜单 手动导出设置来刷新密码。

1 周的宽限期过后，存储的密码将过期，任何自动设置导出都将中止，并通知用户，要求 重新输入密码。[（**自动设置导出**）](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export)会被记录到 “治疗”下的 **AAPS** “护理记录”和“用户条目”列表中。

启用此功能后，需立即执行一次手动设置导出操作。此时系统将要求您输入密码，**AAPS**会加密存储该密码以实现后续自动导出。

### 日志文件

AAPS 会保存日志，用于故障排除。

请不要禁用此功能：出现问题时，它有助于找到原因。

如果您需要把日志发送给开发者，请在邮件中准确地描述问题。最好只在有人要求时才发送日志，例如在 [GitHub 中提交问题报告](https://github.com/nightscout/AndroidAPS/issues)之后。

您可以在手机存储 -> Android -> data -> info.nightscout.androidaps -> files 中找到 AAPS 日志。

日志处理（日志设置、发送和删除日志）和文件管理位于 **维护** 界面，从主界面左上角的 **菜单**（☰）打开：

![维护界面](../images/preferences/maintenance_file_management.png)

(preferences-maintenance-logdirectory)=

### 设置本地 AAPS 目录

**维护** 界面还包含 **AAPS目录**。此设置允许用户在手机上选择一个目录，供**AAPS**存储首选项、日志及其他文件。选择目录后，它的路径（例如 `Documents/AAPS`）会显示在 **AAPS目录** 下方，这样您随时都能看到文件保存在哪里。

强烈建议使用手机存储根目录下的一个目录。默认值为 AAPS。

![本地目录位置](../images/preferences/maintenance_settings_directory.png)

如果您选择了 AAPS 的子目录，会看到一条错误信息。点击“OK”并重试，选择正确的目录（上一级目录）。除非您清楚地知道自己在做什么，否则不要选择“DISMISS”。

![本地目录位置](../images/preferences/maintenance_settings_wrongdirectory.png)

Android 可能会在不提示的情况下收回目录权限，例如在您重新安装 **AAPS** 或清除它的存储之后。发生这种情况时，**AAPS** 会显示一条常驻通知 **对 AAPS 目录的访问权限已丢失**，在您回到这里重新选择目录之前，本地设置导出将无法工作。请尽快完成，否则手机上的备份将不再更新。

(preferences-maintenance-cloud)=

### 设置云目录

您可以把设置、日志和 CSV 数据导出到云服务。

1. 打开 **菜单**（☰），选择 **维护**，然后点击 **云目录**（在 **文件管理** 下）。

   ![维护菜单中的云目录](../images/preferences/maintenance_settings_cloud.png)

2. 在 **选择存储类型** 中，选择 **Google Drive**。

   ![选择存储类型对话框](../images/preferences/maintenance_cloud_select_storage.png)

3. 会打开一个 Google 登录页面。选择用来保存备份的 Google 账户（您可以使用一个[专用的 Google 账户](../UsefulLinks/DedicatedGoogleAccountForAaps.md)）。

   ![Google 登录页面：选择一个账户](../images/preferences/maintenance_cloud_google_account.png)

4. 确认账户正确，然后点击 **Continue**（继续），允许 **AAPS** 访问。如果您以前设置过云目录，页面会提示 **AAPS** 已经拥有部分访问权限。

   ![要求允许 AAPS 访问的 Google 页面，带有 Continue 按钮](../images/preferences/maintenance_cloud_google_access.png)

5. 回到 **AAPS** 后，主界面底部会出现 **云存储验证成功** 的消息：

   ![云存储验证成功的消息](../images/preferences/maintenance_cloud_auth_success.png)

   在 **维护** 菜单中，**云目录** 现在有一个绿点，**发送日志**、**导出设置**、**导入设置** 和 **导出用户条目到 Excel (csv)** 旁边的 **云** 按钮也可以使用了。

   ![已设置云存储的维护菜单：云按钮可以使用，云目录上有清除图标](../images/preferences/maintenance_settings_cloud_ready.png)

要停止导出到云端，请点击 **维护** 菜单中 **云目录** 一行末尾的 **✕**（**清除设置**）图标（设置云服务后才会显示），并确认 **清除云设置**。这会切换回本地存储，并清除授权。

## 开源人类项目（Open Humans）

您可通过向研究项目捐献数据来助力科研社区！详细信息在[Open Humans页面](../SupportingAaps/OpenHumans.md)上有描述。

在 **设置 → Open Humans** 中，您可以定义何时上传数据
- 仅在连接到Wi-Fi时
- 仅在充电时
