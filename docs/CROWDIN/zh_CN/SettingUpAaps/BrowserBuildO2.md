(aaps-ci-option2)=

# 选项 2 – 上传您现有的密钥库

```{note}
这是[浏览器构建](BrowserBuild.md)中[第 2 步 – 创建您的签名密钥库](BrowserBuildKeystore.md)的一部分。请确保您已阅读[选项 1 与选项 2 的选择说明](#aaps-ci-preparation)。
```

选项 2 会重复使用您以前在电脑上用 Android Studio 构建 AAPS 时已经创建的 JKS。它适合已经有 JKS，并且知道 JKS 密码和别名的用户。

对于 `KEYSTORE_PASSWORD`、`KEY_ALIAS` 和 `KEY_PASSWORD`，请在 GitHub 中输入您真实的密码和别名，也就是 Android Studio 中使用的那些，下文会说明您在哪里用过它们。

```{warning}
**含有特殊字符的密码**。请完全按原样输入您的密码。不要添加反斜杠或任何其他转义字符：构建工作流会保留每一个字符，添加的反斜杠会成为密码的一部分。

如果构建仍然在签名步骤失败，而您的密码中含有 `$`、反引号、`"` 或 `\`，说明您复刻中的工作流文件已过时。用最新的 dev 分支[同步您的复刻](#Update-to-new-version-update-your-repo)，然后重新运行构建。请参阅[浏览器构建：故障排除](#aaps-ci-password-special-characters)。
```

```{admonition} KEY + PASSWORDS
:class: dropdown

![记住密码](../images/Building-the-App/044_RememberPwd.png)
```

## 选择您的设备

```{tip}
要在 **Android 手机**上构建？请改用 [AAPS Builder](BrowserBuildAapsBuilder.md)：它不需要准备文件。
```

请按照与您构建所用设备相符的页面操作：

- **[电脑](BrowserBuildO2Computer.md)** – Windows、Mac 或 Linux。

```{tip}
您可以随时更换设备，只需打开对应的页面即可。
```

```{toctree}
:hidden:

电脑 <BrowserBuildO2Computer.md>
```
