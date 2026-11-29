# 构建（Building）AAPS

## 自行构建而非下载

**由于医疗器械相关法规的限制，AAPS应用（一个apk文件）无法提供下载。构建该应用供自己使用是合法的，但不得将副本提供给他人**

详情请参阅[常见问题页面](../UsefulLinks/FAQ.md)。

---

有三种方法可以构建 AAPS 应用：

### 使用浏览器构建（推荐）

您可以使用 GitHub Actions 在网页浏览器中构建应用。在 Android 手机上，[AAPS Builder](#aaps-builder) 设置页面会一步一步引导您完成，每次构建都由您自己启动。在电脑或 iPhone 上，您也可以使用复刻（fork）进行构建，并把应用保存到您的 Google Drive 中。

**[Follow these instructions.](./BrowserBuild.md)**

----

### 使用 Android Studio 构建

您可以在电脑上使用 Android Studio 构建应用。这曾经是唯一的构建方式， 现在 Android Studio 主要由打算修改代码的开发者使用。

**[Follow these instructions.](./ComputerBuild.md)**

----

### 使用命令行构建

此选项适合希望在本地命令行中构建 AAPS、而不安装 Android Studio 的用户。

**[Follow these instructions.](./CLIBuild.md)**

----

(building-aaps-troubleshooting)=
## 如果构建失败

每种构建方法都有自己的故障排除部分：

* **AAPS Builder**：[AAPS Builder 故障排除](#aaps-builder-troubleshooting)
* 在电脑或 iPhone 上进行**浏览器构建**：[浏览器构建：故障排除](#aaps-ci-troubleshooting)
* **Android Studio**：[Android Studio 故障排除](../GettingHelp/TroubleshootingAndroidStudio.md)

丢失了密钥库或其密码？请参见[使用新的密钥库重新安装 AAPS](#reinstall-aaps)。

如果应用已构建好，但无法安装到您的手机上，请参阅[在智能手机上传输和安装 AAPS](TransferringAndInstallingAaps.md)。

如果您的问题没有列出，请参阅[我可以在哪里获得帮助？](../GettingHelp/WhereCanIGetHelp.md)。
