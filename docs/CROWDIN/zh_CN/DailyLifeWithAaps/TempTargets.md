# 临时目标

## 什么是临时目标，以及在哪里设置和配置它们？

**临时目标**（或简称**TT**）是**AAPS**的一个功能，允许用户为计划中的活动更改其[**BG**（血糖）目标范围](#profile-glucose-targets)。这是通过**AAPS**调整用户的胰岛素使用量来实现的。

血糖目标（特别是短期目标，持续时间少于 4 小时）不必是您期望或希望血糖达到的*实际数值*。它是一个好方法，可以告诉 **AAPS** 更积极或更保守地调节，同时仍让您的血糖保持在范围内。

临时目标可以在以下范围内定义：

|     | 临时目标                  |
| --- | --------------------- |
| 最小值 | 4 mmol/L 或 72 mg/dL   |
| 最大值 | 10 mmol/L 或 180 mg/dL |

**AAPS** 提供三个内置的**临时目标**预设，分别适用于运动（**活动**）、进餐（**马上吃饭**）和预测的低血糖（**低血糖**）。它们位于**临时目标**界面（**管理** → **临时目标**）。您也可以直接点击主界面上的**目标标签**打开该界面。

用户应对在**AAPS**中选择**临时目标**时能取得的结果有合理的期望。达到期望的**BG**目标的成功程度取决于多种因素，包括：用户**AAPS**设置的可靠性、整体**BG**控制、**IOB**、胰岛素敏感性、胰岛素抵抗、运动期间的体力消耗程度等。

**临时目标**大约需要30分钟或更长时间才能达到期望的**BG**目标。 **AAPS**无法实现立即达到**BG**目标的效果，用户在选择**临时目标**时应考虑到这一点。

The sections below summarize the features of **Temp-Target Activity**, **Temp-Target Eating soon** and **Temp-Target Hypo**. 显示的数值是出厂默认值，您可以按自己的需要[调整每个预设](#TempTargets-change-preset-defaults)。

### TT - 活动

![临时目标-活动](../images/v4/TempTarget/TempTarget2.png)

**血糖目标（默认预设，可调整）**

AAPS 将在 1 小时 30 分钟内以 140 mg/dL 或 7.8 mmol/L 为目标

**用户在选择时可能需要考虑的其他因素**：

根据**BG**水平，**AAPS**将“减少”胰岛素使用量以达到**BG**目标。如果**BG**目标不在范围内（即高于用户**配置文件**中选择的**BG**目标），则**AAPS**可能会保持基础率不变。

在闭环模式下，**SMB**：

- *可能*会被停用（下文进一步讨论）；和/或
- basal may be activated if **AAPS** is in negative **IOB** or < 0.

用户可能还希望考虑：

- 在计划运动前 1-2 小时*选择*此 **TT**，以确保 IOB 已经降低（此 TT 的合适时间因人而异）；以及
- 在计划活动的持续时间内*选择*一个临时配置文件（降低）以确保减少**IOB**；
- *ensuring* **TT** is timed to be *deactivated* shortly before the exercise, because **IOB** is already reduced and some users experience a rapid rise in **BG** post exercise.

### TT - 马上吃饭

![临时目标 - 马上吃饭](../images/v4/TempTarget/TempTarget1.png)

**血糖目标（默认预设，可调整）**

AAPS 将在 45 分钟内以 90 mg/dL 或 5.0 mmol/L 为目标

**用户在选择时可能需要考虑的其他因素**：

在闭环模式下，**SMB**：

- 将保持激活状态；和/或
- 根据用户的**配置文件**设置，基础率也可能被激活。

根据**BG**水平，**AAPS**将在用户**AAPS**设置参数的范围内“增加”胰岛素使用量以达到期望的**BG**目标。

### TT - 低血糖

![临时目标 - 低血糖](../images/v4/TempTarget/TempTarget3.png)

**血糖目标（默认预设，可调整）**

AAPS 将在 1 小时内以 160 mg/dL 或 8.9 mmol/L 为目标

**用户在选择时可能需要考虑的其他因素**：

在闭环模式下，**SMB**：

- *可能*会被停用（下文进一步讨论）；和/或
- basal may be activated if **AAPS** is in negative **IOB** or < 0.

(TempTargets-manage-v4)=

## 设置和管理临时目标（管理 → 临时目标）

在 **AAPS** v4 中，您可以在**管理**界面（底部导航栏）→ **临时目标**（*“管理和设置临时目标”*）中管理 TT **预设**并启动临时目标。

![临时目标界面：预设轮播、编辑器和操作栏](../images/v4/TempTarget/tt_management.png)

该界面分为三部分：

1. **预设轮播**（顶部）：左右滑动浏览您的 TT 预设。每张卡片显示预设的**名称**、**目标**和**持续时间**；当前正在运行的 TT 会高亮显示。
2. **编辑器**（中间）：实际要使用的**临时目标**和**持续时间**，以及**激活**日期/时间。
3. **Action bar** (bottom) — **➕ add**, **delete** and the **▶ activate** button.

选择一张预设卡片后，它的**目标**和**持续时间**会载入编辑器。

```{admonition} 内置预设与自定义预设 :class: note 内置预设（**马上吃饭**、**活动**和**低血糖**）始终存在，**不能删除**（但您可以更改它们的数值并保存）。您自己创建的预设都是**自定义**预设，可以随意编辑或删除。

    <br />### 激活临时目标
    
    滑动到您需要的预设（它的数值会载入编辑器），可以在编辑器中调整**目标**/**持续时间**，然后点击 **▶ 激活**。 A confirmation shows the exact target, duration and reason before anything starts:
    
    ![Activation confirmation](../images/v4/TempTarget/TempTarget8.png)
    
    After you confirm, the temporary target starts immediately (or at the chosen **Activation** time) and runs for the set **duration**.
    
    ```{admonition} 编辑数值只对本次有效，不会更改预设
    :class: important
    编辑器中的**目标**和**持续时间**是**激活**在*此刻*要使用的数值。如果您更改了它们，这个更改是**临时的**：只用于本次激活，**不会修改已保存的预设**。这样您可以“调整后激活”一个一次性的 TT（例如今天以略有不同的目标激活*活动*），而不会永久更改预设。
    

### 保存对预设的更改

如果您*确实*想保留编辑后的数值，请**保存**：当编辑器中的数值与所选预设不同时，顶部工具栏中会出现一个**保存**图标。点击它会把当前的**目标**和**持续时间**（自定义预设还包括名称）存回所选预设。对于内置预设，操作栏中还会出现一个**恢复为默认值**按钮（↺）：它会恢复该预设的默认数值。

![带有保存图标和恢复为默认值按钮的临时目标界面](../images/v4/TempTarget/tt_preset_save_revert.png)

所以简单的规则是：

- **激活** → 数值只使用**一次**（预设不变）。
- **保存** → 让这些数值成为预设的**新默认值**。

要把内置预设恢复为出厂时的状态，请选择它并点击 **↺ 恢复**按钮。只有当**内置**预设的当前数值与出厂默认值不同时，该按钮才会出现在操作栏中；它会恢复该预设原来的**目标**和**持续时间**。

### 添加和删除预设

- **➕ 添加**：用当前编辑器中的数值创建一个**新的自定义预设**。新卡片会出现在轮播中。
- **Delete** — remove the selected **custom** preset. 内置预设（*马上吃饭*、*活动*、*低血糖*）不能删除。

当您至少有两个**自定义**预设时，还可以更改它们在轮播中的顺序：点击顶部栏中的**重新排序**图标（⇅），用 **◀ / ▶ 移动按钮**移动居中的卡片，然后点击 **✓** 确认。内置预设的位置保持不变，只有自定义预设可以移动。（这些控件与[调整配置文件顺序](ProfileSwitch-ProfilePercentage.md)的控件相同。）

您的预设属于同步的配置，因此会在主机和已配对的客户端之间共享。

### 设置临时目标的其他方法

不打开此界面也可以设置临时目标：

- 使用**碳水化合物对话框中的 TT 开关**，请参阅[下文](#TempTargets-carbs-dialog)，
- 使用**[快速启动器工具栏](QuickLaunch.md)上的预设按钮**：*配置快速启动器*中的*临时目标预设*类别为每个预设提供一个一键按钮，
- 在 **Wear OS 手表**上（**临时目标**菜单项/卡片），
- 在已配对的**客户端**上，请参阅[主机 ↔ 客户端控制](../RemoteFeatures/ClientMasterControl.md)，
- 作为**[情景](Scenes.md)**的一部分（*临时目标*动作），或
- 通过**自动化**规则（*启动临时目标* / *停止临时目标*）。

* * *

(TempTargets-where-can-i-select-a-temp-target)=

## 我可以在哪里选择临时目标？

最快的方法是点击主界面上的**目标标签**（它显示您当前的目标范围）：

![主界面上的目标标签](../images/v4/TempTarget/TempTarget6.png)

这会打开上文介绍的**临时目标**界面：滑动到一个预设，然后点击 **▶ 激活**。也可以通过**管理** → **临时目标**进入同一界面。

(TempTargets-carbs-dialog)= 输入碳水化合物时，您完全不需要打开**临时目标**界面：**碳水化合物对话框**（**治疗** → **碳水化合物**）顶部有**开始低血糖临时目标**、**开始“马上吃饭”临时目标**和**开始运动临时目标**开关。打开其中一个开关，相应的预设会与碳水化合物记录一起激活：

![碳水化合物对话框中的 TT 开关](../images/v4/TempTarget/TempTarget5.png)

    {admonition} 自动低血糖临时目标
    :class: note
    如果您在血糖低于 72 mg/dL（4 mmol/L）时打开**碳水化合物对话框**，**AAPS** 会为您预先选中**开始低的临时目标**开关（除非已经有一个更高、剩余时间更长的临时目标正在运行）。

(TempTargets-change-preset-defaults)=

## 我如何更改默认的临时目标并用自己的偏好覆盖它？

每个预设的**目标**和**持续时间**直接在**临时目标**界面上编辑，首选项中已不再有单独的设置项：

1. 打开**临时目标**界面（点击目标标签，或**管理** → **临时目标**）。
2. 滑动到您要更改的预设。
3. 在编辑器中调整**临时目标**和/或**持续时间**。
4. 点击顶部工具栏中出现的**保存**图标。

![编辑预设：工具栏中的保存图标，操作栏中的恢复按钮](../images/v4/TempTarget/TempTarget7.png)

当编辑器中的数值与内置预设的出厂数值不同时，操作栏中还会出现一个 **↺ 恢复**按钮，点击它可以恢复该预设原来的目标和持续时间。

## 我如何取消一个正在运行的临时目标？

临时目标运行期间，主界面上的目标标签会显示目标和剩余时间。点击它：在**临时目标**界面上，正在运行的预设会高亮显示为**激活**，底部工具栏的末尾、**▶ 激活**按钮左侧会出现一个红色的 **✗ 取消**按钮。点击它并确认：

![取消正在运行的临时目标](../images/v4/TempTarget/TempTarget9.png)

也可以在 **Wear OS 手表**上、在已配对的**客户端**上，或通过**自动化**规则（*停止临时目标*）停止正在运行的临时目标。

(TempTargets-hypo-temp-target)=

## 低血糖临时目标

**临时目标-低血糖**允许**AAPS**通过减少胰岛素摄入量来防止用户经历低血糖。如果用户预测他们的**BG**将会下降：通常，**AAPS**应该能够处理，但这很大程度上取决于用户**AAPS**设置的稳定性。**临时目标-低血糖**使用户能够提前预测低血糖并更新**AAPS**以减少胰岛素。

有时，当食用低血糖治疗的碳水化合物时，用户的**BG**可能会迅速上升，**AAPS**将通过启用**SMB**来纠正快速上升的**BG**。

一些用户希望在**临时目标-低血糖**期间避免给予**SMB**。方法是在**设置** → **OpenAPS SMB** 中关闭*“启用具有高临时目标的 SMB”*（见下文）：

- Advanced, objective 9: the user can enable *“High temp target raises sensitivity”* for **Temp-Targets** of 100 mg/dL (5.6 mmol/L) or higher in OpenAPS SMB, **AAPS** will be more sensitive.

- Advanced, objective 9: the user can deactivate *“Enable SMB with high temp target”*, so that even if **AAPS** has COB > 0, “Enable SMB with low temp target” or “Enable SMB always” enabled and OpenAPS SMB active, **AAPS** will not give SMBs while high temp targets are active.

注意：如果您在血糖低于 72 mg/dL 或 4 mmol/L 时打开**碳水化合物对话框**，**AAPS** 会自动预先选中**开始低血糖临时目标**开关。

(TempTargets-activity-temp-target)=

## 临时目标-活动

在运动前和运动期间，用户可能需要一个更高的目标来防止活动期间出现低血糖。

为了简化**临时目标-活动**，用户可以配置默认的**临时目标-活动**，通过减少胰岛素使用量来提高**BG**水平，以减缓**BG**下降并避免低血糖。

**AAPS** 的新用户可能需要多做尝试，按个人情况调整**临时目标-活动**的默认设置，使这个功能最适合自己。每个人在运动期间达到稳定BG控制的能力都是不同的。另请参阅[FAQ中的运动部分](#FAQ-sports)。

Some users also prefer to activate a **Profile switch** (being a Profile decrease < 100% to reduce insulin delivery by **AAPS**) before and while **Temp-Target Activity** is on. 您可以一步同时启动两者：点击主界面上的配置文件名称，点击圆形的 **▶** 按钮，设置低于 100% 的**百分比**和**持续时间**，然后打开**临时目标 / 活动**。请参阅[更改配置文件百分比](#ProfileSwitch-change-percentage)。

高级，目标 9：在 OpenAPS **SMB** 中，对于 100 mg/dL（5.6 mmol/L）或更高的**临时目标**，用户可以启用*“高临时目标提高敏感性”*。 99 mg/dL（5.5 mmol/L）的目标是正常目标，既不高也不低。那么 **AAPS** 会更加敏感。

此外，如果关闭了*“启用具有高临时目标的 SMB”*，即使 COB > 0、启用了*“启用具有低临时目标的 SMB”*或*“始终启用 SMB”*并且 OpenAPS **SMB** 处于活动状态，**AAPS** 也不会输注 **SMB**。

(TempTargets-eating-soon-temp-target)=

## 临时目标 - 马上吃饭

**Temp-Target Eating soon** can help accomplish a gentle drive down of **BG** and ensure there is ample **IOB** before eating.

This can be an important tool for those users who do not pre bolus, however the efficacy of **Temp-Target Eating soon** will depend on a number of factors including: the user’s settings, if they eat a low carb diet and whether they are using a fast acting insulin (like Fiasp or Lyumjev) in order to eliminate the need to pre bolus. Ordinarily, until users are experienced in **AAPS** they should expect to pre bolus when using **Temp-Target Eating soon** and this is particularly so, if eating a high carb diet.

您可以在文章['How to do “eating soon” mode'](https://diyps.org/2015/03/26/how-to-do-eating-soon-mode-diyps-lessons-learned/)或[此处](https://diyps.org/tag/eating-soon-mode/)了解更多关于“即将进食模式”的信息。

高级，[目标9](#objectives-objective9)：如果您使用OpenAPS SMB并启用了“*低临时目标降低敏感性*”，**AAPS**将稍微更积极地工作。此选项要求**临时目标**为 98 mg/dL（5.4 mmol/L）或更低。

## 我如何在临时目标期间关闭SMB？

操作方法：打开**设置** → **OpenAPS SMB**，关闭*“启用具有高临时目标的 SMB”*。

![“启用具有高临时目标的 SMB”首选项](../images/v4/TempTarget/TempTargetSMB.png)

这将确保即使 COB > 0、启用了*“启用具有低临时目标的 SMB”*或*“始终启用 SMB”*并且 OpenAPS SMB 处于活动状态，**AAPS** 也不会给予 **SMB**。