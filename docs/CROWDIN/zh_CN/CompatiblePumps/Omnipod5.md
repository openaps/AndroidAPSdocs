(omnipod5)=
# Omnipod 5

本说明介绍如何在 **AAPS** 中使用 **Omnipod 5** Pod。

```{admonition} In development
:class: warning
Omnipod 5 驱动程序仍在开发中。它还不属于任何已发布的 **AAPS** 版本，只能在测试构建版本中运行。本页中的界面和步骤在发布前仍可能改变。
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## AAPS 如何使用 Omnipod 5

Omnipod 5 驱动程序的工作方式与 [Omnipod DASH 驱动程序](../CompatiblePumps/OmnipodDASH.md)几乎相同：

- **AAPS** 通过手机的蓝牙连接 Pod。不需要 RileyLink 或其他桥接设备。
- **AAPS** 只在发送命令（例如大剂量或 **TBR**）或读取 Pod 状态时才连接，完成后立即断开。
- **AAPS** 像控制普通泵一样控制 Pod：它设置基础率、**TBR**、大剂量和 **SMB**。 Pod 自带的自动模式从不使用。
- 剂量和限制与 DASH 相同：大剂量步长 0.05 U，基础率步长 0.05 U/h（最小 0.05 U/h），**TBR** 最高 30 U/h，最长 12 小时。
- 不支持扩展大剂量。

与 DASH 的主要区别是**个人证书**。 **AAPS** 需要它才能与 Omnipod 5 Pod 配对。您只需在激活第一个 Pod 之前用您的 GitHub 账户登录一次来获取它（见[获取您的 Omnipod 5 证书](#omnipod5-certificate)）。

(omnipod5-requirements)=
## 要求

- Omnipod 5 Pod。
- 一部支持低功耗蓝牙（Bluetooth Low Energy）的兼容 Android 手机（见[手机](../Getting-Started/Phones.md)）。
- 包含 Omnipod 5 驱动程序的 **AAPS** 构建版本。
- 一个已验证电子邮件地址、注册至少 7 天的 [GitHub 账户](#omnipod5-github-account)。
- 第一次激活 Pod 时，手机需要连接互联网。
- 一个受支持的[连续血糖监测（CGM）](../Getting-Started/CompatiblesCgms.md)设备，像平常一样连接到 **AAPS**。

### 安全第一

在没有以下物品时，请不要第一次将 **AAPS** 连接到 Pod：

1. 备用 Pod（3 个或更多）。
2. 备用胰岛素和注射用品。
3. 一个可用的 Omnipod 5 控制器或 App，以防 **AAPS** 出现故障。

### Pod 只与 AAPS 通讯

激活 Pod 的设备是唯一能控制它的设备。一旦 **AAPS** 激活了某个 Pod，您就不能再用 Omnipod 5 控制器或 App 控制这个 Pod。仍请保留您的控制器或 App，作为下一个 Pod 的备用方案。

### 没有 AAPS 时 Pod 也会继续输注胰岛素

激活时，**AAPS** 会把您当前激活的[**配置文件**](../SettingUpAaps/YourAapsProfile.md)中的基础率写入 Pod。 **AAPS** 设置的 **TBR** 只运行一段有限的时间。如果手机与 Pod 失去联系，**TBR** 结束后 Pod 会回到这些基础率。

### 配置文件限制

与 DASH 相同的限制适用：

- **AAPS** 配置文件只支持从整点开始的基础率。从 09:30 开始的基础率必须移到 09:00 或 10:00。
- **配置文件**中不支持 0 U/h 的基础率。请改用零临时基础率（**TBR**）、**断开泵连接**或**暂停闭环**。

(omnipod5-select)=
## 在 AAPS 中选择 Omnipod 5

1. 打开主界面左上角的**菜单**（☰），选择**配置**。
2. 点击 **胰岛素泵**，然后选择 **Omnipod 5**（*“Omnipod 5 的泵集成。”*）。
3. **Omnipod 5** 卡片上现在显示两个按钮：
   - **设置**打开 [Omnipod 5 设置](#omnipod5-settings)。
   - **打开插件**打开 [Omnipod 5 泵界面](#omnipod5-pump-screen)。

![在“配置 > 胰岛素泵”中选择的 Omnipod 5 插件](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Omnipod 5 泵界面

通过 **管理** > **胰岛素泵** 打开它，或点击 **Omnipod 5** 卡片上的 **打开插件**。在这里您可以激活和停用 Pod、刷新 Pod 状态以及查看 Pod 历史。

没有激活的 Pod 时，**Pod状态** 字段显示 **没有活动的 Pod**，并显示 **激活Pod** 按钮：

![没有激活 Pod 时的 Omnipod 5 泵界面](../images/v4/Pumps/omnipod5_pump_screen.png)

有激活的 Pod 时，界面显示 Pod 信息和 **停用Pod** 按钮：

![有激活 Pod 时的 Omnipod 5 泵界面](../images/v4/Pumps/omnipod5_pump_screen_active.png)

字段和按钮与 DASH 泵界面相同：见[字段](#omnipod-dash-tab)及其下方的按钮列表。几点说明：

- **输注状态**只在工程模式构建版本中显示。
- 在 Pod 剩余胰岛素少于 50 单位之前，**储药器**显示 *超过 50.00 U 剩余*。之后它显示准确的剩余量。
- Pod 出现故障后，**PDM 通知**字段会像 Omnipod 5 App 那样显示该故障，例如 *检测到堵塞*、*Pod 胰岛素已用完*、*Pod 已过期*、*Pod 已关闭*或 *Pod 错误*。
- 没有暂停 Pod 的按钮。如需暂时停止输注胰岛素，请设置零临时基础率（**TBR**）。

右上角的 **设置**（齿轮）图标打开 [Omnipod 5 设置](#omnipod5-settings)。

(omnipod5-certificate)=
## 获取您的 Omnipod 5 证书

**AAPS** 需要一个个人证书才能与 Omnipod 5 Pod 配对。您只需用 GitHub 登录一次来获取它。之后，您可以在没有互联网连接的情况下激活新的 Pod。

您不必自己开始这一步：当您按下 **激活Pod** 而还没有安装证书时，**AAPS** 会先打开 **导入证书** 界面。

(omnipod5-github-account)=
### 您的 GitHub 账户

请使用您构建 **AAPS** 时所用的 GitHub 账户。该账户必须：

- 有一个**已验证的电子邮件地址**：您必须点击过 GitHub 发给您的确认链接，
- 注册至少 **7 天**。

如果您还没有 GitHub 账户，请见[构建（Building）AAPS](../SettingUpAaps/BuildingAaps.md)。请至少在计划开始使用 Omnipod 5 的一周前创建它。

### 步骤

1. 确认手机已连接互联网。打开 Omnipod 5 泵界面并按 **激活Pod**。

   如果没有互联网连接，**AAPS** 会显示 *无法连接。需要互联网连接才能获取您的 Omnipod 5 证书。*请将手机连接到互联网，然后按 **重试**。

   ![没有互联网连接时的导入证书界面](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. **导入证书** 界面打开，并加载 **Connect O5 to AAPS** 页面。阅读该页面，然后按 **Sign in with GitHub**（用 GitHub 登录）。

   您的 GitHub 登录信息只用于这一步。 **AAPS** 不会保存它。

   ![Connect O5 to AAPS 页面](../images/v4/Pumps/omnipod5_certificate_github.png)

3. GitHub 登录页面打开：*Sign in to GitHub to continue to OSAID Keymanager*。 OSAID Keymanager 是为您签发证书的服务。输入您的 GitHub 用户名或电子邮件地址和密码，然后按 **Sign in**。

   ![GitHub 登录页面](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. 如果您在 GitHub 上使用双重身份验证，请按您平常的方式确认登录。例如，打开 GitHub Mobile App，输入手机上显示的数字。

   ![GitHub 双重身份验证页面](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. 页面会短暂显示 *You are being redirected to the authorized application*。请等待：您不需要点击该链接。

   ![重定向页面](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** 显示 *Omnipod 5 证书已导入*，激活向导在 **填充 Pod** 步骤打开。请继续[激活 Pod](#omnipod5-activate-pod)的第 2 步。

GitHub 会给您发一封电子邮件，说明一个具有 *user:email* 权限范围的第三方应用（*OSAID Keymanager*）已获得您账户的授权。这是正常的：该服务只读取您的电子邮件地址来检查您的账户。

![登录后 GitHub 发来的电子邮件](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
证书加密保存在手机上。它不包含在导出的设置中。重新安装 **AAPS** 后或在新手机上，下次您按 **激活Pod** 时，**AAPS** 会要求您再次用 GitHub 登录。请确保那时手机已连接互联网。
```

