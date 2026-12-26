(v4-changes)=
# AAPS v4 中的变化

本页汇总了 **AAPS** v3 与 v4 之间值得注意的**行为变化**（工作方式不同、位置移动或已被移除的功能），让现有用户知道更新后会遇到什么。另请参阅[发布说明](ReleaseNotes.md)和[更新手册](UpdateToNewVersion.md)。

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 已被移除

**AAPS** v3 带有**两个** Nightscout 同步插件：

- **NSClient**：旧版客户端（使用旧的 Nightscout REST / socket.io API，也称为 *“v1”*），以及
- **NSClientV3**：用于较新的 Nightscout **API v3** 的客户端。

在 **AAPS** v4 中，旧版 **NSClient (v1)** 插件已被**移除**。只剩下 **NSClientV3** 用于与 Nightscout 同步。

```{admonition} What you need to do
:class: important
如果您（或您的 **AAPSClient** 关注者）仍在使用旧的 **NSClient (v1)** 插件进行同步，请在更新之前或之后切换到 **NSClientV3**：

- 打开 **[配置](../SettingUpAaps/ConfigBuilder.md) → 通讯 → NSClientV3**。
- 输入您的 **Nightscout URL** 和**访问令牌**（NSClientV3 使用访问令牌，*而不是*旧的 API 密钥，请参阅[创建令牌](https://nightscout.github.io/nightscout/security/#create-a-token)）。
- 您的 Nightscout 网站必须支持 **API v3**（Nightscout 15 或更高版本）。从 **AAPS** 4.0.2 起，必须使用 Nightscout **15.0.9** 或更高版本，请参阅[食物通过 Nightscout 共享](#v4changes-food-sync)。
- 在两部手机上，websockets 对于通过 **AAPSClient** 进行远程控制都是**必需的**。从 **AAPS** 4.0.2 起没有相关设置，请参阅[主手机只向 Nightscout 上传数据](#v4changes-nightscout-upload-only)。
- **完全同步**不接收由 **NSClient (v1)** 写入 Nightscout 的数据，请参阅[主手机只向 Nightscout 上传数据](#v4changes-nightscout-upload-only)。
```

这只影响应用与 Nightscout 通讯的方式；您在 Nightscout 上的数据不变。

---

## 底部导航栏：治疗、情景和管理

在 **AAPS** v3 中，您通过一排**标签页**（主界面、手动操作、治疗……）在应用中切换，而且一些功能是需要在配置构建器中启用的**插件**（**手动操作**、**自动化**、**食物**……）。

在 **AAPS** v4 中，标签页没有了，配置构建器中用于把插件显示为标签页的眼睛复选框也没有了。主屏幕是**主界面**，**底部导航栏**为您提供三个面板。**手动操作、自动化和食物不再是插件**：在[配置](../SettingUpAaps/ConfigBuilder.md)（改名后的配置构建器）中没有需要启用的内容；它们的功能现在位于这些面板中。

(v4changes-treatments)=
### 治疗：输入和输注

**治疗**面板用于记录或输注治疗：**大剂量向导**、**胰岛素**（手动大剂量）、**碳水化合物**、**治疗**（胰岛素和碳水化合物一起）、**校准**、**CGM**（在配置了 CGM 应用时打开它），以及您的**[快速向导](../DailyLifeWithAaps/QuickWizards.md)**。

![治疗底部面板](../images/v4/BehavioralChanges/treatments_sheet.png)

在 **Wear OS 手表**上，相同的治疗通过手表的 **AAPS 菜单**输入（大剂量向导 / 计算器、扩展碳水、治疗……）：

![手表 AAPS 菜单中的治疗操作](../images/v4/BehavioralChanges/treatments_watch.png)

### 情景

您的情景预设：请参阅[情景](../DailyLifeWithAaps/Scenes.md)。

(v4changes-manage)=
### 管理：管理和激活

