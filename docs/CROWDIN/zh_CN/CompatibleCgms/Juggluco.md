# Juggluco 设置

如果尚未设置，请下载 [Juggluco](https://www.juggluco.nl/Juggluco/download.html)。

请按照[说明](https://www.juggluco.nl/Jugglucohelp/introhelp.html)连接您的传感器。

## 所有 CGM 系统的基本设置

### 停用 Nightscout 上传器

不要让任何其他应用向 Nightscout 上传数据（血糖和治疗）。

在 Juggluco 中停用所有正在运行的 Nightscout 上传器。

![停用 Nightscout 上传](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco 到 AAPS

Juggluco 可以把血糖直接发送到 AAPS。如果您使用的是[可信的传感器](#GettingStarted-TrustedBGSource)，就可以启用“始终启用 SMB”。

使用 Libre 2/2+/3/3+ 传感器时，每分钟的读数会发送到 AAPS，但不会触发 AAPS 每分钟计算一次。

在 Juggluco 中启用 xDrip broadcast（不要启用 Patched Libre），确认并保存 AAPS 软件包信息。在 AAPS 中选择 xDrip 血糖数据来源。

在 AAPS 中使用足够的[平滑](./SmoothingBloodGlucoseData.md)。

![Juggluco 到 AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco 到 xDrip

Juggluco 可以把血糖发送到 xDrip，然后 xDrip 再把它们发送到 AAPS。

在 Juggluco 中启用 Patched Libre（不要启用 xDrip broadcast），确认并保存 dexdrip 软件包信息。在 AAPS 中选择 xDrip 血糖数据来源。

如有必要，请在 AAPS 中使用足够的[平滑](./SmoothingBloodGlucoseData.md)。使用 Libre 2/2+/3/3+ 传感器时，xDrip 会把每分钟的读数平均为每 5 分钟一个读数，并[同时进行平滑](#libre2-value-smoothing-raw-values)。

![Juggluco 到 xDrip](../images/juggluco/Juggluco-xDrip+.png)
