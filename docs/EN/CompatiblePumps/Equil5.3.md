# Equil

These instructions are for configuring the Equil insulin pump.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pump capabilities with AAPS

* Tubeless patch pump that communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
* **AAPS** treats the Equil as a patch pump with a 200 U reservoir: the main screen shows the patch pump status lights. Filling the reservoir, priming and changing the battery are done in the pump wizards, so **Pump battery change** is not offered.
* **Prime/Fill** is offered, in the **Manage** sheet, in QuickLaunch and in the expanded status panel on the main screen. Use it only while the pump is **off its base plate**, so the insulin goes into the air: like every prime, it is not counted in IOB, so a prime while the pump is attached gives insulin the loop does not know about.
* While the pump is suspended or stopped, **AAPS** records a 0 U/h temporary basal, so no basal insulin is counted in IOB.
* DST and timezone changes must be handled manually.
* In **AAPS** 4.1, when **AAPS** reads the pump status and the pump clock is more than 60 seconds off the phone clock, it sets the pump clock. A running temporary basal keeps running.

## Hardware and software requirements
* **Compatible Equil hardware**

  **AAPS** supports the pumps in this table. It checks the serial number and the firmware version when you pair the pump:

  | Serial number starts with | Firmware |
  |---|---|
  | A, D, 0, 1 or 3 | 5.3 or higher |
  | A | 2.x |
  | 6, 7, 8 or 9 | 1.0 or higher |

  Any other pump is refused at pairing with the message "*AAPS does not support this pump or its firmware version*". If such a pump is already paired, it keeps running, but **AAPS** shows the same message when you start a reservoir change and does not start the fill.

* **AAPS** built and installed using the [Build APK](../SettingUpAaps/BuildingAaps.md) instructions

## Setup

### Select Equil pump

