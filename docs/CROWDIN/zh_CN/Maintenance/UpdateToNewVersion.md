# 更新到新版本或分支

## 自行构建而非下载

由于医疗设备相关的法规，**AAPS**无法下载。构建该应用供自己使用是合法的，但不得将副本提供给他人详情请参阅[常见问题页面](../UsefulLinks/FAQ.md)。

## 重要说明

- 当有新版本发布时，请尽快更新至最新版本的 **AAPS**。
- 当有新版本可用时，**AAPS** 应用内会显示新版本的信息横幅。
- 新版本发布时也会在 Facebook 上同步公告。
- 发布后，请先仔细阅读[发布说明](ReleaseNotes.md)，如有疑问，请在 Facebook 或 Discord 上向社区问清楚，然后再进行更新。
- 要从 **AAPS** 3.x 更新？请先阅读[AAPS v4 中的变化](V4Changes.md)：其中列出了被移动、改名或删除的功能。
- 不要忘记[导出您的设置](ExportImportSettings.md)。更新后再次导入设置时，您可以选择是否也替换泵的设置。

## Update AAPS with browser build

您已经用浏览器构建过 AAPS 应用？请按照您所用方法的说明操作：

- **AAPS Builder**：您在私有仓库（通常名为 `my-aaps`）的 **Build AAPS** 页面上构建，并从 GitHub 下载应用。请按照[使用 AAPS Builder 更新 AAPS](#aaps-builder-updates) 操作。没有需要同步的复刻（fork）。
- **复刻（fork）和准备文件**：您在自己的 AndroidAPS 副本（复刻）中运行 **AAPS-CI** 工作流，即您 GitHub 账户中名为 `AndroidAPS` 的仓库，应用会保存到您的 Google Drive 中。请按照[使用浏览器更新（复刻）](./UpdateBrowserBuild.md)操作。

## Update AAPS with Android Studio

请按照[这些说明](./UpdateComputerBuild.md)操作。

## Update AAPS with the command-line

Use the [same instructions](../SettingUpAaps/CLIBuild.md) as when building AAPS previously, but pull new changes with git.

(Update-to-new-version-check-aaps-version-on-phone)=

## 更新之后

这些步骤对每种构建方法都相同。请查阅[发布说明](../Maintenance/ReleaseNotes.md)，确认更新后是否有特别的操作说明。

After you installed the new apk:

- 您可以在手机上打开左上角的**菜单**（☰），然后点击**关于**，查看 **AAPS** 版本（如下面的截图所示）。可以查看当前的 **AAPS** 版本；
- 确保您已导入设置；并且
- 请在**设置**中检查您的 **AAPS** 设置，确保它们仍然正确。

![显示已安装 AAPS 版本的“关于”对话框](../images/update/about_dialog_version.png)