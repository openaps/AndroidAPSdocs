# 术语表

**AAPS** = AndroidAPS 是 Android 应用程序的名称。

**AAPSClient** = 供照护者使用的关注者应用。它在关注者的手机上通过用户的 **Nightscout** 网站跟踪用户的 **AAPS**，并且在与 **AAPS** 手机配对后，可以远程控制它。不要与 **NSClient** 混淆。更多信息 → [Wiki - “AAPSClient 应用”](../RemoteFeatures/AapsClient.md) 和 [主机 ↔ 客户端控制](#client-master-control)。

**活性（Activity）** = 胰岛素活性，表示 IOB 衰减的速度。参见 [Wiki - “DIA”](#Config-Builder-insulin-dia) 以及相关的 **BGI**。

**AID** = 自动胰岛素输注（Automated Insulin Delivery）。临床实践和研究中常用的术语，指使用 **CGM** 数据自动调整胰岛素输注的系统。 **APS** 和**闭环**是同一个意思 → 另见 **OS-AID**。

**APS** = 人工胰腺系统（Artificial Pancreas System） → 另见 **AID**。

**AMA** = 高级膳食助理。一种算法，允许**AAPS**在餐后大剂量注射后更积极地增加用户的基础率。更多信息 → [Wiki - “高级餐时辅助（AMA）”](#Open-APS-features-advanced-meal-assist-ama)。

**调整系数（Adjustment Factor）** = 用于**动态 ISF**，是用户在**设置**中设定的一个值，范围为 1% 至 300%。这相当于对**总日剂量(TDD)**值设置了一个乘数因子。参见 [Wiki - 动态 ISF 调整系数](#dyn-isf-adjustment-factor)

**Android Auto** = 一种车载系统，可在汽车显示屏上运行Android智能手机的特定功能（包括**AAPS**）。更多信息 → [Wiki - “Android Auto”](../RemoteFeatures/AndroidAuto.md)。

**APK** = Android 应用程序包。一个软件安装文件。更多信息 → [Wiki - “构建 APK”](../SettingUpAaps/BuildingAaps.md)。

**Autosens** = 在 24 小时和 8 小时等时间窗口内计算胰岛素敏感性。更多信息 → [DIABETTECH - **Autosens**](https://www.diabettech.com/what-conclusions-can-we-draw-when-investigating-insulin-sensitivity-using-the-autosens-function-within-openaps-an-n1-study/)。

**Azure** = 用于托管 **Nightscout** 网页应用的云计算平台 → 另见 **Nightscout**。

**BAT** = 泵电池电量低的状态灯，显示在 **AAPS** 主界面的状态行中 → 另见 **CAN** / **RES** / **SEN**。

**BG** = 血糖。

**BGI** = 血糖影响。**血糖(BG)**仅基于胰岛素作用"应当"升高或降低的程度。

**血糖来源** = AAPS 中用于配置血糖数据来源的设置。参见 [Wiki - 血糖来源](#Config-Builder-bg-source)

**桥接** = 一个额外的设备，将 **FGM** 转换为 **CGM**。

**BR** = 基础率。基础率 = 在特定时间段内维持**血糖(BG)**稳定水平所需的胰岛素量。 → 参见 **IC** / **ISF**。

**BYODA** = 构建您自己的 Dexcom 应用。 一种生成用户自有 Dexcom 应用程序的方式，用于读取 Dexcom G6 的传感器数据。

**CAGE** = 管路使用时间（Cannula AGE）。显示在 **AAPS** 主界面和 Nightscout 中，根据用户在护理记录中的**充盈/填充**条目计算 → 另见 **Nightscout**。

**CAN** = 输注导管已超期未更换的状态灯，显示在 **AAPS** 主界面的状态行中 → 另见 **BAT** / **RES** / **SEN**。

**CGM** = 连续血糖监测器 → 参见 **FGM**。

**闭环** = 一种闭环系统，它根据 **AAPS** 的算法和用户的**配置文件**设置，自动调整用户的基础率输注，不需要用户批准。更多信息 → [Wiki - “闭环”](#KeyAapsFeatures-ClosedLoop)，另见 **HCL** / **FCL**。

**COB** = 活性碳水化合物量。这是用户当前可供消化的碳水化合物量 → 参见 IOB。

**CSF** = 碳水敏感系数（Carbs Sensitivity Factor）。即：用户的 **BG** 在吸收 1 克碳水化合物后会增加多少。

**DIA** = 胰岛素作用持续时间更多信息 → [Wiki - “DIA”](#Config-Builder-insulin-dia)，另见 → [DIABETTECH - “DIA”](https://www.diabettech.com/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/)。

**DST** = 夏令时（Daylight Saving Time）。参见 [Wiki - 时区变更和夏令时](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md)。

**动态 ISF（或 DynISF）** = **AAPS** 中的一项功能，根据用户的 **TDD** 和 **BG** 动态调整胰岛素敏感系数（**ISF**）。

**eCarbs** = 扩展碳水（extended Carbs）。把碳水化合物分散到几个小时内（例如用于覆盖脂肪/蛋白质），这样 **AAPS** 可以像扩展大剂量一样分散输注胰岛素。更多信息 → [Wiki - “扩展碳水化合物”](../DailyLifeWithAaps/ExtendedCarbs.md)

**FCL** = 全闭环（Full Closed Loop）。一种不需要用户在进餐时输入任何内容的闭环：不需要计算碳水化合物，也不需要餐时大剂量。更多信息 → [Wiki - “全闭环”](../AdvancedOptions/FullClosedLoop.md)，另见 **HCL**。

**FGM** = 瞬感血糖监测（Flash Glucose Monitor），例如雅培 Abbott Freestyle Libre。更多信息 → [Wiki - “血糖来源”](#Config-Builder-bg-source)，另见“CGM”。

**git** = 用于保存和下载 **AAPS** 源代码的工具。

**GitHub** = 一项基于网页的服务，托管 **AAPS** 的源代码及其版本控制（跟踪文件的修改并协调对文件的工作，特别是团队工作），也可以构建应用。 **APK** 更新也需要用到它。更多信息 → [Wiki - “更新 APK”](../Maintenance/UpdateToNewVersion.md)。

**Glimp** = 一款从 Freestyle Libre 读取数值的应用。

**HCL（或混合闭环，Hybrid Closed Loop）** = 一种在两餐之间自动输注胰岛素、但进餐时仍需用户自己输注大剂量的闭环。日常使用的几乎所有系统，包括 **AAPS**，都是混合闭环 → 另见 **FCL** / **闭环**。

**IC（I:C、ICR、CR、carb ratio）** = 碳水系数（胰岛素与碳水化合物的比率）。注意：按照惯例，它的单位是 g/U，尽管缩写看起来表示的是相反的比率。

**IOB** = 活性胰岛素，Insulin On Board。用户体内的活性胰岛素。参见 [Wiki - 活性胰岛素](#aaps-screens-iob)

**ISF** = 胰岛素敏感系数（Insulin Sensitivity Factor）。一单位胰岛素预计会减少的血糖量。单位是 mg/dL/U 或 mmol/L/U。二者不换算就不能等同！

**密钥库（Keystore，或 JKS）** = Java 密钥库（Java Key Store），是一个加密文件，里面保存了构建（以及重新构建）**AAPS** 所需的您个人的开发者证书和密钥。

**LGS** = 低血糖暂停。参见 [Wiki - 低血糖暂停](#KeyAapsFeatures-LGS)

**LineageOS** = 用于智能手机等设备的免费开源操作系统。使用 Accu-Chek Combo 时，请参见 [Wiki - Combo 泵](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)。

**日志文件** = **AAPS** 记录用户操作的文件（用于故障排除和调试）。更多信息 → [Wiki - “日志文件”](../GettingHelp/AccessingLogFiles.md)。

**maxIOB** = 活性胰岛素总量上限。这是一项安全功能，可防止**AAPS**超出用户设定值输送胰岛素。更多信息 → [Wiki - “OpenAPS 不能超过的最大总 IOB”](#Open-APS-features-maximum-total-iob-openaps-cant-go-over)。

**min_5m_carbimpact** = 安全功能参数，当系统无法根据使用者的血糖反应确定碳水化合物吸收率时，该参数将作为默认碳水化合物衰减率的计算基准。更多信息 → [Wiki - “min_5m_carbimpact”](#Preferences-min_5m_carbimpact)。

**Nightscout** = 开源项目，用于访问和报告 **CGM** 数据。它是用户 **AAPS** 数据的中心数据枢纽，可以生成报告来查看用户在 **Nightscout** 中的历史数据，例如预计 HbA1c、在目标范围的时间，或通过百分位图等查找数据中的规律。

**Nightscout** → 另见 **Nightscout Reporter**。这对于跟踪儿童糖尿病管理的父母特别有用。

**Nightscout Reporter 工具** = 从 Nightscout 网页应用程序数据生成 PDF 报告的工具。参见 'Nightscout Reporter'，'NS Reporter' @ Facebook。

**NSClient**（**NSClientV3**）= 与 **Nightscout** 同步数据的 **AAPS** 插件（**配置** → **通讯**）。它与关注者应用 **AAPSClient** 不同。更多信息 → [Wiki - “NSClient”](#Preferences-nsclient)。

**OpenAPS** = 开源人工胰腺系统（Open Artificial Pancreas System），是 AAPS 的前身项目和基础。

**开环系统** = **AAPS**的一项功能，它会推荐调整方案，但需要用户在**AAPS**上手动执行这些调整。更多信息 → [Wiki - “开环”](#KeyAapsFeatures-OpenLoop)。

**Oref0 / Oref1** = 灵敏度检测以及“参考设计实现版本 0/1”。它是 OpenAPS 背后的核心算法。更多信息 → [Wiki - “灵敏度检测”](../DailyLifeWithAaps/SensitivityDetectionAndCob.md)。

**OS-AID** = 开源自动胰岛素输注（Open-Source Automated Insulin Delivery）。使用开源软件构建的 **AID** 系统，例如 **AAPS**、**OpenAPS**、Loop 或 Trio。这些系统没有经过卫生机构（FDA、NHS 等）的正式批准 → 另见 **AID**。

**峰值时间** = 胰岛素的最大效应时间。更多信息 → [Wiki - “胰岛素作用持续时间（DIA）和峰值”](#Config-Builder-insulin-dia)。

**PH** = 泵历史记录。可以在 **AAPS** 的治疗历史中查看：打开主界面左上角的**菜单**（☰），然后选择**治疗**。

**预测** = 基于不同计算方法，对未来 **BG** 值的预测。更多信息 → [Wiki - “预测线”](#aaps-screens-prediction-lines)。

**配置文件** = 用户的基本治疗设置（基础率、**DIA**、**IC**、**ISF**、**BG** 目标）。 **AAPS** only uses profiles created within **AAPS** (**Manage** → **Profile**). **Profiles** edited in **Nightscout** are not used. 更多信息 → [Wiki - “您的 AAPS 配置文件”](../SettingUpAaps/YourAapsProfile.md)。

**配置文件切换** =（临时）把用户的**配置文件**切换为 **AAPS** 中保存的另一个**配置文件**。

**配置文件百分比** = 在选定的时间段内，对用户的**配置文件**应用的（临时）百分比增加或减少。

**RES** = 储药器已超期未更换的状态灯，显示在 **AAPS** 主界面的状态行中 → 另见 **BAT** / **CAN** / **SEN**。

**RileyLink** = 开源硬件设备，用于在低功耗蓝牙（BLE）与 916MHz（用于旧款 Medtronic 泵）或 433MHz（用于 Omnipod Eros 泵）无线通讯之间进行桥接。

**SAGE** = 传感器使用时间。它显示在 **AAPS** 主界面和 **Nightscout** 中，根据用户在护理记录中的**传感器植入**条目计算 → 另见 **Nightscout**。

**SEN** = 传感器已超期未更换的状态灯，显示在 **AAPS** 主界面的状态行中 → 另见 **BAT** / **CAN** / **RES**。

**灵敏度检测** = 计算运动、激素等因素引起的胰岛素敏感性变化。另见 → [DIABETTECH - “Autosens”](https://www.diabettech.com/what-conclusions-can-we-draw-when-investigating-insulin-sensitivity-using-the-autosens-function-within-openaps-an-n1-study/)。

**传感器噪声（Sensor noise）** = 描述 **CGM** 读数不稳定、导致 **BG** 值“跳动”的术语。更多信息 → [Wiki - “平滑血糖数据”](../CompatibleCgms/SmoothingBloodGlucoseData.md)。

**SMB** = 微型大剂量（Super Micro Bolus）。 **AAPS** 的一项功能，用于更快地输注胰岛素以调整 **BG**。更多信息 → [Wiki - “**SMB**”](#Open-APS-features-super-micro-bolus-smb)，另见 **UAM**。

**超级大剂量（Super bolus）** = 把基础胰岛素转为大剂量胰岛素，以更快地调整 **BG**。

**TBB** = 总基础胰岛素（24小时基础率总和） → 参见**TBR** / **TDD**。

**TBR** = 临时基础率（temporary basal rate） → 另见 **TBB** / **TDD**。

**TDD** = 每日总剂量（每天的大剂量 + 基础率） → 参见 **TBB** / **TBR**。

**TT** = 临时目标（temporary target）：临时提高或降低用户的 **BG** 目标（范围），例如用于进餐或运动。更多信息 → [Wiki - “临时目标”](../DailyLifeWithAaps/TempTargets.md)。

**UAM** = 未报备进餐（unannounced meals）。检测因饮食、肾上腺素或其他因素导致的**血糖**水平显著升高，并尝试对此进行调整。更多信息 → [Wiki - “UAM”](#enable-uam)，另见 **SMB**。

**虚拟泵** = **AAPS** 的一项功能，可以让用户试用 **AAPS** 的功能，或者让所用泵型号没有 **AAPS** 驱动程序的糖尿病患者把 **AAPS** 当作开环使用 → 另见**开环**。

**壁纸（Wallpaper）** = **AAPS** 背景图片，参见手机页面。

**xDrip** = 用于读取 **CGM** 系统数据的开源软件。

**Zero-temp** = 0% 的临时基础率（不输注基础胰岛素）。

→ 参见[OpenAPS文档](https://openaps.readthedocs.io/en/latest/docs/Resources/glossary.html)