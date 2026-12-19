# Jelly

## Jelly Star Mini

**功能**

* Android 13
* 8 GB RAM

**优点**

* 真的很小。
* 即使您告诉别人，他们也可能不把它当作一部普通的智能手机，在通常不允许使用手机的场合，更容易把它作为例外接受。

**缺点**

* 只推荐有经验的闭环用户使用。有些设置不容易辨认：您需要根据在大屏 Android AAPS 手机上的经验，知道各项内容在哪里、如何操作。有些 AAPS 按钮很小，很难点中：需要准确地点击，手指粗的话不好操作。
* 只能用作 LooperPhone。最好口袋里还有一部普通的智能手机。 

### 电池寿命优化

Jelly 自带很强的优化功能，必须为 AAPS（以及 BYODA、xDrip、OOP2、Juggluco 等其他 DIY 应用）**停用**这些功能。

![](../images/Jelly_Settings1.png)

你可以启用智能辅助，但**必须为 DIY 应用程序禁用它**。

![](../images/Jelly_Settings2.png)

你可以为 Libre 传感器启用 NFC。

![](../images/Jelly_Settings3.png)

### 电池寿命优化

为了避免干扰 **AAPS**，应为 **AAPS**（以及 BYODA、xDrip、OOP2、Juggluco 等其他 **DIY 应用**）把 Jelly Star 的“电池用量”设为“无限制”，从而停用电池优化。

![Jelly_BatterY_1ACA756A-2EC4-4623-B8C4-2CEB9D230A93](../images/JellyStarMini1.jpg)

### Google Play Protect & App blocker

Remember to disable both Google’s ‘Play Protect’ (usually located under your profile for Google Play) and ‘app blocker’ located under settings.

These can features can interfere with the performance of both **AAPS** and **CGM** apks.

### Wear apk 的远程连接

对于某些智能手表（例如 Samsung Galaxy），必须在 Galaxy Wearable 应用的“高级功能”中**打开**“远程连接”，才能通过 Wi-Fi 远程使用 Jelly、**Wear.apk** 和 **AAPS**。

![Galaxy Wearable，高级功能，远程连接已打开](../images/wearos/galaxy_wearable_remote_connection.png)