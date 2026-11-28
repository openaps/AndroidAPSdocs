# 全闭环

```{contents} In this page
:backlinks: entry
:depth: 2
```

全闭环系统（**FCL**）的主要优势在于其能够模拟人工胰腺功能，无需餐前注射大剂量胰岛素即可简化日常血糖管理。

虽然**混合闭环**（“HCL”）是基于算法的，但它仍然需要用户在餐前手动进行餐前大剂量注射。因此，闭环可能会进入临时关闭状态（临时零基础率），以防止输注过多胰岛素。

在**FCL**中，不再需要根据餐量输注大剂量：将工作交给算法！  **AAPS** can handle meals without the user giving any bolus, and without making carb inputs, in a mode called ‘un-announced meals’ **(‘UAM’)**. **UAM** 通过更积极的方式，使 **AAPS** 能够更好地容忍不正确的碳水化合物输入。

## 可以期待什么？

已有许多关于**FCL**积极效果的研究发表。如需进一步阅读，请参阅以下内容：

1) ![NationalLibraryOfMedicine](../images/Logo_of_U.S._National_Library_of_Medicine.png)![PubMed](../images/US-NLM-PubMed-Logo.png)美国国家医学图书馆，PubMed[开源自动胰岛素输送系统AndroidAPS在全闭环场景中的首次应用：Pancreas4ALL随机试点研究](https://pubmed.ncbi.nlm.nih.gov/36826996/)；

2)![NationalLibraryOfMedicine](../images/Logo_of_U.S._National_Library_of_Medicine.png)美国国家医学图书馆，临床试验 [全闭环胰岛素输送系统Pancreas4ALL（ASAP）的可行性和安全性研究](https://www.clinicaltrials.gov/study/NCT04835350?term=Feasibility%20and%20Safety%20Study%20of%20the%20Automated%20Insulin%20Delivery%20Closed%20Loop%20System%20Pancreas4ALL%20(ASAP)&rank=1)

**FCL** 的成功需要用户：

- 检查他们是否满足 **FCL** 的先决条件；
- 设置适合日常管理需求的**自动化规则**；
- 微调**AAPS**设置（特别是**自动化规则**）。


## 为什么要（或不要）从 HCL 转向 FCL：总体考虑

**FCL**并不适合所有人：

- 部分**FCL**用户可实现TIR（70-180）约90%和HbA1c低于6%，但其他用户可能希望更严格控制。特别是，如果饮食中有快速碳水化合物，要尽量减少超过 140 mg/dL 的血糖值，可能需要提前输注大剂量（提前大剂量）。
- **AAPS**调校具有挑战性。 It is not for those users who feel overwhelmed by AAPS.  您需要花费几周时间来调整和微调您的 **FCL**。投入这些时间可以产生更好的结果和 **BG** 控制。
- 进餐管理可能更轻松，但**FCL**中的运动管理仍具挑战性。多数人希望通过限制运动零食来控制体重。
- 为儿童建立 **FCL** 仍然存在困难（下文讨论）。


## Well-tuned hybrid closed loop

It is advisable to first establish a well-tuned **HCL** before considering the transition to **FCL**.  **FCL**成功需要高度个性化的设置调校，使**AAPS**能通过胰岛素输送精确模拟您成功的混合闭环模式。

**FCL**需要用户设置和调校**自动化规则**。但用户必须充分理解自身胰岛素管理需求后才能开始**FCL**。错误可能会被反向错误所掩盖，导致**FCL**系统不稳定，后期难以纠正。您应预期FCL的%TIR与当前**HCL**水平相当。

**FCL 是由用户自己（DIY）设置的一组自动化规则。用户在调校设置时，要分析自己成功的 HCL 数据和最初的 FCL 经验，以此来确定这些规则。**

## Fast insulin (Lyumjev, Fiasp)

**FCL**需要速效胰岛素。这样，在与进餐相关的**血糖**开始上升时，**FCL** 就能将**血糖**保持在范围内（按常见定义，低于 180 mg/dL（10 mmol/L））。

一项建模研究（详情参见链接 FullLoop V2/March2023；其中第 2.2 节）可以定量地表明*更快的胰岛素*

来源：

![IEEE控制系统杂志](../images/IEEE_Control_Systems_Society_Logo_RGB.jpg) ![ResearchGate](../images/researchgate-logo-white.svg)



IEEE Control Systems Magazine, ResearchGate [The Artificial Pancreas and Meal Control: An Overview of Postprandial Glucose Regulation in Type 1 Diabetes](https://www.researchgate.net/publication/322866519_The_Artificial_Pancreas_and_Meal_Control_An_Overview_of_Postprandial_Glucose_Regulation_in_Type_1_Diabetes);

- will result in significantly lower **BG** peaks than slower insulins;
- 能容忍首次餐时大剂量延迟数分钟，同时不产生不可接受的高峰值；
- 尽量减少不同碳水化合物量（餐量）对**血糖**峰值的影响。

除非用户采用非常温和至低碳水化合物饮食，否则使用Lyumjev或Fiasp以外的胰岛素，**FCL**可能难以有效。

但是，即使优化了针头长度等因素，Fiasp 或 Lyumjev 也可能导致泵经常堵塞。密切关注输注导管或 Pod 的使用时间非常重要。许多用户发现，48 小时是胰岛素有效的极限，超过之后输注导管/Pod 会出现故障。

## Prerequisites

需要有**血糖**值和稳定的蓝牙连接，才能确保 **AAPS** 以最佳方式运行，而不会损失宝贵的时间。 **FCL**需要24/7技术稳定系统：

- your **CGM’s performance**. Your CGM should not produce jumpy **BG** values that could be misinterpreted by **FCL** as a sign of a starting meal. 同样，**CGM** 校准可能会产生跳跃的结果。
- 任何 **CGM** 平滑的处理方式和位置，以及这对您的调整可能意味着什么。特别是 delta 是如何定义的，以及 AAPS 如何将其识别为开始进餐的迹象。
- Bluetooth stability for the pump and CGM;
- 避免（或至少及早识别）泵阻塞；
- 数据流和您手机上使用的应用程序以及传感器使用天数之间的差异；
- 保持所有**AAPS**组件充足电量并备有备用件；
- 始终及早更换输注导管（或 Pod），以降低堵塞的风险；

以上内容会因您的 **AAPS** 组件系统和您的生活方式而异。

## Meal-related limitations

- 对饮食中不含快速影响**血糖**成分且每日餐型变化不大的用户，设置**FCL**可能更容易。这并不一定意味着低碳水化合物。

- 高脂肪或高蛋白饮食，或慢消化/胃轻瘫，反而使**FCL**更容易实施，因为后期碳水化合物能很好覆盖大剂量胰岛素不可避免的"尾部"效应。

### 升糖指数与血糖影响

The challenge for the **UAM** mode rises with rising 'Effect on Blood Glucose' ('EBG')

- 从中/低EBG开始，调校**配置文件**设置。然后"测试"高**EBG**餐食。
- 如果摄入极高**EBG**，考虑初始大剂量<50%。

1) **无EBG**：如新鲜肉类、鱼类、鸡蛋、培根、油类、奶酪。 2) **低EBG**：如新鲜蔬菜和浆果、蘑菇、坚果、牛奶、酸奶、奶酪。 3) **中EBG**：如全麦面包/面条、土豆、野米、燕麦、干果。 4) **High EBG**: e.g. wheat breads, baguette, toast, waffles, cookies, mash potatoes, noodles, rice. 5) **极高EBG**：如糖、甜饮、果汁、玉米片、糖果、薯片、咸脆棒。

