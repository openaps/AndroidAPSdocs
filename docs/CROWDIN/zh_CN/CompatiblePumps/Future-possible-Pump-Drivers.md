# 未来（可能）的泵驱动程序

这是市场上部分泵的列表，包括它们在其他闭环系统中的支持状态，以及在 AAPS 中的状态。最后还有一些信息，说明泵需要满足哪些条件才能 “支持闭环”。

    {contents} 目录
    :depth: 1
    :local: true

## 正在集成到 AAPS 中的泵

**即将推出：**这些泵的驱动程序正在开发中，已经在测试版本中运行。

Omnipod 5（[主页](https://www.omnipod.com/)）

![开发中的 Omnipod 5 驱动程序](../images/future-pumps/omnipod5-driver.png)

关于开发中的驱动程序如何工作，请参见 [Omnipod 5](../CompatiblePumps/Omnipod5.md)。

Tandem: t:Mobi（[主页](https://www.tandemdiabetes.com/)）

![开发中的 Tandem t:Mobi 驱动程序](../images/future-pumps/tandem-mobi-driver.png)

## 能闭环的泵

### Kaleido ([主页](https://www.hellokaleido.com/))

**闭环状态:** 泵是闭环候选，但当前协议未知。厂商对开源不感兴趣。

**硬件要求 AAPS：** 无。似乎启用了蓝牙。

### Tandem: t:slim X3（[主页](https://www.tandemdiabetes.com/about-us/pipeline)）

**闭环状态：**将来可能成为闭环候选。希望 t:slim X3 能允许通过手机完全控制，这样 AAPS 就可以支持它，但时间表和功能仍然未知。

**硬件要求 AAPS：** 无。预计它将支持蓝牙。

**备注：**尚未发布。在 Tandem 的产品路线图中，t:slim X3 的优先级似乎一再被降低，让位于 t:Mobi（包括无管版本）和 Sigi（他们的贴片泵）。

### Twiist（[主页](https://www.twiist.com/)）

**闭环状态：**闭环候选。

**硬件要求 AAPS：** 无。它支持蓝牙。

### Willcare Insulin pump ([首页](http://shinmyungmedi.com/en/))

**Loop status:** At the moment it is not a Loop candidate, but their staff contacted us and they are interested in making the pump loopable (it seems to be missing only the get/set profile commands).

**硬件要求 AAPS：** 无。似乎启用了蓝牙。

**备注：** 由于该公司有意与AAPS整合，可能会自行实现相关功能。

### Ypsopump（[主页](https://www.ypsomed.com/)）

**闭环状态：**闭环候选。社区已经对这款泵的蓝牙协议进行了逆向工程，所以原则上可以与它通讯。

**硬件要求 AAPS：** 无。它支持蓝牙。

**备注：**Ypsopump 用很强的第三方加密来保护它的蓝牙通讯。处理这种加密在技术上要求很高，因此很难开发和维护一个可靠的驱动程序。目前还没有可以正式使用的 AAPS 驱动程序。

## 不再销售的泵（公司已停止运营）

### Animas Vibe

### Animas Ping

### Cellnovo

### Accu-Chek Insight

**备注：** 支持终止于2025年3月。

## 无法闭环的泵

### Medtronic 蓝牙

**评论：** Medtronic [已撤回](https://www.tidepool.org/blog/tidepool-loop-partner-update-ace-pumps)。

### Tandem: t:slim X2 ([主页](https://www.tandemdiabetes.com/))

**备注：**Tandem 的蓝牙协议已经被逆向工程，但在 t:slim X2 上只能输注大剂量，无法控制基础率输注，所以不能安全地用于闭环。除非 Tandem 允许通过手机完全控制 X2，否则这种情况不太可能改变；更可能的是 t:slim X3 才会提供这种控制。

### Accu-Chek Solo

**备注：** 社区未能成功与Solo泵通讯。

## 泵实现闭环的要求

**先决条件**

- 泵必须支持某种远程控制功能。（蓝牙，无线电频率等）
- 协议已被破解/记录/等。

**最低要求**

- 设置临时基础率
- 获取状态
- 取消临时基础率

**对于oref1(超微大剂量)或大剂量给药：**

- 设置大剂量

**最好有**

- 取消大剂量
- 获取基础率配置文件（几乎是必需条件）
- 设置基础率配置文件（最好具备）
- 读取历史记录 

**其他（不是必需的，但最好有）**

- 设置扩展大剂量
- 取消扩展大剂量
- 读取历史记录
- 读取 TDD

### 其他泵支持

若您想了解其他泵的状态，请在Discord上联系我们。