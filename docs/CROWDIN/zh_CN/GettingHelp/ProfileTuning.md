(tweaking-the-aaps-profile)=
# 配置文件调整指南

```{admonition} This is NOT a medical advice
:class: warning
请与您的医护团队合作，获取糖尿病管理方面的支持和建议。</br>
请在完成所有 **AAPS** 目标并[正确设置好您的**配置文件**](https://androidaps.readthedocs.io/en/latest/SettingUpAaps/YourAapsProfile.md)之后，才使用本指南。
```

本指南解释在给定__配置文件__下 OpenAPS 算法结果的逻辑，并说明在观察到某些情况或规律时，可以调整 **AAPS** 中的哪些值。下面关于基础率测试的建议，可能与您的医护团队的建议不同。

使用**闭环**可以让基础率测试更容易，并且在您的__配置文件__基础率过强时，可以大大降低低血糖的风险。

## 更改配置文件设置的方法

1. 请确保您已阅读并理解下面 __AAPS__ 推荐的设置和建议。如果不遵循这些建议，调整过程可能会出现问题，也更难得到调整良好的__配置文件__
2. 请**在几天内**仔细观察和比较您的__血糖__和 __IOB__ 的变化。
3. 请留意 **AAPS** 中（几乎）每天在同一时间出现的规律。
4. 在数天内进行观察非常重要。只用一天观察到的数据来决定如何调整__配置文件__，结果往往不好。
5. 当您观察到一个会重复出现的规律后，例如在下午 1 点看到__血糖__突然升高或 __IOB__ 为负值，才开始对您的__配置文件__做小的更改。
6. 每次只更改一项内容，这一点很重要。例如在下午 1 点左右将您的基础率提高 10%。
7. 每次更改后，都要在接下来的几天里观察它对您的__血糖__和 __IOB__ 的影响，这一点很重要。
8. 重复这个模式：观察、判断、如有需要再次微调。

别着急，慢慢来！

## 调整基础率时的推荐设置与建议

