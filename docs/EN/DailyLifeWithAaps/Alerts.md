(alerts)=
# Alerts and alarms

{added}`4.1`

**AAPS** tells you when something needs your attention: your glucose is low or high, the pump has a problem, a command did not work, or it is time to eat. This page explains what rings and why, how to answer an alarm, and how to choose what each alert does on your phone.

All the settings are in one place: tap the gear icon, then **Alerts**. This section was called "Local alerts" in earlier versions.

```{contents} Table of contents
:depth: 2
:local: true
```

---

(alerts-what-rings)=
## What rings and why

(alerts-levels)=
### Three levels: alarm, warning, info

Every alert has one of three levels. The level decides how hard **AAPS** tries to get your attention.

| Level | What happens |
|---|---|
| **Alarm** | The alarm sound plays **until you answer it**. The alarm screen opens. A card is added to the notification list. The alarm also rings on your watch, if you have one. |
| **Warning** | **One sound**, an Android notification and a card in the notification list. |
| **Info** | Only a card in the notification list. Never a sound. |

The notification list is the one you open from the notification bubble on the main screen: see [Notifications](#aaps-screens-notifications).

(alerts-where-from)=
### Where alerts come from

| Part | Examples |
|---|---|
| **Pump** | The alerts of your pump (occlusion, empty reservoir, low battery...) and the problems **AAPS** had with the pump: **Bolus failed**, **Command failed**, **Profile not set in the pump**, **Pump unreachable**, **Pump driver not responding**, **Zero basal not set**. |
| **CGM** | Problems of a sensor that **AAPS** reads itself: sensor failed or expired, battery, calibration. |
| **BG alarms** | The glucose alarms of **AAPS**: **Urgent low**, **Low**, **High**, **Persistent high**, **Falling fast**, **Rising fast**, **Predicted low** and **Missed BG readings**. See [BG alarms](#alerts-bg-alarms). |
| **AAPS** | **Time to eat**, **Automation alarm**, **Carbs not saved**, **Carbs required** and **Nightscout announcement**. |

These are the same four parts you see in the alert settings.

(alerts-always-ring)=
### Alerts that always ring, for safety

Some alerts are **protected**. You cannot set them to silent and you cannot turn them off. In the settings they are greyed and marked **Always rings, for safety**.

Protected alerts are:

- **Urgent low** (when it exists on your setup, see [below](#alerts-urgent-low)). It also rings when the phone is in Do Not Disturb, and it is never paused.
- The **Critical** group of the pump: insulin delivery has stopped or is not safe. For example an occlusion, an empty reservoir, a pod or patch that stopped, **Bolus failed**, **Insulin change not written to the pump**, **Zero basal not set**.
- The **Critical** group of the CGM.
- **Pump driver alarm**: the alarms of a pump driver that does not sort its alarms yet.

When a protected alert rings, you can still silence it, but only for 15 or 30 minutes.

(alerts-bg-alarms)=
## BG alarms

**AAPS** has its own glucose alarms. They work with every BG source, on the master phone and on every **AAPSClient** phone. The alarms use the same glucose values that you see on the main screen.

```{admonition} Another app may ring too
:class: note

If your CGM app or another app already rings for lows and highs, you may get two alarms for the same event. Decide which app should ring, and turn the other one off: see [Two apps ring for the same thing](#alerts-two-apps-ring).
```

To open the BG alarms: gear icon > **Alerts** > **Alert kinds** > **BG alarms**.

The screen has one card for each of: **Urgent low**, **Lows**, **Highs** and **Missed BG readings**. Each card has two parts:

- **Rules, the same on every phone**: when the alarm rings.
- **On this phone**: how this phone rings it. See [Choose how each alert rings on this phone](#alerts-alert-kinds).

(alerts-urgent-low)=
### Urgent low

**Urgent low** rings when your glucose goes below its threshold. The threshold is 54 mg/dl (3.0 mmol/l) by default. You can set it between 40 and 80 mg/dl (2.2 to 4.4 mmol/l).

It is always an alarm, all day. It is protected: you cannot turn it off, set it to silent or pause it, and it rings also in Do Not Disturb.

**Urgent low exists only when AAPS reads the sensor itself**, with a BG source that connects directly to the sensor or transmitter. With any other BG source (another app sends the readings to **AAPS**), there is no **Urgent low** card and no urgent low alarm: the other app can ring for the same low. Your own low rules still work, with every BG source.

An **AAPSClient** phone does what its master does: it has **Urgent low** when the master reads the sensor itself.

(alerts-bg-rules)=
### Low and high rules

In the **Lows** and **Highs** cards you keep a list of rules. Tap **Add rule** to make a new one, tap a rule to change it, and use its checkbox to turn it on or off.

| Rule | In card | Rings when |
|---|---|---|
| **Low** | Lows | glucose is below the threshold. It rings at the first reading below it. |
| **Falling fast** | Lows | glucose falls faster than the rate you set. |
| **Predicted low** | Lows | the loop predicts that glucose goes below the threshold within the time you set (5 to 120 minutes), before glucose is low. It needs a running loop. A client uses the prediction of the master. |
| **High** | Highs | glucose is above the threshold. It rings at the first reading above it. |
| **Persistent high** | Highs | glucose stays above the threshold for the time you set (15 to 240 minutes) and does not come down. It rings only when the readings came regularly. |
| **Rising fast** | Highs | glucose rises faster than the rate you set. |

For each rule you choose:

- the **Threshold**: 40 to 180 mg/dl (2.2 to 10.0 mmol/l) for a low, 100 to 400 mg/dl (5.6 to 22.2 mmol/l) for a high. For falling and rising fast it is a **Rate** per minute.
- the level: **Warning: one sound** or **Alarm: rings until answered**.
- the time of day: **All day**, or from one time to another. The time can go across midnight, for example for a night rule.

The **Test** button in the rule plays the rule as it will sound.

A low or high alarm ends by itself when your glucose is back in range: the sound stops, the alarm screen closes and the card goes away.

**The default rules.** A phone that never had rules starts with three:

- **Low** below 70 mg/dl (3.9 mmol/l), as an alarm.
- **High** above 250 mg/dl (13.9 mmol/l), as a warning.
- **Predicted low** below 70 mg/dl (3.9 mmol/l) within 20 minutes, as a warning.

**Reset rules to default**, at the bottom of the screen, replaces all your rules with these three, on every phone. If you delete all the rules of a card, it says **No rule yet: nothing rings.**

(alerts-missed-readings)=
### Missed BG readings

**Missed BG readings** rings when no glucose reading has arrived for the time you set (30 minutes by default, 15 minutes at least). It is an alarm.

It is **Off** by default. To use it, set it to **Ring** in its card. If you had turned on "Alert if no BG data is received" in an earlier version, it is already set to **Ring**.

(alerts-one-bg-alarm)=
### One BG alarm at a time

A fall can match several rules at once: low, falling fast and predicted low. **AAPS** makes one alarm of them:

- Its name is the most serious one. The order is: urgent low, low, predicted low, falling fast, persistent high, high, rising fast. A rule set as an alarm comes before a rule set as a warning.
- Its text shows your glucose now and the other rules that match, for example "BG 3.6 mmol/l. Also: Falling fast".
- One answer is for all of it.

After you have answered, the alarm rings again when the time of your answer is over and the problem is still there. It also rings again earlier when it gets worse (for example a low becomes an urgent low) or when your glucose goes to the other side of your range.

**Missed BG readings** is an alarm of its own.

(alerts-answering)=
## Answer an alarm

(alerts-alarm-screen)=
### The alarm screen

An alarm opens the alarm screen. It shows the name of the alarm, its text and the buttons to answer it.

| Button | What it does |
|---|---|
| **Silence this phone for** 15 min, 30 min, 1 h | One tap stops the sound **on this phone** for that time and closes the screen. The card stays in the notification list and says **Silenced until** with the time. If the problem is still there after that time, the alarm rings again. A protected alert offers only 15 min and 30 min. |
| **Dismiss** | The alarm is answered and its card goes away. For a BG alarm, **Dismiss** also stops the alarm **on every paired phone**, and the button then says **Dismiss on every phone**: see [Master and clients](#alerts-master-and-clients). If your glucose is still out of range later, the alarm rings again (after 15 minutes for an urgent low, 30 minutes for a low, 1 hour for a high). |
| **Pause all BG alarms for 1 h** | Only on a BG alarm. See [Pause the BG alarms](#alerts-pausing). |
| A button of the alert itself | Some pump alerts have their own button, for the action that solves the problem. |

What you see depends on the alarm:

- A **BG alarm** has **Dismiss** (or **Dismiss on every phone**), the **Silence this phone for** buttons and **Pause all BG alarms for 1 h**.
- A **pump or CGM fault that lasts** has no **Dismiss**. Silence it, or solve the problem: the alarm ends when the fault ends.
- A **one-time alarm** (for example **Bolus failed** or an **Automation alarm**) has **Dismiss** and a silence of 5 minutes.

If several alarms ring at the same time, an urgent low keeps the sound until you answer it. When you answer one alarm, the screen of the next one opens.

(alerts-notification)=
### The Android notification

While **AAPS** is not on the screen, or the phone is locked, the alarm is shown as an Android notification with its own buttons, for example **Dismiss** and **15 min silence**. They do the same as on the alarm screen.

If you swipe the notification away, the alarm is silenced on this phone for its usual time: 15 minutes for an urgent low, 30 minutes for the lows and missed readings, 1 hour for the highs.

A warning has no alarm screen. It plays its sound once and shows a notification with the same kind of buttons.

(alerts-notification-list)=
### The notification list

Each alert also has a card in the [notification list](#aaps-screens-notifications) of the main screen. Tap the card of an alarm to open its alarm screen, or press **Dismiss** on the card.

The notification bubble takes the color of the most urgent card that is not silenced.

(alerts-pausing)=
### Pause the BG alarms

A pause is useful before sport or a meal, when you know that your glucose will go out of range and you are watching it.

- To pause before anything rings: gear icon > **Alerts** > **Alert kinds** > **BG alarms**, then **Pause all BG alarms** at the bottom. Choose 30 minutes, 1 hour, 2 hours or 4 hours.
- From a ringing BG alarm: **Pause all BG alarms for 1 h**.

While paused, the BG alarms come as a card with no sound. If one is still on when the pause ends, it rings then.

A pause is for **this phone only**. **Urgent low is never paused.**

While a pause lasts, the settings and the notification list show **BG alarms paused until** with the time. Tap **Resume** to end the pause now.

(alerts-alert-kinds)=
## Choose how each alert rings on this phone

Gear icon > **Alerts** > **Alert kinds**.

The screen starts with a table that shows what each choice does for an alarm, a warning and an info. Below it are the four parts: **Pump**, **CGM**, **BG alarms** and **AAPS**. Tap a part to open it. Each part says how many of its settings are silent or off on this phone.

These choices are **for this phone only**. They are not sent to the other phones.

(alerts-choices)=
### Ring, Vibrate, Silent or Off

| Choice | Alarm | Warning |
|---|---|---|
| **Ring** | Rings until answered | One sound |
| **Vibrate** | Vibrates until answered | Vibrates once |
| **Silent** | A card | A card |
| **Off** | Not shown | Not shown |

- **Vibrate** works like **Ring**, with the alarm screen, but the phone and the watch make no sound.
- **Silent** shows only the card: no sound, no alarm screen, nothing on the watch.
- **Off** shows nothing. The alert is still written in the history.
- An info alert has only **Show** or **Off**.

In **Pump** and **CGM**, the alerts are sorted in three groups, and you choose once for the whole group:

- **Critical**: insulin or glucose is affected now, or soon unless you act. Always rings, for safety.
- **Needs action**: reminders and things to check.
- **Info**: for information only, never with sound.

Tap **Its alerts** in a group to see the alerts it holds and the level of each one.

In **BG alarms**, you choose for **Lows**, for **Highs** and for **Missed BG readings**.

```{admonition} Think before you set an alert to Silent or Off
:class: warning

A silent alert stays silent also when the problem is real and lasts. For example, if you set **Needs action** of the pump to **Silent**, **Pump unreachable** and **Command failed** no longer ring on this phone.
```

So that you do not forget a choice, the notification list shows a line **Alert kinds silent or off on this phone** with their number.

(alerts-sound)=
### The sound

Under **Sound** you choose what the alert plays on this phone:

- **Its own sound**: the sound the alert has by default.
- One of the sounds of **AAPS**: **Standard alarm**, **Bolus error**, **General error**, **Urgent alarm**, **Time to eat**.
- **Sound of the phone…**: any ringtone, notification sound or alarm of your phone.

**Test** plays the sound for a few seconds, as the alarm will ring. The test of an alarm also shows a notification on the phone and the alarm on your watch, with the text *This is a test. It stops in a few seconds.* So you can check that the alarm reaches your watch. An answer on the watch ends the test at once. **Test** does not play while a real alarm is ringing.

If the sound of the phone that you chose cannot be played (for example the file was deleted), **AAPS** plays the alert's own sound instead.

(alerts-exceptions)=
### Exceptions

You can set one alert differently from its group. In the card of the group, tap **Add exception**, pick the alert and choose **Ring**, **Vibrate**, **Silent** or **Off** for it. The alert is then listed under **Exceptions**. Tap the ✕ next to it to make it follow its group again.

Example: the group **Needs action** of the pump stays on **Ring**, but one reminder that rings too often for you is set to **Silent**.

(alerts-other-settings)=
### Other alert settings

These settings are in gear icon > **Alerts**, below **Alert kinds**. They are described in [Settings > Alerts](#preferences-alerts).

- **Alert if pump is unreachable** and **Pump unreachable threshold**.
- **Show AAPS cards in the Android notification bar**.
- **Gradually increase notification volume**: an alarm starts at a quarter of the volume and is at full volume after about 2 minutes. A warning plays at the normal volume.
- **Override Do Not Disturb mode**.
- **Display over other apps**.

(alerts-master-and-clients)=
## Master and clients

If you use **AAPSClient** phones with [Master/Client control](#client-master-control), remember one idea: **the rules are the same on every phone, the ringing is each phone's own choice.**

| | Same on every phone | Each phone decides |
|---|---|---|
| BG alarm rules and the urgent low threshold | ✔ | |
| **Ring**, **Vibrate**, **Silent**, **Off** | | ✔ |
| The sound | | ✔ |
| A pause of the BG alarms | | ✔ |

- **Who can change the rules**: the master phone, or a client with the [Admin role](#client-master-control-roles) while the master can be reached. On other clients the rules are shown but cannot be changed. How the client rings can always be changed.
- **Each phone rings by itself.** Every phone checks the readings it receives against the same rules. A parent's phone can ring while the child's phone is set to **Silent**, or the other way round.
- **Silence** is for this phone only. The other phones ring on.
- **Dismiss** of a BG alarm is for every paired phone, the master included. On the alarm screen the button then says **Dismiss on every phone**. On the card in the notification list, **Dismiss** shows a small phone picture. This needs Master/Client control and a client role of **Meals** or higher. Without it, **Dismiss** is for this phone only.
- If a phone has no network when you tap **Dismiss**, it stops ringing at once. The other phones stop when the network is back.
- If the alarm on another phone is already worse than the one you dismissed, that phone rings on. For example, a low or an urgent low still rings there.
- There are two exceptions. **Dismiss** of a falling fast alarm also answers a predicted low on the other phones. **Dismiss** of a rising fast alarm also answers a high on the other phones, when the high makes no sound on your phone (**Silent**, **Off** or paused). Both phones need the same version of **AAPS** for this.

Pump alerts ring on the master. A client does not get the pump's alarm screen. It can get a **Nightscout announcement** for it: see below.

(alerts-nightscout-announcements)=
### Nightscout announcements

A **Nightscout announcement** is a warning: one sound and a card. It is shown when someone writes an announcement in Nightscout, or when the master writes one for an error (with **Create announcements from errors** turned on in the master's synchronization settings).

The phone takes announcements only when **NS announcements** is turned on in its synchronization settings. An announcement that is more than one hour old does not ring.

```{admonition} Nightscout alarms are gone
:class: note

Earlier versions of **AAPSClient** could ring with the low and high alarms of the Nightscout server ("NS alarms"). This setting no longer exists. Every phone now has the BG alarms of **AAPS**. After the update, check the BG alarms on each follower phone.
```

(alerts-watch)=
## On the watch

An alarm that rings on the phone also rings on a Wear OS watch with the **AAPS** Wear app. The watch shows the name and the text of the alarm, with buttons such as **Dismiss** and **Silence 15 min**. They do the same as on the phone.

- If you swipe the alarm away on the watch, it is silenced for its usual time.
- An alert set to **Vibrate** only vibrates on the watch. An alert set to **Silent** or **Off** is not sent to the watch.
- When you answer the alarm on the phone, it goes away on the watch too.
- **Test** in the alert settings of the phone sends the test of an alarm to the watch too, see [The sound](#alerts-sound).

(alerts-permissions)=
## Permissions and phone settings

| What | Why |
|---|---|
| **Notifications** | Needed. An alarm is shown as a notification while **AAPS** is not on the screen. |
| **Display over other apps** | Recommended. With it, the alarm screen opens also while another app is on the screen. Without it the alarm still rings, you get the notification, and the alarm screen opens when you open **AAPS**. |
| No battery optimization for **AAPS** | Needed, so the phone does not put **AAPS** to sleep. See [battery savings](#FAQ-battery-savings). |

**AAPS** asks for **Display over other apps** in its permission list, marked **Recommended**. If you tapped **Not now**, you can allow it later: gear icon > **Alerts** > **Display over other apps**. This opens the Android page of the same name; turn it on for **AAPS**.

In the phone's settings, under **Apps** > **AAPS** > **Notifications**, keep the alarm categories of **AAPS** turned on.

(alerts-troubleshooting)=
## Troubleshooting

(alerts-no-sound)=
### An alarm made no sound

Check these points in order:

1. **Is the alert set to Silent, Vibrate or Off?** Open gear icon > **Alerts** > **Alert kinds** and look at the count of silent or off settings in each part. Check the exceptions too.
2. **Are the BG alarms paused?** The notification list and the BG alarms screen show **BG alarms paused until**. Tap **Resume**.
3. **Was it already answered?** A silenced alarm has **Silenced until** on its card. A BG alarm may have been dismissed on another phone.
4. **Is there a rule for it?** In **BG alarms**, check that the rule exists, that its checkbox is on, that its time of day fits and that it is set as you want (**Alarm** or **Warning**). **Missed BG readings** is **Off** until you turn it on.
5. **Do Not Disturb, or the phone on silent or vibrate?** With **Override Do Not Disturb mode** off, an alarm makes no sound then. It vibrates until you answer it. Only **Urgent low** always rings. Turn the setting on if alarms must always ring.
6. **Was it too quiet at the start?** With **Gradually increase notification volume**, an alarm starts quietly. Turn it off to ring at full volume right away. Check the alarm volume of the phone too.
7. **Are the notifications of AAPS allowed?** See [Permissions and phone settings](#alerts-permissions).
8. Press **Test** in the alert settings to hear what the alert sounds like on this phone.

(alerts-no-alarm-screen)=
### The alarm rings but the alarm screen does not open

Android does not let an app in the background open a screen over another app. Allow **Display over other apps**: see [Permissions and phone settings](#alerts-permissions). Without it, use the buttons of the notification, or open **AAPS**.

(alerts-two-apps-ring)=
### Two apps ring for the same thing

After the update to **AAPS** 4.1, **AAPS** shows a card once: it now has its own BG alarms. If your CGM app or another app already rings for lows and highs, both ring.

Choose one app for each alarm:

- To keep the alarms of the other app: in **AAPS**, open gear icon > **Alerts** > **Alert kinds** > **BG alarms** and set **Lows** and **Highs** to **Off** or **Silent** on this phone, or turn off single rules with their checkbox. Remember that a rule you turn off is off on every phone, while **Off** or **Silent** is for this phone only.
- To keep the alarms of **AAPS**: turn off the glucose alarms in the other app, where the app allows it.

**Urgent low** cannot be turned off in **AAPS**. It exists only when **AAPS** reads the sensor itself, so in this case no other app is needed to ring for it.

Keep at least one working low alarm on the phone of the person with diabetes. Do not turn off the alarms in both apps.

(alerts-rings-again)=
### An alarm keeps coming back

This is how alarms work: a silence or a dismiss is for a limited time. If the problem is still there after that time, the alarm rings again. Solve the cause, or for BG alarms use a longer silence, a pause, or a rule that fits you better (for example **Persistent high** in place of **High**).

(alerts-pump-unreachable)=
### Pump unreachable rings too often

See [Pump unreachable alerts several times a day or at night](#FAQ-pump-unreachable-alerts).
