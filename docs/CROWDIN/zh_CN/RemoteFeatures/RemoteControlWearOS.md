(operation-of-aaps-via-your-wear-os-smartwatch)=

# 通过 Wear OS 手表进行远程控制

(Watchfaces-aaps-watchfaces)=

## AAPS表盘

```{warning}
经典的 **AAPS** 表盘只能在 Wear OS 5 及更早版本上运行，而且 Wear OS 5 已经对它们有所限制。在 **Wear OS 6 及更新版本**上，手表应用会改为安装一个使用 Google 表盘格式（Watch Face Format）的表盘：以图片形式显示的您的自定义表盘，或者 **小工具表盘**。各 Wear OS 版本上哪些功能会失效，请参阅 [Wear OS 表盘的变化](#wearos-watchface-changes)；Wear OS 6 请参阅 [AAPS 安装的表盘](#wearos-aaps-v4-watchface)。
```

在 Wear OS 5 及更早版本上，**AAPS** 手表应用内置了几款经典表盘。它们显示血糖值及增量、IOB、当前基础率和血糖读数图表。在这些表盘上可以使用两种点击操作：

* 双击血糖值，打开 **AAPS** 主菜单
* 双击图表，更改其时间范围

在所有 Wear OS 版本上，本页介绍的[小工具](#Watchfaces-complications)和[卡片](#WearOsSmartwatch-wear-os-tiles)都可以用于任何有空间放置它们的表盘。

## 配置

在 [**配置** > **通讯**](#Config-Builder-wear) 中启用 **手表**。

如需从手表输注大剂量或执行其他操作，请开启 **穿戴控制**。手表的大剂量向导选项也在同一位置设置：请参阅 [设置 > 手表](#preferences-wear)。当 **穿戴控制** 关闭时，手机会拒绝从手表发送的所有治疗或模式更改，手表会显示 *“手机上的 Wear 设置中已关闭 Wear 控制。”*

在 **手表** 卡片上点击 **打开插件**，即可打开手表界面：

![手表插件界面](../images/screens/wear_plugin.png)

第一行显示已连接手表的名称，或者 **(无手表连接)**。在此界面上您可以

* 重新发送所有数据。如果手表有一段时间未连接，并且您想将信息推送到手表，这可能很有帮助。
* 直接从手机打开手表上的设置。
* 选择 **AAPS** 在手表上安装哪个表盘（**表盘已安装到手表**：您的自定义表盘，或者小工具表盘）。只有在连接了 **Wear OS 6** 或更新版本的手表时，才会显示此卡片。请参阅 [AAPS 安装的表盘](#wearos-aaps-v4-watchface)。
* 管理 **自定义表盘**（连接手表时显示此卡片）：**加载表盘** 将自定义表盘发送到手表，**信息表盘** 列出已加载表盘的详细信息及其包含的字段，**更多表盘** 在浏览器中打开[交换网站](../ExchangeSiteCustomWatchfaces/index.md)，**导出模板** 保存一个您可以编辑的模板。按钮下方显示已加载表盘的预览。请参阅 [更换为 AAPS 表盘](#WearOS_changing-to-AAPS-watchface)。

确保AAPS的通知在手表上未被阻止。操作的确认（例如大剂量、临时目标）会通过通知发送，您需要滑动并点击确认。

## 访问AAPS主菜单

![手表上的 AAPS 主菜单](../images/wearos/main_menu.png)

打开 **AAPS** 主菜单的方法有以下几种：

* 从手表的应用列表中打开 **AAPS**
* 点击一个可打开菜单的 **AAPS** 小工具，请参阅[小工具相关设置](#WearOsSmartwatch-complication-settings)
* 点击 **点击操作** 设为 **主菜单** 的 **血糖图表** 卡片，请参阅[卡片设置](#WearOsSmartwatch-wear-os-tiles)
* 在经典 **AAPS** 表盘上，双击血糖值

(WearOsSmartwatch-loop-status)=

## 闭环状态界面

**闭环状态** 界面概括显示闭环正在做什么，无需拿出手机。可以从 AAPS 主菜单打开它（**闭环状态**，或 **状态 → 闭环**），也可以点击 **血糖** 小工具打开。**状态** 菜单中还有 **胰岛素泵** 页面和显示每日总剂量的 **TDD** 页面。

![状态菜单：胰岛素泵、闭环和 TDD](../images/wearos/status_menu.png)

![闭环状态界面](../images/wearos/loop_status.png)

该界面由一组卡片组成。向下滚动可查看全部卡片：

* **运行模式** — 当前模式（闭环、开环、LGS、已暂停、已断开……），如果是临时模式，还显示剩余时间。
* **闭环结果** — 闭环上次运行的时间，以及它请求的临时基础率或 SMB。
* **情景** — 仅在某个[情景](#scenes-from-watch)激活时显示：它的名称、剩余时间（没有结束时间的情景显示 **直到结束**），以及它结束时开始的 **后续** 情景。
* **目标** — 您的目标，以及正在运行的临时目标（如果有）。
* **配置文件** — 当前配置文件的名称；当 **百分比** 和 **时间偏移** 不是默认值时，也会显示它们。临时配置文件切换会突出显示，并显示剩余时间以及结束后 **返回至** 的配置文件。
* **灵敏度** — 与手机主界面上灵敏度标签相同的几行：Autosens 值，以及配置文件 ISF、可变 ISF 和有效 ISF。

运行模式、临时目标或配置文件切换旁边的小情景图标，表示它是 **由当前激活的情景模式设定** 的。**运行模式** 选择器中也会显示同样的图标。

![带有由情景设定的临时配置文件切换的配置文件卡片](../images/wearos/loop_status_profile_scene.png)

(WearOsSmartwatch-bolus-calculator)=

## 手表上的大剂量计算器

从 **AAPS** 主菜单、[手动操作卡片](#WearOsSmartwatch-wear-os-tiles)或设为打开向导的小工具中打开 **计算器**。它分为几个页面，从右向左滑动可进入下一页：

| 碳水化合物                                                     | 请求                                                          | 结果                                                         | 计算                                                                 | 确认                                                          |
| --------------------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------- |
| ![碳水页面](../images/wearos/calculator/calculator_carbs.png) | ![请求页面](../images/wearos/calculator/calculator_request.png) | ![结果页面](../images/wearos/calculator/calculator_result.png) | ![计算详情](../images/wearos/calculator/calculator_result_details.png) | ![确认页面](../images/wearos/calculator/calculator_confirm.png) |

1. **碳水**：用 **+10**、**+5**、**−** 和 **+** 按钮输入碳水化合物。
2. **请求**：由手机接手之前的最后一页。它显示您输入的内容：碳水化合物，以及您使用时的餐食类型、碳水时间和百分比，请参阅[可选页面](#WearOsSmartwatch-calculator-optional-pages)。点击对勾，将其发送到手机，由手机进行计算。
3. **结果**：**AAPS** 建议的大剂量，下方是碳水化合物：现在的碳水和稍后的扩展碳水（eCarbs）、碳水时间以及进餐提醒的铃铛图标。用 **−** 和 **+** 调整剂量，见下文。向下滚动可看到 **计算** 卡片：点击它可查看计算的每一行，与手机上相同。
4. **确认**：滑动到第二页，点击对勾。手机输注大剂量并记录碳水化合物。

(WearOsSmartwatch-calculator-optional-pages)=

### 可选页面

三项手表设置分别会在 **碳水** 之后添加一个页面。它们默认关闭。打开 **AAPS** 主菜单，然后进入 **设置** > **界面**，开启您需要的选项；如果开启了多项，页面顺序为 **餐食类型**、**碳水时间**、**百分比**。计算器底部的圆点表示它有几个页面。

| 设置                                                                | 餐食类型                                                            | 碳水时间                                                            | 百分比                                                             |
| ----------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| ![手表上的计算器设置](../images/wearos/calculator/calculator_settings.png) | ![餐食类型页面](../images/wearos/calculator/calculator_meal_type.png) | ![碳水时间页面](../images/wearos/calculator/calculator_carb_time.png) | ![百分比页面](../images/wearos/calculator/calculator_percentage.png) |

* **计算器餐食类型**：**面包**、**蛋糕** 或 **披萨**，将慢速进餐的碳水化合物分为现在的碳水和稍后的扩展碳水，请参阅[选择餐食类型](#WearOsSmartwatch-wizard-meal-type)。
* **计算器碳水时间**：距离进餐还有多少分钟，并带有用于进餐提醒的 **设置闹钟** 铃铛，请参阅[碳水时间和进餐提醒](#WearOsSmartwatch-wizard-carb-time)。
* **计算器百分比**：计算出的大剂量的百分比，例如想要较小剂量时设为 70%。它的初始值是手机[大剂量向导设置](#Preferences-deliver-this-part-of-bolus-wizard-result)中的 **大剂量百分比**，如果您没有更改过，则为 100%。另请参阅[在结果页面上调整大剂量](#WearOsSmartwatch-wizard-result)下的说明。

(WearOsSmartwatch-wizard-result)=

### 在结果页面上调整大剂量

结果页面显示 **AAPS** 建议的大剂量，以及一个 **−** 按钮和一个 **+** 按钮。在确认之前，可以用它们调整剂量，无需回到手机上操作。

| 建议值                                                                   | 更多                                                                     | 更少                                                                       |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| ![建议的大剂量](../images/wearos/calculator/calculator_result_proposed.png) | ![大剂量增加了 0.20 U](../images/wearos/calculator/calculator_result_up.png) | ![大剂量减少了 0.10 U](../images/wearos/calculator/calculator_result_down.png) |

* 每按一次，大剂量会改变 **您的泵的一个步长**，因此显示的剂量总是与您的泵实际能输注的剂量一致。
* **按住** 按钮可以连续改变数值。按住的时间越长，变化越快。
* 剂量不能低于 **0 U**，也不能高于您的 **最大大剂量** 设置。

结果页面上会显示当前总量，因此您始终能看到即将确认的剂量。变化量显示在碳水化合物之后，例如 *(+0.20 U)*，您使用的按钮会变色：增加为绿色，减少为红色。

如果 **AAPS** 不得不限制剂量，例如因为计算出的大剂量高于您的 **最大大剂量** 设置，总量下方会有一行琥珀色的警告说明（例如 *“已应用大剂量限制”*）。碳水化合物量受到限制时也是如此。

```{note}
**这与“计算器百分比”不同**

**计算器百分比** 设置让您在结果页面出现**之前**输入计算出的大剂量的一个*百分比*。 **−** 和 **+** 按钮是在结果页面**上**调整*最终剂量*。两者可以同时使用。
```

(WearOsSmartwatch-wizard-meal-type)=

### 选择餐食类型

手表计算器可以将慢速进餐的碳水化合物分为现在的碳水和稍后的扩展碳水，就像手机向导中的[碳水类型](#AapsScreens-carbs-type)一样。在手表的 **设置** > **界面** 中开启 **计算器餐食类型**。此设置默认关闭，此时会跳过 **餐食类型** 页面。

* 输入碳水化合物后，**餐食类型** 页面会显示三个图标：**面包**、**蛋糕** 和 **披萨**。点击一个图标：图标下方会显示它的名称和对应的碳水化合物量，例如面包为 *65 g*，披萨为 *52+22 g*（现在 52 g，稍后 22 g 扩展碳水）。**面包** 是默认值，所有碳水化合物都算作现在摄入。
* 请求页面和确认页面以同样的方式显示碳水化合物（*52+22 g*）。结果页面还会显示扩展碳水何时开始以及持续多久。
* 大剂量只按现在吃的碳水化合物计算。拆分使用的数值与手机向导相同。

(WearOsSmartwatch-wizard-carb-time)=

### 碳水时间和进餐提醒

在手表的 **设置** > **界面** 中开启 **计算器碳水时间** 后，碳水页面之后会出现 **碳水时间** 页面：距离进餐还有多少分钟，就像手机向导中的[碳水时间](#aaps-screens-bolus-wizard)一样。默认值为 **现在**。 **−** 和 **+** 以 5 分钟为步长调整，最多可调到现在之前或之后 1 小时。过去的时间用于已经吃过的碳水化合物。

如果是未来的时间，数值下方会出现 **设置闹钟** 铃铛。它默认开启，点击即可关闭。请求页面和结果页面会显示碳水时间（例如 *+30 min*）和铃铛。手机会在该时间记录碳水化合物，将餐食类型的扩展碳水一起移动，并开始 **吃饭时间** 提醒。

| 结果                                                                          | 血糖图表                                                              | 运行中                                                                | 吃饭时间                                                            |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------------------- |
| ![带有碳水时间的结果页面](../images/wearos/calculator/calculator_result_carb_time.png) | ![血糖图表中的提醒](../images/wearos/eat_reminder/eat_reminder_graph.png) | ![正在运行的提醒](../images/wearos/eat_reminder/eat_reminder_running.png) | ![提醒响铃](../images/wearos/eat_reminder/eat_reminder_ringing.png) |

提醒也保存在手表上，因此即使手机不在身边，它也会响铃：

* **血糖图表** 界面、**血糖图表** 卡片和 **小工具表盘** 的图表会在提醒响铃的时间点画一条橙色虚线，旁边显示剩余分钟数。
* 提醒运行期间，通知栏中会有一条静音的 **吃饭时间** 通知，带有 **停止** 和 **+5 min** 按钮。如果您把它滑走，它会再次出现，直到提醒结束。
* 时间到时，手表会振动，并在 5 分钟内每半分钟振动一次，直到您做出回应。通知提供 **静音** 和 **+5 min**，把通知滑走也会静音。

**停止**、**静音** 和 **+5 min** 在手表、手机和 **AAPSClient** 上的作用相同，它们都显示同一个提醒。

(Watchfaces-complications)=

## 小工具

*小工具*（Complication）一词来自传统制表业，指主表盘上附加的部分，例如另一个小窗口或副表盘（显示日期、星期、月相等）。 Wear OS 2.0 沿用了这一概念，允许将自定义数据提供方（如天气、通知、健身计数器等）添加到任何支持小工具的表盘上。

AAPS Wear OS 应用从 `2.6` 版本起支持小工具，任何支持小工具的第三方表盘都可以配置为显示 AAPS 相关数据（带趋势的血糖、IOB、COB 等）。

小工具还可以作为 AAPS 功能的 **快捷方式**。点击它们，您可以打开与 AAPS 相关的菜单和对话框（具体取决于小工具的类型和配置）。

![小工具表盘，每个位置都放了一个 AAPS 小工具](../images/wearos/complications_on_watchface.png)

### 小工具类型

AAPS Wear OS 应用只按照预定义的格式提供原始数据。第三方表盘决定在哪里以及如何呈现小工具，包括其布局、边框、颜色和字体。在 Wear OS 提供的多种小工具类型中，AAPS 使用以下几种：

* `SHORT TEXT` - 包含两行文字，每行 7 个字符，有时称为数值和标签。通常显示在一个圆圈或小药丸形状内，上下排列或并排显示。这是一种空间非常有限的小工具。 AAPS会尝试删除不必要的字符以适应这种限制：例如，通过四舍五入值、删除值前后的零等。
* `LONG TEXT` - 包含两行文字，每行约 20 个字符。通常渲染在矩形或长药丸形状内——一行在另一行下方。它用于更多细节和文本状态。
* `RANGED VALUE` - 用于预定义范围内的数值，例如百分比。它包含图标、标签，通常渲染为圆形进度表盘。
* `LARGE IMAGE` - 自定义背景图片，可用作背景（需要表盘支持）。
* `SMALL IMAGE` / `MONOCHROMATIC IMAGE` - 一个小图标。在 `SMALL IMAGE` 位置中，AAPS 用自己的颜色绘制图标；在 `MONOCHROMATIC IMAGE` 位置中，由表盘为图标着色。

### 小工具设置

要将小工具添加到表盘，请长按表盘，然后点击下方的齿轮图标进行配置。具体方法取决于表盘的设计：您可以点击占位符，或者进入表盘的小工具设置菜单。 AAPS 的小工具在 AAPS 菜单项下分组显示。

在表盘上配置小工具时，Wear OS 会筛选并显示能放入表盘所选位置的小工具列表。如果在列表中找不到某个小工具，很可能是因为它的类型不适用于该位置。

### AAPS 提供的小工具

AAPS 提供以下小工具。“打开”表示在 **小工具点击操作** 保持为 **默认** 时点击的效果，请参阅[小工具相关设置](#WearOsSmartwatch-complication-settings)。

**血糖**

* **血糖**（`SHORT TEXT`，打开 *闭环状态*）：第一行是血糖值和趋势箭头，第二行是读数的时长和增量。
* **血糖（大）**（`SHORT TEXT`，打开 *血糖图表*）：第一行只显示血糖值，因此表盘可以把它显示得很大。时长和趋势箭头在第二行。
* **血糖图表**（`SMALL IMAGE` / `LARGE IMAGE`，打开 *血糖图表*）：以图片形式显示血糖图表，适用于有图片位置的表盘。这就是 **小工具表盘** 上的图表。
* **完整状态**（`LONG TEXT`，打开 *菜单*）：一行内显示大部分数据：血糖值和趋势箭头、增量和读数的时长，然后是活性碳水化合物、活性胰岛素和基础率。
* **完整状态（翻转）**（`LONG TEXT`，打开 *菜单*）：内容相同，但两行交换，适用于只显示 `LONG TEXT` 位置中一行的表盘。

**胰岛素和碳水化合物**

* **IoB 图标**（`SHORT TEXT`，打开 *大剂量*）：带注射器图标的活性胰岛素。
* **IoB 详情**（`SHORT TEXT`，打开 *大剂量*）：第一行是活性胰岛素总量，第二行是大剂量部分和基础率部分。
* **CoB 图标**（`SHORT TEXT`，打开 *向导*）：带碳水图标的活性碳水化合物。
* **CoB 详情**（`SHORT TEXT`，打开 *向导*）：第一行是当前的活性碳水化合物，第二行是尚未开始的碳水化合物（扩展碳水）。
* **CoB & IoB**（`SHORT TEXT`，打开 *向导*）：第一行是活性胰岛素，第二行是活性碳水化合物。

**基础率和目标**

* **基础率**（`SHORT TEXT`，打开 *菜单*）：当前基础率。
* **BR & IoB**（`SHORT TEXT`，打开 *菜单*）：第一行是活性胰岛素，第二行是基础率。
* **BR & Target** (`SHORT TEXT`, opens *Temp Target picker*): the target on the first line, with the time left when a temporary target runs, and the basal rate on the second.
* **Target** (`RANGED VALUE` / `SHORT TEXT`, opens *Temp Target picker*): the target on the first line and, while a temporary target runs, its time left on the second. {bdg-info}`AAPS 4.0.2+` As a gauge it also shows how much time of the temporary target is left. The gauge is full at the start and empty at the end. Without a temporary target it is empty. See [Side bars](#wearos-overview-watchface-side-bars) of the Overview watchface.
* **BR, CoB & IoB**（`SHORT TEXT`，打开 *菜单*）：第一行是基础率，第二行是活性碳水化合物和活性胰岛素。

**闭环和手机**

* **运行模式**（`SMALL IMAGE` / `ICON`，打开 *运行模式选择器*）：用图标显示当前的闭环模式：闭环、开环、低血糖暂停、已暂停、已断开或已禁用。点击后会打开一个选择器，列出当前允许的模式更改，例如 **暂停闭环**、**断开泵连接**、**恢复闭环** 或 **重新连接泵**。 **AAPS** 主菜单中的 **运行模式** 下也有同样的选择器。
* **上传器/手机电池**（`RANGED VALUE` / `SHORT TEXT` / `ICON`，打开 *菜单*）：运行 **AAPS** 的手机的电量，可显示为带电池图标的仪表、数字，或只显示图标。它与其他 **AAPS** 数据一起更新，通常每 5 分钟随新的读数更新一次。
* **储药器** {bdg-info}`AAPS 4.0.2+`（`RANGED VALUE` / `SHORT TEXT`，打开 *菜单*）：泵中剩余的胰岛素，可显示为带储药器图标的仪表或数字。贴片泵只能在一定限度内测量其储药器余量。在余量低于 50 U 之前，Pod 会显示“50+ U”，仪表为满格。对于其他泵，余量为 200 U 或更多时，仪表为满格。

从小工具、主菜单或运行模式卡片打开的 **运行模式** 选择器：

![运行模式选择器，列出可以切换到的模式](../images/wearos/running_mode_picker.png)

(WearOsSmartwatch-temp-target-picker)=

### Temp Target picker

{bdg-info}`AAPS 4.0.2+` The **Temp Target** picker is a list of the temporary targets you can start. A tap on the **BR & Target** or the **Target** complication opens it. So do **Temp Target** in the main menu, **TempT** on the Actions tile and **Presets** on the Temp Target tile. Before 4.0.2 these opened the dialog for a custom temporary target.

| A temporary target runs                                                                                                       | Presets you made on the phone                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| ![Temp Target picker with the running temporary target, Cancel and the first preset](../images/wearos/temp_target_picker.png) | ![Temp Target picker with two presets of the user and Custom temp target](../images/wearos/temp_target_picker_own_presets.png) |

* **The top** shows the target in use now, with its unit. For a temporary target with an end it also shows the time left. A scene icon beside the time means that the active [scene](#scenes-from-watch) set the target.
* **Cancel** stops the running temporary target. It is shown only while a temporary target runs.
* **The presets of the phone**, in the same order as on the phone. **Eating Soon**, **Activity** and **Hypo** come first, then the presets you made yourself, with a purple pencil. Each preset shows its target and its duration. To add or change a preset, see [Setting and managing temporary targets](#TempTargets-manage-v4).
* **Custom temp target** opens the dialog where you set the duration and the target yourself.

A tap on a row sends the request to the phone. Confirm it on the watch, as for every other action.

While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the phone refuses a new temporary target, except **Hypo**, and the watch shows the message of the phone. See [What you cannot change while a scene runs](#scenes-locks).

The watch gets the list of presets from the phone. A phone with an **AAPS** older than 4.0.2 sends no list. The picker then shows the three fixed presets **Eating**, **Activity** and **Hypo**, without target and duration, and none of the presets you made.

(WearOsSmartwatch-complication-settings)=

### 小工具相关设置

在手表上的 **AAPS** 主菜单中，打开 **设置** > **小工具**：

![手表上的 设置 > 小工具](../images/wearos/settings_complication.png)

* **小工具点击操作** （默认 `Default`）：点击 **AAPS** 小工具时打开的内容，对所有小工具同时生效： 
  * *默认*：小工具本身打开的内容，见上面的列表
  * *菜单*：**AAPS** 主菜单
  * *计算器*：大剂量计算器
  * *治疗*：治疗对话框，胰岛素和碳水化合物
  * *扩展碳水*：扩展碳水对话框
  * *状态*：状态菜单
  * *运行模式*：运行模式选择器。需要在手机的手表设置中开启 **穿戴控制**，否则会改为打开主菜单。
  * *无*：点击无反应
* **血糖图表时间范围**（默认 `3 hours`）：**血糖图表** 小工具显示的小时数：1、3 或 6。血糖图表卡片有自己的设置。
* **小工具中的 Unicode**（默认 `On`）：小工具使用 Unicode 符号，例如用 `Δ` 表示增量，用 `⁞` 作为分隔符，用 `⎍` 表示基础率。它们的显示效果取决于表盘的字体。如果表盘将它们显示为方框或空白，请将此项设为 `Off`。

(WearOsSmartwatch-wear-os-tiles)=

## Wear OS 卡片

卡片（Tiles）是从表盘滑动后看到的页面。 **AAPS** 提供七个卡片，每个卡片最多有四个按钮。点击按钮会在手表上打开相应的对话框，或者请您确认，然后由手机完成操作。卡片是快捷方式，不是状态显示：它不保存手机应用的状态。

使用卡片之前，请在[设置 > 手表](#preferences-wear)中开启 **穿戴控制**。

### 添加卡片

根据您的手表和手机，有两种方法：

1. 在手表上：从表盘滑过最后一个卡片，到达 **添加卡片**（Add tile），然后选择一个 **AAPS** 卡片。在大多数手表上，长按卡片也可以打开添加和移除视图。
2. 在手机上，打开手表的配套应用（Samsung 手表用 **Galaxy Wearable**，其他品牌用 **Wear OS**）：打开 **卡片**（Tiles），点击 **添加**，然后选择您需要的 **AAPS** 卡片。可以通过拖动更改卡片的顺序。

![配套应用中的七个 AAPS 卡片](../images/wearos/tiles/tiles_list_companion_app.png)

### 卡片设置

**手动操作**、**临时目标**、**血糖图表** 和 **情景** 卡片在手表上有设置。打开 **AAPS** 主菜单，然后进入 **设置** > **卡片**，并选择卡片。长按卡片也可以打开它的设置，Pixel 手表除外。其他三个卡片的内容来自手机，在手表上无需设置。

| 主菜单                                                           | 设置                                                          | 卡片                                                         |
| ------------------------------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------- |
| ![AAPS 主菜单，设置](../images/wearos/tiles/tile_settings_menu.png) | ![设置，卡片](../images/wearos/tiles/tile_settings_settings.png) | ![卡片，选择卡片](../images/wearos/tiles/tile_settings_tiles.png) |

卡片的设置是它的四个位置的列表。点击一个位置，选择它显示的内容，或选择 **无** 让它保持空白。

| 长按卡片                                                                | 临时目标卡片的设置                                                                |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| ![长按卡片，点击铅笔图标](../images/wearos/tiles/tile_settings_long_press.png) | ![临时目标卡片设置，每个位置一项](../images/wearos/tiles/tile_settings_temp_target.png) |

每个卡片都有四个位置。如果卡片的条目多于四个，只显示前四个。

### 手动操作卡片

![手动操作卡片](../images/wearos/tiles/tile_actions.png)

**AAPS** 手表应用中各对话框的快捷方式。在卡片设置中最多选择以下四项：

* **计算**：大剂量计算器，带碳水化合物输入、可选的百分比 [1] 和可选的餐食类型 [2]
* **治疗**：一次输入胰岛素和碳水化合物
* **胰岛素**：以单位输入的大剂量
* **碳水**：碳水化合物，也可以是扩展碳水。可以输入 **负数**，最低到您当前的 COB，用于更正之前输入的碳水化合物。减去的碳水化合物会显示在手表的血糖图表上。
* **扩展碳水**：扩展碳水化合物
* **TempT**: the [Temp Target picker](#WearOsSmartwatch-temp-target-picker), with the presets of the phone and a custom temporary target. Before **AAPS** 4.0.2 it opened the dialog for a custom target and duration.
* **配置文件切换**：带百分比、时间偏移和持续时间的配置文件切换

![手动操作卡片设置：每个位置一项](../images/wearos/tiles/tile_settings_actions.png)

这些按钮打开的对话框。从右向左滑动可进入对话框的下一页，在最后一页点击对勾即可将请求发送到手机：

| 治疗                                                            | 胰岛素                                                    | 碳水化合物                                                  | 扩展碳水                                                   | Custom temp target                                                 | 配置文件切换                                                           |
| ------------------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------ | ---------------------------------------------------------------- |
| ![治疗对话框，胰岛素页面](../images/wearos/dialogs/dialog_treatment.png) | ![胰岛素对话框](../images/wearos/dialogs/dialog_insulin.png) | ![碳水化合物对话框](../images/wearos/dialogs/dialog_carbs.png) | ![扩展碳水对话框](../images/wearos/dialogs/dialog_ecarbs.png) | ![临时目标对话框，持续时间页面](../images/wearos/dialogs/dialog_temp_target.png) | ![配置文件切换对话框](../images/wearos/dialogs/dialog_profile_switch.png) |

[1] 在手表的 **设置** > **界面** 中开启 **计算器百分比**，即可在大剂量计算器中显示百分比输入。默认百分比来自手机的[“大剂量百分比”](#Preferences-deliver-this-part-of-bolus-wizard-result)。其他计算器设置是手机上 **设置** > **大剂量向导设置** 中的设置。

[2] 在手表的 **设置** > **界面** 中开启 **计算器餐食类型**，即可显示 **餐食类型** 页面，您可以在其中选择 **面包**、**蛋糕** 或 **披萨**，将慢速进餐的碳水化合物分为现在的碳水和稍后的扩展碳水。请参阅[选择餐食类型](#WearOsSmartwatch-wizard-meal-type)。

### 临时目标卡片

![临时目标卡片](../images/wearos/tiles/tile_temp_target.png)

来自手机预设的临时目标。请在手机的 **设置** > [默认临时目标](#Preferences-default-temp-targets) 中设置每个预设的持续时间和目标值。在卡片设置中最多选择以下四项：

* **活动**：用于运动
* **马上吃饭**：即将进餐，使用较低的目标，使进餐时有更多活性胰岛素
* **低血糖**：低血糖处理期间使用较高的目标
* **手动**：自定义目标值和持续时间
* **Cancel**: stops the running temporary target
* **Presets** {bdg-info}`AAPS 4.0.2+`: opens the [Temp Target picker](#WearOsSmartwatch-temp-target-picker) with all presets of the phone.
* **The presets you made on the phone** {bdg-info}`AAPS 4.0.2+`: each one can have a place on the tile. It shows the name of the preset and a purple pencil. A preset that you delete on the phone leaves its place on the tile empty, and the tile settings show **Unavailable** for that place.

### 快速向导卡片

![快速向导卡片](../images/wearos/tiles/tile_quick_wizard.png)

手机上开启了 **在手表上显示** 的[快速向导](#quickwizards)条目，在其有效时间段内显示。碳水化合物条目显示其碳水化合物量（g），胰岛素条目显示其固定剂量（U）。点击后，在手表上确认，即运行该条目。在手表上无需设置：请在手机上编辑条目，并在每个需要显示在卡片上的条目的 **选择设备** 下开启 **在手表上显示**。当不在任何条目的有效时间段内时，卡片显示 **无可用配置**。

![一个开启了“在手表上显示”的快速向导条目，以及显示它的卡片](../images/wearos/quickwizard_watch_phone.png)

### 情景卡片

![情景卡片](../images/wearos/tiles/tile_scene.png)

手机上的[情景](#scenes-from-watch)。在卡片设置中，四个位置中的每一个都可以设为 **自动**、**无** 或某个情景。设为 **自动** 的位置会使用手机列表中下一个未被其他位置占用的情景。如果某个位置设定的情景在手机上已不存在，该位置显示 **不可用**。

![情景卡片设置，四个位置都设为自动](../images/wearos/tiles/tile_settings_scene.png)

### 运行模式卡片

![运行模式卡片](../images/wearos/tiles/tile_running_mode.png)

显示从当前模式可以切换到的[运行模式](#aaps-screens-running-mode)，图标与手机上相同：闭环、低血糖暂停、开环、禁用闭环、暂停闭环和断开泵连接；当其中一种模式运行时，则显示恢复和重新连接。**暂停闭环** 和 **断开泵连接** 会先要求输入持续时间。由手机决定提供哪些模式，手表显示前四个；当列表中有 **暂停闭环** 时，不显示 **禁用闭环**。

### 用户操作卡片

![用户操作卡片](../images/wearos/tiles/tile_user_action.png)

手机上每个触发器为 **用户操作** 的[自动化](#automations-automation-triggers)规则各对应一个按钮。点击后会请您确认，然后手机运行该自动化规则的动作。按钮以自动化规则的名称命名，因此请给它们起简短的名称。在手表上无需设置。

### 血糖图表卡片

![血糖图表卡片](../images/wearos/tiles/tile_bg_graph.png)

显示血糖值及箭头、增量和时长，下方是 IOB、COB、基础率和目标，以及带有预测、大剂量、碳水化合物和 SMB 的血糖图表。手表上有两项设置：**时间范围**（1、3 或 6 小时）和 **点击操作**，后者可打开完整的 **血糖图表**、**主菜单** 或 **闭环状态** 界面。

![血糖图表界面](../images/wearos/bg_graph.png)

![血糖图表卡片设置：时间范围和点击操作](../images/wearos/tiles/tile_settings_bg_graph.png)

## 常亮显示

本节和下一节适用于 Wear OS 5 及更早版本上的经典 **AAPS** 表盘。在 Wear OS 6 上，**小工具表盘** 有自己的常亮显示，请参阅[AAPS 安装的表盘](#wearos-aaps-v4-watchface)。

Android Wear OS智能手表的长电池寿命是一个挑战。一些智能手表在充电前可使用长达30小时。为优化电源节省，在不使用时应关闭显示屏。大多数手表支持“常亮”显示。

自AAPS版本3起，我们可以在常亮模式下使用“简化用户界面（Simplify UI）”。该界面仅包含血糖值、趋势方向和时间。此界面经过功耗优化，通过降低刷新频率、精简信息显示及减少OLED屏幕像素激活量，实现显示屏能耗节省。

简化界面模式适用于 Digital Style 和自定义表盘。简化界面是可选的，可以在表盘设置中配置（长按表盘，点击“编辑”或齿轮图标）。选择配置项“简化界面”，并将其设为“总是打开模式”或“充电时始终亮屏”。

### 夜间模式

充电时，如果显示屏能保持“常亮”并在夜间显示您的血糖，会很有帮助。然而，标准表盘的亮度过高，信息过多，而且细节在困倦的眼睛看来很难阅读。因此，我们添加了一个选项，让表盘仅在充电时（如果在配置中设置）简化用户界面。

简化界面模式适用于 Digital Style 和自定义表盘。简化界面是可选的，可以在表盘设置中配置（长按表盘，点击“编辑”或齿轮图标）。选择配置项“简化界面”，并将其设为“充电中”或“充电时始终亮屏”。

Android开发者选项使您的手表能够在充电时保持唤醒状态。如何启用开发者选项，请参阅[官方文档](https://developer.android.com/training/wearables/get-started/debugging)。在开发者选项中将“充电时保持唤醒状态”（Stay awake when charging）设为“开启”。

注意：并非所有显示屏都能很好地处理常亮状态。它可能会导致屏幕烧屏，尤其是在较旧的OLED显示屏上。手表通常会调暗显示屏以防止烧屏；请查阅您的用户手册、制造商网站或互联网以获取建议。

![床头钟表盘](../images/wearos/Watchface_nightstand.jpg)

![简化界面](../images/wearos/Watchface_simplified_ui.png)

(WearOsSmartwatch-phone-alarms)=

## 手机警报在手表上的显示

![手表上显示的手机警报](../images/wearos/alarm/phone_alarm_ringing.png)

手表会显示手机的警报，因此您可以知道手机为什么发出声音，并可以直接在手腕上回应。手表会振动，并在 5 分钟内每半分钟振动一次，直到您做出回应。通知会显示警报的标题和内容，回应方式与[吃饭时间](#WearOsSmartwatch-wizard-carb-time)提醒相同：

* **静音**，或滑走通知：警报停止，手机上的警报界面关闭。
* **静音 5 分**：警报停止，5 分钟后在手机和手表上再次响起。

有两种警报会发送到手表：

* 手机的警报界面（泵错误、自动化警报、血糖警报）：**静音** 和 **静音 5 分**。
* 带声音的紧急通知，例如 *泵无法连接* 或 Nightscout 警报：只有 **静音**。手机上这些通知只有 **关闭**，只要原因仍然存在，它们就会自动再次出现。

*吃饭时间* 提醒不通过这种方式发送：它由手表自己响铃。

## 警报延后快捷方式

手表会自己[显示警报](#WearOsSmartwatch-phone-alarms)；此快捷方式是另一种静音方式，只需按一下。可以创建一个快捷方式来延后 AAPS 的警报。通过手表静音声音既方便又快捷，无需伸手拿手机。注意：您仍然需要查看手机上的警报消息并做相应处理，但可以稍后再查看。如果您的手表有两个按键，可以为 `AAPS Snooze Alert`（AAPS 警报延后）程序指定一个按键。

要在 Samsung Watch 4 上关联按键，请进入 `Settings > Advanced Features > Customize Buttons > Double press > AAPS Snooze Alert`（设置 > 高级功能 > 自定义按键 > 按两次 > AAPS 警报延后）

在带小工具的表盘上，设为 **AAPS 警报延后** 的 **应用快捷方式**（App shortcut）小工具点击一下即可起到同样的作用。[小工具表盘的另一种设置](#wearos-complications-watchface-setup)将右上角的位置用于此功能。

### 延后 xDrip 警报

如果您使用 xDrip，并且在手表上安装了 xDrip，“AAPS 警报延后”快捷方式也会延后所有 xDrip 警报。

## 性能和电池续航建议

Wear OS 手表是电量非常有限的设备。手表表壳的大小限制了内置电池的容量。尽管在硬件和软件方面取得了最近的进步，Wear OS手表仍然需要每天充电。

如果实际电池续航不到一天（从早到晚），以下是一些排查问题的建议。

主要的耗电来源有：

* 开启背光的活动显示（LED 屏幕）或全亮度模式（OLED 屏幕）
* 屏幕渲染
* 蓝牙无线通讯

由于我们不能在通讯上妥协（我们需要最新的数据），又希望显示最新的数据，所以大部分优化可以在 *显示时间* 方面进行：

* 原厂表盘通常比从商店下载的自定义表盘优化得更好。
* 最好使用在非活动/调暗模式下减少显示数据量的表盘。
* 混合使用其他小工具时要注意，例如第三方天气小工具或其他使用外部数据源的小工具。
* 从较简单的表盘开始。一次只添加一个小工具，并观察它们对电池续航的影响。
* 在表盘上使用深色主题。在 OLED 显示屏上，亮起的像素越少，耗电越少，烧屏也越少。
* 检查在您的手表上哪种方式表现更好：AAPS 原厂表盘，还是带 AAPS 小工具的其他表盘。
* 观察几天，在不同的活动情况下比较。大多数手表会在瞥视、移动和其他使用相关触发条件下激活显示屏。
* 检查影响性能的全局系统设置：通知、背光/活动显示超时、GPS 何时启用。
* 查看[已测试的手机和手表列表](#Phones-list-of-tested-phones)，并[询问社区](../GettingHelp/WhereCanIGetHelp.md)，了解其他用户的经验和反馈的电池续航时间。
* **我们无法保证表盘或小工具上显示的数据是最新的**。最终，何时更新表盘或小工具由 Wear OS 决定。即使AAPS应用请求更新，系统也可能会为了节省电量而决定推迟或忽略更新。当手表电量不足且有疑问时，请务必通过手机上的主AAPS应用进行再次确认。

(Watchfaces-troubleshooting-the-wear-app)=

## 手表应用故障排除

如果手表不显示数据或显示旧数据，请先检查手表与手机之间的连接，请参阅[AAPS 手表与 AAPS 手机通讯故障排除](#wear-os-watch-phone-communication)。对于 Wear OS 5 手表，另请参阅[Wear OS 5 的常规故障排除建议](#wear-os-5-troubleshooting)。小工具不更新的原因与卡片或表盘不更新的原因相同，因此请先检查那些方面。

## 还有更多 AAPS 自定义表盘

您可以在[这里](../ExchangeSiteCustomWatchfaces/index.md)下载其他用户制作的自定义表盘 ZIP 文件。

## 制作您自己的表盘

如果您想制作自己的表盘，请按照[这里的指南](../ExchangeSiteCustomWatchfaces/CustomWatchfaceReference.md)操作。

制作好自定义表盘后，您可以与他人分享您自己的 **AAPS** 自定义表盘：可以通过 GitHub 上的拉取请求（Pull Request）将 zip 文件上传到 "ExchangeSiteCustomWatchfaces" 文件夹。在合并拉取请求时，文档团队会提取 CustomWatchface.png 文件，并在其文件名前加上 ZIP 文件的文件名。

(WearOsSmartwatch-complications-watchface-download)=

## 制作您自己版本的小工具表盘

**AAPS** 在 Wear OS 6 上安装的 **小工具表盘**（请参阅[AAPS 安装的表盘](#wearos-aaps-v4-watchface)）是用 Samsung 的 **Watch Face Studio** 制作的。它的项目文件可以免费下载，因此您可以按自己的喜好修改它，或者在 **AAPS** 不会安装它的 Wear OS 5 或更早版本的手表上使用它：

[小工具表盘（AAPS V4），zip](https://github.com/openaps/AndroidAPSdocs/raw/refs/heads/master/docs/_static/wearos/Complications_watchface_AAPS_V4.zip)

该 zip 文件包含四个文件：

* `AAPS V4_0_2.wfs`：项目文件。在 [Watch Face Studio](https://developer.samsung.com/watch-face-studio/download.html) 中打开它，修改您想要的内容，然后从那里安装到手表上。
* `com.watchfacestudio.aapsv4.apk`：原样的表盘，可以用 [adb](https://developer.android.com/tools/releases/platform-tools) 直接安装：在手表通过 ADB 调试连接后运行 `adb install com.watchfacestudio.aapsv4.apk`。
* `README.txt`：两种推荐的小工具设置，与 [Wear OS 页面](#wearos-complications-watchface-setup)上的相同。
* `AAPS V4.png`：预览图。

```{note}
**这不是自定义表盘**

此 zip 文件不是可以在 **手表** 插件中用 **加载表盘** 加载的自定义表盘，手机也无法安装它。必须先解压，然后用 Watch Face Studio 或 adb 安装到手表上，方法如上。
```