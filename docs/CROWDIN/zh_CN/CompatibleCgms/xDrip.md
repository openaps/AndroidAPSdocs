# xDrip 设置

如果还没有设置，请从 [xDrip 发布页面](https://github.com/NightscoutFoundation/xDrip/releases)下载并安装最新的 xDrip 版本。

请为 xDrip 应用关闭电池优化，并允许后台活动。

## 所有CGM和FGM系统的基础设置

### 禁用Nightscout上传功能

不要让任何其他应用向 Nightscout 上传数据（血糖和治疗）。

→ 汉堡菜单 (1) → 设置 (2) → 云端上传 (3) → Nightscout 同步 (REST-API) (4) → 将 `已启用` 切换为 **关闭** (5)

![xDrip 基本设置 1](../images/xDrip_Basic1.png)

#### 禁用自动校准和治疗功能

请确保 `自动校准`(7) 已停用。如果 `自动校准` 的复选框已勾选，请先启用一次 `下载治疗`(6)，然后取消勾选 `自动校准`，再次停用 `下载治疗`。

![xDrip 基本设置 2](../images/xDrip_Basic2.png)

点击 `额外选项`(8)

    {admonition} Safety warning
    :class: warning
    You must deactivate "Upload treatments" from xDrip, otherwise treatments can be doubled in Nightscout and in AAPSClient, leading to false COB and IOB there.

停用 `上传治疗`(9)，并确保**不要**使用 `数据回填`(11)。

`故障警报`选项也应停用 (10)。否则当Wi-Fi/移动网络出现故障或服务器不可用时，您将每5分钟收到一次警报。

![xDrip 基本设置 3](../images/xDrip_Basic3.png)

### **应用间设置**（广播）

如果您使用 AAPS，必须在 xDrip 的应用间设置中启用广播，这样数据才会转发给 AAPS。

→ 汉堡菜单 (1) → Settings (2) → Inter-app settings (3) → Broadcast locally **ON** (4)

为了让 AAPS 中的数值与 xDrip 中的完全相同，您应该启用 `发送显示的血糖值`(5)。

启用兼容广播 (6)。

![xDrip 基本设置 4](../images/xDrip_Basic4.png)

如果您还在 xDrip 中启用了 `接受治疗`，并在 AAPS 的 xDrip 插件中启用了 `启用广播到 xDrip+`，xDrip 就会从 AAPS 接收胰岛素、碳水化合物和基础率信息。

如果您启用 `接受校准`，xDrip 会使用来自 AAPS 的校准。使用Dexcom传感器时启用此功能需谨慎：请先阅读[此说明](https://navid200.github.io/xDrip/docs/Calibrate-G6.html)。

请记得关闭导入声音，以免每次 AAPS 发送基础率/配置文件更改时 xDrip 都发出铃声。

![xDrip 基本设置 5](../images/xDrip_Basic5.png)

(xdrip-identify-receiver)=

#### 识别接收器

- 如果您发现本地广播有问题（AAPS 收不到来自 xDrip 的血糖值），请进入 → 汉堡菜单 (1) 设置 (2) → 应用间设置 (3) → 识别接收器 (7)，对于 AAPS 构建版本输入 `info.nightscout.androidaps`（如果您使用的是 PumpControl 构建版本，请改为输入 `info.nightscout.aapspumpcontrol`！！）。
- 注意：自动校正功能有时会将字母i改为大写。输入`info.nightscout.androidaps`（或PumpControl版输入`info.nightscout.aapspumpcontrol`）时，**必须全部使用小写字母**。大写的 I 会使 App 无法从 xDrip 接收血糖值。
    
    ![xDrip 基本应用间设置中的识别接收器](../images/xDrip_InterApp_NS.png)

## 使用 AAPS 在 xDrip 中校准

- 如果您希望能使用 AAPS 进行校准，请在 xDrip 中进入设置 → 应用间兼容性 → 接受校准，并选择“开启”。 
- 您可能还需要查看设置→较少使用设置→高级校准设置中的选项。

## Dexcom传感器

与 Dexcom 传感器和发射器本身有关的一切（启动、停止、更换、校准、故障排除）都记录在 [xDrip Dexcom 文档](https://navid200.github.io/xDrip/docs/Dexcom_page.html)中，并保持更新。传感器请按照这些说明操作；把 xDrip 连接到 **AAPS** 的设置（本页上文所述）是唯一与 AAPS 有关的部分。

### Dexcom G6 和 ONE

- 请按照[推荐设置](https://navid200.github.io/xDrip/docs/G6-Recommended-Settings.html)设置 xDrip。
- Dexcom G6和ONE发射器可同时连接至Dexcom接收器（或替代使用的t:slim泵）及手机上的一个应用程序。
- 将 xDrip 用作接收器时，请先卸载 Dexcom 应用。**您不能同时将 xDrip 和 Dexcom 应用连接到发射器！**
- 如果您需要 Clarity，又想使用 xDrip 的功能，请使用 [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)（自建 Dexcom 应用）并本地广播到 xDrip，或者把 xDrip 用作伴侣应用（Companion app），接收官方 Dexcom 应用的通知（血糖读数可能有延迟）。

#### 传感器重启

- 对于当前的发射器，xDrip 总是使用发射器的[原生算法](https://navid200.github.io/xDrip/docs/Native-Algorithm.html)；没有理由禁用它。
- [预防性重启](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html)只适用于旧的发射器（固件 1.6.5.25 或更早），在这些发射器上需要它来防止传感器在 10 天后停止。新的（Firefly）发射器会忽略它们。
- 在 Firefly 发射器上重启传感器需要[取下发射器](https://navid200.github.io/xDrip/docs/Remove-transmitter.html)，而且重启后读数可能有很大误差，这在闭环时很危险：请完整阅读[重启传感器](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html)，并[谨慎校准](https://navid200.github.io/xDrip/docs/Calibrate-after-G6Restart.html)。

(xdrip-connect-g6-transmitter-for-the-first-time)=

#### 启动、停止和更换传感器

请按照以下说明操作：

- [启动 G6 或 ONE 发射器](https://navid200.github.io/xDrip/docs/Starting-G6.html)
- [停止并启动 G6 或 ONE 传感器](https://navid200.github.io/xDrip/docs/Dexcom/StartG6Sensor.html)
- [从传感器上取下发射器](https://navid200.github.io/xDrip/docs/Remove-transmitter.html)
- 只有在更换过电池或改装过的发射器上才能延长[发射器寿命](https://navid200.github.io/xDrip/docs/Transmitter-lifetime.html)（[硬重置](https://navid200.github.io/xDrip/docs/Hard-Reset.html)），在 Firefly 上不行。

(xdrip-replace-transmitter)=

#### 更换发射器

- 关闭原装 Dexcom 接收器（如果使用），在 xDrip 显示读数之前不要重新打开它。
- 在 xDrip 中（系统状态 → 忘记设备）和智能手机的蓝牙设置中都要删除该设备（显示为 DexcomXX，其中 XX 是发射器序列号的最后两位数字）。
- 让旧的发射器远离蓝牙范围，以防止重新连接。
- 然后按照[启动 G6 或 ONE 发射器](https://navid200.github.io/xDrip/docs/Starting-G6.html)操作。

### Dexcom G7、ONE+ 和 Stelo

- 请按照 [G7、ONE+ 和 Stelo 说明](https://navid200.github.io/xDrip/docs/Dexcom/G7.html)操作（需要较新的 xDrip 版本，请参阅链接的页面）。
- 另请参阅 [Dexcom G7、ONE+ 和 Stelo 页面](../CompatibleCgms/DexcomG7.md)，了解与 **AAPS** 配合使用的可用设置方式。

(xdrip-troubleshooting-dexcom-g5-g6-and-xdrip)=

### Dexcom 和 xDrip 故障排除

- [G6/ONE 连接故障排除](https://navid200.github.io/xDrip/docs/Connectivity-troubleshoot.html)
- [G7/ONE+/Stelo 故障排除](https://navid200.github.io/xDrip/docs/Dexcom/G7_Troubleshooting.html)
- [启动新传感器时的问题](https://navid200.github.io/xDrip/docs/Dexcom/SensorFailedStart.html)
- 完整列表：请参阅 [xDrip Dexcom 页面](https://navid200.github.io/xDrip/docs/Dexcom_page.html)上的 **Troubleshooting**（故障排除）。

## Libre 1

- 在 xDrip 中设置 NFC 转蓝牙桥接器
    
    → 汉堡菜单 (1) → 设置 (2) → 较不常见的设置 (3) → 蓝牙设置 (4)

- 在蓝牙设置中，完全按照以下屏幕截图中的方式设置复选框 (5)
    
    - 禁用看门狗功能，因为它们会重置手机蓝牙并中断您的泵连接。
    
    ![xDrip Libre 蓝牙设置 1](../images/xDrip_Libre_BTSettings1.png)

- 您可以尝试启用以下设置（7）
    
    - 使用扫描
    - 信任自动连接
    - 使用后台扫描

- 若您频繁断开网桥连接或难以恢复连接，**请禁用这些设置**（8）。
    
    ![xDrip Libre 蓝牙设置 2](../images/xDrip_Libre_BTSettings2.png)

- 除非您明确知道启用原因，否则请保持其他所有选项处于禁用状态。
    
    ![xDrip Libre 蓝牙设置 3](../images/xDrip_Libre_BTSettings3.png)

### Libre智能读卡器电池电量

- MiaoMiao 等桥接器的电池电量可以在 AAPS 中显示（Blucon 不行）。
- 详情请参阅[截图页面](#screens-sensor-level-battery)。

### 连接Libre发射器并启动传感器

- 如果您的传感器需要（欧盟版 Libre 2 和美国版 Libre 1），请安装最新的 out of process algorithm（独立进程算法）。

- 您的传感器必须已经用厂商应用或读卡器启动（xDrip 无法启动或停止 Libre 传感器）。

- 将数据源设置为Libre蓝牙。
    
    → 汉堡菜单 (1) → 设置 (2) → 在硬件数据源中选择 Libre 蓝牙 (3)
    
    ![xDrip 启动 Libre 发射器和传感器 1](../images/xDrip_Libre_Transmitter01.png)

- 扫描蓝牙并连接桥接器。
    
    → 汉堡菜单 (1) → 扫描蓝牙 (2) → 扫描 (3)
    
    - 如果 xDrip 找不到桥接器，请确保它没有连接到厂商应用。请给它充电并重置它。
    
    ![xDrip 启动 Libre 发射器和传感器 2](../images/xDrip_Libre_Transmitter02.png)

- 在 xDrip 中启动传感器。
    
        {admonition} 安全警告
        :class: warning
        传感器预热一小时结束前请勿使用其数据：此时数值可能极高，会导致AAPS做出错误决策。
    
    → 点击汉堡菜单(1) → 选择"启动传感器"(2) → 点击"启动传感器"(3) → 设置您使用读卡器或厂商应用启动传感器的准确时间。若非今日启动，请选择"不是今天"(4)。

![xDrip 启动 Libre 发射器和传感器 3](../images/xDrip_Libre_Transmitter03.png)

(xdrip-libre2-patched-app)=

## Libre 2 修补版应用程序

- 将数据源设置为 Libre 修补版应用程序。
    
    → 汉堡菜单 (1) → 设置 (2) → 在硬件数据源中选择 Libre（修补版应用程序）(3)
    
    ![xDrip Libre 修补版应用 1](../images/xDrip_Libre_Patched01.png)

- 您可以在 Less Common Settings->Extra Logging Settings->Extra tags for logging 下添加 `BgReading:d,xdrip libre_receiver:v`。这将记录额外的错误信息以便故障排除。

![xDrip LibreLink 日志](../images/Libre2_Tags.png)