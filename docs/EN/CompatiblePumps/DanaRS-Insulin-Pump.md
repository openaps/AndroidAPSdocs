# DanaRS, Dana-i and Dana-i2

_These instructions are for configuring the app and your pump if you have a DanaRS from 2017 onwards, a Dana-i or a Dana-i2. Visit [DanaR Insulin Pump](./DanaR-Insulin-Pump.md) if you have the original DanaR instead._

**Dana-i2 can be used from AAPS version 4.0 onwards.** It uses the same **Dana-i/RS** driver as the Dana-i.

* In DanaRS/i/i2 pump "BASAL A" is used by the app. Existing data gets overwritten.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pump capabilities with AAPS

* Communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
* DST and timezone changes must be handled manually (see [Timezone traveling](#timezone-traveling-danarv2-danars)).

(DanaRS-Insulin-Pump-pairing-pump)=
## Pairing pump

* Open the **menu** (☰) in the top-left corner of the **AAPS** main screen and select **Configuration**.
* Tap **Pump** and select **Dana-i/RS**.

  ![Configuration > Pump with the Dana-i/RS plugin](../images/v4/Configuration/configuration_pump_list_2.png)

  Once it is selected, the **Dana-i/RS** card shows two buttons, **Settings** and **Open plugin**:

  ![The Dana-i/RS plugin selected in Configuration > Pump](../images/v4/Pumps/dana_i_rs_enabled.png)

  **Settings** opens the settings of the Dana-i/RS driver:

  ![Dana-i/RS driver settings](../images/v4/Pumps/dana_i_rs_settings.png)

  **Open plugin** (or **Manage** > **Pump**) opens the Dana-i/RS pump screen. Before a pump is paired it looks like this:

  ![Dana-i/RS pump screen before pairing](../images/v4/Pumps/dana_i_rs_pump_screen.png)

* On the pump screen, tap **Pairing**. **AAPS** scans for nearby pumps.
* The scan stops after 30 seconds and then says **Scan finished. Tap your device in the list.** If the list is empty, **AAPS** tells you why: **No device found. Keep it near the phone and scan again.**, **Bluetooth is off. Turn it on and scan again.** or **AAPS may not use Bluetooth. Allow it in the phone settings and scan again.** Fix the problem and tap **Scan again**.
* Tap the entry for your pump in the list. If your phone still has an old Bluetooth pairing with this pump (for example after the pump was unpaired on the pump itself, or paired with another phone), **AAPS** removes it first and starts a new pairing. You do not need to remove the pump in the Android Bluetooth settings.

  ![The Pairing screen listing a Dana pump found by the scan](../images/DanaRS_i_Pairing.png)

* **You have to confirm the pairing on the pump!** This works the same way as other Bluetooth pairings you may know (for example, smartphone and car audio).

  ![Dana RS confirmation pairing](../images/DanaRS_Pairing.png)

* Follow the pairing process based on the type and firmware of your pump:

   * For DanaRS v1, **AAPS** asks for the **Pump password (v1 only)**. Enter your pump password (see [Default password](#DanaRS-Insulin-Pump-default-password)).
   * For DanaRS v3, **AAPS** asks you to press OK on the pump and type the 2 sequences of numbers and letters shown on the pump. Keep the pump display on by pressing the minus button until you have finished. Then tap **Done**.
   * For Dana-i and Dana-i2, the standard Android pairing dialog appears. Enter the 6-digit number shown on the pump.

* When **Pairing successful!** is shown, tap **Done**.

  ![Pairing successful!](../images/v4/Pumps/dana_i_rs_pairing_success.png)

  You are back on the pump screen, which now shows your pump's status.

  ![Dana-i/RS pump screen after pairing](../images/v4/Pumps/dana_i_rs_pump_screen_paired.png)
* In **Settings**, select **Bolus speed** to change the default bolus speed (12 s/U, 30 s/U or 60 s/U).
* Set basal step on pump to 0.01 U/h using Doctors menu (see pump user guide).
* Set bolus step on pump to 0.05 U using Doctors menu (see pump user guide). **AAPS** reads the basal and bolus steps from the pump and uses them for every bolus, so a bolus always matches the step set on the pump. The pump screen shows them in the **Basal/Bolus step** row.
* Enable extended boluses on pump

### Options shown only for some models

* **Auto lock**: on a Dana-i2, the **User options** screen (on the pump screen, **Manage** > **Pump**) has an **Auto lock** switch for the pump's auto lock setting. Press **Save options to pump** after changing it.
* **Easy mode**: on pump models that have an easy menu mode, the pump screen shows an **Easy mode** row with **On** or **Off**.
* If a Dana-i2 refuses a bolus, **AAPS** shows the reason, for example *Pump is not primed*, *Not enough insulin in the reservoir* or *Easy sleep mode is on in the pump*.

(DanaRS-Insulin-Pump-default-password)=

### Default password

* For DanaRS with firmware v1 and v2 the default password is 1234.
* For DanaRS with firmware v3 or Dana-i the default password is derived from the manufacturing date and calculates as MMDD where MM is the month and DD is the day, the pump was produced (i.e. '0124' representing month 01 and day 24). 

  * From MAIN MENU select REVIEW then open SHIPPING INFORMATION from the sub menu
  * Number 3 is manufacturing date. 
  * For v3/i this password is used only for locking menu on pump. It's not used for communication and it's not necessary to enter it in AAPS.

(DanaRS-Insulin-Pump-change-password-on-pump)=
## Change password on pump

* Press OK button on pump
* In main menu select "OPTION" (move right by pressing arrow button several times)

  ![DanaRS Main Menu](../images/DanaRSPW_01_MainMenu.png)

* In options menu select "USER OPTION"

  ![DanaRS Option Menu](../images/DanaRSPW_02_OptionMenu.png)
  
* Use arrow button to scroll down to "11. password"

  ![DanaRS 11. Password](../images/DanaRSPW_03_11PW.png)
  
* Press OK to enter old password.

* Enter **old password** (Default password see [above](#DanaRS-Insulin-Pump-default-password)) and press OK

  ![DanaRS Enter old password](../images/DanaRSPW_04_11PWenter.png)

* If wrong password is entered here there will be no message indicating failure!
* Set **new password** (Change numbers with + & - buttons / Move right with arrow button).

  ![DanaRS New password](../images/DanaRSPW_05_PWnew.png)
  
* Confirm with OK button.
* Press OK to save setting.

  ![DanaRS Save new password](../images/DanaRSPW_06_PWnewSave.png)
  
* Move down to "14. EXIT" and press OK to exit.

  ![DanaRS Exit](../images/DanaRSPW_07_Exit.png)

(DanaRS-Insulin-Pump-pump-alarms)=
## Pump alarms

In **AAPS** 4.1 the alarms that the pump sends to the phone are **AAPS** alerts, for example **Occlusion**, **Empty reservoir**, **Pump Battery Discharged**, **Low Battery**, **Pump Error** or **Daily max**. This is the same for DanaR, DanaRS, Dana-i and Dana-i2. Under **Settings** > **Alerts** > **Alert kinds** you choose how each kind of alert rings on this phone: **Ring**, **Vibrate**, **Silent** or **Off**. An alert that affects insulin delivery cannot be set to **Silent** or **Off**. See [Alerts and alarms](#alerts-alert-kinds).

* **AAPS** cannot confirm an alarm on the pump. Answer the alert in **AAPS**, and confirm the alarm on the pump too. For a pump error the alert shows the error number, for example *Error code 2. Confirm the alarm on the pump too.*
* **Bolus block**: the bolus block setting is turned on in the pump. **AAPS** cannot deliver insulin while it is active, so the loop gives no SMB either. Turn bolus block off in the pump settings. The alert ends when the pump no longer reports it.
* **Approaching insulin daily limit**: the alert shows how much insulin was given today and the most the pump gives in one day, for example *23.50 U of 25 U today*.
* **Large time difference**: the pump clock is off by more than 1.5 hours. Set the time on the pump.

(DanaRS-Insulin-Pump-dana-rs-specific-errors)=
## Dana RS specific errors

### Error during insulin delivery
In case the connection between AAPS and Dana RS is lost during bolus insulin delivery (i.e. you walk away from phone while Dana RS is pumping insulin) you will see the following message and hear an alarm sound.

![Alarm insulin delivery](../images/DanaRS_Error_bolus.png)

* In most cases this is just a communication issue and the correct amount of insulin is delivered.
* Check in the pump history that the correct bolus was given. You can do this on the pump itself, or in **AAPS** on the pump screen (**Manage** > **Pump**) > **Pump history** > **Boluses**.
* Delete the error entry in [treatments](#screens-bolus-carbs) if you wish.
* The real amount is read and recorded at the next connection. To force this, tap **Refresh** on the pump screen, or just wait for the next connection.

## Special note when switching phone

When switching to a new phone the following steps are necessary:
* [Export settings](../Maintenance/ExportImportSettings.md) on your old phone
* Transfer settings from old to new phone

### DanaRS v1
* **Manually pair** Dana RS with the new phone
* If you tick **Also replace pump settings** when importing, the pump connection settings are imported too and AAPS on your new phone will already "know" the pump and therefore not start a Bluetooth scan. Therefore new phone and pump must be paired manually.
* Install AAPS on the new phone.
* [Import settings](../Maintenance/ExportImportSettings.md) on your new phone

### DanaRS v3, Dana-i, Dana-i2
* Start pairing procedure as described [above](#DanaRS-Insulin-Pump-pairing-pump).
* Sometimes you may need to clear the pairing information in **AAPS** first. On the pump screen (**Manage** > **Pump**), tap **Unpair** and confirm **Reset pairing information?**. Then tap **Pairing** again.

## Timezone traveling with DanaRS, Dana-i and Dana-i2 pumps

For information on traveling across time zones see section [Timezone traveling with pumps](#timezone-traveling-danarv2-danars).

## Where to get help

Development of the DanaRS/Dana-i/Dana-i2 driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).