![升糖指数与血糖影响](../images/fullClosedLoop01.png)

对**FCL**最具挑战性的餐食是仅含极高和高**EBG**成分的食物（图中红色部分）：不仅**血糖**迅速飙升，且缺乏脂肪/蛋白质/纤维成分来平衡控制高血糖早期所需的胰岛素"尾部"效应。

随意摄入富含快速吸收碳水化合物的零食和甜饮会给**FCL**带来问题。


## Preparing for activity/sports

在使用泵或混合闭环进行锻炼或活动时，建议用户在锻炼前减少 **IOB**。

在**FCL**中，算法被调校为检测**UAM**并自动输送胰岛素对抗**血糖**上升。应在任何活动开始前尽早设置较高的**临时目标**和较低的**配置文件百分比**（在用餐开始时左右已生效）。

异常或不定期的运动水平会给**FCL**带来困难。锻炼需要提前计划（特别是如果您想减少运动期间低血糖时对急救碳水化合物/零食的需求）。 After an active day it is recommended that a lower  **Percentage Profile** is set for overnight after the evening meal is fully digested: set in **Automations** an elevated (>100 mg/dL) **BG**  target, with **Enable SMB with high temp target** switched off in **AAPS** **Settings**.

## 儿童面临的困难

**FCL** 可能给儿童带来额外的挑战，其中包括：

