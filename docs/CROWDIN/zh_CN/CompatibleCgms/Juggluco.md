# Juggluco 设置

如果尚未设置，请下载 [Juggluco](https://www.juggluco.nl/Juggluco/download.html)。

请按照[说明](https://www.juggluco.nl/Jugglucohelp/introhelp.html)连接您的传感器。

## 所有 CGM 系统的基本设置

### 停用 Nightscout 上传器

You shouldn't let any other app upload data (blood glucose and treatments) to Nightscout.

在 Juggluco 中停用所有正在运行的 Nightscout 上传器。

![停用 Nightscout 上传](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco 到 AAPS

Juggluco 可以把血糖直接发送到 AAPS。如果您使用的是[可信的传感器](#GettingStarted-TrustedBGSource)，就可以启用“始终启用 SMB”。

使用 Libre 2/2+/3/3+ 传感器时，每分钟的读数会发送到 AAPS，但不会触发 AAPS 每分钟计算一次。

在 Juggluco 中启用 xDrip broadcast（不要启用 Patched Libre），确认并保存 AAPS 软件包信息。 Select the xDrip BG data source in AAPS.

在 AAPS 中使用足够的[平滑](./SmoothingBloodGlucoseData.md)。

![Juggluco 到 AAPS](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco to xDrip

Juggluco can send blood glucose to xDrip which will then send them to AAPS.

在 Juggluco 中启用 Patched Libre（不要启用 xDrip broadcast），确认并保存 dexdrip 软件包信息。 Select the xDrip BG data source in AAPS.

Apply sufficient [smoothing](./SmoothingBloodGlucoseData.md) in AAPS if necessary. When using a Libre 2/2+/3/3+ sensor, xDrip will average the minute-by-minute readings to 5-minute readings and [also smooth](#libre2-value-smoothing-raw-values) them.

![Juggluco to xDrip](../images/juggluco/Juggluco-xDrip+.png)
