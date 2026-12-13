(reinstall-aaps)=
# 使用新的密钥库重新安装 AAPS

每个 **AAPS** apk 都使用一个**密钥库（keystore）**签名。只有当更新使用**相同的密钥库**签名时，它才能覆盖安装在您当前的 **AAPS** 上：这样您的所有设置和数据都会保留。因此，建议将密钥库及其密码保存在安全的地方。

如果您尝试安装一个与之前使用不同密钥库签名的 apk，您会收到一条错误消息，说明安装失败！

(reinstall-aaps-when)=
## 什么时候需要重新安装？

当您的新 apk 使用不同的密钥库签名时，您需要卸载并重新安装 **AAPS**，例如：

- 您找不到旧的密钥库或其密码。
- 您创建了一个新的密钥库，例如使用[浏览器构建的选项 1](../SettingUpAaps/BrowserBuildKeystore.md)，或在 [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) 中使用 **Create a new key**（创建新密钥）。
- 您在一台新电脑上构建，并且没有把密钥库复制到这台电脑上。

如果您仍然有密钥库，就不需要这个页面：请继续使用它，直接[更新 **AAPS**](../Maintenance/UpdateToNewVersion.md)。

(reinstall-aaps-before)=
## 开始之前

- 卸载 **AAPS** 会删除它的所有设置、您的[目标（Objectives）](../SettingUpAaps/CompletingTheObjectives.md)以及当前的泵连接。您可以通过导入**设置文件**找回它们，所以请确保您有一个最近的设置文件。
- 设置文件不包含您的治疗和血糖历史记录。如果您上传数据到 [Nightscout](../SettingUpAaps/SettingUpTheReportingServer.md)，重新安装后可以把这些数据重新加载回来（第 8 步）。
- 您需要您的 [**主密码**](#Preferences-master-password)：设置文件是用它加密的。重置忘记的主密码在这里没有帮助：设置文件只能使用导出时的密码导入（参见[如何重置主密码？](#FAQ-reset-master-password)）。
- **Omnipod 和 Medtrum 用户：**请先阅读[无管泵](#ExportImportSettings-tubeless-pumps)。您的设置文件必须是在您现在佩戴的 Pod 或贴片使用期间导出的。
- 如有需要，请在开始之前[设置好您的 CGM/血糖来源接收器](../Getting-Started/CompatiblesCgms.md)。

(reinstall-aaps-steps)=
## 步骤

图片展示的是从 **AAPS** 3.4（第 1 至 3 步）迁移到 **AAPS** 4（第 6 至 8 步）。其他版本的界面会稍有不同。

(reinstall-aaps-export)=
### 1. 导出您的设置

使用手机上当前安装的 **AAPS** 导出您的设置。详情请参见[设置导出](#ExportImportSettings-Settings-Export)。

在 **AAPS** 3.4 中：打开**维护**，然后点击**导出选项**。在**用户设置**下，勾选**本地存储**，然后点击**确定**。

*注意：您也可以使用[云存储](#preferences-maintenance-cloud)来保存一份安全备份：这是个好主意，但请保留本地存储，以便快速恢复设置。*

![导出选项，用户设置设为本地存储](../images/ReinstallAaps/reinstall_export_options_local.png)

按钮现在显示为**导出设置（本地）**。点击它。

![维护界面，带有“导出设置（本地）”按钮](../images/ReinstallAaps/reinstall_export_settings_local.png)

**AAPS** 会显示它将创建的文件名。点击**确定**，输入您的主密码，然后点击**确定**。

![导出设置确认，显示文件名](../images/ReinstallAaps/reinstall_export_confirm.png)

在 **AAPS** 4 中：打开**维护**，选择**导出设置**旁边的**本地**标签，然后点击**导出设置**。

(reinstall-aaps-copy)=
### 2. 把设置文件从手机上复制出来

该文件位于您的 [**AAPS** 目录](#SetupWizard-StoragePermission)中的 **preferences** 文件夹里，文件名类似 `2026-10-13_222735_full.json`。把它复制或上传到手机以外的地方（例如您的电脑、云存储服务……）。卸载后，该文件通常仍保留在手机上，但为了以防万一，请在别处另存一份。

(reinstall-aaps-nightscout-before)=
### 3. 与 Nightscout 同步

这一步不是必须的，但如果您使用 [DynISF](#Open-APS-features-DynamicISF)，建议执行：这样您可以直接使用当前设置继续，而不必等待 5 天来收集该插件所需的数据。 NSClient V3 需要[启用并配置好](../SettingUpAaps/SettingUpTheReportingServer.md)。

卸载之前，请确保 Nightscout 已经有您的全部数据。

打开 **NSClient**，点击屏幕底部的**完全同步**按钮，然后点击**确定**。

![NSClient 界面，带有“完全同步”按钮](../images/ReinstallAaps/reinstall_ns_fullsync_menu_before.png)

*注意：所需时间取决于您的 Nightscout 托管服务。*

![完全同步确认](../images/ReinstallAaps/reinstall_ns_fullsync_confirm.png)

然后 **AAPS** 会提出清理它的数据库。**确定**会从手机上删除 3 个月以前的数据，这会让同步快很多。**取消**会只同步，不清理。反正卸载时手机数据库会被删除，所以两种选择都可以。

![数据库清理提问](../images/ReinstallAaps/reinstall_ns_fullsync_cleanup.png)

请让 **AAPS** 保持运行，直到同步完成。

(reinstall-aaps-build)=
### 4. 构建新的 apk

使用您的新密钥库[构建](../SettingUpAaps/BuildingAaps.md)一个新的已签名 apk，并把它传输到您的手机上。

(reinstall-aaps-uninstall)=
### 5. 卸载 AAPS

在手机的**设置** > **应用** > **AAPS** 中，点击**卸载**，然后点击**确定**确认。

![AAPS 的应用信息，带有“卸载”按钮](../images/ReinstallAaps/reinstall_uninstall_appinfo.png)

(reinstall-aaps-install)=
### 6. 安装并启动新的 AAPS

[安装](../SettingUpAaps/TransferringAndInstallingAaps.md)新的 apk 并启动 **AAPS**。[设置向导](../SettingUpAaps/SetupWizard.md)会请求 **AAPS** 需要的权限：请对每一项点击**允许**。这也会再次关闭[电池优化](#setup-wizard-bluetooth-battery-optimisation)。

![设置向导中的“需要权限”列表](../images/ReinstallAaps/reinstall_permissions.png)

对于 **AAPS目录**，请选择与之前相同的 **AAPS** 文件夹（里面有 **preferences** 文件夹的那个），点击**使用此文件夹**，然后点击**允许**。

![选择现有的 AAPS 文件夹](../images/ReinstallAaps/reinstall_aaps_directory.png)

当 **AAPS** 找到您导出的设置时，设置向导会显示[发现曾经保存过的设置](#setup-wizard-import-settings)界面，您可以在那里导入它们。您也可以关闭向导，按下面的说明从**维护**中导入。

(reinstall-aaps-import)=
### 7. 导入您的设置

如果设置文件已经不在手机上，请把它复制回您的 **AAPS** 目录中的 **preferences** 文件夹。

打开菜单（☰）> **维护**，选择**导入设置**旁边的**本地**标签，然后点击**导入设置**。

![维护界面中的“导入设置”](../images/ReinstallAaps/reinstall_maintenance_import.png)

列表中显示每个文件的 **AAPS** 版本以及它的创建时间距今多久。选择您在第 1 步中导出的文件。

![可导入的设置文件列表](../images/ReinstallAaps/reinstall_import_file_list.png)

您不需要先在新的 **AAPS** 中设置主密码。在**解密密码**中输入您导出时使用的主密码，然后点击**解密**。出现**文件使用不同的密码加密**是正常的：新的 **AAPS** 还不知道您的密码。导入会把密码和您的其他设置一起恢复。

![设置文件的解密密码](../images/ReinstallAaps/reinstall_import_password.png)

勾选**同时替换泵设置**：如果不勾选，您的泵及其设置不会被恢复。 Omnipod 和 Medtrum 用户：只有当文件是在您当前的 Pod 或贴片使用期间导出的，才勾选此项（参见[无管泵](#ExportImportSettings-tubeless-pumps)）。

![已勾选“同时替换泵设置”](../images/ReinstallAaps/reinstall_import_replace_pump.png)

点击**导入**，然后点击**确定**应用设置，并在**设置已应用**中再次点击**确定**。

![应用导入设置的确认](../images/ReinstallAaps/reinstall_import_apply.png)

(reinstall-aaps-nightscout-after)=
### 8. 从 Nightscout 找回您的历史记录

打开菜单（☰）> [**配置**](../SettingUpAaps/ChangeAapsConfiguration.md) > **通讯**，然后点击 **NSClientV3** 下的**打开插件**。检查状态是否显示**已连接**。如果没有，请参见 [NSClient 故障排除](TroubleshootingNsClient.md)。

![“通讯”界面，带有 NSClientV3 的“打开插件”按钮](../images/ReinstallAaps/reinstall_ns_open_plugin.png)

点击屏幕底部的**完全同步**按钮，然后点击**确定**。数据库是新的，所以清理提问选哪一项都可以。

![NSClientV3 界面，带有“完全同步”按钮](../images/ReinstallAaps/reinstall_ns_fullsync_menu_after.png)

**AAPS** 会从 Nightscout 加载您的数据。完成后，日志会显示 **Full sync finished**。

Full sync takes only the data that an **AAPS** master wrote to Nightscout. If the log says "*No records of an AAPS master found, only food is taken*", see [Full sync loads nothing, or only food](#troubleshooting-nsclient-full-sync-nothing).

![NSClientV3 日志，显示 Full sync finished](../images/ReinstallAaps/reinstall_ns_fullsync_finished.png)

(reinstall-aaps-check)=
### 9. 检查并继续闭环

请检查您的泵已连接、CGM 数值正常到达，然后继续闭环。

(reinstall-aaps-afterwards)=
## 之后

从现在起，请一直使用您的新密钥库，并把它和密码一起保存在手机以外的安全地方。参见[创建备份](../Maintenance/ExportImportSettings.md)。
