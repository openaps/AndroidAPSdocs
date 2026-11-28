(aaps-builder)=

# 使用 AAPS Builder 进行浏览器构建

```{note}
这是在 **Android 手机**上构建 AAPS 的推荐方法。它也可以在任何电脑浏览器中使用。关于从电脑或 iPhone 构建的其他方法，请参阅 [AAPS 浏览器构建指南](BrowserBuild.md) 概述。
```

```{contents} In this page
:backlinks: entry
:depth: 2
```

**AAPS Builder** 在 GitHub（免费的代码托管网站）中为您构建 AAPS 应用。手机上无需安装任何东西，也无需打开准备文件。

A setup page walks you through it. 第一次大约需要 10 分钟：

1. Create your own **private copy** of AAPS Builder in your GitHub account: the setup page opens GitHub with everything filled in, you only confirm. The build workflow, the file that tells GitHub how to build AAPS, is already in it.
2. Create or upload your **signing key** (the keystore).
3. Give the key to your repository as a GitHub **secret**.
4. **Build** the app. One build takes 15 to 30 minutes.
5. **Download and install** the app on your phone.

您**不**需要复刻（fork）AndroidAPS：每次构建时，AAPS 源代码都会从官方 AndroidAPS 仓库下载。您也**不**需要 Google Drive：您直接从 GitHub 下载应用。

```{admonition} Where the code comes from
:class: note

The build workflow is maintained by the AAPS developers in the [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) repository, and your repository is a copy of it. The [workflow](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml) in your copy is short: it runs the [build steps](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/aaps-builder.yml) kept in that repository, so improvements reach you without any change to your repository. You can read both files. 构建时，工作流（workflow）只下载官方 AAPS 源代码和 GitHub 自己的构建工具。您的密钥库（keystore）永远不会离开您的浏览器和您的私有仓库。
```

(aaps-builder-before-you-start)=

## 开始之前

您需要：

