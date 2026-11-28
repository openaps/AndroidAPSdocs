# 使用浏览器更新（复刻）

```{tip}
您是用 **AAPS Builder** 构建 AAPS 的吗？那么您不需要本页面：请参见[使用 AAPS Builder 更新 AAPS](#aaps-builder-updates)。
```

## 自行构建而非下载

由于医疗器械相关法规，**AAPS** 不提供下载。构建该应用供自己使用是合法的，但不得将副本提供给他人详情请参阅[常见问题页面](../UsefulLinks/FAQ.md)。

```{note}
In case you want to upgrade **AAPS** with a browser for the first time: copy your back-up keystore file to your Google Drive. Then follow the [Browser Build **AAPS** procedure](../SettingUpAaps/BrowserBuild.md) instead of this guide. 您不能创建新的密钥库（keystore），而必须选择您从电脑复制过来的那个密钥库。
This operation will be mandatory only the first time, then for successive upgrades you will be able to follow this guide.
```

```{tip}
**要改用 AAPS Builder 吗？** [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md) 是更简单的浏览器构建方式：不需要同步复刻（fork），您可以直接从 GitHub 下载应用。您不一定要改用：本指南仍然可以继续使用。如果您改用 AAPS Builder，请先从您的复刻中取得一份密钥库副本，具体请参见[从以前的浏览器构建迁移过来](#aaps-builder-from-fork)。否则，新的构建版本无法更新您手机上的 AAPS。
```

## Overview for updating to a new version of AAPS with a browser

```{contents} Steps for updating to a new version of AAPS
:depth: 1
:local: true
```

In case you experience problems, see separate page for [browser build troubleshooting](../GettingHelp/BrowserBuildTroubleshooting.md).

### Export your settings

从手机现有**AAPS**版本导出设置。您可能用不到它，但以防万一最好保存。

若忘记操作方法，请参阅[导出与导入设置](ExportImportSettings.md)。

(Update-to-new-version-update-your-repo)=
### Update your GitHub repository

[登录 GitHub](https://github.com/login)。

1. Select Repositories.
2. Scroll down and select your own AndroidAPS repository.

![选择 AndroidAPS 仓库](../images/update/CI/GitHubUpdate1.png)

3. 确认您使用的是您自己的 AndroidAPS 副本（Forked from nightscout/AndroidAPS，即从 nightscout/AndroidAPS 复刻而来）
4. 点击 Sync Fork 进行更新（落后的提交（commit）数量可能与图片中的不同）



![同步 AndroidAPS 仓库](../images/update/CI/GitHubUpdate2.png)

5. Tap Update Branch

![更新 AndroidAPS 仓库](../images/update/CI/GitHubUpdate3.png)

Note: if you have modified your copy of AndroidAPS by mistake, you will see this screen. Discard all changes (commits) to return to the released version.

![丢弃意外的修改](../images/update/CI/GitHubUpdate4.png)

You have now synchronized (updated) your own copy with the latest release of **AAPS**. Good job.

![仓库已同步](../images/update/CI/GitHubUpdate5.png)

### 运行工作流（workflow）以构建已签名的 APK

1. In your GitHub copy of AndroidAPS, select Actions.
2. Expand All Workflows.
3. Select AAPS-CI

![Actions AAPS-CI](../images/update/CI/GitHubActions1.png)

4. Scroll down and tap Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. Keep the branch set to master. In **Select AAPS Version**, check that **4.0.0**, the newest version at the top of the list, is selected. If your fork is not up to date, the preselected version is an older one: if you run the workflow with the form as it opens, you rebuild that older version and your app is not updated. Choose the [variant](#browserbuild-variant) (fullRelease), and then tap Run workflow.

   ```{note}
   The list of versions is part of the workflow in your fork. If **4.0.0** is missing, your fork is not synchronized yet: go back to [Update your GitHub repository](#Update-to-new-version-update-your-repo).
   ```



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. You will see the message Workflow run was successfully requested. Refresh your browser page and you will be able to monitor the build progress. When the action completes, the AAPS CI action will show a green tick mark. You have successfully built the updated version of **AAPS**. 这意味着主应用（Master）和 Wear 的 APK 现在会直接保存到您的 Google Drive 中（见下文）。 AAPSClient 的 APK 可以从 Github > nightscout > AndroidAPS 的[此处](https://github.com/nightscout/AndroidAPS/releases)下载


![监控工作流](../images/update/CI/GitHubActions4.png)


### Install the AAPS APK

1. Open your Google Drive
2. Browse into AAPS, select the new version folder and you will find both the phone and Android Wear versions.

![Google Drive 中的位置](../images/update/CI/GitHubActions5.png)

```{note}
从 2026 年 9 月起，根据您所在的国家，Google 的 [Android 开发者验证](#android-developer-verification) 可能会阻止通过点击文件来安装 APK。该页面介绍了免费的解决方法。
```

Continue [here](#Update-to-new-version-check-aaps-version-on-phone)

(update-browser-build-troubleshooting)=

## 故障排除

如果出现问题，请不要惊慌。

深呼吸！

Then check if your problem is already documented: see [AAPS Builder troubleshooting](#aaps-builder-troubleshooting) if you build with **AAPS Builder**, or [Browser build troubleshooting](#aaps-ci-troubleshooting) otherwise.

If you need further help, please reach out to other **AAPS** users on [Facebook](https://www.facebook.com/groups/AndroidAPSUsers) or [Discord](https://discord.gg/4fQUWHZ4Mw).
