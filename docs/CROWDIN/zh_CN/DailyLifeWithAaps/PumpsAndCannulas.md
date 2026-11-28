# 泵和输注导管

## 更换输注套装：胰岛素储药器和输注管路

以下描述的步骤仅适用于管路泵，不适用于类似Omnipod、Medtrum Nano、Accu-Chek Solo等贴片泵。这个操作有时称为“换管路”（set change）：“完整”更换包括胰岛素储药器和输注导管，“部分”更换只更换输注导管。

贴片泵在自己的激活向导中自行填充和充盈，它们的输注导管已经在体内。 **AAPS** 不为它们提供充盈功能：**管理** 面板和快速启动器中不显示 **充盈/填充**。 The exception is the [Equil](../CompatiblePumps/Equil5.3.md), which can be taken off its base plate and primed into the air. 请参阅[兼容的胰岛素泵](../Getting-Started/CompatiblePumps.md)中您的泵的页面。

通过**AAPS**无法进行物理储药器的更换，必须通过泵本身直接进行。一旦完成，这些更换需要在**AAPS**中手动记录。

(pumps-cannulas-changing-reservoir-and-cannula)=
### 更换胰岛素储药器和输注管路的指引

1. 在 **AAPS** 中断开泵连接：点击主界面上的[闭环图标](#AapsScreens-loop-status)，选择 **断开泵连接** 1 小时。图标会变成灰色的插头图标，表示泵已断开。

2. 进行更换胰岛素储药器的实际操作：手动把胰岛素泵取下，根据生产商的操作指引更换胰岛素储药器和输注管路

3. 排气/给管路充盈胰岛素：这步请在泵上操作完成请务必消除管路中的任何气泡。

4. 把新的留置针打入身体并和新的管路进行连接一旦插入管路并拔出针头后，连接的套管现在会有一个小的气泡，这个气泡也需要进行排气处理。 To announce this in **AAPS** and prime the site: open **Prime/Fill** (in the expanded status panel on the main screen, in the **Manage** sheet, or as a [QuickLaunch](QuickLaunch.md) button) and tick **Record pump site change** and/or **Record insulin cartridge change** as appropriate to record the change. 现在点击默认的输注导管充盈量（通常约为 0.3 U，但请检查这个值对您的输注导管是否正确），然后选择 **确定**。阅读摘要信息，然后点击 **确定** 确认执行充盈。

   ![使用管路泵时，管理面板中的充盈/填充](../images/v4/Screens/manage_sheet_tube_pump.png)


5. 在 **AAPS** 中重新连接泵：点击灰色插头图标，选择 **重新连接泵**，继续闭环。

### 有关胰岛素/管路更换的有用信息

* 记录泵位置变更会把 Autosens 重置为 100%。它还会重置 **AAPS** 主界面上对应的输注导管/胰岛素状态灯和使用时间。

* 您可以在 **充盈/填充** 设置中设置或调整默认充盈量：在主界面的搜索栏中输入 "prime" 即可打开（请参阅[首选项](../SettingUpAaps/Preferences.md)）。查看您的管路盒中的使用手册，了解应该为您的管路和留置针充盈多少单位（取决于针长和管长）。

* **AAPS** 计算活性胰岛素（IOB）时，不计算用充盈功能输注的胰岛素。这些胰岛素在[治疗历史](#aaps-screens-treatments)中标记为 "Prime"（充盈）。
* **Prime/Fill** also works while the pump is [disconnected](#pumps-cannulas-disconnecting) in **AAPS**, so you do not need to reconnect the pump before priming a new set. It is refused only while the pump itself reports that it is suspended.

* 泵断开期间直接从泵输注的大剂量，**AAPS** 也不会计算在内。如果您在 **AAPS** 中泵已断开时直接从泵输注了大剂量，重新连接泵后，您可以在 **胰岛素** 对话框中登记这些胰岛素（不输注）（请参阅下文[在不实际输注的情况下登记已输注的胰岛素](#pumps-cannulas-announce-insulin)）。

### 留置针、底板、管路和/或泵的问题

如果您确定在一段时间内没有得到任何胰岛素，而 **AAPS** 却记录为已输注，并且您确切知道问题何时开始（_例如_您取下输注导管后，发现输注导管在植入时已经弯折），您可以在 **AAPS** 中更正。但请注意，胰岛素实际上可能已经输注，只是由于某种原因起效较慢。

```{admonition} Caution - Risk of Hypoglycemia
:class: danger
从 **AAPS** 中删除胰岛素输注记录时必须极其小心，因为胰岛素可能 _已经_ 输注了。删除后，请在接下来的 24 小时内密切监测血糖。
```

要删除您确定没有输注的大剂量和 SMB，请打开 **菜单**（☰），选择[治疗历史](#aaps-screens-treatments)，在 **碳水与大剂量** 标签页上，从问题发生的时间点开始，谨慎地删除记录的大剂量。这会更正活性胰岛素（IOB）的值，这个值对 **AAPS** 的计算非常关键。现在回到主界面，您会看到 IOB 已经减少。请注意，您无法删除 **AAPS** 计算为已输注的基础胰岛素，因此 **AAPS** 仍会将其计算在内。

在不太明显的胰岛素输注问题中，_例如_渗漏、堵塞或隧道效应（胰岛素沿导管流出），您不确定问题何时开始，或者认为部分胰岛素已经输注，这时您需要非常小心。您可能通过“闻到”胰岛素的气味、看到胶贴潮湿、遇到高血糖值或收到警报来发现这些问题。因为您永远不会知道有多少胰岛素进入了皮肤（这些胰岛素可能过一段时间才开始起效），所以很难确定需要从当前活性胰岛素（IOB）值中减去多少胰岛素。一种方法是：在解决胰岛素输注问题后，暂停闭环 5 小时（或您的胰岛素作用持续时间），然后再恢复闭环。这将确保在您重新启动闭环时，IOB是正确的。

(pumps-cannulas-disconnecting)=
## 断开泵进行淋浴或活动

如果您为了淋浴、洗澡、游泳、接触性运动或其他活动而取下泵，您必须让**AAPS**知道没有输送胰岛素，以保持IOB的正确性。可以通过主界面上的[闭环图标](#AapsScreens-loop-status)断开泵：点击它，选择 **断开泵连接** 和您需要的时长。如果活动时间比计划的长，请再次打开同一个对话框，在 **断开泵连接** 下选择新的时长：断开时间会延长，新的时长从现在开始计算。您不需要先重新连接。

由于泵断开时您没有接收到任何胰岛素，因此您应该每两小时重新连接一次，以补充缺失的基础胰岛素。您可以这样做：连接泵，把缺失的基础胰岛素量（_例如_过去两小时的量）作为大剂量输注，然后再断开。这有助于避免胰岛素严重缺乏，从而可能导致糖尿病酮症酸中毒（DKA）。如果活动期间重新连接泵不方便（输注导管部位被潜水衣覆盖_等_），可以考虑改用胰岛素笔注射。这次手动注射可以记录在 **AAPS** 中，而且不必在注射时立即记录（只需记下注射时间），因为重新连接泵时，您可以登记这些胰岛素，并把时间改回实际注射的时间。

(pumps-cannulas-announce-insulin)=
## 在不实际输送胰岛素的情况下宣布已输送胰岛素

To announce insulin delivered from the pump either while **AAPS** was disconnected, or from pen injections: open the [Insulin dialog](#aaps-screens-buttons-insulin) (**Treatments** in the bottom navigation, or a QuickLaunch button), enter the amount in units and enable **Bolus will be recorded only (not delivered by pump)**. 然后，**时间** 一行（设为 **现在**）可以记录实际注射时间：如果刚刚注射，可以不用管它。如果大剂量是一段时间以前注射的，请用 **-** 把时间往前调（_例如_ -30 分钟），或者点击箭头展开这一行，选择准确的日期和时间。然后，**AAPS**将考虑胰岛素作用持续时间，并相应地计算系统中剩余的胰岛素量。

如果您作为照护者使用 **AAPS**，可以通过[短信指令](../RemoteFeatures/SMSCommands.md)很方便地远程断开（和重新连接）泵，例如使用 "pump disconnect 120" 和 "pump connect 120" 这样的指令。远程断开的持续时间范围为1-120分钟（在此示例中为120分钟）。如果**AAPS**手机对您来说不方便访问（例如，被埋在正在跑向游泳综合体的孩子的泵带中，或被青少年紧密守护或正在使用），这将非常有用。

## 活动后重新连接泵

长时间断开连接（1-2小时）后，**AAPS**计算出您现在IOB为负值是很常见的。当您重新连接泵时，根据偏好/当前血糖水平/计划的食物或后续活动，您可以：

a) 只需在**AAPS**中重新连接泵（灰色变为绿色，表示闭环），并让**AAPS**重新开始输送胰岛素

_或_

b) 如果您想更积极一些（例如血糖正在升高），可以打开[大剂量向导](#aaps-screens-bolus-wizard)，按 0 克碳水化合物计算大剂量，把计算出的缺失胰岛素立即作为大剂量输注。

您偏好的策略高度个性化，最好通过试错来确定。


(Aapsscreens-site-rotation)=
## 部位轮换

**管理 → 部位轮换** 会以查看模式打开部位轮换对话框：

- 用顶部的两个按钮（输注导管图标和传感器图标），您可以只显示输注导管部位、只显示传感器部位，或者两者都显示
- All Cannula change and Sensor change events from the past 45 days are available.
- 点击一个部位区域，或点击下方列表中的一条记录，列表就只显示所选区域的记录。所选区域会以浅绿色高亮显示。
- 点击记录旁边的 **铅笔** 图标，打开编辑视图，更新它的部位、箭头或备注

![查看模式](../images/SiteRotation/ViewMode.png)

- **齿轮** 图标（右上角）打开设置：**部位轮换配置** 会打开一个对话框，您可以在其中选择 **男性**、**女性** 或 **儿童**；**管理泵部位轮换** 和 **管理 CGM 部位轮换** 开关用于选择您要管理哪些部位。

![设置](../images/SiteRotation/Settings.png)

![部位轮换配置对话框](../images/SiteRotation/Type.png)

*Note: this setting decides whether the Site Rotation dialog (Edit mode) opens automatically when a new entry is made with the "Prime/Fill" button or the "Sensor Insert" button.*

- 如果是直接在泵上更换的部位，您需要打开查看模式，编辑新记录，选择部位和箭头

编辑模式可以为所选记录选择部位、箭头和备注：

- 正在编辑的记录显示在人体图下方，并带有类型图标（输注导管或传感器）
- 正面和背面视图并排显示：点击您放置的位置
- Once a site is selected (highlighted in green), the list below shows all entries made in this site in the past 45 days.

![编辑模式](../images/SiteRotation/EditMode.png)

- 您可以点击记录右侧的箭头图标，添加一个可选的箭头：**选择箭头** 对话框可以让您指定更细的位置或 Pod 的方向

![位置](../images/SiteRotation/EditModeSub.png)

- 您还可以为所选部位添加 **备注**
- 点击 **保存** 图标（右上角）记录该部位

可以在图片上直接筛选，或点击列表中的一条治疗事件进行筛选 要取消筛选，只需点击图片上任何部位以外的地方

![筛选](../images/SiteRotation/Filtering.png)
