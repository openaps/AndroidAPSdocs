# 时区更改和夏令时

当手机的时区改变时，**AAPS** 会在更改后约 10 秒，从头重新计算过去的 **IOB**、基础率和灵敏度。在计算期间，主界面上的图表和数值可能需要一点时间才能更新。

(timezone-traveling-with-pumps)=

## Omnipod Dash 的时区更改

* 在 **管理 → 泵** 中刷新泵的状态
* 临时选择另一个 **配置文件**，然后切换回原来的或您想要的 **配置文件**

## DanaR、韩国版 DanaR 的时区更改

手机更改时区没有问题，因为泵不使用历史记录。

(timezone-traveling-danarv2-danars)=

## DanaRv2、DanaRS、Dana-i 的时区更改

这些泵需要特别注意，因为 **AAPS** 使用泵中的历史记录，而泵中的记录没有时区标记。**这意味着，如果您更改手机的时区，记录会以不同的时区被读取，并且会重复。**

为避免这种情况，有两种可能的方法：

### 选项1：保持家乡时间并使用时间偏移配置文件

* 在手机设置中关闭“自动确定日期和时间”（手动更改时区）。

* 在整个旅行期间，您的手机必须保持家乡的标准时间。

* 根据家乡时间和目的地时间的时差，对您的 **配置文件** 进行时间偏移。
   
   * 点击主界面上的 **配置文件** 名称，打开[配置文件界面](#ProfileSwitch-manage-v4)
   * 选择您的 **配置文件**，然后点击 **▶ 激活**
   * 根据目的地设置“**时间偏移**”，然后点击 **激活**。
   
   ![带时间偏移的配置文件切换](../images/v4/Profiles/ProfileSwitchTimeShift2.png)
   
   * 例如 维也纳 -> 纽约：**配置文件切换** +6 小时
   * 例如 维也纳 -> 悉尼：**配置文件切换** -8 小时

### 选项2：删除泵的历史记录

* 在手机设置中关闭“自动日期和时间”（手动更改时区）。

When you get off the plane:

* 关闭泵。
* 更改手机时区。
* 关闭手机，打开泵。
* 清除泵中的历史记录。
* 更改泵的时间。
* 打开手机。
* 让手机连接到泵并微调时间。

(timezone-traveling-insight)=

## Insight 的时区更改

驱动程序会自动将泵的时间调整为手机的时间。

Insight还会记录历史条目，记录时间更改的时刻以及从（旧）时间到（新）时间的更改。因此，尽管时间发生了变化，**AAPS** 仍能确定正确的时间。

这可能导致 **每日总剂量（TDD）** 不准确。但这应该不成问题。 

因此，Insight用户无需担心时区变化和时间变化。但这一规则有一个例外：Insight泵配有一个小型的内部电池，用于在更换“真实”电池时供电以保持时间等设置。 If changing battery takes too long this internal battery runs out of energy, the clock is reset and you are asked to enter time and date after inserting a new battery. 在这种情况下，由于无法正确识别时间，AAPS 在计算时会跳过电池更换之前的所有记录。

## Accu-Chek Combo 的时区更改

[Combo 驱动程序](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) 会自动把泵的时间调整为手机的时间。 Combo 不能存储时区，只能存储当地时间，而驱动程序写入泵的正是当地时间。此外，它还在AAPS的本地首选项中存储时区，以便能够将泵的本地时间转换为具有时区偏移的完整时间戳。用户无需执行任何操作；如果Combo的时间与手机的当前时间相差太大，泵的时间会自动调整。

请注意，这需要一些时间，因为它只能在远程终端模式下进行，而该模式通常较慢。这是 Combo 的一个限制，无法克服。

## Medtrum 的时区更改

驱动程序会自动将泵的时间调整为手机的时间。

时区更改会保持历史记录完整，只有 TDD 可能受到影响。在手机上手动更改时间可能导致历史记录和 **IOB** 出现问题。如果您手动更改了时间，请再次检查 **IOB**。

When the time zone or time changes running **TBRs** are stopped.

(time-adjustment-daylight-savings-time-dst)=

## 夏令时（DST）

夏令时的时间调整。

根据您的泵和 CGM 设置，时间跳变可能导致 **AAPS** 无法正常工作。对于某些泵，最好在夏令时生效之前、在您醒着时调整时区，而不是在夜间。

### 大多数泵的夏令时自动调整

* 但是，在夏令时切换（通常从凌晨 1 点起）之后的 3 小时内，**闭环** 会被停用，**AAPS** 会默认使用您 **配置文件** 中设定的基础率。这样做是出于安全原因——由于夏令时更改之前的大剂量被重复记录，**IOB** 可能过高。
* 夏令时生效后，请进行一次 **配置文件切换**，切换到您想要的 **配置文件**，以启用 **闭环**：点击主界面上的配置文件名称，然后点击圆形的 **▶** 按钮（参见[激活配置文件](#ProfileSwitch-manage-v4)）。
* 在夏令时更改之前，您还会在 **AAPS** 主界面上收到一条通知，告诉您 **闭环** 已被临时禁用。此消息出现时没有提示音、振动或类似声音。

如果您使用 **AAPS** 的计算器输注大剂量，除非您确定 **COB** 和 **IOB** 数据完全正确，否则请不要使用这些数据。请小心，在夏令时切换后的几个小时内不要使用此功能。

### Accu-Chek Insight 的夏令时

* 夏令时的更改会自动进行。无需任何操作。

### Accu-Chek Combo 的夏令时

* 夏令时的更改会自动进行。无需任何操作。

### Medtrum 的夏令时

* 夏令时的更改会自动进行。无需任何操作。

### Omnipod Dash 的夏令时

* Either allow **AAPS** to temporarily default to background basal after DST has taken place as explained above.
* Otherwise, if you do not want **AAPS** to temporarily default to background basal overnight, you can change the time zone the day before DST is due to take place to avoid overnight disruption. 注意：此选项可能导致您的 Pod 提前过期。如果选择使用下面的功能，请随身携带备用耗材。

#### 夏令时更改前的操作

1. 关闭手机中所有自动设置手机时区的设置，这样用户就可以改用一个不使用夏令时的时区。如何启用取决于您的智能手机和 Android 版本。
   
   * 有些手机有两个设置：一个用于自动设置时间（最好保持开启），另一个用于自动设置时区（您必须将其关闭：下方截图中 **时区** 下的 **自动设置**）。
   * 遗憾的是，有些 Android 版本只有一个开关，同时启用时间和时区的自动设置。现在你必须将其关闭。

![Screenshot_20260329-110315 (1)](../images/android_date_time_automatic.png)

2. 找一个与您当前所在地时间相同、但不使用夏令时的时区。
   
   * 可以在[https://greenwichmeantime.com/countries](https://greenwichmeantime.com/countries/)找到这些国家的列表。
   * 对于中欧时间（CET），可以选择“布拉柴维尔”（刚果）。把手机的时区改为刚果。

![Screenshot_20260329-111830](../images/android_date_time_manual.png)

3. 在 **AAPS** 中刷新泵，并切换到您想要的 **配置文件**。

4. Check **AAPS's** **IOB** and **COB** and if this is inaccurate disable the **Loop** for at least one DIA or the maximum carb absorption time (**Absorption max time**), whichever is longer.

5. 时钟更改后的操作。在 **IOB** 较低时恢复到当地时区比较好。例如在早餐等进餐前一小时。理想情况下，您的 **COB** 和 **IOB** 都应接近零。