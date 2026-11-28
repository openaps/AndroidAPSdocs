# Tidepool

Tidepool 是一个第三方工具，它收集有关血糖、胰岛素和碳水化合物的数据（以及您添加到治疗中的备注），可用于分析这些数据并与您的临床团队共享。从 AAPS 3.2 版本开始，它可以代替 Nightscout，用于完成目标 1 的一部分。它还可以与Nightscout结合使用，作为一个与临床环境良好集成的替代报告平台。对与使用AAPS的糖宝来说，Tidepool有Nightscout的远程监控和控制功能，也是一个让他们的临床团队感觉更舒适的报告平台，所以可能是个不错的选择。

请务必了解，Tidepool 只用于生成报告。它不是一个实时跟踪应用程序。如果除了主 AAPS 手机之外您还需要关注者，您还必须设置 Nightscout。

注意：Tidepool 组织已将 iOS Loop 产品推向市场，并获得了 FDA 批准。这项努力与他们的数据报告平台或AAPS无关。


## 第 1 步 - 设置 Tidepool 账户

- 前往 [tidepool.org](https://www.tidepool.org/)

- 选择“个人注册”或“注册”

- 创建一个电子邮件和密码，并记录好

- 选择“个人账户”，然后点击“继续”

- 填写患者信息部分，并接受使用条款

- 按照您邮箱中收到的说明验证您的电子邮件地址


## 第 2 步 - 将 AAPS 连接到 Tidepool

- 打开主界面左上角的**菜单**（☰），然后选择“**配置**”

- 打开“**通讯**”类别，然后启用“**Tidepool**”：

![启用 Tidepool](../images/v4/Tidepool/tidepool_enable.png)

- 点击 Tidepool 下方的“**打开插件**”，然后点击右上角的**登录**图标（一个进入门内的箭头）

- 浏览器窗口会打开 Tidepool 登录页面。使用您在上面第 1 步中创建的电子邮件地址和密码登录：

![Tidepool 登录页面](../images/v4/Tidepool/tidepool_login.png)

- 登录成功后，浏览器会关闭，Tidepool 界面显示状态“**已连接**”；下方的日志会记录数据上传情况。如果登录失败，请确认您的登录信息正确，并且您已在 Tidepool 验证了您的电子邮件地址。

![Tidepool 已连接](../images/v4/Tidepool/tidepool_status.png)

- 在 Tidepool 插件的“**设置**”中，打开“**连接设置**”。默认情况下，“**使用 Nightscout 连接设置**”是开启的，因此 Tidepool 会在您为 Nightscout 设置的相同条件下上传数据。如果您想为 Tidepool 设置不同的条件，请关闭它。例如，只在连接 Wi-Fi 并且充电时上传到 Tidepool，而 Nightscout 也使用移动数据。

![开启了“使用 Nightscout 连接设置”的连接设置](../images/v4/Tidepool/tidepool_connection_settings.png) ![Tidepool 的单独连接设置](../images/v4/Tidepool/tidepool_connection_settings_separate.png)

有关如何将数据上传到Tidepool后使用数据的更多帮助，请访问：[https://www.tidepool.org/viewing-your-data](https://www.tidepool.org/viewing-your-data)

(tidepool-menu)=
## Tidepool 按钮

在 Tidepool 界面的右上角：

- **登录**或**登出**图标：连接到您的 Tidepool 账户或断开连接。只会显示其中一个：未登录时显示**登录**，已登录时显示**登出**。 **AAPS** 在为您登出之前会要求您确认。
- 齿轮图标：Tidepool 设置。

Tidepool 界面底部的按钮：

- “**现在上传**”：立即上传新数据，不用等待下一次自动上传。
- “**完全同步**”：再次上传 **AAPS** 中存储的所有数据。
- “**清除所有数据**”：删除 **AAPS** 已上传到您 Tidepool 账户的**所有**数据。此操作无法撤销。只在需要删除错误或重复的数据时使用它，然后运行“**完全同步**”重新上传您的数据。
- “**清除日志**”：清空 Tidepool 界面上显示的日志。

![Tidepool 界面及其按钮](../images/v4/Tidepool/tidepool_menu.png)

在 Tidepool 中，**AAPS** 4 上传的数据显示在设备名称 **AAPS** 下。如果您在旧版本中使用过 Tidepool，请参阅 [AAPS v4 的变化](#v4changes-tidepool)。 
