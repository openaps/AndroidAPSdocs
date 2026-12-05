# Dexcom G6 和 ONE

## 先掌握基础

-   遵循[此处](../CompatibleCgms/GeneralCGMRecommendation.md)的一般CGM卫生和传感器设置建议。

## 使用G6和ONE闭环系统的一般提示

- 最近的发射器被称为 Firefly（萤火虫）。传感器必须在移除发射器后才能重启（发射器本身不可重置），且这些传感器不会生成原始数据。

- 如需重启传感器，请确保已准备好校准并密切监测数值波动。

- 对出厂校准的G6/ONE传感器进行预热可能导致检测结果出现波动。若进行预热操作，为获得最佳效果，您很可能需要对传感器进行校准。

更多详情请阅读 Tim Street 发表在 [www.diabettech.com](https://www.diabettech.com) 上的[文章](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/)。

## 如使用G6或ONE搭配xDrip

- 如果还没有设置，请下载 [xDrip](https://github.com/NightscoutFoundation/xDrip)，并按照 [xDrip 设置页面](../CompatibleCgms/xDrip.md) 调整其设置。
- 在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 xDrip。
- Dexcom G6和ONE发射器可同时连接至Dexcom接收器（或替代使用的t:slim泵）及手机上的一个应用程序。
- 将 xDrip 用作接收器时，请先卸载 Dexcom 应用。**您不能同时将 xDrip 和 Dexcom 应用连接到发射器！**
- 如果您需要 Clarity，又想使用 xDrip 的警报，请使用 [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)（仅限 G6），并开启向 xDrip 的本地广播。
- 您也可以把 xDrip 用作官方 Dexcom 应用的伴侣应用（Companion App），但血糖读数可能会有延迟。如果要在不使用 xDrip 的情况下读取 Dexcom 应用的通知，并作为可信的数据来源，请使用[通知读取器](#DexcomG6-notification-reader)。
- 对于当前的发射器，xDrip 总是使用发射器的[原生算法](https://navid200.github.io/xDrip/docs/Native-Algorithm.html)；没有理由禁用它。[预先重启（Preemptive restarts）](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html)只对旧的发射器（固件 1.6.5.25 或更早）有效，在这些发射器上需要它来防止传感器在 10 天后停止；较新的（Firefly）发射器会忽略它。在尝试任何重启之前，请先参见[重启传感器](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html)。
- 与传感器和发射器本身相关的所有内容，都记录在 [xDrip Dexcom 页面](https://navid200.github.io/xDrip/docs/Dexcom_page.html) 上。

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## 如使用G6搭配自建Dexcom应用（BYODA）

```{admonition} Old app version
:class: warning
Dexcom BYODA 现在已经是该应用的一个非常旧的版本，并且无法更新。
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750)（BYODA，自建 Dexcom 应用）支持向 AAPS 和/或 xDrip 进行本地广播

-   此应用可让您在任意安卓智能手机上使用Dexcom G6。
-   若您先前使用过原版Dexcom应用或修改版Dexcom应用，请将其卸载（**切勿终止**当前正在运行的传感器）。
-   安装下载的 apk
-   在修改版应用中输入传感器代码和发射器序列号。
-   在手机设置中依次进入：应用 > Dexcom G6 > 权限 > 其他权限，然后点击“Access Dexcom app”（访问 Dexcom 应用）。
-   稍等片刻后，BYODA 应该就能接收到发射器信号。

### AAPS 设置

-   在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 **BYODA**。

-   如果您没有收到任何数值，请先选择任意其他数据来源，然后重新选择 **BYODA**，以触发权限请求， 从而建立 AAPS 与 BYODA 广播之间的连接。

### xDrip 设置

-   选择“640G/Eversense”作为数据源。
-   必须在 xDrip 中执行“start sensor”（启动传感器）指令，才能接收数值。此操作不会影响您当前由自建Dexcom应用控制的传感器。

(DexcomG6-notification-reader)=
## G6 或 ONE 与通知读取器一起使用时

官方 Dexcom G6 或 ONE 应用保持与发射器的连接。 **AAPS** 直接从 Dexcom 应用的通知中读取血糖值，中间不需要任何其他应用。

```{admonition} Trusted data source
:class: note
来自 Dexcom G6 和 ONE 应用的读数是[可信的血糖数据来源](#GettingStarted-TrustedBGSource)：SMB 可以一直被允许。
```

与 BYODA 或 xDrip 相比，通知读取器有以下限制：

- **No trend arrow from the app**: **AAPS** works out the trend itself from your readings of the last 4 to 15 minutes. Right after a gap, a reading has no trend arrow.
- **No backfill**: readings missed while the phone was off or out of range are lost.
- 每个读数使用的是通知出现的时间，而不是传感器读数的准确时间。
- 只读取 40 至 405 mg/dL（2.2 至 22.5 mmol/L）之间的数值。不读取“LOW”和“HIGH”。

### 设置 Dexcom 应用

-   请保持 Dexcom 应用已安装并已连接发射器。
-   确保 Dexcom 应用在其通知中显示当前血糖值。它的通知必须保持可见：不要将其静音或隐藏。
-   在 Dexcom 应用中使用与 **AAPS** 相同的血糖单位（mg/dL 或 mmol/L）。否则 **AAPS** 无法读取该数值。

### AAPS 中的配置

-   在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 **通知读取器**，并确认切换。

    ![血糖来源：已选择通知读取器](../images/NotificationReader_BgSource.png)

-   回到主界面后，**AAPS** 会显示 **需要权限**。在 **通知权限** 旁边，点击 **允许**。

    ![需要权限：通知权限](../images/NotificationReader_Permissions.png)

-   Android 会打开它的通知使用权列表（名称取决于您的 Android 版本，例如 *通知读取、回复和控制*）。选择 **AAPS**，打开 **允许通知使用权**，然后点击 **允许** 确认。

    ![Android 请求允许 AAPS 的通知使用权](../images/NotificationReader_AllowDialog.png)

    Android 会警告 **AAPS** 可以读取您的所有通知。 **AAPS** 只读取受支持的 CGM 应用的通知，并忽略所有其他通知。

    ![已为 AAPS 允许通知使用权](../images/NotificationReader_AccessOn.png)

-   如果 **允许通知使用权** 显示为灰色（*受限制的设置控制*），这是因为 **AAPS** 不是从 Play 商店安装的，Android 阻止了它。打开 **AAPS** 的应用信息（长按 **AAPS** 图标 > **应用信息**），点击右上角的三点菜单，然后选择 **允许受限制的设置**。然后返回通知使用权界面并允许它。
-   当 Dexcom 应用显示新数值时，读数会出现在 **AAPS** 中。

```{warning}
如果 Dexcom 应用的通知显示了多个血糖数字，或者没有显示，**AAPS** 会跳过该通知。
```


(DexcomG6-troubleshooting-g6)=
## G6 和 ONE 故障排除

### Dexcom G6/ONE 特定故障排除

-   向下滚动到[此处](https://navid200.github.io/xDrip/docs/Dexcom_page.html)的 **故障排除**。

### 一般故障排除

CGM通用故障排除指南可[在此](#general-cgm-troubleshooting)查阅。

### 运行中的传感器搭配新发射器

如果在传感器运行期间更换发射器，可尝试在不损坏传感器底座的情况下移除发射器。可以在[此处](https://navid200.github.io/xDrip/docs/Remove-transmitter.html)找到视频。若选择采用[此替代方案](https://youtu.be/tx-kTsrkNUM)，则须谨慎操作，避免用撬片[损坏传感器触点](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html)。
