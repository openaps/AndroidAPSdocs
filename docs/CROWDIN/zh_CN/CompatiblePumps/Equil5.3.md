# Equil

以下说明用于配置Equil胰岛素泵。

```{contents} Table of contents
:depth: 1
:local: true
```

## AAPS支持的胰岛素泵功能

* 无导管贴片泵，通过手机自带的蓝牙与 **AAPS** 通讯，不需要额外的通讯设备。
* **AAPS** 把 Equil 当作带 200 U 储药器的贴片泵：主界面会显示贴片泵的状态指示灯。装满储药器、充盈和更换电池都在泵的向导中完成，因此不提供 **泵电池更换**。
* **充盈/填充** 可以在 **管理** 面板、快速启动器以及主界面展开后的状态面板中使用。只能在泵**离开底板**时使用，这样胰岛素会排到空气中：与每次充盈一样，它不计入 IOB，因此在泵已贴在身上时充盈，会输注闭环不知道的胰岛素。
* 泵暂停或停止时，**AAPS** 会记录一个 0 U/h 的临时基础率，因此不会把基础胰岛素计入 IOB。
* 夏令时和时区的变化必须手动处理。

## 硬件和软件要求
* **兼容的Equil硬件设备**

  **AAPS** 支持此表中的泵。配对泵时，它会检查序列号和固件版本：

  | 序列号开头为      | 固件      |
  | ----------- | ------- |
  | A、D、0、1 或 3 | 5.3 或更高 |
  | A           | 2.x     |
  | 6、7、8 或 9   | 1.0 或更高 |

  任何其他泵在配对时都会被拒绝，并显示消息“*AAPS 不支持此泵或其固件版本*”。如果这样的泵已经配对，它会继续运行，但当您开始更换储药器时，**AAPS** 会显示同样的消息，并且不会开始填充。

* 按照[构建 APK](../SettingUpAaps/BuildingAaps.md) 说明构建并安装的 **AAPS**

## 设置

### 选择 Equil 泵

