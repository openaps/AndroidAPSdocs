# 创建和恢复备份

在手机上安装AAPS后，它就变成了你每天依赖的“医疗设备”。强烈建议制定一个 紧急备份计划，以应对手机出现故障、被盗或丢失的情况。因此，必须提前做好准备，问问自己：“如果……怎么办？”

为了将你的AAPS设置恢复到现有手机或新手机上，重要的是要将以下项目保存在安全的位置（即：不要保存在手机上）。最好的做法是至少保留两份单独的备份：放在本地硬盘、U 盘，以及（推荐）Google Drive 或 Microsoft 365 OneDrive 等云存储上。把备份存在云端，您就可以随时随地通过手机获取恢复设置所需的一切。

考虑购买一部备用手机，并练习恢复AAPS，以确保备用手机能按预期工作。这一步能让您确信您的应急计划是有效的，如果主手机无法使用，您可以顺利地继续使用 AAPS。

```{admonition} Android backups and phone-transfer tools do not carry your AAPS settings
:class: warning
从 **AAPS** 4.0 开始，设置保存在手机上的加密存储中，不包含在 Google 备份中，也不包含在新手机的手机到手机数据迁移中。本页所述的设置导出是迁移设置的唯一方法。
```

为了能够恢复，手头备有以下项目是很重要的：

- 您的**Android Studio密钥库文件**和相关的**密码**：用于（重新）构建AAPS .APK安装程序文件。
- 最近的一份**AAPS安装程序.APK**副本。
- 最近的一份**设置导出**文件：用于恢复重要设置（包括您的目标！）。
- 您的**AAPS 主密码**
- 其他辅助应用的备份：例如 BYODA 和/或 xDrip。
- 关于您设置的个人笔记。

以下是建议进行备份的项目。

## 创建备份

