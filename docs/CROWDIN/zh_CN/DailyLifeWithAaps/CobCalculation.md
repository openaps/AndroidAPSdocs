# 活性碳水（COB）计算

## AAPS如何计算COB值

当用户以饮食记录或碳水化合物校正方式输入碳水化合物时，**AAPS**将把该计算结果纳入当前活性碳水化合物（**COB**）。​ **AAPS**然后根据观察到的用户**BG**（血糖）值的偏差来计算用户碳水化合物的吸收情况。 The rate of absorption depends on the carb’s sensitivity factor (**CSF**). 这不是用户**配置文件**中的一项设置，而是由 **AAPS** 根据 **ISF/I:C** 设置计算出来的，它表示 1 g 碳水化合物会使用户的**血糖**升高多少 mg/dL。

## 碳水化合物敏感系数（Carb Sensitivity Factor，CSF）

**AAPS**采用的公式是：

- 吸收的碳水 = 血糖变化 * ic / isf。

对用户**配置文件**的影响包括：

- _increase_ **IC** - by increasing the carbs absorbed every 5 minutes thus shorten total time of absorption;

- _增加_ **ISF**——通过减少每 5 分钟吸收的碳水化合物来延长总吸收时间；以及

- _change_ **Profile Percentage** - increase/decrease both values thus has no impact on carbs absorption time.

For example, if the user’s **Profile** **ISF** is 100 and the **I:C** is 5, the user’s Carb Sensitivity Factor would be 20. 用户的**血糖**每升高 20 mg/dL，**AAPS** 就会计算为吸收了 1 g 碳水化合物。正的**IOB**也会影响**COB**的计算。因此，如果 **AAPS** 预测由于 **IOB** 用户的**血糖**会下降 20 mg/dL，但血糖实际上保持平稳，**AAPS** 也会计算为吸收了 1 g 碳水化合物。

根据用户在**AAPS**中选择的敏感性算法，碳水化合物也会通过以下描述的方法被吸收。

## 碳水化合物敏感性 - Oref1

指定时间后，未吸收的碳水化合物将被切断：

![Oref1](../images/cob_oref0_orange_II.png)

![采用 Oref1 截断的 COB 图](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中图表看起来略有不同，但 **COB** 图表显示的信息相同。
```


## 碳水化合物敏感性 - 加权平均（WeightedAverage）

吸收计算使得在指定时间后COB = 0：

![AAPS, WeightedAverage](../images/cob_aaps2_orange_II.png)

如果采用最小碳水化合物吸收（min_5m_carbimpact）而非根据**血糖（BG）**偏差计算得出的值，那么在**活性碳水（COB）**图上会出现一个橙色的点。

(CobCalculation-detection-of-wrong-cob-values)=
## COB错值检测

**AAPS** will warn the user if they are about to bolus with **COB** from a previous meal if the algorithm detects current **COB** calculation as incorrect. 在这种情况下，它将在使用校正注射向导后的确认屏幕上为用户提供额外的提示。

### AAPS如何检测错误的COB值

通常，__AAPS__ 通过**血糖**偏差来检测碳水化合物的吸收情况。若用户已输入碳水化合物但**AAPS**无法通过**BG**偏差检测其预估吸收量，系统将采用[min_5m_carbimpact](#Preferences-min_5m_carbimpact)方法进行吸收量计算（即所谓的"回退机制"）。​ 由于这种方法只计算最小碳水化合物吸收量，而不考虑**BG**偏差，因此可能会导致错误的COB值。

![关于错误的碳水化合物吸收量（COB）值的提示](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

在上面的截图中，有 66% 的时间，碳水吸收是用 min_5m_carbimpact 计算的，而不是用从偏差中检测到的值。这表明用户实际的**活性碳水**可能比算法计算的要少。

### 如何应对此警告

- 考虑取消注射——按“取消”而不是“确定”。
- 使用胰岛素向导重新计算即将摄入餐食，保持**COB**处于未勾选状态。​
- 如果您需要补针，请手动输入。
- Be careful not to overdose or stack insulin!


### 为什么算法不能正确检测COB？

这可能是因为：
- 用户可能在输入时高估了碳水化合物量。
- 上一餐后进行了活动/锻炼。
- 碳水系数需要调整了
- min_5m_carbimpact的值设置错误（建议使用SMB时为8，使用AMA时为3）。


## 手动校正输入的碳水化合物

如果碳水化合物被高估或低估，可以按照[这里](#screens-bolus-carbs)的说明，在**治疗历史**界面中进行更正。


## 碳水修正 - 如何删除治疗中的碳水化合物条目


可以使用**治疗历史**界面删除错误的碳水化合物条目来进行更正。这可能是因为用户高估或低估了碳水化合物的摄入量：

![从治疗历史中删除碳水化合物条目](../images/treatments_history_delete_carbs.png)

1. 在 **AAPS** 主界面上查看并记住当前的 **COB** 和 **IOB**。
2. 打开**治疗历史**（侧边菜单 → *治疗历史*），进入**碳水与大剂量**标签页。 Depending on the pump, the carbs might show together with insulin in one line or as a separate entry (e.g. with Dana RS).
3. **长按**错误的碳水化合物条目，列表会切换到**选择模式**，每一行都有一个复选框，该条目已被勾选（上图中标记为 **1**）。同时勾选您还想删除的其他条目。
4. 点击顶部栏中的 **🗑 删除**图标（标记为 **2**）并确认。确认对话框会准确列出将要删除的内容。
5. 再次查看 **AAPS** 主界面上的 **COB**，确认碳水化合物已成功删除。
6. 如果碳水化合物和胰岛素在同一行中，请对 **IOB** 做同样的检查。
7. 如果碳水化合物没有按预期移除，并且如本节所述添加了额外的碳水化合物，那么活性碳水（**COB**）的输入将会过高，这可能导致**AAPS**输送过多的胰岛素。
8. 通过**碳水化合物**对话框（**治疗** → **碳水化合物**）输入正确的碳水化合物数量，并设置正确的事件时间。
9. 如果碳水化合物和胰岛素在同一行中，用户还应重新添加胰岛素的数量。请确保设置正确的事件时间，并在确认新条目后查看主界面上的 **IOB**。

