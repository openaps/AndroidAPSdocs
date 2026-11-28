# 兼容的胰岛素泵

AAPS可与多种胰岛素泵配合使用。下面的列表显示了当前支持的设备。括号中注明了 AAPS 是使用手机自带的蓝牙功能与泵通讯，还是需要一个与 RileyLink 兼容的设备。

<!-- List of hidden pages to avoid overcrowding the menu -->

```{toctree}
:hidden:

../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md
../CompatiblePumps/Accu-Chek-Insight-Pump.md
../CompatiblePumps/AP550-Insulin-Pump.md
../CompatiblePumps/CareLevo.md
../CompatiblePumps/DanaR-Insulin-Pump.md
../CompatiblePumps/DanaRS-Insulin-Pump.md
../CompatiblePumps/DiaconnG8.md
../CompatiblePumps/EOPatch2.md
../CompatiblePumps/Equil5.3.md
../CompatiblePumps/MedtronicPump.md
../CompatiblePumps/MedtrumNano.md
../CompatiblePumps/OmnipodDASH.md
../CompatiblePumps/Omnipod5.md
../CompatiblePumps/OmnipodEros.md
../CompatiblePumps/Future-possible-Pump-Drivers.md
```

- [Accu-Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)（蓝牙；另见[基本使用技巧](#combov2-tips-for-basic-usage)）
- [Accu-Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md) (蓝牙)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md) (Bluetooth)
- [CareLevo](../CompatiblePumps/CareLevo.md)（蓝牙）
- [DanaR](../CompatiblePumps/DanaR-Insulin-Pump.md) (蓝牙)
- [DanaRS](../CompatiblePumps/DanaRS-Insulin-Pump.md) (蓝牙)
- [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) (蓝牙)
- [Dana-i2](../CompatiblePumps/DanaRS-Insulin-Pump.md)（蓝牙）
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)（蓝牙）
- [EOPatch2](../CompatiblePumps/EOPatch2.md) (蓝牙)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md) (蓝牙)
- 某些较旧的[美敦力](../CompatiblePumps/MedtronicPump.md)泵（需要[额外的通讯设备](#CompatiblePumps-additional-communication-device)）
- [Medtrum Nano 200U](../CompatiblePumps/MedtrumNano.md)（蓝牙）
- [Medtrum 300U](../CompatiblePumps/MedtrumNano.md)（蓝牙）
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md)（蓝牙）
- [Omnipod 5](../CompatiblePumps/Omnipod5.md) (Bluetooth; driver in development, test builds only)
- [Omnipod Eros](../CompatiblePumps/OmnipodEros.md)（需要[额外的通讯设备](#CompatiblePumps-additional-communication-device)）

## 我的胰岛素泵未列出

有关可能与AAPS配合使用的其他胰岛素泵的状态的详细信息，请参见[未来（可能）的泵](../CompatiblePumps/Future-possible-Pump-Drivers.md)页面。

(CompatiblePumps-additional-communication-device)=
## 额外的通讯设备

如果没有提到额外的通讯设备，胰岛素泵与 **AAPS** 之间的通讯基于 Android 自带的蓝牙协议栈，不需要额外的通讯设备来转换通讯协议。

对于旧款美敦力泵和 Omnipod Eros，需要一个额外的通讯设备（手机之外）把泵的无线电信号“转换”为蓝牙信号。该设备必须使用与您的泵相同的无线电频率：

- **Omnipod Eros**：433 MHz。
- **美敦力（Medtronic）**：在美国和加拿大销售的泵为 916 MHz，在其他地区销售的泵为 868 MHz。请参阅[如何确定我的泵使用哪个频率](#MedtronicPump-faq)。

可用的通讯设备：

- ![OrangeLink](../images/omnipod/OrangeLink.png)  [OrangeLink Website](https://getrileylink.org/product/orangelink)
- ![RileyLink](../images/omnipod/RileyLink.png) [433MHz RileyLink](https://getrileylink.org/product/rileylink433)
- ![EmaLink](../images/omnipod/EmaLink.png)  [Emalink 网站](https://github.com/sks01/EmaLink) - [联系方式](mailto:getemalink@gmail.com)
- ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [联系方式](mailto:Boshetyn@ukr.net)
- ![LoopLink](../images/omnipod/LoopLink.png)  [LoopLink官网](https://www.getlooplink.org/) - [联系方式](https://jameswedding.substack.com/) - 未经测试