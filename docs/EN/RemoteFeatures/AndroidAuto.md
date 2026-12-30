# Android Auto

**AAPS** is capable of sending you information about your current status as a message, directly into Android Auto in your car.


## Requirements

**AAPS** uses a feature of Android Auto which allows messages from apps on the mobile to be routed to the display of the car audio system.

That means that:

* Android must allow **AAPS** to show notifications and
* As **AAPS** is an unofficial App, allow the use of "unknown sources" with Android Auto.

![AAPS and AAPSClient messages on Android Auto](../images/android_auto_01.png)

(androidauto-what-the-car-shows)=

## What the car shows

The message of **AAPS** has two lines:

* **First line**: the glucose value with the trend arrow and the delta, then the basal rate. While a temporary basal runs, it shows the temporary basal.
* **Second line**: IOB, COB, your target and the name of the active profile.

Android Auto adds the age of the message itself, for example **Now**. Where it puts the age depends on the version of Android Auto.

While a temporary target runs, the second line shows the temporary target with the time left in brackets. A temporary target without an end shows no time.

![Android Auto with a temporary target: 6.6 (3h 18') on the second line](../images/android_auto_temp_target.png)

The large icon tells which app sent the message. **AAPSClient** on the same phone sends its own message with its own icon, as in the pictures.

**Pop-ups.** Android Auto shows a pop-up for each new message. **AAPS** waits until the loop is quiet for 10 seconds before it sends a message, so you usually get one pop-up for each new reading. It sends no message while the glucose, the basal rate, IOB, COB and the profile are the same as in the last message.

**Play aloud**, **Reply** and the bell are buttons that Android Auto adds to each message. **AAPS** does nothing with a reply.

(androidauto-check-that-aaps-can-show-notifications)=

## Check that AAPS can show notifications

**AAPS** always shows a status notification with your current glucose, delta, basal rate, IOB, COB and the name of the profile. This is the notification that Android Auto displays in the car, where it also has your target. There is nothing to switch on in **AAPS**, but Android must allow **AAPS** to show notifications.

On your phone, open **Settings** > **Apps** > **AAPS** > **Notifications** and make sure **All AAPS notifications** is on.

![All AAPS notifications switched on](../images/android_auto_notifications_all.png)

Scroll down and make sure **Ongoing status** is on: this is the channel of the status notification.

![Ongoing status notification channel switched on](../images/android_auto_ongoing_channel.png)

Please check now that you see the **AAPS** status notification on the phone before you walk to your car!

![AAPS status notification on the phone](../images/android_auto_04.png)

How the notification looks depends on the phone and on the Android version. The picture is from Android 17. A Samsung phone shows the name of the profile on the first row, after the basal rate.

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

The first screen looks like this.
Scroll down to the end of the page.

![Enable developer mode](../images/android_auto_07.png)

There you see the version of Android Auto listed.
Tap 10 times (in word ten) on the version of Android Auto.
With this hidden combination you have now enabled developer mode.

![Enable developer mode](../images/android_auto_08.png)

Confirm that you want to enable the developer mode in the modal dialog "Allow development settings?".

![Enable developer mode](../images/android_auto_09.png)

In the **developer settings** enable the "Unknown sources".

![Enable developer mode](../images/android_auto_10.png)

Now you can quit developer mode if you want. Tap three dots menu on the top right to do so.

## Show notifications in car

Tap the **number icon** on the lower right side in Android Auto in your car.

![number icon - Android Auto in car](../images/android_auto_11.png)

Your CGM data will be shown as follows. For what each line means, see [What the car shows](#androidauto-what-the-car-shows).

![AAPS and AAPSClient messages on Android Auto](../images/android_auto_01.png)

(android-auto-troubleshooting)=

## Troubleshooting:
* If you don't see the notification, check if you [allowed AAPS to show notifications](#androidauto-check-that-aaps-can-show-notifications) in Android and if [Android Auto has access rights to notifications](#androidauto-allow-the-use-of-unknown-sources-with-android-auto).
* A new reading gives no pop-up when the values did not change since the last message. This is normal, see [What the car shows](#androidauto-what-the-car-shows).
