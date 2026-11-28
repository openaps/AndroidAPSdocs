# 完成目标

**AAPS**有一系列必须完成的**目标**，以帮助用户从基础开环控制进步到混合闭环控制，并最终实现**AAPS**的全部功能。完成**目标**旨在确保您具备：

* 在您的**AAPS**设置中正确配置了所有内容；
* 了解了**AAPS**的基本功能；以及
* 对你的系统能力有一个基本了解，将有助于增强你使用 **AAPS** 的信心。

当 **AAPS** 首次安装时，你必须完成每个目标后才能继续下一个。随着每个**目标**的完成，新的功能将逐渐解锁。

**目标1至8** 将引导你从在智能手机上配置 **AAPS** 开始，直至实现“基础”混合闭环操作。这将需要大约6周的时间来完成。你可以使用一个虚拟泵（同时采用其他胰岛素输送方式）来完成至 **目标5**。**目标 9 和 10** 用于测试 **AAPS** 更高级的功能，目的是更好地控制您的糖尿病，需要最多 3 个月才能完成，也可能更久。关于预计时间分配的更多详细信息，可在此处获取：[需要多长时间？ ](#preparing-how-long-will-it-take)

As well as progressing through the **Objectives**, if required, you can also remove your progress and [go back to an earlier objective](#CompletingTheObjectives-go-back-in-objectives).

## 备份你的设置

```{admonition} Note
:class: note

建议在完成每个 **目标** 后导出您的 **AAPS** 设置！
```

强烈建议在完成每个目标后[导出你的设置](../Maintenance/ExportImportSettings.md)，以避免在 **AAPS** 中丢失任何进度。此导出过程会创建一个**设置文件**（.json），应将其备份在一个或多个安全的位置（例如Google Drive、硬盘、电子邮件附件_等_）。这可以确保你在 **AAPS** 中的任何进度都被保存。如果你的手机丢失或你不小心删除了进度，可以使用json文件重新加载到 **AAPS** 中，通过导入最近的设置文件来恢复。如果需要新的 **AAPS** 智能手机（由于升级、丢失、手机损坏_等_原因），也需要有备份的**设置文件**。

**设置** 文件不仅会保存您完成 **目标** 的进度，还会保存您所有的 **AAPS** 设置，例如 **最大大剂量**_等_。

如果您没有备份您的设置，并且您的**AAPS**智能手机发生任何问题，那么您将需要从头开始重新完成**目标**。完成**目标**需要花费时间，因此，如果因为丢失智能手机等原因而不得不重新完成这些目标，那最好是避免这种情况的发生。

(objectives-objective1)=
## 目标1：设置可视化和监测，分析基础率和比例

**目标1**要求用户在**AAPS**中设置其基本的技术配置。在完成这一步之前，无法取得任何进展。

- 在[配置 → 血糖来源](#Config-Builder-bg-source)中选择正确的 CGM/FGM。有关更多信息，请参阅[血糖数据源](../Getting-Started/CompatiblesCgms.md)。
- 在[配置 → 胰岛素泵](#Config-Builder-pump)中选择正确的泵，以确保您的泵可以与 **AAPS** 通讯。如果你使用的泵型号没有适配 **AAPS** 的驱动程序，或者你想在完成早期**目标**时使用其他胰岛素输送系统，请选择**虚拟泵**。有关更多信息，请参阅[胰岛素泵](../Getting-Started/CompatiblePumps.md)。
- 如果使用Nightscout：
  - 按照[Nightscout](../SettingUpAaps/Nightscout.md)页面上的说明进行操作，以确保**Nightscout**能够接收并显示**AAPS**的数据。
  - 请注意，**NSClientV3** 中的 URL 末尾 **_不能_带 "/api/v1/"**，请参阅[设置 → NSClientV3](#Preferences-nsclient)。
- 如果使用Tidepool:
  - 按照[Tidepool](../SettingUpAaps/Tidepool.md)页面上的说明进行操作，以确保**Tidepool**能够接收并显示**AAPS**的数据。

Note: *You may need to wait for the next sensor glucose reading to arrive before **AAPS** will recognize it.*

(objectives-objective2)=
## 目标2：学习如何控制AAPS

**目标 2** 要求完成几项“任务”，如下方截图所示。每项任务都会显示它的状态（**1**）：**AAPS** 记录到这个操作后，橙色的“**尚未完成**”就会变成“**完成了，做的好！**”。如果您还不熟悉某个操作，请点击任务下方的 **提示**（**2**），打开相关的文档。

![目标 2 截图](../images/objectives/Objective2_V2_5.png)

完成**目标2**的任务包括：
- 将你的**配置文件**设置为90%，持续时间为10分钟。
  - _提示_：点击主界面上的配置文件名称，打开 **配置文件** 界面，然后使用 **激活**（▶）按钮，设置百分比和持续时间。更多信息请参阅[配置文件切换&配置文件百分比](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)。
  - _注意_：**AAPS** 不接受低于0.05U/hr的基础率。 If your **Profile** includes rates 0.05U/hr or lower you will need to create a temporary **Profile** with higher basal rates before completing this task. 在完成任务后切换回你的正常**配置文件**。
- 通过在 **AAPS** 中[断开你的泵](#AapsScreens-loop-status)来模拟“洗澡”，持续时间为1小时。
  - _提示_：点击主界面上的闭环图标，打开闭环对话框，然后在 **断开泵连接** 下选择一个持续时间。
- 通过重新连接你的胰岛素泵来结束“淋浴”状态。
  - _提示_：点击“已断开”图标，再次打开闭环对话框，然后选择 **重新连接泵**。
- 设置一个自定义的[**临时目标**](../DailyLifeWithAaps/TempTargets.md)，持续时间为10分钟。
  - _提示_：点击主界面上的目标范围，打开临时目标界面。
- 展示**闭环**插件的内容。
  - _提示_：打开 **配置 → 闭环**，点击“**打开插件**”。
- 在血糖图表上滚动或缩放，查看更长或更短的时间段。


(objectives-objective3)=
## 目标3：证明您的知识

**目标3**要求用户通过一项多项选择题考试，该考试旨在测试您对**AAPS**的了解程度。

有些用户发现 **目标3** 是最难完成的目标。请结合 **AAPS** 文档仔细阅读问题。如果您在研究了 **AAPS** 文档后仍然感到困惑，请在 [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) 或 [Discord](https://discord.gg/4fQUWHZ4Mw) 群组中搜索“目标3”（因为很可能您的问题已经被问过并得到解答了）。这些群组可以提供友好的提示，或将您重定向到 **AAPS** 文档的相关部分。

在此期间：
- 在开环模式下，为了减少需要您处理的通知/决定（临时基础率），请在 **配置文件** 中设置较宽的目标范围，_例如_ 90 - 150 mg/dL 或 5.0 - 8.5 mmol/L。
- 你可能想要在晚上设置一个更宽的上限值，甚至禁用开环模式。

要继续 **目标 3**，请点击一个问题行打开它。请仔细阅读每个问题，并选择你的答案。

对于每个问题，可能有一个以上的答案是正确的！如果选择了错误的答案，该问题将在1小时内被锁定，之后你才能返回去重新回答。请注意，当你下次再尝试回答时，答案的顺序可能已经改变，这是为了确保你仔细阅读并真正理解了每个答案的有效性（或无效性）。

```{admonition} __What happens if new question(s) are added to an Objective when I update to a newer version of AAPS?__
:class: note
**AAPS** 有时会增加新功能，这可能需要在 **目标** 中增加新问题，特别是 **目标 3**。因此，任何添加到 **目标3** 的新问题都将被标记为“未完成”，因为 **AAPS** 要求您对此进行操作。不用担心，因为每个 **目标** 都是独立的，只要其他 **目标** 仍是已完成状态，您就 **不会失去 AAPS 现有的功能**。
```

## 目标4：开始开环操作

**目标 4** 的目的是了解 **AAPS** 多久会根据血糖水平评估一次用户的基础率，并建议调整临时基础率。作为此 **目标** 的一部分，您将首次激活开环操作，并接受20个提出的临时基础率更改建议，如果需要，请手动在您的泵上应用这些更改。您还将观察[**临时目标**](../DailyLifeWithAaps/TempTargets.md)的影响。如果您还不熟悉如何在 **AAPS** 中设置临时基础率，请查看 **管理** 面板中的泵操作（[“手动操作”标签页去哪儿了？](#screens-action-tab)）。

完成此目标的最短时间：**7天**。这是一个强制性的等待时间。即使已经执行了所有基础率更改，也不可能在此之前进入下一个 **目标**。

- 点击主界面上的[闭环图标](#AapsScreens-loop-status)，选择 **开环** 作为运行模式。
- 在7天内，至少手动执行20次临时基础率建议；将它们输入到你的（实体）胰岛素泵中，并在AAPS中确认你已接受这些建议。确保这些基础率调整在**AAPS**和**Nightscout**中都能显示出来。
- 必要时使用[**临时目标**](../DailyLifeWithAaps/TempTargets.md)。在治疗低血糖后，使用预定义的“低血糖临时目标”来防止系统在血糖回升时出现过度校正。
- 若您此刻仍处于[简易模式](#preferences-simple-mode)，现在可能是关闭该模式的最佳时机。

To reduce the number of proposed basal rate changes while in Open Loop, you can still use the tips described in [**Objective 3**](#objectives-objective3). 此外，您可以在 **设置 → 闭环** 中，用“**开环模式最小调整值**”设置来更改建议的基础率调整的最小百分比。值越高，你收到的更改通知就越少。

![开环最小请求更改](../images/objectives/OpenLoop_MinimalRequestChange2.png)

```{admonition} Note
:class: note

您不需要执行系统的每一条建议！
```
(objectives-objective5)=
## 目标5：了解你的开环系统，包括其临时基础率建议。

作为 **目标5** 的一部分，您将开始了解临时基础率建议是如何得出的。这包括[基础率的决定逻辑](#aaps-screens-how-predictions-become-a-dosing-decision)：通过观察[**AAPS 主界面**中的预测线](#aaps-screens-prediction-lines)（或 Nightscout）来分析影响，并查看 **OpenAPS SMB** 插件界面（**配置 → APS → 打开插件**）上显示的详细计算。

预计完成此目标的时间：**7天**。

This **Objective** requires you to determine and set your “Maximum basal rate” (max-basal) value as described in [OpenAPS-features](#Open-APS-features-max-u-h-a-temp-basal-can-be-set-to). 这个值可以在[设置 → OpenAPS SMB](#Preferences-openaps-smb-settings)中设置。在[简单模式](#preferences-simple-mode)下，**AAPS** 会自动设置这个值，您不需要更改它。如果您仍在使用虚拟泵，请确保在 **AAPS** 和您的胰岛素泵中都设置了此安全设置。

在您对**AAPS**的计算和设置感到满意之前，您可能会希望将[**配置文件**中的血糖目标值](#profile-glucose-targets)设定得比平时高一些。您可以尝试把 **配置文件** 中的 **血糖目标** 调到更窄的范围（例如宽度为 1 mmol/L 或以下 [20 mg/dL 或以下]），并观察结果。

![停止标志](../images/sign_stop.png)

```{admonition} If you have been using a virtual pump, change to a real insulin pump now!
:class: note

如果您正在用虚拟泵进行开环，请 **在这里停止**。 Only tap **Verify** at the end of this **Objective** once you have changed to using a "real" pump which delivers insulin.

```

![空白](../images/blank.png)

(objectives-objective6)=
## 目标6：使用低血糖暂停功能开始闭环操作

![警告标志](../images/sign_warning.png)
```{admonition} Closed loop will not correct high **BG** values in **Objective 6** as it is limited to **Low Glucose Suspend** only!
:class: note
您仍然需要自己校正高血糖值（用泵或胰岛素笔手动校正）！
```

作为 **目标 6** 的一部分，您将开始闭环，并在 [最大 IOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over)（max IOB）设为零的情况下启用 **低血糖暂停**（LGS）模式。您必须保持在低血糖暂停（LGS）模式下5天，以完成这个**目标**。您应该利用这段时间来检查您的**配置文件**是否准确，以及低血糖暂停（LGS）事件是否没有被过于频繁地触发。

完成此目标的最短时间：**5天**。这是一个强制性的等待时间。在此之前，您无法进入下一个 **目标**。

在您将闭环系统置于**低血糖暂停（LGS）**模式之前，至关重要的是您当前的**个人设置**（基础率、胰岛素敏感系数ISF、碳水系数IC）已经过充分测试。错误的**个人设置**可能会导致您出现低血糖情况，而这些情况需要手动处理。一个准确的**配置文件**将有助于减少在5天期间对低血糖治疗的需求。

**如果您仍然经常出现或出现严重的低血糖，请考虑优化您的[胰岛素类型的 DIA](#Config-Builder-insulin-dia)、基础率、ISF 和碳水系数。**请参阅 [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) 或 [Discord](https://discord.gg/4fQUWHZ4Mw) 群组，那里对此有很多讨论。


在**目标6**期间，**AAPS**会将最大活性胰岛素（maxIOB）设置覆盖为零。**当进入目标7时，此覆盖设置将结束。**

这意味着，在 **目标6** 期间，如果传感器血糖水平下降，**AAPS** 将为您减少基础胰岛素输送。但是，如果传感器血糖水平在上升，只有当 **基础 IOB** 因为之前的 **LGS** 而为负时，**AAPS** 才会把基础率提高到 **配置文件** 值以上。否则，即使血糖水平上升，**AAPS** 也不会将基础率提高到当前配置文件值以上。这个提醒是为了避免在您学习使用**AAPS**的过程中出现低血糖。

**因此，您必须通过手动注射胰岛素来进行高血糖的校正。**

- 如果您的 IOB 为负（见下方截图），在 **目标 6** 中可能会触发 > 100% 的临时基础率（TBR）。

![负 IOB 示例](../images/objectives/Objective6_negIOB.png)

- 将你的目标范围设置得比你通常的目标稍高一些，只是为了安全起见，并增加一个安全缓冲区。
- 点击主界面上的闭环图标，选择 **低血糖暂停** 作为运行模式，启用“低血糖暂停”模式。
- 通过查看“概览”屏幕上的青绿色基础率文本，或作为“概览”图表一部分的青绿色基础率渲染图，来观察活动的临时基础率。
- 治疗低血糖后，您可能会暂时出现血糖快速升高，而这时闭环无法在血糖反弹时提高基础率。

(objectives-objective7)=
## 目标 7：优化闭环，把 maxIOB 提高到 0 以上，并逐步降低血糖目标

要完成 **目标7**，您必须完成闭环并将 [max IOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) 提高到 0 以上。在 **目标 6** 中，由于低血糖暂停模式，**maxIOB** 被自动设为零。现在不再是这样了。 **AAPS** 将开始使用您定义的 maxIOB 值来纠正高血糖值。在[简单模式](#preferences-simple-mode)下，**AAPS** 会自动设置 maxIOB，您不需要更改它。

完成此目标的最短时间：**1天**。这是一个强制性的等待时间。在此时间段结束之前，无法继续进行下一个**目标**。

- 点击主界面上的[闭环图标](#AapsScreens-loop-status)，选择 **闭环** 作为运行模式，即可选择 **闭环**。在 **闭环** 模式下保持 1 天。

- Slowly raise your 'Max IOB for SMB' (in OpenAPS called 'max-iob') above 0, until you find the settings that work best for you.

此设置的默认建议是“**平均餐时大剂量 + 3 倍最大每日基础率**”，其中“最大每日基础率”是每天任何时间段内的最大每小时值。

![最大每日基础率](../images/MaxDailyBasal2.png)

这个建议应该被视为一个起点。如果你遵循这个规则，但发现AAPS在血糖水平上升时输送了过多的胰岛素，你可能需要：
* lower the "Max IOB for SMB" value;
* 逐一检查您的**配置文件**，并每次只进行一项调整。

另外，如果您非常胰岛素抵抗，请非常谨慎地提高 **maxIOB** 值。

一旦您对 **maxIOB** 适合您的闭环模式的程度有信心，就将您的 **血糖目标**降低到所需水平。

(objectives-objective8)=
## 目标8：如有需要，调整基础率和比例，然后启用Autosens

作为此**目标**的一部分，您将重新评估您的**配置文件**的性能，并将使用[Autosens](#Open-APS-features-autosens)功能作为错误设置的指示器。

完成此目标的最短时间**：7天**。这是一个强制性的等待时间。在此时间段结束之前，无法继续进行下一个**目标**。

启用 [Autosens](../DailyLifeWithAaps/KeyAapsFeatures.md) 7 天（在[简单模式](#preferences-simple-mode)下默认已启用），并观察[**主界面**图表中的白线](#AapsScreens-section-g-additional-graphs)，它显示您的胰岛素敏感性因运动或激素等原因而升高或降低。请留意 **OpenAPS SMB** 插件界面（**配置 → APS → 打开插件**），它显示 **AAPS** 如何相应地调整灵敏度、基础率和目标。

现在是检查您的[灵敏度检测](#Config-Builder-sensitivity-detection)设置的好时机。您可以在主界面的[附加图表](#AapsScreens-section-g-additional-graphs)中查看您的灵敏度。

此外，您可以使用 [Autotune](#autotune-how-autotune-calculates-adjustments) 作为一次性检查来验证您的基础率是否仍然准确，或者进行传统的基础率测试。

(objectives-objective9)=
## 目标9：为日间使用启用oref1的额外功能，如超微大剂量（SMB）

在 **目标9** 中，您将解决并使用**“超级微型大剂量（SMB）”**作为核心功能之一。在完成必读书籍的阅读后，你将很好地理解超级微量输注（SMB）是什么，它们是如何工作的，以及为什么在给予SMB后会将基础率暂时设置为零（零临时基础率）。

完成此目标的最短时间**：28天**。这是一个强制性的等待时间。在达到这个时间之前，你不能继续下一个目标。

- 本文档中的[SMB部分](#Open-APS-features-super-micro-bolus-smb)和[openAPS文档中的oref1介绍](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html)是理解**SMB**和**零临时基础率**概念的必读内容。
- 完成后，您可以提高 [max IOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over) 以使 **SMB** 更有效地工作。现在，maxIOB 包括了所有 **IOB**，而不仅仅是累积的基础量。此阈值将在 IOB 降至此值以下时暂停 **SMB**（_例如_，如果 **maxIOB** 设置为 7U，并且给予 8U 的大剂量来覆盖一餐：除非 **IOB** 降至 7U 以下，否则将暂停SMB）。一个好的起点是把 **maxIOB**（最大 IOB）设为 **平均餐时大剂量 + 3 倍每日最大基础率**，其中“每日最大基础率”是一天中任何时间段的最大每小时值。 See [objective 7](#objectives-objective7) as reference.
- 评估您的碳水吸收速度；如果您觉得太慢或太快，可以考虑在[设置 → 食物吸收设置 → min_5m_carbimpact](#Preferences-min_5m_carbimpact)中更改 “min_5m_carbimpact” 参数。

(objectives-objective10)=
## 目标10：自动化

当**目标10**启动时，**自动化功能**将变得可用。

完成此目标的最短时间**：28天**。这是一个强制性的等待时间。在达到这个时间之前，你不能继续下一个目标。

首先阅读文档页面 [自动化](../DailyLifeWithAaps/Automations.md)。

设置一个最简单的自动化规则，例如在几分钟后触发一条 Android 通知：
- 打开 **管理 → 自动化**，点击 **+** 按钮（**添加规则**）。
- 输入 **任务名称**，例如 "My first automation notification"（我的第一个自动化通知）。
- 在 **条件** 下，点击“**编辑**”。
  - 点击“**添加触发器**”，选择“**时间**”。 **AAPS** 会创建一个今天当前时间的条目。
  - 修改时间，让它在几分钟后触发。
  - 点击 **保存** 图标（右上角）返回规则。
- 在 **动作** 下，点击“**添加**”，选择“**通知**”。
  - 在动作卡片中输入一条消息，例如 "My first automation"（我的第一个自动化）。
- 点击 **保存** 图标（右上角），并确保这条规则是 **已启用** 的。
- 等待时间到达以触发通知（请注意，根据你的手机情况，可能会有几分钟的延迟）

然后，您可以尝试设置更有用的**自动化**。文档页面给出了几个示例，您还可以在 [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) 群组中搜索“自动化”截图。 [Discord](https://discord.gg/4fQUWHZ4Mw) 社区中也有一个专用频道。

例如，如果您每天早上在上学/上班前都吃同样的早餐，您可以创建一个**自动化**，如“早餐前目标”，以在早餐前30分钟设置一个稍低的**临时目标**。在这种情况下，你的条件可能包括“重复时间”，这包括选择一周中的特定几天（星期一、星期二、星期三、星期四、星期五）和特定时间（早上6:30）。动作将包括“开始临时目标”，该目标的值低于平常，并持续30分钟。

## 完成所有目标后

完成所有 **目标** 后，列表中每个目标都会显示一个勾和完成日期。**目标** 项会从底部导航栏中消失；您仍然可以通过 **配置 → 约束条件 → 目标 → 打开插件** 打开列表。

![所有目标已完成](../images/objectives/objectives_completed.png)

点击目标下方的“**更多**”，可以再次查看它的任务：

![已完成目标的详细信息](../images/objectives/objective_1_details.png)

(CompletingTheObjectives-go-back-in-objectives)=
## 回顾目标

如果您出于某种原因想回到之前的 **目标**，请用“**更多**”打开已完成的 **目标**，然后点击“**重置完成状态**”：

![回顾目标](../images/objectives/Objective_ClearFinished.png)

同样，您当前正在进行的 **目标** 可以用“**重置开始状态**”重新开始。