**管理**面板用于管理和激活其他所有内容：**[配置文件](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**、**胰岛素设置**（您的胰岛素配置）、**[临时目标](../DailyLifeWithAaps/TempTargets.md)**、**[快速向导](../DailyLifeWithAaps/QuickWizards.md)**预设、**[情景](../DailyLifeWithAaps/Scenes.md)**、**自动化**、**食物**、**部位轮换**、**胰岛素泵**、**[已授权的客户端](../RemoteFeatures/ClientMasterControl.md)**，以及以前位于*手动操作*标签页上的泵操作（**扩展大剂量**、**取消临时基础率**、**充盈/填充**、**传感器植入**、**泵电池更换**）。

![管理底部面板](../images/v4/BehavioralChanges/manage_sheet.png)

您现有的所有自动化规则和食物条目都会保留；只是进入这些功能的方式变了。

(screens-action-tab)=
#### “手动操作”标签页去哪了？

**AAPS** 3.x 有一个“手动操作”标签页。在 **AAPS** 4 中，它的功能位于其他地方：

* **配置文件切换**和**配置文件百分比**：点击主界面上的[配置文件名称](#aaps-screens-profile--target)，或使用**管理 → 配置文件**。请参阅[更改配置文件百分比](#ProfileSwitch-change-percentage)。
* **临时目标**：点击主界面上的[目标](#aaps-screens-profile--target)，或使用**管理 → 临时目标**。
* **充盈/填充**、**传感器植入**、**指血检查**和其他护理记录条目：在展开的[状态面板](#aaps-screens-careportal)中、在**管理**中，或作为[快速启动器](../DailyLifeWithAaps/QuickLaunch.md)按钮。
* **历史浏览**、**统计**（TDD）：在**菜单**（☰）中。

```{admonition} Profile switch and profile percentage
:class: note
在 **AAPS** v3 中，长按配置文件名称会打开配置文件切换对话框（百分比、持续时间、活动临时目标）。在 **AAPS** v4 中，请**点击**配置文件名称（或使用**管理 → 配置文件**），然后点击右下角的圆形 **▶** 按钮，打开相同的设置。请参阅[更改配置文件百分比](#ProfileSwitch-change-percentage)。
```

---

(v4changes-read-only-management)=
## 设置保护现在也会锁定管理界面

在 **AAPS** v3 中，[设置保护](#Preferences-settings-protection)只在您打开设置时要求输入密码。即使没有密码，您仍然可以在**本地配置文件**标签页中添加或编辑配置文件。

在 **AAPS** v4 中，设置保护也涵盖管理界面上的编辑：**配置文件**、**胰岛素设置**、**临时目标**和**快速向导**。如果您的设置已锁定，这些界面会以**只读**方式打开：

- 您可以浏览条目，并**▶ 激活**或使用它们。
- **添加 / 编辑 / 克隆 / 删除**按钮会被**隐藏**。只有顶部栏中的**✏️ 铅笔**表示您可以解锁编辑。

![只读的配置文件界面：底部只有“激活”，顶部栏中有铅笔](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
若要添加、编辑、克隆或删除条目，请点击顶部栏中的 **✏️ 铅笔**，然后输入您的设置密码（或使用生物识别）。按钮随即出现。

如果您不需要保护设置，可以在**设置 → 保护**中关闭设置保护。
```

---

(v4changes-active-insulin)=
## 正在使用的胰岛素无法编辑

在 **AAPS** v3 中，您可以随时更改正在使用的胰岛素的 DIA。

在 **AAPS** v4 中，**管理 → 胰岛素设置**中标有**激活**的胰岛素会显示为灰色：您不能编辑或删除它。

升级时，**AAPS** 会保留您的 v3 配置文件切换中已存储的胰岛素和 DIA。如果它发现旧记录中胰岛素已知但 DIA 未知，就会为这些记录使用默认 DIA，并显示一次消息，例如*较旧记录没有胰岛素持续时间，因此对 Lyumjev 使用了 9.0 小时。请检查您的胰岛素设置——已迁移的记录之后不会更新。*看到该消息时，请检查您的胰岛素设置。

当您[导入](#ExportImportSettings-import-from-aaps-3)从 **AAPS** 3.x 导出的设置时，该备份中的胰岛素不会导入。导入后，请在**管理 → 胰岛素设置**中检查标有**激活**的胰岛素。

```{admonition} What you need to do
:class: important
若要更改 DIA 或峰值，请用 **+** 添加一个新的胰岛素，调整它，保存，然后 **▶ 激活**它。请参阅[更换正在使用的胰岛素](#Config-Builder-insulin-change-active)。
```

---

(v4changes-remote-control)=
## AAPSClient 远程控制需要配对

在 **AAPS** v3 中，**AAPSClient** 通过向 Nightscout 写入护理记录治疗来控制 **AAPS**，并且不能输注大剂量。

在 **AAPS** v4 中，客户端和主手机只需**配对**一次，并且每条命令都经过签名。主手机会检查并确认每条命令，客户端现在也可以输注大剂量。

- 每个客户端都有一个**[角色](#client-master-control-roles)**，用于限制它可以做什么。
- 直接在 Nightscout 中输入的治疗和更改（网站、其他应用）不再被应用，请参阅[主手机只向 Nightscout 上传数据](#v4changes-nightscout-upload-only)。
- 每个客户端都会获得一个**[自己的 Nightscout 令牌](#client-master-control-own-token)**，只带有它需要的权限。

```{admonition} What you need to do
:class: important
在主手机上，请开启**允许客户端控制**（默认关闭）。将每个 **AAPSClient** 与主手机配对：请参阅[主机 ↔ 客户端控制](#client-master-control)。如果主手机上有管理员令牌，主手机会显示一个二维码，扫描一次即可设置并配对客户端。如果您以前在 Nightscout 网站上输入治疗，请改为在已配对的客户端上输入。
```

---

(v4changes-nightscout-upload-only)=
## 主手机只向 Nightscout 上传数据

{bdg-info}`AAPS 4.0.2+`

在 **AAPS** 4.0.1 及更早版本中，您可以在 NSClient 设置中选择 **AAPS** 向 Nightscout 上传什么，以及从中接收什么。客户端控制开启时，主手机处于*强化模式*，不接收来自 Nightscout 的更改。

从 **AAPS** 4.0.2 起，这是主手机唯一的工作方式：

- 主手机把所有数据**上传**到 Nightscout，包括血糖。设置“**上传数据到 NS**”、“**上传血糖数据到 NS**”（位于血糖来源中）、所有“**从 NS 接收……**”设置以及“**使用 websockets**”已移除。
- 它只从 Nightscout 接收血糖（当 **NSClient 血糖**是其血糖来源时）、食物列表以及**完全同步**的数据。在 Nightscout 网站或其他应用中进行的治疗、临时目标、配置文件更改、运行模式更改和删除操作不会被应用。
- **允许客户端控制**默认**关闭**，在简单模式下也是如此。它位于**管理 → 已授权的客户端**，以及 NSClient 设置的**远程控制**下。已有配对客户端的主手机会保持它开启。
- 只有在**允许客户端控制**开启或 Nightscout 是其血糖来源时，主手机才会保持 websocket 连接。否则它每 5 分钟检查一次 Nightscout，并且不显示 Nightscout 警报和通告。
- **完全同步**只接收由 **AAPS** 主机写入 Nightscout 的数据。来自其他应用的数据，以及通过旧的 Nightscout API v1 写入的数据（例如由 **NSClient (v1)** 或 Nightscout 配置文件编辑器写入），不会被接收。如需一次性接收所有数据，请在启动**完全同步**之前，在 `AAPS/extra` 中放入一个名为 `full_sync_all` 的空文件。请参阅[主机从 Nightscout 接收什么](#client-master-control-hardened-mode)。
- **AAPSClient** 和以前一样，从 Nightscout 接收所有数据。

更新后，**AAPS** 和 **AAPSClient** 会显示一次通知，说明这一变化。新安装的应用不会显示该通知。

```{admonition} What you need to do
:class: important
如果您以前在 Nightscout 网站或其他应用中输入治疗、临时目标或配置文件更改，请改用已配对的 **AAPSClient**：在主手机上开启**允许客户端控制**并配对客户端，请参阅[主机 ↔ 客户端控制](#client-master-control)。
```

---

(v4changes-food-sync)=
## 食物通过 Nightscout 共享

{bdg-info}`AAPS 4.0.2+`

在 **AAPS** 4.0.1 及更早版本中，食物列表只能通过**完全同步**从 Nightscout 获取，在 **AAPS** 中进行的食物更改不会传到 Nightscout。

从 **AAPS** 4.0.2 起：

- 在 Nightscout 中添加或更改的食物无需**完全同步**即可传到 **AAPS**。
- 主手机会把食物更改上传到 Nightscout。它是唯一向 Nightscout 写入食物的手机。
- 角色为**照护者**或更高的已配对 **AAPSClient** 通过主手机更改食物，与更改其他记录的方式相同。如果客户端未配对、无法连接到主手机或角色较低，其食物列表为只读。
- 在 Nightscout 中（而不是在 **AAPS** 中）删除的食物可能会留在主手机上。请在 **AAPS** 中删除食物。
- **AAPS** 需要 Nightscout **15.0.9** 或更高版本。如果 Nightscout 版本较旧，对于在 Nightscout 食物编辑器中创建的食物，来自 **AAPS** 的更改可能会失败，并且食物编辑器仍会显示 **AAPS** 已删除的食物。此时 **AAPS** 会显示提示*“不支持 Nightscout …”*。同步会继续进行。

```{admonition} What you need to do
:class: important
更新 **AAPS** 之前，请先将您的 Nightscout 网站更新到 15.0.9 或更高版本，请参阅[更新您的网站](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version)。
```

---

## 重复的血糖数据现在会将闭环切换为低血糖暂停

当 **AAPS** 两次收到相同的血糖读数时（底部栏中血糖来源快捷方式上的红色警告标记），它无法可靠地计算您的趋势，因此会停止输注矫正胰岛素。

在 **AAPS** v3 中，这是在后台悄悄发生的：您的闭环仍显示为**闭环**，尽管它已经不能再进行矫正。

在 **AAPS** v4 中，这一变化是可见的。闭环会被切换到**低血糖暂停**模式，闭环对话框会告诉您原因：*“因血糖来源中存在重复数值而进入 LGS 模式”*。 **AAPS** 仍然可以降低或暂停您的基础率，以保护您免受低血糖。

```{admonition} What you need to do
:class: important
找到并删除重复的读数：请参阅[血糖警告标志](#aaps-screens-bg-warning-sign)。

删除后，**AAPS** 仍会停留在**低血糖暂停**模式。 It does not go back to **Closed Loop** on its own: tap the BG circle on the main screen and select **Closed Loop** again.
```

---

(v4changes-tidepool)=
## Tidepool：数据现在显示在设备名称 AAPS 下

在 **AAPS** v3 中，上传到 [Tidepool](../SettingUpAaps/Tidepool.md) 的数据在 Tidepool 中显示在另一个设备名称下。

在 **AAPS** v4 中，数据显示在设备名称 **AAPS** 下。更新后，**AAPS** 会在 Tidepool 中开始一个新的数据集。您的旧数据仍以旧设备名称保留在 Tidepool 中。

```{admonition} What you need to do
:class: important
通常无需任何操作：新数据会直接显示在 **AAPS** 下。

当旧数据仍在 Tidepool 中时，**不要**运行“**完全同步**”：否则相同的数据会出现两次。如果您希望所有数据都显示在新名称下，请先在 [Tidepool 界面](#tidepool-menu) 上使用“**清除所有数据**”按钮（它也会删除 **AAPS** 上传的旧数据），然后运行“**完全同步**”。只有仍存储在您手机上的 **AAPS** 中的数据才能再次上传。
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