- 在[启用闭环](#AapsScreens-loop-status)的状态下进行所有测试。
- **<u>关闭</u>所有[自动化](../DailyLifeWithAaps/Automations.md)**
- **<u>关闭</u> [DynISF](#Open-APS-features-DynamicISF)、[AutoISF](#Open-APS-features-auto-isf)、[AutoSens](#Open-APS-features-autosens)**，这样它们就不会尝试调整您的配置文件。
- 测试期间不要进行手动操作（手动大剂量、临时目标等……）：只让系统使用**配置文件**中的设置。
- 对于[附加图表](#AapsScreens-section-g-additional-graphs)：在图表 1 中使用“活性胰岛素”和“基础率”。在图表 2 中使用“活性碳水化合物”（以及“敏感度变化”）。在图表 3 中使用“偏差”和“血糖影响”。寻求建议时，请务必在截图中包含这些图表。
- COB=0[*](#profiletuning-cob-zero)

其他最好避免的情况，因为它们会影响数据，并可能导致错误的结论：
- 无身体活动。
- 无压力。
- 无疾病。
- 无极端天气，如高温或低温。
- 没有泵或 CGM 故障。
- 没有未报备的碳水化合物。

另请注意：
- 如果您的[基础率配置文件](#your-aaps-profile-basal-rates)正确，当您在目标血糖、COB=0[*](#profiletuning-cob-zero) 且 IOB=0 时，无论 **ISF** 是多少，您都会一直保持在目标血糖（只有当您高于**血糖**目标时才会使用 **ISF**）。
- 您需要查看当前的 **IOB**，也要查看 **IOB** 图表，以观察过去几个小时内 **IOB** 是怎样变化的。

(profiletuning-cob-zero)=

***COB = 0**

意味着餐食已消化完毕，体内不再有碳水化合物。

**AAPS** 可能会显示 [COB=0，而您体内仍有碳水化合物](../DailyLifeWithAaps/CobCalculation.md)。

(profiletuning-cob-zero-early)=

**COB 过早降为 0**

如果 COB 已降为 0，而您的血糖仍因这一餐继续上升，并且您在 COB 图表上看到橙色圆点，说明 **AAPS** 按[最小碳水吸收量](#cob-calculation-oref1)减去了碳水化合物，速度比您实际吸收的更快。

- 请先检查您的 IC 和 ISF：请参阅[为什么算法不能正确检测COB？](#cob-calculation-why-not-detected)。
- 对于吸收缓慢的一餐，[扩展碳水](../DailyLifeWithAaps/ExtendedCarbs.md)可将碳水化合物分布在几个小时内。
- 您可以调低 **SMB 5 分钟最小碳水影响**（请参阅 [min_5m_carbimpact](#Preferences-min_5m_carbimpact)）。请先阅读下面的警告。
- **灵敏度 AAPS** 和**灵敏度 WeightedAverage** 根据每一餐的碳水化合物量计算最小值。但只有**灵敏度 Oref1** 能检测未报备进餐（UAM）：请参阅[灵敏度检测](../DailyLifeWithAaps/SensitivityDetectionAndCob.md)。

```{admonition} Be careful when you change this value
:class: warning
- 数值**过高**会使 COB 过早降为零。这时闭环会输注较少的胰岛素，您的血糖可能会在一段时间内持续偏高。
- 数值**过低**会使 COB 在碳水化合物吸收完后仍保留数小时。这时闭环会为已经不存在的碳水化合物输注胰岛素，这可能导致低血糖。这是更危险的一种情况。

请小幅度地逐步更改该值，并连续几天观察您餐后的 COB 和血糖。
```

## [配置文件](../SettingUpAaps/YourAapsProfile.md)的定义

**配置文件过强**表示以下几项中的某些组合：

- [ISF](#your-aaps-profile-insulin-sensitivity-factor) 数值太小。
- [基础率](#your-aaps-profile-basal-rates)数值太大。
- [I:C](#your-aaps-profile-insulin-to-carbs-ratio) 数值太小。

## IOB 观察

*注意：您也可以在 Nightscout 报告中使用 Loopalyzer 的 IOB 图表来查看多日的 IOB。*

如果几天后您观察到以下规律，请考虑进行以下更改：

### IOB 为正

- **配置文件**中的基础率可能不够强（也可能是因为未报备的进食、生病、输注部位吸收不好等原因）

![IOB 为正](../images/troubleshooting/profiletuning/PositiveInsulin.png)

### IOB 为负

- 默认基础率过强。
- 可能是之前运动或身体活动的影响。

![IOB 为负](../images/troubleshooting/profiletuning/NegativeInsulin.png)

- 上一餐：大剂量过多（导致很长时间的零临时基础率）

![IOB 为负](../images/troubleshooting/profiletuning/NegativeInsulin2.png)

## 血糖目标观察

### 持续处于高位

- __ISF__ 数值太高，不够强（计算出的胰岛素太弱）

![持续处于高位](../images/troubleshooting/profiletuning/StuckHigh.png)

- __配置文件__中的基础率可能不够强（**SMB** 没有足够的“基础率储备”可以使用）
- 某个安全限制（[MaxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over)？）可能已经生效，正在限制胰岛素输注。请在 **APS** 插件界面中查看（**配置 → APS → 打开插件**）；请参阅 [SMB](#Open-APS-features-super-micro-bolus-smb)。
- 技术问题：输注部位吸收、输注管路等……

### 持续处于低位

- __ISF__ 过强，需要将数值调高
- __配置文件__中的基础率过强（如果 IOB 同时为负）

### 过山车式波动（忽高忽低）

- **ISF** 过强？请查看 [您的 AAPS 配置文件](#your-aaps-profile-insulin-sensitivity-factor)

![过山车（忽高忽低）](../images/troubleshooting/profiletuning/StrongISF.png)

## 餐后血糖观察

### 快速上升，血糖变高

- 食物中含有快速吸收的碳水化合物（例如果汁）。
- 请考虑提前大剂量，或把提前大剂量再提前一点。
- 大剂量（IC 或注射的百分比）不够强。

![升高](../images/troubleshooting/profiletuning/FastRise.png)

### 快速上升，然后血糖变低

- 请考虑提前大剂量，您的**配置文件**可能太激进（对上升过度纠正）
- 大剂量过强。



## [如何计算您的 I:C](#your-aaps-profile-insulin-to-carbs-ratio)

1. 首先，您的**配置文件**中需要有正确的默认基础率设置。
2. 从目标血糖开始，最好没有负的 IOB。
3. 在**管理 → 胰岛素泵**（或泵历史）中记录已输注的胰岛素总量，记为开始胰岛素（Start insulin）。非常准确地称量一份已知碳水化合物含量的食物，并记录开始时间和开始时的 IOB（Start IOB）。然后使用向导（使用当前配置的 I:C）在 **AAPS** 中输入碳水化合物和大剂量信息。别忘了吃掉这些碳水化合物 ;)
4. 几个小时后，当 COB=0[*](#profiletuning-cob-zero) 并且您回到目标血糖时，记录结束时间，记下结束时的 IOB（End IOB），并像之前一样查看已输注的胰岛素总量，记为结束胰岛素（End insulin）。*注意：时间段长短并非关键，只要长于您的消化时间即可*
5. 用开始和结束时的胰岛素总量之差，减去或加上 End IOB - Start IOB 的差值。然后减去根据您的**配置文件**设置计算出的基础胰岛素。
6. 如果__血糖__在目标范围内，您就得到了“消化”这些碳水化合物所用的胰岛素总量。计算您的 **I:C**。

### I:C 计算的解释

- 如果**配置文件**的默认基础率正确，在任何时间段内，您都应该保持在目标血糖，IOB 接近 0。这时您只得到**配置文件**中的基础率。
- 您在此基础上加入了碳水化合物和大剂量。等待您的身体消化完所有碳水化合物，并回到**血糖**目标。您的胰岛素用量将是基础率与处理碳水化合物所需胰岛素的总和。您计算出用于基础率的胰岛素（使用您的**配置文件**），多出来的部分就是用于消化碳水化合物的胰岛素。
- 如果时间段过短，会有未消化的碳水化合物，因此“处理碳水化合物所需的胰岛素”将不准确。
- 如果时间段过长，没有任何坏处。您会消化完所有碳水化合物，并得到更多的基础率胰岛素。最后，您会从胰岛素总量中减去基础率胰岛素，所以延长的时间段（用了更多基础率）不会影响结果。

最初由 @Robby（Discord）写成，介绍帮助调整您的 **AAPS 配置文件**的技巧，并由社区审阅和编辑（谢谢！）。
