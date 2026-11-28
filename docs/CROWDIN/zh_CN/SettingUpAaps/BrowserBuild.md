(browser-build)=

# AAPS 浏览器构建指南

GitHub Actions 构建流程

**支持的最低 AAPS 版本是 3.3.2.1。**

## 自行构建而非下载

**由于医疗器械相关法规的限制，AAPS应用（一个apk文件）无法提供下载。构建该应用供自己使用是合法的，但不得将副本提供给他人**

详情请参阅[常见问题页面](../UsefulLinks/FAQ.md)。

(Building-APK-without-a-computer)=

## 选择构建方式

请选择与您用来构建的设备相符的方法：

### 在 Android 手机上：AAPS Builder（推荐）

设置页面会一步一步引导您在 GitHub 中创建自己的私有构建仓库。无需安装任何东西，也不需要准备文件，每次构建都由您自己启动。您直接从 GitHub 下载应用。 Google Drive 是可选的。

这在电脑浏览器中也可以使用。

**→ [使用 AAPS Builder 构建](BrowserBuildAapsBuilder.md)**

### On a computer or an iPhone / iPad: fork and preparation file

您在 GitHub 中复制一份 AAPS 源代码（复刻，fork），用准备文件创建您的密钥库，构建好的应用会保存到您的 Google Drive 中。请按照下面的四个步骤操作。

```{note}
**已经在使用复刻构建**？请按照 [使用浏览器更新](../Maintenance/UpdateBrowserBuild.md) 中的说明继续更新，或者改用 AAPS Builder。要改用 AAPS Builder，请先从您的复刻中获取一份密钥库副本：请参阅 [从以前的浏览器构建转过来](#aaps-builder-from-fork)。
```

你需要在浏览器中打开多个标签页，并频繁地在它们之间切换。例如使用 Chrome 浏览器：

![fork_aaps](../images/Building-the-App/CI/BrowserBuildTabs.png)

```{note}
你需要在不同的标签页之间来回切换：建议在开始前关闭所有已打开的标签页，以防在切换过程中迷失操作步骤。
```

#### 您需要准备的东西

- A **Google account**, so the built app can be saved to your Google Drive.
- 一个 **GitHub 账户**（免费），您会在第 1 步中创建它。
- 一个可以同时打开多个标签页的**网页浏览器**（下面以 Chrome 为例）。
- 一个小的**用来运行准备文件的辅助工具**。您需要哪一个取决于您用来构建的设备。现在不需要安装任何东西，第 2 步会针对您的设备一步一步引导您：
  - **Computer (Windows / Mac / Linux):** Simple Web Server.
  - **iPhone / iPad：**不需要额外的应用，您使用系统自带的“文件”应用和浏览器。

#### 步骤

浏览器构建由一系列选择组成。请按顺序完成这些步骤：

1. **[创建您的 GitHub 复刻](BrowserBuildFork.md)**：创建您自己的 AAPS 源代码副本。
2. **[创建您的签名密钥库](BrowserBuildKeystore.md)**：这是关键的决定：生成新的密钥库（选项 1）或上传您现有的密钥库（选项 2），然后按照适合您设备的页面操作。
3. **[授权 Google Drive](BrowserBuildGoogleDrive.md)**：允许 GitHub 将构建好的应用保存到您的 Google Drive。
4. **[构建 APK](BrowserBuildAPK.md)**：运行 GitHub Actions 工作流，并选择您的版本和变体。

如果遇到问题，请参阅 **[浏览器构建：故障排除](../GettingHelp/BrowserBuildTroubleshooting.md)**。 For optional operations with a fork, see [exporting your keystore](#ci-keystore-export) or [cherry-picking a commit](#github-cherry-pick).

----

**从 [第 1 步 – 创建您的 GitHub 复刻](BrowserBuildFork.md) 开始 →**

```{toctree}
:hidden:

AAPS Builder <BrowserBuildAapsBuilder.md>
第 1 步：创建您的复刻 <BrowserBuildFork.md>
第 2 步：创建您的密钥库 <BrowserBuildKeystore.md>
第 3 步：授权 Google Drive <BrowserBuildGoogleDrive.md>
第 4 步：构建 APK <BrowserBuildAPK.md>
```
