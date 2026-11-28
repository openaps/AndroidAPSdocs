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

- 在泵界面上，点击 **配对**。 The **Diaconn Pump Pairing** screen opens and **AAPS** scans for nearby pumps.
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

- Once your pump is connected, open the pump screen (**Manage** > **Pump**). It shows the pump status (battery, reservoir, last connection, last bolus, basal rate and more).
- Tap **Refresh** to connect to the pump, update the status and synchronize the logs.
- Tap **Pump history** to see the history read from the pump.

![image](../images/DiaconnG8/DiaconnG8_08.jpg)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。 In **AAPS** 4 the pump status is shown on the pump screen (**Manage** > **Pump**) and synchronized with the **Refresh** button.
```

(diaconn-g8-bluetooth-troubleshooting)=

## 蓝牙故障排除

**当与泵的蓝牙连接不稳定时，该怎么办。**

### Method 1) Restart AAPS, then check the pump again

- 点击左上角的**菜单**（☰）。
- Tap **Exit** at the bottom of the menu.

![The menu with the Exit entry at the bottom](../images/v4/Configuration/configuration_menu.png)

- Start **AAPS** again and check the connection to the pump.

### Method 2) If the first method doesn't work, disconnect Bluetooth and then reconnect.

- 按住顶部的蓝牙按钮约 3 秒钟。

![image](../images/DiaconnG8/DiaconnG8_11.jpg)

- 点击已配对的 Diaconn G8 胰岛素泵上的 Setting（设置）按钮。

![image](../images/DiaconnG8/DiaconnG8_12.jpg)

- 取消配对。

![image](../images/DiaconnG8/DiaconnG8_13.jpg)

- In **AAPS**, open the pump screen (**Manage** > **Pump**), tap **Unpair** and confirm **Reset pairing information?**.
- 重复泵的蓝牙配对过程（见上文）。

## 更多信息

(diaconn-g8-insulin-pump-option-setting)=

### Diaconn G8 胰岛素泵选项设置

- **Configuration** > **Pump** > **Diaconn G8** > **Settings**
- Or, on the pump screen (**Manage** > **Pump**), tap the settings icon (cog wheel) in the top-right corner.

![Diaconn G8 driver settings](../images/v4/Pumps/diaconn_g8_settings.png)

- **Bolus speed** sets how fast the pump delivers a bolus.
- If the **Log reservoir change** option is activated, the relevant details are automatically uploaded to the careportal when an "Insulin Change" event occurs.
- If the **Log needle change** option is activated, the relevant details are automatically uploaded to the careportal when a "Site Change" event occurs.
- If the **Log tube change** option is activated, the relevant details are automatically added as a note when a "Tube Change" event occurs.
- If the **Log battery change** option is activated, the relevant details are automatically uploaded to the careportal when a "Battery Change" event occurs. You can also record a battery change yourself with **Manage** > **Pump Battery Change**. （注意：更换电池前请先停止所有正在执行的输注功能。）
- **Diaconn Cloud Sync** sends the pump logs to the Diaconn Cloud.

![Diaconn G8 actions menu](../images/DiaconnG8/DiaconnG8_15.jpg)

```{admonition} Older screenshot
:class: note
上面的截图来自较早的 **AAPS** 版本。 In **AAPS** 4 a battery change is recorded with **Manage** > **Pump Battery Change**; there is no **Actions** tab.
```

### 扩展大剂量功能

- 使用扩展大剂量功能将关闭闭环系统。
- 扩展大剂量为什么不能在闭环环境中使用，详情请参阅[此页面](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment)。

## 获取帮助途径

Development of the Diaconn G8 driver is done by the community on a **volunteer** basis. 在寻求帮助之前，请：

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).
