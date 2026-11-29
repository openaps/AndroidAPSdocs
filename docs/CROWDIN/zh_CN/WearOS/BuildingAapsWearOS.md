# 构建AAPS Wear OS应用

用于 Wear OS 智能手表的 **AAPS** 应用（**Wear apk**，`aaps-wear-….apk`）是一个与 **AAPS** 手机应用分开的安装文件。两个都需要：手机应用运行闭环，手表应用显示闭环的数据，并可以向它发送指令。手表应用从手机上安装，请参见[在您的 Wear OS 手表上设置 AAPS](WearOsSmartwatch.md)。

这两个应用只有在相互匹配时才能一起工作：

- 手机和手表上是**相同的 AAPS 版本**。
- 两个应用用**相同的密钥库**签名。

保证这一点最简单的方法是在同一次构建中**同时**构建两个应用。浏览器构建会为您做到这一点：每次构建都会同时生成手机 apk 和 Wear apk。使用 Android Studio 或命令行时，请在构建手机 apk 之后，紧接着构建 Wear apk，作为第二步。

```{note}
手机上已经在使用 **AAPS**，但没有来自同一次构建的 Wear apk？请用相同的密钥库重新构建两个应用，并且也重新安装手机应用。几个月后才构建的 Wear apk，或者用不同 Android Studio 版本构建的 Wear apk，很可能与手机应用不兼容。
```

## 支持的Wear OS版本

**AAPS** 可以在 **Wear OS 3.0、3.2 或 3.5**（Android 11，API 级别 30）**或更新版本**（Wear OS 4、5 和 6）的手表上运行。不支持 Wear OS 2 的手表。

```{warning}
AAPS 表盘可用于 API 级别 30 至 33（Wear OS 3.0、3.2、3.5 和 4）的 Wear OS 智能手表。<br>
更新的 Wear OS 版本会逐步破坏 AAPS 表盘，请参见 [Wear OS 表盘变化](#wearos-watchface-changes) 和 [Wear OS 5 的限制](#BuildingAapsWearOs-WearOS5)。
```

(building-aaps-wear-os-method)=

## 用您的构建方法获取 Wear apk

请按照您用来[构建 AAPS](../SettingUpAaps/BuildingAaps.md) 的方法对应的部分操作。

(building-aaps-wear-os-browser)=

### 浏览器构建（推荐）

**无需额外操作。**每次浏览器构建都会用相同的源代码和相同的密钥库生成两个文件：

- `aaps-….apk`：手机应用。
- `aaps-wear-….apk`：手表应用。

Wear apk 跟随您为构建选择的[变体](#browserbuild-variant)：`fullRelease` 生成 **AAPS Wear** 应用，`aapsclientRelease` 生成 **AAPSClient Wear** 应用，`pumpcontrolRelease` 生成 **PumpControl Wear** 应用。每个 Wear 应用只与它相匹配的手机应用通讯。

在哪里找到 Wear apk：

- **AAPS Builder**：在构建页面上向下滚动到 **Artifacts**（构建产物），下载手机应用旁边的 `aaps-wear-….apk`，如[第 5 步 – 在手机上安装应用](#aaps-builder-step5)所示。如果您从手机安装手表应用（Wear Installer 2 或 Easy Fire Tools），请在运行 **AAPS** 的手机上下载它；如果您使用 ADB，请在电脑上下载。

  ![包含手机应用和手表应用的 Artifacts](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

- **Fork 与 Google Drive**：打开您的 Google Drive 中的 `AAPS` 文件夹，然后打开您所构建版本的文件夹。其中包含手机 apk 和 Wear apk，请参见[第 4 步 – 构建 APK](#github-build-apk)。

  ![Google Drive 中的位置](../images/update/CI/GitHubActions5.png)

请将 Wear apk 和手机 apk 一起保存在您的备份中。使用 **AAPS Builder** 时，文件只在构建页面上保留 14 天。

下一步：在手表上安装 Wear apk，请参见[在您的 Wear OS 手表上设置 AAPS](WearOsSmartwatch.md)。

(building-aaps-wear-os-android-studio)=

### Android Studio

Wear apk 的构建方式与手机 apk 相同，作为第二次签名构建。请在构建手机 apk 之后立即进行，使用相同的 Android Studio 版本和相同的密钥库。

- 请按照 [Android Studio 构建](../SettingUpAaps/ComputerBuild.md) 的说明操作。
- 当您到达“构建AAPS签名apk”中的[模块选择](#Building-APK-wearapk)时，请确保选择**`AndroidAPS.wear`**。

![Wear module](../images/Building-the-App/wear_build1.png)

选择“**fullRelease**”以生成**AAPS** Wear apk文件。

![Wear module](../images/Building-the-App/wear_build2.png)

如果你愿意，你可以从下拉菜单中选择构建**“pumpcontrolRelease”**，这样你就可以远程控制胰岛素泵，但没法闭环。

下一步：在手表上安装 Wear apk，请参见[在您的 Wear OS 手表上设置 AAPS](WearOsSmartwatch.md)。

(building-aaps-wear-os-troubleshooting)=

#### Android Studio 构建的故障排除

在构建完整 **AAPS** 应用（实际上是任何签名应用）的过程中，Android Studio 会在同一文件夹中生成一个 .json 文件。然后，当您尝试构建下一个签名应用（如**AAPS** Wear应用）时，这会导致[未提交的更改](#troubleshooting_androidstudio-uncommitted-changes)错误。解决这个问题的最快方法是导航到已构建完整AAPS应用程序的文件夹，您的文件夹可能类似于：

`C:\Users\Your Name\AndroidStudioProjects\AndroidAPS\app\full\release.`

将不需要的.json文件从文件夹中删除或移出。然后再次尝试构建**AAPS** Wear应用。如果这不起作用，更详细的[故障排除指南](../GettingHelp/TroubleshootingAndroidStudio.md)将帮助您确定导致问题的具体文件，这也可能是您的keystore文件。

(building-aaps-wear-os-cli)=

### 命令行

请按照[命令行构建说明](../SettingUpAaps/CLIBuild.md)操作，并使用相同的密钥库，对 `wear` 模块重复编译和签名步骤：

```sh
./gradlew :wear:assembleFullRelease
```

未签名的 Wear apk 写在 `wear/build/outputs/apk/full/release/` 下。用 `apksigner` 对它签名，方法与手机 apk 完全相同，然后在手表上安装它，请参见[在您的 Wear OS 手表上设置 AAPS](WearOsSmartwatch.md)。
