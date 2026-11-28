# Freestyle Libre 1

如果想把 Libre 用作 CGM，每 5 分钟获得新的血糖值而无需扫描传感器， 您需要购买一个 NFC 转蓝牙的桥接器（市售设备，基于已停止的 [LimiTTer](https://github.com/JoernL/LimiTTer) 项目）。

```{admonition} Libre 2, Libre 1 US and Libre Pro
:class: warning
请确认您选用的桥接器及应用程序与传感器兼容。  
```

市场上仍然可以买到一些桥接器：

-   [喵喵 Reader](https://www.miaomiao.cool/)（第1、2或3代）亦可通过全球速卖通购买。
-   Bubble / Mini / Nano from European vendors ([BubbleShop](https://bubbleshop.eu/)) or for Russian users [here](https://vk.com/saharmonitor/). 也可在 AliExpress 上找到。
-   俄罗斯用户的 Atom。

## 1. Using xDrip

-   xDrip supports Miaomiao, Blucon, Atom and LibreAlarm.
-   您可安全下载[最新稳定版APK](https://xdrip-plus-updates.appspot.com/stable/xdrip-plus-latest.apk)；若需最新功能，则应使用[每日快照版](https://github.com/NightscoutFoundation/xDrip/releases)。
-   请按照 [xDrip 设置页面](../CompatibleCgms/xDrip.md)上的设置说明操作。
-    You also need OOP2 for Libre 1 US (and Libre 2 EU).
-   在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 xDrip。

(libre1-diabox)=
## 2. 使用 Diabox

- Diabox 是 Bubble 的官方配套应用。
- 安装 [Diabox](https://t.me/s/DiaboxApp)。在“设置”、“集成”中，启用“与其他应用程序共享数据”。

![Diabox](../images/Diabox.png)

- 在 [**配置 → 血糖来源**](#Config-Builder-bg-source) 中选择 xDrip。
