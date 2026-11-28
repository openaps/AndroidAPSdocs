# 配置文件切换与配置文件百分比

本节将解释什么是**配置文件切换（Profile Switch）**和**配置文件百分比（Profile Percentage）**。您可以在[您的 AAPS 配置文件](#your-aaps-profile-create-and-edit-profiles)中了解如何创建**配置文件**。

当您初次开始使用 **AAPS** 时，您需要创建一个**配置文件**，了解如何进行**配置文件切换**，并了解**配置文件百分比**在 **AAPS** 中的作用。 The features of a **Profile Switch** or **Profile Percentage** can be particularly beneficial for:

- 月经周期：可以在**自动化**中设置**配置文件**内的百分比调整，以便 **AAPS** 能够适应激素周期的不同阶段以及预计的胰岛素抵抗。

- 运动：可以在**自动化**中为运动设置**配置文件**内的百分比调整，以减少基础率输注。

- 夜班或轮班工作者：可以在**配置文件**中为轮班工作者设置时间偏移，方法是把**配置文件**中的小时数改为用户推迟或提前睡觉或起床的时间。

Why use a **Profile Percentage** rather than a temporary basal adjustment? To be more effective in its application a **Profile Percentage** applies a proportionate reduction or increase across: basal, ISF and I:C. 这确保了**AAPS**在计算用户的胰岛素摄入量时采用平衡的方法。如果算法继续为ISF和I:C提供相同的比例，仅通过基础量减少在用户的**AAPS****配置文件**中获益甚微。

(ProfileSwitch-change-percentage)=

## 在主界面上更改配置文件百分比

您至少需要一个已保存的**配置文件**。**配置文件百分比**始终通过**配置文件切换**来应用：您再次激活一个**配置文件**，这次带上百分比。

```{admonition} 从 AAPS 3 升级而来？ :class: note 长按配置文件名称不再打开配置文件切换对话框。**点击**配置文件名称，然后点击右下角的圆形 **▶** 按钮：它会打开相同的设置（百分比、持续时间、活动临时目标）。

    <br />1. 在主界面上，**点击配置文件名称**（星形图标旁边）。[配置文件界面](#ProfileSwitch-manage-v4)会打开，并显示正在运行的**配置文件**的卡片，卡片上标有**激活**。
    
       ![Tap the profile name on the main screen to open the Profile screen](../images/v4/Profiles/ProfileSwitch2.png)
    
    2. 若要保留同一个**配置文件**，请保持选中**激活**卡片。若要同时更换**配置文件**，请滑动到另一张卡片。
    3. 点击右下角的圆形 **▶** 按钮（**激活**）。**激活**界面随即打开。
    4. 使用 **−** / **+** 设置**百分比**（步长为 5%），或直接输入（30% 至 250%）。该字段始终从 **100%** 开始：它不会显示当前正在运行的百分比。例如，输入 **80** 表示减少 20% 胰岛素，输入 **120** 表示增加 20%。
    5. 设置**持续时间**（分钟）：
       * **0** 表示保持新的百分比，直到您进行下一次**配置文件切换**；
       * 任何其他值都会在该时间后结束切换，然后 **AAPS** 会回到之前正在运行的**配置文件**。
    
       ![激活界面设置为 80%，持续 60 分钟](../images/v4/Profiles/profile_activate_percentage.png)
    
    6. 点击屏幕底部的 **▶ 激活**。在**配置文件切换**对话框中检查摘要，然后点击**确定**。
    
       ![确认对话框：配置文件、百分比和持续时间](../images/v4/Profiles/profile_activate_confirm.png)
    
    回到主界面后，配置文件名称会显示百分比和剩余时间，例如 *Normal (80%) (59')*；当带持续时间的切换正在运行时，名称会变为黄色。血糖图上会用一个星形标记该切换。请参阅[主界面](#aaps-screens-profile--target)。
    
    ![80% 配置文件切换运行时的主界面](../images/v4/Profiles/profile_switch_running.png)
    
    若要在结束前**回到 100%**，请重复上述步骤，并将**百分比**保持为 100、**持续时间**保持为 0。
    
    ```{admonition} 一键设置百分比
    :class: tip
    如果您经常使用相同的百分比（运动、生病），可以在快速启动器工具栏中添加一个[配置文件快捷方式](#profile-shortcuts)，或者创建一个[情景](Scenes.md)。两者都可以一键应用带有预设百分比和持续时间的配置文件。
    

(ProfileSwitch-manage-v4)=

## 管理和激活配置文件（管理 → 配置文件）

在 **AAPS** v4 中，配置文件在**管理**界面（底部导航栏）→ **配置文件**（*“管理和激活配置文件”*）中进行管理和激活。

配置文件界面将您的配置文件显示为**可滑动的卡片轮播**。正在运行的配置文件的卡片标有**激活**，并显示其每日基础率总量（例如 *∑ 30.15 U*）。 Below the selected card you see that profile's details — the **Insulin** type, and the **IC**, **ISF**, **basal** and **target** schedules with graphs.

When a temporary switch is running, the **ACTIVE** card shows its percentage and time shift with the time left, for example *110% +2 h · 2 h 40 min*, above a progress bar. Both are refreshed every 30 seconds. The details below then have two columns: the values of the profile in blue, and the values in use with the percentage in red.

![配置文件界面：配置文件轮播、详细信息和操作栏](../images/v4/Profiles/profile_manage.png)

The buttons at the bottom act on the **selected** profile: **➕ Add**, **✏️ Edit**, **⧉ Clone** and **Delete**, and the round **▶ Activate** button on the right. 关于如何在编辑器中填写四个时间表（IC / ISF / BAS / TARG），请参阅[创建和编辑配置文件](#your-aaps-profile-create-and-edit-profiles)。

**⧉ 克隆**使用常用于表示*复制*的双方框图标，但这里没有需要粘贴的内容：它一步就完成复制。确认*克隆配置文件 "Normal"？*后，一个名为 *Normal 副本* 的新配置文件会添加到轮播的末尾并被选中，可以直接进行**✏️ 编辑**（在那里您也可以重命名它）。这与从治疗历史中克隆过去的**配置文件切换**不同，后者会创建一个*已应用百分比和时间偏移*的新配置文件。请参阅[保存配置文件切换以供后续使用](#ProfileSwitch-keep-for-later)。

(ProfileSwitch-read-only-mode)= **只有 ▶ 激活按钮？**您的设置受到保护，因此界面以只读方式打开。点击顶部栏中的**✏️ 铅笔**，然后输入您的设置密码。请参阅[设置保护现在也会锁定管理界面](#v4changes-read-only-management)。

### 重新排列配置文件

如果您有多个配置文件，可以选择它们在轮播中的顺序：点击顶部栏中的**重新排序**图标（⇅，一个向上、一个向下的两个箭头）。页面指示器会被替换为带有*位置 / 总数*显示的**◀ / ▶ 移动按钮**：将居中的卡片向前或向后移动，然后点击 **✓** 确认（或点击 **✕** 放弃）。新的顺序只在您确认时保存一次。

![重新排序模式：移动按钮和位置显示](../images/v4/Profiles/profile_reorder.png)

### 激活配置文件

选择一个配置文件，然后点击**▶ 激活**。在**激活**界面中，您可以调整**配置文件切换**的应用方式：

![激活界面：百分比、持续时间、时间偏移、时间](../images/v4/Profiles/profile_activate.png)

- **百分比**（30–250%，每次都从 100% 开始）：按比例调整整个配置文件。 100% 表示按原样使用；例如，70% 会将基础率和计算出的胰岛素剂量（餐时大剂量和矫正大剂量）都减少 30%。它不会改变您的血糖目标或碳水吸收。 See [Profile Percentage](#ProfileSwitch-profile-percentage) for the full effect.
- **持续时间**（0–10080 分钟，即最多 7 天）：切换持续多长时间。 **0 = 无限期**（直到您再次切换）；非零值会在结束时恢复到之前的配置文件。
- **临时目标 / 活动**：只有在您设置了**持续时间**并且**百分比**低于 100% 时才会出现。打开它，可以同时启动一个相同持续时间的[活动临时目标](#TempTargets-activity-temp-target)，就像您在运动前所做的那样。
- **时间偏移**：显示 *0h*；点击**更改**可以将时间表向前或向后移动最多 23 小时（适用于轮班工作或旅行）。请参阅[时间偏移](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile)。
- **重新使用**：当正在运行的切换的百分比不是 100% 或带有时间偏移时出现，例如**重新使用80% 0小时**。点击它可以填入相同的百分比和时间偏移，例如用于延长一个即将结束的切换。
    
    ![运行 80% 切换时的“重新使用”按钮](../images/v4/Profiles/profile_activate_reuse.png)

- **时间**：默认为*现在*。您可以选择另一个时间，最多为当前时间之前或之后 24 小时。设置在未来的切换会在该时间开始；与它一起设置的活动临时目标也会在该时间开始。
    
    ![选择配置文件切换的时间](../images/v4/Profiles/profile_activate_time_picker.png)

- **备注**：仅在[在对话框中显示备注](#Preferences-show-notes-field-in-treatments-dialogs)开启时显示。

如果所选百分比下的基础率与您的泵不兼容，顶部会出现警告，并且**▶ 激活**保持禁用：请选择其他百分比。

点击**▶ 激活**，然后在确认对话框中点击**确定**。之后，正在运行的配置文件的卡片上会带有**激活**标记。

```{admonition} 您的泵可能会对基础率取整 :class: note 每个泵只能按其自身的步长输注基础率（例如 0.05 U/h），因此它会对您**配置文件**中的基础率取整。然后 **AAPS** 会使用泵实际输注的基础率，因此 IOB 和 TDD 保持正确。如果泵每天输注的胰岛素比您的**配置文件**稍多或稍少，通知*“泵中的基础率配置文件已更新”*会告诉您相差多少，例如*“它每天输注 10.00 U，而非 10.12 U”*。

如果泵报告的基础率与您的**配置文件**相差很大，**AAPS** 会保留**配置文件**中的基础率，并请您检查泵中的基础率。

    <br />```{admonition} 百分比和时间偏移让一个配置文件用途更广
    :class: note
    与其创建许多相似的配置文件，不如保留一个基础配置文件，在反复出现的情况（生病、运动、旅行）下以不同的**百分比**或**时间偏移**来应用它。这正是[情景](Scenes.md)自动完成的事情。
    

配置文件切换不限于此界面。同样的切换也可以通过 **Wear OS 手表**、已配对的**客户端**（请参阅[主机 ↔ 客户端控制](../RemoteFeatures/ClientMasterControl.md)）、**[情景](Scenes.md)**或**自动化**规则来触发。

(ProfileSwitch-profile-percentage)=

## 配置文件百分比

用户了解**配置文件百分比**的基本功能至关重要。通过对**配置文件切换**应用百分比增加或减少，这将以相同的百分比提高或降低用户在**配置文件**中设置的参数。

例如：**配置文件切换**至130%（意味着用户胰岛素抵抗增加30%）将指示**AAPS**：

- **增加**基础率30%； 
- **降低****ISF**：通过除以1.3；
- **降低****I:C**：通过除以1.3。

请注意，降低**ISF**或**I:C**意味着比例增强，从而施用更多胰岛素。这一事实很容易被**AAPS**的新用户忽视。

选择后，**AAPS** 会重新调整默认基础率，并且 **AAPS**（开环或闭环）将继续在所选百分比的**配置文件**基础上工作。

**配置文件百分比**的影响总结如下表：

| 配置文件切换  
百分比 |   影响   |     I:C  
g/U      | Example  
15 g |          ISF  
mmol/L/U  
mg/dL/U          | U to lower  
2mmol/L  
40mg/dL |
|:------------:|:------:|:------------------:|:--------------:|:------------------------------------------:|:------------------------------:|
|     90%      |   较弱   | 5/0.9  
= **5.55** |     2.7 U      | 2.2/0.9  
=**2.4**  
  
40/0.9  
=**44.4** |             0.8 U              |
|   **100%**   | **标准** |       **5**        |    **3 U**     |                **2.2  
40**                |           **0.9** U            |
|     130%     |   较强   | 5/1.3  
=**3.85**  |     3.9 U      | 2.2/1.3  
=**1.7**  
  
40/1.3  
=**30.8** |             1.2 U              |

(ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile)=

## 昼夜节律百分比曲线的时间偏移

用户**配置文件**功能中的“时间偏移”可以将用户的**配置文件**设置围绕日常时钟（“昼夜节律”）移动到所需的小时数。这可以有助于以下情况：

- **night shift or pattern workers**: work night shifts by altering the number of hours to how much later/earlier in the **Profile** the user will go to bed or wake up; 
- **旅行中更改时区的用户**；或
- **1型糖宝**：在其**配置文件**中考虑到其固定的睡觉时间和胰岛素抵抗。如果出于某种原因，孩子预计睡觉时间较晚，看护者可以对孩子的**配置文件**应用“时间偏移”，以便**AAPS**在用户设定的时间段内对胰岛素抵抗做出反应。

这总是关于哪个小时的**配置文件**设置应替换当前时间的设置。这个时间必须偏移x小时。因此，请注意以下示例中描述的方向：

- 当前时间：12:00
- **正数** 时间偏移 
    - 2:00 **+10 h** -> 12:00
    - 由于正时间偏移，将使用2:00的设置，而不是通常用于12:00的设置。
- **负数** 时间偏移 
    - 22:00 **-10 h** -> 12:00
    - 由于负时间偏移，将使用22:00（晚上10点）的设置，而不是通常用于12:00的设置。

![配置文件切换时间偏移方向](../images/v4/Profiles/ProfileSwitch_PlusMinus2.png)

This mechanism of taking snapshots of the **Profile** allows a much more precise calculation of the past and the possibility to track **Profile** changes.

(ProfileSwitch-keep-for-later)=

## 保存配置文件切换以供后续使用

执行带有百分比和/或时间偏移的配置文件切换后，您可以将此临时配置文件复制到一个新配置文件中。

为此，请打开菜单（☰）→ **治疗**，然后转到**配置文件切换**标签页，请参阅[将配置文件切换克隆为新的配置文件](#your-aaps-profile-clone-profile-switch)。