- Lyumjev or Fiasp may not be available or well tolerated.
- Hourly basal rate may be very low, providing a poor basis for big **SMBs**.
- 饮食可能富含甜食。由于儿童身体通常血容量较低，因此很容易出现非常高的 **BG** 峰值。
- 生长激素和胰岛素敏感性显著变化使**FCL**难以准确调校。


## Enabling boosted SMBs: safety

在**HCL**中实施了关于闭环自动输注的大剂量的安全限制。

**FCL**用户不再需要在餐时输注较大的大剂量。这意味着必须放宽**SMB**量限制，使闭环能输送足够大的**SMB**。

如果您使用的是 master 版本的 **AAPS**，建议在 **AAPS** 的**设置**中将 **SMB** 大小设为允许的最大值，让 **FCL** 可以给出（maxUAMSMBBasalMinutes=120，即该时段 2 小时的基础率量）。

如果基础率非常低，生成的**SMB**限制可能不足以控制餐后**血糖**上升。一种可能的解决方法是避免会引起**血糖**强烈飙升的饮食。 [Auto ISF](#Open-APS-features-auto-isf)（自动胰岛素敏感系数）算法（仅在带有工程模式的开发版构建中可用）有一个 **SMB 最大范围扩展**设置，它可以将标准的最大值（2 小时的基础率量）乘以一个 >1 的系数，并允许您提高默认 50% 的 **SMB 输注比例**。

**按照说明操作，使AAPS能够通过若干次超级微剂量（SMB）模拟您的餐前大剂量注射**。

请定期查看 **APS** 插件界面（**配置 → APS → 打开插件**），看看您的 **SMB** 是否被允许足够大，能在进餐开始前后输注闭环所需的胰岛素。

否则，您的调校努力有时会白费！


```{admonition} Boosting **ISF** can become dangerous
:class: danger

进餐开始后不久，请仔细观察和分析 **SMB** 的大小。逐步调校，每次最多调整1-2个参数。

您的**AAPS**设置必须充分适应您的各种餐食。
```

## Meal detection/your Automations for boosting

**FCL**成功的关键调校参数是**ISF**。当使用 **AAPS** Master + **自动化**时，**必须在识别到膳食时（通过葡萄糖增量）自动触发 > 100% 的配置文件更改**，并提供强化的 **ISF**。

**AAPS** Master allows up to 130% temporary **Profile** in **HCL** mode. 提升 **ISF** 分 3 个步骤完成：

- Step 1 -  review the **ISF** applicable for this meal time hour within the **Profile**, and see whether e.g. Autosens suggest a modification that takes care of the current (last few hours’) insulin sensitivity status of the body.
- 第2步 - 应用系数（1/配置文件%，在**自动化规则**中设置）增强**ISF**。
- 步骤 3 - 检查建议的 **ISF** 是否在设定的安全限制范围内。

### FCL's Automation templates

顶部的复选框。您可以选择：

- 在**自动化**列表中，您可以取消勾选（每个字段左侧的）复选框 => 这会停用该**自动化**规则。例如，您可以对所有与早餐相关的 **FCL** **自动化**执行此操作，以便在早餐时切换到 **HCL**。

- 对于每个**自动化**规则，您可以勾选“用户操作”框 => 这样当条件适用时，定义的动作不会自动执行。相反，当您的 **FCL** 会自动给出 **SMB** 时，**AAPS** 主屏幕会提醒您。然后您有机会说“是”或“否”。这在调校阶段非常有用。

This feature can be useful for certain situations like “foot to floor” syndrome where there is a sudden rise in **BG** when getting up in the morning, but the user wants to prevent a fully automatic “breakfast started” response.

下文指导如何组合**自动化规则**条件，以及如何处理**AAPS**需要增加/减少胰岛素输送的情况。由于 **ISF** 不能直接调整，因此将**配置文件百分比**提高到 100% 以上将达到我们的目的。

### 血糖上升时自动给予大的 SMB

The key to successful **FCL**: **at the beginning of BG increases from meals, very large automatic SMBs must be given by the loop as quickly as possible** “to catch up” with the required **IOB** needed (compare with your typical administered bolus for similar meal in **HCL**!)

To achieve this, data from your **HCL** should be analyzed to determine which **deltas** might not be meal-related and which might be.

- 由于您可以把**自动化**规则限定在一个预先设定的时间窗口内，您只需要分析这个时间窗口。
- 如果餐型差异大（如高碳早餐、低碳午餐），可为不同时段设置不同**规则集**。
- 如果您在夜间偶尔看到由压迫性低值（compression low）引起的跳变，请排除夜间的数据
- 通常仅使用过去5分钟的delta足够。
- 也可使用平均delta。通过比较**自动化规则**条件中的 delta，您甚至可以根据**血糖**是否加速上升，定义不同激进程度的动作。

> ( delta – short avg delta )>n 可以用作检测加速度的项，在**血糖**上升的最早迹象出现时触发第一个 **SMB**。 -                                                                             
> Caution: not possible to use with poor or highly smoothened **CGM** values!

数据不稳定的 **CGM** 会让用户处于不利地位，因为为了安全起见，您需要“保守”地定义哪个增量肯定是开始进餐的迹象。这意味着：

- **FCL** 会损失额外的时间，导致更高的 **BG** 峰值和更低的 %**TIR**；
- 无法使用更早/更小的delta触发非进餐情况下的**SMB**（本应用于模拟**FCL**中的用户大剂量）。

此外，餐后首次血糖升高通常伴随着**低 IOB**。基于此，晚餐的自动化规则（#1）可能如下：

![自动化 #1：晚上 delta 为 8 或更大且 IOB 低于 4 时，启动 130% 的配置文件，持续 12 分钟](../images/fullClosedLoop02.png)

自动化规则 #1

如果条件满足，**AAPS** 将在接下来的 12 分钟内给予 1 或 2 次 **SMB**，使用根据设定的升高**配置文件百分比**增强的 **ISF**（在示例中，insulinReq 增加 30%）。只要这些条件适用，**自动化**规则将再延长 12 分钟。低碳餐可能有更慢的**血糖**上升特征，它将受益于另一个在较低增量时启动并提供较弱胰岛素增强的自动化 (#2)。

![自动化 #2：delta 为 5 或更大且 IOB 低于 5.5 时，启动 115% 的配置文件，持续 12 分钟](../images/fullClosedLoop03.png)

一旦自动化#1中定义的急剧上升结束，同样的**自动化**可能也会在碳水化合物含量较高的膳食中启动。

您需要“分阶段”安排这两个（或许还有第三个）**自动化**，以适应您所见的膳食（种类）=> 设置适当的跳跃幅度、**iob** 标准和放大倍数将是一个需要反复调试的过程。此外，如果您在条件中包含适当的时间段，您可以轻松地为不同的每日用餐时间（早餐、午餐、晚餐）设置不同的自动化。

请注意，仍在上升阶段（！）时，就必须阻止 **iob** 的“溢出”，这样**胰岛素**的后期作用（3-5 小时后的“**尾部**”）才不会超过闭环通过零临时基础率（“拿走”基础率，以降低低血糖风险）所能提供的制动能力。

对于大餐，**有时会出现第二次升高**。此时IOB通常已下降，更积极的规则再次生效。 (Check that your iob condition in Automation #2 is not set too low for this to happen).

在最初几次 **SMB** 给予后不久，就会出现一个**平衡阶段**，此时适度的胰岛素输送应该可以覆盖额外吸收的碳水化合物。 (Except in low carb meals, where the loop might see too weak of a **BG** rise, and go into zero-temping right away already now).

**AAPS**主屏幕（**UAM**全闭环下显示cob=0）在此阶段可能提示需要更多碳水。在**UAM**模式下，这仅需简单合理性检查：这些碳水是否可能来自约1小时前进餐未吸收的部分？


### iob threshold

通常，**自动化规则** #1 和/或 #2 会使 iob 升高到一般足以应对**您的**餐食的水平。个性化调校需查看**HCL**数据中管理良好餐食（通常是您的餐时大剂量）的最大IOB值，以及超过该值后出现低血糖（或需要额外碳水）的情况。

您应该降低闭环激进程度的合理 **iob 阈值**，对于每顿饭可能不尽相同。但尤其是在用餐开始后的第一个小时，这在 **UAM** 模式下至关重要。 It will differ for each user. 对于某些用户来说，每小时仅吸收约 30 克，并且可以定义一个与确切膳食无关的有意义的 **iob**。

对于特殊膳食，或者如果随后进行运动则降低该值，可以在您的**自动化**中快速设置不同的 **iob** 阈值。

Automation (#3), "iobTH reached => **SMBs** off”, is defined to end (or pause, until another wave of carb-related rise hits) the aggressive **SMB** boosting.

![自动化 #3：IOB 为 5.5 或更大且没有正在运行的临时目标时，启动 111 mg/dL 的临时目标](../images/fullClosedLoop04.png)

自动化 #3

它告诉闭环：当高于您设定的 **iob 阈值**时，最好不要再使用任何 **SMB**。

- 示例中的做法是设置 TT=111（这个数字比较随意；请选择一个 >100、您容易认出是自动关闭 **SMB** 的数字）
- 在 **AAPS** 的[设置 → OpenAPS SMB](#Preferences-openaps-smb-settings) 中，一般不要允许在升高的目标下使用 **SMB**。                                                                                                                   
  这样所需的胰岛素就必须更加谨慎地通过**临时基础率**这个“瓶颈”来输注

**注意：规则#3仅在无活动TT时有效**。 例如，如果您使用EatingSoonTT，必须在该时间结束（通常餐后30-40分钟）。

一种做法是设置一个**自动化**条件，在条件 **iob**>65% * iobTH 满足时，结束可能正在运行的 EatingSoonTT。
> 使用 EatingSoonTT 的方法 一些闭环使用者会在用餐开始前大约一小时或更长时间设置 EatingSoonTT（通过按下 TT 按钮，或者如果用餐时间段相当固定，则通过降低的**配置文件****BG** 目标自动设置），只是为了保证较低的起始 **BG** 和略微增加的 **iob**。 But, assuming the **FCL** is always en route towards target, this might not yield much and you may prefer to define an **Automation** that sets an EatingSoonTT at recognition of meal start (glucose delta, or acceleration = delta > avg delta). 在此阶段，较低的**临时目标（TT）**至关重要，因为闭环系统会通过（预测血糖值减去TT）/胰岛素敏感系数来计算每个**超级微剂量（SMB）**，因此较小的TT值会使最终所需的胰岛素剂量（insulinReq）增大。

在给予了最初的增强 **SMB** 之后，您设定的 iobTH 和**自动化** #3 应该取得良好的平衡：既限制血糖峰值，又不会在餐后导致低血糖。

如果您的早餐碳水化合物含量与您的平均晚餐有很大差异，您可能会受益于定义适用于一天中相应时间的**自动化**，并具有不同的 **iobTH**（可能还有不同的增量和不同的**百分比配置文件**设置）。您（通过定义自己的餐食范围和设置，特别是 **iobTH**）和闭环（管理不断变化的**血糖**曲线）都必须接受一定的峰值高度，以降低在 **SMB** 的**DIA** 末期发生低血糖的风险。

### Stagnation at high bg values

如果在一顿“丰盛”的餐后，看到长时间停滞在**高血糖**值，下面的**自动化** #4“餐后高血糖”可以帮助应对脂肪酸引起的抵抗：在多道菜的大餐、大块油腻的披萨、吃瑞士烤芝士（raclette）的晚上之后，血糖曲线可能会形成两个峰，或者很常见的是一个拉长的高平台。

![自动化 #4：血糖高于 160 mg/dL 且 Autosens 低于 120% 时，启动 120% 的配置文件，持续 15 分钟](../images/fullClosedLoop05.png)

自动化 #4

![自动化 #5：配置文件为 120% 且血糖低于 150 mg/dL 时，切换回正常的配置文件](../images/fullClosedLoop06.png)

自动化 #5

自动化#4“餐后高血糖”也适用于混合闭环。

此外，还需要一个终止自动化 #5，“停止 pmH”，以便在血糖值下降时降低胰岛素给药的激进程度。（但闭环通常因预测血糖走低而限制更多胰岛素）。

## Hypo prevention

核心问题是：**UAM** **FCL**（不输入碳水化合物）**无法知道还有多少克碳水化合物**可供吸收；这些碳水化合物可能会用掉那部分“尾部”胰岛素，使您不会因此发生低血糖。

**FCL**通过使用增强**SMB**"追赶"餐时大剂量。但是，**在胰岛素作用的“尾效”阶段，低血糖预防可能成为一个严重的问题**。

为 **FCL** 做准备时，用户必须仔细查看典型餐食的 **iob 随时间的变化**，并判断**什么时候 iob 过多，以及如何通过调校自动化规则来应对**。这是可能的，因为我们有好几个可调节项。要正确设置可能是一个挑战。

一般来说，只针对一种餐食不断优化设置是没有意义的。当获得对某常见午餐的良好设置后，需测试其对其他餐型的适用性，进行"折衷"。

为了防止餐后 3-5 小时发生低血糖，在 iob 聚集过多之前降低激进程度。具体方法：

- 在血糖升高期间即开始逐渐减缓**ISF**，如提供的自动化示例#1和#2所示。
- 定义使**AAPS**明显更谨慎的IOB阈值（规则#3）。 Note this **iob** can be exceeded, by the last **SMB** before it went into effect; and then further by TBRs if the loop sees insulinReq. Carbs getting absorbed will provide a counter-movement towards lower iob.
- IOB阈值可根据餐次进行差异化设置：通过克隆自动化规则，可轻松为早餐、午餐和晚餐时段分别设定不同阈值（甚至可根据地理位置差异，如公司食堂或岳母家等场景进行个性化配置）。
> 可在此时段内进一步细分：通过为低碳水化合物与快速碳水化合物等不同类型餐食设定不同临时目标（TTs），从而预置该时段可能出现的不同餐类配置，并通过专门调校的**自动化规则**进行调用。除非饮食习惯差异大，否则可能无需此操作。

在特殊的进餐之前，您可以在 AAPS 手机上（**管理 → 自动化**）用不到 5 秒的时间提高 **iob** 阈值，或对任何自动化规则做其他更改。

餐后几小时的低血糖风险，本质上取决于您的餐食成分：用来对抗大部分碳水化合物的**胰岛素“尾部”**是否会**被“扩展碳水”消耗掉**（过量/延迟吸收的碳水化合物、蛋白质、脂肪、纤维）。

随着时间推移，您会了解其中的规律，调校您的自动化规则，甚至可能稍微调整饮食习惯，例如偶尔在后面吃一点点（！）零食，这可能有助于在**整个**进餐（消化、吸收）期间保持良好的**胰岛素活性与碳水吸收的平衡**，从而让闭环（和您自己）更轻松。

### Order of programmed Automations

当**自动化规则**中存在定义重叠时，可能引发系统逻辑冲突。示例：问题在于 delta >8 同时也是 delta >5，即可能有两个相互竞争的**自动化规则**。这时闭环会怎么做？它总是按照您的**自动化规则**在**管理 → 自动化**中出现的顺序来决定。示例：必须将 delta > +8 的规则放在最前面（当所有条件都满足时，它启动最强的增强）；然后才检查 delta >5（并给出较温和的响应）。如果顺序颠倒，delta>8 的规则将永远不会生效，因为 delta>5 的规则已经适用，判断就此结束。
> 自动化提示：顺序更改非常容易。在**管理 → 自动化**中，按住规则右侧的 **=** 手柄，并将其拖到另一个位置。

在AAPS智能手机上，您还能随时快速调整任何条件或操作，只需数秒即可完成——比如当您要参加特殊饮食活动时。但需记得次日恢复设置。

(full-closed-loop-troubleshooting)=

## 故障排除

### How to get back into Hybrid Closed Loop

您可以取消勾选与 **FCL** 相关的**自动化规则**的复选框，重新为进餐输注大剂量并输入碳水化合物。如果您曾经从主界面上删除了**胰岛素**或**计算器**按钮，请在[快速启动器工具栏](#quicklaunch)的配置中把它们加回来（它们始终可以在底部导航栏的**治疗**下找到）。请注意：现在又需要您自己为进餐输注大剂量了。

建议仅在已完整定义并启用**自动化规则**的餐次（时段）采用**全闭环模式（FCL）**，而其他需要**混合闭环模式（HCL）**的餐次（或过渡期尚未定义规则的时段），则取消勾选相应配置。

例如：当晚餐时段的**自动化规则**配置完成后，您完全可以仅对晚餐启用**全闭环模式(FCL)**，而早餐和午餐仍保持您惯用的**混合闭环模式(HCL)**，无需任何额外操作步骤。



### Are the pre-conditions for FCL still given?

- 基本**配置文件**是否仍然正确？
- **CGM**质量是否下降
- 参考先决条件（上文）

### Glucose goes too high

- 餐食未被及时识别
    - 检查蓝牙稳定性
    - 检查您是否可以设置更小的增量来触发第一个 **SMB**
    - Experiment with an aperitif, soup a couple of minutes before meal start
- SMB强度不足
    - 检查**自动化规则**的顺序（例如：大 delta 在小 delta 之前）
    - 在 **APS** 插件界面中（实时）检查：每小时的配置文件基础率和设定的分钟数（最多 120）是否限制了允许的 SMB 大小
    - 在 **APS** 插件界面中（实时）检查：配置文件百分比是否必须设得更大
- 若所有参数设置已达上限，您可能需要暂时接受血糖偏高的情况，或相应调整饮食方案。
> 如果您愿意测试开发版构建，[Auto ISF](#Open-APS-features-auto-isf) 还允许进一步扩大 SMB 的大小。部分用户还会在其"FCL"中使用少量预注射剂量。然而，这种做法会影响血糖曲线的形态，进而干扰对血糖上升的检测以及触发的**SMB**效果，因此难以实施且难以带来显著的整体效益。
- 试点用户的一个重要观察是：血糖曲线与活性胰岛素(iob)曲线在进食初期的走向，对碳水摄入后的峰值高度影响极大： 若呈下降趋势（例如接近预设的"即将进食临时目标"EatingSoonTT），同时积累适量活性胰岛素，且曲线已呈现强劲的正向加速态势，将显著有助于压低血糖峰值。

### Glucose goes too low

- 误识别餐食
    - 检查您是否可以设置更大的增量来触发第一个 **SMB**
    - Click “User action” in the related Automation, so in the future you can ad hoc decide to block execution of the Automation if not meal-related
    - 为避免零食像正餐一样触发 **SMB**，吃零食时请设置 TT>100（就像您在运动时和吃预防低血糖的零食时本来就会做的那样）
- SMB总体过量
    - 在 **APS** 插件界面中（实时）检查：**SMB 最大范围扩展**是否必须设得更小
    - 在 **APS** 插件界面中（实时）检查：**配置文件百分比**是否必须设得更小
    - SMB 输送率可能可以设置得更小。请注意：在此情况下，该设置将全局生效，适用于所有时间段的**超级微剂量(SMB)**。
- 餐后胰岛素“拖尾”问题
    - 您可能需要吃点零食（看到低血糖预测）或葡萄糖片（如果已经处于低血糖区）。但需注意：闭环系统在某个时间点提示您所需的碳水化合物量很可能被高估，因为系统完全无法获取您的实际碳水摄入数据（尽管您可能自行估算包括脂肪和蛋白质在内的待吸收营养总量）。
    - 关键信息在于：问题是否主要源于血糖上升阶段初期。那么，将胰岛素活性阈值（iobTH）设低可能是个简单的解决方案。
    - 若频繁需要额外补充碳水化合物，请记录所需克数（不包括因过量摄入而需再次追加胰岛素的部分）。然后用您配置文件中的碳水系数（IC）估算 **SMB** 本应少输注多少胰岛素，并将这些信息用于调校（涉及**自动化**中的**配置文件百分比**，或者您设定的 iobTH）。 This may relate to the **SMBs** given when glucose was high, or also to the **SMBs** during the **BG** rise.
    - 这可能意味着您需要接受更高的**血糖**峰值以避免低血糖。 Or change diet to something with lower amounts of carbs, and higher amount of protein and fats.


### More info

建议保持与其他**FCL**用户交流。

关于使用自动化实现全闭环的讨论：

- 英语：[Discord 频道](https://discord.gg/ChXj8BaKwA)

- 德语：[德国 Looper 社区](https://de.loopercommunity.org/t/ueber-die-kategorie-full-loop/10107)
