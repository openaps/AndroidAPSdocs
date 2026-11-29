# CareSens

There are different ways to use CareSens data with **AAPS**:

- xDrip
- Juggluco

**Note:** You do not need the Sens365 follower app to connect to AAPS.

## 1. xDrip

1. Install and set up the official CareSens app.
2. In CareSens app, go to settings -> Manage Data and Connections -> turn on xDrip switch. 如果您愿意，可以在“其他”中关闭与 CareLevo、DIA:CONN、CloudLoop 等的数据连接。

![CareSens 应用的数据连接](../images/eversenseapp-dataconnections.png)


2. 安装 xDrip：[xDrip](https://github.com/NightscoutFoundation/xDrip)。
3. 在 xDrip 中，前往 设置 -> 硬件数据源，选择 `Companion App` 作为数据来源。
4. 在 **AAPS** 中，在[**配置 → 血糖来源**](#Config-Builder-bg-source)中选择 xDrip。


## 2. Juggluco

1. Install the Juggluco app.
2. In Juggluco, open the left menu and select `Photo`
3. Scan the QR code on the package of the sensor.
4. In left menu -> settings -> exchange data make sure xDrip broadcast is turned on.
5. 在 **AAPS** 中，在[**配置 → 血糖来源**](#Config-Builder-bg-source)中选择 xDrip。
