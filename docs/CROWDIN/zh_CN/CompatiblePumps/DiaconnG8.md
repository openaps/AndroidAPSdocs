# Diaconn G8

```{contents} Table of contents
:depth: 1
:local: true
```

## AAPS支持的胰岛素泵功能

* 通过手机自带的蓝牙与 **AAPS** 通讯，不需要额外的通讯设备。
* 夏令时和时区的变化必须手动处理。

## 胰岛素泵蓝牙配对

- 点击左上角的**菜单**（☰）。

![带有“配置”项的菜单](../images/v4/Configuration/configuration_menu.png)

- 点击 **配置** > **胰岛素泵**，然后选择 **Diaconn G8**。

![配置 > 胰岛素泵，显示 Diaconn G8 插件](../images/v4/Configuration/configuration_pump_list_3.png)

选择后，**Diaconn G8** 卡片会显示两个按钮：**设置** 和 **打开插件**：

![在“配置 > 胰岛素泵”中已选择的 Diaconn G8 插件](../images/v4/Pumps/diaconn_g8_enabled.png)

**设置** 会打开 Diaconn G8 驱动程序的设置（请参见下文的[Diaconn G8 胰岛素泵选项设置](#diaconn-g8-insulin-pump-option-setting)）。

**打开插件**（或 **管理** > **胰岛素泵**）会打开 Diaconn G8 泵界面。配对泵之前，它看起来是这样的：

![配对前的 Diaconn G8 泵界面](../images/v4/Pumps/diaconn_g8_pump_screen.png)

![image](../images/DiaconnG8/DiaconnG8_04.jpg)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，配对从泵界面上的 **配对** 按钮开始；没有 **Selected pump**（所选泵）设置。
```

- 在泵界面上，点击 **配对**。 **Diaconn 泵配对** 界面会打开，**AAPS** 会扫描附近的泵。
- 当您的胰岛素泵型号出现在列表中时，点击它（例如 **DIACONN-65010**）。

![Diaconn 泵配对界面正在扫描泵](../images/DiaconnG8/DiaconnG8_05.png)

- 有两种方法可以检查您的型号：

1. 泵背面 SN 码的最后 5 位数字。
2. 点击 O 按钮 > Information（信息）> BLE > 最后 5 位数字。

![image](../images/DiaconnG8/DiaconnG8_06.jpg)

- 选择泵后，会出现一个要求输入 PIN 码的窗口。输入泵上显示的 PIN 码，完成连接。

 ![image](../images/DiaconnG8/DiaconnG8_07.jpg)

- 显示 **配对成功！** 后，点击 **确定** 返回泵界面。

## 泵状态检查和日志同步

- 泵连接后，打开泵界面（**管理** > **胰岛素泵**）。它会显示泵的状态（电池、储药器、上次连接、上次大剂量、基础率等）。
- 点击 **刷新** 连接泵、更新状态并同步日志。
- 点击 **泵历史记录** 查看从泵读取的历史记录。

![image](../images/DiaconnG8/DiaconnG8_08.jpg)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，泵状态显示在泵界面上（**管理** > **胰岛素泵**），并通过 **刷新** 按钮同步。
```

(diaconn-g8-bluetooth-troubleshooting)=

## 蓝牙故障排除

**当与泵的蓝牙连接不稳定时，该怎么办。**

### 方法 1）重启 AAPS，然后再次检查泵

- 点击左上角的**菜单**（☰）。
- 点击菜单底部的 **退出**。

![底部带有“退出”项的菜单](../images/v4/Configuration/configuration_menu.png)

- 再次启动 **AAPS**，并检查与泵的连接。

### 方法 2）如果第一种方法无效，请断开蓝牙，然后重新连接。

- 按住顶部的蓝牙按钮约 3 秒钟。

![image](../images/DiaconnG8/DiaconnG8_11.jpg)

- 点击已配对的 Diaconn G8 胰岛素泵上的 Setting（设置）按钮。

![image](../images/DiaconnG8/DiaconnG8_12.jpg)

- 取消配对。

![image](../images/DiaconnG8/DiaconnG8_13.jpg)

- 在 **AAPS** 中，打开泵界面（**管理** > **胰岛素泵**），点击 **取消配对**，并确认 **重置配对信息？**。
- 重复泵的蓝牙配对过程（见上文）。

## 更多信息

(diaconn-g8-insulin-pump-option-setting)=

### Diaconn G8 胰岛素泵选项设置

- **配置** > **胰岛素泵** > **Diaconn G8** > **设置**
- 或者，在泵界面上（**管理** > **胰岛素泵**），点击右上角的设置图标（齿轮）。

![Diaconn G8 驱动程序设置](../images/v4/Pumps/diaconn_g8_settings.png)

- **大剂量输注速度** 设置泵输注大剂量的快慢。
- 如果启用了 **记录储药器更换** 选项，当发生“Insulin Change”（更换胰岛素）事件时，相关信息会自动上传到护理记录。
- 如果启用了 **记录针头更换** 选项，当发生“Site Change”（更换输注部位）事件时，相关信息会自动上传到护理记录。
- 如果启用了 **记录管路更换** 选项，当发生“Tube Change”（更换管路）事件时，相关信息会自动添加为备注。
- 如果启用了 **记录电池更换** 选项，当发生“Battery Change”（更换电池）事件时，相关信息会自动上传到护理记录。您也可以通过 **管理** > **泵电池更换** 自己记录电池更换。（注意：更换电池前请先停止所有正在执行的输注功能。）
- **Diaconn 云同步** 将泵日志发送到 Diaconn 云。

![Diaconn G8 actions menu](../images/DiaconnG8/DiaconnG8_15.jpg)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。在 **AAPS** 4 中，电池更换通过 **管理** > **泵电池更换** 记录；没有 **手动操作** 标签页。
```

### 扩展大剂量功能

- 使用扩展大剂量功能将关闭闭环系统。
- 扩展大剂量为什么不能在闭环环境中使用，详情请参阅[此页面](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment)。

## 获取帮助途径

Diaconn G8 驱动程序由社区**志愿**开发。在寻求帮助之前，请：

1. **阅读**本文档的相关部分，确认该功能应该如何工作。
2. 在 [Discord](https://discord.gg/4fQUWHZ4Mw) 的 *#AAPS* 频道，或在其他[社区频道](../GettingHelp/WhereCanIGetHelp.md)中**提问**。
3. **报告错误**：先搜索[现有的问题（issues）](https://github.com/nightscout/AndroidAPS/issues)；如果没有找到您的问题，请创建一个[新问题](https://github.com/nightscout/AndroidAPS/issues)，并附上您的[日志文件](../GettingHelp/AccessingLogFiles.md)。

请求帮助时，请提供您的手机品牌和型号、Android 版本、**AAPS** 版本，以及对问题的简单描述（有什么变化，上次正常工作是什么时候）。
