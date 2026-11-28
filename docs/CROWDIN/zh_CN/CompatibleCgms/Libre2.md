# Freestyle Libre 2 和 2+

FreeStyle Libre 2传感器现已成为真正的CGM设备，即使使用官方应用亦可实现。然而，LibreLink仍无法向AAPS传输数据。现有多种方案可实现其与AAPS的协同使用。

## 1. 使用蓝牙桥接器和 OOP

蓝牙发射器可以与 Libre 2 (EU) 或 2+ (EU) 以及一个外部算法（out of process algorithm，OOP）应用一起使用。您可以像使用[Libre 1](./Libre1.md)一样，每5分钟接收一次血糖读数。

请检查您要使用的桥接器和应用是否与您的传感器和 xDrip 兼容。

Libre2 OOP（在[此处](#Libre2_OOP2)查找）生成的血糖读数与原装读取器相同。 AAPS系统配合Libre 2使用时，会进行10至25分钟的数据平滑处理，以避免跳点。请参阅下方[数值平滑处理与原始数据](#libre2-value-smoothing-raw-values)部分。 OOP算法每5分钟生成一次读数，该数值为过去5分钟的平均值。因此，血糖读数虽不够平滑，但与原始读取设备数据吻合，且能更快追踪"真实"血糖值变化。如果您使用 OOP 进行闭环，请在 xDrip 中启用所有平滑设置。

使用蓝牙发射器存在若干重要优势：

-   You can choose various OOP2 calibration strategies (1): have the reader values using "no calibration", or calibrate the sensor like a Libre 1 using "calibrate based on raw" or ultimately calibrate the reader-like values with "calibrate based on glucose".  
  Make sure to leave OOP1 disabled (2).

    → 汉堡菜单 → 设置 → 较少使用的设置 → 其他杂项选项

![OOP2 Calibration](../images/Libre2_OOP2Calibration.png)

-   Libre 2 传感器可以像 Libre 1 一样使用 14.5 天
-   完全支持 8 小时回填

备注：该发射器可与LibreLink应用并行使用，且不会对其造成干扰。

### 启动传感器

- → 汉堡菜单 (1) → 启动传感器 (2) → 启动传感器 (3) → 回答“不是今天”(4)。

![xDrip 启动 Libre 发射器和传感器 3](../images/xDrip_Libre_Transmitter03.png)

此操作不会实际启动任何 Libre2 传感器， 也不会与传感器有任何交互。这只是告诉 xDrip 有一个新 传感器正在提供血糖值。 If available, enter two blood-measured values for the initial calibration. 现在 xDrip 中应每 5 分钟 显示一次血糖值。跳过的数值， 例如因为您离手机太远而漏掉的数值，不会 回填。

更换传感器后，xDrip 会自动识别新传感器， 并删除所有校准数据。 You may check your blood glucose after activation and make a new initial calibration.

### 配置 AAPS（仅用于闭环）

-   在 **AAPS** 中，打开左上角的**菜单**（☰），进入**配置** > **血糖来源**，然后选择 **xDrip+**

![配置 > 血糖来源，已选择 xDrip+ BG](../images/v4/Configuration/configuration_bg_source.png)

-   If AAPS does not receive BG values when phone is in airplane mode, use 'Identify receiver' as described on [xDrip settings page](#xdrip-identify-receiver).

## 2. 使用 xDrip 直接连接

```{admonition} Libre 2 EU only
:class: warning
xDrip 不支持直接连接美国（US）和澳大利亚（AUS）版本的 Libre 2。仅限 Libre 2 和 2+ **EU** 型号。
```

- 请按照[这些说明](./Libre2MinimalL00per.md)设置 xDrip，因为原始文档链接到的是过时的 OOP2 版本。
- 请按照 [xDrip 设置页面](../CompatibleCgms/xDrip.md)上的设置说明操作。

-   在[配置 > 血糖来源](#Config-Builder-bg-source)中选择 xDrip+。

(libre2-value-smoothing-raw-values)=

### 数值平滑和原始值

从技术上讲，当前血糖值每分钟传输到 xDrip 一次。默认情况下，加权平均滤波器会基于过去25分钟的数据计算平滑值。您可通过NFC扫描功能菜单调整该时段参数。

→ 汉堡菜单 → 设置 → NFC 扫描功能 → 使用 xxx 方法时平滑 libre 3 数据

![xDrip Libre 2 高级设置和原始值](../images/libre3/xDrip_Libre3_Smooth.png)

这对于闭环是强制性的。曲线看起来平滑，闭环结果非常好。警报所依据的原始值 跳动稍大一些，但与读取器 显示的数值一致。此外，可以在 xDrip 图表中显示 原始值，以便及时应对血糖的 快速变化。请启用 Less Common Settings \> Advanced Settings for Libre2 \> "show Raw values" 和 "show Sensors Infos"。这样原始值会额外显示为 白色小点，并且系统菜单中 可以查看更多传感器信息。

当血糖快速波动时，原始数值极具参考价值。 Even if the dots are jumpier you would detect the tendency much better than using the smoothed line to make proper therapy decisions.

→ 汉堡菜单 → 设置 → 较不常见的设置 → Libre 2 的高级设置

![xDrip Libre 2 高级设置和原始值](../images/Libre2_RawValues.png)



#### 校准

You can calibrate the Libre2 **with an offset of -40 mg/dL to +20 mg/dL \[-2.2 mmol/L to +1.1 mmol/L\]** (intercept). 斜率参数不可调整。请在设置新传感器后 用指血检查，注意传感器植入后最初 12 小时内读数可能不准确。由于可能存在与血液测量值的显著差异，请每24小时进行验证，必要时重新校准。如果 几天后传感器读数完全不对， 就应该更换传感器。

## 3. 使用 Diabox

- 安装 [Diabox](https://t.me/s/DiaboxApp)。在“设置”、“集成”中，启用“与其他应用程序共享数据”。

![Diabox](../images/Diabox.png)

- 在[配置 > 血糖来源](#Config-Builder-bg-source)中选择 xDrip+。

## 4. 使用 Juggluco

请参见[此处](./Juggluco.md)。
