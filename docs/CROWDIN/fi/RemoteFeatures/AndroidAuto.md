# Android Auto

**AAPS** is capable of sending you information about your current status as a message, directly into Android Auto in your car.

## Requirements

**AAPS** uses a feature of Android Auto which allows messages from apps on the mobile to be routed to the display of the car audio system.

That means that:

* Android must allow **AAPS** to show notifications and
* As **AAPS** is an unofficial App, allow the use of "unknown sources" with Android Auto.

![AAPS CGM data on Android Auto](../images/android_auto_01.png)

(androidauto-check-that-aaps-can-show-notifications)=

## Check that AAPS can show notifications

**AAPS** always shows a status notification with your current glucose, IOB and COB. This is the notification that Android Auto displays in the car. There is nothing to switch on in **AAPS**, but Android must allow **AAPS** to show notifications.

Avaa puhelimessasi **Asetukset** > **Sovellukset** > **AAPS** > **Ilmoitukset** ja varmista, että **Kaikki AAPS-ilmoitukset** on päällä.

![All AAPS notifications switched on](../images/android_auto_notifications_all.png)

Vieritä alas ja varmista, että **Jatkuva tila** on päällä: tämä on tilailmoituksen kanava.

![Ongoing status notification channel switched on](../images/android_auto_ongoing_channel.png)

Please check now that you see the **AAPS** status notification on the phone before you walk to your car!

![AAPS notification on the phone](../images/android_auto_04.png)

(androidauto-allow-the-use-of-unknown-sources-with-android-auto)=

## Allow the use of "unknown sources" with Android Auto.

As **AAPS** is not an official Android Auto app, notifications have to be activated for "unknown sources" in Android Auto. This is done through the use of the developer mode which we will show you here.

Go to your car and connect your mobile with the car's audio system.

You should now see a screen similar to this screen.

![Enable developer mode](../images/android_auto_05.png)

Press on the **setting** icon to start the configuration.

Scroll down to the end of the page and select **see more in the phone**.

![Enable developer mode](../images/android_auto_06.png)

Now on the mobile we will activate the developer mode.

The first screen looks like this. Scroll down to the end of the page.

![Enable developer mode](../images/android_auto_07.png)

There you see the version of Android Auto listed. Tap 10 times (in word ten) on the version of Android Auto. With this hidden combination you have now enabled developer mode.

![Enable developer mode](../images/android_auto_08.png)

Confirm that you want to enable the developer mode in the modal dialog "Allow development settings?".

![Enable developer mode](../images/android_auto_09.png)

In the **developer settings** enable the "Unknown sources".

![Enable developer mode](../images/android_auto_10.png)

Now you can quit developer mode if you want. Tap three dots menu on the top right to do so.

## Show notifications in car

Tap the **number icon** on the lower right side in Android Auto in your car.

![number icon - Android Auto in car](../images/android_auto_11.png)

Your CGM data will be shown as follows:

![AAPS CGM data on Android Auto](../images/android_auto_01.png)

(android-auto-troubleshooting)=

## Troubleshooting:

* If you don't see the notification, check if you [allowed AAPS to show notifications](#androidauto-check-that-aaps-can-show-notifications) in Android and if [Android Auto has access rights to notifications](#androidauto-allow-the-use-of-unknown-sources-with-android-auto).