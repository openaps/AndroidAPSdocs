(Open-APS-features-DynamicISF)=
# 动态 ISF（DynISF）

迄今为止，在使用 **AMA** 和 **SMB** 时，**ISF**（胰岛素敏感系数）在 **配置文件** 中被定义为静态值，并在一天中的每个时间段固定不变。但实际上，一个人的 **ISF** 并不是那么固定，它会随**血糖**水平而变化：在**血糖**较高时，要让**血糖**下降 50 mg/dL / 3 mmol/L，需要的胰岛素比血糖较低时更多。 [Autosens](#Open-APS-features-autosens) 是首个尝试解决此问题的算法，通过在非进餐时间调整 **ISF**。

**动态 ISF**（也称为 **DynISF**）具有相同目的，但更为先进，可全天候使用。此功能仅建议已熟练掌握 **AAPS** 控制与监测的高级用户使用。在尝试使用前，请仔细阅读下文 [启用动态 ISF 时的注意事项](#dyn-isf-things-to-consider-when-activating-dynamicisf)。

```{admonition} CAUTION - Automations or Profile Percentage change
:class: warning

使用**自动化**时务必谨慎。这对 **动态 ISF** 尤为重要。

启用 **动态 ISF** 时，请禁用所有通过 **自动化规则** 临时更改 **配置文件** 的操作，因为这会导致 **动态 ISF** 在纠正大剂量时过于激进，从而引发低血糖。这正是**动态 ISF** 的设计目的，因此在**血糖**偏高时，无需让 **AAPS** 通过自动化额外提供胰岛素。

```

要使用**动态 ISF**，**AAPS** 的数据库中需要至少 7 天的用户 **AAPS** 数据。

## What does Dynamic ISF do?

**动态 ISF** 根据以下因素动态调整胰岛素敏感系数（**ISF**）：

- 每日胰岛素总剂量（**TDD**）；以及
- 当前和预测的血糖值。

When using **Dynamic ISF**, the **ISF** values entered in the **Profile** are not used at all anymore, except as a fallback if there is not enough TDD data in **AAPS** database (*i.e.* fresh reinstallation of the app).

**SMB/AMA 示例** - 用户**配置文件**中由用户设定并被 **SMB** 和 **AMA** 使用的静态 **ISF**。

![静态ISF](../images/DynamicISF/profile_viewer_isf.png)

**动态 ISF 示例** - 由 **动态 ISF** 动态调整的 **ISF** 值。

![动态ISF](../images/DynamicISF/DynISF2.png)

红色圆圈标注部分显示：`配置文件 ISF` -> `由 DynISF 计算的 ISF`。 <br/> Tapping on this section shows a dialog with additional information, such as the **ISF** used for the calculator and carbs absorption (see [Other usages of ISF](#dynisf-other-usages-of-isf) below).

**DynISF** 值也可以显示在图表中：点击主界面图表下方的**添加图表**，然后选择 **VSENS**（可变敏感度）。它显示为一条白线（上图底部）。

## How is Dynamic ISF calculated?

**动态 ISF** 使用 Chris Wilson 的模型来确定 **ISF**，而不是使用用户在**配置文件**中设置的静态 **ISF** 值。详细解释可参考： [Chris Wilson on Insulin Sensitivity (Correction Factor) with Loop and Learn, 2/6/2022](https://www.youtube.com/watch?v=oL49FhOts3c)。

实现中使用的 **动态 ISF** 公式为：`ISF = 1800 / ((TDD * DynISF 调整因子) * Ln((当前 BG / 胰岛素除数) + 1))`

公式中各变量的详细说明如下：<br/> 注：`Ln` 表示自然对数（数学函数）。

该公式用于计算当前的 **ISF**，也用于 oref1 [对 **IOB**、**ZT**（零临时基础率）和 **UAM** 的预测](#aaps-screens-prediction-lines)。此外，也用于 **COB** 和大剂量向导（参见下文 [ISF 的其他用途](#dynisf-other-usages-of-isf)）。

### 总日剂量（TDD）
TDD将使用以下值的组合：
1.  7 天平均 **TDD**；
2.  前一天的**TDD**；
3.  过去八小时胰岛素使用量的加权平均值，并推算出24小时的值。

上面公式中使用的 **TDD**，由以上三个值各占三分之一加权得出。

### 动态 ISF 调整系数

此值在用户的**设置**中设定，用于使**动态 ISF** 更激进或不那么激进。详见下文 [首选项](#dyn-isf-preferences)。

### 胰岛素除数
胰岛素除数取决于所使用的胰岛素的峰值，并且与峰值时间成反比。对于Lyumjev，此值为75；对于Fiasp，为65；对于常规速效胰岛素，为55。

### 基于预测 BG 的 ISF 用于剂量决策

动态敏感度使用 **当前 BG** 值计算，并在 **AAPS** 中显示为当前 ISF。但在剂量计算时，oref1 算法会使用 **未来 ISF**。

这样做是为了在**血糖**偏低或预测会偏低时，防止输注过多胰岛素。

**未来 ISF** 使用相同公式，但可能以 **预测最低 BG** 替代**当前 BG**。[按 oref1 计算的](#aaps-screens-how-predictions-become-a-dosing-decision)**最低预测血糖**，是在整个预测过程中预计血糖会达到的最低值。

* If the current **BG** is above target<br/> **and** if **BG** levels are flat, within +/- 3 mg/dL:<br/>BG is used in the formula as follows: `average(minimum predicted BG, current BG)`.
* If eventual **BG** is above target and glucose levels are increasing,<br/> **or** eventual **BG** is above current **BG**:<br/>BG is used in the formula as follows: `current BG`.
* 其他情况：<br/>公式中按以下方式使用血糖：`minimum predicted BG`。

下面的截图展示了上述情况，是一个简化的说明。橙色点使用**预测血糖**，紫色点使用**平均值（预测血糖，当前血糖）**，蓝色点使用**当前血糖**。

![DynISF_BGValue.png ](../images/DynamicISF/DynISF_BGValue.png)

(dynisf-other-usages-of-isf)=
## ISF 的其他用途

### ISF 与碳水吸收

如 [活性碳水（COB）计算](../DailyLifeWithAaps/CobCalculation.md) 页面所述，通常用以下公式计算 COB 的吸收：   
`absorbed_carbs = deviation * ic / isf`  
启用**动态 ISF** 时，这里使用的 **ISF** 是过去 24 小时动态 ISF 值的平均值。

### 大剂量向导中的 ISF

使用[大剂量向导](#aaps-screens-bolus-wizard)时，如果**血糖**高于目标，会使用 **ISF** 来增加矫正剂量。

启用**动态 ISF** 时，这里使用的 **ISF** 是过去 24 小时动态 ISF 值的平均值。

(dyn-isf-preferences)=
## 设置

要启用此功能，请在[设置 > OpenAPS SMB](#Preferences-openaps-smb-settings) 中勾选**启用动态灵敏度**。启用后将显示新设置项。

![动态 ISF 设置](../images/preferences/settings_dynamic_isf.png)

(dyn-isf-adjustment-factor)=
### 动态 ISF 调整系数
**动态 ISF** 基于一条应该适用于所有人的规则，这意味着 **TDD** 相同的人会有相同的敏感度。由于个体差异，**调整系数** 允许用户自定义胰岛素敏感度相对于“标准”值的比例。

**调整系数**的取值范围为 1% 至 300%。作为 **TDD** 的乘数：

* 将此值提高到 100% 以上会使 **DynISF** 更激进：**ISF** 值会变得*更小*（_即_需要更多胰岛素才能使**血糖**下降一点点）
* 将此值降低到 100% 以下会使 **DynISF** 不那么激进：**ISF** 值会变得更大（_即_只需要较少的胰岛素就能使**血糖**下降一点点）。

激活[带百分比的**配置文件切换**](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)时，**调整系数**也会改变。较低的**配置文件百分比**会降低**调整系数**，较高的**配置文件百分比**则会提高它。

For example, if your **Adjustment Factor** is 80%, and **Profile Switch** to 80% is actioned, the resulting **Adjustment Factor** will be `0.8*0.8=0.64`.

这意味着使用 **DynISF** 时，可通过 **配置文件百分比** 手动临时调节敏感度，适用于运动（降低百分比）、疾病（提高百分比）等场景。

### LGS 阈值

低于此**血糖**值时将暂停胰岛素输注（低血糖暂停）。默认为标准目标模型。用户可以将此值设在 60 mg/dL（3.3 mmol/L）到 100 mg/dL（5.5 mmol/L）之间。低于 65/3.6 时将使用默认模型。

### 动态 ISF 调整灵敏度

此设置（*“使用动态 ISF 时，调整灵敏度计算方式。”*）代替 Autosens，并以过去 24 小时 **TDD** / 7 天 **TDD** 为依据来增加或降低基础率，方式与标准 Autosens 相同。如果启用了根据敏感性调整目标的选项，则此计算值也用于调整目标。与Autosens不同，此选项不会调整**ISF**值。

(dyn-isf-things-to-consider-when-activating-dynamicisf)=
## 启用动态 ISF 的注意事项

* **动态 ISF** 仅推荐给已经熟练掌握 **AAPS** 控制和监测的高级用户。最好在使用 **​SMB**​ 实现良好控制后再尝试 **​动态 ISF**。
* 禁用所有基于 ​**BG**​ 触发 ​**配置文件百分比**​ 的[ **自动化**](../DailyLifeWithAaps/Automations.md)，避免胰岛素过量导致低血糖。这已是 ​**动态ISF**​ 算法的一部分。
* [配置文件百分比](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) 会影响动态 ISF计算（参见 [动态 ISF 调整系数](#dyn-isf-adjustment-factor)）。长期使用非 100% 的**配置文件百分比**属于不良实践，如果您确定您的**配置文件**已经改变，请用修改后的值创建一个新的**配置文件**，来代替带特定百分比的**配置文件**。
* ​**动态 ISF**​ 可能不适用于所有人。尤其是以下情况：
  * 生活方式波动大（饮食或运动不规律）；
  * TDD 或敏感度日间差异显著。
* **调整系数**的初始值没有精确的设置指南。不过，作为起点：假设您的**配置文件**数值正确，当血糖处于目标范围内且 **BG** 水平平稳时，**DynISF** 值应与您之前**配置文件**中的值大致相同。<br/>如果您发现**动态 ISF** 过于激进，请降低**调整系数**，反之亦然。
* 尽管 **DynISF** 完全不使用**配置文件 ISF**，但如果您发现您的敏感度与之前存储在**配置文件**中的值相差很大，您应该考虑及时更新配置文件。 This may be useful in case you lose your **AAPS** data (_e.g._ new phone, new **AAPS** version…), as your **Profile ISF** will be used as fallback for the next 7 days.