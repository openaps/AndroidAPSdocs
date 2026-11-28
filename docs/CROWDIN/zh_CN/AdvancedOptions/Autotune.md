# 如何使用 Autotune 插件

Autotune插件是OpenAPS Autotune 算法在AAPS中的具体实现。它会分析您最近的 AAPS 历史记录，对基础率、ISF 和碳水系数提出调整建议。

Autotune Plugin is available in AAPS releases since [3.4](#version3400) but is hidden by default.

(autotune-how-autotune-calculates-adjustments)=
## Autotune 如何计算调整值

Autotune 会回顾您最近的 AAPS 历史记录（CGM 读数、大剂量、碳水化合物和临时基础率），找出您的**配置文件**（基础率、ISF、碳水系数）与血糖实际变化不太相符的地方。

对于每个 5 分钟的数据点，它会把**实际血糖变化**与配置文件预测的变化进行比较，并把得到的偏差归入以下三类之一：

* 在没有活性碳水化合物、也没有胰岛素作用时出现的偏差（用于逐小时调整**基础率**），
* 在大剂量/矫正之后、没有碳水化合物时出现的偏差（用于调整 **ISF**），或
* 在碳水化合物吸收期间出现的偏差（用于调整**碳水系数**）。

然后，它会查看每一类中偏差的规律（使用百分位数而不是简单平均值，这样少数有噪声的数据点不会使结果偏斜），并为该小时/参数提出一个新值。

为了避免单次运行过度校正，每次 Autotune 运行只会把一个值朝数据建议的方向移动一部分：ISF 和碳水系数最多 10%，每个基础率时段最多 20%。总体偏移还会受到 **Max autosens ratio** / **Min autosens ratio**（Autosens 最大/最小比率）设置的进一步限制（参见下方的[其他设置](#autotune-other-settings)），这与限制 Autosens 的范围相同。因此，Autotune 应该反复运行（一天接一天，或每晚运行），而不是运行一次就信任其结果：结果应该逐渐收敛。如果某次运行出现很大的跳变，这是一个信号，提醒您仔细检查数据（漏记的碳水化合物、传感器不好的一天_等_），而不是盲目信任它。

Autotune 可以通过三种方式运行：在插件中手动运行一次（如下文所述）；通过[自动化规则](#autotune-run-autotune-with-an-automation-rule)每晚自动运行；或者完全在 AAPS 之外，作为独立的命令行工具对导出的数据运行，一些社区指南就是这样介绍在手机没有运行 AAPS 的情况下使用它的。

*关于底层 oref0 算法的完整数学细节，请参见 [OpenAPS 的 Autotune 文档](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autotune.html)。*

## 显示 Autotune 插件

在手机 [AAPS 目录](#preferences-maintenance-settings)的 `extra` 子文件夹中创建一个名为 `enable_autotune` 的空文件。

***NOTE: Ensure you check in the AAPS settings where your AAPS Directory is, and that you placed the file in the correct one. Several users have put the file into the wrong folder.***

![启用 Autotune](../images/Autotune/Autotune_0.png)

重新启动 **AAPS**。然后打开**菜单**（☰），选择**配置**，然后选择**一般**类别，并勾选 **Autotune**。卡片随后会显示**设置**和**打开插件**：

![在“配置 > 一般”中勾选 Autotune](../images/v4/Configuration/configuration_general_autotune.png)

## Autotune用户界面

点击 **Autotune** 卡片上的**打开插件**，打开 Autotune 界面：

![Autotune 界面，显示配置文件、数据天数和关于所选配置文件的警告](../images/Autotune/Autotune_1b.png)

- 您可在配置文件下拉菜单中选择需要调整的输入配置文件（默认已选中当前生效的配置文件）。
  - 注意：每次选择新的配置文件时，之前的结果都会被删除，并且**数据天数**会被设为默认值
- 然后，**数据天数**（在旧版本中称为**调整天数**）用于选择在计算中用来调整配置文件的天数。该参数取值范围为1至30天（最小值1天，最大值30天）。为确保获得准确、平滑的迭代计算结果，该数值不宜过小（建议每次计算至少使用7天以上数据）。
  - 注意：每次更改**数据天数**时，之前的结果都会被删除
- "最近执行"是一个可恢复您最后一次有效计算结果的链接功能。若当日未启动Autotune功能，或因前述计算参数调整导致历史结果被清除，您可通过"最近执行"功能恢复最近一次成功运行的参数与结果。
- 警告信息将显示所选配置文件的相关参数（例如：当存在多个胰岛素敏感系数（ISF）或多个胰岛素碳水化合物比值（IC）时）。
  - 注意：Autotune算法计算时仅支持单一胰岛素碳水化合物比值（IC）与单一胰岛素敏感系数（ISF）参数。当前尚无支持昼夜节律性胰岛素碳水化合物比值（circadian IC）或昼夜节律性胰岛素敏感系数（circadian ISF）调节的Autotune算法。若您的输入配置文件包含多组参数值，系统将在警告区域显示用于配置文件调优的基准平均值。
- “检查输入配置文件”按钮会打开配置文件查看器，让您快速检查配置文件（单位、IC、ISF、基础率和目标）
  - 注意：Autotune算法仅对以下参数进行优化调节：单一数值的胰岛素碳水化合物比值（IC），单一数值的胰岛素敏感系数（ISF），具有昼夜节律变化的基础率（basal）。输出配置文件中的单位和目标将保持不变。

- “运行 Autotune”会使用所选的配置文件和所选的数据天数启动 Autotune 计算
  - 注意：Autotune算法计算过程可能耗时较长。启动计算后，您可切换至其他界面（如主界面等），稍后返回Autotune插件查看计算结果。

  ![开始运行 Autotune](../images/Autotune/Autotune_2b.png)

- 运行过程中，系统将在下方实时显示中间计算结果。

  - 注意：运行期间所有设置将被锁定，您将无法再修改已选输入配置文件或调节天数参数。若需使用其他参数启动新计算任务，您必须等待当前计算流程完成。

  ![Autotune 运行中](../images/Autotune/Autotune_3b.png)

- 当Autotune算法计算完成后，界面将显示优化后的配置文件（Tuned profile）和底部四个功能按钮。

  ![Autotune 结果](../images/Autotune/Autotune_4b.png)

- 必须始终对比输入配置文件（"Profile"列）、优化输出配置文件（"Tuned"列）和各参数值的变化百分比（"%"列）。

- 对于基础率（basal rates）参数，系统还会显示"数据缺失天数"统计值。当Autotune算法在特定时段（如餐后碳水化合物吸收期）缺乏足够被标记为"基础率（Basal）"的数据时，系统将记录为数据缺失天数（missing days），此类情况将影响该时段基础率的优化计算。该数值应尽可能保持最低，特别是在基础率调节至关重要的时段（如夜间或傍晚后期）。

- 点击"对比配置文件"按钮将打开配置文件对比视图。输入配置文件以蓝色标识，优化输出配置文件（标为"Tuned"）则以红色显示。

  - 注意：下例所示输入配置文件中的胰岛素碳水化合物比值（IC）与胰岛素敏感系数（ISF）均呈现昼夜节律变化，但经计算输出的优化配置文件将生成单一参数值。如果您需要得到有昼夜节律变化的输出配置文件，请参见下方的[昼夜节律IC或ISF配置文件](#autotune-circadian-ic-or-isf-profile)。

  ![Autotune 比较配置文件](../images/Autotune/Autotune_5.png)

- 若优化结果可信（输入与输出配置文件间变化百分比偏低），您可依次点击"激活配置文件"按钮，再点击"确认"完成参数生效验证。

  - "Activate profile" will automatically create a new profile "Tuned" in your profile list (**Manage → Profile**).
  - 如果在**管理 → 配置文件**中已经有名为“已调整”（Tuned）的配置文件，那么在激活之前，该配置文件会被计算出的 Autotune 配置文件更新

  ![Autotune 激活配置文件](../images/Autotune/Autotune_6.png)

- 若认为优化配置文件（Tuned profile）需进一步调整（例如某些参数变化幅度过大），您可点击"复制至本地配置文件"按钮进行手动修正。

  - 将在**管理 → 配置文件**中创建一个新的配置文件，名称以“已调整”（Tuned）开头，后面是运行的日期和时间

  ![Autotune 复制到本地配置文件](../images/Autotune/Autotune_7.png)

- 然后您可以编辑这个配置文件：打开**管理** > **配置文件**，滑动到名为“已调整”（Tuned）并带有运行日期和时间的卡片，然后点击**编辑**（铅笔）按钮

  - 用户界面中显示的配置文件数值会按照您的泵的能力进行取整

  ![Autotune 本地配置文件更新](../images/Autotune/Autotune_8.png)

- 若需将Autotune优化结果替换当前输入配置文件，请点击"更新输入配置文件"按钮，在弹出窗口中点击"确认"完成验证

  - Note: if you click on "Activate profile" after "Update input profile", then you will activate your updated profile and not the default "Tuned" profile.

  ![Autotune 更新输入配置文件](../images/Autotune/Autotune_9.png)

- 若您已更新输入配置文件，原"更新输入配置文件"按钮将替换为"恢复输入配置文件"按钮（参见下方截图说明）。这样您可以马上看到**管理 → 配置文件**中当前的输入配置文件是否已经包含上次运行的结果。 You also have the possibility to recover your input profile without autotune result with this button

  ![Autotune 更新输入配置文件](../images/Autotune/Autotune_10.png)



## Autotune设置

(autotune-plugin-settings)=

### Autotune插件设置

  ![AAPS 4 中的 Autotune 设置](../images/preferences/settings_autotune.png)

```{admonition} Only DEV
:class: note
**自动切换配置文件**功能仅在开发者/工程模式下可用。
```

- **自动切换配置文件**（默认：关）：参见下方的[通过自动化规则运行Autotune](#autotune-run-autotune-with-an-automation-rule)。若将此设置切换为"开启"状态，系统将自动使用优化配置文件（Tuned profile）更新输入配置文件，并自动激活更新后的配置。
  - **警告：在随后数日内，您必须对未经修改即更新激活的优化配置文件（Tuned profile）进行持续验证，确保其确实能提升闭环系统运行效果。**

- **Categorize UAM as basal** (default Off): This setting is for the users using AAPS without any carbs entered (Full UAM). 当设置为"关闭"时，系统将禁止将未标记餐食（UAM）归类为基础率。
  - 注意：若系统在一天内检测到至少1小时的碳水化合物吸收活动，则无论当前设置为"开启"或"关闭"，所有标记为"未标记餐食（UAM）"的数据都将被归类为基础率。
- **默认调节天数**（默认：5）：您可以用此设置定义默认值。每次在 Autotune 插件中选择新的配置文件时，**数据天数**都会被替换为这个默认值
- **使用昼夜节律 IC/ISF**（默认：关）：参见下方的[昼夜节律IC或ISF配置文件](#autotune-circadian-ic-or-isf-profile)。

(autotune-other-settings)=
### 其他设置

- Autotune算法还将通过Autosens 最大比率（Max autosens ratio）和 Autosens 最小比率（Min autosens ratio）限制调整幅度。您可以在[**设置** > **食物吸收设置** > **高级设置**](../SettingUpAaps/Preferences.md)中查看和调整这些值（**Autosens 最大值**和**Autosens 最小值**）。

  ![高级食物吸收设置中的 Autosens 最大值和 Autosens 最小值](../images/preferences/settings_absorption_advanced.png)



## 高级功能

(autotune-circadian-ic-or-isf-profile)=

### 昼夜节律IC或ISF配置文件

- 如果您的配置文件中 IC 和/或 ISF 的变化很大，并且您完全信任您的昼夜时间和变化，那么您可以启用**使用昼夜节律 IC/ISF**（在旧版本中称为“Apply average result in circadian IC/ISF”）

  - 请注意：Autotune计算将始终基于单一参数值执行，且该算法不会对昼夜节律波动进行优化调整。本设置仅对您昼夜节律参数中的胰岛素碳水化合物比值（IC）和/或胰岛素敏感系数（ISF）应用计算得出的平均波动值。

- 请参见下方截图对比：左侧-禁用"平均波动应用"功能的优化配置文件（Tuned profile），右侧-启用"平均波动应用"功能的优化配置文件。

  ![Autotune 默认界面](../images/Autotune/Autotune_13.png)



### 按周指定日期调校

- 如果点击**数据天数**字段右侧的**眼睛**图标，您会看到日期选择。您可指定每周参与Autotune计算的特定日期（如下图所示示例：已排除周六周日的"工作日"模式将不纳入计算范围）。
  - 如果计入 Autotune 计算的天数少于**数据天数**，那么您会在日期选择器右侧看到将计入多少天（下例中为 10 天）
  - This setting gives good results only if the number of remaining days is not too small (for example if you Tune a specific profile for week end days with only Sunday and Saturday selected, you should set **Number of days of data** to at least 21 or 28 to have 6 or 8 days included in Autotune calculation)

  ![Autotune 默认界面](../images/Autotune/Autotune_14b.png)

- 在 Autotune 计算期间，您可以看到计算进度（下例中为“部分结果天数 1 / 4 已调整”，周六和周日已排除）

  ![Autotune 默认界面](../images/Autotune/Autotune_15b.png)



(autotune-run-autotune-with-an-automation-rule)=

## 通过自动化规则运行Autotune

```{admonition} Only DEV
:class: note
**自动切换配置文件**功能仅在开发者/工程模式下可用。
```

首要步骤是为Autotune自动化规则定义正确触发器：

注：有关如何设置自动化规则的更多信息，请参见[此处](../DailyLifeWithAaps/Automations.md)。

- 您应选择"循环时间触发器"：每日仅运行一次Autotune，该算法设计为每日执行（每次运行将自动顺延一天，且配置文件修改幅度应保持最小）。

  ![Autotune 默认界面](../images/Autotune/Autotune_16.png)

- 建议初期在日间运行Autotune以便实时核查优化结果。若需夜间运行Autotune，请将触发器时间设置为凌晨4点或更晚，以确保将当日数据纳入下次Autotune计算范围。

  ![Autotune 默认界面](../images/Autotune/Autotune_17.png)

- Then you can select the **Run Autotune** action (in the **Loop & insulin** group)

  ![Autotune 默认界面](../images/Autotune/Autotune_18.png)

- 然后您可以为这次运行调整动作的参数。在新的动作中，**选择要调整的配置文件**显示本地配置文件列表中的第一个配置文件，**调整天数**字段为空，并且所有日期都已选中。选择要调整的配置文件，并输入**调整天数**（1 至 30）。

  ![Autotune 默认界面](../images/Autotune/Autotune_19b.png)

- 几天之后，如果您完全信任 Autotune 结果，并且修改的百分比很低，您可以把 [Autotune 设置](#autotune-plugin-settings)中的“**自动切换配置文件**”改为启用，以便在计算后自动更新并激活调整后的配置文件。

注意：如需按周自动调校特定日期配置文件（例如分别为"周末"和"工作日"创建独立配置），请为每个配置文件创建独立规则，在触发器和Autotune动作中保持日期选择一致，将"调校天数"设为足够大的值（确保包含6-8个有效数据日），触发器时间必须设置在凌晨4点之后，等等……

- 下面是一个规则示例：它在每个工作日（周一至周五）04:00 运行，调整配置文件“Normal”，**调整天数**为 14，只包括工作日（因此 Autotune 计算中只包含 10 天）。

  ![Autotune 默认界面](../images/Autotune/Autotune_20b.png)



## 提示和技巧

Autotune算法依赖数据库中的历史数据进行计算，因此若您在新手机上刚安装AAPS系统，需等待数日积累足够天数的数据后，方可启动Autotune获取有效调校结果。

Autotune仅作为辅助工具，使用者需定期核验计算生成的配置文件是否符合临床预期。若存在任何疑问，请修改Autotune设置（如调整计算天数等参数），或者将计算结果复制至本地配置文件，或者使用前手动调整配置文件参数。

务必手动运行Autotune多日以验证结果可靠性后，方可应用调校方案。​ And it's only when you fully trust Autotune results, and when variation becomes tiny between previous profile and calculated profile then you start to use Automation (Never before)

- Autotune的适配性因人而异——**若对计算结果存疑，请停止使用**​

分析 Autotune 结果、理解（或尝试理解）Autotune 为什么提出这些修改也很重要

- 您的配置文件可能出现整体强度调整（例如：基础率总量提升伴随胰岛素敏感系数(ISF)与碳水化合物系数(IC)数值下降的情况）。该调整可能伴随连续数日的Autosens 校正值高于100%（需更积极干预）或低于100%（敏感性提升）的情况。
- 有时 Autotune 会在基础率和 IC/ISF 之间提出不同的平衡（例如更低的基础率和更积极的 IC/ISF）

我们建议在以下情况下禁用Autotune功能：

- 未完整记录碳水化合物摄入量
  - 如果您没有输入用于纠正低血糖的碳水化合物，Autotune 会看到血糖值意外上升，并会提高 4 小时之前那段时间的基础率。这可能与您避免低血糖所需要的正好相反，尤其是在半夜。因此，输入所有碳水化合物非常重要，尤其是用于纠正低血糖的碳水化合物。
- 白天有很多检测到 UAM 的时段。
  - 您是否输入了所有碳水化合物，并正确估算了碳水化合物的量？
  - 所有未标记餐食(UAM)时段（除非全天未摄入碳水且已禁用"UAM归为基础率"功能）都将被归类为基础率，这可能导致基础率被过度提升（远超实际需求）。​

- 碳水化合物吸收速率过缓：若大部分吸收过程依赖min_5m_carbimpact参数计算（可通过COB曲线顶端的橙色小圆点识别此类时段），可能导致COB计算错误并引发连锁性结果偏差。​
  - 运动期间生理敏感性增强：运动时胰岛素敏感性普遍提升且血糖波动趋缓，故运动中和运动后出现碳水化合物缓释时段属常见生理现象。​ 但若频繁出现非预期的碳水化合物缓释现象，则可能需要提高配置文件中的碳水化合物系数(IC)值，或者适当下调min_5m_carbimpact参数阈值。​
- 您有“非常糟糕的日子”，例如连续几个小时处于高血糖，需要大量胰岛素才能回到范围内，或者在更换传感器后长时间出现错误的血糖值。如果在过去几周中您只有 1 或 2 个“糟糕的日子”，您可以在 Autotune 计算中手动禁用这些日子，把它们排除在计算之外，并且同样要**仔细检查您是否可以信任这些结果**
- 若参数修改幅度超出合理阈值
  - 建议增加计算天数以获得更平稳的调校结果
