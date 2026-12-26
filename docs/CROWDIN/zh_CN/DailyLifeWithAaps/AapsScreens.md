# AAPS界面

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## 主界面

![主界面](../images/main/Home_Homescreen.png)

这是你打开**AAPS**后首先看到的界面，它包含了你日常所需的大部分信息。

### A 部分 - 顶部栏

* 左侧的**菜单**（☰）会打开侧边导航菜单，其中有**治疗历史**、**历史浏览**、**统计**、**配置文件助手**、**维护**、**设置向导**、**配置**等。
* **搜索栏**可以查找设置、对话框和文档——直接开始输入即可（请参阅[全局搜索](../DailyLifeWithAaps/GlobalSearch.md)）。
* 右侧的**设置**（齿轮）图标会打开所有[设置](../SettingUpAaps/Preferences.md)。

The top bar shows when **AAPS** starts, then hides to leave more room for your BG and the graphs:

* 在屏幕顶部**向下拉**可再次显示它，**向上推**可隐藏它。搜索打开时，它会一直显示。
* While it is hidden, a small **menu** button (☰) stays on the left of the profile pill, and a small **settings** button (gear) on its right. Tap the menu button to open the menu: the top bar comes back behind the menu, so search is there when you close it.
* 菜单只能用菜单按钮打开。从屏幕左边缘滑动不会打开菜单，因此您可以拖动图表查看以前的数据，而不会误开菜单。

