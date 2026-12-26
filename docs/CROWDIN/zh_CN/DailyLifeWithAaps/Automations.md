# 自动化

```{contents} In this page
:backlinks: entry
:depth: 2
```

## 什么是自动化（Automation）？

“**自动化**”是一项可以在 AAPS 中自动完成任务的功能。

自动化根据一个或多个条件（触发器）执行特定的动作。触发条件可包含血糖水平异常（偏高或偏低）、体内存在设定阈值的活性胰岛素（IOB）等非规律性事件；自动化还可以处理重复发生的事件，例如每天固定时间的进餐或运动，或者当用户位于某个 GPS 位置或 Wi-Fi SSID 区域的特定距离内时。该功能还支持按计划周期或每次Pod更换时自动执行AAPS设置备份。

自动化规则在**自动化**界面（**管理 → 自动化**）中创建和修改。每条规则由两个核心要素构成：

- 一个或多个启动动作的条件或"触发器"。

    例如：特定时间安排、系统事件或参数数值变化

- 需执行的一个或多个操作。

    例如警报、设置配置文件百分比，或在更换 Pod 时导出 AAPS 设置。


有多种自动化选项可供选择，建议用户在AAPS应用的自动化部分中详细研究这些选项。您也可以在 [**Facebook**](https://www.facebook.com/groups/AndroidAPSUsers) 和 [**Discord**](https://discord.gg/4fQUWHZ4Mw) 上的 AAPS 用户群组中搜索其他用户的自动化示例。

## 自动化如何帮助我们

1. **自动完成重复的任务：**无需用户操作，自动执行预先设定的动作。

1. **减少决策疲劳**：**自动化**的主要好处是减轻用户需要手动干预**AAPS**的负担。[研究](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6286423/#ref4)估计，1 型糖尿病患者平均每天需要额外做出 180 个决定。**自动化**可以减轻心理负担，让用户能够将精力投入到生活的其他方面。

1. **可能改善血糖控制**：例如，**自动化**可以确保在需要时始终设置**临时目标**，即使在忙碌或健忘的情况下也是如此。例如，如果一个患有糖尿病的孩子每周二上午 10 点和周四下午 2 点在学校有体育课，需要在运动前 30 分钟设置一个高的临时目标（TT），就可以通过**自动化**来启用这个**临时目标**。

1. **让 AAPS 可以高度个性化**：根据用户的喜好，在特定情况下更积极或更保守。例如，如果在半夜出现负**IOB**，表明当前**配置文件**可能过强，可以触发一段时间内的临时降低**配置文件**百分比。

下面的例子说明了如何通过**自动化**来省略某些步骤。

用户每天早上6点锻炼：他需要在锻炼前，即早上5点，手动在AAPS中设置“TT-活动”。

![不使用自动化的手动操作](../images/Automations/automation_concept_manual.png)

用户设置了一个**自动化**，在早上5点触发“TT-活动”，以确保他们的**血糖**和**IOB**在准备6点锻炼时处于最佳状态：

![由自动化完成的动作](../images/Automations/automation_concept_automated.png)

## 开始使用自动化前的关键考虑

1. 启用特定自动化功能前，建议确保已通过**AAPS**实现稳定的控制**血糖**。自动化功能不应作为基础率、**ISF**或**CR**参数设置欠佳的补偿手段（详见下文论述）。避免设置自动的**配置文件切换**来抵消_例如_由食物引起的**血糖**升高，这些情况最好通过其他方法（例如 SMB 等）处理。

1. 与所有技术一样，**持续葡萄糖监测系统（CGMs）**、**胰岛素泵**和手机都有可能出现故障：技术问题或传感器错误可能会中断**自动化操作**，这时可能需要进行手动干预。

1. **随着日常安排的变化，对自动化的需求也可能会改变**。在工作/学校/假期之间切换时，请在日历中设置提醒，以审查当前活跃的**自动化**（它们很容易激活和停用）。例如，当您去度假，不再需要为学校体育课或日常运动设置的自动化，或者需要调整时间时。

1. **自动化**可能会相互冲突，因此最好在安全环境中仔细审查任何新的**自动化**设置，并了解为什么**自动化**可能未按预期触发。

1. 如果使用 Autosens，请尽量使用**临时目标**，而不是**配置文件切换**。**临时目标**不会将 Autosens 重置为 0。**配置文件切换**会重置 Autosens。

1. 大多数**自动化**只应设置**有限的持续时间**，之后 **AAPS** 可以重新评估，并在需要且条件仍然满足时重复该**自动化**。例如，“启动 7.0 mmol/L 的临时目标，持续 30 分钟”，或者“启动 110% 的**配置文件**，持续 10 分钟”_并且_“启动 5.0 mmol/L 的临时目标，持续 10 分钟”。使用**自动化**创建永久更改（例如，更改为更强的配置文件百分比）可能会导致低血糖。

## 我什么时候可以开始使用自动化？

可以在**目标10**中开始使用**自动化**。

## 自动化在AAPS中的位置

在主界面底部导航栏中打开**管理**，然后选择**自动化**。

## 如何设置自动化？

要设置**自动化**，请在自动化界面上点击 **+** 按钮，创建一条“规则”：

![创建自动化](../images/Automations/automation_create.png)

* 为您的“规则”取一个标题（任务名称）；
* 点击**条件**下方的“**编辑**”。在**条件**界面中，选择触发器的组合方式（**而且**、**或**、**异或**），然后点击“**添加触发器**”：

![自动化条件](../images/Automations/automation_trigger_editor.png)

* 添加至少一个触发器：

![自动化触发器](../images/Automations/automation_triggers.png)

* 点击**操作**下方的“**添加**”，并选择一个动作：

![自动化动作](../images/Automations/automation_actions.png)

* 用**保存**按钮保存规则，并确保规则名称左侧的复选框已“勾选”，以激活该**自动化**：

![已激活的自动化](../images/Automations/automation_rule_activated.png)

要停用某条**自动化**规则，请取消勾选**自动化**名称左侧的复选框。下面的示例显示了一个已激活（“已勾选”）或已停用（“未勾选”）的**自动化**：

![开启和关闭的自动化规则](../images/Automations/automation_rule_activated_deactivated.png)


在设置**自动化**时，您可以首先通过激活“操作”下的“通知”选项来测试它。这会触发**AAPS**首先显示通知，而不是实际自动化操作。当您确认通知已在正确的时间/条件下触发后，可以更新**自动化**规则，将“通知”替换为“操作”。

![警报动作](../images/Automations/automation_alert_actions.png)

```{admonition} Important note
:class: note

**自动化**在闭环禁用时仍然有效！
```


## 何时检查规则

每当处理完一个新的血糖读数时，**AAPS** 都会检查所有**自动化**规则，因此规则会按照您的 CGM 的节奏进行评估，手机屏幕关闭时也是如此。当手机开始充电、网络或位置发生变化，以及蓝牙设备连接时，也会检查规则。同一时间只运行一次检查，因此动作需要较长时间的规则（例如泵命令）不会被执行两次。

## 安全限制

对**自动化**设置了安全限制：

* 由**自动化**设置的**临时目标**必须在 72 至 180 mg/dL（或 4 至 10 mmol/L）之间。
* **配置文件百分比**必须在 50% 至 130% 之间。
* 两次执行**自动化**之间（以及首次执行）有 5 分钟的时间限制。

## 正确使用负值

```{admonition} Warning
:class: warning

在**自动化**中选择负值时请小心
```

在**自动化**中，在“条件”里选择“负值”（例如“小于”）时必须小心。例如：

![比较运算符](../images/Automations/automation_comparison_operators.png)

**示例 1：**创建条件**“小于”**“-0.1mmol/L”（或“-2mg/dL”）将会：

当任何**严格小于**-0.1（-2）的数字时触发**自动化**。这包括-0.2、-0.3、-0.4（-4、-6、-8）等数字。请记住，-0.1（-2）本身**不**包括在此条件中。（条件“等于或小于 -0.1mmol/L（-2 mg/dL）”_会_包括 -0.1 mmol/L 或 -2 mg/dL。）

**示例 2：**创建条件“大于” -0.1mmol/L（-2mg/dL）将会：

对任何**大于** -0.1mmol/L（-2mg/dL）的数值触发**自动化**。这包括 0、0.2、0.4mmol/L（0、4、8mg/dL）等数值以及任何其他正数。

在选择这些条件和值时，必须仔细考虑**自动化**的确切意图。

(automations-automation-triggers)=
## 自动化触发器

![自动化触发器](../images/Automations/automation_triggers.png)

向下滚动可查看列表的其余部分：

![自动化触发器（续）](../images/Automations/automation_trigger_picker_2.png)

系统提供多种「触发器」类型供用户自定义选择。触发器即自动化执行所需满足的必要条件。以下列表并不详尽：

**触发类型**：链接条件

**选项：**

可以使用多个条件链接
* “和”
* “或”
* “异或”（即如果仅当且仅当一个条件适用时，才会执行操作）

**触发类型：**即时触发与周期性触发

**选项：**

* 时间 = 单次事件时间
* 循环时间 = 循环发生的事件（例如，每周一次，每个工作日等）

**触发类型：** 位置

**选项：**

* 在[设置 > 自动化](#preferences-maintenance-settings)中，用户可以选择所需的定位服务。

**触发类型：** 定位服务

**选项：**

* 使用被动位置：**AAPS**仅在其他应用请求位置时获取位置。
* 使用网络位置：你的Wi-Fi位置。
* 使用GPS位置（注意！这可能会导致电池过度消耗！）

**触发类型：**​​ 泵体与传感器数据

* 管路使用时长触发器​：适用于所有胰岛素泵型号
* 胰岛素使用时长触发器​：仅限兼容泵型可用
* 电池使用时长触发器​：仅限兼容泵型可用
* 传感器使用时长触发器​：全平台支持
* Pod激活触发器​：贴敷式胰岛素泵专用

请注意，对于所有与使用时间有关的触发器，“等于”比较很可能不会触发，因此需要用两个触发器来构成一个范围

* 储药器液位触发器​：全泵型兼容，"NOT_AVAILABLE"比较运算符无效（**AAPS**系统持续更新液位数据）
* 泵体电池电量触发器​：仅限兼容泵型可用，"NOT_AVAILABLE"比较运算符无效（**AAPS**系统持续记录电量值）。

(automations-automation-action)=
## 操作

![自动化动作](../images/Automations/automation_actions.png)

向下滚动可查看列表的其余部分：

![自动化动作（续）](../images/Automations/automation_action_picker_2.png)

**操作**：启动**临时目标**

**选项：**

* **血糖**必须在 72 mg/dL 至 180 mg/dL（4 mmol/L 至 10 mmol/L）之间
* **TT** 仅在之前没有临时目标时才起作用——**AAPS** 会自动在规则中添加一行“**前置条件：临时目标不存在**”

**操作**：停用**临时目标**

**选项：**

无

**操作**：**配置文件百分比（Profile Percentage）**

**选项：**

* **配置文件**必须在 50% 至 130% 之间
* 仅当之前的百分比为100%时才有效

**操作：****更改平滑**（在**闭环 & 胰岛素**组中）

**选项：**

* 选择要切换到的[平滑方法](../CompatibleCgms/SmoothingBloodGlucoseData.md)。该列表与**配置** > **平滑**中的列表相同，此动作的效果也与在那里更改完全相同：新方法会被保存，同步到已配对的客户端，并且血糖数据会立即重新平滑。
* 仅在该平滑方法尚未激活时运行——**AAPS** 会自动在规则中添加一行“**前置条件：平滑 … 未激活**”。所选的平滑方法激活后，该规则会被静默跳过。
* 示例：新传感器在第一天经常噪声较大。使用两条带有**传感器使用时间**触发器的规则，可以在传感器稳定期间使用更强的过滤，之后使用无延迟的平滑：
  * **传感器使用时间**小于 24 小时：**更改平滑**为**无迹卡尔曼滤波器**
  * **传感器使用时间**大于 24 小时：**更改平滑**为**平均平滑**

**操作：****备注**（在列表的**警报**组中）

**选项：**

* 选择要记录的事件：**备注**、**运动**、**问题**、**通告**或**泵位置变更**，还可以添加一条备注（可选）。动作的名称会变为您选择的事件。
* **持续时间**：用于**备注**、**运动**和**泵位置变更**。**问题**和**通告**没有持续时间：它们会改为记录您当前的血糖。
* **泵位置变更**会重置管路使用时间，就像您手动记录了一次输注部位更换一样。示例：有些泵（例如 Combo）会自动记录储药器更换，但不会记录输注部位更换。如果您总是同时更换两者，可以用一条**胰岛素使用时间**小于 1 小时并且**管路使用时间**大于 24 小时的规则，为您记录输注部位更换。

![备注动作的事件](../images/Automations/automation_action_careportal_events.png) ![设为“泵位置变更”的备注动作](../images/Automations/automation_action_careportal_site_change.png)

**操作：****将 SMS 发送到所有号码**（在**警报**组中）

**选项：**

* 输入消息的文字。它会发送到 [SMS 短信通讯器](../RemoteFeatures/SMSCommands.md)设置中允许的所有电话号码。必须启用 SMS 短信通讯器插件。

**操作：****更改配置文件**（在**配置文件**组中）

**选项：**

* 选择要激活的**配置文件**。配置文件以 100% 激活，没有时间偏移。如果该配置文件已经处于激活状态，此动作不做任何事。

**操作：****启用/禁用 SMB**（在**闭环 & 胰岛素**组中）

**选项：**

* 选择**开**或**关**。这会更改 OpenAPS SMB 的**启用 SMB**设置，效果与您在**设置**中更改完全相同，并且会一直保持，直到您或其他规则把它改回来。

**操作：****运行 Autotune**（在**闭环 & 胰岛素**组中）

**选项：**

* 选择要调整的配置文件和天数：请参阅[使用自动化规则运行 Autotune](#autotune-run-autotune-with-an-automation-rule)。

**操作：****停止处理**（在**闭环 & 胰岛素**组中）

**选项：**

* 无。当带有此动作的规则的条件为真时，**AAPS** 不会检查列表中位于其下方的规则。一旦其条件再次为假，下方的规则就会照常检查。把它添加到一条必须优先于其下方规则的规则中（请参阅[自动化的顺序](#Automations-the-order-of-the-automations-in-the-list-matters)）。

**Actions:** **Run scene**, **Stop scene**, **Enable scene**, **Disable scene** (in the **Scenes** group)

**选项：**

* select the [scene](Scenes.md) to run, stop, enable or disable.
* **Stop scene** ends the selected scene only if it is the scene running now. If another scene is running, it is left alone, and the rule is skipped while the selected scene is not running. The scene ends as if you had stopped it yourself: its follow-up scene is not started.
* While a [scene](Scenes.md) runs, it owns the temp target and the profile. The actions that start or stop a temp target, switch the profile or change the profile percentage then need "no scene running", unless a **Stop scene** action comes before them in the same rule.

(Automations-order-of-actions)=
### The order of the actions in a rule

The actions of a rule run in the order of the list. When a rule has more than one action, each action has a handle: touch and hold it to drag the action up or down.

The order matters for the **Preconditions** that **AAPS** adds to a rule. An earlier action can end what a later one needs ended:

* *Stop temp target*, then *Start temp target*: the rule also runs while a temp target is running, because the first action ends it.
* *Stop scene*, then *Run scene* (or a temp target or profile action): the rule also runs while the first scene is running. This lets one rule switch scenes.

The preconditions shown under the rule follow each move. Each precondition is checked again right before its action runs. If an earlier action did not manage what was needed, the rule stops there and the [Automation log](#Automations-automation-logs) says why, for example *Stopped, not true now: Temp target does not exist*.

添加“操作”后，必须点击并调整默认值以更改为所需的数字。

![临时目标动作的值](../images/Automations/automation_action_temp_target_values.png)

(Automations-the-order-of-the-automations-in-the-list-matters)=
## **自动化**列表中的顺序很重要
 **AAPS**将按照偏好顺序自动执行创建的规则，从**自动化**列表的顶部开始。例如，如果“低血糖”**自动化**是最重要的**自动化**，高于其他所有规则，那么这个**自动化**应该显示在用户**自动化**列表的顶部，如下所示：


![自动化规则列表](../images/Automations/automation_rule_list.png)

要重新排列**自动化**规则的优先顺序，请按住规则右侧的 **=** 手柄。通过上下移动规则来重新排列**自动化**的顺序。

![重新排列自动化规则](../images/Automations/automation_rule_reorder.png)

## 如何删除自动化规则

要删除一个**自动化**规则，请点击垃圾桶图标。

![删除自动化规则](../images/Automations/automation_rule_delete.png)

## 自动化示例

以下是**自动化**的示例。关于**自动化**以及用户如何个性化设置其**自动化**的更多讨论，可以在 Facebook 讨论群组或 Discord 上找到。下面的示例不应在用户未充分理解**自动化**将如何工作的情况下复制。

(automations-low-glucose-temp-target)=
### 低血糖临时目标

这个**自动化**会在**血糖**低于某个阈值时自动触发一个**临时目标**——在这里，当血糖低于 70 mg/dL 时，启动一个 110 mg/dL、持续 30 分钟的目标：

![示例：低血糖规则](../images/Automations/automation_example_low_glucose_rule.png)

### 午餐时间临时目标（带“位置”）

![示例：午餐规则](../images/Automations/automation_example_lunch_rule.png)

此**自动化**为在工作日中午左右吃午餐的用户创建，但仅在用户位于设定“位置”时才触发。因此，如果用户某天不在单位，这个**自动化**就不会激活。

这个**自动化**会在 13:00 设置一个低的**临时目标**（马上吃饭），使血糖降到 90 mg/dL（或 5 mmol/L），为午餐做准备。

位置“触发器”有一个名称、一个位置（点击**从地图中选**，或使用您当前的位置）和一个以米为单位的半径，当您在该区域内（或区域外）时触发：

![示例：带有位置条件的午餐规则](../images/Automations/automation_example_lunch_location_condition.png)

由于“和”连接，**自动化**仅在“选定时间”且用户在选定位置时才发生。

在此位置的其他任何时间，或在此时间位于所选位置周围 50 米半径之外时，该**自动化**都不会被触发。

### Wi-Fi SSID 位置自动化

在某个特定 Wi-Fi 网络范围内触发**自动化**时，使用 Wi-Fi SSID 是一个好选择（与 GPS 相比）：它相当精确，更省电，并且可以在 GPS 和其他定位服务可能无法使用的室内空间中工作。

下面是另一个示例：仅在工作日早餐前设置**临时目标**（1）。


该**自动化**只会在周一至周五（2）的上午 05:30 触发  
并且需要连接到家中的 Wi-Fi 网络（3）。


然后它会设置一个 75 mg/dL、持续 30 分钟的**临时目标**（4）。加入位置条件的好处之一是，例如当用户外出度假时，它就不会触发。

![Wi-Fi 规则：任务名称（1）、工作日时间条件（2）和 Wi-Fi SSID 条件（3）](../images/Automations/automation_example_wifi_rule.png)

向下滚动可以看到动作：一个 75 mg/dL、持续 30 分钟的**临时目标**（4）。

![Wi-Fi 规则动作：启动 75 mg/dL 的临时目标，持续 30 分钟（4）](../images/Automations/automation_example_wifi_action.png)

以下是详细**自动化**触发器的截图：

1) 在主“AND”（而且）条件下（必须同时满足两个条件才会触发） 1) 重复的时间 = 周一、周二、周三、周四、周五 上午 5:30  
1) Wi-Fi SSID = My_Home_WiFi_Name

![示例：Wi-Fi 条件](../images/Automations/automation_example_wifi_condition.png)

(automating-preference-settings-export)=

## 自动化参数设置导出

### 无人值守导出模式：定时导出​（每日执行）

自动化触发配置截图说明​：

条件1：周期性时间 = 周一、周二、周三、周四、周五 上午8:00 操作1：设置导出（"治疗记录文本"输入"每日"）

![预定导出](../images/Automations/automation_settings_export_daily.png)

注：所有导出操作均记录在护理记录中

The action waits until the export has reached every place you chose (local, cloud storage or both). If one place fails, the action fails and the message says which one, for example "*Settings exported locally, but the export to cloud storage FAILED!*".

### 无人值守导出模式：Pod激活触发导出​（仅限贴敷式胰岛素泵）

自动化触发配置截图说明​：

条件1：Pod激活事件 操作1：设置导出（"治疗记录文本"输入"Pod激活：设置导出"）

![Pod激活时导出](../images/Automations/automation_settings_export_pod_activation.png)

注：导出操作将被记录在护理记录中。重要提示：如果您之前未执行过手动设置导出，自动化功能将**完全**不会触发。有关正确启用无人值守设置导出的方法，请参阅[设置 → 维护](#preferences-maintenance-settings)。


(Automations-automation-logs)=
## 自动化的日志

**AAPS** 会在**自动化**界面底部、规则下方显示最近的**自动化**事件日志。用它来确认您的规则是否在您预期的时间触发。

在下面的示例中，**低血糖临时目标**规则（1）（见上文的[低血糖临时目标](#automations-low-glucose-temp-target)）已启用。日志（2）显示，在下午 03:09，血糖降到 70 mg/dL 以下，规则被触发：
* 动作为“Start temp target: 110mg/dL@30 min”：即一个 110 mg/dL、持续 30 分钟的**临时目标**；
* 末尾的 **OK** 表示该动作已成功执行。

![自动化界面：一条已启用的规则（1）及其日志条目（2）](../images/Automations/automation_example_log.png)

(automations-troubleshooting)=

## 故障排除

* 问题：__我的自动化没有由AAPS触发？__

请检查**自动化**名称左侧的复选框是否已“勾选”，以确保该规则已激活：

![开启和关闭的自动化规则](../images/Automations/automation_rule_activated_deactivated.png)

* 问题：__我的自动化触发顺序不正确。__

请按上文所述检查规则的优先顺序。

* 问题：__某个条件显示“未知触发条件 …——永远不成立”。__

该规则包含一个此版本 **AAPS** 无法读取的触发器，例如在您退回到旧版本，或从较新版本导入设置之后。这样的触发器永远不成立，因此该规则不会运行。它会保持不变，以便较新的版本仍然可以使用它。请编辑该规则并替换该触发器，或者更新 **AAPS**。

## 自动化的替代方案

对于高级用户，还有其他方法可以使用IFTTT或第三方Android应用（如Automate）来自动化任务。 
