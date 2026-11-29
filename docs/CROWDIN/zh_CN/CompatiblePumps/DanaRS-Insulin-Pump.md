# DanaRS、Dana-i 和 Dana-i2

*如果您使用的是 2017 年以后的 DanaRS、Dana-i 或 Dana-i2，本说明介绍如何设置 App 和您的泵。若使用初代DanaR泵体，请参阅[DanaR胰岛素泵](./DanaR-Insulin-Pump.md)章节。*

**Dana-i2 从 AAPS 4.0 版本开始可以使用。**它使用与 Dana-i 相同的 **Dana-i/RS** 驱动程序。

* 在 DanaRS/i/i2 泵中，App 使用 "BASAL A"。已有的数据会被覆盖。

    {contents} 目录
    :depth: 1
    :local: true

## AAPS支持的胰岛素泵功能

* 通过手机自带的蓝牙与 **AAPS** 通讯，不需要额外的通讯设备。
* 夏令时和时区变化必须手动处理（请参阅[时区旅行](#timezone-traveling-danarv2-danars)）。

(DanaRS-Insulin-Pump-pairing-pump)=

## 配对泵

* 打开 **AAPS** 主界面左上角的**菜单**（☰），然后选择**配置**。
* 点击**胰岛素泵**，然后选择 **Dana-i/RS**。
    
    ![配置 > 胰岛素泵，带 Dana-i/RS 插件](../images/v4/Configuration/configuration_pump_list_2.png)
    
    选择后，**Dana-i/RS** 卡片显示两个按钮：**设置**和**打开插件**：
    
    ![在配置 > 胰岛素泵中选择的 Dana-i/RS 插件](../images/v4/Pumps/dana_i_rs_enabled.png)
    
    **设置**打开 Dana-i/RS 驱动程序的设置：
    
    ![Dana-i/RS 驱动程序设置](../images/v4/Pumps/dana_i_rs_settings.png)
    
    **打开插件**（或**管理** > **胰岛素泵**）打开 Dana-i/RS 泵界面。配对泵之前，它看起来是这样的：
    
    ![配对前的 Dana-i/RS 泵界面](../images/v4/Pumps/dana_i_rs_pump_screen.png)

* 在泵界面上，点击**配对**。 **AAPS** 会扫描附近的泵。

* 在列表中点击您的泵对应的条目。如果您的手机中仍有与这个泵的旧蓝牙配对（例如泵在泵本身上被取消配对之后，或与另一部手机配对过），**AAPS** 会先删除它，然后开始新的配对。您不需要在 Android 蓝牙设置中删除该泵。
    
    ![配对界面，列出扫描找到的 Dana 泵](../images/DanaRS_i_Pairing.png)

* **您必须在泵上确认配对！**这与您可能熟悉的其他蓝牙配对方式相同（例如智能手机和汽车音响）。
    
    ![Dana RS confirmation pairing](../images/DanaRS_Pairing.png)

* 根据泵体型号及固件版本执行配对流程：
    
    * 对于 DanaRS v1，**AAPS** 会要求输入**泵密码 (仅v1)**。请输入您的泵密码（请参阅[默认密码](#DanaRS-Insulin-Pump-default-password)）。
    * 对于 DanaRS v3，**AAPS** 会要求您在泵上按 OK，并输入泵上显示的 2 组数字和字母。在完成之前，请按减号键使泵的屏幕保持亮着。然后点击**完成**。
    * 对于 Dana-i 和 Dana-i2，会出现标准的 Android 配对对话框。请输入泵上显示的 6 位数字。

* 显示**配对成功！**后，点击**完成**。
    
    ![配对成功！](../images/v4/Pumps/dana_i_rs_pairing_success.png)
    
    您会回到泵界面，现在它显示您的泵的状态。
    
    ![配对后的 Dana-i/RS 泵界面](../images/v4/Pumps/dana_i_rs_pump_screen_paired.png)

* 在**设置**中，选择**大剂量输注速度**可以更改默认的大剂量输注速度（12 s/U、30 s/U 或 60 s/U）。

* 通过医生菜单将泵体基础率步进值设为0.01单位/小时（详见泵体使用手册）。
* 通过医生菜单（Doctors menu）将泵上的大剂量步进设为 0.05 U（请参阅泵的用户手册）。 **AAPS** 从泵中读取基础率和大剂量步进，并在每次输注大剂量时使用它们，所以大剂量总是与泵上设置的步进一致。泵界面在**基础率/大剂量步进**一行中显示它们。
* 在泵上启用扩展大剂量

### 只在部分型号上显示的选项

* **自动锁定**：在 Dana-i2 上，**用户选项**界面（在泵界面上，**管理** > **胰岛素泵**）有一个用于泵自动锁定设置的**自动锁定**开关。更改后请按**保存选项到泵上**。
* **简单模式**：在有简易菜单模式的泵型号上，泵界面会显示一行**简单模式**，值为**开启**或**关闭**。
* 如果 Dana-i2 拒绝大剂量，**AAPS** 会显示原因，例如*泵未预充*、*储药器中胰岛素不足*或*泵上的简易睡眠模式已开启*。

(DanaRS-Insulin-Pump-default-password)=

### 默认密码

* DanaRS固件v1/v2的默认密码为1234。
* DanaRS固件v3及Dana-i的默认密码采用生产日期MMDD格式（例如'0124'表示1月24日生产）。
    
    * 从主菜单选择查看功能，然后打开子菜单中的运输信息
    * 第 3 项是生产日期。 
    * v3/i版本中该密码仅用于锁定泵体菜单。该密码不用于通讯交互，也无需在AAPS中输入。

(DanaRS-Insulin-Pump-change-password-on-pump)=

## 修改泵体密码

* 按下泵上的确定按钮
* 在主菜单中选择"选项"（多次按右箭头键切换）
    
    ![DanaRS Main Menu](../images/DanaRSPW_01_MainMenu.png)

* 在选项菜单中选择"用户设置"
    
    ![DanaRS Option Menu](../images/DanaRSPW_02_OptionMenu.png)

* 使用箭头按钮向下滚动到“11. 密码”
    
    ![DanaRS 11. Password](../images/DanaRSPW_03_11PW.png)

* 按确定输入旧密码。

* 输入**旧密码**（默认密码见[上文](#DanaRS-Insulin-Pump-default-password)），然后按 OK
    
    ![DanaRS Enter old password](../images/DanaRSPW_04_11PWenter.png)

* 此处输入错误密码时系统不会提示失败信息！

* 设置**新密码**（用加减键修改数字/按右箭头键切换）。
    
    ![DanaRS New password](../images/DanaRSPW_05_PWnew.png)

* 按“确定”（OK）按钮确认。

* 按 OK 保存设置。
    
    ![DanaRS Save new password](../images/DanaRSPW_06_PWnewSave.png)

* 向下移动到 "14. EXIT"（退出），然后按确定退出。
    
    ![DanaRS Exit](../images/DanaRSPW_07_Exit.png)

(DanaRS-Insulin-Pump-dana-rs-specific-errors)=

## Dana RS 特定错误

### 胰岛素输注过程中的错误

若AAPS与Dana RS在大剂量胰岛素输注期间断开连接（例如泵体输注时远离手机），将显示以下提示信息并触发警报音。

![Alarm insulin delivery](../images/DanaRS_Error_bolus.png)

* 多数情况下仅为通讯故障，实际胰岛素输注剂量仍准确。
* 请在泵历史记录中检查是否输注了正确的大剂量。您可以在泵上检查，也可以在 **AAPS** 的泵界面上（**管理** > **胰岛素泵**）> **泵历史记录** > **大剂量**中检查。
* 如果您愿意，可以在[治疗](#screens-bolus-carbs)中删除错误条目。
* 实际的量会在下次连接时读取并记录。要强制执行，请在泵界面上点击**刷新**，或者等待下次连接。

## 手机更换特别注意事项

更换新手机时必须执行以下步骤：

* 在旧手机[导出设置](../Maintenance/ExportImportSettings.md)
* 将设置从旧手机转移到新手机

### DanaRS v1

* **手动配对**Dana RS与新手机
* 如果您在导入时勾选**同时替换泵设置**，泵连接设置也会被导入，新手机上的 AAPS 就已经“认识”这个泵，因此不会开始蓝牙扫描。因此必须手动完成新手机与泵体的配对。
* 在新手机上安装AAPS。
* 在新手机上[导入设置](../Maintenance/ExportImportSettings.md)

### DanaRS v3、Dana-i、Dana-i2

* Start pairing procedure as described [above](#DanaRS-Insulin-Pump-pairing-pump).
* 有时您可能需要先在 **AAPS** 中清除配对信息。在泵界面上（**管理** > **胰岛素泵**），点击**取消配对**并确认**重置配对信息？**。然后再次点击**配对**。

## 使用 DanaRS、Dana-i 和 Dana-i2 泵时的时区旅行

跨时区操作说明请参阅[泵体时区切换](#timezone-traveling-danarv2-danars)章节。

## 获取帮助途径

DanaRS/Dana-i/Dana-i2 驱动程序由社区**志愿**开发。在寻求帮助之前，请：

1. **阅读**本文档的相关章节，确认该功能应该如何工作。
2. 在 [Discord](https://discord.gg/4fQUWHZ4Mw) 的 *#AAPS* 频道或其他[社区频道](../GettingHelp/WhereCanIGetHelp.md)中**提问**。
3. **报告问题**：先搜索[现有问题](https://github.com/nightscout/AndroidAPS/issues)；如果您的问题不在其中，请创建一个[新问题](https://github.com/nightscout/AndroidAPS/issues)，并附上您的[日志文件](../GettingHelp/AccessingLogFiles.md)。

寻求帮助时，请提供您的手机品牌和型号、Android 版本、**AAPS** 版本，以及用简单英文写的问题描述（有什么变化，上次正常工作是什么时候）。