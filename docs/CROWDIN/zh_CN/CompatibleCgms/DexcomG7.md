# Dexcom G7、ONE+ 和 Stelo


## 提前做好准备至关重要

值得注意的是：与 G6 相比，G7、ONE+ 和 Stelo 系统不会平滑数值，无论在应用中还是在接收器中都不会。更多详情请参见[此处](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app)。

```{admonition} Smoothing method 
请参阅[Dexcom G7/ONE+/Stelo适用的平滑方法建议](../CompatibleCgms/SmoothingBloodGlucoseData.md)
```

## 1. xDrip（直接连接 G7、ONE+ 或 Stelo）

- xDrip 自己连接传感器：请卸载 Dexcom 应用，因为同一时间只能有一个应用连接传感器。如果要保留 Dexcom 应用，请改用 [xDrip Companion App（伴侣应用）](#DexcomG7-xdrip-companion-app)。
- 请按照此处的说明操作：[xDrip G7、ONE+ 和 Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html)。需要较新的 xDrip 版本，最低版本请参见链接的页面。
- 在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 xDrip。

- 请按照 xDrip 设置页面 [xDrip 设置](../CompatibleCgms/xDrip.md) 中的说明调整 xDrip 设置。

## 2. 自建 Dexcom 应用（BYODA，仅限 G7）

```{admonition} Old app version
:class: warning
Dexcom BYODA 现在已经是该应用的一个非常旧的版本，并且无法更新。不适用于 ONE+ 或 Stelo。
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750)（BYODA，自建 Dexcom 应用）支持向 AAPS 进行本地广播

-   此应用让您可以在任何 Android 智能手机上使用 Dexcom G7。
-   卸载原版 Dexcom 应用
-   安装下载的 apk
-   在修改版应用中输入传感器代码
-   稍等片刻后，BYODA 应该就能接收到传感器信号。

(DexcomG7-xdrip-companion-app)=

## 3. xDrip Companion App（G7、ONE+ 和 Stelo）

官方 Dexcom 应用保持与传感器的连接。 xDrip 从 Dexcom 应用的通知中读取血糖值，并发送给 **AAPS**。

```{admonition} Not a trusted data source
:class: note
**AAPS** 不把 Companion App 模式下的 xDrip 视为[可信的血糖数据来源](#GettingStarted-TrustedBGSource)：SMB 不能一直被允许。

如果要在不使用 xDrip 的情况下读取 Dexcom 应用的通知，并作为可信的数据来源，请使用[通知读取器](#DexcomG7-notification-reader)。
```

### 读取 Dexcom 应用的通知

- 请保持 Dexcom 应用已安装并已连接传感器。它的通知必须保持可见：不要将其静音或隐藏。
- 下载并安装 [xDrip](https://github.com/NightscoutFoundation/xDrip)。在 xDrip 中使用与 Dexcom 应用相同的血糖单位。
- 在 xDrip 中，进入 **设置** > **硬件数据源**，然后选择 **伴侣应用**。

  ![xDrip 硬件数据来源：Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip 会请求读取通知的权限。点击 **OK**，然后在列表中选择 **xDrip**，并打开 **允许通知使用权**。

  ![通知使用权列表](../images/xDrip_Companion_NotificationAccess1.png)

- 如果 **允许通知使用权** 显示为灰色（*受限制的设置控制*），这是因为 xDrip 不是从 Play 商店安装的，Android 阻止了它：

  ![通知使用权受限制的设置控制](../images/xDrip_Companion_Restricted.png)

  打开 xDrip 的应用信息（长按 xDrip 图标 > **应用信息**），点击右上角的三点菜单，然后选择 **允许受限制的设置**。然后返回通知使用权界面并允许它。

  ![应用信息：允许受限制的设置](../images/xDrip_Companion_AllowRestricted.png)

  ![已为 xDrip 允许通知使用权](../images/xDrip_Companion_NotificationAccess2.png)

- 当 Dexcom 应用显示新数值时，读数会出现在 xDrip 中。如果没有显示任何数据，您可能需要在 xDrip 中启动传感器：这对真实的传感器没有任何影响。在此模式下，Stelo 每 15 分钟提供一个读数。

### Companion Bluetooth（G7）

当 Dexcom 应用连接到 G7 传感器时，xDrip 还可以监听传感器通过蓝牙发送给 Dexcom 应用的读数。 xDrip 不与传感器配对，您也不需要输入传感器代码：Dexcom 应用仍然保持控制。

使用 **Companion Bluetooth** 时，xDrip 从传感器获得每个读数的准确时间和趋势，而不是通知出现的时间；并且在手机超出范围时补齐缺失的数据（回填，backfill）。

- 在 xDrip 中，进入 **设置** > **较少使用设置** > **蓝牙设置**，然后启用 **伴侣蓝牙**。

  ![xDrip 蓝牙设置：Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- 这并非在所有手机和 Android 版本上都有效。如果出现问题，请将其禁用。
- 如果旧的 Dexcom 传感器仍在手机的蓝牙列表中，xDrip 可能会监听错误的传感器：请在 Android **设置** > **已连接的设备** 中，忘记（取消配对）您不再使用的传感器。
- Companion Bluetooth 是为 G7 设计的。对于 ONE+ 和 Stelo，请依靠通知。

### AAPS 中的配置

- 在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 xDrip。
- 请按照 xDrip 设置页面 [xDrip 设置](../CompatibleCgms/xDrip.md) 中的说明调整 xDrip 设置。

## 4. Juggluco（G7 和 ONE+）

Version 9.0+ required

- 请禁用先前连接传感器的应用：卸载该应用或使用"强制停止"功能。在应用设置中禁用"附近设备"权限。限制应用程序的电池使用量。

- 在蓝牙设置中移除传感器：进入安卓设置，在已配对设备中找到该传感器并选择"忘记"。 Dexcom G7 传感器名称以 DXCM 开头。

- 避免其他传感器干扰：请将旧款Dexcom传感器移出蓝牙覆盖范围。

- 将G7传感器连接至Juggluco：打开Juggluco → 左侧菜单 → 照片选项。扫描 G7 传感器敷贴器上的数据矩阵码（Data Matrix）。请等待最多5分钟，让Juggluco查找传感器。

- 配对要求：需同意将传感器与Juggluco进行配对。请确保配对过程中屏幕保持解锁状态。若配对失败，请等待5分钟后再重试。

- 例外情况：Wear OS智能手表无需点击同意按钮即可完成绑定。

(DexcomG7-notification-reader)=

## 5. 通知读取器（G7、ONE+ 和 Stelo）

官方 Dexcom 应用保持与传感器的连接。 **AAPS** 直接从 Dexcom 应用的通知中读取血糖值，中间不需要任何其他应用。

```{admonition} Trusted data source
:class: note
来自 Dexcom G7、ONE+ 和 Stelo 应用的读数是[可信的血糖数据来源](#GettingStarted-TrustedBGSource)：SMB 可以一直被允许。
```

与本页的其他方法相比，通知读取器有以下限制：

- **No trend arrow from the app**: **AAPS** works out the trend itself from your readings of the last 4 to 15 minutes. Right after a gap, a reading has no trend arrow.
- **No backfill**: readings missed while the phone was off or out of range are lost.
- 每个读数使用的是通知出现的时间，而不是传感器读数的准确时间。
- 只读取 40 至 405 mg/dL（2.2 至 22.5 mmol/L）之间的数值。不读取“LOW”和“HIGH”。
- Stelo 每 15 分钟提供一个读数。

### 设置 Dexcom 应用

- 请保持 Dexcom 应用已安装并已连接传感器。
- 确保 Dexcom 应用在其通知中显示当前血糖值。它的通知必须保持可见：不要将其静音或隐藏。
- 在 Dexcom 应用中使用与 **AAPS** 相同的血糖单位（mg/dL 或 mmol/L）。否则 **AAPS** 无法读取该数值。

### AAPS 中的配置

- 在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 **通知读取器**，并确认切换。

  ![血糖来源：已选择通知读取器](../images/NotificationReader_BgSource.png)

- 回到主界面后，**AAPS** 会显示 **需要权限**。在 **通知权限** 旁边，点击 **允许**。

  ![需要权限：通知权限](../images/NotificationReader_Permissions.png)

- Android 会打开它的通知使用权列表（名称取决于您的 Android 版本，例如 *通知读取、回复和控制*）。选择 **AAPS**，打开 **允许通知使用权**，然后点击 **允许** 确认。

  ![Android 请求允许 AAPS 的通知使用权](../images/NotificationReader_AllowDialog.png)

  Android 会警告 **AAPS** 可以读取您的所有通知。 **AAPS** 只读取受支持的 CGM 应用的通知，并忽略所有其他通知。

  ![已为 AAPS 允许通知使用权](../images/NotificationReader_AccessOn.png)

- 如果 **允许通知使用权** 显示为灰色（*受限制的设置控制*），这是因为 **AAPS** 不是从 Play 商店安装的，Android 阻止了它。打开 **AAPS** 的应用信息（长按 **AAPS** 图标 > **应用信息**），点击右上角的三点菜单，然后选择 **允许受限制的设置**。然后返回通知使用权界面并允许它。
- 当 Dexcom 应用显示新数值时，读数会出现在 **AAPS** 中。

```{warning}
如果 Dexcom 应用的通知显示了多个血糖数字，或者没有显示，**AAPS** 会跳过该通知。
```
