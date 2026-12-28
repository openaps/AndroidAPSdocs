(transferring-and-installing-aaps-on-your-smartphone)=

# 传输和安装 AAPS

在上一部分[构建 **AAPS**](../SettingUpAaps/BuildingAaps.md) 中，您已经在电脑上构建了 **AAPS** 应用（一个 .apk 文件）。

接下来的步骤是把 **AAPS** APK 文件（以及您可能需要的其他应用，例如 BYODA、xDrip 或其他 CGM 接收应用）**传输**到您的 Android 智能手机上，然后**安装**这些应用。在智能手机上安装**AAPS**之后，您就可以继续进行[**配置AAPS闭环**](../SettingUpAaps/SetupWizard.md)了。

本页还介绍了 [Android 开发者验证](#android-developer-verification)（Google 从 2026 年 9 月开始推行的一项变更，会影响自己构建的应用的安装），以及在变更后仍然可用的[免费安装方法](#android-developer-verification-free-methods)。

```{contents} Table of contents
:depth: 1
:local: true
```

## 通过点击 APK 文件安装 AAPS

目前，您安装 **AAPS** 的方法是把 APK 文件传输到手机上，然后打开（“点击”）它。有多种方法可以将**AAPS** APK文件从计算机传输到智能手机。在这里，我们介绍两种不同的方法：

* 方法一 - 使用您的Google drive（Gdrive）
* 方法二 - 使用USB数据线

请注意，通过电子邮件传输可能会造成困难，因此不建议使用。

```{admonition} Android developer verification
:class: warning
Google 从 2026 年 9 月开始推行 [Android 开发者验证](#android-developer-verification)（先在巴西、印度尼西亚、新加坡和泰国推行；2027 年推广到全球）。在强制执行验证的地方，通过点击文件安装 APK（即下面两种方法所述的方式）会被阻止。这种情况下，请使用本页下方的一种[免费安装方法](#android-developer-verification-free-methods)。
```

### 方法 1. 使用Google drive传输文件

在您的网络浏览器中打开[Google.com](https://www.google.com/)，并登录到您的Google帐户。

在右上角，从谷歌菜单中选择“云端硬盘”应用。

![启动云盘应用程序](../images/install/GoogleDriveInWebbrowser.png)

点击左上角的**新建**（或在文件和文件夹下方的空白处点击右键），然后选择**上传文件**。

![使用Google Drive应用程序上传apk文件](../images/install/GoogleDriveUploadFile.png)

现在，Apk文件应该已经上传到了Google Drive。

#### 使用Google Drive应用执行APK文件进行安装

切换到您的手机并启动Google Drive应用。它是一个预装的应用程序，可以在其他谷歌应用程序所在的位置找到，或者通过搜索应用程序的名称来找到。

![启动Google Drive应用程序](../images/install/GoogleDriveMobileAPPLaunch.png)

在手机上的 Google Drive 应用中点击文件名，开始安装 apk。

![启动apk安装](../images/install/GoogleDriveMobileUploadedAPK.png)

如果您收到安全提示，说您目前不允许从 Google Drive 安装应用，请点击“设置”，只在这段很短的时间内允许，之后再禁止，因为一直开启会带来安全风险。

![Google Drive安全提示](../images/install/GoogleDriveMobileMissingSecuritySetting.png)

![Google Drive安全提示](../images/install/GoogleDriveMobileSettingSecuritySetting.png)

安装完成后，这一步就完成了。

您应该能够看到**AAPS**图标，并能够打开应用程序。

```{warning}
**重要安全提示​**
是否已禁用从Google Drive安装？
```

请继续[配置AAPS闭环](../SettingUpAaps/SetupWizard.md)。

### 方法 2. 使用USB数据线传输文件

传输 AAPS apk 文件的第二种方法是使用 [USB 数据线](https://support.google.com/android/answer/9064445?hl=en)。

使用USB数据线将电脑上的文件传输到手机上的“下载”文件夹中。

在手机上，您需要允许从未知来源安装应用。有关如何执行此操作的说明可以在互联网上找到（_例如_[这里](https://www.expressvpn.com/de/support/vpn-setup/enable-apk-installs-android/)或[这里](https://www.androidcentral.com/unknown-sources)）。

把文件拖过去传输完成后，在手机上打开“下载”（Downloads）文件夹，然后点击 AAPS apk 文件：

![“下载”文件夹中的 apk 文件](../images/install/install_01_downloads_apk.png)

第一次安装时，Android 会提示该手机不允许安装来自此来源的未知应用。点击“**设置**”：

![未知应用的安全提示](../images/install/install_02_unknown_apps_notice.png)

启用“**允许来自此来源的应用**”，然后返回：

![已启用“允许来自此来源的应用”](../images/install/install_04_unknown_apps_allowed.png)

再次点击 apk 文件，然后选择“**安装**”：

![安装提示](../images/install/install_05_install_prompt.png)

安装完成后，点击“**打开**”启动 **AAPS**，或点击“**完成**”以后再打开：

![应用已安装](../images/install/install_07_app_installed.png)

```{warning}
**重要安全提示**
安装完成后，请记得再次关闭“允许来自此来源的应用”，因为一直开启会带来安全风险。
```

请继续[配置AAPS闭环](../SettingUpAaps/SetupWizard.md)。

(transferring-installing-play-protect-warning)=
## Google Play Protect 警告

安装 **AAPS** 时，Google Play Protect 可能会警告您：该应用不安全，是为旧版 Android 构建的，并且不包含最新的隐私保护功能。

![Google Play Protect 警告](../images/troubleshooting/InstallGPP.png)

对于自己构建的应用，这是正常的。点击**更多详情**，然后点击**仍然安装**。

如果安装被**阻止**，并显示有关未经验证的开发者的消息（不只是警告），请参阅下文的 [Android 开发者验证](#android-developer-verification)。

(android-developer-verification)=

## Android 开发者验证

Google 正在推出 **Android 开发者验证**：在大多数 Android 手机上，只有由经过验证的开发者在 Google 注册过的应用才能安装。这也适用于通过 APK 文件安装的应用（“侧载”），而您自己构建的 **AAPS** 应用正是这样安装的。

### 有什么变化

当您在带有 Google 服务的手机（“经过认证”的 Android 设备，几乎所有带 Play 商店销售的手机都是）上安装 **AAPS** 时，Android 会检查该应用是否来自在 Google 注册过的开发者。如果不是，通过点击 APK 文件进行的正常安装就会被阻止。

**检查发生在安装或更新应用时。**它不会删除已经安装并正在运行的应用。

Google 正在逐步推行这项变更：

| 时间              | 会发生什么                                                    |
| --------------- | -------------------------------------------------------- |
| 2026年8月         | 免费的“有限分发”开发者账号向全球开放，“高级流程”开始逐步推送到手机                      |
| 2026 年 9 月 30 日 | 在**巴西、印度尼西亚、新加坡和泰国**，对从 Google Play 和其他少数应用商店安装的应用强制执行验证 |
| 2027            | 强制执行扩大到**世界其他地区**和**所有安装方式**，包括 APK 文件                   |

Google 在 [Android 开发者验证](https://developer.android.com/developer-verification)页面上发布了详细信息，其中包括[常见问题](https://developer.android.com/developer-verification/guides/faq)。 Google 可能仍会调整日期和细节；本页会随推行进展而更新。

### 这会影响我吗？

- **构建 AAPS 完全不受影响。**[浏览器构建](#browser-build)、[Android Studio 构建](ComputerBuild.md)和[命令行（CLI）构建](CLIBuild.md)与以前完全一样，您的密钥库（keystore）也不会改变。
- **您当前的 AAPS 会继续运行。**只有在安装或更新应用时才会检查验证。
- **如果您住在巴西、印度尼西亚、新加坡或泰国：**从 2026 年 9 月 30 日起，对从 Google Play 和其他少数应用商店安装的应用强制执行验证。 Google 表示，第一步不包括直接安装 APK 文件，因此 **AAPS** 应该仍能照常安装。尽管如此，请现在就准备好下面的一种[免费安装方法](#android-developer-verification-free-methods)，以免情况变化时措手不及。
- **如果您住在其他任何地方：**2027 年之前您这边不会有任何变化，暂时什么都不做也是合理的选择。但请趁一切还正常时，设置好下面的一种[免费安装方法](#android-developer-verification-free-methods)：如果到某次更新被拒绝的那天才发现被阻止，而[高级流程](#android-developer-verification-advanced-flow)还需要等待 24 小时，那就太晚了。
- **旧手机：**验证适用于运行 Android 7 或更高版本的手机，也就是所有能运行 **AAPS** 的手机。

(android-developer-verification-free-methods)=

## 免费安装 AAPS 的方法

您**不**需要向 Google 付任何费用就能继续使用 **AAPS**。有几种免费方法，请选择适合您情况的一种。

```{admonition} Which method should I use?
:class: tip
- 您有**电脑**（无论您用哪种方式构建 **AAPS**）：使用 [ADB](#android-developer-verification-adb)，如果您不想用命令行，可以使用[网页安装程序](#android-developer-verification-web)。两者都不需要验证，没有限制，也不需要 Google 账号。
- 您**完全没有电脑**：在手机上使用[高级流程](#android-developer-verification-advanced-flow)。
- 您希望在 Google 注册，使正常的“点击 APK”安装继续可用：有一种[免费的有限分发账号](#android-developer-verification-limited-account)，但它尚未在 **AAPS** 上测试过。
```

(android-developer-verification-adb)=

### 方法 1：使用 ADB 安装（需要电脑）

ADB（Android Debug Bridge）是 Google 官方的工具，用于通过 USB 数据线把应用从电脑安装到手机上。 Google 已确认**使用 ADB 安装的应用不需要验证**：没有等待期，没有设备数量限制，也不需要注册。

一次性准备：

1. 在手机上启用隐藏的开发者选项：进入 **设置** > **关于手机**（某些手机上是 **软件信息**），点击 **版本号** 七次，直到手机提示您已处于开发者模式。
1. 返回 **设置** 主界面，打开新出现的 **开发者选项**，然后启用 **USB 调试**。
1. 在电脑上，确保 ADB 可用：
   - 如果您使用 **Android Studio**，ADB 已经随它一起安装好了。
   - 否则，请下载 Google 免费的 [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools)，并解压该文件夹。不需要安装；ADB 就是该文件夹中的 `adb` 程序。

安装（以及以后更新）**AAPS**：

1. 用 USB 数据线将手机连接到电脑。不需要先把 APK 文件传输到手机上：ADB 会直接从电脑发送它。
1. 在手机上，接受 **允许 USB 调试吗？** 提示（仅第一次）。
1. 在电脑上，在包含 ADB 和 **AAPS** APK 文件的文件夹中打开终端（命令提示符），然后运行：

   ```
   adb install -r app-full-release.apk
   ```

   将 `app-full-release.apk` 替换为您的 APK 文件的实际名称。 `-r` 选项会更新已经安装的 **AAPS**，同时保留它的所有数据和设置。

1. 等待显示 `Success`。 **AAPS** 现在已经安装到您的手机上了。

以后每次更新都使用同样的命令。 [Wear OS 页面](../WearOS/WearOsSmartwatch.md)已经以同样的方式使用 ADB 来安装手表应用。

如果您不想用数据线：在 Android 11 及更高版本上，**无线调试**（同样在 **开发者选项** 中）可以通过 Wi-Fi 完成同样的操作，只需先用手机上显示的配对码进行一次配对。

(android-developer-verification-web)=

### 方法 2：从网页安装（需要电脑，不需要命令行）

如果您不习惯使用命令行，可以用一个网页直接在浏览器中完成 ADB 所做的一切。因为它通过与 ADB 相同的机制与手机通讯，所以它同样**不需要验证**，但不需要下载任何东西，不需要解压文件夹，也不需要输入命令。

如果您使用的是[浏览器构建](#browser-build)，而且从未打开过命令行，这是最简单的方式。

1. 在手机上启用 **USB 调试**（见上面 [ADB 方法](#android-developer-verification-adb)的第 1 步和第 2 步，只需设置一次）。
1. 在浏览器中打开 **[AAPS 网页安装程序](#web-installer)**。
1. 用 USB 数据线连接手机，然后按照页面上的说明操作：连接，选择您的 APK 文件，然后安装。

需要知道的三件事：

- 它只能在 **Chrome、Edge 或 Opera** 中使用。 Firefox 和 Safari 无法与 USB 设备通讯。
- 同一时间只能有一个程序使用手机的 ADB 连接，因此在连接前请**关闭 Android Studio**（或其他使用 ADB 的程序）。
- 以这种方式连接的网页会获得对您手机的完全控制权。**只使用上面的地址**，即 **AAPS** 文档中给出的地址，绝不要使用通过搜索引擎找到的安装页面。 **AAPS** 网页安装程序完全在您的浏览器中运行：您的 APK 文件不会上传到任何地方。

```{admonition} No computer? A second phone works too
:class: tip
网页安装程序也可以在**另一部 Android 手机上的 Chrome** 中使用，只需一根 USB-C 转 USB-C 数据线，这样即使家里没有电脑，家长也能把 **AAPS** 安装到孩子的手机上。
```

(android-developer-verification-advanced-flow)=

### 方法 3：在手机上使用“高级流程”（不需要电脑）

Google 为了解安装未经验证应用风险的有经验用户提供了一条例外途径，称为**高级流程**（advanced flow）。 Google 在强制执行之前，于 2026 年 8 月开始向手机推送这一功能，因此您现在就可以设置它。这是在手机上进行的一次性设置，需要 **24 小时**才能完成：

1. 启用隐藏的开发者选项（见上面 ADB 方法的第 1 步），然后打开 **设置** > **开发者选项** > **来自未经验证的开发者的应用**。
1. 打开 **允许来自未经验证的开发者的应用**。手机会要求您输入屏幕锁定密码，以确认是您本人。
1. 手机会询问是否有人要求您打开此设置，并说明银行、政府机构或警察绝不会要求您这样做。阅读警告，并确认没有人在逼迫或指导您（这是防范诈骗者的保护措施）。
1. **重启手机。**这会开始一次性的 **24 小时等待期**。
1. 24 小时后，再次进入 **设置** > **开发者选项** > **来自未经验证的开发者的应用**，完成设置。
1. 选择允许未经验证的应用 **7 天**还是**无限期**。对于 **AAPS**，请选择**无限期**，否则 7 天过后，您的下一次更新就会被阻止。

完成此设置后，安装或更新 **AAPS** APK 的方式与现在相同，只是会多一个警告，说明该应用来自未经验证的开发者，请点击**仍然安装**。

需要了解：

- 之后您可以再次关闭 **开发者选项**：高级流程会保持启用。 Google 也不会给应用（例如银行应用）任何方法来检测高级流程是否已启用。
- 如果您关闭高级流程，安装**或更新** **AAPS** 会再次被阻止（已安装的 **AAPS** 会继续运行）。您有 10 分钟的时间可以重新打开它；超过时间后，24 小时等待期会重新开始。
- 更改手机时钟不会缩短等待期，ADB 也无法跳过等待期。
- Google 表示，您的选择会随您的 Google 账号同步到您的其他设备，因此换新手机时应该不需要再等待 24 小时。
- 如果您在开发者选项中找不到 **来自未经验证的开发者的应用**，说明您的手机还没有收到此功能。此功能由一个名为 **Android Developer Verifier** 的系统组件提供，Google 正在通过 Play 商店逐步推送它。您可以在 Play 商店中打开 **Android Developer Verifier**，以加快推送。

```{note}
Google 称这是第一个版本，屏幕和步骤可能还会变化；最终版本发布后，本节会补充截图。
```

(android-developer-verification-limited-account)=

### 方法 4：在 Google 注册（免费的有限分发账号）

Google 为业余爱好者和个人使用提供了一种**免费**的开发者账号类型，称为**有限分发账号**，从 2026 年 8 月起向所有人开放：

- **不需要政府身份证件**，**不收费**（与付费开发者账号不同，个人使用 **AAPS** 不需要付费账号）。您需要一个开启了两步验证的 Google 账号、一个包含您法定姓名和地址的 Google 付款资料，以及一个联系电子邮件地址。
- 您需要在 Google 的 Android Developer Console 中注册应用的软件包名称，并通过手机与控制台之间的二维码或链接握手，授权最多 **20 台设备**安装该应用。
- 注册后，在已授权的手机上，正常安装方式（点击 APK 文件）就可以再次使用，不需要 ADB，也不需要高级流程。
- 有限分发账号以后可以升级为完整账号，但不能反过来。

```{warning}
Google 还没有说明，当很多人构建同一个开源应用时注册如何进行：每个自己构建的 **AAPS** 都使用相同的软件包名称（`info.nightscout.androidaps`），但签名密钥不同，而 Google 的常见问题中说明，已被他人使用的软件包名称不能直接认领，需要额外审核。这种审核的结果未知，付费开发者账号（25 美元和政府身份证件）在这里也没有帮助：付费只会取消 20 台设备的上限，不会免除软件包名称的审核。

因此，目前还无法编写分步说明。在 **AAPS** 上测试过注册之后，本节会补充完整。在此期间，上面的 ADB、网页安装程序和高级流程都是可靠的替代方法。
```

## 哪些不会改变

- 使用三种[构建方法](BuildingAaps.md)中的任意一种自己构建 **AAPS**。
- 您的 GitHub 账号、您的构建仓库（AAPS Builder）或复刻（fork），以及您的密钥库（keystore）。
- 您已安装的 **AAPS** 应用、您的设置和您的[目标（Objectives）](CompletingTheObjectives.md)。
- 没有 Google 服务的手机，以及一般的 [ADB 安装](#android-developer-verification-adb)。

## 获取帮助途径

1. 有关验证本身的问题，请**阅读** Google 的[开发者验证常见问题](https://developer.android.com/developer-verification/guides/faq)。
2. 如果安装被阻止，请在 [Discord](https://discord.gg/4fQUWHZ4Mw) 的 *#AAPS* 频道或其他[社区频道](../GettingHelp/WhereCanIGetHelp.md)中**提问**。
3. 请求帮助时，请说明您的手机品牌和型号、Android 版本、所在国家，以及安装失败时显示的确切消息。

```{toctree}
:hidden:

AAPS 网页安装器 <WebInstaller.md>
```
