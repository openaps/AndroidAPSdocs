(bluetoothtroubleshooting-bluetooth-related-issues)=

# 蓝牙相关问题

部分用户遇到了与蓝牙相关的问题，例如 Omnipod DASH 激活失败、Medtrum Nano 连接问题以及其他 Pod 错误。 Many of these issues can be traced to one of the following issues.

Some of these issues likely apply to other Bluetooth Insulin pumps too, the Medtrum Nano has known issues with nearby device permission as well as the Omnipod DASH.

---

(bluetoothtroubleshooting-cannot-start-omnipod-with-android-16)=

## Cannot start Omnipod with Android 16
- Android 16 needs at a minimum **AAPS** version 3.3.2.1 for the Omnipod DASH to work correctly, as this version has fixes added to specifically address known problems introduced in Android 16 for Omnipod.

---

(bluetoothtroubleshooting-bluetooth-battery-optimisation)=

## 蓝牙电池优化

Newer versions of Android have enabled Battery optimisation for the system Bluetooth app. This is known to cause some issues for Bluetooth pumps and CGMs.

If you followed the [Setup Wizard](../SettingUpAaps/SetupWizard.md) and followed the configuration settings in the [Bluetooth Battery Optimisation](#setup-wizard-bluetooth-battery-optimisation) section then this setting should be correct, however if you followed an older version of this guide it's possible you have not changed this setting.

Verify this is correctly configured if you have pump and CGM disconnections.

---

(bluetoothtroubleshooting-apps-using-nearby-device-permission)=

## Apps that use the "Nearby devices" Android permission can cause connection drops and Pod activation problems

Android 通过权限模型让您控制每个应用在手机上能够执行的操作或访问的内容。对于已安装的每个应用，您都可以选择允许或拒绝特定的权限，例如访问设备上的文件、使用蓝牙、扫描附近的设备等。

**AAPS** requires a number of specific permissions to function, one which is required to ensure that Pods work is the "Nearby devices" permission. There are many other applications which also require this permission, the community is finding that a number of applications when they are granted this permission can cause issues with activating new Pods on some devices.

(bluetoothtroubleshooting-apps-using-nearby-device-permission-known-apps)=

### 已知会导致问题的“附近的设备”权限应用：

Apps in this list have been discussed in one or more places in the community as causing problems for Omnipod DASH devices and in some cases Medtrum Nano too.

```{admonition} Updating the list
:class: note
请在 Discord 的 #omnipod-dash 频道联系 @XiTatiON，讨论需要添加到此列表的应用。
```

- **myBMW** MyBMW 曾干扰 Medtrum Nano 和 Omnipod DASH。 The MyBMW app prompts regarding permission for "find nearby devices" only once, if you don't grant it, it still works absolutely OK

- **Amazon Alexa**  Removing "Nearby devices" for Alexa app resolved problem for some people but will break the ability to pair Matter IoT devices

- **MINI app**  Appears the app is based on myBMW app and might mirror its behavior as a result

- **BM2** Solar Battery Monitoring app, used in some camper van and camping solar setups: when the app was running, it prevented activation of a new Pod. Force Stopping the app while activating a new pod is a workaround to the issue. Running the app after that didn't appear to interfere with Dash functionality (On a Pixel 8 Pro running A16).

(bluetoothtroubleshooting-revoke-nearby-device-permission)=

### 如何取消其他应用的“附近的设备”权限：
If you are facing issues activating a new Pod and you are running on the correct supported version of **AAPS** for your version of Android, it may be necessary to revoke the permission for other apps while activating a new Pod.

Follow this procedure to revoke the "Nearby device" permission for all apps except **AAPS**:

```{admonition} Menus and settings
:class: note
本指南中的截图和说明来自 Google Pixel 8 Pro 上的原生 Android 16。 Other manufacturers and devices will likely not exactly match these menus and settings descriptions, adjust the steps to suit the device you have and if you are stuck see [Where to get help for dash](#omnipod-dash-where-to-get-help-for-dash) section on how to reach out to the community for support.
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

1. If required Reference the **"How to revoke 'Nearby device' permissions for other apps"** section on how to get to the app privacy settings, then once in the **Nearby device** configuration proceed to 2.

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

5. Follow the guidance in **"How to revoke 'Nearby device' permissions for other apps"** in reverse to re-enable permissions for each app.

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
