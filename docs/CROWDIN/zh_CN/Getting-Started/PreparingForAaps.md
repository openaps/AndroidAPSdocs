# 准备开始使用AAPS

欢迎使用本文档。本文档旨在为准备设置并开始使用安卓人工胰腺系统（**AAPS**）的用户提供指导。

## 在文档中查找信息

您可以在[此处](../index.md)找到文档的**索引**和结构说明，也可以通过点击文档左上角**AAPS**图标来访问。该索引页面提供各版块功能的概览，您还可以使用本页左侧的标题来浏览文档。最后，在**AAPS**符号的正下方，有一个实用的搜索功能。

我们的目标是让您能够轻松了解**AAPS**的功能和局限性。在投入时间阅读文档后发现，您可能没有兼容的胰岛素泵或连续血糖监测（CGM）设备，或者**AAPS**提供的功能与您的期望不同，这可能会让您感到失望。

在实时使用**AAPS**时，**AAPS**文档中的许多与体验相关的细节会更有意义。就像仅仅通过阅读规则很难学会一项运动一样，学习如何安全操作**AAPS**的基础规则，并在开始使用**AAPS**时学习如何最好地应用这些规则，需要两者的结合。

(preparing-safety-first)=

## 安全第一
“能力越大，责任越大…”

### 技术安全
**AAPS**拥有一系列广泛的安全特性。这些限制条件是通过分阶段完成一系列的[目标](../SettingUpAaps/CompletingTheObjectives.md)逐步解除的，这些目标涉及测试特定参数和回答选择题。随着**AAPS**的各个目标成功完成，其功能也会逐步解锁。这个过程允许用户分阶段从开环安全过渡到闭环，同时学习**AAPS**的不同功能。

[目标](../SettingUpAaps/CompletingTheObjectives.md)旨在为用户提供最佳的**AAPS**入门体验，在设计时考虑了**AAPS**开发者观察到的新用户常见的错误和普遍趋势。错误可能会发生，因为初学者缺乏经验且过于急切地想要开始使用**AAPS**, 或者忽略了关键点。[目标（Objectives）](../SettingUpAaps/CompletingTheObjectives.md)旨在尽量减少这些问题。

### 医疗安全
```{admonition} Avoid permanent and painful damage to your eyes and nerves
:class: danger
关于血糖控制的迅速改善和糖化血红蛋白（HbA1c）水平的降低，建议谨慎行事 
```

一个重要的安全考虑是，**对于那些血糖水平已经升高了一段时间的人来说，糖化血红蛋白（HbA1c）的快速降低和血糖控制的改善可能会造成永久性损害**。许多糖尿病患者并不知道这一点，也并非所有临床医生都会告知患者这个问题。

这种损害可能包括**视力丧失和永久性神经病变（疼痛）**。通过更缓慢地降低平均血糖水平，可以避免这种损害发生。如果您目前的 HbA1c 偏高，并准备改用 **AAPS**（或任何其他闭环系统），_请_在开始之前与您的临床团队讨论这一潜在风险，并与他们商定一个时间计划。一开始，您可以在 **AAPS** 中轻松设置较高的血糖目标（目前可以选择的最高目标是 11.1 mmol/L，如有需要，您也可以有意保持一个较弱的配置文件），然后随着时间一个月一个月过去，再逐步降低目标。

#### 在不造成永久性损害的情况下，能多快降低我的糖化血红蛋白（HbA1c）水平？

