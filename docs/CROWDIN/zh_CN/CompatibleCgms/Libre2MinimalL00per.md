# 如何设置 FSL 2 和 OOP2，在 xDrip 中使用原生蓝牙连接

由 psonnera 从 [MinimalL00per](https://www.minimallooper.com/post/how-to-setup-freestyle-libre-2-and-oop2-to-use-a-native-Bluetooth-connection-in-xdrip) 转为 markdown 并**修订/更新**：2025 年 8 月 25 日

本文末尾有一份术语定义列表。如果您不熟悉某些术语或缩写，可以*[跳到下方](#minimallooper-definitions)*查看说明。

 

## 配置

### 硬件

- *FSL2 和 2+* **注意：不支持美国、加拿大、新西兰和澳大利亚版本**

**（可选）读取器（Reader）**（不兼容 FSL2+）

- Reader 1（固件已更新）

- Reader 2

*注意：如果您打算在此方案中使用读取器，则必须先用读取器启动传感器。如果不这样做，您将无法用读取器从已激活的传感器获取读数。传感器预热完成后，您就可以从 LL 应用或 xDrip 获取读数。*

### 软件

**OOP** - Out of Process Algorithm（进程外算法），一个外部 Android APK 应用，帮助获取传感器原始数据，以得到血糖值。 xDrip 把收集到的 FSL2 蓝牙原始数据发送给 OOP，OOP 再把血糖值返回给 xDrip。

- **OOP2**

  - **仅适用于欧洲版 FSL2/2+ 传感器**

  - 闭源（GitHub 上没有）

  - 它的作用是解密加密的传感器原始数值，并将其返回给 xDrip。然后 xDrip 可以使用原始数据（需要校准），也可以提供与 Reader 1 类似的血糖值。

[***xDrip***](https://jamorham.github.io/)

- [*Nightly*](https://github.com/NightscoutFoundation/xDrip/releases)：每晚用最新源代码构建的版本。未经充分测试

- [*Stable*](https://xdrip-plus-updates.appspot.com/stable/xdrip-plus-latest.apk)：最新的经过测试的稳定版本。

- **NOTE: new sensors require an updated OOP2 app, for this it is recommended to use at least the latest xDrip release (Stable) version, matching the latest OOP2.**

 

## 流程

- *请先下载并安装下面的应用*
- *卸载可能冲突的应用*
- *如何使用 LL 和 xDrip 以原生蓝牙模式启动 FSL2 传感器
  - [*第 1 步：安装和配置应用*](#minimallooper-step1)
  - [*第 2 步：配置 xDrip 设置*](#minimallooper-step2)
  - [*第 3 步：植入传感器*](#minimallooper-step3)
  - [*第 4 步：打开 LL 应用，并用第一次 NFC 扫描启动传感器*](#minimallooper-step4)
  - [*第 5 步：打开 xDrip，用 NFC 扫描 FSL2 传感器*](#minimallooper-step5)
  - [*第 6 步：在 xDrip 中启动新传感器*](#minimallooper-step6)
  - [*第 7 步：等待 60 秒，然后再次用 NFC 扫描传感器*](#minimallooper-step7)
  - [*第 8 步：在 3 到 15 分钟内收集数据*](#minimallooper-step8)
  - [*第 9 步：确认传感器已连接并在发送数据*](#minimallooper-step9)

- *[备注](#minimallooper-notes)*
- *[优点](#minimallooper-advantages)*
- *[缺点](#minimallooper-disadvantages)*
- <u>*\[故障排除\](#minimallooper-troubleshooting)*</u>

## 开始之前

强烈建议使用**新传感器**按此流程操作。虽然有报告说也可以连接正在运行的传感器（***见[下文](#minimallooper-started-sensor)***），但在连接过程中，LL 应用或读取器很可能会创建一个新的私有共享密钥用于通讯。这意味着绑定后，xDrip 不知道新的密钥，将无法与传感器通信。连接正在运行的传感器，风险由您自己承担，最好在传感器使用寿命快结束时尝试。

### 请先下载并安装下面的应用

(Libre2_OOP2)=

- **OOP2** - OOP2 的各个版本可在这里找到：

  （*注意：您需要登录 Google 才能打开此链接。*）

*[oop2.apk](https://drive.google.com/file/d/1106h2s12b3Ev9gKCTU2G75q8h9ChHjcz/view?usp=sharing)* - OOP2_21_09_25 (05d1989) **2025.09.21**（最新版本）

- **xDrip** - **<u>最新版本</u>**（最低版本 2025.09.26）可在这里找到：

[*xDrip.apk*](https://github.com/NightscoutFoundation/xDrip/releases)

(minimallooper-started-sensor)=

### 如果我的传感器已经启动了怎么办？ Can I still get readings in xDrip? 可以！

很多人问过这个方法能否用于已经在运行的传感器，我可以肯定地回答：**可以**，您可以启动一个正在运行的传感器。

1.  **首先**，请确保您已按下文所示完成 xDrip 的配置和设置更改，并已安装和配置 OOP2。

2.  **然后**，转到*第 5 步*，开始之前请**确保**您已强制停止 LL。然后按流程完成所有步骤。

*注意：如果您的 FSL2 传感器不是先用 FSLReader 启动的，您将无法用 FSLReader 读取这个已激活的传感器。如果它是先用 FSLReader 启动的，那么您既可以用读取器**扫描**传感器获取读数，也可以用 LL 和 xDrip 等应用获取读数。*

## 如何使用 LL 和 xDrip 以原生蓝牙模式启动 FSL2 传感器

*注意：如果截图中的某些设置没有用方框特别标出，并且是未勾选（即已禁用）的，请保持它们为禁用状态。截图中显示的所有设置都是一套可以正常工作的配置。 If you want to experiment turning other features on/off after you have a working sensor, you are free to do so at your own risk.*

(minimallooper-step1)=

### 第 1 步：安装和配置应用

**安装并配置 OOP2**，只要打开应用，就能看到它是否正常工作。

![OOP2 应用](../images/minimal00per/OOP2app.png)

**设置**

- *Use service* **on**

- *Use foreground service* **on**

- *Timer Duration* **5 minutes**

  - 如果结果来得不够快，请改为 **1 sec**（下面的截图显示的是这个设置）。

**Version 2：93e5cac-2020.12.08（最新版本）**

![OOP2 设置](../images/minimal00per/OOP2settings.png)

**安装 xDrip**，最低版本：最新发布版。关于 xDrip 安装和设置的更多文档，请看[*这里*](../CompatibleCgms/xDrip.md)。

(minimallooper-step2)=

### 第 2 步：配置 xDrip 设置

**Hardware Data Source**（硬件数据源）：Libre Bluetooth

![xDrip NFC 设置](../images/minimal00per/xdripDS.png)

**NFC Scan features**：*没有提到的设置都应为关闭状态。*

- *Use NFC feature*：**on**
- *Sensor Age or Expiry*：**on**
- *Scan when not in xDrip*：**on**
- *Use Any-tag optimized reading method*：**off**，但如果扫描有困难，请试试 **on**

![xDrip NFC 设置](../images/minimal00per/xdripNFC.png)

- *Starting Bluetooth connection with FSL2 sensor*：**Always connect to libre2 sensors**

![xDrip L2 连接设置](../images/minimal00per/xdripNFCBT.png)

- *Smooth libre 3 data when using xxx method*：保持默认值。传感器噪声大时增大该值，稳定时减小该值。

![xDrip 平滑设置](../images/minimal00per/xdripNFCsmooth.png)

**Less Common Settings -\> Bluetooth Settings**（*这些设置很重要，可能因您的手机和配置而不同*）

- *Turn Bluetooth on*：**on**
- *Trust Auto-Connect*：**on**
- *Use Background Scans*：**on**
- *Always discover services*：**on**

您可以用下面的二维码设置 xDrip。您需要在 xDrip -> Auto Configure 中扫描它（或加载这张图片）。

```{admonition} QR Code
:class: dropdown

![Setup Bluetooth](../images/minimal00per/qr_libre2direct-nocalib.png)
```

![xDrip 蓝牙设置](../images/minimal00per/xdripBT1.png)

![xDrip NFC 设置](../images/minimal00per/xdripBT2.png)

扫描上面的二维码后，如果您使用三星手机（这对很多中国品牌手机也有用），请再扫描下面的另一个二维码，修改设置，让连接更可靠：

- *Trust Auto-Connect*：**off**
- *Use Background Scans*：**off**

```{admonition} QR Code
:class: dropdown

![Setup Bluetooth](../images/minimal00per/qr_libre2direct_samsung.png)
```

![xDrip 蓝牙设置](../images/minimal00per/xdripBT3.png)

**Advanced settings for FSL2**（*可选，但有帮助*）

- *show Raw values in Graph*：**on**

- *show Sensor info in Status*：**on**

![xDrip 蓝牙设置](../images/minimal00per/xdripAS.png)

**Extra Logging Settings**（*工作不正常时用于调试*）

- *Extra tags for logging*：输入以下值

`BgReading:d,jamorham librereceiver:v,LibreOOPAlgorithm:v,jamorham nsemulator:v,DexCollectionService:v`

![xDrip 调试设置](../images/minimal00per/xdripDBG.png)

(minimallooper-OOPsettings)=

**Less Common Settings -\> Other misc options**

> **OOP2 配置的设置**

- *Out of process Libre algorithm*：**OFF**

（*使用 OOP2 时，请务必将此项设为 **OFF**，否则您将收不到读数！*）

![xDrip OOP2 设置](../images/minimal00per/xdripOOP.png)

(minimallooper-step3)=

### 第 3 步：植入传感器

(minimallooper-step4)=

### 第 4 步：打开 LL 应用，并用第一次 NFC 扫描启动传感器

打开 LL 应用，扫描刚植入的传感器，然后关闭 LL 应用，并将其禁用或卸载。**您仍然需要等满 60 分钟，让传感器完成预热，然后才能继续并在 xDrip 中启动传感器**。请不要相信这之前的读数，因为传感器仍在内部校准，数值波动很大。

#### 第 4a 步（可选，使用 FSLReader）：

**用 FSLReader 进行第一次 NFC 扫描，启动 FSL2（不是 2+）传感器**

如果您既想用 **FSLReader**，又想用 LL 应用或 xDrip 读取 FSL2 传感器的数值，那么**您必须先用 FSL 读取器扫描刚植入的 FSL2 传感器。** 传感器预热完成后，您就可以用 LL 应用或 xDrip 扫描获取读数。

*注意：只有在植入传感器后的第一次 NFC 扫描时才需要 LL 应用。它的作用是发送预热初始化信号，之后必须禁用该应用（应用设置-\>强行停止）或将其卸载。您可以使用修改版（Patched）2.3 应用或官方版本，两者都可以。最重要的是，在 xDrip 尝试与传感器开始蓝牙绑定时，不要让 LL 应用运行，因为 LL 应用会扰乱通信，干扰蓝牙重新连接过程。*

*有报告说，只要在 Android 系统设置中关闭 LL 应用的**位置信息权限**，就足以防止它干扰连接。有几位用户报告这样做是成功的。不过我还是**建议禁用或卸载该应用**，如果您想试一试，也可以尝试这种方法。*

(minimallooper-step5)=

### 第 5 步：打开 xDrip，用 NFC 扫描 FSL2 传感器

（*提醒！请确保 LL 已禁用（位置信息已关闭）或已卸载，并且您已等满 60 分钟，让传感器完成预热和内部校准。*）

用 xDrip **NFC 扫描** FSL2 传感器。这会向传感器发送一个信号，打开蓝牙配对，以开始绑定（bonding）过程。 NFC 扫描 FSL 2 传感器时，xDrip 主界面（Overview）底部会短暂出现一条小通知，文字为 **Scanning**；扫描成功后会出现通知 **Scanned OK!**。

![xDrip 扫描](../images/minimal00per/xdripscan1.png)

(minimallooper-step6)=

### 第 6 步：在 xDrip 中启动新传感器

在 **xDrip 主界面（Overview）**上，点击左上角的**汉堡菜单**（三条横线图标）。然后选择 **Start Sensor**。

在 **Start New Sensor** 界面上，点击 **Start Sensor**。会弹出提示 **Did you insert it today?**（您是今天植入的吗？）请点击 **NOT TODAY** 回答。

![xDrip 扫描](../images/minimal00per/xdripstart.png)

![xDrip 扫描](../images/minimal00per/xdripstart2.png)

*注意：如果您不小心点击了 "YES, TODAY"，您需要在 xDrip 主菜单中选择 "stop sensor"，然后重新从第 5 步开始，再选择 "start sensor"。*

(minimallooper-step7)=

### 第 7 步：等待 60 秒，然后再次用 NFC 扫描传感器

A second NFC scan is needed in order to **ADD** the sensor as the Bluetooth device that xDrip will use to retrieve the readings. 完成后，您会看到一条通知 **NEW SENSOR STARTED**。

![xDrip 扫描](../images/minimal00per/xdripscan2.png)

必须等待 60 秒，因为在此过程中，传感器每分钟最多只能扫描一次。如果扫描得太早，xDrip 主界面（Overview）上会显示警告 **Not so quickly, wait 60 seconds**。

![xDrip 扫描](../images/minimal00per/xdripscan3.png)

打开 xDrip 的事件日志，检查传感器是否已与 xDrip 正确配对。

![xDrip 扫描](../images/minimal00per/xdripstream.png)

(minimallooper-step8)=

### 第 8 步：在 3 到 15 分钟内收集数据

在 3 到 15 分钟内，会收集到足够的数据来显示第一个数值。*如果这时您仍然收不到读数，有时重启手机会有帮助。*

如果您使用三星手机（或很多中国品牌手机），并且接收数据有问题，请在 xDrip -> Auto Configure 中扫描下面的二维码。

```{admonition} QR Code
:class: dropdown

![Setup Bluetooth](../images/minimal00per/qr_libre2direct_samsung.png)
```

它会把 xDrip 的蓝牙设置改为：

- *Trust Auto-Connect*：**off**
- *Use Background Scans*：**off**

(minimallooper-step9)=

### 第 9 步：确认传感器已连接并在发送数据

点击 xDrip 主界面（Overview）左上角的汉堡菜单，然后选择 **系统状态**。在 System Status 界面上，当前的 **Bluetooth Device:** 字段会显示 FSL2 的蓝牙名称，格式为 **ABB___XXXXXXXXXXX**，其中 XXX 代表传感器序列号。 The **Connection Status** field displays **Connected** and the **Sensor Start:** field displays the time the sensor was started.

![xDrip 扫描](../images/minimal00per/xdripSSlog.png)

在 **BT Device** 界面（向左滑动）上，您可以查看传感器的更多连接信息，也可以用这个界面排除连接故障。下面列出了各个字段及其用途，帮助您排除连接故障。

*注意：在此窗口中，**<u>不要点击</u>，也不要更改 Bluetooth Pairing 的 <u>Disabled</u> 状态**。这样做会尝试直接配对，配对会失败（Not bonded），您将不得不从第 5 步重新开始整个流程。*

![xDrip 扫描](../images/minimal00per/xdripSSbond.png)

- **Phone Service State:** 手机上一次与传感器建立蓝牙连接的时间（应少于 5 分钟前）
- **Bluetooth Device:** 显示当前连接状态（**Connected** 或 **Disconnected**）
- **Device Mac Address**：这是传感器的硬件 ID
- **Bluetooth Pairing**: This should be **<u>Disabled, tap to enable</u>**. 注意不要点击这里。如果不小心点了，请再点击，直到它恢复为 disabled。
- **Slowest wake up**：可以忽略此项。 xDrip doesn't spend its time waiting for readings: it will start expecting them after a certain time (traditionally 5 minutes). 如果那时没有数据到来，您会看到 "Woke up early"，意思是 xDrip 以为数据已经准备好了，但实际上没有。 Slowest wake up 是正常接收数据之前遇到的最长延迟。
- **Next Wake up**：应显示 5 分钟

![xDrip 扫描](../images/minimal00per/xdripSStat.png)

(minimallooper-notes)=

### 备注

- **在 xDrip 中完成绑定/配对之后再使用 LL 进行 NFC 扫描**：您可以进行 NFC 扫描，但必须先完成 xDrip 的绑定/配对过程。请始终查看 xDrip，看看是否接近 5 分钟的读数时间（例如 4 分钟前）；如果接近 5 分钟，请等新的蓝牙读数到来后，再进行 NFC 扫描。如果您在错误的时间扫描，会干扰 xDrip 的蓝牙过程，导致收不到蓝牙读数，可能需要一段时间才能重新绑定并再次传输，有时传感器的蓝牙连接还可能被 LL “抢走”。不过，在这些蓝牙读数之间进行一次 NFC 扫描，然后马上禁用该应用，我从来没有遇到过问题。我不确定是否每次都需要禁用 LL，但为了安全起见，我都会禁用它。

- **What is going on?** When a Bluetooth connection is made a private shared key is created that is needed to allow communication between the sensor and the calling application/device. 在连接过程中，LL 应用或读取器很可能会创建一个新的私有共享密钥用于通讯。这意味着绑定后，xDrip 不知道新的密钥，将无法与传感器通信。

  - Several users have reported that the LL app can be restarted after successfully starting the sensor and receiving readings in xDrip. 在 LL 应用的 Android 权限中，您只需要关闭**允许使用位置信息**设置。完成之后，您应该就可以同时使用 LL 应用和 xDrip 了。我建议您不要为 NFC 扫描选择默认应用，而是在每次 NFC 扫描时选择用哪个应用读取传感器。另外，请不要忘记：下次更换传感器时，在对新传感器进行初始预热 NFC 扫描后，要强行停止 LL 应用。传感器配置完成并在 xDrip 中收到读数后，您就可以再次打开 LL 应用。

&nbsp;

- **重启手机**：重启后，在禁用或强行停止该应用之后，请记得检查 LL 应用没有在运行。我建议试着重启一次，看看 LL 是否会自动再次启动。您可以在手机的 Android 应用设置中查看 LL 应用的设置。如果它仍然是启用的，请再次禁用 LL 应用；卸载 LL 应用可能是避免这个问题的唯一方法。这是为了防止 LL 意外“抢走”蓝牙绑定。另外，重启后同样需要 3 - 15 分钟才能从传感器获得蓝牙读数，所以请耐心等待。如果您重启手机的时间接近需要血糖读数的时候（例如输注大剂量、进餐等），请提前做好计划。

&nbsp;

- **电池优化设置**：请务必在手机的电池优化设置中排除这些应用

  - xDrip

  - OOP 2

  - LL

  - AAPS

&nbsp;

- **使用飞行模式：** 有些情况下需要打开飞行模式（例如坐飞机时 ;-)，或者夜里睡觉时您不希望靠近头部的手机有 Wi-Fi 或移动网络信号），而打开飞行模式时可能会导致蓝牙通讯出现问题。如果在手机上打开飞行模式，然后再打开蓝牙，血糖读数会丢失。唯一的解决方法是在 xdrip+ -\> 系统状态 -\> 经典状态页面中重启采集器（collector）。重启采集器后，血糖读数又出现了。

 

(minimallooper-advantages)=

### 优点

- **不再需要修改版 LL 应用** 您不再需要修改版的 LL 应用来获取 FSL2 传感器的数值。虽然您可以使用修改版 LL 应用，但官方版本的 LL 应用也能像修改版一样进行第一次 NFC 初始化扫描。就启动传感器的 NFC 初始化扫描而言，两者没有区别。

&nbsp;

- **3rd party NFC scanning device no longer required** 3rd party NFC scanning devices such as (Miaomiao or Blucon) are no longer needed *(but can still be used)* to collect readings as the sensor alone can deliver them now via Bluetooth. 硬件越少，出问题的地方就越少，需要充电的设备也越少，配置也更简单。

&nbsp;

- **当 FSL2 传感器是先用 FSL 读取器启动的时候，您仍然可以用 FSL2 读取器（版本 1 已更新固件，或版本 2）进行 NFC 扫描获取读数。** 在传感器通过蓝牙与 xDrip 绑定后，FSL2 独立读取器仍可用于扫描这个正在使用的传感器以获取读数。

  - You **MUST** start the sensor with the very first NFC scan to initiate sensor warmup **with the FSL Reader FIRST**. 从这时起，其他软件应用也能从现在已激活的传感器获取 NFC 读数。
- 据我了解，FSL2 传感器（只要它没有建立连接，也没有在尝试建立连接）每隔正好 2 分钟就会通过 BLE 广播它的存在（和可用状态）（任何能扫描蓝牙设备的蓝牙设备都能看到）。哪个设备最先响应这个广播，就赢得了这场“比赛”，并且是*唯一*被允许连接和读取传感器的设备，因为在 NFC 扫描连接过程中会创建一个私有共享密钥，用来解密 FSL 2 的通讯。之后，其他没有这个私有共享密钥、可能也在尝试连接的设备就无法使用这个传感器了。看来不管“对手”是谁，FSL 2 读取器总能赢得这场比赛。

&nbsp;

- **最少硬件设备配置** 我的目标一直是让身上佩戴的医疗设备尽量少。 FSL2 与 Omnipod 系统一起使用，实现了这个目标。在我旅行时（无论远近），这一点更加重要，因为需要携带的物品和更换的耗材变少了，这样行李中就有更多空间放其他东西。希望将来会有一种贴片泵，只需要更换储药器，而芯片和电机系统可以做成能保留、可重复使用的部件。这样可以减少浪费，减少更换输注部位时的包装，行李箱中也会有更多空间放其他东西。

&nbsp;

- **更换传感器时不再有一小时的空白** 因为您可以用 LL 应用通过一次初始 NFC 扫描启动另一个传感器，当前的传感器可以同时继续运行，并通过蓝牙发送读数。 20 分钟后您就可以从新传感器获得读数，但最好等待 1 小时，让传感器在内部完成校准。这意味着您可以停止当前的传感器，并启动新传感器（它已在一小时前植入，并用 LL 的 NFC 扫描完成了预热），在 3 到 15 分钟内，您就会得到初始校准和读数。

&nbsp;

(minimallooper-disadvantages)=

### 缺点

- **手机重启：** 因为手机重启后蓝牙过程必须重新开始，您必须先确保手动禁用了 LL 应用（如果您没有卸载它），并耐心等待第一批读数到来（3 到 15 分钟）。这意味着要安排好重启手机的时间，不要在关键时刻重启，例如矫正大剂量、进餐和吃零食的时候。

&nbsp;

- **您不能同时运行 LL 和 xDrip 来获取蓝牙读数**。 LL 总是会试图“抢走”与传感器的蓝牙连接和绑定。如果发生这种情况，在这个传感器剩下的使用期内，您只能使用 LL。所以同时运行这些应用并不总是可行的。正如我下面提到的，您可以启用 LL 应用并进行 NFC 扫描，获取 LL 读数（如果您需要比较，或者想为自己或内分泌科医生的报告获取历史数据），但获取读数后应马上禁用它，并且不要在 xDrip 即将获取蓝牙读数前的一分钟内尝试这样做。我不确定在这种情况下使用 FSL2 读取器会怎样，以后我会测试。
- Several users have reported that the LL app can be restarted after successfully starting the sensor and receiving readings in xDrip. 在 LL 应用的 Android 权限中，您只需要关闭**允许使用位置信息**设置。完成之后，您应该就可以同时使用 LL 应用和 xDrip 了。我建议您不要为 NFC 扫描选择默认应用，而是在每次 NFC 扫描时选择用哪个应用读取传感器。另外，请不要忘记：下次更换传感器时，在对新传感器进行初始预热 NFC 扫描后，要强行停止 LL 应用。传感器配置完成并在 xDrip 中收到读数后，您就可以再次打开 LL 应用。

&nbsp;

- **仍然可以使用第三方 NFC 扫描设备**。是的，我把这一点列为缺点，但我也想指出，如果传感器出了问题，被 LL 控制了，您总是可以退回去，在传感器上放一个 NFC 扫描设备，在 xDrip 中获取读数。 You can also use this device instead of a direct Bluetooth connection if you are more comfortable with a setup consisting of a 3rd party NFC scanning device (Miaomiao, Blucon). 有时某些手机与传感器的原生蓝牙绑定和数据获取配合得不好。您可以把这些设备作为备用，也可以日常使用，无论哪种方式，您仍然有这个选择。
- If you are planning on using the **FSL Reader** as an NFC scanning device to take readings, you MUST start the FSL2 sensor with the **VERY FIRST NFC scan** to warm up the sensor with the **READER FIRST**.

&nbsp;

- **LV 数据不会自动上传** 由于 LL 应用没有持续的蓝牙连接（因为一旦传感器开始主动发送蓝牙读数，LL 就不应与 xDrip 同时运行），所以它不会自动从传感器接收读数。这意味着血糖数据不会自动上传到 LV，因此也不会传到其他装有 LL 的手机。我把这一点列为缺点，因为我知道很多家长依赖这个功能，还有一些人必须使用 LV 向他们的医护人员提供报告。您仍然可以打开 LL 应用，每 8 小时扫描一次，把传感器中补全的数据导入 LL（每天 3 次，至少每 8 小时一次，但要获取全部 24 小时的数据，可能需要扫描更多次），不过这仍然是手动操作。

&nbsp;

(minimallooper-definitions)=

### 术语定义

- **BT** - 蓝牙（Bluetooth）

- **BLE** - 低功耗蓝牙（Bluetooth Low Energy）

- **FSL** - FreeStyle Libre
  - **Libre 1 (FSL1)** - 仅 NFC。传感器的第一个版本

  - **Libre 2 (FSL2)** - Bluetooth and NFC. 传感器的第二个版本。

  - **Libre 3 (FSL3)** - 蓝牙和 NFC。传感器的第三个版本，体积更小。 OOP2 不支持（请参阅 Juggluco）。

- **LL** - LibreLink，用于通过初始 NFC 扫描启动传感器的**应用**

- **LV** - LibreView，用于与您的内分泌医疗团队共享数据的云服务（可以考虑使用 Tidepool 或 Nightscout）

- **MM** - MiaoMiao，一种第三方 NFC 扫描设备的名称和制造商，它通过蓝牙把读数发送给 xDrip。

- **NFC** - Near Field Communication（近场通信），一种实际操作：把手机上的 NFC 感应器靠近传感器，以获取读数。这通常被称为“扫描传感器”、“传感器扫描”或“NFC 扫描”。这个过程完全不使用蓝牙。

- **OOP1** - Out of Process Algorithm version 1（进程外算法第 1 版），一个第三方应用。它接收原始数值（由传感器通过蓝牙或 NFC 扫描发送给 xDrip），然后用一个算法（与传感器芯片上的硬件算法非常相似）处理这些原始数值，并把校准后的血糖值（由 OOP1 算法校准，而不是由 xDrip 自己的校准功能校准）返回给 xDrip，用于显示，或在需要时再用 xDrip 的校准功能（用指血校准）进一步处理。

- **OOP2** - Out of Process Algorithm version 2, the 3rd party app that receives encrypted data delivered from the FSL 2 sensor (by Bluetooth or NFC scan) and then decrypts the encrypted data. 解密后，数据会发送给 xDrip。

 

(minimallooper-troubleshooting)=

### 故障排除

#### 无法用 NFC 扫描传感器

- 请确保在 Android 设置中已打开手机的 NFC 功能。
- NFC 读取器必须兼容 **ISO 15693** 标签。某些 Cubot 手机很难使用。
- Look into your phone documentation to identify the NFC antenna position. 把手机靠近传感器，并停留 10 秒：xDrip 的 NFC 读取比厂家应用或读取器需要更长时间。
- 扫描传感器之前，请尝试关闭 xDrip。
- 请确保没有其他应用想读取传感器（扫描时您可能会看到一个选择不同应用的列表：请选择 xDrip，但不要移动手机）。
- 请尝试 xDrip NFC 设置 *Use faster multi-block reading method* 和 *Use Any-tag optimized reading method* 的所有组合，通常这两个选项都为 **off** 时，NFC 扫描最可靠。

#### 一直停在收集初始读数阶段

*注意：手动校准时，FSL 2 不会被视为可信的数据来源。*

在一切正常工作之前，请将 [OOP2 校准](#minimallooper-OOPsettings)策略设为 "No calibration"。

之后您可以决定是否校准。

![xDrip 扫描](../images/minimal00per/xdripinitial.png)

#### 传感器被识别为 FSL1

![xDrip 扫描](../images/minimal00per/xdripL1.png)

请确保您使用的是最新版本的 xDrip 和 OOP2。

#### 无法连接到传感器

- 确认 OOP1 已禁用（见[这里](#minimallooper-OOPsettings)）

![xDrip 扫描](../images/minimal00per/xdripstreamfail.png)

- 确认 OOP2 没有被手机的省电应用和设置置于休眠状态
- 确认 Google Play 保护机制已关闭，因为它会结束 OOP2
- 您在 System Status 中更改了 Bluetooth Pairing 吗？再点击一下，让它恢复为 **<u>Disabled</u>**

![xDrip 扫描](../images/minimal00per/xdripSSbond.png)

#### 读数丢失

请确保 OOP2 显示的数值不是 0 或 -1，否则可能说明您的传感器出了故障（下面的示例单位为 mmol/L）。

![xDrip 扫描](../images/minimal00per/OOP2values.png)

传感器使用时间没有增加，也可能说明您的传感器有问题。这意味着 xDrip 收到了一个数值，但因为该数值不可接受（传感器错误）而丢弃了它。

![xDrip 扫描](../images/minimal00per/xdripnotadvanced.png)

#### 从头开始重新配对传感器

1. xDrip 菜单 -> Stop sensor（这不会停止 FSL2，只是把 xDrip 的状态改为未启动）
2. xDrip 菜单 -> System status -> Forget device
3. 用 xDrip NFC 扫描传感器。至少等待一分钟
4. xDrip 菜单 -> 启动传感器。至少等待一分钟
5. Scan the sensor with xDrip NFC, a few times, always waiting at least one minute between two scans.