- 一个 **GitHub 账户**（免费）。如果您还没有，请先在 [github.com](https://github.com/signup) 上创建一个。
- 一个**网页浏览器**：手机上的 Chrome，或电脑上的任何浏览器。开始之前，请在该浏览器中登录 github.com。
- **手机上装有 GitHub 应用？** 您可以保留它。这样设置页面的某些按钮会打开该应用，而不是 Chrome。 Building works in the app, but the app **cannot download** the finished AAPS: [step 5](#aaps-builder-step5) shows how to switch to Chrome for the download.
- 如果您以前构建过 AAPS，并且想在不重新安装的情况下更新它，还需要您**现有的密钥库**（`.jks` 文件）、它的密码和它的别名。

```{warning}
**您的构建仓库必须保持私有。** 能看到该仓库的任何人都能看到构建产生的所有内容。设置页面会为您创建一个私有仓库。 Never change it to public, and don't **fork** AAPS Builder instead: a fork is always public.

私有仓库每月有 2000 分钟免费的 GitHub Actions 时间，足够进行多次构建。
```

```{warning}
**新密钥还是现有密钥：这决定了您能否更新 AAPS。**

- **您的手机上已经有 AAPS，并且构建它的密钥库还在**：在设置页面上选择 **我已有密钥库** 并上传它。您的下一次构建将直接更新 AAPS。以前用旧的浏览器构建方法（您自己的 fork）构建过 AAPS？您的密钥库在您的 fork 中：[请先获取它的副本](#aaps-builder-from-fork)。
- **您第一次构建 AAPS，或者您丢失了密钥库或它的密码**：选择 **创建新密钥**。用新密钥签名的应用**无法更新**用另一个密钥签名的 AAPS。 You must export your settings, copy the file off your phone, uninstall the old AAPS, install the new one, then import your settings: see [Reinstalling AAPS with a new keystore](#reinstall-aaps).

以后请一直使用同一个密钥。创建新密钥时，请下载页面提供的备份，并把它和它的密码以及它的别名（`key0`）一起保存在手机以外的安全地方。
```

(aaps-builder-from-fork)=

## 从旧的浏览器构建方法（fork）转过来

如果您从未用旧的浏览器构建方法（在 GitHub 中有您自己的 AndroidAPS 副本，即 fork，并使用准备文件和 Google Drive）构建过 AAPS，请跳过本节。

您的密钥库以 secret 的形式保存在您的 fork 中。 GitHub 不会再次显示 secret，因此您无法把它复制到新仓库。 Get a copy of your keystore first, then use it in [step 2](#aaps-builder-step2) with **I already have a keystore**.

```{warning}
不要选择 **创建新密钥**。用新密钥构建的 AAPS 无法更新您手机上的 AAPS。
```

您属于哪种情况？

- **您使用了选项 2**（您上传了自己在 Android Studio 中创建的密钥库），并且您仍有 `.jks` 文件、它的密码和它的别名：这里无需任何操作。 Use that file in step 2.
- **您使用了选项 1**（准备文件创建了您的密钥），或者您已经没有密钥库文件：请按下面的方法从您的 fork 中导出它。

从您的 fork 中导出密钥库：

1. 在您的 fork 中，打开 **Settings** → **Secrets and variables** → **Actions**，添加一个名为 `ZIP_PASSWORD` 的 secret。请选择只包含英文字母和数字的密码。它用于保护您将要创建的文件。
2. 打开您 fork 的 **Actions** 标签页，点击 **CI Keystore Export**，然后点击 **Run workflow**。更多详情：[导出您的密钥库](#ci-keystore-export)。
3. 当运行显示绿色对勾时，打开您的 Google Drive：文件 `keystore.zip` 在 **AAPS** → **KeyStore** 文件夹中。如果运行在 Google Drive 步骤失败，说明您 fork 的 Google Drive 访问权限已过期：请参阅 [Google 刷新令牌已过期](#aaps-ci-google-token-expired)。
4. 下载 `keystore.zip`，并用您的 `ZIP_PASSWORD` 打开它：在电脑上打开，或在手机上用能打开加密 ZIP 文件的文件管理器应用打开。其中包含：
   - `keystore.jks`：您的密钥库，
   - `keyStoreInfo.txt`：您的 `KEYSTORE_PASSWORD`、`KEY_PASSWORD` 和 `ALIAS`（通常是 `key0`）。
5. 把 `keystore.jks` 复制到您的手机（或 Google Drive，以便从那里选择它）。

In [step 2](#aaps-builder-step2) of the setup page:

1. 点击 **我已有密钥库**。
2. 在 **密钥库文件** 中，选择 `keystore.jks`。
3. 在 **密钥库密码** 中，输入 `keyStoreInfo.txt` 中的 `KEYSTORE_PASSWORD`。
4. 在 **密钥别名** 中，选择或输入 `keyStoreInfo.txt` 中的 `ALIAS`。
5. 如果 `KEY_PASSWORD` 与 `KEYSTORE_PASSWORD` 不同，请取消勾选 **密钥密码与密钥库密码相同**，然后输入 `KEY_PASSWORD`。

请把 `keystore.zip` 和它的 `ZIP_PASSWORD` 保存在手机以外的安全地方：它是您密钥的备份。

To also save the builds of AAPS Builder in Google Drive, do [step 6](#aaps-builder-google-drive): the setup page gets a new `GDRIVE_OAUTH2` for you. 在用 AAPS Builder 构建的 AAPS 安装到您的手机上之前，您可以保留您的 fork。

## 打开设置页面

**→ [打开 AAPS Builder 设置页面](#aaps-builder-setup)**

The setup page is part of this documentation, in your language. Keep this page open in another tab as well: the sections below explain each step of the setup page in more detail, with screenshots.

设置页面会在新的 Chrome 标签页中打开每个 GitHub 页面。要回到设置页面，请点击 Chrome 地址栏旁边的标签页按钮（带数字的方框），然后选择 AAPS Builder 设置页面。

![Tab switcher](../images/Building-the-App/CI/AapsBuilder36_TabSwitcher.png)

设置页面完全在您的浏览器中运行：您的密钥和密码不会被发送到任何地方，只会进入您自己粘贴它们的 GitHub secret（密钥）中。只有您的 GitHub 用户名会发送给 GitHub，用于检查它是否存在。它会记住您的 GitHub 用户名和仓库名称，因此您可以随时回来，重新打开您的 secret 页面或您的构建。

![AAPS Builder 设置页面](../images/Building-the-App/CI/AapsBuilder30_Step1.png)

(aaps-builder-step1)=

## 第 1 步 – 创建您的私有构建仓库

This step creates your own private copy of AAPS Builder in your GitHub account, with the build workflow already in it. 只有您能看到它和它构建的应用。

1. 请确保您已在此浏览器中登录 github.com。

2. 在 **您的 GitHub 用户名** 中，输入您的 GitHub 用户名，而不是您的电子邮件地址。页面会通过 GitHub 检查它：**✓ 已找到 GitHub 用户** 表示用户名正确。

3. 在 **您的仓库名称** 中，保留建议的名称 `my-aaps`。如果您已经用其他名称创建了仓库，请准确输入该名称。

   ```{note}
   **Already have an AAPS Builder repository** (made with an earlier version of the setup page)? Don't create a new one: type its exact name, skip **Create my private repository**, and update its workflow once as explained in [Updating AAPS](#aaps-builder-updates). Your secrets stay as they are. If you want a new repository anyway, choose a name you don't have yet, for example `my-aaps-2`, and use the same keystore in step 2.

   Don't type the name of your fork of AndroidAPS: a fork is public, and it already builds with its own **AAPS CI** workflow.
   ```

   ![已填写的设置页面第 1 步](../images/Building-the-App/CI/AapsBuilder31_Step1Filled.png)

4. 检查 **您的仓库：** 这一行：它显示 `github.com/<your username>/my-aaps`。 The setup page remembers the name from your last visit: check it every time before you use its buttons.

5. 点击 **创建我的私有仓库**。

   ![The repository line and the Create my private repository button](../images/Building-the-App/CI/AapsBuilder33_Step1Button.png)

6. GitHub opens **Create a new repository** in a new tab. Everything is already filled in: under **Start with a template**, the template `nightscout/aaps-builder` with **Include all branches** off, and under **General**, your account as **Owner** and the name you chose.

   ![GitHub 的 Create a new repository（创建新仓库）页面](../images/Building-the-App/CI/AapsBuilder32_GitHubNewRepo.png)

   Don't change anything.

7. Scroll down: under **Configuration**, **Choose visibility** is already **Private**. Tap the green **Create repository** button.

   ![Visibility Private and the Create repository button](../images/Building-the-App/CI/AapsBuilder34_GitHubCreate.png)

   GitHub shows your new repository: it contains a folder `.github` (with the build workflow) and a file `README.md`. **返回设置页面标签页**，进行第 2 步：点击 Chrome 地址栏旁边的标签页按钮，然后选择设置页面。

   ![New repository](../images/Building-the-App/CI/AapsBuilder35_RepoCreated.png)

```{warning}
**Your new repository is empty**, with no files? It was not created from the template, and it cannot build. Delete it (**Settings** → bottom of the page → **Delete this repository**), then tap **Create my private repository** on the setup page again.
```

```{tip}
GitHub says **my-aaps already exists in this account**? You already have your repository: close the GitHub tab and go on with the setup page. If your key is already in it, continue with [step 4](#aaps-builder-step4). See [troubleshooting](#aaps-builder-ts-repo-exists).
```

(aaps-builder-step2)=

## Step 2 – Your signing key

应用必须用您自己的密钥签名。请选择两个标签页中的一个。请先阅读[新密钥还是现有密钥的警告](#aaps-builder-before-you-start)。

![Setup page step 2: the two key options](../images/Building-the-App/CI/AapsBuilder40_Step3.png)

### 我已有密钥库

1. 点击 **我已有密钥库**。
2. 在 **密钥库文件** 中，选择您的 `.jks` 文件（或 `.keystore`、`.p12`、`.pfx`）。在手机上，请先把文件复制到手机或 Google Drive。
3. 在 **密钥库密码** 中，输入密钥库的密码。
4. 在 **密钥别名** 中，从列表中选择您的别名；如果没有列表，请输入它。用 Android Studio 创建的密钥库，别名通常是 `key0`。
5. 如果您的密钥密码与密钥库密码不同，请取消勾选 **密钥密码与密钥库密码相同**，然后输入密钥密码。
6. 点击 **检查并继续**。

页面会在您的设备上检查密码和别名。**密钥库正常！ Continue with step 3.** means everything is right. 如果页面显示密码将在构建时检查，请照样继续：如果有问题，构建会告诉您。

### 创建新密钥

1. 点击 **创建新密钥**。

2. 选择一个密码，并输入两次。规则：至少 8 个字符，只能使用字母 a–z 和 A–Z、数字 0–9 以及符号，例如 `! ? #`。不能有空格，不能有带重音的字母，也不能有 `|` 字符。

3. 点击 **创建密钥**。几秒钟后会显示 **密钥已创建**。

   ![新密钥表单，密码已输入两次](../images/Building-the-App/CI/AapsBuilder41_NewKey.png)

4. 点击 **下载备份（aaps-keystore.jks）**。如果 Chrome 询问 **要再次下载文件吗？**，说明您的手机上已经有一个同名的较早备份：请点击 **再次下载**。 Chrome 会把新密钥保存为 `aaps-keystore (1).jks`：这就是与此密钥对应的文件，请保留它，不要与较早的文件混淆。

   请把这三样东西放在一起，保存在手机以外的安全地方（例如您自己的云存储）：

   - 文件 `aaps-keystore.jks`，
   - 您的密码，
   - 密钥的别名：**`key0`**。

   如果您以后用其他方式构建 AAPS（例如使用 Android Studio），这三样都需要。用较早版本的设置页面创建的密钥，别名是 `aaps`。

   ![密钥已创建，以及备份框](../images/Building-the-App/CI/AapsBuilder42_KeyCreated.png)

(aaps-builder-step3)=

## Step 3 – Give the key to your repository

Step 3 unlocks when step 2 is done. 您的密钥、它的密码和它的别名被打包成一个值，即 `KEYSTORE_SET` secret。

1. 点击 **打开 secret 页面**。

![Setup page step 3](../images/Building-the-App/CI/AapsBuilder43_Step4.png)

2. GitHub 会打开您仓库的 **New secret**（新建 secret）页面。在手机上，它在设置菜单下方：请向下滚动。

![GitHub 的 New secret 表单](../images/Building-the-App/CI/AapsBuilder11_NewSecret.png)

3. 切换到设置页面标签页，点击 **复制名称**。切换回 GitHub 标签页，把它粘贴到小的 **Name**（名称）字段中。名称是 `KEYSTORE_SET`。

4. 切换到设置页面标签页，点击 **复制 secret**。切换回 GitHub 标签页，把它粘贴到大的 **Secret** 框中（在手机上长按）。 secret 是一段很长的代码，有几千个字符：设置页面会在按钮旁边显示它的前几个字符。不要在那里粘贴 `KEYSTORE_SET` 这个词。

5. 点击 **Add secret**（添加 secret）。 `KEYSTORE_SET` 现在显示在 **Repository secrets**（仓库 secret）下。

![Repository secrets 列表中有 KEYSTORE_SET](../images/Building-the-App/CI/AapsBuilder13_SecretList.png)

此操作只需做一次。

```{tip}
GitHub 显示 **Page not found**（404，找不到页面）？请先检查您是否已在此浏览器中登录 github.com：未登录时，GitHub 对私有仓库显示 404。否则，说明第 1 步中的用户名或仓库名称与您的仓库不一致。请在 github.com 上检查名称，在第 1 步中更正它，然后再次点击该按钮。
```

(aaps-builder-step4)=

## Step 4 – Build the app

1. 在设置页面上，点击 **打开构建页面**。 GitHub 会打开您仓库的 **Build AAPS** 页面。

   ![GitHub 的 Build AAPS 页面和 Run workflow 按钮](../images/Building-the-App/CI/AapsBuilder15_BuildPage.png)

   如果打开的是 **GitHub 应用**：请点击 **RUN WORKFLOW**，检查版本和变体，然后再次点击 **RUN WORKFLOW**。应用可能仍然显示 **Nothing to see here**：请向下拉列表刷新，即可看到您的构建。然后继续下面的第 4 步。

2. If GitHub asks, tap the green button to enable workflows.

   The list of workflows shows two entries: use **Build AAPS**. Ignore **AAPS Builder**: it holds the build steps and has no **Run workflow** button.

3. 点击 **Run workflow**（运行工作流）。会打开一个小表单：
   - **Version**: keep `latest` to build the newest AAPS release, or type a release number such as `4.0.0`.
   - **Variant**（变体）：与泵一起正常使用时，请保留 `fullRelease`。其他变体在[构建变体](#browserbuild-variant)中有说明。 `aapsclient3Release` builds **AAPSClient3**, available from **AAPS** version 4.0 (see [About AAPSClient, AAPSClient2 and AAPSClient3](#remotecontrol-aapsclient-versions)).
   - 点击绿色的 **Run workflow** 按钮。

   ![Run workflow 表单，选择了 latest 和 fullRelease](../images/Building-the-App/CI/AapsBuilder16_RunWorkflow.png)

4. 构建开始并显示 **In progress**（进行中），分为两部分：先是 **AAPS / Check**，然后是 **AAPS / Build AAPS**。

   ![构建进行中](../images/Building-the-App/CI/AapsBuilder45_BuildRunning.png)

5. 请等待 15 到 30 分钟。绿色对勾表示构建已完成。红色叉号表示构建失败：请打开该构建查看消息，然后参阅[故障排除](#aaps-builder-troubleshooting)。

   ![已完成的构建，带绿色对勾](../images/Building-the-App/CI/AapsBuilder22_BuildDone.png)

   ```{tip}
   **构建完成时的电子邮件：** GitHub 只在构建失败时给您发电子邮件。如果构建成功时也想收到电子邮件：在 github.com 上，打开您的头像 → **Settings** → **Notifications** → **System** → **Actions**，然后取消勾选 **Only notify for failed workflows**。
   ```

如果没有 **Build AAPS** 或 **Run workflow** 按钮：

- Open your repository and check that it has a folder `.github` with the file `workflows/build.yml`. If the repository is empty, it was not created from the template: delete it (**Settings** → bottom of the page → **Delete this repository**) and do [step 1](#aaps-builder-step1) again with the button.
- The file is there, but GitHub shows **This workflow does not exist**: see [troubleshooting](#aaps-builder-ts-workflow-not-found).
- 打开 **Actions** 标签页。如果显示工作流已被禁用，请点击绿色按钮启用它们，然后点击列表中的 **Build AAPS**。

(aaps-builder-step5)=

## Step 5 – Install the app on your phone

```{warning}
**每次更新前**，请在 AAPS 中[导出您的设置](#ExportImportSettings-Automating-Settings-Export)，并把文件复制到**手机以外**的地方（Google Drive、Dropbox……）。也请在那里保存几个较早的导出文件和 APK 文件，这样您随时都可以回退。
```

1. 在手机上，用 **Chrome** 打开设置页面。如果需要，请登录 github.com。
2. 点击 **打开我的构建**，然后点击最新的带绿色对勾的构建。

   ```{admonition} The GitHub app opened instead of Chrome?
   :class: note

   GitHub 应用无法下载构建。在应用中，打开最新的构建，然后点击 **Artifacts ↗**，或者点击顶部的分享图标并选择 **Chrome**（或 **复制链接**，然后把链接粘贴到 Chrome 的地址栏中）。构建会在 Chrome 中打开：请在那里继续下一步。

   要让 GitHub 链接不再在应用中打开：Android **设置** → **应用** → **GitHub** → **默认打开** → 关闭 **打开支持的链接**。
   ```

   ![已完成的构建：状态 Success 和 2 个 artifact](../images/Building-the-App/CI/AapsBuilder50_RunSummary.png)

3. 向下滚动到构建摘要，点击 **Download AAPS** 链接。

   ![带 Download AAPS 链接的构建摘要](../images/Building-the-App/CI/AapsBuilder51_DownloadLink.png)

   ```{tip}
   请用手指在文字上滚动，不要在构建步骤的图上滚动：否则移动的是图，而不是页面。
   ```

   您也可以继续向下滚动到 **Artifacts**，点击 `aaps-….apk` 旁边的下载图标。

   ![包含手机应用和手表应用的 Artifacts](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

4. 下载完成后，打开 Chrome 的菜单 **⋮** → **下载内容**，点击 `aaps-….apk` 并选择 **安装**。如果系统询问，请允许安装来自此来源的应用。

   ![Chrome 的下载内容中的 AAPS APK](../images/Building-the-App/CI/AapsBuilder29_Downloads.png)

`aaps-wear-….apk` 是智能手表应用。如果您不使用智能手表，请跳过它。

应用会在构建页面上保留 **14 天**。它不会显示在您仓库的 **Code** 下。请把它和您导出的设置一起复制到手机以外的安全地方。

有关安装应用的更多方法，请参阅[在智能手机上传输和安装 AAPS](TransferringAndInstallingAaps.md)。

```{note}
从 2026 年 9 月起，根据您所在的国家，Google 的 [Android 开发者验证](#android-developer-verification) 可能会阻止通过点击文件来安装 APK。该页面介绍了免费的解决方法。
```

(aaps-builder-google-drive)=

## Step 6 (optional) – Also save the app in Google Drive

您也可以让每次构建都保存到您的 Google Drive 中的 `AAPS/<version>` 文件夹。这是可选的：应用始终可以在构建页面上获取。

这需要再添加一个 secret：`GDRIVE_OAUTH2`。 Step 6 of the setup page gets it from Google for you, on a phone or a computer. **AAPS** can then only see and change the files it creates in your Google Drive, nothing else.

1. On the setup page, tap **Connect Google Drive**. Google opens in a new tab.

2. Choose your Google account and allow access. If Google says the app is not verified, tap **Advanced**, then **Go to …**.

   ![Choose an account](../images/Building-the-App/CI/AapsBuilder61_GoogleChoose.png)

   ![Continue](../images/Building-the-App/CI/AapsBuilder63_GoogleContinue.png)

3. The new tab then shows an error such as **This site can't be reached** or **127.0.0.1 refused to connect**. **This is expected:** Google's answer is in the address of that tab. Tap the address bar, then the copy icon next to the address (on a computer: select the whole address and copy it). It starts with `http://127.0.0.1:47913/`.

   ![This site can't be reached](../images/Building-the-App/CI/AapsBuilder64_GoogleAnswer.png)

   ![Copy icon](../images/Building-the-App/CI/AapsBuilder65_CopyAddress.png)

4. Go back to the setup page tab within a few minutes: Google's answer is only valid for a short time, and only once. Paste the address into **Paste the copied address here** and tap **Get GDRIVE_OAUTH2**. The page shows **GDRIVE_OAUTH2 is ready**.

   ![Address pasted](../images/Building-the-App/CI/AapsBuilder67_Pasted.png)

   ![GDRIVE_OAUTH2 is ready](../images/Building-the-App/CI/AapsBuilder68_Ready.png)

5. 点击 **打开 secret 页面**。点击 **复制名称**，然后把它粘贴到小的 **Name** 字段中（名称是 `GDRIVE_OAUTH2`）。 Tap **Copy secret**, paste it into the big **Secret** box and tap **Add secret**.

   ![Add the secret](../images/Building-the-App/CI/AapsBuilder69_AddSecret.png)

从下一次构建开始，APK 也会保存到 Google Drive 中。

Already have a `GDRIVE_OAUTH2` value from the preparation file of the other browser build methods? It works too: add it as the `GDRIVE_OAUTH2` secret.

如果您 6 个月没有构建，或者更改了 Google 密码，Google 会停止访问权限。构建会告诉您这一点：请重新执行这些步骤。请参阅 [Google 刷新令牌已过期](#aaps-ci-google-token-expired)。

(aaps-builder-updates)=

## 更新 AAPS

您的仓库从不自己构建任何东西：由您决定何时构建、构建哪个版本和哪个变体。当 AAPS 发布新版本时：

1. [Back up your settings](#aaps-builder-step5) as explained in step 5.
2. Build the new version as in [step 4](#aaps-builder-step4). 保留 `latest`，或输入发布版本号。
3. Download and install it as in [step 5](#aaps-builder-step5).

**Updates of the build steps** reach you by themselves: at every build, your repository runs the build steps released by the AAPS developers in nightscout/aaps-builder. Nothing changes in your repository, and there is no automatic build.

**Updates of your workflow file** are rare: only when the **Run workflow** form changes, for example for a new build variant, or once if your repository was made with an earlier version of the setup page (an empty repository with a short workflow file) or from the old template. The [Docs updates & changes](../Maintenance/DocumentationUpdate.md) page says so. Your `KEYSTORE_SET` secret stays as it is. On the setup page, open **Updating your copy** at the end of step 1:

1. Tap **Open the newest workflow**. On a computer, click the **copy icon** ("Copy raw file") at the top right of the file. On a phone, open the **plain-text version** instead, press and hold the text, then **Select all** and **Copy**.
2. Tap **Open my workflow file**, then the **⋯** menu at the top right of the file and **Edit file… In place** (on a computer, click the pencil).
3. Replace the whole text with the copied workflow (long press on a phone: **Select all**, then **Paste**).
4. Tap **Commit changes…**, then **Commit changes**.

The first line of the file shows its version.

## 故障排除

Something went wrong? See [AAPS Builder troubleshooting](#aaps-builder-troubleshooting).

```{toctree}
:hidden:

AAPS Builder setup page <BrowserBuildAapsBuilderSetup.md>
```
