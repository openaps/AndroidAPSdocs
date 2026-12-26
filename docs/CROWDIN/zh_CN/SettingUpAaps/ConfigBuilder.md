# 配置（配置构建器）

```{admonition} Coming from AAPS v3?
:class: note
**配置构建器（Config Builder）** 现在叫做 **配置**，位于 **菜单**（☰）中。请参阅 [AAPS v4 中的变化](#v4-changes)。
```

在 **配置** 中，您可以选择启用哪些插件（CGM、泵、APS 算法、灵敏度、同步……）并打开每个插件及其设置。下面是[操作步骤](#configuration-v4)；本页其余部分详细介绍每个部分。

(configuration-v4)=
## AAPS v4 中的配置

在 **AAPS** v4 中，点击主界面 **左上角** 的 **菜单**（☰），然后选择 **配置**（_“设置您的配置（CGM、泵等）并启用功能”_）。

![左上角菜单中的“配置”项](../images/v4/Configuration/configuration_menu.png)

插件按 **类别** 分组，例如 _平滑_、_校准_、_灵敏度检测_、_APS_、_通讯_ 和 _一般_。 Each category is a card. The category name is a small label at the top of the card, and each **enabled** plugin has its own line in large text under it (e.g. _APS → OpenAPS SMB_). When more than three plugins are enabled, a **+N** line shows how many more there are. A category without an enabled plugin shows _None_.

- Tap a **plugin's line** to open that plugin directly: its own screen, or its settings if it has no screen.
- Tap the **swap button** of the card to open the category, where you switch plugins on or off.

The **Configuration** screen and the plugins open without your settings password. If your settings are [protected](#Preferences-settings-protection), the password is asked when you tap the swap button, because that is where plugins are switched.

![“配置”界面，列出插件类别](../images/v4/Configuration/configuration_plugins.png)

在一个类别中，您可以看到该类别可用的插件。单选类别中，您选择要启用的那一个；有些类别可以多选（_“选择所有适用的项”_）。每个插件提供两个操作：

- **打开插件**：打开插件自己的界面。
- **设置**：打开插件的首选项（设置可能分为可展开的部分）。

![一个类别及其插件，每个插件都有“打开插件”和“设置”](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### 手机图标：“从主机同步”

类别或设置旁边的小 **手机图标** 表示该项 **从主机同步**：它的值或选择通过 NSClientV3（Nightscout）通道传送到这台设备。

在**客户端**（**AAPSClient**）上，这些项目**与主机保持同步**。这个图标只在客户端上显示，所以上面的截图中没有它，因为截图是在主 **AAPS** 应用上拍的。在客户端上，它通常出现在 _平滑_、_校准_、_灵敏度检测_ 和 _APS_ 上。主机和客户端如何保持一致，以及双方各自可以更改哪些设置，请参阅[主机 ↔ 客户端控制](#client-master-config-prefs)。

同一个图标也会出现在**设置内部**，位于每个被同步的首选项旁边。在下面的例子中，_吸收截止时间_ 带有这个图标；没有图标的设置在每台设备上单独配置：

![插件的设置：手机图标标出同步的首选项](../images/v4/ClientMaster/preferences_synced_icon.png)

**没有** 图标的项目在 **每台设备上单独** 配置。最重要的例子是 **NSClientV3（通讯）** 连接本身：**Nightscout URL** 和**访问令牌**需要在每部手机上单独设置，因此它们**不**显示手机图标。

---

(Config-Builder-tab-or-hamburger-menu)=
## 打开插件界面

每个插件界面可以用以下方式之一打开（**AAPS** v3 的标签页和眼睛复选框已经取消，请参阅 [AAPS v4 中的变化](#v4-changes)）：

- **Configuration** → tap the plugin's line in the card of its category, or open the category with the swap button and tap **Open plugin**,
- 底部导航栏中的 **管理** 面板，用于您最常用的界面（配置文件、胰岛素设置、泵、自动化、食物……），
- 您自己添加的 [快速启动器](../DailyLifeWithAaps/QuickLaunch.md) 按钮，
- 主界面上的 **搜索栏**。

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## 配置文件

这个模块无法禁用，因为它是 **AAPS** 的核心部分。

请参阅 [您的 AAPS 配置文件](../SettingUpAaps/YourAapsProfile.md)，了解 **配置文件** 中包含哪些内容的基本知识。

(insulin)=
(Config-Builder-insulin)=
## 胰岛素

![胰岛素设置](../images/manage/insulin_settings.png)

在 **AAPS** 4 中，胰岛素不再是在 **配置** 中选择的插件。请打开 **管理 → 胰岛素设置**，设置您使用的胰岛素。

在胰岛素编辑器中，您可以：

- 给胰岛素起一个 **胰岛素昵称**，便于识别，
- 设置 **峰值**（达到最大胰岛素活性的时间，单位为分钟）和 **DIA**（胰岛素作用持续时间，单位为小时），可以直接输入数值，也可以使用 **–** / **+** 按钮，
- 点击一个 **载入峰值来源** 预设按钮：**Novorapid(诺和锐)**（75 分钟）、**Fiasp(超速效门冬)**（55 分钟）或 **Lyumjev(超速效赖脯)**（45 分钟），一步填入该胰岛素的标准峰值时间。

无论您使用哪种胰岛素，允许的范围都相同：

- **DIA**：5 至 9 小时（如果患者类型设为 **孕妇**，则为 5 至 10 小时）。请参阅 [胰岛素作用持续时间（DIA）和峰值](#Config-Builder-insulin-dia) 来选择数值。
- **峰值**：35 至 120 分钟。

编辑器底部显示的 **IOB**（活性胰岛素）和 **活动度** 曲线会随着您修改数值而更新，这样您可以马上看到您的设置如何影响胰岛素作用。

关于 **AAPS** 中显示的胰岛素曲线的更多信息，请看 [这里](#AapsScreens-insulin-profile)。

(Config-Builder-insulin-change-active)=
### 更改正在使用的胰岛素（DIA 或峰值）

标有 **激活** 的胰岛素就是您当前运行的配置文件使用的胰岛素。它的字段显示为灰色：您不能编辑或删除它。这样，您当前运行的配置文件中显示的胰岛素名称始终与实际使用的设置一致。

要更改您正在使用的 DIA 或峰值：

1. 打开 **管理 → 胰岛素设置**。如果界面以只读方式打开（顶部栏中有 **✏️ 铅笔** 图标），请点击铅笔并解锁您的设置。
2. 点击 **+**（_新增胰岛素_）。 **AAPS** 会创建屏幕上显示的胰岛素的副本。
3. 设置新的 **峰值** 和/或 **DIA**，然后点击保存图标（右上角）。
4. 点击 **▶**（_激活胰岛素_）并确认。新的胰岛素变为 **激活**。

```{admonition} The name includes peak and DIA
:class: note
**AAPS** 会自动把峰值、DIA 和浓度加到胰岛素名称中（例如 _Fiasp 55m 8h U100_），这样您一眼就能区分您的各个配置。
```

旧的胰岛素不再处于激活状态后，您可以将其删除。

### “载入峰值来源”预设

在 **AAPS** 4 中，没有可供选择的胰岛素类型列表。每种胰岛素都使用相同的指数活性曲线；只有**峰值**和 **DIA** 不同。胰岛素编辑器中的**载入峰值来源**预设只需点击一次，就能为最常用的胰岛素填入推荐的峰值（**载入峰值来源**旁边的小 ⓘ 会列出这些胰岛素及其峰值）。之后您仍然可以调整**峰值**和 **DIA**。

只有在您了解其影响时，才将峰值改为推荐值以外的值。[胰岛素曲线图](#AapsScreens-insulin-profile)可以帮助您理解这些曲线。

#### Novorapid(诺和锐)

![Novorapid 峰值的胰岛素曲线](../images/Profile/ConfBuild_Insulin_RAO.png)

- 推荐用于 Humalog、Novolog 和 Novorapid（在 **AAPS** v3 中叫做 _Rapid-Acting Oref_）
- 峰值 = 注射后 75 分钟

#### Fiasp(超速效门冬)

![Fiasp 峰值的胰岛素曲线](../images/Profile/ConfBuild_Insulin_URO.png)

- 推荐用于 Fiasp（在 **AAPS** v3 中叫做 _Ultra-Rapid Oref_）
- 峰值 = 注射后 55 分钟

(Config-Builder-lyumjev)=
#### Lyumjev(超速效赖脯胰岛素)

![Lyumjev 峰值的胰岛素曲线](../images/Profile/ConfBuild_Insulin_L.png)

- 推荐用于 Lyumjev
- 峰值 = 注射后 45 分钟

#### 自定义峰值

- **AAPS** 4 中没有单独的“Free-Peak Oref”胰岛素类型：请直接在 [胰岛素编辑器](#Config-Builder-insulin) 中输入任意 **峰值**（35 至 120 分钟），不使用预设。
- 如果您使用的胰岛素不在列表中，或者混合使用不同的胰岛素，自定义峰值会很有用。

(Config-Builder-insulin-dia)=
### 胰岛素作用持续时间（DIA）和峰值

```{warning}
在闭环中，减小 DIA 或峰值总是会增加输注的胰岛素。DIA 在 AAPS 中的作用方式与商业 AID 系统不同，随意修改这些设置可能使胰岛素剂量的变化远大于或远小于预期。
```

AAPS 用一个数学公式来模拟胰岛素作用的时间过程，这个公式通过 **DIA** 和与之密切相关的 **峰值** 设置来配置。 DIA 是 IOB 降到零所需的理论时间，峰值是胰岛素作用最强的时间点。由此得到一条 IOB 曲线和一条活动度曲线，活动度就是 IOB 下降的 **速度**。

请注意，AAPS 闭环运行时，出现 [零临时基础率](#Open-APS-features-super-micro-bolus-smb) 的时段是正常的。这部分缺少的基础胰岛素会从 IOB 中全部减去，这就解释了为什么实际上 IOB 会比设置的 DIA 早很多小时降到零。您可以在主界面上分别查看 [大剂量 IOB 和基础 IOB](#aaps-screens-iob-cob-basal-sens)。

要配置 DIA 和峰值，请在主界面点击 **管理**，然后点击 **胰岛素设置**。 AAPS 这样显示当前启用的胰岛素配置：

![胰岛素配置示例](../images/manage/insulin_profile.png)

在这个例子中，峰值设置为 55 分钟，DIA 为 8 小时，[胰岛素浓度](#Insulin-Concentration) 为标准的 100 IU/mL。

由于上面说明的零临时基础率的影响，以及 AAPS 中计算 IOB 衰减所用的公式，大多数用户设置的 DIA 明显高于商用系统。一般来说，很多人发现 9 小时的 **DIA** 对他们效果很好。当您对 AAPS 有了更多经验，并且配置文件已经调整好后，可以根据下面的信息尝试找到适合您个人的 DIA 和峰值设置。

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

由于基础率在 AAPS 中会间接影响 IOB 的下降，所以过高的基础率可能会掩盖过高的 DIA，反之亦然。在调整 DIA 和峰值之前，先仔细调好基础率是合理的。另外请注意，DIA 和峰值设置会相互影响：DIA 的效果取决于峰值，反之亦然。

这些图表显示了在允许的数值范围内，DIA 和峰值对 IOB 曲线的确切影响。

调整 DIA：

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

调整峰值：

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

最后是同时调整 DIA 和峰值的比较。这里的逻辑是两个数值按相同的比例调整，所以 `49/35 ~ 7/5`。同样，`120/93 ~ 9/7`。只要两者的相对变化相同，无论 DIA 或峰值的起始值是多少，间隔都是一致的。

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

请注意，当 DIA 和峰值以这种方式调整时，曲线上的每个点都会按相同的比例移动。

````

#### 关于 DIA 和峰值配置的延伸阅读

- [来自 AAPS 前身 OpenAPS 的技术细节和历史背景](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves)。
- Diabettech 上的文章 [Why we are regularly wrong in the duration of insulin action (DIA) times we use, and why it matters…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/)（为什么我们使用的胰岛素作用持续时间（DIA）经常是错的，以及为什么这很重要）。
- See My CGM（存档）上的文章 [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/)（指数胰岛素曲线 + Fiasp）。
- Bionic Wookie 上的 [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/)（闭环中修订的 Humalog 模型）和其他文章，建议 Lyumjev、Fiasp、NovoRapid 和 Humalog 使用 9 小时的 DIA。

(Config-Builder-bg-source)=
## 血糖数据源
选择您正在使用的血糖数据来源。更多设置信息请参阅[血糖来源](../Getting-Started/CompatiblesCgms.md)页面。

![配置 > 血糖来源](../images/v4/Configuration/configuration_bg_source.png)

向下滚动可以看到其他来源：

![配置 > 血糖来源（续）](../images/v4/Configuration/configuration_bg_source_2.png)

![配置 > 血糖来源，列表末尾](../images/v4/Configuration/configuration_bg_source_3.png)

- [xDrip+ BG](../CompatibleCgms/xDrip.md) - 也适用于兼容的应用，例如 [Juggluco](../CompatibleCgms/Juggluco.md)
- [NSClient 血糖](../CompatibleCgms/CgmNightscoutUpload.md) - 仅在您清楚自己在做什么时使用，请参阅 [血糖来源](../Getting-Started/CompatiblesCgms.md)。
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp - 仅支持4.15.57及更高版本
- [BYODA（Build Your Own Dexcom App，自己构建的 Dexcom 应用）](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)。
- MicroTech CGM App - 用于 Aidex / LinX CGM
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato（喵喵）- 用于喵喵（MiaoMiao）设备的 Tomato 应用
- [Glunovo](https://infinovo.com/) - 用于 Glunovo CGM 系统的 Glunovo 应用
- Intelligo - Intelligo 应用
- Syai/Ottai - 用于 Syai 和 Ottai 应用（请参阅 [Syai Tag](../CompatibleCgms/SyaiTagX1.md) 和 [Ottai](../CompatibleCgms/OttaiM8.md)）
- SI App - 用于 Sibionics CGM 的修改版 SI App 或 Sibionics 应用
- Sino App - 用于 Sinocare CGM 的修改版应用
- 通知读取器 - 从官方 CGM 应用（Dexcom、Medtronic、Eversense 等）显示的通知中读取血糖值
- Instara - Instara 应用
- 随机血糖 - 生成随机血糖数据，用于测试。它只能在带有**虚拟泵**的工程（开发者）构建版本中启用，因此在正常的 **AAPS** 安装中无法使用。

## 平滑

![配置 > 平滑](../images/v4/Configuration/configuration_smoothing.png)

请参阅 [平滑血糖数据](../CompatibleCgms/SmoothingBloodGlucoseData.md)。

## 校准

选择 **AAPS** 如何处理它从传感器收到的数值：

- **无需校准**：传感器数值按原样使用。当传感器已经出厂校准并且准确时，请使用此选项。这是默认设置。
- **线性校准**：**AAPS** 用斜率和偏移量修正传感器数值，斜率和偏移量根据您输入的指血值计算。

如何使用 **线性校准**：

1. 在**校准**类别中选择**线性校准**。
2. 插入新传感器时，请记录传感器更换：在校准界面上使用**记录传感器更换**，或在护理记录中输入 CGM 传感器植入。这会告诉 **AAPS** 传感器会话是何时开始的。如果 **AAPS** 发现读数中有超过 30 分钟的间隔，它可能会要求您标记传感器更换；此提示只出现在主机上，不会出现在客户端上。
3. 打开插件并点击**添加校准**。输入您的指血值。 **AAPS** 会将它与最近 10 分钟内的传感器值配对。

只有在以下情况下，校准才会被接受：

- 已记录更换传感器，并且从那时起已经过去至少 **2 小时**（预热），
- 您的血糖稳定。如果血糖变化太快，对话框会告诉您并显示限值，
- 最近 10 分钟内有 CGM 读数，
- 校准针对的是当前时刻。您不能输入更早的指血值。

修正的方式：

- **AAPS** 通过当前传感器的数值对画一条直线：`corrected value = slope × sensor value + offset`（修正值 = 斜率 × 传感器值 + 偏移量）。
- 较新的数值对比较旧的权重更大：2 天前的数值对大约占 37%，4 天前的数值对大约占 14%。因此这条线会随着传感器的漂移而变化。
- 至少需要 **2 个数值对**。
- 如果数值对彼此很接近（相差小于 54 mg/dL / 3 mmol/L），则只平移数值（只用偏移量，没有斜率）。
- 斜率保持在 0.55 到 1.6 之间。超出这个范围的斜率会被限制为最接近的值。
- 安全限制：如果在 100 mg/dL（5.5 mmol/L）处的修正会超过 ±30 mg/dL（1.7 mmol/L），则不进行修正。这可以防止错误的输入。

它改变了什么：

- 修正后的数值在所有地方使用：主界面上的血糖、图表和闭环。传感器读数本身不会被更改。校正会叠加在读数上，也会应用到当前传感器之前的读数。
- 新的更换传感器会从零开始。之前传感器的配对数据不再计算在内。
- 在图表上，校准显示为位于指血值处的一个标记。
- 校准通过 Nightscout 同步，所以您的客户端会显示同样的修正值。

检查和删除条目：

- **打开插件** 会显示状态（例如 _Slope 0.85, mid-range correction -0.4_）、一张带有直线的数值对图表，以及条目列表。
- 如果某个条目是错的（例如您的手指上有糖），请点击它旁边的垃圾桶图标。这条线会立即重新计算。

```{admonition} Using xDrip+ as BG source?
:class: note
xDrip+ 有自己的校准。请只在一个地方校准，以免传感器数值被修正两次。
```

```{admonition} Calibrate with care
:class: warning
错误的指血值会导致错误的血糖值，从而导致错误的胰岛素剂量。测量前请洗手，血糖变化很快时不要校准。
```

![配置 > 校准](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## 胰岛素泵
选择您正在使用的泵。更多设置信息请参阅 [兼容的胰岛素泵](../Getting-Started/CompatiblePumps.md) 页面。

![配置 > 胰岛素泵](../images/v4/Configuration/configuration_pump_list_1.png)

向下滚动可查看所有泵驱动程序：

![配置 > 胰岛素泵（续）](../images/v4/Configuration/configuration_pump_list_2.png)

![配置 > 胰岛素泵（续）](../images/v4/Configuration/configuration_pump_list_3.png)

![配置 > 胰岛素泵，列表末尾](../images/v4/Configuration/configuration_pump_list_4.png)

当您选择另一个泵时，**AAPS** 会要求您确认这个更改：

![切换插件确认](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- Dana R Korean（用于韩国产DanaR胰岛素泵）
- Dana Rv2（带有非官方固件升级的DanaR泵）
- [Dana-i/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod：用于 [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)
- Dash：用于 [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [Carelevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- 虚拟泵：开环 - **AAPS** 只给出建议
  - 在您刚开始使用 **AAPS** 时，即完成前几个 [目标](../SettingUpAaps/CompletingTheObjectives.md) 期间
  - 对于尚未有驱动程序的泵

(config-builder-wrong-pump-data)=
### 消息：“数据来自不同的胰岛素泵”

**AAPS** 会记住它所连接的泵（泵类型和序列号）。如果它收到来自另一个泵的数据，例如您的泵被同型号的新泵替换后，它会显示此消息，并忽略来自该泵的数据：

![数据来自不同的胰岛素泵](../images/Screen_DifferentPump.png)

要使用新的泵，请更换泵驱动程序：选择 **虚拟泵**，确认，然后再次选择您的泵。然后 **AAPS** 会记录它现在所连接的泵。

(Config-Builder-sensitivity-detection)=

## 灵敏度检测

![配置 > 灵敏度检测](../images/v4/Configuration/configuration_sensitivity_detection.png)

选择灵敏度检测的类型。关于不同设计的更多细节，请 [阅读这里](../DailyLifeWithAaps/SensitivityDetectionAndCob.md)。这将实时分析历史数据，并且如果它识别到您对胰岛素的反应比平时更敏感（或者相反，更抵抗），就会进行相应的调整。关于灵敏度比率本身如何计算的更多细节，请参阅 [AAPS 主要功能 > Autosens](#Open-APS-features-autosens)。

您可以在主界面的 [附加图表](#AapsScreens-section-g-additional-graphs) 中查看您的灵敏度：选择 SENS%，然后看白色的线。请注意，您需要进入 [目标 8](#objectives-objective8)，才能让灵敏度检测/[Autosens](#Open-APS-features-autosens) 自动调整输注的胰岛素量。在达到该目标之前，Autosens百分比/图表中的线条仅供信息参考。

### 碳水吸收率设置
**AAPS** has two settings for the minimum carb impact, each with its own default: **SMB min 5m carbs impact** (default 8) is used with **Sensitivity Oref1**, and **AMA min 5m carbs impact** (default 3) with the other sensitivity plugins. You do not need to change anything by hand when you change the sensitivity plugin or the algorithm. See [min_5m_carbimpact](#Preferences-min_5m_carbimpact). 这个值只在 **CGM** 读数中断期间使用，或者在体力活动“用掉”了本来会让 **AAPS** 减少 COB 的全部血糖上升时使用。当无法根据您血糖的反应动态计算出 [碳水吸收](../DailyLifeWithAaps/CobCalculation.md) 时，它会对您的碳水化合物使用一个默认的减少速度。基本上，它是一个故障保护机制。

(Config-Builder-aps)=
## APS算法

![配置 > APS](../images/v4/Configuration/configuration_aps.png)

选择所需的APS算法以进行治疗调整。您可以用 **打开插件** 查看所选算法当前运行的详细信息。
- OpenAPS AMA（高级膳食助手）
  - 高级膳食助手：旧算法，不再推荐。
  - 简单来说，好处就是当你给自己注射餐时大剂量胰岛素后，如果你可靠地输入了碳水化合物数据，系统就能更快地增加临时基础率。
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - 超级微小大剂量：推荐给所有用户的最新算法。
  - 与 AMA 不同，SMB 主要不是用临时基础率来控制血糖水平，而是主要用小的 **微型大剂量（Super Micro Bolus）**。
  - 注意：建议从一开始就使用这个算法，即使在 [目标 9](#objectives-objective9) 之前您实际上还不会得到 SMB 输注。
- [Auto ISF](#Open-APS-features-auto-isf)
  - 供高级用户使用的实验性算法。只有在完成目标后才会列出。

If switching from AMA to SMB algorithm, you do not need to change _min_5m_carbimpact_ by hand: the SMB setting is a separate one, with its own default of **8**. You find it in [Settings → Absorption settings](#Preferences-min_5m_carbimpact).

## 闭环（Loop）

这个模块无法禁用，因为它是 **AAPS** 的核心部分。

![配置 > 闭环](../images/v4/Configuration/configuration_loop.png)

## 约束条件

![配置 > 约束条件](../images/v4/Configuration/configuration_constraints.png)

### 目标

**AAPS** 有一个学习计划（一系列目标），您必须一步一步完成。这将引导您安全地设置闭环系统。

更多信息请参阅 [完成目标](../SettingUpAaps/CompletingTheObjectives.md) 页面。

## 通讯

在这个类别中（在 **AAPS** v3 中叫做 **同步**），您可以选择是否把数据发送出去，以及让 **AAPS** 把数据发送到哪里。

![配置 > 通讯](../images/v4/Configuration/configuration_communication.png)

向下滚动可查看列表的其余部分：

![配置 > 通讯（续）](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

可以用作 [报告服务器](../SettingUpAaps/SettingUpTheReportingServer.md)，和/或用于 [远程监控](../RemoteFeatures/RemoteMonitoring.md)、[远程控制](../RemoteFeatures/RemoteControl.md)。

要设置 NSClientV3 同步，请参阅 [与报告服务器同步](#SetupWizard-synchronization-with-the-reporting-server-and-more)。

### Tidepool

可以用作 [报告服务器](../SettingUpAaps/SettingUpTheReportingServer.md)。

请参阅 [Tidepool](../SettingUpAaps/Tidepool.md)。

### xDrip

用于把血糖值和治疗等数据 **发送** 到同一部手机上的 xDrip+。它的设置中还有 **发送状态至 xDrip+**，这是一条包含 IOB 和 COB 的状态行，xDrip+ 和一些手表配套应用会显示它。

### 开源人类项目（Open Humans）

请参阅 [Open Humans 数据上传器](../SupportingAaps/OpenHumans.md)。

(Config-Builder-wear)=
### 手表
用 Wear OS 手表监控和控制 **AAPS**。手表的设置方法在 [Wear OS 智能手表](../WearOS/WearOsSmartwatch.md) 中说明。启用插件后，请在 [设置 > 手表](#preferences-wear) 中选择它的选项。手表的使用方法在 [通过您的 Wear OS 智能手表操作 AAPS](../RemoteFeatures/RemoteControlWearOS.md) 中说明。

(external-companion-apps)=
### 外部配套应用

在手机上广播 **AAPS** 的状态数据，让手机上安装的其他应用可以显示这些数据，例如手表或小部件配套应用。广播内容包括血糖和趋势、IOB、COB、基础率和临时基础率、配置文件名称、闭环状态、手机和泵的电池、储药器余量以及大剂量进度。只有当您使用的配套应用需要这些数据时才启用它。

已知会读取这个广播的应用有 [WatchDrip+](https://bigdigital.home.blog/)（小米和 Amazfit 手表）、[GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler)（Wear OS 小工具和小部件，以及通过 GlucoDataAuto 支持 Android Auto）和 G-Watch 应用。它们的设置方法在 [智能手表和 AAPS](#watches-external-companion-apps) 中说明。其中一些应用还会使用上面 **xDrip** 插件中的 **发送状态至 xDrip+**，来显示包含 IOB 和 COB 的状态行。

在较早的版本中，这个插件叫做 **Samsung Tizen**，因为它最初是为 [用于 Samsung Tizen 手表的 G-Watch 应用](#Watchfaces-tizen) 开发的。

### Garmin（佳明）

连接到Garmin设备（Fenix、Edge...）
## 治疗动作（Treatments）
打开 **菜单**（☰），选择 [治疗历史](#aaps-screens-treatments)，查看已记录的治疗。如果您想编辑或删除某个条目（例如您吃的碳水化合物比预期的少），请选择“删除”，然后在底部导航栏中通过 **治疗 → 碳水化合物** 输入新的数值（必要时修改时间）（请参阅 [碳水化合物](#screens-bolus-carbs)）。

## 常规

在 **AAPS** 4 中，**配置** 的 **一般** 类别只列出 **Autotune**。下面介绍的其他功能始终可用，不再需要在这里启用；每一段都会说明在哪里找到它们。

![配置 > 一般](../images/v4/Configuration/configuration_general.png)

### 概览

**AAPS** 的 [主界面](#AapsScreens-the-homescreen) 不再是插件，在 **配置** 中也没有自己的设置。以前在这里的选项现在在 **设置**（齿轮图标）中：[在对话框中显示备注](#Preferences-show-notes-field-in-treatments-dialogs)、[状态指示灯](#Preferences-status-lights)，以及大剂量向导使用的 [大剂量百分比](#Preferences-deliver-this-part-of-bolus-wizard-result)。 **AAPS** 3.x 的超级大剂量选项在 **AAPS** 4 中 [不再作为设置提供](#Preferences-advanced-settings-overview)。

(Config-Builder-actions)=
### 手动操作

**AAPS** 3.x 的“手动操作”标签页已经不存在了。它的按钮现在在 **管理** 面板中，请参阅 [“手动操作”标签页去哪里了？](#screens-action-tab)。

### 自动化

**管理 → 自动化** 让您管理您的 [自动化](../DailyLifeWithAaps/Automations.md)，从 [目标 10](#objectives-objective10) 开始可用。

(Config-Builder-sms-communicator)=
### SMS短信通讯器
允许远程照护者通过短信控制 **AAPS** 的部分功能，更多设置信息请参阅 [短信指令](../RemoteFeatures/SMSCommands.md)。

### 食物
**管理 → 食物** 显示 Nightscout 食物数据库中定义的食物预设，更多设置信息请参阅 [Nightscout Readme](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods)。

注意：这些条目不能在 **AAPS** 计算器中使用。（仅供查看）

(Config-Builder-autotune)=
### Autotune

您可以启用 Autotune，请参阅 [这里](../AdvancedOptions/Autotune.md)。

### 维护

打开 **菜单**（☰），选择 **维护**，可以导出 / 导入设置和管理日志文件。

![维护界面，日志文件](../images/screens/maintenance.png)

![维护界面，文件管理](../images/screens/maintenance_2.png)

![维护界面，数据库管理](../images/screens/maintenance_3.png)

### 配置生成器

现在叫做 **配置**：就是本页。