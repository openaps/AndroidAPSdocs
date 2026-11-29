(bluetoothtroubleshooting-bluetooth-related-issues)=

# 蓝牙相关问题

部分用户遇到了与蓝牙相关的问题，例如 Omnipod DASH 激活失败、Medtrum Nano 连接问题以及其他 Pod 错误。 Many of these issues can be traced to one of the following issues.

Some of these issues likely apply to other Bluetooth Insulin pumps too, the Medtrum Nano has known issues with nearby device permission as well as the Omnipod DASH.

---

(bluetoothtroubleshooting-cannot-start-omnipod-with-android-16)=

## Cannot start Omnipod with Android 16
- Android 16 上的 Omnipod DASH 至少需要 **AAPS** 3.3.2.1 版本才能正常工作，因为该版本专门修复了 Android 16 给 Omnipod 带来的已知问题。

---

(bluetoothtroubleshooting-bluetooth-battery-optimisation)=

## 蓝牙电池优化

较新的 Android 版本为系统蓝牙应用启用了电池优化。 This is known to cause some issues for Bluetooth pumps and CGMs.

如果您按照[设置向导](../SettingUpAaps/SetupWizard.md)操作，并按照[蓝牙电池优化](#setup-wizard-bluetooth-battery-optimisation)部分中的配置进行了设置，那么此设置应该是正确的；但如果您是按照本指南的旧版本操作的，可能还没有更改此设置。

如果您的泵和 CGM 出现断开连接，请检查此设置是否正确。

---

(bluetoothtroubleshooting-apps-using-nearby-device-permission)=

## Apps that use the "Nearby devices" Android permission can cause connection drops and Pod activation problems

Android 通过权限模型让您控制每个应用在手机上能够执行的操作或访问的内容。对于已安装的每个应用，您都可以选择允许或拒绝特定的权限，例如访问设备上的文件、使用蓝牙、扫描附近的设备等。

**AAPS** 需要一些特定的权限才能工作，其中保证 Pod 正常工作所必需的一个权限是“附近的设备”权限。 There are many other applications which also require this permission, the community is finding that a number of applications when they are granted this permission can cause issues with activating new Pods on some devices.

(bluetoothtroubleshooting-apps-using-nearby-device-permission-known-apps)=

### 已知会导致问题的“附近的设备”权限应用：

Apps in this list have been discussed in one or more places in the community as causing problems for Omnipod DASH devices and in some cases Medtrum Nano too.

```{admonition} Updating the list
:class: note
请在 Discord 的 #omnipod-dash 频道联系 @XiTatiON，讨论需要添加到此列表的应用。
```

- **myBMW** MyBMW 曾干扰 Medtrum Nano 和 Omnipod DASH。 The MyBMW app prompts regarding permission for "find nearby devices" only once, if you don't grant it, it still works absolutely OK

- **Amazon Alexa**  对一些人来说，取消 Alexa 应用的“附近的设备”权限解决了问题，但这样会无法配对 Matter 智能家居（IoT）设备

- **MINI app**  该应用似乎基于 myBMW 应用，因此可能有相同的行为

- **BM2** 太阳能电池监控应用，用于一些露营车和露营太阳能设备：当该应用运行时，它阻止了新 Pod 的激活。在激活新 Pod 时强制停止该应用，可以绕过这个问题。 Running the app after that didn't appear to interfere with Dash functionality (On a Pixel 8 Pro running A16).

(bluetoothtroubleshooting-revoke-nearby-device-permission)=

### 如何取消其他应用的“附近的设备”权限：
如果您在激活新 Pod 时遇到问题，并且您使用的 **AAPS** 版本正确支持您的 Android 版本，那么在激活新 Pod 时，可能需要取消其他应用的此权限。

请按照以下步骤，取消除 **AAPS** 之外所有应用的“附近的设备”权限：

```{admonition} Menus and settings
:class: note
本指南中的截图和说明来自 Google Pixel 8 Pro 上的原生 Android 16。其他制造商和设备的菜单和设置可能与这些描述不完全一致，请根据您的设备调整步骤；如果遇到困难，请参阅[在哪里获取 Dash 帮助](#omnipod-dash-where-to-get-help-for-dash)部分，了解如何向社区寻求支持。
```

1. Open Android settings on your phone, scroll down and press on **Security and privacy (1)**.

    ![android_settings_sec_priv](../images/android_16/android_settings_sec_priv.png)

2. Scroll down and press on **Privacy controls (1)**.

   ![android_sec_priv](../images/android_16/android_sec_priv.png)

3. Press on **Permission manager (1)**.

   ![android_priv_control](../images/android_16/android_priv_control.png)

3. Scroll down and press on **Nearby devices (1)**.

   ![android_perm_man_nearby_dev](../images/android_16/android_perm_man_nearby_dev.png)

4. 浏览应用列表，点击您要取消“**附近的设备**”权限的应用。

   In this guide **Android Auto (1)** is the app we will revoke the permission on.

   To avoid bricking more pods we advise everyone initially to revoke the permission on all apps except **AAPS**.

```{admonition} Which app to select?
:class: tip
如果不确定是哪个应用导致了问题，可以把它们全部禁用（记得也要查看已知问题应用列表，并从这些应用开始）；如果您在此过程中可以承受损坏几个 Pod，可以在每次激活新 Pod 之前，只为一个新的应用重新启用此权限，直到最终确定是哪个应用导致了您的 Pod 问题。如果您确实发现了新的问题应用，请在 Discord 的 #omnipod-dash 频道告诉我们。
```

   ![android_nearby_dev](../images/android_16/android_nearby_dev.png)

5. To revoke the permission Press on **Don't allow (1)**, then Press on **Don't allow anyway (2)**. 如果操作正确，您应该会看到 **不允许 (3)** 被选中。现在您可以按 **返回箭头 (4)** 回到 **附近的设备** 菜单，并根据需要更改其他应用的此项设置。

   ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dev.png) ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow_anyway.png)  ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow.png)

