(github-fork)=

# 浏览器构建 – 第 1 步：创建您的 GitHub 复刻

```{note}
这是[浏览器构建](BrowserBuild.md)的**第 1 步**。
```

您需要把个人的 Android Java 密钥和 Google Drive 信息作为 secret（密钥）保存在 GitHub 中（后面的步骤中我们会说明如何操作）。

由于这些操作不能在 AndroidAPS 的公共仓库中进行，您需要创建一份属于您个人的源代码副本（称为复刻，即 fork）。

## GitHub 账户

如果您还没有 GitHub 账户，需要先[创建一个 GitHub 账户](https://github.com/signup)。  
您可以用电子邮件注册，也可以用 Google 账户注册。请按照注册和验证流程进行操作。

有了账户后，[登录 GitHub](https://github.com/login)。

## 复刻（Fork）AndroidAPS

点击[此链接](https://github.com/nightscout/AndroidAPS)打开 AndroidAPS 官方仓库。

点击 Fork 图标。这会在您自己的账户中创建一份副本。

![fork_aaps](../images/Building-the-App/CI/ForkAAPS.png)

向下滚动下一个页面，然后点击 **Create Fork**。

![fork_aaps_confirm](../images/Building-the-App/CI/ForkAAPS2.png)

*注意：如果您想构建开发者版本或自定义版本，可以**取消勾选**“Copy the master branch only”。*

![fork_aaps_main](../images/Building-the-App/CI/ForkAAPS3.png)

```{note}
无法复刻，并且看到下面的内容？<br/><br/>
**`No available destinations to fork this repository.`**<br/><br/>
![已经复刻过](../images/Building-the-App/CI/ForkAAPS3b.png)<br/><br/>
这说明您已经有一个 AndroidAPS 的复刻。<br/>
请确保它是最新的，然后继续进行准备步骤。
```

```{warning}
**在备份您的 secret 之前，千万不要删除您的复刻！**
```

GitHub 现在显示的是您个人的 AndroidAPS 副本。请保持此浏览器标签页处于打开状态。

![forked_aaps](../images/Building-the-App/CI/ForkAAPS4.png)

----

**下一步：[第 2 步 – 创建您的签名密钥库](BrowserBuildKeystore.md) →**
