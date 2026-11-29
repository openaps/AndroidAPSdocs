(github-build-apk)=

# 浏览器构建 – 第 4 步：构建 APK

```{note}
这是[浏览器构建](BrowserBuild.md)的**第 4 步**。请先完成[第 3 步 – 授权 Google Drive](BrowserBuildGoogleDrive.md)。
```

## 使用 AAPS-CI GitHub Actions 构建 AAPS APK
 - 适合普通用户。

```{tab-set}

:::{tab-item} Wiki
### 运行工作流（workflow）以构建已签名的 APK

1. In your GitHub copy of AndroidAPS, select Actions.
2. Expand All Workflows.
3. 选择 AAPS-CI

![Actions AAPS-CI](../images/update/CI/GitHubActions1.png)

4. Scroll down and tap Run Workflow.

![Run Workflow](../images/update/CI/GitHubActions2.png)

5. **Use workflow from** 保持为 master 分支。在 **Select AAPS Version** 中，选择您要构建的 **AAPS** 版本（通常是最新版本）。选择[变体](#browserbuild-variant)（fullRelease），然后点击 Run workflow。



![Run Workflow](../images/update/CI/GitHubActions3.png)

6. You will see the message Workflow run was successfully requested. Refresh your browser page and you will be able to monitor the build progress. When the action completes, the AAPS CI action will show a green tick mark. You have successfully built the updated version of Android APS.

![Monitor Workflow](../images/update/CI/GitHubActions4.png)

### 安装 AAPS APK

1. 打开您的 Google Drive
2. Browse into AAPS, select the new version folder and you will find both the phone and Android Wear versions.

![Google Drive Location](../images/update/CI/GitHubActions5.png)
:::

:::{tab-item} 视频
<div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
  <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
    <iframe
      src="https://geo.dailymotion.com/player/x9rdwms.html?video=x9rdwms&loop=true&mute=true"
      loading="lazy"
      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
      frameborder="0"
      allowfullscreen>
    </iframe>
  </div>
</div>
:::  

```

## 选择构建版本

**只有 3.3.2.1 及以上的 AAPS 版本可以用浏览器方法构建。**

点击 **Select AAPS Version**，然后选择要构建的版本。最新版本在列表的最上面。

![Select AAPS Version 列表](../images/Building-the-App/CI/BrowserBuildVariant2.png)

(browserbuild-variant)=

## 选择构建变体

*注意：Android 应用和 Android Wear 应用都会自动构建。*

  - 选择您需要的变体：
    - fullRelease：用于常规的泵使用，具有完整功能。
    - [aapsclientRelease、aapsclient2Release、aapsclient3Release](#RemoteControl_aapsclient)：用于照护者（需要 [Nightscout](../SettingUpAaps/Nightscout.md)）。 `aapsclient3Release` 构建的是 **AAPSClient3**，从 **AAPS** 4.0 版本开始提供（请参见[关于 AAPSClient、AAPSClient2 和 AAPSClient3](#remotecontrol-aapsclient-versions)）。
    - pumpcontrolRelease：用来代替您的泵应用/控制器

![](../images/Building-the-App/CI/BrowserBuildVariant3.png)

以 “Debug” 结尾的变体表示 APK 将以调试模式构建，这对开发者排查问题很有用。

<!-- If you want to test the items in a pull request has been moved to dev page /AdvancedOptions/DevBranch.md -->

----

构建成功后，APK 会保存到您的 Google Drive。请继续阅读[传输和安装 AAPS](TransferringAndInstallingAaps.md)。

```{note}
从 2026 年 9 月起，根据您所在的国家，Google 的 [Android 开发者验证](#android-developer-verification) 可能会阻止通过点击文件来安装 APK。该页面介绍了免费的解决方法。
```

如果构建失败，请先[在构建日志中查找出错原因](#aaps-ci-read-the-logs)，然后参见[浏览器构建：故障排除](../GettingHelp/BrowserBuildTroubleshooting.md)。要在构建中加入某个特定的提交（commit），请参见 [cherry-pick 一个提交](#github-cherry-pick)。