(omnipod5-activate-pod)=
## Activate Pod

1. 打开 Omnipod 5 泵界面（**管理** > **胰岛素泵**），然后按 **激活Pod**。

   第一次时，**AAPS** 会先要求您[获取证书](#omnipod5-certificate)。

   如果您之前从未在 **AAPS** 中激活过**配置文件**，向导会先显示**需要配置文件**步骤：选择激活时要使用的配置文件，然后继续。

2. 在 **填充 Pod** 步骤中，给新 Pod 注入足够 3 天使用的胰岛素，**至少 80 单位**。注意听 Pod 发出的两声蜂鸣：表示已注入最少的 80 单位。即使听到两声蜂鸣后，也要把注射器里的胰岛素全部推完。暂时不要取下 Pod 的针帽。

   ***注意：**Pod 充盈会用掉大约 3-10 单位。计算 3 天所需的胰岛素时请考虑这一点。*

   把新 Pod 放在手机附近，然后按 **下一步**。

   ![填充 Pod 步骤](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. 如果您在 **AAPS** 中使用不止一种胰岛素，会显示**选择胰岛素**步骤。**将被激活**显示 **AAPS** 将使用的胰岛素。如果您在 Pod 中注入的是另一种胰岛素，请按**更改**并选择它。激活完成后，**AAPS** 会用这种胰岛素执行一次**配置文件切换**。按**下一步**。

   ![选择胰岛素步骤](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. 在**初始化Pod**步骤中，**AAPS** 会与新的 Pod 配对并进行充盈。您会听到一声咔嗒声，然后是 Pod 自行充盈时的一连串滴答声。完成后会出现 **下一步** 按钮。按**下一步**。

   ![配对过程中的初始化 Pod 步骤](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![完成后的初始化 Pod 步骤](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   如果显示 *扫描失败*或*发现过多Pods*等错误，请按 **重试**。对于*发现过多Pods*，请先远离其他正在等待激活的 Pod。

5. 如果您在 **AAPS** 中管理泵部位轮换（[部位轮换](#Aapsscreens-site-rotation)设置中的**管理泵部位轮换**），会显示**安装位置**步骤。在身体图上点击您要放置 Pod 的位置，然后按 **下一步**，或按 **跳过**。

   ![安装位置步骤](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. 准备输注部位：洗手，用肥皂和水或酒精棉片清洁皮肤，并让它完全晾干。

   在 **贴上 Pod** 步骤中，取下 Pod 的针帽。如果输注导管或其他东西从 Pod 中伸出，请**停止**：按 **取消**，然后用新的 Pod 重新开始。如果一切正常，撕下背胶保护纸，把 Pod 贴在选好的部位。按**下一步**。

   ![贴上 Pod 步骤](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. 一个对话框要求您确认：*按下确定后，将植入输注导管。***只有在 Pod 已贴在身上时才按确定。**

   ![植入输注导管前的确认](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. 在**植入输注导管**步骤中，**AAPS** 会设置您的基础率时间表，Pod 会插入输注导管。这可能需要 1-2 分钟。输注导管植入后，会出现 **下一步** 按钮。按**下一步**。

   ***注意：**在植入输注导管前捏起 Pod 附近的皮肤，有助于输注导管顺利植入。*

   ![正在进行的植入输注导管步骤](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![完成后的植入输注导管步骤](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. 显示 **Pod 已激活**步骤。检查输注导管是否已正确植入。如果您认为没有正确植入，请更换 Pod。按**完成**。

   ![Pod 已激活步骤](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. 泵界面现在显示您激活的 Pod，**Pod状态**为 *正在运行*。**激活Pod** 被 **停用Pod** 取代：您必须先停用当前的 Pod，才能激活新的 Pod。

    ***注意：**每次激活 Pod 后都请导出设置，并把文件复制到手机以外的安全位置（见[导出设置](../Maintenance/ExportImportSettings.md)）。*

如果激活在 Pod 充盈后中断了，按 **激活Pod** 会从 **贴上 Pod** 步骤继续。

(omnipod5-daily-use)=
## 停用、警报和 Pod 历史

这些功能与 DASH 的工作方式相同：

- [停用 Pod](#omnipod-dash-deactivate-pod)，以及在 Pod 不再响应时[丢弃 Pod](#omnipod-dash-discard-pod)。
- 在**配置文件切换**后输注一直处于暂停状态时，[恢复胰岛素输注](#omnipod-dash-resuming-insulin-delivery)。
- 对到期和低药量警报[静默 Pod 警报](#omnipod-dash-silencing-pod-alerts)。
- [查看 Pod 历史](#omnipod-dash-view-pod-history)，包括驱动程序自行发送的小量*基础率校正*大剂量。

Pod 在激活 72 小时后到期（**Pod有效期限**）。它会在 8 小时的宽限期内继续输注胰岛素，并在激活 80 小时后的 **Pod 硬性终止** 时停止。

(omnipod5-settings)=
## Omnipod 5 设置

通过 Omnipod 5 泵界面上的 **设置**（齿轮）图标打开，或通过 **配置** > **胰岛素泵** 中 **Omnipod 5** 卡片上的 **设置** 打开。

这些设置与 DASH 设置相同，分为三个部分：

- [确认蜂鸣音](#omnipod-dash-settings)：Pod 在大剂量、基础率、**SMB** 和 **TBR** 时发出蜂鸣。
- **警报**：到期提醒、到期警报和低药量警报。如果您在 Pod 激活期间更改它们，**AAPS** 会把新的警报设置发送到 Pod。
- **通知**：当 **AAPS** 不确定 **TBR**、**SMB** 或大剂量是否已输注时，以及输注被暂停时，是否播放声音。

没有 **高级设置** 部分：Omnipod 5 不支持蓝牙绑定（bonding）。

(omnipod5-troubleshooting)=
## 故障排除

大多数问题与 DASH 相同：见[故障排除](#omnipod-dash-troubleshooting)和[蓝牙故障排除](../GettingHelp/BluetoothTroubleshooting.md)。以下问题是 Omnipod 5 特有的。

### 证书问题

- *无法连接。需要互联网连接才能获取您的 Omnipod 5 证书。*：请将手机连接到互联网，然后按 **重试**。
- GitHub 登录被拒绝：请检查您 GitHub 账户的电子邮件地址是否已验证，以及账户是否已注册至少 7 天。
- *导入证书出错*或*无法导入证书。请重试。*：回到泵界面，再次按 **激活Pod**。
- *此设备的 WebView 不支持证书桥接。*：请从 Google Play 商店更新 **Android System WebView**，然后重试。

### 不确定的命令

如果手机在发送命令时与 Pod 失去联系，**AAPS** 可能无法确定该命令是否已执行。这时它会显示一条通知，例如 *无法确认 SMB 大剂量（0.55 U）是否成功。请刷新 Pod 状态以确认或否认该命令。*

当 Pod 在通讯范围内时，请在 Omnipod 5 泵界面上按 **刷新**。在不确定的命令被确认或否认之前，**AAPS** 不会发送新的大剂量或 **TBR**（*之前的剂量无法与 Pod 确认，因此没有发送新的剂量。*）。

### Pod 故障

Pod 发生故障时，会停止输注胰岛素并发出蜂鸣。 **AAPS** 会显示一条带有故障代码的通知。泵界面上的 **PDM 通知**字段会像 Omnipod 5 App 那样告诉您发生了什么，例如 *检测到堵塞。胰岛素输注已停止。请立即更换 Pod。检查您的血糖。*

请检查您的血糖，然后[停用该 Pod](#omnipod-dash-deactivate-pod)，并激活一个新的 Pod。已失效的 Pod 不能再使用。

(omnipod5-help)=
## 获取帮助途径

Omnipod 5 驱动程序由志愿者开发。请先阅读本页和 [Omnipod DASH 页面](../CompatiblePumps/OmnipodDASH.md)。然后在 **Discord** 上的 *#AAPS* 频道提问（[邀请链接](https://discord.gg/4fQUWHZ4Mw)），或见[我可以在哪里获得帮助](../GettingHelp/WhereCanIGetHelp.md)。请在 [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) 上报告错误，并附上您的[日志文件](../GettingHelp/AccessingLogFiles.md)。