### 用于构建APK的计算机上的密钥库文件
当使用Android Studio构建.APK安装程序文件时，它会使用**密钥库文件和密码**对.APK安装程序文件进行签名。要更新您当前的AAPS安装，必须使用与初始安装相同的密钥库对更新后的.APK安装程序文件进行签名。在更新时，所有设置和AAPS数据库都将保留。请注意，没有它，您必须先卸载当前的应用，然后[重新安装](#reinstall-aaps)并重新配置 AAPS。

保存好密钥库和相关密码，会让以后更新 APK 简单得多，特别是当您需要在新电脑上构建应用时。有关在使用密钥库构建新APK时的详细信息，请参阅[更新AAPS](../Maintenance/UpdateToNewVersion.md)部分。

**何时备份**：在首次构建**AAPS** APK后，应备份密钥库。

**如何备份**：找到您的密钥库路径。如果不记得，可以在Android Studio中选择**Build > APK > Next**来查找。路径将列在“Key store path”中。使用文件资源管理器导航到此路径，并复制您的密钥库文件（文件扩展名为`.jks`）。将其保存到安全的云位置，以防计算机无法使用。同时，务必记录下您的密钥库密码、密钥别名和密钥密码。

### 最新的APK副本
如果您的主**AAPS**手机丢失或损坏，拥有APK的副本将允许您快速使用新手机继续**AAPS**。注意：您还需要备份首选项，如下所述。

**何时备份**：您应该保留安装在**AAPS**主手机上的最新APK的备份。您可能还想保留一个更早的版本，以防出于某种原因需要回滚到该版本。

**如何备份**：在用 Android Studio 构建 APK 的电脑上保留一份副本。此外，建议使用云平台存储一份安装程序APK的副本。确保您知道如何在需要时找到这两个位置。考虑在计算机和云平台上设置专用文件夹来存储这些备份。

### AAPS设置文件（又称“首选项”）

```{admonition} Where are preferences stored on my phone?
:class: tip
您可以在 [AAPS 设置](#SetupWizard-StoragePermission) 时选择的 **AAPS目录** 中找到您的设置。</br>
您也可以在 **维护** 界面（**菜单**（☰）> **维护**）中更改 **AAPS目录**，请参阅[设置本地 AAPS 目录](#preferences-maintenance-logdirectory)。
```

有了APK安装程序文件的副本（见上文）和您的**设置**文件，您就可以快速在现有手机或新手机上开始使用。

**设置**文件用于让 AAPS 应用适合您的具体设置。它们包含以下内容：您的**配置**设置、目标状态、第三方通讯设置（例如 Nightscout、Tidepool）、自动化和配置文件。

将AAPS设置导出到文件，可以使您将配置恢复到特定的时间点。如前所述，除了所有配置设置之外，导出文件还包含您的目标（Objectives）状态，在**（重新）安装** AAPS 时需要恢复这些状态。没有它，您必须从头重新完成所有目标，才能启用闭环。设置文件还可以让您恢复“最后一次正常”的设置，以撤销配置更改。

**何时备份AAPS设置：**
* 每次完成一个目标时，以防止丢失进度。_如果没有**设置**的副本，当您需要重新安装 AAPS 或更换手机时，您必须重新完成所有目标。_

* 每当您计划对配置进行重大更改时（更改SMB设置、更改胰岛素类型、更换泵、更改自动化设置），应在更改前后备份您的**设置**。这样，您既拥有最新的设置，也拥有更改前的副本，以防需要恢复。

* 仅限无管路泵（例如 Omnipod 和 Medtrum）用户：**设置**文件包含您当前 Pod 的连接信息，可用于在新手机上恢复与该 Pod 的连接。如果您在开始使用当前pod后没有导出首选项的副本，那么在需要更换当前手机时，您将需要启动新pod。

**如何手动备份：**

1. 如果这是您第一次导入或导出**设置**，您需要在[设置 > 保护](#Preferences-master-password)中设置主密码。设置密码并记录在安全的地方。_没有此密码，您将无法访问您的**设置**备份。 _

2. 在 **AAPS** 主界面上，打开 **菜单**（☰）> **维护**。用 **导出设置** 旁边的 **本地** 和 **云** 标签选择保存文件的位置（请参阅下文的 **导入导出设置**），然后点击 **导出设置**。 **AAPS** 会显示文件保存的位置：**本地** 显示文件名，**云** 显示 **Google Drive**。点击 **确定**。

   ![将设置导出到本地文件](../images/Maintenance/export_settings_confirm_local.png)

   ![将设置导出到 Google Drive](../images/Maintenance/export_settings_confirm_cloud.png)

   输入上面设置的主密码，然后点击 **确定**。

   ![导出用的主密码](../images/Maintenance/export_settings_password.png)

   **已导出设置**（本地）或 **云导出成功**（云）表示导出完成。

   ![“已导出设置”消息](../images/Maintenance/export_settings_done_local.png)

   ![“云导出成功”消息](../images/Maintenance/export_settings_done_cloud.png)

3. 使用手机上的文件资源管理器（通常称为“Files”或“My Files”）导航至Internal Storage > AAPS > preferences。在这里，您将看到所有导出的首选项文件的副本。文件名应为`YYYY-MM-DD_Time_appname.json`。将此文件上传到您选择的云平台。然后，从云平台下载一份副本到您的本地计算机。

(ExportImportSettings-Settings-Export)=

## 设置导出

```{admonition} Where are preferences stored on my phone?
:class: tip
您可以在 [AAPS 设置](#SetupWizard-StoragePermission) 时选择的 **AAPS目录** 中找到您的设置。</br>
您也可以在 **维护** 界面（**菜单**（☰）> **维护**）中更改 **AAPS目录**，请参阅[设置本地 AAPS 目录](#preferences-maintenance-logdirectory)。
```

建议定期导出设置，尤其是在进行配置更改之前和之后。您可以选择**手动或（推荐）通过自动化**导出。请务必记下您的 AAPS 主密码，并把设置文件从手机复制出来备份，例如复制到云存储位置。

**注意**：_导出的设置将使用您的 AAPS 主密码加密：没有导出时使用的主密码， 您将无法导入设置文件！_

如果您忘记了主密码，可以[重置它](#FAQ-reset-master-password)，但用旧密码导出的设置文件仍然需要旧密码。

### 导入导出设置
要导出或导入设置，请打开 **菜单**（☰），然后选择 **维护**。在 **文件管理** 下，**导出设置** 和 **导入设置** 旁边的 **本地** 和 **云** 标签用于选择设置文件保存到哪里或从哪里读取：**本地** 是手机上的 AAPS 目录；设置好[云目录](#preferences-maintenance-cloud)后，就可以使用 **云**。点击一个标签可以打开或关闭它；至少有一个始终保持选中，两行使用相同的选择。然后点击 **导出设置** 或 **导入设置** 本身开始。

![带有“导出设置”和“导入设置”行的维护菜单](../images/Maintenance/maintenance_export_import.png)

(ExportImportSettings-Automating-Settings-Export)=
### 自动化设置导出

要自动导出设置[（**请参阅自动化**）](#automating-preference-settings-export)，请打开[**设置** > **维护**](#preferences-maintenance-settings)，展开 **无人值守设置导出**，然后打开 **启用自动设置导出**。

此后可通过[自动化](#automating-preference-settings-export)功能配置定期（_如_每周）或pod更换后的设置导出。

_**注意：**导入设置时，用户总是需要输入 AAPS 主密码！_

![设置 > 维护 > 无人值守设置导出，带有“启用自动设置导出”开关](../images/Maintenance/settings_unattended_export.png)

(ExportImportSettings-restoring-from-your-backups-on-a-new-phone-or-fresh-installation-of-aaps)=
## 在新手机或全新安装的AAPS上从备份中恢复

```{admonition} Where are preferences stored on my phone?
:class: tip
您可以在 [AAPS 设置](#SetupWizard-StoragePermission) 时选择的 **AAPS目录** 中找到您的设置。</br>
您也可以在 **维护** 界面（**菜单**（☰）> **维护**）中更改 **AAPS目录**，请参阅[设置本地 AAPS 目录](#preferences-maintenance-logdirectory)。</br>
如果 **AAPS** 失去了对该目录的访问权限（重新安装或清除应用存储后可能会发生），它会显示 **对 AAPS 目录的访问权限已丢失** 通知，并停止把设置保存到手机，直到您[重新选择目录](#preferences-maintenance-logdirectory)。
```

如果您有 APK 和**设置**的备份，并想把它们加载到新手机上，或者由于某种原因需要在现有手机上删除并重新安装 APK，请按照这些说明操作。

_如果您使用相同密钥库构建的APK更新**AAPS**，则无需遵循此过程。但是，在应用更新之前，仍建议创建备份。_

如果您在丢失或替换了原始密钥库后更新**AAPS**（即使用没有转移密钥库的新构建计算机），请确保按照上述步骤备份所有设置，然后卸载手机上现有的**AAPS**版本。完整步骤请参阅[使用新的密钥库重新安装 AAPS](#reinstall-aaps)。

如有需要，在执行以下步骤之前，[设置您的CGM/BG源接收器](../Getting-Started/CompatiblesCgms.md)。

(ExportImportSettings-tubeless-pumps)=
```{admonition} Tubeless pumps (Omnipod and Medtrum) users
:class: warning
**首选项** 文件包含导出时正在使用的 Pod 或贴片的会话。
- **每次激活 Pod 或贴片后立即导出**，并把文件从手机复制出来。
- **同一部手机，Pod 仍在运行：** 不要勾选 **同时替换泵设置**。您当前的 Pod 会保留，只导入其他设置。
- **新手机接管 Pod：** 勾选 **同时替换泵设置**，并且只使用在您现在佩戴的 Pod 期间导出的文件。来自更早 Pod 的文件会替换您当前的 Pod 会话，您将需要启动一个新的 Pod。
- **误导入了旧的 Pod 会话：** **AAPS** 会一直尝试连接那个 Pod，您无法激活新的 Pod。请停用它；如果停用失败，请丢弃它（例如 Omnipod DASH 请参阅[丢弃 Pod](#omnipod-dash-discard-pod)）。
```

```{admonition} Pump settings are kept unless you say otherwise
:class: note
默认情况下，导入不会改动您的泵设置：在 **配置** 中选择的泵、它的配对和它的所有其他设置都保持这部手机上的原样。只有当您恢复到一部要接管同一个泵的新手机上时，才在导入界面上勾选 **同时替换泵设置**。文件中没有的设置永远不会被导入删除。
```

1. 使用上述APK的备份副本，按照[新安装](../SettingUpAaps/TransferringAndInstallingAaps.md)的说明进行操作。

2. 启动**AAPS**并允许所有请求的权限。

3. 退出设置向导。我们将从**设置**的备份副本中导入所有需要的设置

4. 在 **AAPS** 主界面上点击 **允许**，并允许顶部 **需要权限** 面板中列出的所有权限

5. 在 **AAPS** 主界面上，在[设置 > 保护](#Preferences-master-password)中把主密码设置为与备份时使用的相同的密码。

6. 如果您还没有设置，请[设置 **AAPS目录**](#preferences-maintenance-logdirectory)：在 **AAPS** 主界面上，打开 **菜单**（☰）> **维护** > **AAPS目录**。

7. 在 **AAPS** 主界面上，打开 **菜单**（☰）> **维护** > **导出设置** > 输入上面设置的主密码 > **确定**。如果手机上尚不存在preferences文件夹，这将创建该文件夹。

8. 从云平台下载您的**首选项**文件备份。

9. 如果您的 **AAPS目录** 已设置为 `/internal storage/AAPS`，请使用文件管理器（通常叫“文件”或“我的文件”）把文件从下载文件夹移动到 `/internal storage/AAPS/preferences`

10. 在 **AAPS** 主界面上，打开 **菜单**（☰）> **维护**，然后点击 **导入设置**。选择您要用来恢复的首选项文件（最新的在最上面）。请确保选择正确的首选项文件，列表会显示 preferences 文件夹中（使用 **云** 时为云目录中）的所有 .json 文件。

    ![可导入的设置文件列表](../images/Maintenance/import_settings_files.png)

    **AAPS** 会显示文件的详细信息。输入上面设置的主密码，然后点击 **解密和审查**。

11. 文件解密后，请决定如何处理泵设置。在接管同一个泵的新手机上，勾选 **同时替换泵设置**，这样配对和泵设置都会来自文件。不勾选此框，可以保留这部手机已经配对的泵。然后点击 **导入**。

    ![已解密的设置文件，带有“同时替换泵设置”复选框和“导入”按钮](../images/Maintenance/import_settings_review.png)

12. **AAPS** 会询问 **应用导入的设置吗？**，并告诉您有多少设置会改变；如果您没有勾选此框，还会告诉您保留了多少泵设置。此时还没有写入任何内容，所以点击 **取消** 会让您的手机完全保持原样。点击 **确定** 应用。

    ![“应用导入的设置吗？”对话框](../images/Maintenance/import_settings_apply.png)

13. **AAPS** 会立即应用导入的设置，无需重启。只有设置发生变化的插件才会重启。在此期间，**AAPS** 显示 **正在应用设置…**；如果泵正忙，它会显示 **正在等待泵…**，并在泵空闲后应用设置。如果一分钟后泵仍然很忙，**AAPS** 会提供重试。**设置已应用** 消息表示导入的设置已经生效。导入期间排队的任何治疗都会被丢弃，**AAPS** 会告诉您它已被取消，因此不会有任何命令被发送到泵两次。

    ![“设置已应用”消息](../images/Maintenance/import_settings_applied.png)

如果文件中选择的泵在这个版本的 **AAPS** 中没有，**AAPS** 会改用 **虚拟泵** 并告诉您。请在 **配置** 中重新选择您的泵，并检查它的设置。

14. 仅限无管路泵（Omnipod 和 Medtrum）用户：如果您勾选了 **同时替换泵设置**，而您的**首选项**不是在您当前使用的同一个 Pod 期间备份的，您将需要启动一个新的 Pod 才能开始输注胰岛素。

**故障排除：**如果您无法在 **AAPS** 主界面上设置一个有效的配置文件，请打开左上角的 **菜单**（☰）> **配置** > **胰岛素泵** > 切换到 **虚拟泵** > 然后再切换回您的泵类型

(ExportImportSettings-import-from-aaps-3)=

### 从 AAPS 3.x 导入设置文件

您可以按照相同的步骤导入从 **AAPS** 3.3 或 3.4 导出的设置文件。该文件必须是加密的导出文件（受您的主密码保护）。

- 在文件列表中，**AAPS** 会警告该文件来自不同的主版本。这是正常的：请在导入后检查您的设置。
- 在 **AAPS** v4 中改名的设置会在您点击 **确定** 时转换。在此之前不会更改任何内容。
- **应用导入的设置吗？** 对话框中显示的设置数量可能少于实际更改的设置数量。
- 您的配置文件、在 **配置** 中选择的插件、您的目标（Objectives）和闭环的运行模式都会被导入。如果您使用过 **动态ISF(胰岛素敏感系数)** 插件，**AAPS** 会选择 **SMB** 并开启 **动态ISF(胰岛素敏感系数)**。
- 您的胰岛素不会被导入。导入后，请在 **管理 → 胰岛素设置** 中检查标记为 **激活** 的胰岛素，请参阅[正在使用的胰岛素无法编辑](#v4changes-active-insulin)。
- 来自 **AAPS** 3.3 的文件仍包含旧的 Tidepool 登录信息。该信息会被删除，您需要重新[登录 Tidepool](../SettingUpAaps/Tidepool.md)。
- 只属于这部手机的设置永远不会被导入，例如与 Nightscout、xDrip+ 或 Tidepool 的同步进度。这个版本的 **AAPS** 无法识别的设置会被跳过。

### Dana RS用户注意事项

- 如果您勾选了 **同时替换泵设置**，泵的连接设置也会被导入：新手机上的 **AAPS** 已经“认识”这个泵，因此不会开始蓝牙扫描。
- 请手动配对新手机和泵。