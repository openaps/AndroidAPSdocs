# Juggluco 设置

Juggluco 是 BYODA、xDrip 等应用的替代应用，它可以通过蓝牙读取传感器的**血糖**数据，并发送给 **AAPS**。

Juggluco 可以与以下传感器一起使用：

- FreeStyle Libre：2、2+、3 和 3+
- Dexcom：G7 和 ONE+
- Accu-Chek：SmartGuide
- CareSens：Air
- Sibionics：GS1Sb、GS2 和 GS3
- Linx / Lumiflex / Aidex X

Dexcom G6、最初的 Dexcom ONE 和 Medtronic 传感器不在 Juggluco 的兼容列表中。

如果尚未设置，请下载 [Juggluco](https://www.juggluco.nl/Juggluco/download.html)。

请按照[说明](https://www.juggluco.nl/Jugglucohelp/introhelp.html)将您的传感器连接到 Juggluco。

将 Juggluco 与 **AAPS** 连接有 2 种方法

1. Juggluco > **AAPS** - 在 Juggluco 中开启 xDrip broadcast。尽管此功能的名称中有 xDrip，但此设置可以把**血糖**数据发送给 **AAPS**，而不是 xDrip+ 应用
2. Juggluco > xDrip > **AAPS** - 开启“patched libre”（也可用于 G7 等其他传感器）。此功能的优点是：使用 Libre 传感器时，每分钟的读数会经过平均和平滑，变为每 5 分钟一个读数。

## 所有 CGM 系统的基本设置

### 停用 Nightscout 上传器

避免让其他应用向 Nightscout 上传**血糖**数据（血糖和治疗）。

请在 Juggluco 中禁用所有正在使用的 Nightscout 上传器，以避免数据重复。

![停用 Nightscout 上传](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco 到 AAPS

Juggluco 可以把**血糖**数据直接发送给 **AAPS**。如果您使用[可信的传感器](#GettingStarted-TrustedBGSource)并希望使用闭环，这样可以在 **AAPS** 中始终启用 **SMB**。

使用 Libre 2/2+/3/3+ 传感器时，每分钟的读数会发送到 **AAPS**，但不会触发 **AAPS** 每分钟计算一次。

在 Juggluco 中启用 xDrip broadcast（不要启用 Patched Libre），确认并保存 **AAPS** 软件包信息。在 **AAPS** 的“配置”中选择 xDrip **血糖**数据来源。

在 **AAPS** 中，于 **AAPS** 的“配置”下应用足够的[平滑](./SmoothingBloodGlucoseData.md)。

![Juggluco 到 AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco 到 xDrip

Juggluco 可以把**血糖**数据发送给 **xDrip**，然后由 xDrip 把这些数据发送给 **AAPS**。

在 Juggluco 中启用 Patched Libre（不要启用 xDrip broadcast），确认并保存 dexdrip 软件包信息。在 **AAPS** 中选择 xDrip 血糖数据来源。

如有必要，在 **AAPS** 中应用足够的[平滑](./SmoothingBloodGlucoseData.md)。使用 Libre 2/2+/3/3+ 传感器时，xDrip 会对每分钟的读数进行平均和平滑，得到每 5 分钟一个读数，[请参阅此处](#libre2-value-smoothing-raw-values)。

![Juggluco 到 xDrip](../images/juggluco/Juggluco-xDrip+.png)