One retrospective [study](https://pubmed.ncbi.nlm.nih.gov/1464975/) of 76 patients reported that the risk of progression of retinopathy increased by 1.6 times, 2.4 times and 3.8 times if the HbA1c dropped 1%, 2% or 3% respectively over a 6 month period. 他们建议，**“在任何 6 个月期间，糖化血红蛋白（HbA1c）的降低幅度应限制在 2% 以内，以防止视网膜病变的进展……在血糖控制开始时降低过快，可能导致视网膜病变的进展严重或暂时加剧。”**

请注意如果您使用其他 HbA1c 单位（mmol/mol 而不是 %），请点击[此处](https://www.diabetes.co.uk/hba1c-units-converter.html)使用 HbA1c 换算工具。

在另一项包含954名患者的回顾性[评估](https://academic.oup.com/brain/article/138/1/43/337923)中，研究人员注意到：

**“在3个月内，糖化血红蛋白（HbA1c）下降2–3%时，糖尿病患者发生治疗诱发性神经病变的绝对风险为20%；而HbA1c在3个月内下降超过>4%时，糖尿病患者发生治疗诱发性神经病变的绝对风险则超过80%。”**

关于这项工作的[评论](https://academic.oup.com/brain/article/138/1/2/340563)认为，为避免并发症，**目标应该是在 3 个月内将 A1c 降低 <2%。**您可以在[此处](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6587545/pdf/DOM-21-454.pdf)和[此处](https://www.mdpi.com/1999-4923/15/7/1791)阅读有关该主题的其他评论。

人们普遍认为，_新_确诊的 1 型糖尿病患者（他们在确诊时、开始胰岛素治疗前，HbA1c 往往非常高）似乎可以在确诊后立即快速降低 HbA1c，而不会在同等程度上遇到这些风险，因为他们的血糖并没有长期处于升高状态。然而，这仍然是一个需要你与临床医生讨论的问题。

(PreparingForAaps-no-sglt-2-inhibitors)=
### 不要使用SGLT-2抑制剂

```{admonition} NO SGLT-2 inhibitors
:class: danger
SGLT-2抑制剂，也称为格列净类药物，可抑制肾脏对葡萄糖的重吸收。格列净类药物（Gliflozins）能够极大地降低血糖水平，因此，在使用AAPS等闭环系统时，您绝对不能服用它们！这将存在发生酮症酸中毒和/或低血糖的重大风险！将这种药物与降低基础率以增加血糖（BG）的系统结合使用尤其危险。 

In a nutshell:
- **Example 1: risk of Hypo**
>During lunch, you use **AAPS** to bolus based on consuming 45 g of carbs. 问题在于，这些抑制剂会让身体排出一部分碳水化合物，而 AAPS 并不知道这一点。这样，与实际吸收的碳水化合物相比，您体内的胰岛素就太多了，从而导致低血糖。

- **示例 2：酮症酸中毒风险**
>抑制剂在后台排出一部分碳水化合物，使您的血糖下降。 **AAPS** 会自动指示泵减少胰岛素输注，包括基础率。时间长了，您的血糖可能一直低于目标值，直到身体没有足够的背景胰岛素来吸收任何碳水化合物，从而导致酮症酸中毒。通常，1 型糖尿病患者发生酮症酸中毒是因为泵出现故障，这会在手机上触发警报，而且血糖值升高也会引起注意。然而，格列净类药物的危险在于不会有任何 AAPS 警报，因为泵仍在正常工作，血糖也可能仍在目标范围内。

SGLT-2抑制剂的常见商品名包括：Invokana、Farxiga、Jardiance、Glyxambi、Synjardy、Steglatro和Xigduo XR等，还有其他一些品牌。
```


### 使用AAPS进行闭环控制的关键原则

在使用**AAPS**之前，必须理解闭环控制的关键原则和理念。这需要通过投入个人的时间来阅读**AAPS**的文档，并完成旨在为您提供安全有效使用**AAPS**平台的目标来实现。 **AAPS**的文档量可能一开始看起来非常庞大，但请保持耐心并相信这个过程——采用正确的方法，你一定能掌握它！

进步的速度将因人而异，但要知道，完成所有目标通常需要6到9周的时间。许多人会在开始使用 **AAPS** 之前很早就开始构建、安装和设置它。为了辅助这一过程，该系统有一个“虚拟泵”，可以在完成早期目标时使用，这样你就可以在不实际使用它来输注胰岛素的情况下熟悉**AAPS**。下面给出了详细的时间安排。请注意，到 **AAPS** 的目标 7 时，您就已经在使用闭环了；后面的目标会加入 **SMB** 和**自动化**等额外功能，这些功能对一些用户有用，但不是 **AAPS** 核心功能所必需的。

成功使用**AAPS**需要采取积极主动的方法，愿意分析血糖数据，并根据需要灵活调整**AAPS**的设置，以改善你的健康状况。单靠阅读规则几乎不可能学会一项运动，**AAPS**也是如此。

#### 为设置和运行过程中的延迟和小问题做好准备。

在刚开始使用**AAPS**的初步阶段，你可能会遇到一些困难，比如闭环体系中的各个组件之间（以及可能的关注者之间）无法有效通讯，以及在微调你的设置时遇到问题。有些问题只有在日常生活中使用**AAPS**时才能解决，但在Facebook小组和Discord上有大量的帮助资源可供利用。请相应地做好计划，并选择“合适”的时间，比如周末的一个安静的早晨（即不是深夜或你疲惫的时候，也不是在大型会议或旅行之前），来进行故障排除和解决问题。

#### 技术兼容性

**AAPS**仅与特定类型的胰岛素泵、连续血糖监测仪（CGM）和手机兼容，并且某些技术可能在不同国家无法使用。为了避免任何失望或沮丧，请仔细阅读关于[CGM](../Getting-Started/CompatiblesCgms.md)（连续血糖监测仪）、[胰岛素泵](../Getting-Started/CompatiblePumps.md)和[手机](../Getting-Started/Phones.md)的部分。

#### 应用程序构建时间以及进展到完全闭环

The time to build the **AAPS** app depends on your level of expertise and technical ability. 对于没有经验的用户来说，构建**AAPS**通常需要半天到一天的时间（如果得到社区的帮助的话）。随着你经验的积累，构建新版本**AAPS**的过程将会显著加快。

本文档有几个部分专门帮助您完成构建过程：

- [构建（Building）AAPS](../SettingUpAaps/BuildingAaps.md) 一步一步地指导您构建应用并安装到手机上；

- [闭环常见问题（FAQ）](../UsefulLinks/FAQ.md)回答常见问题，并解释最可能出现的错误；以及

- [故障排除](../GettingHelp/GeneralTroubleshooting.md)中心按主题收集了最常见问题的解决方法。

达到闭环需要多长时间因人而异；使用 **AAPS** 达到完全闭环的大致时间安排见[下文](#preparing-how-long-will-it-take)。


#### 密钥库 & 配置设置导出文件

一个“.jks文件”（密钥库）是一个密码加密的文件，它对你自己的**AAPS**副本是唯一的。你的Android手机使用它来确保没有其他人能够在没有密钥库的情况下升级你自己的AAPS副本。简而言之，作为**AAPS**构建的一部分，你应该：

1.  把您的密钥库文件（用于给应用签名的 .jks 文件）保存在安全的地方；

2.  记下你密钥库文件的密码。

保存密钥库的方法取决于您的构建方式：

- **Android Studio（电脑）构建**：密钥库在构建过程中创建，保存位置请参见[生成已签名的 APK](#Building-APK-generate-signed-apk)中的说明。
- **AAPS Builder**：请保留您创建密钥时设置页面提供的备份文件 `aaps-keystore.jks`，以及它的密码和别名（alias）。如果您上传的是自己的密钥库，请保留该文件。
- **使用复刻（fork）的浏览器构建**：请使用专门的 [Export keystore](#ci-keystore-export)（导出密钥库）工作流，把一份副本下载到您的 Google Drive。

这将确保你每次创建**AAPS**的更新版本时，都能使用完全相同的密钥库文件。平均每年需要进行2次**AAPS**更新。

此外，**AAPS**提供了[导出所有配置设置](../Maintenance/ExportImportSettings.md)的功能。这确保了你可以在更换手机、升级/重新安装应用程序时，以最小的干扰安全地恢复你的系统。 

#### 故障排除

如果你有任何不确定的地方，请随时联系AAPS社区——没有问题是愚蠢的！我们鼓励所有不同经验水平的用户提问。由于**AAPS**用户众多，通常问题的回复速度很快。

##### [在AAPS Facebook群组中提问。](https://www.facebook.com/groups/AndroidAPSUsers/)

##### [在AAPS Discord频道中提问。](https://discord.gg/4fQUWHZ4Mw)





#### [Where to go for help](../GettingHelp/WhereCanIGetHelp.md)?

本节旨在为新用户提供资源链接，以便他们能够获得帮助，包括访问由新用户和经验丰富的用户组成的社区支持。这些用户可以帮助解答问题，并解决在使用AAPS时通常会遇到的陷阱或难题。

#### [临床医生部分](../UsefulLinks/ClinicianGuideToAaps.md)

此处为[专为临床医生设计的章节](../UsefulLinks/ClinicianGuideToAaps.md)，旨在帮助其深入了解AAPS（Android人工胰腺系统）及开源人工胰腺技术。在引言部分还提供了[如何与你的临床团队沟通](#introduction-how-can-i-approach-discussing-aaps-with-my-clinical-team)的指导。

## 我们要构建和安装什么？

该图提供了**AAPS**系统的关键组件（包括硬件和软件）的概览：

![preparing_overview](../images/preparing_images/AAPS_preparing_overview_01.png)


除了三个基本的硬件组件（手机、泵、葡萄糖传感器）之外，我们还需要： 1) **AAPS**应用 2) 一个报告服务器以及 3)一个连续葡萄糖监测（CGM）应用

### 1)Android手机应用程序：**AAPS**

**AAPS** 是一款运行在 Android 智能手机和设备上的应用。您将按照逐步指南自行构建**AAPS**应用程序（一个apk文件）。具体步骤包括：从GitHub下载**AAPS**源代码，在您的计算机上安装必要的程序（如Android Studio和GitHub Desktop），并构建您自己的**AAPS**应用程序副本。然后，您将通过电子邮件、USB线缆_等_方式将**AAPS**应用程序传输到您的智能手机上并进行安装。

### 2）报告服务器：Nightscout（Tidepool*）

为了充分利用 **AAPS**，您需要设置一个 Nightscout 服务器。您可[自行操作](https://nightscout.github.io/nightscout/new_user/#free-diy)，或选择支付少量费用使用[托管式Nightscout服务](https://nightscout.github.io/#nightscout-as-a-service)代您完成配置。 Nightscout用于随时间收集来自**AAPS**的数据，并能够生成将连续葡萄糖监测（CGM）和胰岛素模式相关联的详细报告。护理人员也可以使用Nightscout与**AAPS**应用程序进行远程通讯，以监督其孩子的糖尿病管理。这种远程通讯功能包括实时监测血糖和胰岛素水平、远程注射胰岛素（通过短信）以及录入碳水。把 CGM 数据和泵数据分开来分析您的糖尿病控制情况，就像开车时司机看不见路，只能靠乘客描述路况一样。 Tidepool 也可以作为 Nightscout 的替代方案。

### 3）CGM传感器应用

根据你的葡萄糖传感器/连续葡萄糖监测（CGM）设备，你需要一个兼容的应用来接收血糖读数并将它们发送给**AAPS**。不同的选项如下所示，更多信息可以在[兼容的CGM部分](../Getting-Started/CompatiblesCgms.md)中找到：

![dexcom_options](../images/preparing_images/AAPS_connectivity_Dex_02.png) ![libre_options](../images/preparing_images/AAPSconnectivity_libre.png) ![eversense_options](../images/preparing_images/AAPS_connectivity_eversense.png)

### **AAPS**系统维护

**Nightscout**和**AAPS**都必须每年更新大约一次，因为会发布改进后的版本。在某些情况下，更新可以推迟进行；但在其他情况下，为了安全起见，强烈推荐或认为更新是必不可少的。关于这些更新的通知将在Facebook群组和Discord服务器上发布。发布说明将明确说明具体的情况。在更新期间，可能会有很多人问与您类似的问题，您将获得进行更新的支持。

(preparing-how-long-will-it-take)=
## 设置好一切需要多长时间？

如前所述，使用**AAPS**更像是一段需要投入个人时间的“旅程”。这不是一次性的设置。目前，构建**AAPS**、安装和配置**AAPS**和**CGM**软件，以及实现从开环到使用**AAPS**的混合闭环，总体估计大约需要4到6个月的时间。因此，建议您优先考虑尽快构建**AAPS**应用并尽早完成初期目标，即使您目前还在使用不同的胰岛素输注系统（在完成第五个目标之前，您可以使用虚拟泵）。

部分目标需要一定的天数来确保您能够理解并熟悉新功能。这段等待时间无法跳过；这些最短等待时间是为了您自己的安全而设定的。

以下是一个大致的时间框架：

| 任务                                                        |    预估时间    |
| --------------------------------------------------------- |:----------:|
| 初步阅读文档                                                    |   1-2 天    |
| 配置 GitHub 以进行浏览器构建                                        |   1-4 小时   |
| 设置报告服务器                                                   |    1 小时    |
| 安装 CGM 应用（xDrip、BYODA……）                                  |    1 小时    |
| Configuring CGM → xDrip → AAPS initially                  |    1 小时    |
| 初步配置AAPS→泵                                                |    1 小时    |
| 配置AAPS→Nightscout/Tidepool（仅用于报告）                         |    1 小时    |
| Optional: Configuring Nightscout ↔ **AAPS** & NSFollowers |    1 小时    |
| 目标1：设置可视化和监控                                              |    1 小时    |
| 目标2：学习如何控制AAPS                                            |  2 hours   |
| 目标3：证明您的知识                                                |   最多14天    |
| 目标4：开始开环操作                                                |    至少7天    |
| 目标5：理解您的开环操作                                              |    7 天     |
| 目标6：开始闭环操作（低血糖暂停）                                         | 至少5天，最多14天 |
| 目标7：调整闭环设置                                                | 至少1天，最多7天  |
| 目标8：调整基础率和比例，启用 Autosens                                  | 至少7天，最多14天 |
| 目标9：启用超级微小大剂量（SMB）                                        |   最少28天    |
| 目标10：自动化                                                  |   最少28天    |

一旦您全面使用**AAPS**系统，您仍然需要定期微调您的设置，以改善您的整体糖尿病管理。

## 要求

### 医疗考虑

除了[安全部分](#preparing-safety-first)中的医疗警告外，根据您在泵中使用的胰岛素类型，还会有不同的参数设置。

#### 胰岛素选择

**AAPS**（AndroidAPS）的计算是基于胰岛素浓度为100单位/毫升（与泵的标准相同）来进行的。您可以在**管理 → 胰岛素设置**中配置您的胰岛素：设置它的**峰值**和 **DIA**，或者使用**载入峰值来源**，填入以下某个预设的标准峰值时间：

- **Novorapid**（也适用于 Humalog 和 NovoLog）
- **Fiasp(超速效门冬)**
- **Lyumjev(超速效赖脯胰岛素)**

高级用户可以直接输入任意峰值时间（35 至 120 分钟），例如用于混合胰岛素。参见[胰岛素设置](#Config-Builder-insulin)。


### 技术性

本文档旨在将所需的技术专业知识减少到绝对最低限度。构建 **AAPS** 应用有几种方式，概览请参见[构建（Building）AAPS](../SettingUpAaps/BuildingAaps.md)：

- **浏览器构建**（推荐）：使用 GitHub Actions 直接从智能手机构建应用，不需要电脑，也不需要 Android Studio。使用 [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) 时，您只需要一个 GitHub 账户：您直接从 GitHub 下载应用。复刻（fork）方式还需要一个 Google 账户，用于把应用保存到您的 Google Drive。
- **Android Studio 构建**：使用 Android Studio 在电脑上构建应用。这种方式主要供打算修改代码的开发者使用。
- **命令行构建**：适合想在本地构建、但不想安装 Android Studio 的用户。

除了构建应用，您还需要设置报告服务器、配置几个 Android 手机应用，并掌握糖尿病管理方面的专业知识。只要一步一步来、保持耐心，并借助 **AAPS** 社区的帮助，就可以做到。如果您已经会上网，并能自己管理 Gmail 邮件，那么构建 **AAPS** 是一项可以完成的任务。慢慢来，不用着急。

### 智能手机

#### AAPS与Android版本

当前版本的 **AAPS**（4.0）需要一部搭载 Google **Android 12.0 或更高版本**的 Android 智能手机。如果您正考虑购买一部新手机（截至 2026 年 1 月），建议首选 Android 16 系统。<br/> 出于安全原因，强烈建议用户保持其 **AAPS** 构建版本处于最新状态。但是，对于无法使用Android 12.0或更高版本设备的用户，仍然可以使用与旧版Android兼容的**AAPS**早期版本，请参阅：[发行说明](#maintenance-android-version-aaps-version)。

#### 智能手机型号选择
您购买的具体型号取决于所需的功能。您可以在[手机页面](../Getting-Started/Phones.md)上找到关于工作配置的建议和用户反馈。

鼓励用户保持其手机Android版本的更新，包括安全参数方面。然而，如果您是**AAPS**的新用户或者不是技术专家，您可能想要在我们的各个论坛上等待其他人更新手机并确认安全后，再进行更新。

```{admonition} Delaying Samsung phone updates
:class: warning
三星（Samsung）有强制手机更新的不良记录，这可能导致蓝牙连接问题。要关闭这些强制更新，您需要把手机切换到“开发者模式”：

1. 进入 **设置** > **关于手机** > **软件信息**，然后连续点击 **编译编号**，直到提示您已开启开发者模式。
2. 返回 **设置** 主菜单，您应该会看到一个新的 **开发者选项** 菜单项。
3. 打开 **开发者选项**，向下滚动找到 **自动系统更新**，并将其关闭。
```

```{admonition} Google Play Protect potential issue
:class: warning
有多份报告称，**AAPS**每天早上都会被Google Play Protect任意关闭。如果出现这种情况，您需要进入 Google Play 的选项，关闭 **Google Play Protect**。并不是所有手机型号或所有 Android 版本都会受到影响。
```

```{admonition} Android developer verification
:class: note
从 2026 年 9 月起，Google 正在逐步推出 [Android 开发者验证](#android-developer-verification)，这会改变自行构建的应用在手机上的安装方式。构建 **AAPS** 不受影响，而且仍有免费的安装方法可用，详情请参见链接的页面。
```

