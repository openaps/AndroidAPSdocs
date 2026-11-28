# 查看您的数据

## AAPS 历史浏览

**AAPS** 会把您的全部历史记录（**血糖**、治疗、基础率、目标、**配置文件切换**……）保存在手机上的本地数据库中。此数据库不包含在[设置导出](../Maintenance/ExportImportSettings.md)中。您可以在 **AAPS** 中通过 **历史浏览** 和下面介绍的 **统计** 界面查看它。如需长期回顾和报告，请把数据上传到 [Nightscout](../SettingUpAaps/Nightscout.md) 或 [Tidepool](../SettingUpAaps/Tidepool.md)。

可以在 **历史浏览** 中查看 **AAPS** 历史记录：打开 **菜单**（☰），然后选择 **历史浏览**。

![历史浏览](../images/v4/Screens/history_browser.png)

- 点击 **日期卡片**，选择您要查看的日期。
- 图表打开时会缩小显示 **所选的一整天**。用两指捏合可以放大其中一部分。
- 使用 **<** 和 **>** 箭头可以向前或向后移动一天，点击 **当前** 可以回到今天。
- 这些图表显示的数据与主界面图表相同（血糖、治疗、基础率、IOB、COB、活性、偏差……）。

(reviewing-statistics)=
## AAPS统计信息

​**AAPS**​ 提供基础监测统计数据。

