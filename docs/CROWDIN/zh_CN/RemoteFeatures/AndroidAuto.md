# Android Auto

**AAPS**能够将您当前状态的信息作为消息直接发送到汽车中的Android Auto显示屏上。

## 要求

**AAPS** 使用 Android Auto 的一项功能，该功能可以把手机上应用的消息转发到汽车音响系统的显示屏上。

这意味着：

* Android 必须允许 **AAPS** 显示通知，并且
* 由于**AAPS**是非官方应用程序，因此请允许Android Auto使用“未知来源”。

![AAPS CGM数据在Android Auto上](../images/android_auto_01.png)

(androidauto-check-that-aaps-can-show-notifications)=

## 检查 AAPS 能否显示通知

**AAPS** 始终会显示一条状态通知，内容包括您当前的血糖、IOB 和 COB。 Android Auto 在汽车中显示的就是这条通知。在 **AAPS** 中不需要打开任何开关，但 Android 必须允许 **AAPS** 显示通知。

在您的手机上，打开**设置** > **应用** > **AAPS** > **通知**，确保**所有“AAPS”通知**已打开。

![已打开“所有 AAPS 通知”](../images/android_auto_notifications_all.png)

向下滚动，确保**持续状态**已打开：这是状态通知所用的通知类别。

![已打开“持续状态”通知类别](../images/android_auto_ongoing_channel.png)

在走向汽车之前，请现在就检查您能在手机上看到 **AAPS** 的状态通知！

![手机上的 AAPS 通知](../images/android_auto_04.png)

(androidauto-allow-the-use-of-unknown-sources-with-android-auto)=

## 允许Android Auto使用“未知来源”

由于**AAPS**不是Android Auto的官方应用程序，因此必须在Android Auto中为“未知来源”激活通知。我们将通过开发者模式向您展示如何操作。

走到您的汽车旁，把手机连接到汽车的音响系统。

您现在应该会看到一个与此屏幕类似的屏幕。

![启用开发者模式](../images/android_auto_05.png)

点击**setting**（设置）图标开始配置。

向下滚动到页面底部，并选择**在手机上查看更多**。

![启用开发者模式](../images/android_auto_06.png)

现在，我们将在手机上激活开发者模式。

第一个屏幕如下所示。向下滚动到页面底部。

![启用开发者模式](../images/android_auto_07.png)

在那里，您会看到列出的Android Auto版本。连续点击Android Auto版本10次（按字面意思理解，十次）。通过此隐藏组合，您现在已启用开发者模式。

![启用开发者模式](../images/android_auto_08.png)

在模态对话框“Allow development settings?”（允许开发设置？）中，确认您要启用开发者模式。 

![启用开发者模式](../images/android_auto_09.png)

在**developer settings**（开发者设置）中启用“Unknown sources”（未知来源）。

![启用开发者模式](../images/android_auto_10.png)

现在，如果您想退出开发者模式，可以点击右上角的三个点菜单进行操作。

## 在汽车中显示通知

在汽车中的Android Auto上，点击右下角的**number icon**（数字图标）。

![数字图标 - Android Auto在汽车中](../images/android_auto_11.png)

您的CGM数据将如下所示显示：

![AAPS CGM数据在Android Auto上](../images/android_auto_01.png)

(android-auto-troubleshooting)=

## 故障排除:

* 如果您看不到通知，请检查您是否已在 Android 中[允许 AAPS 显示通知](#androidauto-check-that-aaps-can-show-notifications)，以及 [Android Auto 是否有访问通知的权限](#androidauto-allow-the-use-of-unknown-sources-with-android-auto)。