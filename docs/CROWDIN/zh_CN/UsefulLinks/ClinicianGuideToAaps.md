(for-clinicians-a-general-introduction-and-guide-to-aaps)=

# For clinicians: an introduction and guide to AAPS

```{note}
本页面是写给临床医生的概括性介绍。本页面最后一次审阅是在 2026 年 6 月。 AAPS 一直在持续开发，所以要了解最准确、最新的细节，请始终参考 [AAPS 主文档](../index.md)。
```

本页面专为两类用户设计，对开源人工胰腺技术（如AAPS）感兴趣的临床医师，以及需向医师分享此类信息的患者。

本指南包含关于DIY闭环系统的高阶信息，特别是AAPS的工作原理。如需了解这些主题的更多详细信息，请查阅[在线版AAPS完整文档](../index.md)。如有疑问，可向患者进一步了解详情，或随时联系社区咨询。（如果您不使用社交媒体（例如 [Twitter](https://twitter.com/kozakmilos) 或 Facebook），也可以随时发邮件到 developers@aaps.app。）[您也可在此查阅部分最新研究及疗效相关数据](https://openaps.org/outcomes/)。

## 构建DIY闭环系统的步骤：

要开始使用AAPS，请按照以下步骤操作：

* 查找[兼容的泵](../Getting-Started/CompatiblePumps.md)、[兼容的Android设备](../Getting-Started/Phones.md)和[兼容的CGM来源](../Getting-Started/CompatiblesCgms.md)。
* [下载AAPS源代码并构建软件](../SettingUpAaps/BuildingAaps.md)。
* [配置软件以与糖尿病设备进行通讯，并指定设置和安全偏好](../SettingUpAaps/SetupWizard.md)。

## DIY闭环系统的工作原理

在没有闭环系统的情况下，糖尿病患者需要从泵和CGM收集数据，决定该怎么做，并采取行动。

With automated insulin delivery, the system does the same thing: it gathers data from the pump, the CGM and what the user enters, uses this information to do the maths and decide how much more or less insulin is needed (above or below the underlying basal rate), and uses temporary basal rates to make the necessary adjustments to keep or eventually bring BGs into target range.

如果运行 AAPS 的设备损坏或离开泵的通讯范围，在最近一次临时基础率结束后，泵会回到普通泵的状态，按预先设定的基础率运行。

## 数据采集方式：

在AAPS中，Android设备运行一个特殊的应用程序进行数学计算，该设备与支持的泵通过蓝牙通讯。 AAPS 可以通过 Wi-Fi 或移动数据与其他设备和云端通讯，以收集更多信息，并向患者、照护者和亲人报告它在做什么以及为什么这样做。

Android设备需要：

* 与泵通讯并读取历史记录——已输送多少胰岛素
* 与CGM通讯（直接或通过云端）——查看血糖水平

当设备收集到这些数据后，算法会运行并根据设置（ISF、碳水化合物比例、DIA、目标等）做出决策。如果需要，它会向泵发出命令以修改胰岛素输送速率。

It will also gather any information about boluses, carbohydrate consumption, and temporary target adjustments from the pump and from what the user enters (in AAPS, or on a paired follower phone) to use it for the calculation of insulin delivery rates.

## 该系统如何确定执行何种操作？

开源软件旨在使设备能够轻松完成人们过去在手动模式下所做的工作，即计算如何调整胰岛素输送。它首先从所有配套设备和云端收集数据，整理数据并进行计算，预测在不同情况下未来几小时内血糖会如何变化，并计算需要做的调整，以保持血糖在目标范围内或使血糖回到目标范围。然后，它将任何必要的调整发送到泵。之后，它读取数据，并重复此过程。

由于最重要的输入参数是来自CGM的血糖水平，因此拥有高质量的CGM数据非常重要。

AAPS被设计为透明地跟踪其收集的所有输入数据、生成的建议以及采取的任何操作。因此，通过查看日志，可以随时轻松回答“它为什么这样做？”的问题。

## AAPS算法决策示例：

AAPS使用与OpenAPS相同的核心算法和功能集。算法会做出多个预测（基于设置和情况），代表未来可能发生的不同场景。在Nightscout中，这些以“紫色线”显示。 AAPS使用不同的颜色来区分这些[预测线](#aaps-screens-prediction-lines)。在日志中，它会描述哪些预测和哪个时间段正在驱动必要的操作。

### 以下是紫色预测线的示例，以及它们可能如何不同：

![Purple prediction line examples](../images/Prediction_lines.jpg)

(clinicianguide-dosing-scenarios)=

### 以下是影响胰岛素输送所需调整的不同时间段的示例：

### 场景1 - 出于安全考虑的零临时基础率

在此示例中，血糖（BG）短期内呈上升趋势，但长期预测显示将处于低值状态。实际上，系统预测血糖将低于目标值*且*突破安全阈值。为防止低血糖，AAPS将启动零临时基础率（临时基础率设为0%），直至任意时间段的预测血糖值回升至阈值以上。

![Dosing scenario 1](../images/Dosing_scenario_1.jpg)

### 场景2 - 出于安全考虑的零临时基础率

在此示例中，系统预测血糖短期内将降低，但最终会回升至目标值以上。但由于短期预测的低血糖值实际上已低于安全阈值，AAPS将启动零临时基础率，直至预测曲线不再有任何低于阈值的点。

![Dosing scenario 2](../images/Dosing_scenario_2.jpg)

### 场景3 - 需要更多胰岛素

在此示例中，短期预测显示血糖将跌破目标范围。但系统预测其不会跌破安全阈值。最终血糖将回升至目标范围以上。因此，AAPS 不会追加任何会导致短期低血糖的胰岛素（即会使预测值低于阈值的胰岛素）。系统将在安全允许时评估是否追加胰岛素，使最终预测血糖的最低值回落至目标范围。*（根据设置以及所需胰岛素的剂量和时间，这些胰岛素可能通过临时基础率或 SMB（微型大剂量）输注。）*

![Dosing scenario 3](../images/Dosing_scenario_3.jpg)

### 场景4 - 出于安全考虑的低临时基础率

在此示例中，AAPS检测到血糖正急剧上升并远超目标值。然而，由于胰岛素的作用时间特性，体内已有足够胰岛素最终使血糖回归正常范围。实际上，系统预测血糖最终将低于目标范围。因此，AAPS将不会提供额外胰岛素，以避免导致更长时间段的低血糖。尽管血糖处于高位/正在上升，此时更可能采用较低的临时基础率。

![Dosing scenario 4](../images/Dosing_scenario_4.jpg)

## 优化设置与参数调整

作为可能没有AAPS或DIY闭环系统经验的临床医生，您可能会发现帮助患者优化设置或做出更改以改善结果具有挑战性。我们提供多种社区工具与[指南](https://openaps.readthedocs.io/en/latest/docs/Customize-Iterate/optimize-your-settings.html)，帮助患者通过经测试的小幅调整来优化设置。

患者最重要的调整原则是：​每次仅修改一个参数，并观察2-3天效果后，再决定是否调整其他设置（除非明显恶化，此时应立即恢复至先前参数）。人类倾向于一次性调整所有参数，但这样做可能导致后续设置更加不理想，且难以恢复到已知的良好状态。

调整设置最强大的工具之一是基础率、胰岛素敏感系数和碳水比率的自动计算工具。这称为 “[Autotune](#autotune-how-autotune-calculates-adjustments)”。它的设计目的是让数据指导您或您的患者逐步调整设置。在社群中，最佳实践是在尝试手动调整设置之前，先运行（或查看）Autotune报告。 Autotune 作为插件内置在 AAPS 中（**配置** → **一般** → **Autotune**）；请参见 [Autotune](../AdvancedOptions/Autotune.md)。它可以按需运行，也可以自动运行。由于这些参数既是标准泵胰岛素输注的前提条件，也是闭环胰岛素输注的基础，因此讨论Autotune结果并调整这些参数，自然成为与临床医生沟通的重要环节。

此外，人类行为（从手动糖尿病管理模式中学到的）往往会影响治疗效果，即便是使用DIY闭环系统时也是如此。例如，如果预测血糖会变低，而 AAPS 在血糖下降过程中已经减少了胰岛素，那么可能只需要少量碳水化合物（例如 3-4 g）就能把血糖从 70 mg/dL（3.9 mmol/L）升上来。然而，在许多情况下，患者可能会选择摄入更多碳水化合物进行治疗（例如坚持"15法则"），这将导致血糖更快上升——既因额外的葡萄糖摄入，也因在低血糖发生前胰岛素输注量已被调低。

## OpenAPS

**本指南改编自 [OpenAPS 临床医生指南](https://openaps.readthedocs.io/en/latest/docs/Resources/clinician-guide-to-OpenAPS.html)。** OpenAPS 是一个设计在小型便携式计算机（通常称为 “rig”）上运行的系统。 AAPS采用了OpenAPS中实现的诸多技术，并共享了大量逻辑与算法，因此本指南与原始指南高度相似。关于OpenAPS的大部分信息均可直接适用于AAPS，主要区别在于两者运行的硬件平台不同。

## 总结

本文旨在对AAPS的工作原理进行高层概述。如需了解更多详情，请咨询您的患者、联系用户社区，或阅读在线提供的完整AAPS文档。

补充推荐阅读：

* [完整的AAPS文档](../index.md)
* [OpenAPS参考设计](https://OpenAPS.org/reference-design/)（该文档阐述了OpenAPS如何实现安全性设计）：https://openaps.org/reference-design/
* [完整的OpenAPS文档](https://openaps.readthedocs.io/en/latest/index.html) 
  * 请参见本文档中的[AAPS 如何把预测转化为给药决策](#aaps-screens-how-predictions-become-a-dosing-decision)，或参见 [OpenAPS 的 determine-basal 文档](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html#understanding-the-determine-basal-logic)，了解底层算法的完整技术细节