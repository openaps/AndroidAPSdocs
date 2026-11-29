# CareSens

有几种方法可以将 CareSens 数据与 **AAPS** 配合使用：

- xDrip
- Juggluco

**注意：**您无需 Sens365 follower 应用即可连接到 AAPS。

## 1. xDrip

1. 安装并设置官方的 CareSens 应用。
2. 在 CareSens 应用中，前往 设置 -> 管理数据和连接 -> 打开 xDrip 开关。如果您愿意，可以在“其他”中关闭与 CareLevo、DIA:CONN、CloudLoop 等的数据连接。

![CareSens 应用的数据连接](../images/eversenseapp-dataconnections.png)


2. 安装 xDrip：[xDrip](https://github.com/NightscoutFoundation/xDrip)。
3. 在 xDrip 中，前往 设置 -> 硬件数据源，选择 `Companion App` 作为数据来源。
4. 在 **AAPS** 中，在[**配置 → 血糖来源**](#Config-Builder-bg-source)中选择 xDrip。


## 2. Juggluco

1. 安装 Juggluco 应用。
2. 在 Juggluco 中，打开左侧菜单并选择 `Photo`。
3. 扫描传感器包装上的二维码。
4. 在左侧菜单 -> 设置 -> 交换数据 中，确保已开启 xDrip 广播。
5. 在 **AAPS** 中，在[**配置 → 血糖来源**](#Config-Builder-bg-source)中选择 xDrip。
