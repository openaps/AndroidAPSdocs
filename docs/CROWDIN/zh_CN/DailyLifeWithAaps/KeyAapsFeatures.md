# AAPS核心功能

## Loop mode

闭环状态会在主界面上以下列图标之一显示。

**AAPS** 提供多种闭环模式，例如闭环（1）、低血糖暂停（LGS - 2）和开环（3）。

有关如何选择闭环模式以及图中其他图标（4 至 6）的信息，请参阅[AAPS 界面 > 主界面 > 闭环状态](#AapsScreens-loop-status)。

![闭环状态](../images/main/main_loop_status.png)

(KeyAapsFeatures-OpenLoop)=

### Open Loop

**AAPS** continuously evaluates all available data (IOB, COB, BG...) and makes treatment suggestions (temporary basal rates) on how to adjust your therapy if necessary.

建议不会像闭环模式中那样自动执行。如果使用虚拟泵，用户必须手动在泵上执行这些建议；如果 **AAPS** 连接到真实的泵，则可以通过按钮执行。

When **AAPS** has a suggestion, a **Loop** entry with a green dot appears in the bottom navigation of the main screen. 点击它可以查看建议（“接受新的临时基础率”）及其速率、持续时间和原因，然后点击**执行**来执行它：

![带有“执行”按钮的开环建议](../images/screens/loop_tab.png)

建议只在几分钟内有效。如果建议已超过约 9 分钟，或者在此期间闭环已被暂停或泵已断开连接，**AAPS** 会拒绝它，不会向泵发送任何指令（*“此建议已过时。未向泵发送任何指令。请等待下一条建议。”*）。请等待下一条建议。

This option is for getting to know how **AAPS** works or if you are using an unsupported pump. 在完成**[目标 5](#objectives-objective5)**之前，无论您在这里如何选择，您都将处于开环模式。

(KeyAapsFeatures-LGS)=

### Low Glucose Suspend (LGS)

在此模式下，[maxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over)设置为零。

This means that if blood glucose is dropping, **AAPS** can reduce the basal for you. 但如果血糖正在上升，则不会自动进行校正。 Your basal rates will remain the same as defined in your current **Profile**. Only if IOB is negative (from a previous Low Glucose Suspend) additional insulin will be given to lower **BG**.

此模式从**[目标 6](#objectives-objective6)**开始可用。

除了您自己选择之外，**AAPS** 也会在以下情况下自动切换到此模式：在您进行**[目标 6](#objectives-objective6)**期间，以及每当它检测到重复的血糖读数时（请参阅[血糖警告标志](#aaps-screens-bg-warning-sign)）。

(KeyAapsFeatures-ClosedLoop)=

### Closed Loop

**AAPS** 会持续评估所有可用数据（IOB、COB、BG 等），并在必要时自动调整治疗（*即*无需您进一步干预），以达到设定的[目标范围或目标值](#profile-glucose-targets)（输注大剂量、临时基础率、为避免低血糖而停止输注胰岛素等）。

闭环在多个安全限制内工作，这些限制可以单独设置。

Closed Loop is only possible if you are in **[Objective 7](#objectives-objective7)** or higher and use a supported pump.

(autosens)= (Open-APS-features-autosens)=

## Autosens

- Autosens是一种算法，它观察血糖偏差（正/负/中性）。
- 它将尝试根据这些偏差来确定你对胰岛素的敏感或抵抗程度。
- **OpenAPS**中的oref实现基于24小时和8小时的数据组合。它使用其中更敏感的一个。
- 如果用户来自oref1，他们可能会注意到系统可能对变化不太敏感，因为敏感性可能在24小时或8小时之间变化。
- 更换管路或更改配置文件会将Autosens比率重置为100%（具有持续时间的百分比配置文件切换不会重置autosens）。
- Autosens会调整你的基础率和ISF（即：模拟配置文件切换的作用）。
- 如果在较长时间内持续摄入碳水化合物，Autosens 在这段时间内的效果会较差，因为碳水化合物会被排除在 **BG** 增量计算之外。
- The deviations are converted into a **sensitivity ratio** (a percentage): a ratio below 100% means AAPS thinks you're more sensitive to insulin than your **Profile** assumes (so it lowers effective basal and raises the ISF value), while a ratio above 100% means you're more resistant (so it raises basal and lowers the ISF value).
- 默认情况下，此比率保持在 0.7（70%，更敏感）和 1.2（120%，更抵抗）之间，因此一段不寻常的数据不会让您的剂量偏离**配置文件**太远。这些界限可以在灵敏度检测的高级设置中调整。
- Autosens 和 [Autotune](../AdvancedOptions/Autotune.md) 在不同的时间尺度上解决同一个基本问题：Autosens 根据过去 8-24 小时的数据，每分钟微调您*当前*的剂量；而 Autotune 根据数周的历史数据，慢慢地改写您的*配置文件*本身。同时运行两者是正常的，也是预期的：它们相互补充，而不是重复。

*关于 autosens 算法的完整技术说明，请参阅[OpenAPS 的 Autosens 文档](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/autosens.html)。*

(Open-APS-features-super-micro-bolus-smb)=

## Super Micro Bolus (SMB)

**SMB**是**Super Micro Bolus（超级微型大剂量）**的简称，是自2018年起在Oref1算法中引入的OpenAPS功能。与**AMA**相比，**SMB**不使用临时基础率来控制血糖水平，而主要使用**微小剂量输注**。在**AMA**会使用临时基础率增加1.0 IU胰岛素的情况下，**SMB**则以小步骤在**5分钟间隔**内分几次进行超微量输注，例如0.4 IU、0.3 IU、0.2 IU和0.1 IU。同时（出于安全原因），实际基础率会在一定时间内被设置为0 IU/h，以防止过量注射（**“零临时基础率”**）。 This allows the system to adjust the blood glucose faster than with the temporary basal rate increase in **AMA**.

得益于SMB，对于仅含有“慢速”碳水化合物的餐食，可能只需告知系统计划摄入的碳水化合物量，其余部分交给**AAPS**处理即可。然而，这可能会导致餐后（用餐后）血糖峰值更高，因为无法进行餐前输注。或者，如果必要的话，你可以进行餐前输注，给予一个**起始输注量**，这个输注量**仅部分**覆盖碳水化合物（例如，估计量的2/3），并让**SMB**输注剩余的胰岛素。

![SMBs on the IOB graph](../images/SMBs.png)

SMB 在[IOB 图](#aaps-screens-iob)上以蓝色三角形显示。在三角形处[长按](#aaps-screens-graph-press-and-hold)图表可以查看输注了多少胰岛素，也可以使用[治疗历史](#aaps-screens-treatments)。

**SMB**的功能包含一些安全机制：

1. **最大单次SMB剂量**  
  最大的单次SMB剂量只能是以下值中的最小值：
  
        * 相当于当前基础率（经 autosens 调整后）在“SMB 最长基础时长限制”所设时长内的量，例如未来 30 分钟的基础量，或
        * 当前所需胰岛素量的一半，或
        * 设置中您的 maxIOB 值的剩余部分。
      

2. **低临时基础率**  
  在**SMB**中，低临时基础率（称为“低临时”）或0 U/h的临时基础率（称为“零临时”）被更频繁地激活。这是出于安全考虑的设计，如果**配置文件**设置正确，则不会产生负面影响。在主图表上，IOB曲线（黄色细线）比临时基础率的变化更有意义。

3. **未宣布的餐食**  
  通过额外的计算来预测血糖的变化趋势，例如使用**UAM**（未宣布的餐食）功能。即使用户没有手动输入碳水化合物量，**UAM**也能自动检测到由于进餐、肾上腺素或其他因素导致的血糖显著升高，并尝试通过**SMB**进行调整。为了安全起见，这也同样适用，如果血糖出现意外快速下降，它可以更早地停止SMB。因此，在使用SMB时，UAM应该始终保持激活状态。

SMB 不会自己决定是否需要胰岛素：它使用的是[AAPS 如何把预测变成剂量决定](#aaps-screens-how-predictions-become-a-dosing-decision)中所述的同一组综合血糖预测（最终血糖、零临时基础率、COB、UAM）。 SMB 和零临时基础率只是 AAPS 用来执行这个决定的两个工具。

**您必须已经启动了[目标9](#objectives-objective9)才能使用SMB。**

另请参阅[OpenAPS 的 oref1/SMB 文档](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/oref1.html#understanding-super-micro-bolus-smb)了解完整的技术说明，或参阅[Tim 关于 SMB 的介绍](https://www.diabettech.com/artificial-pancreas/understanding-smb-and-oref1/)（社区文章）。

OpenAPS SMB的设置如下所述。

(Open-APS-features-max-u-h-a-temp-basal-can-be-set-to)=

### Maximum basal rate

此安全设置确定胰岛素泵可以提供的最大临时基础率。它也被称为**max-basal**。

该值以单位/小时（U/h）为单位。建议将其设置为合理的值。设置此参数的一个好建议是：

**MAX-BASAL = 最高基础率 x 4**

For example, if the highest basal rate in your profile was 0.5 U/h you could multiply that by 4 to get a value of 2 U/h.

**AAPS** 会根据[设置 > 安全性 > 病人年龄](#preferences-patient-type)将此值限制在一个“硬限制”内。 The hard limits are as follows:

- 儿童：2
- 青少年：5
- 成人：10
- 胰岛素抵抗成人：12
- 孕妇：25

*See also [overview of hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits).*

(Open-APS-features-maximum-total-iob-openaps-cant-go-over)=

### Max IOB for SMB

此值决定 **AAPS** 在闭环模式下运行时不会超过的最大**活性胰岛素**（基础 IOB 和大剂量 IOB）。它也称为 **maxIOB**。

如果当前 IOB（例如在餐时大剂量之后）高于设定值，闭环会停止输注胰岛素，直到 IOB 低于该值。

A good start for setting this parameter is:

      maxIOB = average mealbolus + 3x max daily basal
    

Be careful and patient when adjusting your **max-IOB**. It is different for everyone and can also depend on the average total daily dose (TDD).

**AAPS** 会根据[设置 > 安全性 > 病人年龄](#preferences-patient-type)将此值限制在一个“硬限制”内。 The hard limits are as follows:

- 儿童：7
- 青少年：13
- 成人：22
- 胰岛素抵抗成人：30
- 孕妇：70

*See also [overview of hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits).*

Note : When using **SMB**, the **max-IOB** is calculated differently than in AMA. In **AMA**, maxIOB is a safety-parameter for basal **IOB**, while in SMB-mode, it also includes bolus IOB.

### 启用动态灵敏度

This is the [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) feature. 启用后会出现新的设置。相关设置请参阅 [DynamicISF](#dyn-isf-preferences) 页面中的说明。

### 启用 Autosens

This is the [Autosens](#Open-APS-features-autosens) feature. 使用 DynamicISF 时不能使用 Autosens，因为它们是两种不同的算法，会修改同一个变量（灵敏度）。

Autosens looks at blood glucose deviations (positive/negative/neutral). It will try and figure out how sensitive/resistant you are based on these deviations and adjust basal rate and ISF based on these deviations.

启用后会出现新的设置。

#### Sensitivity raises target

If this option is enabled, the sensitivity detection (autosens) can raise the target when sensitivity is detected (below 100%). In this case your target will be raised by the percentage of the detected sensitivity.

如果目标因灵敏度检测而被修改，它会在主界面上以绿色背景显示。

![Target modified by autosens](../images/main/main_target_modified_by_autosens.png)

当“启用动态灵敏度”或“启用 Autosens”之一开启时，此设置可用。

#### Resistance lowers target

如果启用此选项，当检测到胰岛素抵抗（高于 100%）时，灵敏度检测（autosens）可以降低目标。在这种情况下，您的目标将按检测到的抵抗百分比降低。

当“启用动态灵敏度”或“启用 Autosens”之一开启时，此设置可用。

### 启用 SMB

Enable this to use SMB functionality. If disabled, no **SMBs** will be given.

启用后会出现新的设置。

(Open-APS-features-enable-smb-with-high-temp-targets)=

#### 启用具有高临时目标的 SMB

如果启用此设置，即使用户选择了高**临时目标**（定义为 100 mg/dL 或 5.6 mmol/L 及以上，与**配置文件**目标无关），仍会输注 **SMB**。启用时请小心：如果您的设置没有调好，或者您的**配置文件**经常变化（例如儿童），**SMB** 可能会变得过于激进。

When this setting is disabled, a high **Temp Target** turns **SMBs** off. 例如，如果禁用此选项，可以通过设置 100 mg/dL 或 5.6 mmol/L 及以上的**临时目标**来禁用 **SMB**。无论其他条件如何尝试启用 SMB，此选项都会禁用 **SMB**；但低**临时目标**除外，例如**马上吃饭**（或任何 98 mg/dL 或 5.4 mmol/L 及以下的**临时目标**），这时仍可能输注 **SMB**，使**血糖**趋向目标。

This setting does not turn **SMB** on by itself. With a high temp target, **SMB** is only given if one of the other settings below (for example **Enable SMB always** or **Enable SMB with COB**) also allows it.

(Open-APS-features-enable-smb-always)=

#### Enable SMB always

如果启用此设置，SMB 将始终启用（与 COB、临时目标或大剂量无关）。 If this setting is enabled, the rest of the enable settings below will have no effect. 然而，如果禁用了**启用具有高临时目标的 SMB**，并且设置了高临时目标，SMB 将被禁用。

This setting is only available if **AAPS** detects that you are using a [reliable BG source](#GettingStarted-TrustedBGSource), with advanced filtering. FreeStyle Libre 1 is not considered a reliable source due to the risk of infinitely repeating old BG data in case of sensor failure.

噪声数据可能导致 **AAPS** 误以为血糖上升得非常快，从而输注不必要的 SMB。 For more information about noise and data smoothing, see [here](../CompatibleCgms/SmoothingBloodGlucoseData.md).

#### 启用带活性碳水化合物(COB)的SMB

If this setting is enabled, SMB is enabled when the COB is greater than 0.

当“始终启用 SMB”开启时，此设置不可见。

#### 启用具有低临时目标的 SMB

如果启用此设置，当设置了临时目标（马上吃饭、活动、低血糖、自定义）时，SMB 会启用。如果启用此设置，但禁用了**启用具有高临时目标的 SMB**，那么设置低临时目标（98 mg/dL 或 5.4 mmol/L 及以下）时 SMB 会启用，设置高临时目标时 SMB 会禁用。

当“始终启用 SMB”开启时，此设置不可见。

#### Enable SMB after carbs

如果启用此设置，在输入碳水化合物后的 6 小时内都会启用 SMB，即使 COB 已降到 0。

For safety reasons, this setting is only available if **AAPS** detects that you are using a reliable BG source. 当“始终启用 SMB”开启时，此设置不可见。

This setting is only available if **AAPS** detects that you are using a [reliable BG source,](#GettingStarted-TrustedBGSource) with advanced filtering. FreeStyle Libre 1 is not considered a reliable source due to the risk of infinitely repeating old BG data in case of sensor failure.

噪声数据可能导致 **AAPS** 误以为血糖上升得非常快，从而输注不必要的 SMB。有关噪声和数据平滑的更多信息，请参阅[这里](../CompatibleCgms/SmoothingBloodGlucoseData.md)。  
当“始终启用 SMB”开启时，此设置不可见。

#### SMB 间隔

This feature limits the frequency of SMBs. This value determines the minimum time between SMBs. Note that the loop runs every time a glucose value comes in (generally 5 minutes). Subtract 2 minutes to give loop additional time to complete. 例如，如果您希望每次闭环运行时都输注 SMB，请将其设置为 3 分钟。

Default value: 3 min.

(Open-APS-features-max-minutes-of-basal-to-limit-smb-to)=

#### SMB 最长基础时长限制

This is an important safety setting. 此值决定在有 COB 时，按一定时间内的基础胰岛素量计算，最多可以输注多少 SMB。

Making this value larger allows the SMB to be more aggressive. You should start with the default value of 30 minutes. After some experience, increase the value in 15 minutes increments and observe the effects over multiple meals.

建议不要将此值设置为高于 90 分钟，否则算法可能无法通过 0 U/h 的基础率（“零临时基础率”）来应对正在下降的血糖。 You should also set alarms, especially if you are still testing new settings, which will warn you well before a hypo.

Default value: 30 min.

#### UAM 模式下限制 SMB 的最长基础率时长（分钟）

此设置允许您在 UAM 期间（已经没有碳水化合物时）调整 SMB 的强度。

默认值：与**SMB 最长基础时长限制**相同。

This setting is only visible if "Enable SMB" and "Enable UAM" are switched on.

(enable-uam)=

### Enable UAM

With this option enabled, the SMB algorithm can recognize unannounced meals. This is helpful if you forget to tell **AAPS** about your carbs or estimate your carbs wrong and the amount of entered carbs is wrong or if a meal with lots of fat and protein has a longer duration than expected. 在没有任何碳水化合物输入的情况下，UAM 可以识别由碳水化合物、肾上腺素等引起的血糖快速升高，并尝试通过 SMB 进行调整。这同样适用于相反的情况：如果血糖快速下降，它可以更早地停止 SMB。

**Therefore, UAM should always be activated when using SMB.**

(key-aaps-features-minimal-carbs-required-for-suggestion)=

### 所需碳水阈值

Minimum grams of carbs to display a carbs suggestion alert. 当参考设计检测到需要碳水化合物时，会建议您额外进食碳水化合物。 In this case you will receive a notification which can be snoozed for 5, 15 or 30 minutes.

如果需要，可以将碳水通知推送到Nightscout，在这种情况下，将显示并广播公告。

无论如何，所需的碳水化合物都会显示在主界面的 COB 部分。

![在主界面上显示所需碳水化合物](../images/main/main_screen_carbs_required.png)

### Advanced Settings

关于完整的参数说明（包括此处未涉及的设置），请参阅[OpenAPS 的首选项和安全设置文档](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html)。

**Always use short average delta instead of simple delta** If you enable this feature, **AAPS** uses the short average delta/blood glucose from the last 15 minutes, which is usually the average of the last three values. 这有助于 **AAPS** 在使用 xDrip 和 Libre 等噪声较大的数据源时更稳定。

**最大日基础率安全倍数**：这是一个重要的安全限制。 The default setting (which is unlikely to need adjusting) is 3. This means that **AAPS** will never be allowed to set a temporary basal rate that is more than 3x the highest hourly basal rate programmed in a user’s pump and/or profile. 例如：如果您的最高基础率是 1.0 U/h，且最大日基础率安全倍数是 3，那么 **AAPS** 最多可以设置 3.0 U/h（= 3 x 1.0 U/h）的临时基础率。

Default value: 3 (shouldn’t be changed unless you really need to and know what you are doing)

**当前基础率安全倍数**：这是另一个重要的安全限制。 The default setting (which is also unlikely to need adjusting) is 4. This means that **AAPS** will never be allowed to set a temporary basal rate that is more than 4x the current hourly basal rate programmed in a user’s pump and/or profile.

Default value: 4 (shouldn’t be changed unless you really need to and know what you are doing)

* * *

(Open-APS-features-auto-isf)=

## 自动胰岛素敏感系数

**Auto ISF** 是一种面向高级用户的**实验性**算法。它基于 OpenAPS SMB，并增加了一些规则，根据您的血糖变化使胰岛素敏感系数（ISF）变强或变弱。

它是一项开发功能：只能在启用了**工程模式**的[开发版本](../AdvancedOptions/DevBranch.md)中打开。在常规发布版本中，它始终被强制关闭，因此不会显示在**配置 → APS** 中。完成[目标](../SettingUpAaps/CompletingTheObjectives.md)也不会解锁它。

选择它之后，它的**设置**包含 OpenAPS SMB 的设置以及一个**自动 ISF（胰岛素敏感系数）设置**组：

- **启用 AutoISF**：开启 ISF 调整。不启用时，该算法的行为与 OpenAPS SMB 相同。
- **自动胰岛素敏感系数(AutoISF)最小值**和**自动胰岛素敏感系数(AutoISF)最大值**：ISF 最多可以变弱和变强多少，方式与 Autosens 的限制相同。使用默认值 1.0 时，此效果关闭。
- **权重**: 每个权重控制一条规则，默认值 0.0 会关闭该规则。 
  - 当血糖**加速**时，ISF 被增强（更多胰岛素）；
  - 当血糖**减速**时，ISF 被减弱（更少胰岛素）；
  - 当血糖**低于目标**时，ISF 被减弱；
  - 当血糖**高于目标**时，ISF 被增强；
  - **餐后**权重和**持续时间**权重在餐后以及血糖长时间偏高时起作用。
- **SMB 输注比例**（包含最小值、最大值和血糖区间）：所需胰岛素中可以作为 SMB 输注的比例。
- **SMB max range extension**: by what factor the usual SMB size limit ([max minutes of basal](#Open-APS-features-max-minutes-of-basal-to-limit-smb-to), 30 minutes by default) may be exceeded. 默认值 1 不会改变任何东西；最高可设为 5。请缓慢、谨慎地增加这个实验性数值。
- **IOB 阈值百分比**：当 IOB 超过最大 IOB 的这个百分比时，SMB 会被禁用。

    {admonition} 仅适用于有经验的用户
    :class: danger
    使用默认值时，Auto ISF 不会改变任何东西。您每提高一个数值，都会让 **AAPS** 更加激进。一次只更改一个数值，每次小幅调整，并观察几天的结果。当**自动胰岛素敏感系数(AutoISF)最大值**高于 2.5 时，请格外小心。

(Open-APS-features-advanced-meal-assist-ama)=

## Advanced Meal Assist (AMA)

AMA, the short form of "advanced meal assist" is an OpenAPS feature from 2017 (oref0). 如果您可靠地输入碳水化合物，OpenAPS 高级进餐助手（AMA）可以让系统在餐时大剂量之后更快地设置高临时基础率。

You can find more information in the [OpenAPS documentation](https://newer-docs.readthedocs.io/en/latest/docs/walkthrough/phase-4/advanced-features.html#advanced-meal-assist-or-ama).

### Maximum basal rate (OpenAPS "max-basal")

This safety setting helps **AAPS** from ever being capable of giving a dangerously high basal rate and limits the temp basal rate to x U/h. 建议将其设置为合理的值。一个好的建议是：取您配置文件中的最高基础率，乘以 4，至少乘以 3。例如，如果您配置文件中的最高基础率是 1.0 U/h，您可以将其乘以 4 得到 4 U/h，并将 4 设置为您的安全参数。

You cannot choose any value: For safety reason, there is a 'hard limit', which depends on the patient age. The 'hard limit' for maxIOB is lower in AMA than in SMB. For children, the value is the lowest while for insulin resistant adults, it is the biggest.

**AAPS** 中的硬编码参数如下：

- 儿童：2
- 青少年：5
- 成人：10
- 胰岛素抵抗成人：12
- 孕妇：25

*See also [overview of hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits).*

### Max IOB for AMA

This parameter limits the maximum of basal IOB where **AAPS** still works. If the IOB is higher, it stops giving additional basal insulin until the basal IOB is under the limit.

The default value is 2, but you should raise this parameter slowly to see how much it affects you and which value fits best. It is different for everyone and also depends on the average total daily dose (TDD). For safety reason, there is a limit, which depends on the patient age. The 'hard limit' for maxIOB is lower in AMA than in SMB.

- 儿童：3
- 青少年：5
- 成人：7
- 胰岛素抵抗成人：12
- 孕妇：25

*See also [overview of hard-coded limits](#Open-APS-features-overview-of-hard-coded-limits).*

### 启用 Autosens（AMA）

在这里，您可以选择是否使用[灵敏度检测](../DailyLifeWithAaps/SensitivityDetectionAndCob.md)（autosens）。

### Autosens 调整目标

If you have this option enabled, autosens can adjust targets (next to basal and ISF), too. This lets **AAPS** work more 'aggressive' or not. The actual target might be reached faster with this.

### Advanced Settings

- 通常您不需要更改此对话框中的设置！
- 如果您仍然想更改它们，请确保您清楚自己在做什么，完整的参数说明请参阅[OpenAPS 的首选项和安全设置文档](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/preferences-and-safety-settings.html)。

**Always use short average delta instead of simple delta** If you enable this feature, **AAPS** uses the short average delta/blood glucose from the last 15 minutes, which is usually the average of the last three values. 这有助于 **AAPS** 在使用 xDrip 和 Libre 等噪声较大的数据源时工作得更稳定。

**最大日基础率安全倍数**：这是一个重要的安全限制。 The default setting (which is unlikely to need adjusting) is 3. This means that **AAPS** will never be allowed to set a temporary basal rate that is more than 3x the highest hourly basal rate programmed in a user’s pump. 例如：如果您的最高基础率是 1.0 U/h，且最大日基础率安全倍数是 3，那么 **AAPS** 最多可以设置 3.0 U/h（= 3 x 1.0 U/h）的临时基础率。

Default value: 3 (shouldn’t be changed unless you really need to and know what you are doing)

**当前基础率安全倍数**：这是另一个重要的安全限制。 The default setting (which is also unlikely to need adjusting) is 4. This means that **AAPS** will never be allowed to set a temporary basal rate that is more than 4x the current hourly basal rate programmed in a user’s pump.

Default value: 4 (shouldn’t be changed unless you really need to and know what you are doing)

**大剂量延迟胰岛素作用时长除数** “大剂量延迟”（bolus snooze）功能在餐时大剂量之后起作用。 **AAPS** 在餐后一段时间内不会设置低临时基础率，这段时间等于 DIA 除以“大剂量延迟”参数。 The default value is 2. 这意味着，当 DIA 为 5 小时时，“大剂量延迟”持续 5 小时 : 2 = 2.5 小时。

Default value: 2

* * *

(Open-APS-features-overview-of-hard-coded-limits)=

## Overview of hard-coded limits

|            | 儿童  | 青少年 | 成人  | 胰岛素抵抗的成人 | 孕妇  |
| ---------- | --- | --- | --- | -------- | --- |
| MAXBOLUS   | 5   | 10  | 17  | 25       | 60  |
| MINDIA     | 5   | 5   | 5   | 5        | 5   |
| MAXDIA     | 9   | 9   | 9   | 9        | 10  |
| MINIC      | 2   | 2   | 2   | 2        | 0.3 |
| MAXIC      | 100 | 100 | 100 | 100      | 100 |
| MAXIOB_AMA | 3   | 5   | 7   | 12       | 25  |
| MAXIOB_SMB | 7   | 13  | 22  | 30       | 70  |
| MAXBASAL   | 2   | 5   | 10  | 12       | 25  |