大多数数值参考 ADA 2023 [建议](https://diabetesjournals.org/care/article/46/Supplement_1/S97/148053/6-Glycemic-Targets-Standards-of-Care-in-Diabetes)。

要打开统计，请打开 **菜单**（☰），然后选择 **统计**。

![带有“统计”的菜单](../images/Maintenance/statistics.png)

**统计** 界面有四个选项卡：**胰岛素**、**在目标范围的时间**、**血糖** 和 **周期**。点击选项卡，或向左、向右滑动，即可在选项卡之间切换。

(reviewing-tdd)=
### 胰岛素选项卡：每日总剂量

**每日总剂量** 卡片为之前的每一天（最多一周，只限 **AAPS** 有胰岛素数据的日子）各显示一行，然后是它们的 **平均**，最后是 **今天** 到目前为止的数据。刚安装 **AAPS** 后，只显示 **今天**。各列含义如下：

- **基础率**：只包括基础率。
- **大剂量**：大剂量治疗和 SMB 的总和。
- **TDD 总量**：每日胰岛素总剂量（**TDD**），即当天输注的大剂量和基础胰岛素的总和。
- **碳水化合物**：已录入的碳水化合物和扩展碳水（eCarbs）治疗。

**TDD** 部分在您打开页面时计算，需要几秒钟。点击 **重新计算** 可以再次计算。

![统计：带有每日总剂量的胰岛素选项卡](../images/Maintenance/statistics2.png)

**TDD** 是您每天的大剂量加基础胰岛素。有些医生（特别是对刚开始使用泵的人）采用 50:50 的基础-大剂量比例：这时总基础量（**TBB**，即 24 小时内基础率的总和）应约为 TDD 的一半。另一些医生则希望 TBB 占 TDD 的 32% 至 37%。

和大多数经验法则一样，它的实际有效性有限。糖尿病管理因人而异！

### 在目标范围的时间选项卡

在目标范围的时间（**TIR**）：70-180 mg/dL 或 3.9-10 mmol/L。

​**TIR**​ 信息提供 7 天和 30 天数据（取决于 ​**AAPS**​ 数据库中的可用数据量）。

下方还提供严格目标范围内时间（TITR）70-140 mg/dL 或 3.9-7.8 mmol/L 的统计（屏幕上此范围显示为 70-141）。

**与您的内分泌科医生讨论目标**

糖尿病管理因人而异。任何建议目标值都应与内分泌科医生或医疗团队讨论。 If used correctly, AAPS’ statistics can be an effective tool to follow __BG__ trends and monitor progress.

![统计数据](../images/Maintenance/statistics3.png)

再往下，**Dexcom TIR** 卡片显示 14 天的详细 **TIR** 统计。

​**SD**: 标准差，反映血糖波动性的[指标](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3125941/)（数值越高波动越大）。

HbA1c: 基于 CGM 测量平均值估算的糖化血红蛋白值。此为指示性数值，可能与血液 HbA1c 检测结果不一致。

![统计数据](../images/Maintenance/statistics4.png)

(reviewing-statistics-agp)=
### 血糖选项卡：动态血糖图谱（AGP）

**动态血糖图谱**（**AGP**）显示您的血糖在一天中通常如何变化。用顶部的按钮选择时间段：**今天**、**24h**、**7d**、**30d** 或 **90d**。

- **图表**：从午夜到午夜的一天。曲线是 **中位数**（在该时刻，您的读数有一半更低，一半更高）。曲线周围的一条带显示您中间一半的读数（**25–75%**），更宽的一条带显示大部分读数（**10–90%**）。带越窄，说明您在该时刻的血糖每天越相似。虚线标出您的 **低值标记**、140 mg/dL（7.8 mmol/L）和您的 **高值标记**。
- **血糖概览**：在您的范围内、在严格范围内（70–140 mg/dL 或 3.9–7.8 mmol/L）、高于和低于您的范围的时间，然后是您的 **平均值** 和 **中位数** 血糖。您的范围是在[可视化范围](#Preferences-range-for-visualization)中设置的 **低值标记** 和 **高值标记**。
- **eA1c** and **GMI**: two estimates of HbA1c calculated from your CGM readings, shown in % with the same value in mmol/mol below it. 和上面的 HbA1c 一样，它们可能与您的血液 HbA1c 检测结果不一致。
- **SD**（标准差）和 **CV**（变异系数）：您的血糖波动有多大。数值越低，说明血糖越平稳。
- **天**：使用了多少天的 CGM 数据。

![统计：带有 AGP 图表的血糖选项卡](../images/Maintenance/statistics_agp.png) ![统计：血糖概览和血糖指标](../images/Maintenance/statistics_agp2.png)

在 AGP 下方，**血糖五边形（CGP）** 卡片把您最近 14 天血糖的五项指标画成一个五边形。五边形越小，说明血糖控制越好。

![统计：血糖五边形](../images/Maintenance/statistics_cgp.png)

### 周期选项卡：TDD 周期模式

**TDD 周期模式** 把您每天的胰岛素总量按 28 天周期叠加显示，帮助您发现反复出现的规律。每个周期画成一条线（**单个循环**），同时显示它们的平均值。

- **原始 TDD** / **净 TDD**：选择实际输注的每日总剂量，或减去用于碳水化合物的胰岛素后的 TDD。
- **循环偏移**：移动周期的起点（0 至 27 天）。

![Statistics: the Cycle tab with the TDD Cycle Pattern](../images/Maintenance/statistics_cycle.png)

至少需要 56 天的数据（2 个周期）。数据较少时，卡片显示 **数据不足（至少需要 56 天的数据才能完成 2 个周期计算）**。只有在您打开 **周期** 选项卡时才会计算该模式，因为它要读取 168 天的数据。

(aaps-screens-treatments)=
## 治疗历史

打开主界面左上角的 **菜单**（☰），然后选择 **治疗历史**。在此视图中，您可以查看和修改以下治疗的历史记录，每种治疗都有自己的选项卡（滑动选项卡行可以看到全部选项卡）：

* 碳水与大剂量
* [扩展大剂量(方波)](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
* 临时基础率
* [临时目标](../DailyLifeWithAaps/TempTargets.md)
* [配置文件切换](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
* 护理记录：备注和护理记录条目
* 运行模式：闭环状态的历史记录
* 用户条目：未发送到 Nightscout 的其他备注

每行末尾的小图标显示数据来自哪里或已发送到哪里：
* **Nightscout** 图标（Nightscout 标志）：数据来自 Nightscout，或已记录到 Nightscout
* **泵** 图标：数据来自泵的历史记录（已由泵处理）
* **垃圾桶** 图标：此条目已被删除（只有在您用右上角的 **眼睛** 图标显示已删除条目时才会显示）

(screens-bolus-carbs)=
### 碳水与大剂量

![碳水&大剂量](../images/Maintenance/TreatmentsView1.png)

在此选项卡上，您可以查看大剂量和碳水化合物的记录。每个大剂量（第 **1** 行）在胰岛素量旁边显示与其相关的剩余 IOB。大剂量胰岛素的来源可以是：
* Meal (manually entered through the Insulin, Quick Wizard or Bolus Wizard buttons)
* 使用SMB功能时的SMB

碳水化合物条目（第 **2** 行）显示其克数。

如果您用[大剂量向导](#aaps-screens-bolus-wizard)计算了胰岛素剂量，可以点击大剂量行上的“Calc”文字，查看这个大剂量是如何计算的。

根据所使用的泵，胰岛素和碳水化合物可能显示在一行中，或者会产生多行：一行用于计算细节，一行用于碳水化合物，一行用于大剂量胰岛素本身。

治疗历史可用于更正错误的碳水化合物录入（_例如_您高估或低估了碳水化合物）。请注意，无法编辑现有条目，您需要按照以下步骤操作：

1. 在主界面上查看并记住当前的 COB 和 IOB。
2. 根据泵的不同，碳水化合物可能与胰岛素显示在同一行中，也可能是单独的条目（例如 Dana RS）。
3. 删除碳水化合物数量错误的条目：点击垃圾桶图标，选择要删除的行，然后再次点击垃圾桶图标完成删除。
4. 再次查看主界面上的 COB，确认碳水化合物已成功删除。
5. 如果碳水化合物和胰岛素在同一行中，对 IOB 也要这样检查。

   → 如果碳水化合物没有按预期删除，而您又按照这里（第 6 步）的说明添加了碳水化合物，COB 会过高，可能导致胰岛素输注过多。

6. 重新输入正确的碳水化合物数量（底部导航栏中的 **治疗 → 碳水化合物**，或[快速启动器](#quicklaunch)中的 **碳水化合物** 按钮），并确保设置正确的事件时间。
7. 如果碳水化合物和胰岛素在同一行中，您还必须添加胰岛素的量。请确保设置正确的事件时间，确认新条目后在主界面上检查 IOB。

### 临时基础率

![临时基础率](../images/Maintenance/TreatmentsView2.png)

由闭环系统应用的**临时基础率**将在此处显示。如果某个条目仍在影响 IOB，相关信息会显示在速率旁边（第 **1** 行）。它可以是：
* 正 IOB：临时基础率高于配置文件中设置的基础率
* 负 IOB：零临时基础率（如第 **1** 行），或临时基础率低于配置文件中设置的基础率

Deleting the entries only affects your reports in Nightscout and will probably distort your real IOB - it is not recommended.

On the left of a line, a red S means “Suspend”: it happens when basal is not currently delivered. 例如，在更换 Pod 的过程中，这是正常情况。

### 临时目标

![临时目标](../images/Maintenance/TreatmentsView3.png)

这里可以看到临时目标的历史记录。

### 配置文件切换

![配置文件切换](../images/Maintenance/TreatmentsView4.png)

可以在此处查看配置文件切换的历史记录。每次切换配置文件时，您可能会看到多个条目：第 **1** 行同时保存在 NS 和泵历史中，对应实际的切换。第 **2** 行保存在 Nightscout 中，但不在泵历史中，对应用户发出的配置文件切换请求。

删除条目只会影响您在Nightscout中的报告，而永远不会实际改变当前配置文件。

您可以使用第 **2** 行上的 **克隆** 按钮复制一个 **配置文件切换**。更多信息请参阅[您的 AAPS 配置文件 > 管理您的配置文件](#your-aaps-profile-clone-profile-switch)。

### 护理记录

![护理记录](../images/Maintenance/TreatmentsView5.png)

此选项卡显示记录在 Nightscout 中的所有备注和护理记录条目。

(AapsScreens-running-mode)= (aaps-screens-running-mode)=
### Running mode

![Running mode](../images/Maintenance/TreatmentsView6.png)

This tab shows the history of [loop status](#AapsScreens-loop-status) changes: open, closed, LGS, suspend, disconnect.

### 用户条目

![用户条目](../images/screens/treatments_user_entry.png)

此选项卡列出用户或 **自动化** 在 **AAPS** 中执行的操作（闭环模式更改、配置文件切换、治疗、设置导出……）。这些条目不会发送到 Nightscout。

------

## Nightscout 与 Tidepool 有何区别？

Nightscout 可以帮助用户存储 ​**AAPS**​ 数据，并提供多种[报告工具](https://nightscout.github.io/nightscout/reports/)。

而 Tidepool 允许用户[查看数据](https://www.tidepool.org/viewing-your-data)，并支持[与医疗团队便捷共享](https://www.tidepool.org/providers/how-it-works#tidepool-data-platform)。