打开左上角的**菜单**（☰），选择 **[配置](#Config-Builder-pump)**，然后在 **胰岛素泵** 下选择 **Equil**。

选择后，**Equil** 卡片上会显示两个按钮：**设置** 和 **打开插件**：

![在 配置 > 胰岛素泵 中选择的 Equil 插件](../images/v4/Pumps/equil_enabled.png)

**打开插件**（或 **管理** → **泵**）会打开 Equil 泵界面。配对泵之前，它看起来是这样的：

![配对前的 Equil 泵界面](../images/v4/Pumps/equil_pump_screen.png)

### 设置

点击 **Equil** 卡片上的 **设置**，或泵界面右上角的齿轮图标，即可打开 Equil 设置。

![Equil 驱动程序设置](../images/v4/Pumps/equil_settings.png)

* **低电量报警**：泵电池电量低时提醒您。
* **储药器药量低警报**：储药器中的胰岛素量低时提醒您。
* **警报铃声**：泵提醒您的方式：**静音**、**仅振动**、**仅声音** 或 **振动和铃声**。
* **Bolus speed**: how fast a bolus is given: **1.5 U/min (standard)** or **3 U/min**. A faster bolus may give more occlusion alarms.

  From **AAPS** 4.0.2, the speeds 6 U/min and 12 U/min are no longer offered. Tests on a real pump showed that the pump gives only a part of the bolus at these speeds. If you had chosen one of them, **AAPS** sets the speed to **3 U/min** by itself.

![Equil 设置中的大剂量输注速度选项](../images/v4/Pumps/equil_bolus_speed.png)

```{admonition} Max basal and max bolus on the patch
:class: note
贴片本身会拒绝任何高于 **AAPS** 写入它的最大值的基础率。 **AAPS** 取您的 **最大基础率** [设置](../SettingUpAaps/Preferences.md) 和 **配置文件** 中最高的每小时基础率这两者中较大的一个，因此贴片总是接受您的配置文件以及闭环要求的临时基础率。 **AAPS** 也会把您允许的最大大剂量发送给贴片。

当您更改 **最大基础率** 或 **最大大剂量** 时，**AAPS** 会自动把新值发送给贴片。每次配置文件切换时也会发送这些值。贴片本身不需要任何设置。
```

### 配对泵

在泵界面上，点击 **配对**。向导会引导您完成每一步。顶部的一排圆点显示您进行到了哪一步。

如果 Android 询问是否允许 **AAPS** 查找并连接附近的设备，请点击 **允许**。 **AAPS** 需要此权限才能找到泵。

![Android 请求查找附近设备的权限](../images/Equil/activate1.png)

向导包含以下步骤。点击 **下一步** 继续，或点击 **取消** 退出向导。

1. **需要配置文件**：仅当您从未在 **AAPS** 中激活过 **配置文件** 时显示。选择要使用的配置文件，然后点击 **激活配置文件**。
1. **组装泵**：把泵、已装满的储药器和已充电的电池组装在一起。

   ![组装泵步骤](../images/Equil/activate2.png)

1. **查找泵**：**AAPS** 搜索附近的 Equil 泵。从列表中选择您的泵。

   ![查找泵步骤，列表中有一台 Equil 泵](../images/Equil/find_pump.png)
1. **设备配对**：您可以在 **设置配对密码** 中输入配对密码。密码必须是 4 个字符，从 `ABCDEF0123456789` 中选择。点击 **配对**。

   ![设备配对步骤和配对密码](../images/Equil/activate3.png)

1. **选择胰岛素**：仅当您设置了多种胰岛素时显示。选择储药器中的胰岛素。
1. **充盈/填充**：泵**不能**装在底板上。点击 **充盈/填充**，充盈储药器，直到针尖上出现一滴胰岛素。按**下一步**。

   ![充盈/填充步骤](../images/Equil/prime_fill.png)
1. **部位轮换**：仅当部位轮换设置中开启了 **管理泵部位轮换** 时显示。点击您要贴泵的位置，或点击 **跳过**。
1. **安装泵**：把泵装到底板上。

   ![安装泵步骤](../images/Equil/attach_pump.png)
1. **导管预充**：泵装到底板上后，点击 **排除空气**，排出输注导管中的空气。按**下一步**。

   ![导管预充步骤和排除空气按钮](../images/Equil/prime_cannula.png)

1. **确认**：把泵贴到身上，然后点击 **完成**。

   ![确认步骤和完成按钮](../images/Equil/confirm.png)

```{warning}
如果您设置了自己的配对密码（为了您的安全，建议设置），请把它保存在安全的地方。密码保存在泵中。每次重新配对时，泵都会要求输入此密码，直到您在 **AAPS** 中正确取消配对。在此之前，泵也不能与原厂手持控制器（PDA）一起使用。
```

### 配对后的泵界面

泵配对后，泵界面会显示以下按钮：

* **刷新**：立即读取泵的状态和历史记录。
* **暂停** / **恢复输注**：停止或重新开始胰岛素输注。
* **更换储药器**：引导您取下泵，装上新的储药器（如有需要，也装上新电池），充盈，然后重新安装。第一步会询问 *您是否也要更换新的输注装置（底板和套管）？*
  * **是，更换新的输注装置**：您选择部位，输注导管会被充盈，**AAPS** 会记录一次胰岛素更换和一次输注导管更换。
  * **否，仅更换储药器或电池**：输注导管不会被充盈，**AAPS** 只记录一次胰岛素更换。 From **AAPS** 4.0.2, the wizard has a **Purge air** step before you put the pump back on the base plate: the needle of the pump is empty after the change. The pump must **not** be on its base plate. Press **Purge air** until there is a drop of insulin on the needle tip, then press **Next**. If there is already a drop after the fill, press **Next** directly.

  更换储药器后，电池电量显示为 **-**，直到 **AAPS** 再次从泵读取电量。

  ![更换储药器的第一步询问是否更换新的输注装置](../images/Equil/change_reservoir_question.png)

* **历史**：显示泵记录的事件。
* **取消配对设备**：引导您取下泵，并将其与 **AAPS** 取消配对。这会停止胰岛素输注，把泵的活塞退回到底部，并删除配对信息。

### 报警

* 胰岛素量低警报在每个量（10 U、5 U 和 2 U）以及储药器用完时各响一次。低电量警报在 10% 时响一次，在 5% 时再响一次。在下次更换储药器之前，每个量只报警一次。
* 泵的警报和停止也会按泵记录的时间作为通告保存在治疗记录中，因此您之后可以查看泵在何时、因何停止。
* 如果大剂量输注过程中储药器用完，**AAPS** 只记录到那时为止已输注的胰岛素，并告诉您这两个数量。

## 获取帮助途径

Equil 驱动程序由社区以**志愿**方式开发。在寻求帮助之前，请：

1. **阅读**本文档的相关部分，确认该功能应该如何工作。
2. 在 [Discord](https://discord.gg/4fQUWHZ4Mw) 的 *#AAPS* 频道，或在其他[社区频道](../GettingHelp/WhereCanIGetHelp.md)中**提问**。
3. **报告错误**：先搜索[现有的问题（issues）](https://github.com/nightscout/AndroidAPS/issues)；如果没有找到您的问题，请创建一个[新问题](https://github.com/nightscout/AndroidAPS/issues)，并附上您的[日志文件](../GettingHelp/AccessingLogFiles.md)。

请求帮助时，请提供您的手机品牌和型号、Android 版本、**AAPS** 版本，以及对问题的简单描述（有什么变化，上次正常工作是什么时候）。