(bluetoothtroubleshooting-re-enable-nearby-device-permission)=

### 如何重新启用系统应用和其他应用的“附近的设备”权限：

1. 如有需要，请参考**“如何取消其他应用的‘附近的设备’权限”**部分，了解如何进入应用的隐私设置；进入 **附近的设备** 设置后，继续第 2 步。

2. 浏览应用列表，点击您要允许“**附近的设备**”权限的应用。

   In this guide **Android Auto (1)** is the app we will allow the permission on.

   您会注意到，取消权限后，**Android Auto (1)** 不在应用列表中了。这是因为 **Android Auto** 应用是一个**系统应用**，而系统应用默认是隐藏的。

   ![android_auto_nearby_dev_missing](../images/android_16/android_auto_nearby_dev_missing.png)

3. 要显示隐藏的系统应用，请点击右上角的**三点菜单（⋮）(1)**，然后点击**“显示系统应用”(2)**。现在您应该能在列表中看到隐藏的系统应用 **Android Auto (3)**。

```{admonition} Find your app
:class: tip
如果某个应用已被取消权限，您需要向下滚动，直到在列表靠下的位置看到已取消权限的应用列表。
```

   ![android_auto_nearby_dev_missing_hamburger](../images/android_16/android_auto_nearby_dev_missing_hamburger.png) ![android_auto_nearby_show_system](../images/android_16/android_auto_nearby_show_system.png) ![android_nearby_dev_system](../images/android_16/android_nearby_dev_system.png)

5. 按照**“如何取消其他应用的‘附近的设备’权限”**中的说明反向操作，为每个应用重新启用权限。

---

(bluetoothtroubleshooting-android-15-bluetooth-connection-problems)=

## Android 15 Frequent Bluetooth connection problems

升级安卓系统或更换新手机后，**AAPS**经常丢失与泵的蓝牙连接。重启手机后问题会暂时消失。如果您使用 **Omnipod DASH**，并且手机运行 Android 15，打开 **蓝牙配对** 设置可能有助于提高蓝牙连接的稳定性。打开方法：

```{admonition} Android 16
:class: warning
只在 Android 15 上打开 **蓝牙配对**，并且只在遇到连接问题时才打开。不要在 Android 16 上打开配对（bonding）。
```

1. 打开 [Dash 设置](#omnipod-dash-settings)：通过 **管理** > **胰岛素泵** 打开 DASH 泵界面，然后点击右上角的 **设置**（齿轮）图标。

   ![DASH 泵界面](../images/v4/Pumps/dash_pump_screen.png)

2. 打开 **高级设置** 部分，并打开 **蓝牙配对**。

   ![高级设置部分中的蓝牙配对](../images/v4/Pumps/dash_settings_advanced.png)

3. 如果手机显示配对请求，请接受。

4. 重启您的手机。
