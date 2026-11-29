# Open Humans 数据上传器

## 为科研捐献您的数据

您可通过向研究项目捐献数据来助力科研社区！这帮助科学家们把帮助传递下去，发展新的科学想法，并让更多人了解开源闭环系统。 AAPS已支持与[Open Humans](https://www.openhumans.org)平台同步数据，该平台允许您上传、关联并存储个人数据（包括基因、活动及健康数据等）。

您始终拥有数据的完全控制权，可自主决定支持哪些研究项目并授予其数据访问权限。根据您参与的具体项目，数据会以不同方式和程度被分析使用。

以下数据将被上传至您的Open Humans账户：

- 血糖值
- 护理记录事件（备注除外）
- 扩展大剂量
- 配置文件切换
- 每日总剂量
- 临时基础率
- 临时目标
- 首选项
- 应用版本
- 设备型号
- 屏幕尺寸

秘密或私人信息（如 Nightscout URL 或 API 密钥）不会被上传。

## 设置

1. 如果尚未注册，请先在 [Open Humans](https://www.openhumans.org) 创建账户。您可以选择复用现有的 Google 或 Facebook 账户。
2. 在 [**配置** > **通讯**](../SettingUpAaps/ConfigBuilder.md) 中启用 **Open Humans** 插件。

![在 配置 > 通讯 中已启用 Open Humans](../images/OHUploader1.png)

3. 点击 **Open Humans** 卡片上的 **设置**。您可以限制只在手机使用 Wi-Fi 时（**仅使用 WiFi**）和/或正在充电时（**仅在充电时**）上传。

![已开启 仅使用 WiFi 和 仅在充电时 的 Open Humans 设置](../images/OHUploader_settings.png)

4. 点击 **Open Humans** 卡片上的 **打开插件**，然后点击 **设置**。

![带有 设置 按钮的 Open Humans 插件界面](../images/OHUploader_setup.png)

5. 在 **欢迎使用 Open Humans** 界面上，点击 **下一步**。请仔细阅读 **同意** 界面：它显示了使用条款，以及哪些数据会上传、哪些数据不会上传。
6. 打开 **我理解并同意**（1），然后点击 **登陆到Open Humans**（2）。

![AAPS 中的 Open Humans 欢迎界面和同意界面](../images/OHUploader2.png)

7. 将打开 Open Humans 网站。使用您的账户凭证登录。
8. 请决定是否要在您公开的 Open Humans 个人资料中隐藏您的 AAPS Uploader 成员身份（1）。
9. 点击 **Authorize project**（2）。

![在 Open Humans 网站上登录并授权项目](../images/OHUploader_web.png)

```{admonition} Older screenshot
:class: note
上面的截图显示的是 Open Humans 网站的旧版本，仍然使用旧的项目名称 **AndroidAPS Uploader**。操作步骤是一样的。
```

10. 回到 **AAPS** 后，**最后一步** 界面会询问您是否要继续。点击 **继续**。
11. 等到出现 **成功完成！**，然后点击 **关闭**。从现在起，您的手机会不时在后台上传数据。
12. **Open Humans** 插件界面现在会显示您的 **项目成员ID**。如果您想马上开始上传，请点击 **现在上传**。
13. 如果您想停止向 Open Humans 上传数据，请点击 **登出**。
14. Android 通知将提示上传运行状态。

![Open Humans finish setup](../images/OHUploader3.png)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，确认界面是 **最后一步** 和 **成功完成！**，没有队列大小，按钮是 **现在上传** 和 **登出**。
```

15. 您可以通过登录 [Open Humans 网站](https://www.openhumans.org) 管理数据。

![Open Humans manage data](../images/OHWeb.png)

## 分享机会

### ["OPEN" 项目](https://www.open-diabetes.eu/)

"OPEN" 项目汇集了患者创新者、临床医生、社会科学家、计算机科学家和患者倡导组织的国际跨部门联盟，旨在研究越来越多糖尿病患者使用的 DIY 人工胰腺系统（DIY APS）的各个方面。详情请见其[网站](https://www.open-diabetes.eu/)。

2020 年 9 月，'OPEN' 项目发起了一项[调查](https://survey.open-diabetes.eu/)，其中可以选择捐赠您上传到 Open Humans 的数据。其网站和调查内提供了如何向"OPEN" 项目捐赠数据的[教程](https://open-diabetes.eu/en/open-survey/survey-tutorials/)。

### [OpenAPS 数据共享库](https://www.openhumans.org/activity/openaps-data-commons/)

OpenAPS 数据共享库旨在为 DIYAPS 社区提供简便的数据共享方式用于研究。数据既可与创建传统研究项目的传统研究人员共享，也可与希望审查数据用于自身研究项目的社区团体或个人共享。该库使用 "Open Humans" 平台来支持用户轻松上传和共享来自 AAPS、Loop 和 OpenAPS 等 DIYAPS 系统的数据。

您可通过三种方式将数据导入 Open Humans：

1. 使用AAPS数据上传器功能将您的数据导入Open Humans平台
2. 使用Nightscout数据传输功能将您的数据导入Open Humans平台
3. 手动将数据文件上传至Open Humans平台

创建账户并完成数据导入Open Humans后，请务必加入OpenAPS数据共享计划，以便在您同意的情况下捐献数据供研究使用。

## 使用条款

这是一个将您的数据复制到 [Open Humans](https://www.openhumans.org) 的开源工具。我们无权在未经您明确授权的情况下与第三方共享数据。项目和应用通过随机用户 ID 识别数据，仅在您授权后安全传输至 Open Humans 账户。您可随时通过 [www.openhumans.org](https://www.openhumans.org) 停止上传并删除数据。请注意某些接收数据的项目可能不支持此操作。

另见 [Open Humans 使用条款](https://www.openhumans.org/terms/)。

## 数据隐私

Open Humans 通过为每个项目分配数字 ID 来保护隐私。这样项目可以认出您，但无法确定您的身份。 AAPS 上传的应用 ID 类似，仅用于数据管理。更多信息请参考：

- [Open Humans 数据使用政策](https://www.openhumans.org/data-use/)
- [Open Humans GDPR](https://www.openhumans.org/gdpr/)
