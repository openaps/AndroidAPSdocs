# 闭环常见问题（FAQ）

如何向 FAQ 添加问题：请按照这些[说明](../SupportingAaps/HowToEditTheDocs.md)操作

## 常规

### 我可以直接下载AAPS的安装文件吗？

无法直接下载。没有可下载的AAPS apk文件。你必须自己[构建](../SettingUpAaps/BuildingAaps.md)它。原因如下：

AAPS用于控制您的泵并输注胰岛素。根据欧洲现行的规定，所有被归类为IIa类或IIb类的系统都是医疗器械，需要获得监管机构的批准（即CE标志），而这需要经过各种研究和审核批准。发布未经监管认可的设备是违法行为。全球其他地区也有类似的规定。

这项规定不仅仅限于销售（以此获利），而是适用于任何发布行为（包括免费赠送）。自行构建医疗设备是合规使用本APP的唯一方式。

这就是不能直接提供APK文件的原因。

(FAQ-how-to-begin)=

### 如何开始？

请从[准备开始使用AAPS](../Getting-Started/PreparingForAaps.md)开始：该页面会更详细地带您了解下面的所有内容。

首先，您需要**获取可闭环的硬件组件**：

* 一台[受支持的胰岛素泵](../Getting-Started/CompatiblePumps.md)， 
* 一部[安卓智能手机](../Getting-Started/Phones.md)（AAPS不支持Apple iOS系统——您可查阅[iOS Loop](https://loopkit.github.io/loopdocs/)方案）
* 一个[持续葡萄糖监测系统（动态，CGM）](../Getting-Started/CompatiblesCgms.md) 

其次，您需要**配置以下软件组件**：[AAPS系统](../SettingUpAaps/BuildingAaps.md)、[持续/闪速血糖监测数据源](../Getting-Started/CompatiblesCgms.md)以及[报告服务器](../SettingUpAaps/SettingUpTheReportingServer.md)。

第三，您需要学习并**理解OpenAPS参考设计，以核验您的治疗参数**。闭环治疗的基本原则是确保您的[基础率和碳水系数](../SettingUpAaps/YourAapsProfile.md)准确无误。所有建议均基于您的基础率需求已得到满足这一前提，若观测到血糖波峰或波谷，应视为其他因素（如运动、压力等）所致，因此仅需进行一次性调整。闭环系统为保障安全所能进行的调整存在严格限制（参见[OpenAPS参考设计](https://openaps.org/reference-design/)中允许的最大临时基础率），这意味着您不应将有限的剂量调整额度浪费在纠正错误的基础率上。例如，若您经常在临近用餐时出现低血糖而需要临时调低基础率，则很可能需要重新调整您的基础率设置。您可以使用[Autotune](#autotune-how-autotune-calculates-adjustments)分析大量数据，从而判断是否需要调整基础率和/或胰岛素敏感系数（ISF）以及如何调整，同时判断是否需要修改碳水系数（IC）。或者，您也可以采用[传统方法](https://integrateddiabetes.com/basal-testing/)测试和设置基础代谢率。

### 闭环有哪些实际应用要点？

#### 密码保护

如果您不希望设置被轻易更改，可以使用密码、PIN 码或手机的生物识别验证（指纹、面部）来保护它们。打开**设置** > **保护** > **设置保护**，然后选择保护类型。在同一位置，您还可以保护整个应用，或只保护大剂量。详情请参阅[设置保护](#Preferences-settings-protection)。

#### Android Wear智能手表

如果您使用 AAPS 手表应用输注大剂量或更改设置，每个请求都必须在手表上确认：发送请求后，手表会显示一个摘要和**确认**按钮。请参阅[通过 Wear OS 手表远程控制](../RemoteFeatures/RemoteControlWearOS.md)。

(FAQ-disconnect-pump)=

#### 断开泵连接

若因淋浴、沐浴、游泳、运动或其他活动需摘除胰岛素泵，必须告知 AAPS 系统停止输注，以保持活性胰岛素（IOB）计算准确。

可以通过 AAPS 主界面上的[闭环图标](#AapsScreens-loop-status)断开泵连接：点击该图标，选择**断开泵连接**以及您需要的时长。如果活动时间比计划的长，请再次点击该图标并选择新的时长：不需要先重新连接泵。关于如何在长时间断开时避免胰岛素不足，请参阅[淋浴或活动时断开泵连接](#pumps-cannulas-disconnecting)。

#### 建议不仅基于单次CGM读数

出于安全考虑，系统建议并非基于单次CGM读数，而是基于平均变化率（delta）。因此，如果缺失了一些读数，在数据恢复后，AAPS 可能需要一段时间才能重新开始闭环。

#### 进一步阅读

有几个博客提供了很好的建议，可以帮助您了解闭环的实际使用。其中一些已不再在线：下面标有“存档副本”的链接会打开 Internet Archive 上保存的副本。

    * [精细调整设置](https://web.archive.org/web/20171029031305/http://seemycgm.com/2017/10/29/fine-tuning-settings/) See my CGM（存档副本）
    * [为什么 DIA 很重要](https://web.archive.org/web/20231130035027/http://seemycgm.com/2017/08/09/why-dia-matters/) See my CGM（存档副本）
    * [限制餐后血糖峰值](https://diyps.org/2016/07/11/picture-this-how-to-do-eating-soon-mode/) #DIYPS
    * [激素与 Autosens](https://web.archive.org/web/20170902081839/http://seemycgm.com/2017/06/06/hormones-2/) See my CGM（存档副本）
    

(what-emergency-equipment-is-recommended-to-take-with-me)= (FAQ-emergency-equipment)=

### 推荐携带的急救设备有哪些？

你必须和其他所有使用胰岛素泵治疗的1型糖尿病患者一样，随身携带相同的应急装备。在使用AAPS闭环系统时，强烈建议随身或在附近备有以下额外设备：

* 备用电源及充电线（用于智能手机、智能手表，以及蓝牙血糖仪/Link设备等需充电配件）
* 胰岛素泵电池
* 能够访问您在手机上和云端（例如 Google Drive、Dropbox）的备份，以便在另一部手机上重新设置 AAPS（请参阅[创建和恢复备份](../Maintenance/ExportImportSettings.md)）： 
  * AAPS 以及您使用的其他应用（例如 xDrip、Juggluco、BYODA）的当前[apk](../SettingUpAaps/BuildingAaps.md)。
  * 您的密钥库（keystore）文件（构建 apk 时生成）及其密码，
  * AAPS 和其他应用最新的设置导出文件，
  * your **AAPS** master password: you cannot import the settings file without it. If you forgot it, see [How to reset the master password?](#FAQ-reset-master-password)

(FAQ-organize-backups)=

#### 如何整理我的备份？

请经常导出设置：每次更换 Pod 或储药器后、修改配置文件后、完成一个学习目标后、更换泵时……即使没有任何变化，也请每月导出一次。保留多份旧的导出文件。

**AAPS** 可以为您完成这项工作：它可以自动导出设置（例如在每次更换 Pod 后通过[自动化](#ExportImportSettings-Automating-Settings-Export)导出），并将导出文件直接保存到云文件夹（Google Drive）。请参阅[创建和恢复备份](../Maintenance/ExportImportSettings.md)。

### 如何安全牢固地附着CGM/FGM？

你可以用胶带粘起来。市场上有多种针对常见CGM系统的预穿孔"加固贴片"可供选择（可通过Google、eBay或Amazon搜索购买）。部分闭环系统使用者会选用更经济的标准肌效贴或RockTape品牌产品。

您可以将它固定住。您还可以购买通过绑带固定CGM/FGM传感器的上臂护套（可通过Google、eBay或Amazon搜索选购）。

## APS算法

### 为什么 OpenAPS AMA 显示“dia: 3”，而我的配置文件中设置的 DIA 不同？

在**配置** > **APS** 中选择 **OpenAPS AMA** 后，**打开插件**会显示发送给算法的数据。在其**配置文件**部分，`dia` 始终为 3.0 或更小：

![OpenAPS AMA 插件界面，配置文件数据中显示 dia 3.0](../images/screens/openaps_ama_plugin.png)

在AMA算法中，DIA实际上并不表示"胰岛素作用时长"。这是一个参数，过去曾与DIA相关联。现在，它表示"应在多长时间内完成校正"。该参数与活性胰岛素（IOB）的计算完全无关。在OpenAPS的SMB模式中，此参数已不再需要。

## 其他设置

### Nightscout设置

(FAQ-nsclient-blocked)=

#### AAPSClient（或 AAPS）不上传数据：“被……阻止”。我能做些什么？

NSClient 状态会显示没有发送数据的原因：

* **被连接选项阻止**：连接设置不允许当前的连接。例如，您正在使用蜂窝数据，但只允许使用 Wi-Fi；或者您没有连接到允许的 Wi-Fi 网络（SSID）之一。
* **被充电选项阻止**：连接设置只允许在手机充电时（或只在使用电池时）同步，而当前不是这种情况。
* **无网络连接**：手机没有互联网连接。

请检查[NSClient 连接设置](#Preferences-nsclient)：**使用蜂窝数据**、**使用漫游功能**、**使用 WiFi**、**Wi-Fi SSID**、**使用电池时同步**和**充电时同步**。

### CGM设置

(FAQ-advanced-filtering)=

#### 为什么 AAPS 显示“由于当前血糖来源不支持高级筛选，已禁用始终启用 SMB 和碳水后启用 SMB”？

**始终启用 SMB**和**在输入碳水化合物后启用SMB**只能与[可信的血糖数据来源](#GettingStarted-TrustedBGSource)一起使用：即能够告诉 **AAPS** 读数来自哪个传感器的传感器和 CGM 应用。如果使用其他血糖来源，**AAPS** 会关闭这两个选项并显示此消息。请查看可信来源列表；如果您的传感器在列表中，请确保您使用的是列表中为它列出的某个 CGM 应用。另请参阅[平滑血糖数据](../CompatibleCgms/SmoothingBloodGlucoseData.md)。

### 胰岛素泵

#### 电池

闭环可能会比正常使用更快地耗尽泵电池，因为系统通过蓝牙进行的通讯远多于手动操作的用户。建议在电池电量剩余25%时更换，因电量过低会导致通讯稳定性下降。您可以通过在Nightscout网站中设置PUMP_WARN_BATT_P参数来启用胰岛素泵电池低电量预警警报。增加电池寿命的技巧包括：

* 缩短LCD屏幕持续亮屏时间（需在胰岛素泵设置菜单内调整）
* 请通过胰岛素泵设置菜单缩短背光持续时间
* 请将胰岛素泵的通知设置从震动模式调整为蜂鸣提示（需在泵体设置菜单内操作）。
* 请仅通过胰岛素泵按键执行重新加载操作，所有历史数据、电池电量和储药器余量均需通过AAPS查看。
* 为节省电量或释放手机内存，有的手机会频繁关闭AAPS应用。每次启动时，AAPS都会重新初始化并与胰岛素泵建立蓝牙连接，同时重新读取当前基础率及大剂量历史记录。这会消耗电量。要查看是否发生了这种情况，请在 NSClient 的**高级设置**中启用**记录应用启动事件**：每次 AAPS 重新启动时，Nightscout 都会收到一个事件，这样很容易追踪问题。为减少这种情况，请关闭 AAPS 的电池优化，使手机不再关闭它：请参阅下面的[电池节能](#FAQ-battery-savings)。
* 使用酒精棉片清洁电池触点，确保去除所有出厂残留的蜡质/油脂。
* 对于[Dana R/RS 泵](../CompatiblePumps/DanaRS-Insulin-Pump.md)，启动过程会有意让电池通过大电流，以打破钝化膜（钝化膜可防止存放期间的电量损失），但并不总能 100% 打破它。请反复取出并重新插入电池2-3次，直至屏幕显示100%电量；或使用电池钥匙在安装前瞬间短接电池两极（接触时间不超过0.5秒）。
* 另请参阅针对[特定电池类型](#Accu-Chek-Combo-Tips-for-Basic-usage-battery-type-and-causes-of-short-battery-life)的更多使用技巧。

#### 更换储药器与输注管路

储药器必须直接在泵上更换，然后在 **AAPS** 中记录这次更换。请按照分步的[更换泵储药器和输注导管指南](#pumps-cannulas-changing-reservoir-and-cannula)操作。

### 壁纸

您可以在[手机页面](#Phones-phone-wallpaper)上找到适用于您手机的AAPS壁纸。

### 日常使用

下面的许多情况都可以预先设置为一个[情景](#scenes)：一种预设，只需点击一次即可切换配置文件、临时目标和其他设置。 **AAPS** 提供现成的模板，例如*运动*、*睡眠*、*饮酒*或*沐浴*。

#### 卫生

(what-to-do-when-taking-a-shower-or-bath)=

##### 淋浴或泡澡时需要注意什么？​

您可以在淋浴或洗澡时取下泵。在这短时间内，您可能不需要它，但您应告知 AAPS 您已断开连接，以便 IOB 计算正确无误。请参阅[上面的说明](#FAQ-disconnect-pump)。*沐浴*[情景](#scenes)模板可以为您完成这项工作。

#### 工作

根据您的工作，您可以选择在工作日使用不同的胰岛素系数。作为闭环用户，您应该考虑为典型的工作日使用[配置文件切换](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)。例如，如果您的工作强度较低（如坐在办公桌前），您可以切换到高于 100% 的配置；如果您整天活动且站立，则可以切换到低于 100% 的配置。 You could also consider a high or low temporary target or a [time shift of your profile](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) when working much earlier or later than regular, or if you work different shifts. 您也可以创建第二个配置文件（例如“家”和“工作日”），每天切换到您实际需要的配置文件，或将您的工作日设置保存为一个[情景](#scenes)。

### 休闲活动

(FAQ-sports)=

#### 运动

您需要重新调整闭环前的旧运动习惯。如果您像以前一样简单地摄入一份或多份运动碳水，闭环系统会识别并相应地进行校正。

因此，你的体内会有更多碳水化合物储备，但同时闭环系统会进行抵消并释放胰岛素。

使用闭环时，您可以尝试以下步骤：

* Make a [profile switch](#ProfileSwitch-change-percentage) below 100%: tap the profile name on the main screen, tap the round **▶** button, then set **Percentage** and **Duration**.
* 将[活动临时目标](#TempTargets-activity-temp-target)设置为高于你的标准目标。当百分比低于 100% 并设置了持续时间时，同一个**激活**界面会提供一个**临时目标 / 活动**开关，可以同时启动两者。
* 如果使用SMB，请确保禁用["在高临时目标时启用SMB"](#Open-APS-features-enable-smb-with-high-temp-targets)和["始终启用SMB"](#Open-APS-features-enable-smb-always)选项。

这些设置的前后处理非常重要。请在运动前及时进行调整，并考虑肌肉充血的影响。

*运动*和*运动后夜晚*[情景](#scenes)模板包含这些设置，因此您只需点击一次即可启动它们。如果您经常在同一时间运动（例如在健身房上课），可以考虑使用[自动化](../DailyLifeWithAaps/Automations.md)来启动配置文件切换和临时目标，或启动情景。基于位置的自动化也是一种选择，但会使预处理变得更加困难。

配置文件切换的百分比、活动临时目标值以及最佳调整时间都是因人而异的。如果您在寻找适合自己的数值，请从安全范围开始（先使用较低百分比和较高临时目标）。

#### 性生活

您可以摘除胰岛素泵以获得"自由"，但应告知AAPS以确保活性胰岛素(IOB)计算准确。请参阅[上面的说明](#FAQ-disconnect-pump)。

#### 饮酒

在闭环模式下饮酒存在风险，因为算法无法准确预测酒精对血糖的影响。您需要通过AAPS的以下功能来探索适合自己的处理方法：

* 停用闭环模式并手动控制糖尿病，或
* setting high temp targets and deactivating UAM to avoid the loop increasing IOB due to an unannounced meal or
* 进行[配置文件切换](#ProfileSwitch-change-percentage)，使百分比明显低于 100% 

*饮酒*[情景](#scenes)模板是一个起点，您可以根据自己的方法进行调整。

饮酒时，您必须始终关注连续血糖监测仪(CGM)，以便通过摄入碳水化合物来手动预防低血糖。

#### 睡眠

##### 如何在夜间闭环，同时避免移动网络和 Wi-Fi 辐射？

许多用户会在夜间将手机切换至飞行模式。如果您希望在睡眠时闭环继续为您提供支持，请按以下步骤操作（只有当您的 CGM 应用与 AAPS 在同一部手机上运行时才有效，例如 xDrip、Juggluco 或 BYODA；如果您通过 Nightscout 获取血糖读数，则此方法“无效”）：

1. 将您的手机设置为飞行模式。
2. 等待直至飞行模式生效。
3. 打开蓝牙。

您现在既无法接听电话，也无法连接互联网。但闭环仍在运行。

有些人发现，手机处于飞行模式时，本地广播会出现问题（AAPS 收不到 xDrip 的血糖值）。在 xDrip 中，进入设置 > 应用间设置 > 识别接收器，并输入 `info.nightscout.androidaps`。

![xDrip 基本应用间设置中的识别接收器](../images/xDrip_InterApp_NS.png)

如果您希望夜间使用不同的设置（例如更高的目标），*睡眠*[情景](#scenes)模板是一个很好的起点。

#### 旅行

##### 如何应对时区变化？

使用 Dana R 和 Dana R Korean 无需进行任何操作。其他泵的更多详情，请参阅[跨时区旅行](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md)页面。

### 医疗话题

#### 住院

如果您想与临床医生分享有关AAPS和DIY闭环系统的一些信息，可以打印[AAPS临床医生指南](../UsefulLinks/ClinicianGuideToAaps.md)。

#### 内分泌科医生的医疗预约

##### 报告

您可以选择展示您的Nightscout报告(https://YOUR-NS-SITE.com/report)，或者查看[Nightscout Reporter](https://nightscout-reporter.zreptil.de/)。

## Discord上的常见问题及其解答...

### 我的问题不在此列。

请参阅[在哪里获得帮助](../GettingHelp/WhereCanIGetHelp.md)。如果您自己找到了解决方法，**请提醒我们把它加入这个列表！**

### 构建和安装

(FAQ-build-errors)=

#### 我在构建应用程序时遇到问题和错误。

请查看与您构建 **AAPS** 的方式对应的故障排除页面（请参阅[构建 AAPS](../SettingUpAaps/BuildingAaps.md)）：

* 使用浏览器构建：[浏览器构建：故障排除](#aaps-ci-troubleshooting)，
* 使用 Android Studio 构建：[Android Studio 故障排除](../GettingHelp/TroubleshootingAndroidStudio.md)。

(FAQ-build-error-file-name-too-long)=

#### 构建错误：文件名太长

使用 Android Studio 构建时可能出现此错误：构建停止，并显示文件名太长的错误。可能的解决方法： 将源代码移动到更靠近驱动器根目录的文件夹中（例如“C:\src\AndroidAPS”）。

在Android Studio中： 请确保在打开项目并从GitHub拉取代码后，"Gradle"已完成同步和索引工作。在重新构建项目之前执行 Build->Clean Project。执行 文件→使缓存无效并重启Android Studio。

(FAQ-running-dev-version)=

#### 警告：正在运行开发版本。闭环已禁用。

当您在未启用工程模式的情况下运行开发（dev）版本时，**AAPS** 会显示此消息：在开发版本中，闭环只能在工程模式下工作。

开发版本用于测试，不适合实际闭环使用：继续之前，请阅读[开发分支](../AdvancedOptions/DevBranch.md)。

要开启工程模式：

1. 在 AAPS 目录（您在设置向导中选择的文件夹）的 `extra` 子文件夹中（通常为 `AAPS/extra`）放置一个名为 `engineering_mode` 的文件。任何文件都可以，只要命名正确。
2. 重新启动 **AAPS**，使其找到该文件。

提示：复制一份现有的日志文件，并将其重命名为"engineering_mode"（注意：不要有文件扩展名！）。

### 目标

#### 我被卡在一个目标上，需要帮助。

请先阅读[完成目标](../SettingUpAaps/CompletingTheObjectives.md)。如果仍然卡住，请截取问题和答案的屏幕截图，并发布到 Discord 的 AAPS 频道。别忘了说明您选择的选项（或未选择的）以及原因。您会得到提示和帮助，但您需要自己找到答案。

### 设置、密码和备份

(FAQ-reset-master-password)=

#### 如何重置主密码？

如果您忘记了主密码，可以将其重置为泵的序列号：

1. 在 AAPS 目录的 `extra` 子文件夹（通常为 `AAPS/extra`）中创建一个名为 `PasswordReset` 的空文件（没有文件扩展名）。
2. 重新启动 **AAPS**。泵必须处于连接状态：**AAPS** 会显示“正在等待泵…”，并需要在 30 秒内读取泵的序列号。
  
  To restart, quit **AAPS** with **menu** (☰) > **Exit**, then open it again. **AAPS** only looks for the file when it starts from scratch. Closing the screen or swiping the app away is not enough, because **AAPS** keeps running in the background. If "Waiting for pump…" does not appear, use **Force stop** in the Android **App info** of **AAPS**, or restart your phone. Installing your current **AAPS** apk again over the installed app also works: it keeps your settings.

3. **AAPS** 显示“密码已设置！”：您的主密码现在是您的**泵序列号**。 `PasswordReset` 文件会被自动删除。

4. 打开**设置** > **保护** > **主密码**，并设置新密码。

如果没有及时连接到泵，则不会有任何更改：请检查泵连接后重试。

此操作只会重置主密码。设置密码、应用密码、大剂量密码或 PIN 码不会被重置，但您始终可以使用主密码代替它们。

    {admonition} 旧的设置文件
    :class: warning
    使用旧主密码导出的设置文件只能用该旧密码导入。

(FAQ-where-are-settings-files)=

#### 在哪里可以找到设置文件？

设置文件存储在您在[设置向导](#SetupWizard-StoragePermission)中选择的 AAPS 目录的 `preferences` 子文件夹中（例如 `/internal storage/AAPS/preferences`）。如果您设置了云文件夹（Google Drive），导出文件也可以保存在那里。请参阅[创建和恢复备份](../Maintenance/ExportImportSettings.md)。

警告：请务必保管好您的密码，否则将无法导入加密的设置文件！

(FAQ-import-settings-earlier-versions)=

#### 如何将早期版本 AAPS 的设置导入 AAPS v3 或 v4？

您只能（在 AAPS v3 或 v4 中）导入使用 AAPS v2.8x 或更高版本导出的设置。如果您使用的 AAPS 版本早于 v2.8x，或者您需要使用早于 v2.8x 的设置导出文件，则需要先安装 AAPS v2.8。在 v2.8 中导入 v2.x 的旧设置。确认一切正常后，从 v2.8 导出设置。然后安装当前的 AAPS 版本，并在其中导入 v2.8 的设置。

如果您使用同一个密钥构建旧版本和新版本，甚至不需要导入设置。您可以直接将新版本安装在旧版本之上。

添加了一些新的目标。您需要验证它们。

(FAQ-delete-treatments)=

#### 在哪里可以删除治疗记录？

打开**菜单**（☰），然后选择**治疗历史**。长按一个条目将其选中，需要时再点击更多条目，然后点击**垃圾桶**图标并确认。请参阅[治疗历史](#aaps-screens-treatments)。

### 手机和连接问题

(FAQ-aaps-stops)=

#### AAPS每天大约在同一时间停止运行。

* 在某些手机上，Google Play 保护机制可能会在每天早上关闭 **AAPS**。如果出现这种情况，请进入 Google Play 选项，并停用**Google Play 保护机制**。
* 检查“清理”应用程序（例如 CCleaner 等）并卸载它们。
* 关闭 **AAPS** 的所有电池优化（请参阅下面的[电池节能](#FAQ-battery-savings)）。

(FAQ-battery-savings)=

#### 如何配置电池节能设置？

当您不使用手机时，手机可能会暂停 **AAPS** 及相关应用（CGM 应用、蓝牙）。这时 **AAPS** 无法工作，与传感器和泵（或 RileyLink）的蓝牙连接也可能被关闭，从而导致“泵无法连接”警报和通讯错误。

请关闭 **AAPS**、您的 CGM 应用（例如 xDrip）和蓝牙系统应用的电池优化。具体方法取决于手机的品牌、型号和 Android 版本：

* Pixel、Samsung 和 Huawei 手机请参阅[电池优化](#generaltroubleshooting-android-related-issues)，
* 在 **AAPS** 中，打开**菜单**（☰）> **关于**，然后点击**不要关闭我的应用？**；其他品牌请访问 [Don't kill my app](https://dontkillmyapp.com/)。

如果您不确定是否是电池节能导致了问题，可以暂时关闭手机上的所有电池节能功能：电池会耗电更快，但您很快就能看出问题是否消失。

(FAQ-pump-unreachable-alerts)=

#### 胰岛素泵无法连接警报每天或夜间多次出现。

您的手机可能正在暂停 **AAPS** 甚至蓝牙，导致它与泵或 RileyLink 失去连接（请参阅上面的[电池节能](#FAQ-battery-savings)）。

您也可以更改发出警报的时间：点击主界面右上角的**设置**（齿轮）图标，然后选择**本地警报** > **泵无法连接阈值**（30 至 300 分钟）。请查看您的泵的页面：有些页面会推荐一个值，例如 [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) 为 120 分钟。

(FAQ-link-unresponsive)=

#### 我的 Link/泵/Pod 无响应（RL/OL/EmaLink…）

With some phones, there are Bluetooth disconnects from the Links (RL/OL/EmaLink).

Some also have non responsive Links (AAPS says that they are connected but the Links can't reach or command the pump).

请先尝试泵界面上的**重置 RileyLink**按钮（请参阅您的泵的页面：[Medtronic](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump)、[Omnipod Eros](#OmnipodEros-reset-rileylink-config-notes)）。如果这样没有帮助，让所有这些部件一起正常工作的最简单方法是：

1. 关闭 Link 的电源。
2. 退出 **AAPS**（**菜单**（☰）> **退出**）。
3. 长按 **AAPS** 图标，打开 Android 的**应用信息**，点击**强行停止**，然后点击**存储** > **清除缓存**（切勿清除存储空间/数据！）。
4. 极少数手机可能需要在这一步重启。您可以尝试不重启。
5. 打开 Link 的电源。
6. 启动 **AAPS**。
7. 在泵界面上，点击**配对 RileyLink**，然后再次选择您的 Link。

### 远程控制

(FAQ-aapsclient)=

#### 配置和使用AAPSClient远程应用程序

**AAPSClient** 是一个独立的应用，让照护者可以远程关注和控制 **AAPS**。从 **AAPS** v4 开始，要通过 AAPSClient 控制 **AAPS**，需要在两个应用之间进行一次性配对。请参阅：

* [AAPSClient 应用](#aapsclient-app)：安装、首次启动和配对，
* [主机 ↔ 客户端控制](#client-master-control)：可以控制哪些内容，以及配对如何进行，
* [智能手表上的 AAPSClient](#remotecontrol-smartwatches)。

(FAQ-hardened-mode)=

#### 我在 Nightscout 网站上输入的治疗没有被执行

这是[强化模式](#client-master-control-hardened-mode)。当客户端控制开启时（在简单模式下始终如此），**AAPS** 只接受已配对客户端的更改，不接受来自 Nightscout 网站或其他应用的更改。请改为在已配对的 **AAPSClient** 上输入。

### 警报和警告

#### 我看到红色警告标记（红色三角形）/ AAPS 无法启用闭环 / 闭环一直处于 LGS / 我看到过黄色三角形

血糖来源快捷方式上的红色警告标记是 AAPS 的一项安全功能。完整说明请参阅[血糖警告标志](#aaps-screens-bg-warning-sign)。

底部栏中血糖来源快捷方式上的红色警告标记（旧版本中的红色三角形）表示您有重复的血糖值，AAPS 无法准确计算增量。闭环会被切换到**低血糖暂停**模式：它仍会减少或暂停您的基础率，以防止低血糖，但不会给予矫正胰岛素。您需要将每个重复的值删除一个，才能清除此警告。点击该快捷方式，打开您的[血糖来源界面](#aaps-screens-bg-source)：重复的值会以红色突出显示。长按您要删除的一行，在每组重复的行中勾选一行，然后点击垃圾桶图标。如果存在过多重复血糖值，您可能需要重置AAPS数据库。 In this case, you'll also lose stats, IOB, COB, selected profile.

警告消失后，AAPS 不会自行回到**闭环**。点击主界面上的闭环图标，然后再次选择**闭环**。

问题可能源于：xDrip和/或Nightscout(NS)的血糖数据回填功能。

旧版本中的黄色三角形表示各次血糖读数之间的间隔不稳定（没有每 5 分钟定时收到血糖值，或缺少血糖值），这经常发生在使用 Libre 或更换 G6 发射器之后。 **AAPS** 4 不再显示它：它会在后台重新计算这些值，闭环可以正常工作。

### Omnipod DASH

(FAQ-move-dash-pod)=

#### 我可以将正在使用的 DASH Pod 转移到另一部手机吗？

Pod 状态包含在导出的设置中，因此可以在转移前导出设置，然后在另一部手机上导入，从而将正在使用的 Pod 转移到另一部手机。这不是官方支持的操作，并且有丢失 Pod 的风险：如果可能，请在您的 Pod 即将到期时尝试。

请先阅读以下部分：

* [Export and import settings](#omnipod-dash-export-import) on the Omnipod DASH page, and [Tubeless pumps](#ExportImportSettings-tubeless-pumps): on the new phone, tick **Also replace pump settings** and use a file exported while wearing your current Pod,
* [丢弃 Pod](#omnipod-dash-discard-pod)，用于之后从旧手机中移除 Pod。 Keep the old phone in airplane mode until the Pod is discarded, so that the two phones never talk to the Pod at the same time.