On a phone held upright, your BG, the values beside it, the [AAPSClient](../RemoteFeatures/AapsClient.md) status card and the [status lights](#aaps-screens-status-lights) stay at the top of the screen. 只有图表会在它们下方滚动。

In landscape or in a small window (split screen), the top bar also hides by itself after a while. Pull down at the top of a column to show it again.

(aaps-screens-profile--target)=

### B 部分 - 状态区

The status block is the top of the main screen:

* The **profile pill** at the top shows the [running mode](#AapsScreens-loop-status) and your [current profile](#aaps-screens-current-profile).
* The **BG circle** shows your latest BG, with the running mode drawn around its left side.
* Beside BG, **IOB** and **COB** are shown as big numbers.
* Under them, smaller chips show what the loop does with [insulin now](#aaps-screens-iob-cob-basal-sens), the [target](#aaps-screens-target) and the [sensitivity](#aaps-screens-iob-cob-basal-sens).

On a narrow screen or with a large system font, IOB, COB and the chips move under the BG circle. The chips always keep their whole text: when they do not fit beside BG, they go to the row under it.

#### 当前血糖

左侧的大圆圈中显示 CGM 的最新血糖读数，以及与上一个读数的差值（增量）和该读数距今的时间。 When the reading is too old, the BG value is struck through.

The ring around the value shows the trend: it rises to a point in the direction BG is moving. A fast rise or fall (double or triple arrow) is drawn as two lines.

收到新读数时，**AAPS** 计算期间，血糖圆环内会有一个细的灰色圆环从顶部开始按顺时针方向增长。圆环完整时，IOB、COB 和预测都已根据此读数更新。

BG值的颜色反映其状态与预定义[范围](#Preferences-range-for-visualization)的关系：

* 绿色 = 在范围内
* 红色 = 低于范围
* 黄色 = 高于范围

![血糖圆圈在范围内，绿色](../images/main/Home_Delta.png) ![血糖圆圈高于范围，黄色](../images/main/Home_Delta_high.png) ![血糖圆圈低于范围，红色](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### 闭环状态

![闭环状态](../images/main/main_loop_status.png)

The running mode of the loop is shown in two places:

* **Around the BG circle**: an arrow of dashes runs up the left side of the circle, in the color of the mode. When the loop does not run (suspended, disconnected or disabled), a pause mark replaces the head of the arrow. While **AAPS** calculates after a new reading, a light moves along the arrow.
* **At the start of the profile pill**: in [closed loop](#KeyAapsFeatures-ClosedLoop) the pill shows nothing more than your profile, because the BG circle already shows the loop. In any other mode you see the name of the mode, its remaining time if it has one, and a [scene](../DailyLifeWithAaps/Scenes.md) badge if a scene started it. A suspended loop or a disconnected pump is shown on a colored background.

The colors of the running modes:

1. Green = [closed loop](#KeyAapsFeatures-ClosedLoop), loop running
2. Purple = [low glucose suspend (LGS)](#KeyAapsFeatures-LGS)
3. Blue = [open loop](#KeyAapsFeatures-OpenLoop)
4. Red = loop disabled (not working permanently)
5. Red, with a pause mark = loop suspended (temporarily paused but basal insulin will be given) - remaining time is shown in the pill
6. Grey, with a pause mark = pump disconnected (temporarily no insulin dosage at all) - remaining time is shown in the pill

In closed loop, a small triangle at the lower end of the arrow around the BG circle shows the state of [SMB](#Open-APS-features-super-micro-bolus-smb). It is the same triangle as the SMBs in the graph:

* **filled** triangle: SMB is on and can be given now
* **outlined** triangle: SMB is on in your settings, but something does not allow it now (for example an objective not reached yet, or a pump that cannot give SMBs)
* **no** triangle: SMB is off

Tap the **BG circle**, or the running mode at the start of the pill, to open the Loop dialog. 对话框的内容取决于当前状态：

* 当闭环处于**运行**状态（闭环、开环或 LGS）时，您可以切换运行模式（闭环、低血糖暂停、开环或禁用闭环），在选定的时长内**暂停**闭环，或**断开**泵连接。
* 当闭环处于**禁用**状态时，您可以选择一种运行模式来重新启用它，或断开泵连接。
* 当闭环处于**暂停**状态时，您可以**恢复**闭环、断开泵连接，或在**暂停闭环**下选择新的时长来延长暂停。
* 当泵处于**断开**状态时，您可以**重新连接**泵，或在**断开泵连接**下选择新的时长来延长断开时间。

当您延长暂停或断开时，新的时长**从现在开始计算**：它会替换剩余时间，而不是加到剩余时间上。您不需要先恢复或重新连接。

闭环以闭环模式运行时的对话框：

![闭环模式下的闭环对话框](../images/loop/loop_dialog_closed_loop.png)

闭环暂停时的对话框，带有**恢复**和用于延长暂停的时长：

![闭环暂停时的闭环对话框](../images/loop/loop_dialog_suspended.png)

泵断开时的对话框，带有**重新连接泵**和用于延长断开的时长：

![泵断开时的闭环对话框](../images/loop/loop_dialog_disconnected.png)

在低血糖暂停、开环和闭环禁用状态下，对话框的区别只在于它提供的运行模式：

![低血糖暂停模式下的闭环对话框](../images/loop/loop_dialog_lgs.png)

![开环模式下的闭环对话框](../images/loop/loop_dialog_open_loop.png)

![闭环禁用时的闭环对话框](../images/loop/loop_dialog_disabled.png)

下面是每种模式下主界面的样子。在切换的时间点，图表顶部的颜色条会发生变化。

低血糖暂停：

![低血糖暂停模式下的主界面](../images/main/main_screen_loop_lgs.png)

开环：

![开环模式下的主界面](../images/main/main_screen_loop_open.png)

闭环已禁用：

![闭环禁用时的主界面](../images/main/main_screen_loop_disabled.png)

Loop suspended — the remaining time is shown in the pill:

![闭环暂停时的主界面](../images/main/main_screen_loop_suspended.png)

Pump disconnected — the remaining time is shown in the pill. 治疗按钮仍保留在快速启动器工具栏中，因此您仍可以记录用胰岛素笔注射的胰岛素或碳水化合物：

![泵断开时的主界面](../images/main/main_screen_pump_disconnected.png)

每次选择后都需要确认。

```{admonition} 警报：泵未接受零临时基础率 :class: warning 泵断开期间，**AAPS** 会在泵上保持零临时基础率，如果它丢失了，会重新设置。如果 10 分钟后仍然失败，**AAPS** 会发出紧急警报：*“泵未接受零临时基础率。它可能仍在输注基础胰岛素。请检查泵。”*该警报每 15 分钟重复一次，直到零临时基础率设置成功或断开结束。如果您看到它，请检查您的泵：虽然 **AAPS** 显示泵已断开，但泵可能仍在输注基础胰岛素。

    <br />注意：可用的模式取决于您在[目标（Objectives）](../SettingUpAaps/CompletingTheObjectives.md)中的进度——只有完成相应目标后，闭环和 LGS 才可用。
    
    (aaps-screens-bg-warning-sign)=
    #### 血糖警告标志
    
    如果 **AAPS** 发现收到的血糖读数有问题，主界面底部栏会出现一个指向您的血糖来源的快捷方式（以血糖来源命名，例如 **xDrip+ 血糖**），并带有红色警告标记。点击它可打开[血糖来源界面](#aaps-screens-bg-source)。
    
    ##### 重复的血糖数据
    
    红色警告标志提示您需要立即采取行动：您正在接收**重复的血糖数据**，这会使闭环无法正常工作。 **AAPS** 无法根据重复的读数可靠地计算血糖趋势，因此会停止矫正。
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the arrow around the BG circle turns purple and the pill shows **LGS**.
    
      ![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)
    
    Tap the BG circle: the **Constraints** card at the top tells you why: "BgQualityCheck: LGS mode due to doubled values in BG source".
    
      ![运行模式对话框：因数值翻倍而进入 LGS](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} 您的闭环正以低血糖暂停模式运行
    :class: note
    您的闭环会继续运行，但只用于防止低血糖：**AAPS** 仍可以降低或暂停您的基础率，但在您解决此问题之前，它不会输注任何矫正胰岛素！
    

你需要找出为什么会收到重复的BG：

* 你的Nightscout站点是否启用了Dexcom桥接？通过访问你的Nightscout实例的管理面板，编辑“enable”变量并删除“bridge”部分来禁用桥接。（有关 Heroku，[可在此处找到详细信息](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku)。）
* 是否有多个源将你的BG上传到Nightscout？ **AAPS** 始终会上传您的血糖，因此不要在 xDrip 或其他应用中启用上传。
* 是否有关注者可能收到你的BG但又将其再次上传到你的Nightscout站点？

要立即消除警告并让闭环重新开始矫正，请在血糖来源界面中删除重复的条目：点击底部栏中的快捷方式。重复的读数以红色突出显示。长按一个读数开始选择，勾选重复的读数，然后点击右上角的垃圾桶图标。

![血糖来源界面：已选择要删除的重复读数](../images/main/bg_source_delete_duplicates.png)

但是，如果有很多重复项，可能更容易：

* [备份你的设置](../Maintenance/ExportImportSettings.md)，
* 在维护菜单中重置你的数据库，
* 再次[导入你的设置](../Maintenance/ExportImportSettings.md)。

    {admonition} 请自己切换回闭环
    :class: important
    重复读数删除后，**AAPS** 不会自动返回**闭环**模式。 Tap the BG circle on the main screen and select **Closed Loop** again.

##### 平坦的血糖数据

对于某些血糖来源（Libre 1、AiDEX、Glutec、Medtronic 以及不报告传感器类型的来源），**AAPS** 还会检查没有变化的读数：如果您的血糖在 45 分钟内变化小于 2 mg/dL（0.1 mmol/L），这些数据会被视为错误数据。此时血糖来源快捷方式会显示红色的平坦趋势标记，闭环会停止任何高临时基础率，并且在读数重新变化之前不输注矫正胰岛素。请检查您的传感器和发送读数的应用。

##### 不规则的血糖数据

当读数到达的间隔不规则或部分读数缺失时，**AAPS** 会根据已有的读数重新计算 5 分钟间隔的数值。例如在更换传感器之后，或者使用 Libre 传感器时（其时间每隔几个小时会偏移一两分钟），就会发生这种情况。闭环会继续工作，您不需要采取任何操作。 **AAPS** 4 不再为此显示黄色警告标志。

(aaps-screens-current-profile)=

#### 当前配置文件

The current profile is displayed in the pill at the top, next to the star icon.

点击配置文件名称可打开[配置文件界面](#aaps-screens-profile)，您可以在其中查看配置文件详情并[在不同的配置文件之间切换](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)。 While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's profile percentage (see [Changing the running scene](#scenes-change-running)).

要**更改配置文件百分比**（及其持续时间），请点击配置文件名称，然后点击配置文件界面右下角的圆形 **▶**（激活）按钮。在 **AAPS** 3.x 中，长按配置文件名称会打开此界面；在 **AAPS** 4 中，长按没有任何作用。分步说明：[更改配置文件百分比](#ProfileSwitch-change-percentage)。

![带有生效中的配置文件切换的配置文件](../images/main/main_profile_switch.png)

1. 使用标准配置文件激活时的常规显示。
2. Profile switch with a specific percentage of 90% and a remaining duration of 9 minutes — the star and the profile name turn yellow while a temporary profile switch is running, and a darker shade grows over the pill as its time passes.
3. 时间偏移为 1 小时、剩余时长为 9 分钟的配置文件切换。

(aaps-screens-target)=

#### 血糖控制目标值

![临时目标剩余时长](../images/main/main_temp_target.png)

The current target blood glucose level is shown in the target chip, under IOB and COB.

Tap the target chip to open the **[Temporary Target](../DailyLifeWithAaps/TempTargets.md)** screen. While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's target (see [Changing the running scene](#scenes-change-running)).

1. 常规显示：您的配置文件中设置的目标范围。
2. 如果设置了临时目标，标签会以所用预设的颜色显示该预设的图标，并在括号中显示剩余时间（分钟）。

The chips have no colored background. The temp target chip gets a faint track while a temp target runs, and a darker shade grows over it as time passes, like a progress bar.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### 动态目标调整的可视化

当使用[SMB算法](#Config-Builder-aps)和[Autosens](#Open-APS-features-autosens)功能时，**AAPS**可以根据敏感性动态调整目标。

在 [OpenAPS SMB 设置](#Preferences-openaps-smb-settings)中启用以下一个或两个选项：

* “敏感时提高目标”和/或
* “抗药时降低目标”

如果 **AAPS** 检测到胰岛素抵抗或胰岛素敏感性升高，目标将与配置文件中设置的不同，显示的目标会改变颜色来表示这一调整。

(aaps-screens-iob-cob-basal-sens)=

#### IOB、COB、基础率和灵敏度

![IOB、COB、基础率和灵敏度](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulin on board - amount of active insulin inside your body, shown as a big number beside BG  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * 如果最近有一段时间基础量减少，IOB可能为负数。
    * Tap IOB to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **COB**: [carbs on board](../DailyLifeWithAaps/CobCalculation.md) - yet unabsorbed carbs you have eaten before, shown as a big number next to IOB 
    * Carbs you entered for a later time are not counted in COB yet. They are shown in the place of the COB name, for example **50 g later**.
    * **slow absorption** under the COB value means that your carbs were absorbed more slowly than **AAPS** expects during more than a quarter of the last hour, so COB may be too high. It is the same rule as the [warning of the bolus calculator](#AapsScreens-wrong-cob-detection).
3. The **insulin now** chip shows what the loop does with insulin now: a small icon, the temporary basal as a percentage of your profile basal (**100%** when the profile basal is running), and the SMB given by the last loop run, for example **0% +0.4 U**. The icon is a small IOB area with an arrow next to it. When the loop adds insulin (more basal, or an SMB), the area rises and the arrow points **up**. When the loop removes insulin (less basal), the area falls and the arrow points **down**. With no change the area is flat and faint, and an equals sign replaces the arrow.
4. The **sensitivity** chip shows the result of [Autosens](#Open-APS-features-autosens) in words: **Resistant +5%** when insulin works weaker than your profile expects (the loop uses more), **Sensitive −10%** when it works stronger (the loop uses less), **Normal** when it is less than 5% away from your profile, and **Off** when Autosens is off or has no result yet. Tap it for the details (second dialog in the picture): the dialog starts with a plain sentence, for example *Insulin works about 5% weaker than your profile expects. The loop uses about 5% more.*, then shows the Autosens value and the profile and effective ISF. With [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) it reminds you that the ISF in use also changes with your BG. 如果闭环使用的数值与最近一次 Autosens 结果不同（例如因为临时目标改变了您的灵敏度），对话框还会将该数值显示为**算法中的 Autosens**。

The IOB dialog, opened by tapping IOB:

![显示大剂量 IOB 和基础 IOB 的 IOB 对话框](../images/main/main_chip_iob.png)

Tap the insulin now chip to see the temporary basal rate that is running, when it started and how long it has been running:

![临时基础率对话框](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### 需要碳水

![Carbs required shown above the COB value](../images/main/main_screen_carbs_required.png)

当参考设计检测到需要碳水时，会给出碳水建议。 The amount, for example **45 g required**, takes the place of the COB name above the COB value. If you also entered carbs for a later time, the required carbs are shown, because they are what to do now.

这是当oref算法认为它不能通过零临时基础率来拯救你，你需要碳水来修复时。

碳水通知比大剂量计算器的通知更复杂。您可能会看到碳水建议，而大剂量计算器并没有显示缺少碳水。

如果需要，可以将碳水通知推送到Nightscout，在这种情况下，将显示并广播公告。

(aaps-screens-status-lights)=

### C 部分 - 状态行

![状态行](../images/main/main_status_row.png)

状态行会对以下内容给出可视警告

* 管路使用时间
* 胰岛素使用时间（储药器已使用的天数）和储药器余量（单位）
* 探头使用时间
* 泵电池使用时间和电量（%）

如果超过阈值警告，值将以黄色显示。

如果超过临界阈值，值将以红色显示。

无论屏幕大小，使用时间总是以简短形式显示：第一天显示 *4h*，之后显示 *3d4h*。

阈值可以通过状态行**展开**时（右侧的箭头）显示的小**设置**图标来更改——请参阅[状态指示灯](#Preferences-status-lights)。

展开的状态面板中，部分行的末尾还有一个按钮，用于记录更换，这会重置对应的使用时间：**传感器**行上的**添加**会记录一次传感器植入。如果您的泵支持，**输注导管**（或**贴片泵**）行和**胰岛素**行上会出现**充盈/填充**，**泵电池**行上会出现**添加**。

![展开的状态面板：输注导管行和胰岛素行上有充盈/填充，传感器行和泵电池行上有添加](../images/main/main_status_row_expanded.png)

根据你使用的泵，你可能不会看到所有这些图标。

(screens-sensor-level-battery)=

#### 传感器电量

适用于带有额外发射器（如MiaoMiao 2）的CGM。（技术上，传感器必须向 xDrip 发送电池电量信息。）

阈值可以在[状态指示灯](#Preferences-status-lights)中设置。

(aaps-screens-main-graph)=

### D 部分 - 主图表

![主图表](../images/main/main_graph.png)

该图表显示从连续血糖监测（CGM）读取的血糖（BG）。

在图表上使用滑动和双指缩放手势可以更改显示的时间范围。

The green area shows your [range for visualization](#Preferences-range-for-visualization), between the LOW and the HIGH marks. 网格以淡色的点显示。 A BG value drawn as a ring, not as a filled dot, is an estimate that **AAPS** added to fill a gap between two readings; its color still shows low, in range or high.

此图表上还显示以下信息：

* Basal: drawn at the bottom of the graph, under the LOW mark (see [Basals](#aaps-screens-basals) below)
* 手动大剂量：血糖曲线正上方的蓝色三角形，向下指向当时的读数，并显示胰岛素量
* 碳水化合物记录：血糖曲线正下方的橙色三角形，向上指向该读数，并显示碳水化合物量。与大剂量一起输入的一餐看起来像一个被读数分成两半的标记。
* 三角形有三种大小（小、中、大），根据其数量与当天最大数量的比较来决定。如果当时没有血糖读数（传感器数据中断），三角形会画在图表底部。
* The amount of a bolus is written above its triangle, and the amount of carbs below its triangle. When markers are too close together, an amount may be left out: press and hold the graph to see it.
* [SMB](#Open-APS-features-super-micro-bolus-smb)：图表底边上较小、颜色较浅的蓝色三角形，尖端向上
* 指血检查和校准：画在各自的实测值处，显示数值，并用一条点线连接到传感器曲线，便于您进行比较
* 配置文件中定义的目标或经临时目标修改的目标：柔和的灰色区带
* 配置文件切换：图表顶部的星形图标

血糖图表上方的细条显示：

* 闭环状态：当[运行模式](#AapsScreens-loop-status)不是闭环时，会显示浅色：蓝色 = 开环，紫色 = LGS，红色 = 闭环已禁用，黄色 = 闭环已暂停，灰色 = 泵已断开，橙色 = 超级大剂量。这些变更的历史记录列在[运行模式](#AapsScreens-running-mode)中
* 通告、运动或备注等事件，显示为灰色图标。会互相重叠的图标会合并为一个图标，并显示事件的数量。点击图标或颜色可查看其含义。

The dots that show where **AAPS** had to guess the carb absorption (COB failover, see [COB calculation](../DailyLifeWithAaps/CobCalculation.md)) are on the COB line of the COB graph.

点击图表中的**指血检查**可查看其数值，以及您写下的备注（如果有）。

(aaps-screens-graph-press-and-hold)=

#### 查看某一时间点的数值

**按住**血糖图表片刻，可查看某个读数的数值。一个圆点标记最近的读数，所有图表中都会在该时间画一条虚线，图表顶部的弹出框会显示：

* 时间和血糖值
* 该时间的 IOB、COB（仅当大于 0 g 时）和基础率——基础率图标会显示当时是否有临时基础率在运行，与主界面上相同
* 该时间的任何大剂量、SMB 或碳水化合物，使用与图表中相同的三角形

手指保持在屏幕上并向左或向右移动，可以从一个读数移到下一个读数。每到一个读数，您都会感到轻微的振动，并且在此期间图表不会滚动。手指离开后，弹出框会保留 2 秒。

这在血糖图表下方的[附加图表](#aaps-screens-additional-graphs)（IOB、COB……）上的操作方式相同：按住其中任意一个即可。

![按住血糖图表：弹出框显示时间、血糖、IOB 和基础率](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### 时钟变更

当手机时钟跳变时（例如夏令时切换或进入新时区），血糖图表中会用一条垂直虚线标记那个时刻，虚线底部有一个小时钟图标。同样的虚线也会贯穿下方的[附加图表](#aaps-screens-additional-graphs)。

![时钟变更标记：一条带时钟图标的虚线，位于“现在”线旁边](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### 激活可选信息

按下图表右上角的**铅笔**图标可打开图表设置：

![主图设置](../images/main/main_graph_settings.png)

* **图表高度**用于调整图表的高度。
* **ACT** 会叠加显示胰岛素活性曲线：一条黄绿色实线 <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span>（不要与黄色点线的 UAM 预测混淆）
* **PRED** 会叠加显示[预测线](#aaps-screens-prediction-lines)（见下文）

(aaps-screens-prediction-lines)=

#### 预测线

当 **PRED** 打开时，AAPS 会在“现在”线的右侧以**点线**画出预测。每条预测线都有自己的颜色。深色主题使用相同颜色的较浅色调，位于绿色目标范围内的线看起来会略偏绿。

| 线条            | 亮色主题                                                                                                                              | 暗色主题                                                                                                                               | 预测内容          |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| **IOB**（蓝色）   | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | 仅胰岛素          |
| **COB**（橙色）   | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | 活性碳水化合物       |
| **UAM**（黄色）   | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | 未报备进餐         |
| **ZT**（青色）    | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | 零临时基础率（停止胰岛素） |
| **aCOB**（浅橙色） | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | 仅限较旧的 AMA 算法  |

当两条预测给出相同的数值时，它们的圆点会重叠，您只能看到其中一种颜色（例如血糖平稳时，UAM 覆盖在 IOB 上）。

* **COB** 线（橙色）：[活性碳水化合物](CobCalculation.md)（在整个 AAPS 中，COB 和碳水化合物都使用橙色）
    
    此预测线显示基于当前**配置文件**设置，假设由于碳水吸收的偏差保持恒定，你的BG（而不是COB本身！）将走向何处。此线仅在已知COB时出现。

* **IOB** 线（蓝色）：活性胰岛素（在整个 AAPS 中，IOB 和胰岛素都使用蓝色）
    
    这条预测线显示了仅在胰岛素影响下会发生的情况。例如，如果你注入了一些胰岛素但没有摄入任何碳水化合物。

* **ZT** 线（青色）：零临时基础率（如果设置 0% 临时基础率时的预测血糖）
    
    此预测线显示如果泵停止所有胰岛素输送（0% TBR），BG轨迹线将如何变化。该线一旦升到您的目标以上就会停止。
    
    *当使用[SMB](#Config-Builder-aps)算法时，此线才会出现。*

* **UAM** 线（黄色）：[未报备进餐](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    未报备进餐（UAM）是指检测到由于进餐、肾上腺素或其他因素导致的血糖显著升高。预测线类似于**橙色的COB线**，但它假设偏差将以恒定速率逐渐减小（通过延长当前的降低速率）。
    
    *只有当使用 [SMB](#Config-Builder-aps) 算法、在 OpenAPS SMB 设置中打开了**启用 UAM**，并且血糖上升超过仅由胰岛素能解释的程度时，这条线才会出现。*

* **aCOB** 线（浅色、半透明的橙色）：加速的碳水化合物吸收
    
    与 COB 类似，但假设碳水吸收速率固定为 10 mg/dL/5m（0.555 mmol/L/5m）。已弃用且用途有限。
    
    *当使用较旧的[AMA](#Config-Builder-aps)算法时，此线才会出现。*

通常，你的实际血糖曲线会落在这些线的中间，或接近与你的情况最接近的假设线。

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### AAPS 如何将预测转化为给药决定

AAPS 不会只根据您当前的血糖来给药——在每个闭环周期（大约每 5 分钟），它会同时查看上面所有的预测线，并计算出最安全的做法。

核心规则是**安全第一**：如果*任何*一条预测线在任何时间段内低于您的低血糖安全阈值，AAPS 就会设置零临时基础率（0% 临时基础率）并停止输注更多胰岛素，即使您当前的血糖很高。只有当每条预测线都保持在该阈值以上时，AAPS 才会考虑输注更多胰岛素。

当可以安全地输注更多胰岛素时，AAPS 会查看综合预测中血糖最终预计会到达的位置（**最终血糖**），并计算需要多少矫正量才能使最终血糖回到目标——通过提高临时基础率来输注，或者（如果启用了 oref1/[SMB](#Open-APS-features-super-micro-bolus-smb) 算法）以一个小的即时大剂量来输注。如果血糖现在很高，但已经在自行充分下降，AAPS 会暂缓输注，甚至可能降低基础率，而不是增加胰岛素，因为增加的胰岛素只会让之后的低血糖更低。

有关此决策逻辑的实例和真实截图，请参阅[临床医生指南中的给药场景](#clinicianguide-dosing-scenarios)——这些内容是为临床医生编写的，但适用于所有 AAPS 用户。

*有关这些预测以及由此产生的给药决定如何计算的完整技术说明，请参阅 [OpenAPS 的 determine-basal 文档](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html)。*

(aaps-screens-basals)=

#### 基础率

The basal is drawn at the bottom of the BG graph, in a paler blue, so that it stays under the LOW mark: the highest basal in view reaches a little more than half of the LOW mark.

**蓝色实线**表示泵的基础输送，并反映实际输注随时间的变化。它下方的区域有淡淡的填充色。

**蓝色虚线**表示没有临时基础率（TBR）调整时的基础率。

#### 活动

**细黄线**显示胰岛素的活动。

它基于如果没有其他因素（如碳水）存在，你体内的胰岛素预期会使BG下降的程度。

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### E 部分 - 附加图表

您可以在主图表下方启用附加图表。在[简单模式](#preferences-simple-mode)下，附加图表是预设的，不能更改。如果希望设置自己的附加图表配置，请关闭**简单模式**。

附加图表跟随主图表：当您滚动或缩放血糖图表时，它们会一起移动。在附加图表上横向拖动也会滚动所有图表。它们没有自己的时间标签——请在血糖图表上读取时间。

要配置附加图表，请按下其右上角的**铅笔**图标：

![附加图表设置](../images/main/main_additional_graph_settings.png)

选择与您想在此图表上看到的数据对应的标签；**删除**按钮会删除该图表。

新安装的 **AAPS** 在血糖图表下方没有其他图表，因为血糖图表已经显示基础率、大剂量、SMB 和碳水化合物。如果您以前使用过 **AAPS**，您的图表会保留：更新后，血糖图表下方仍会显示 IOB（含活动度）和 COB。

要再创建一个图表，请按下最后一个图表下方的**添加图表**，并以同样的方式选择它的标签：

![添加图表](../images/main/graph_add.png)

新图表会添加在其他图表下方——这里是第二个附加图表，带有 **SENS%** 和 **DEV**：

![带有第二个附加图表的主界面](../images/main/main_screen_additional_graph.png)

大多数用户发现以下附加图表配置足够：

* 图 1：IOB、BAS
* 图 2：COB、灵敏度变化
* 图 3：偏差和 BGI。

#### 绝对胰岛素（ABS）

包括大剂量**和基础量**的活性胰岛素。

(aaps-screens-iob)=

#### 活性胰岛素（IOB）

显示您体内已有的胰岛素（= 您体内活跃的胰岛素）。它包括来自大剂量和临时基础率的胰岛素（**但不包括在您的配置文件中设置的基础率**）。

如果在胰岛素作用持续时间（DIA）内没有[SMB](#Open-APS-features-super-micro-bolus-smb)、没有大剂量也没有临时基础率（TBR），那么这个值就会是零。

SMB 在[血糖图表](#aaps-screens-main-graph)底边上显示为蓝色小三角形，有三种大小，根据其数量与当天最大 SMB 的比较来决定。

如果长时间没有大剂量且零/低临时基础量，IOB可能为负数。

衰减取决于您的 [DIA 和胰岛素类型设置](#Config-Builder-insulin-dia)。

#### 活性碳水化合物（COB）

显示你体内的碳水（= 体内尚未衰减的碳水）。

衰减取决于[算法检测到的偏差](../DailyLifeWithAaps/CobCalculation.md)。

如果它检测到比预期更高的碳水吸收率，将给予胰岛素，这将增加IOB（或多或少，取决于你的安全设置）。

#### 灵敏度变化（SENS%）

显示[Autosens](#Open-APS-features-autosens)检测到的灵敏度。

灵敏度计算的是运动、激素等导致的胰岛素敏感性。

请注意，您需要在[目标8](#objectives-objective8)中才能允许灵敏度检测/[Autosens](#Open-APS-features-autosens)自动调整胰岛素的输送量。在达到该目标之前，图表中的线条仅用于显示信息。

### 可变灵敏度（VSENS）

显示由[DynamicISF](../DailyLifeWithAaps/DynamicISF.md)算法计算的敏感度参数。仅在使用此功能时显示数据。

(screen-heart-rate-steps)=

#### 心率（HR）和步数

使用[Wear智能手表](../WearOS/WearOsSmartwatch.md)时可能获取此类数据。需在**AAPS** Wear应用中启用这些功能并授予健康数据权限。

步数以柱形显示，心率以曲线显示，手表没有发送数据的地方曲线会断开。

#### 偏差（DEV）

* **灰色**条显示由于碳水引起的偏差。
* **绿色**条显示BG高于算法预期。绿色条用于在[Autosens](#Open-APS-features-autosens)中增加抗药性。
* **红色**条显示BG低于算法预期。红色条用于在[Autosens](#Open-APS-features-autosens)中增加敏感性。
* **黄色**条显示由于UAM引起的偏差。
* **黑色**条显示未考虑用于敏感性的小偏差。

#### 血糖影响（-BGI）

此线显示仅基于胰岛素活动，BG“应该”上升或下降的程度。

![偏差和 BGI](../images/main/graph_dev_bgi.png)

将BGI线和偏差条一起显示是一个好主意。它们使用相同的刻度，但与其他可选数据的刻度不同，因此最好将它们显示在单独的图表上，如上图所示。比较BGI线和偏差条是了解**BG**如何波动的另一种方法。这里，在标记为 **1** 的时间，偏差条远高于 BGI 线：血糖上升超过了仅由胰岛素活性能解释的程度（例如在吃碳水化合物之后）。在标记为 **2** 的时间，偏差条低于零（红色）：血糖低于算法的预期。

### F 部分 - 快速启动器工具栏

![快速启动器工具栏](../images/main/main_quicklaunch_toolbar.png)

屏幕底部的浮动工具栏中有您的**[快速启动器](../DailyLifeWithAaps/QuickLaunch.md)**操作。小**齿轮**会打开快速启动器配置，您可以在其中选择显示哪些按钮（治疗、护理记录条目、CGM 操作、**管理**面板中的界面、[快速向导](../DailyLifeWithAaps/QuickWizards.md)按钮、[情景](../DailyLifeWithAaps/Scenes.md)等）。

上图显示了一个典型的配置：**胰岛素**、**碳水**和**大剂量向导**。

当泵处于**断开**状态时，治疗按钮会保留在工具栏中，例如用于记录用胰岛素笔注射的胰岛素（请参阅下文的[胰岛素](#aaps-screens-buttons-insulin)）。同样的操作也可以在底部导航栏的[治疗面板](#aaps-screens-treatments-sheet)中找到。

(aaps-screens-buttons-insulin)=

#### 胰岛素

![胰岛素对话框](../images/v4/Screens/insulin_dialog.png)

在不使用[大剂量计算器](#aaps-screens-bolus-wizard)的情况下给予一定量的胰岛素。

启用**开始“马上吃饭”临时目标**后，您可以自动启动[马上吃饭临时目标](#TempTargets-eating-soon-temp-target)。

如果您不想通过泵输注大剂量，而只想记录胰岛素量（例如用胰岛素笔注射的胰岛素），请启用“**仅记录大剂量数值(泵不会输注)**”。另外还有一个**时间**行，默认设为**现在**，可让您记录过去进行的胰岛素注射：使用 **-** / **+** 来更改，或点击箭头图标输入分钟数或选择日期和时间。

![折叠的时间行](../images/v4/Screens/insulin_dialog_record_only_time.png) ![用箭头图标打开的时间行](../images/v4/Screens/insulin_dialog_time_open.png)

您可以使用 **+0.5 / +1.0 / +2.0** 按钮快速增加胰岛素量。增量值可以在[大剂量向导设置](#Preferences-deliver-this-part-of-bolus-wizard-result)中更改。

当泵已暂停或断开时，也可以使用胰岛素对话框，例如记录用胰岛素笔注射的胰岛素。在这种情况下，“**仅记录大剂量数值(泵不会输注)**”会被强制打开（以红色显示），并出现额外的字段，用于选择胰岛素类型以及为过去进行的注射设置**时间**偏移：

![泵断开时的胰岛素对话框](../images/main/insulin_dialog_pump_disconnected.png)

#### 碳水化合物

![碳水化合物对话框](../images/v4/Screens/carbs_dialog.png)

要记录碳水而不给予大剂量。

某些[预设的临时目标](#TempTargets-hypo-temp-target)（低血糖、马上吃饭、活动）可以直接通过顶部的开关启动。

**碳水时间**：您将在何时吃 / 已在何时吃了碳水化合物。

**持续时间**：用于[“扩展碳水化合物”](ExtendedCarbs.md)。此行是折叠的，这样您就不会误把克数输入到这里：使用 **-** / **+** 来更改，或点击箭头图标打开它并输入数值。

您可以使用 **+5 / +10 / +20** 按钮快速增加碳水化合物量。

#### 快速向导

通过一个预先配置的按钮，轻松输入碳水化合物量并设置计算基础。

详细信息在[快速向导](../DailyLifeWithAaps/QuickWizards.md)中设置。

(aaps-screens-treatments-sheet)=

### G 部分 - 底部导航栏

底部导航栏可以打开：

* **治疗**——包含您的治疗操作的快速操作面板：
    
    ![治疗面板](../images/v4/Screens/treatments_sheet.png)

* **Scenes** — opens a sheet with the running scene or the [Ongoing scene](#scenes-ongoing) at the top, then your [scenes](../DailyLifeWithAaps/Scenes.md) and the **Automation** rules marked as **User action**. You start them from here; items that cannot start right now are dimmed, with the reason. 面板顶部的**铅笔**会打开**管理 → 情景**。

* **管理**——管理 **AAPS** 中所有内容的中心：配置文件、胰岛素设置、临时目标、快速向导、情景、自动化、食物、部位轮换、胰岛素泵和已授权的客户端。它们下方是设备和基础率操作，例如传感器植入和临时基础率。有些项目只有在适用于您的设置时才会出现——例如充盈/填充和更换电池取决于您的泵，而临时基础率、扩展大剂量和护理记录条目在[简单模式](#preferences-simple-mode)下是隐藏的：
    
    ![管理面板](../images/v4/Screens/manage_sheet.png)

* **目标**——您在[目标（Objectives）](../SettingUpAaps/CompletingTheObjectives.md)中的进度；标记显示已完成的数量。所有目标完成后，此项目会消失，并且在 **AAPSClient** 上不显示。

(aaps-screens-notifications)=

#### 通知

底部栏上方右侧可能会出现一个**通知气泡**。它汇集了 **AAPS** 的当前通知；小数字表示通知的数量。它的颜色跟随最重要的一条通知：紧急消息为红色，普通讯息为绿色。

![带有通知气泡的主界面](../images/main/main_screen_notification_bubble.png)

点击气泡可打开**通知**面板。每条消息都显示其产生的时间。按下消息下方的**关闭**可将其移除；有些消息带有另一个按钮，可带您前往需要注意的设置。

![带有一条消息及其关闭按钮的通知面板](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## 大剂量向导

![大剂量向导](../images/v4/Screens/bolus_wizard.png)

当你想要给一个餐时大剂量（bolus）时，通常会在这里进行。

### I部分

**计算**标题显示计算出的大剂量。如果活性胰岛素量超过了计算后的大剂量，那么它将仅显示仍需的碳水化合物量。

无论您当前的**血糖**是多少，都可以使用大剂量计算器，包括血糖过高或过低时。如果**血糖**高于目标，会在餐时大剂量中加入矫正量。如果**血糖**低于目标，大剂量会减少；如果活性胰岛素已经超过需要的量，计算器会告诉您还需要多少碳水化合物，而不是建议输注胰岛素。

标题下方的图标行显示哪些输入参与计算（血糖、趋势、IOB、临时目标、COB）。按下图标可在计算中启用 / 禁用该项；**(i)** 图标会显示计算背后的详细数值。

#### COB和IOB的组合及其含义

* 出于安全原因，启用 COB 时不能禁用 IOB 输入，否则 **AAPS** 不会考虑已经输注的胰岛素，您可能会面临胰岛素过多的风险。
* 如果您同时启用 COB 和 IOB，会考虑尚未被胰岛素覆盖的未吸收碳水化合物，以及以 TBR 或 SMB 方式输注的所有胰岛素。
* 如果您只启用 IOB 而不启用 COB，**AAPS** 会考虑已经输注的胰岛素，但不会用它来抵消仍待吸收的碳水化合物。这会导致出现“缺少碳水化合物”的通知。
* 如果您在餐时大剂量后不久为**额外的食物**输注大剂量（例如额外的甜点），**禁用所有输入**可能会有帮助。这样，只有新的碳水化合物会被添加，因为主餐不一定会被完全吸收，所以在餐后大剂量之后不久，IOB（体内剩余胰岛素量）不会与COB（体内剩余碳水化合物量）准确匹配。
* 出于安全原因，只有当您手动启用**临时目标**输入时，它才会被计入计算。

(AapsScreens-section-j)=

### J 部分 - 输入字段

在**碳水化合物**字段中，输入您估计要为其输注大剂量的碳水化合物量（**以克为单位**）；下方的 **+** 按钮可快速增加碳水化合物。 **AAPS** 只使用克：如果您用面包单位或交换份（*例如* DAFNE “CHO” 交换份）计算，请在输入前先换算为克。请参阅配置文件页面上的[关于面包单位的说明](#your-aaps-profile-insulin-to-carbs-ratio)。

#### 碳水类型：面包、蛋糕或披萨

在**碳水化合物**字段下方，**面包**、**蛋糕**和**披萨**按钮告诉 **AAPS** 这顿饭的吸收速度。选择**蛋糕**和**披萨**时，大剂量现在只覆盖一部分碳水化合物，其余部分稍后作为扩展碳水（eCarbs）添加。有关百分比和时间，请参阅扩展碳水化合物页面上的[碳水类型：面包、蛋糕或披萨](#AapsScreens-carbs-type)。

如果您出于某种原因想修改最终剂量，可以使用**修正**行。

只有**碳水化合物**字段始终是打开的。其他行（**修正**、**碳水时间**、**血糖**和**使用百分比**）是折叠的：它们显示数值以及 **-** / **+** 按钮，因此您可以小幅调整数值。点击箭头图标可打开某一行并输入数值，再次点击可关闭该行。这样可以避免误把克数输入到**修正**字段中。

![大剂量向导中的折叠行](../images/v4/Screens/bolus_wizard_bottom.png)

点击**配置文件**行的任意位置可打开您的配置文件列表，然后点击一个名称，即可在本次计算中使用该配置文件。

![大剂量向导中的配置文件列表](../images/v4/Screens/bolus_wizard_profile_list.png)

**碳水时间**字段用于预先注射大剂量，这样您可以告诉系统，在预期摄入碳水化合物之前会有一段时间的延迟。如果您是为了之前摄入的碳水化合物而注射大剂量，您可以在此字段中输入负数。

**设置闹钟**（进餐提醒）：当输入未来的碳水时间时，会出现“**设置闹钟**”开关，以便在指定时间提醒您吃下已输入 **AAPS** 的碳水化合物：

![为未来的碳水化合物设置闹钟](../images/v4/Screens/bolus_wizard_set_alarm.png)

提醒在大剂量输注完成后开始。提醒运行期间，主界面上的**吃饭时间**栏会倒计时，并带有**停止**和 **+5 min**。 **+5 min** 会将等待结束时间推迟五分钟，该栏会显示总等待时间。时间到了时，提醒会用它自己的声音响起，是一种柔和的厨房计时器声音。除了**静音警报**（界面保持打开）和**静音并关闭**外，警报界面还提供 **+5 min**，用于开始新的五分钟等待。响过之后，该栏显示*时间结束*，并带有 **+5 min** 和**关闭**；**静音并关闭**也会移除该栏。提醒运行期间，手机上的通知会显示提醒何时响起，例如*在 19:25 响铃*，并在标题中显示剩余时间；手表不会再次显示此通知。该栏和警报也会显示在 **AAPSClient** 和[手表](#WearOsSmartwatch-wizard-carb-time)上。该提醒不会在手机的时钟应用中创建计时器。如果 Android 不允许 **AAPS** 设置闹钟，向导会要求您在 Android 设置中为 **AAPS** 允许*闹钟和提醒*。过去的碳水时间不会提供铃铛图标。

![主界面上的吃饭时间栏，带有 +5 min 和停止](../images/main/main_eat_reminder_bar.png)

![吃饭时间警报界面：+5 min、静音警报、静音并关闭](../images/main/eat_reminder_alarm.png)

**血糖**字段通常已自动填入 CGM 的最新读数。如果您没有正在工作的 CGM，则该字段将为空。当读数是最近的读数时，**血糖**行保持折叠。向导打开期间，该字段会跟随新的读数更新，直到您自己更改它。

底部的结果按钮显示建议的大剂量；按下它后，在输注任何胰岛素之前都会要求确认。在等待确认期间，闭环不会输注 SMB，因此您确认的大剂量仍然是正确的。如果此时正在输注 SMB，**确定**会等到它完成。

需要了解：

* 如果计算出的大剂量超过您的**[最大大剂量限制](#Preferences-maximum-bolus)**，它会被降低到最大大剂量，并且确认界面会显示警告“已应用大剂量限制”。而[快速向导](../DailyLifeWithAaps/QuickWizards.md)则会被拒绝。
* 当大剂量只被记录时（例如泵断开期间），“**仅记录大剂量数值(泵不会输注)**”警告会保留在对话框顶部，滚动时也是如此。
* 您手动输注的大剂量优先于正在等待输注的 [SMB](#Open-APS-features-super-micro-bolus-smb)：该 SMB 会被放弃，闭环会重新计算。如果此刻正在输注 SMB，您的大剂量会被拒绝，并显示消息“当前正在输注 SMB。请在其完成后再试。”不会输注任何胰岛素，与该大剂量一起输入的碳水化合物也不会被保存：请稍等片刻后重新输入。

(AapsScreens-wrong-cob-detection)=

#### 错误的COB检测

![碳水化合物缓慢吸收](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

如果您在使用大剂量向导后看到上述警告，那么**AAPS**已检测到计算出的COB（体内剩余碳水化合物量）值可能不正确。因此，如果您想在之前包含COB（体内剩余碳水化合物量）的餐后再次注射大剂量，您应该注意避免过量用药！

有关详细信息，请参阅[COB计算页面](#CobCalculation-detection-of-wrong-cob-values)上的提示。

在找 **AAPS** 3.x 的**手动操作**标签页吗？它的功能已移到主界面、**管理**面板和快速启动器工具栏中：请参阅[手动操作标签页去哪儿了？](#screens-action-tab)。

(aaps-screens-careportal)=

## 护理记录条目

[状态行](#screens-sensor-level-battery)中显示的使用时间和余量（传感器、胰岛素、输注导管、泵电池）基于护理记录条目：**充盈/填充**（记录泵输注部位和储药器的更换）、**传感器植入**和**泵电池更换**。

您可以在主界面上展开的状态面板中、在**管理**面板中，或通过[快速启动器](../DailyLifeWithAaps/QuickLaunch.md)按钮记录它们。

**充盈/填充**会记录泵输注部位更换和/或储药器更换，并可以输注充盈量：

![充盈/填充对话框](../images/dialogs/prime_fill.png)

**传感器植入**和**泵电池更换**只需要输入事件的时间：

![传感器植入对话框](../images/dialogs/sensor_insert.png)

![泵电池更换对话框](../images/dialogs/pump_battery_change.png) 运动、通告、问题和备注条目对应 Nightscout 护理记录，是特殊形式的备注。

在**管理**面板中向下滚动并按下**护理记录**，即可显示这些条目：**指血检查**、**备注**、**运动**、**问题**和**通告**。

![管理面板中的护理记录部分](../images/v4/Screens/manage_sheet_careportal.png)

**指血检查**、**问题**和**通告**可让您输入血糖值（来自血糖仪、传感器或其他来源）、备注和事件的时间。在**问题**和**通告**中，血糖行是折叠的，并在数值旁边显示测量类型：如果您更改数值，类型会从**传感器**变为**血糖仪**。

![带有折叠血糖行的问题对话框](../images/dialogs/careportal_question.png)

![指血检查对话框](../images/dialogs/careportal_bg_check.png)

**备注**和**运动**可让您输入持续时间（折叠行：使用 **-** / **+**，或点击箭头图标输入）、备注和事件的时间：

![运动对话框](../images/dialogs/careportal_exercise.png)

在所有这些对话框（**充盈/填充**、**传感器植入**、**泵电池更换**和护理记录条目）中，事件时间使用与[胰岛素对话框](#aaps-screens-buttons-insulin)和大剂量向导相同的**时间**行：使用 **-** / **+** 以 5 分钟为步长调整时间（最早一周前，最晚 12 小时后），或点击箭头图标选择任意日期和时间。

## 部位轮换

**管理 → 部位轮换**会在身体图上记录每个输注导管和传感器的放置位置，以便您轮换部位：请参阅“泵和输注导管”页面上的[部位轮换](#Aapsscreens-site-rotation)。

**TDD**（每日总剂量）以及基础率/大剂量比例的经验法则，在[统计中的胰岛素标签页](#reviewing-tdd)中有说明。

(AapsScreens-insulin-profile)=

## 胰岛素

![胰岛素界面](../images/manage/insulin_profile.png)

**管理 → 胰岛素设置**会显示并管理您的胰岛素配置。每个配置都显示在一张卡片上，带有其**峰值时间**和 **[DIA](#Config-Builder-insulin-dia)**；正在使用的配置标记为**激活**。卡片下方显示活性曲线。除正在使用的配置外，您可以编辑任何配置的昵称、峰值和 DIA：要更改正在使用的胰岛素，请[添加一个新配置并激活它](#Config-Builder-insulin-change-active)。

请参阅[胰岛素作用持续时间](#Config-Builder-insulin-dia)，了解它是什么以及如何设置。

## 泵状态

![虚拟泵状态界面](../images/v4/Pumps/virtual_pump_screen.png)

**管理 → 胰岛素泵**（或**配置 → 胰岛素泵 → 打开插件**）会显示您的泵的状态：上次连接、基本基础率、电池、储药器……

* 显示的信息取决于您的泵型号。
* 有关详细信息，请参阅[泵页面](../Getting-Started/CompatiblePumps.md)。

## 闭环、AMA / SMB

**配置 → 闭环 → 打开插件**（以及**配置 → APS → 打开插件**）会显示算法计算的详细信息，以及 **AAPS** 为什么这样做：上次运行、由此产生的请求以及约束条件。**闭环**界面只列出实际限制了所输注的临时基础率或 SMB 的约束条件（如果不允许闭环，还会列出原因）；**APS** 界面则列出参与计算的所有约束条件。

每次系统从CGM获取新读数时，都会运行计算。

有关更多详细信息，请参阅[配置页面的 APS 部分](#Config-Builder-aps)。

(aaps-screens-profile)=

## 配置文件

![配置文件](../images/screens/Screenshots_Profile.png)

**管理 → 配置文件**（或点击主界面上的配置文件名称）会打开配置文件界面：您的配置文件以可滑动的卡片轮播显示，并带有添加、编辑、克隆、删除和**激活**配置文件的按钮。

配置文件包含有关你的个人糖尿病设置的信息，有关更多信息，请参阅详细的**[配置文件](../SettingUpAaps/YourAapsProfile.md)**页面。

## 自动化

![自动化](../images/v4/Screens/automation_overview.png)

**管理 → 自动化**会列出您的自动化规则。请参阅[专用页面](../DailyLifeWithAaps/Automations.md)。

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**配置 → 通讯 → NSClientV3 → 打开插件**会显示与您的 Nightscout 站点的连接状态：URL、websocket 状态、队列以及同步活动日志。

可以在 [NSClient 设置](#Preferences-nsclient)中更改设置。

有关故障排除，请参阅此[页面](../GettingHelp/TroubleshootingNsClient.md)。

(aaps-screens-bg-source)=

## 血糖来源 - xDrip、BYODA……

![血糖来源界面](../images/screens/Screenshots_BGSource.png)

**配置 → 血糖来源 → 打开插件**会显示 CGM 读数的历史记录，并提供在出现故障（例如压迫性低值）或重复读数时删除读数的选项。

## 治疗历史

打开**菜单**（☰）并选择**治疗历史**，可以查看、检查和更正 **AAPS** 记录的所有内容：碳水化合物和大剂量、临时基础率、临时目标、配置文件切换、护理记录条目、闭环模式变更以及用户条目。请参阅“查看您的数据”页面上的[治疗历史](#aaps-screens-treatments)。

## 历史浏览器

![历史浏览](../images/v4/Screens/history_browser.png)

打开**菜单**（☰）并选择**历史浏览**。

允许您在**AAPS**历史记录中回溯。请参阅专门页面[查看您的数据>历史记录浏览器](../Maintenance/Reviewing.md)。

(aaps-screens-statistics)=

## 统计数据

![统计数据](../images/v4/Screens/statistics.png)

打开**菜单**（☰）并选择**统计**。

在四个标签页上为您提供有关每日总剂量、在目标范围的时间、全天血糖概况（AGP）以及胰岛素周期模式的统计信息。请参阅专用页面[查看您的数据>统计信息](#reviewing-statistics)。

(aaps-screens-profile-helper)=

## 配置文件助手

打开**菜单**（☰）并选择**配置文件助手**。

![配置文件助手](../images/screens/profile_helper.png)

配置文件助手可以比较配置文件，并为儿童生成初始配置文件。请参阅[您的 AAPS 配置文件](../SettingUpAaps/YourAapsProfile.md)——[为儿童从零开始创建配置文件](#your-aaps-profile-profile-from-scratch-for-a-kid)和[比较两个配置文件](#your-aaps-profile-compare-profiles)部分。

(aaps-screens-widgets)=

## 主屏幕小部件

**AAPS** 提供五个小部件，您可以将它们添加到手机主屏幕上，无需打开应用即可查看数据。请参阅专门页面[主屏幕小部件](../DailyLifeWithAaps/Widgets.md)。

![主屏幕上的 AAPS 小部件](../images/widgets/home_widgets_full_circle_small.png)