Open the **menu** (☰) in the top-left corner, choose **[Configuration](#Config-Builder-pump)**, and under **Pump** select **Equil**.

Once it is selected, the **Equil** card shows two buttons, **Settings** and **Open plugin**:

![The Equil plugin selected in Configuration > Pump](../images/v4/Pumps/equil_enabled.png)

**Open plugin** (or **Manage** → **Pump**) opens the Equil pump screen. Before a pump is paired it looks like this:

![Equil pump screen before pairing](../images/v4/Pumps/equil_pump_screen.png)

### Settings

{changed}`4.1`

Open the Equil settings with **Settings** on the **Equil** card, or with the gear icon in the top-right corner of the pump screen.

![Equil driver settings](../images/v4/Pumps/equil_settings.png)

* **Alert tone**: how the pump alerts you: **Mute**, **Vibrate only**, **Tone only** or **Vibrate and tone**.
* **Bolus speed**: how fast a bolus is given: **1.5 U/min (standard)** or **3 U/min**. A faster bolus may give more occlusion alarms.

  From **AAPS** 4.0.2, the speeds 6 U/min and 12 U/min are no longer offered. Tests on a real pump showed that the pump gives only a part of the bolus at these speeds. If you had chosen one of them, **AAPS** sets the speed to **3 U/min** by itself.

![The Bolus speed choices in the Equil settings](../images/v4/Pumps/equil_bolus_speed.png)

The screenshot of the settings above is from an earlier **AAPS** version: it still shows **Low battery alarm** and **Low reservoir alarm**. **AAPS** 4.1 has no such switches. The low battery and low reservoir warnings are **AAPS** alerts, see [Alarms](#equil-alarms).

```{admonition} Max basal and max bolus on the patch
:class: note
The patch itself refuses any basal rate above a maximum that **AAPS** programs into it. **AAPS** takes the higher of your **max basal** [setting](../SettingUpAaps/Preferences.md) and the highest hourly basal rate in your **Profile**, so the patch always accepts your profile and the temp basals the loop asks for. **AAPS** also sends your maximum allowed bolus to the patch.

When you change your **max basal** or **max bolus**, **AAPS** sends the new values to the patch automatically. They are also sent with every profile switch. There is nothing to set on the patch itself.
```

### Pair the pump

On the pump screen, press **Pair**. A wizard guides you through each step. The row of dots at the top shows how far along you are.

If Android asks whether **AAPS** may find and connect to nearby devices, press **Allow**. **AAPS** needs this to find the pump.

![Android asking for permission to find nearby devices](../images/Equil/activate1.png)

The wizard has these steps. Press **Next** to move on, or **Cancel** to leave the wizard.

1. **Profile required**: only shown if you have never activated a **Profile** in **AAPS**. Select the profile to use and press **Activate profile**.
1. **Assemble pump**: put together the pump, the filled reservoir and the charged battery.

   ![Assemble pump step](../images/Equil/activate2.png)

1. **Find Pump**: **AAPS** scans for nearby Equil pumps. Select your pump from the list.

   ![Find Pump step with an Equil pump in the list](../images/Equil/find_pump.png)

   The scan stops after 30 seconds and then says **Scan finished. Tap your device in the list.** If the list is empty, **AAPS** tells you why: **No device found. Keep it near the phone and scan again.**, **Bluetooth is off. Turn it on and scan again.** or **AAPS may not use Bluetooth. Allow it in the phone settings and scan again.** Fix the problem and tap **Scan again**.
1. **Pair device**: you can enter a pairing password in **Set pair password**. It must be 4 characters long, chosen from `ABCDEF0123456789`. Press **Pair**.

   ![Pair device step with the pairing password](../images/Equil/activate3.png)

1. **Select Insulin**: only shown if you have more than one insulin set up. Select the insulin in the reservoir.
1. **Prime / Fill**: the pump must **not** be on its base plate. Press **Prime/Fill** and prime the reservoir until there is a drop of insulin on the needle tip. Press **Next**.

   ![Prime / Fill step](../images/Equil/prime_fill.png)
1. **Site Rotation**: only shown if **Manage pump site rotation** is turned on in the site rotation settings. Tap where you will attach the pump, or press **Skip**.
1. **Attach pump**: attach the pump to its base plate.

   ![Attach pump step](../images/Equil/attach_pump.png)
1. **Prime cannula**: once the pump is on the base plate, press **Purge air** to remove air from the cannula. Press **Next**.

   ![Prime cannula step with the Purge air button](../images/Equil/prime_cannula.png)

   **Purge air** is your choice. If you pair the pump again on an infusion set that is already filled and in your body, press **Next** without **Purge air**, so that no insulin is pushed into your body.

1. **Confirm**: put the pump on your body and press **Finish**.

   ![Confirm step with the Finish button](../images/Equil/confirm.png)

```{warning}
If you set your own pairing password (recommended for your safety), store it somewhere safe. The password is saved in the pump. The pump asks for it at every new pairing until you unpair it properly in **AAPS**. Until then, the pump also cannot be used with the original handheld controller (PDA).
```

### Pump screen after pairing

{changed}`4.0.2`

Once the pump is paired, the pump screen shows these buttons:

* **Refresh**: reads the state and the history of the pump now.
* **Suspend** / **Resume delivery**: stop or restart insulin delivery.
* **Change reservoir**: guides you through detaching the pump, fitting a new reservoir (and, if needed, a new battery), priming and attaching it again. The first step asks *Will you also put on a new infusion set (base plate and cannula)?*
  * **Yes, new infusion set**: you choose the site, the cannula is primed, and **AAPS** records an insulin change and a cannula change.
  * **No, only reservoir or battery**: the cannula is not primed and **AAPS** records only an insulin change. From **AAPS** 4.0.2, the wizard has a **Purge air** step before you put the pump back on the base plate: the needle of the pump is empty after the change. The pump must **not** be on its base plate. Press **Purge air** until there is a drop of insulin on the needle tip, then press **Next**. If there is already a drop after the fill, press **Next** directly.

  After a reservoir change the battery level shows **-** until **AAPS** reads it again from the pump.

  ![The first step of Change reservoir asks about a new infusion set](../images/Equil/change_reservoir_question.png)

  **Change patch** in the **Manage** sheet, and the button on the patch row of the expanded status panel on the main screen, open the Equil pump screen and start **Change reservoir** (or the pairing, while no pump is paired). A reservoir change changes insulin delivery. If you have set up **Bolus protection** (see [Protection](#Preferences-protection)), **AAPS** asks for your password, PIN or biometric first.

  If the pump does not answer during the fill, **AAPS** shows: *The fill stopped because the pump did not answer. If the pump battery is weak, change it now. When you start the fill again, the pump first moves the pin back and the fill starts again from the beginning.*

* **History**: shows the events recorded by the pump.
* **Unpair device**: guides you through detaching the pump and unpairing it from **AAPS**. This stops insulin delivery, moves the pump plunger back to the bottom, and deletes the pairing.

(equil-alarms)=
### Alarms

{changed}`4.1`

* The low insulin alarm sounds once at each level (10 U, 5 U and 2 U) and when the reservoir is empty. The low battery alarm sounds once at 10% and once at 5%. Each level alarms only once until the next reservoir change.
* Pump alarms and stops are also recorded as announcements in the treatments, at the time the pump logged them, so you can see later when and why the pump stopped.
* If the reservoir runs empty during a bolus, **AAPS** records only the insulin given until then and tells you both amounts.
* In **AAPS** 4.1 the pump alarms and the low levels are **AAPS** alerts: **Insulin reservoir**, **Low battery level**, **Detected infusion blockage**, **Detected motor reversal**, **Detected motor malfunction**, **Equil auto off**, **Abnormal infusion stopped** and **Bolus corrected from the pump log**. Under **Settings** > **Alerts** > **Alert kinds** you choose how each kind of alert rings on this phone: **Ring**, **Vibrate**, **Silent** or **Off**. An alert that affects insulin delivery cannot be set to **Silent** or **Off**. See [Alerts and alarms](#alerts-alert-kinds).
* A pump alarm that **AAPS** reads more than 30 minutes after it happened (for example because the phone was out of range) is shown for information only and does not ring.
* **Bolus corrected from the pump log** is for information only: the pump log showed that a bolus gave less than **AAPS** had counted, and **AAPS** now counts what the pump gave.

## Where to get help

Development of the Equil driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).
