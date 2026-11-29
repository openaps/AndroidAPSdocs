(aaps-ci-google-drive-auth)=

# 浏览器构建 – 第 3 步：授权 Google Drive

```{note}
这是[浏览器构建](BrowserBuild.md)的**第 3 步**。请先完成[第 2 步 – 创建您的签名密钥库](BrowserBuildKeystore.md)。
```

```{warning}
无论您之前按照哪一套说明操作（选项 1 或选项 2），都必须添加 Google Drive 授权，才能成功使用浏览器构建。
```

注意：如果您已经在视频中完成了这一部分，现在可以直接跳到[第 4 步 – 构建 APK](BrowserBuildAPK.md)。

```{warning}
如果 Google 授权没有开始，或准备页面出错，请关闭准备页面，按照第 2 步中相同的方法再次打开 `aaps-ci-preparation.html`，然后重新开始这一步。请参阅[故障排除](#aaps-ci-preparation-web)。
```

返回准备页面的标签页。

向下滚动到 Google Drive Auth 部分，然后点击 Start Auth。

![](../images/Building-the-App/CI/BrowserBuildStep44.png)

选择您的 Google 帐户。

![](../images/Building-the-App/CI/BrowserBuildGAUTH1.png)

向下滚动并接受访问权限。网页需要此权限以获取 Google Drive 身份验证密钥。

点击“继续”（Continue）。

![](../images/Building-the-App/CI/BrowserBuildGAUTH2.png)

`GDRIVE_OAUTH2` 字段将会填充，点击顶部的 Copy 按钮。

![](../images/Building-the-App/CI/BrowserBuildGAUTH3.png)

切换回 GitHub 标签页。

向下滚动到 Repository secrets 并点击 New repository secret。

如果您遵循了选项 1，您应该看到：

![](../images/Building-the-App/CI/BrowserBuildGAUTH4.png)

如果您按照的是选项 2，会有更多的 secret：

![](../images/Building-the-App/CI/BrowserBuildGAUTH4b.png)

在 Name 字段中，粘贴您刚才复制的文本。长按文本框可显示粘贴菜单。

![](../images/Building-the-App/CI/BrowserBuildGAUTH5.png)

切换到准备页面的标签页。

点击第二个 Copy 按钮。

![](../images/Building-the-App/CI/BrowserBuildGAUTH6.png)

切换回 GitHub 标签页。

1. 在 Secret 字段中，粘贴您刚才复制的文本。长按文本框可显示粘贴菜单。

2. 点击 Add secret。

![](../images/Building-the-App/CI/BrowserBuildGAUTH7.png)

现在您应该有两个（选项 1）或五个（选项 2）secret 条目。

![](../images/Building-the-App/CI/BrowserBuildGAUTH8.png)

构建完成后，GitHub 就能把 AAPS apk 文件保存到您的 Google Drive 中。

----

**下一步：[第 4 步 – 构建 APK](BrowserBuildAPK.md) →**
