# 构建（Building）AAPS

## 自行构建而非下载

**由于医疗器械相关法规的限制，AAPS应用（一个apk文件）无法提供下载。构建该应用供自己使用是合法的，但不得将副本提供给他人**

详情请参阅[常见问题页面](../UsefulLinks/FAQ.md)。

---

有三种方法可以构建 AAPS 应用：

### 使用浏览器构建（推荐）

You can build the app in a web browser using GitHub Actions. From an Android phone, the [AAPS Builder](#aaps-builder) setup page walks you through it, and you start each build yourself. From a computer or an iPhone, you can also build with a fork and save the app in your Google Drive.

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
## If the build fails

Each build method has its own troubleshooting section:

* **AAPS Builder**: [AAPS Builder troubleshooting](#aaps-builder-troubleshooting)
* **Browser build** from a computer or an iPhone: [Browser build troubleshooting](#aaps-ci-troubleshooting)
* **Android Studio**: [Troubleshooting Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)

Lost your keystore or its password? 请参见[使用新的密钥库重新安装 AAPS](#reinstall-aaps)。

If the app is built but does not install on your phone, see [Transferring and installing AAPS](TransferringAndInstallingAaps.md).

If your problem is not listed, see [Where can I get help](../GettingHelp/WhereCanIGetHelp.md).
