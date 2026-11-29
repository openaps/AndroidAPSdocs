# DanaRS, Dana-i and Dana-i2

*These instructions are for configuring the app and your pump if you have a DanaRS from 2017 onwards, a Dana-i or a Dana-i2. Visit [DanaR Insulin Pump](./DanaR-Insulin-Pump.md) if you have the original DanaR instead.*

**Dana-i2 can be used from AAPS version 4.0 onwards.** It uses the same **Dana-i/RS** driver as the Dana-i.

* In DanaRS/i/i2 pump "BASAL A" is used by the app. Existing data gets overwritten.

    {contents} Table of contents
    :depth: 1
    :local: true

## Pump capabilities with AAPS

* Communicates with **AAPS** over your phone's native Bluetooth, without an additional communication device.
* DST and timezone changes must be handled manually (see [Timezone traveling](#timezone-traveling-danarv2-danars)).

(DanaRS-Insulin-Pump-pairing-pump)=

## Pairing pump

* Avaa **AAPS**:n päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Kokoonpano**.
* Napauta **Pumppu** ja valitse **Dana-i/RS**.
    
    ![Kokoonpano > Pumppu ja Dana-i/RS-lisäosa](../images/v4/Configuration/configuration_pump_list_2.png)
    
    Kun se on valittu, **Dana-i/RS**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:
    
    ![Dana-i/RS-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/dana_i_rs_enabled.png)
    
    **Asetukset** avaa Dana-i/RS-ajurin asetukset:
    
    ![Dana-i/RS driver settings](../images/v4/Pumps/dana_i_rs_settings.png)
    
    **Avaa lisäosa** (tai **Hallinta** > **Pumppu**) avaa Dana-i/RS:n pumppunäkymän. Before a pump is paired it looks like this:
    
    ![Dana-i/RS pump screen before pairing](../images/v4/Pumps/dana_i_rs_pump_screen.png)

* Napauta pumppunäkymässä **Pariksi yhdistäminen**. **AAPS** scans for nearby pumps.

* Tap the entry for your pump in the list. If your phone still has an old Bluetooth pairing with this pump (for example after the pump was unpaired on the pump itself, or paired with another phone), **AAPS** removes it first and starts a new pairing. You do not need to remove the pump in the Android Bluetooth settings.
    
    ![Pariksi yhdistäminen -näkymä, jossa haku on löytänyt Dana-pumpun](../images/DanaRS_i_Pairing.png)

* **You have to confirm the pairing on the pump!** This works the same way as other Bluetooth pairings you may know (for example, smartphone and car audio).
    
    ![Dana RS confirmation pairing](../images/DanaRS_Pairing.png)

* Follow the pairing process based on the type and firmware of your pump:
    
    * DanaRS v1 -pumpussa **AAPS** kysyy **Pumpun salasana (vain v1)** -salasanaa. Enter your pump password (see [Default password](#DanaRS-Insulin-Pump-default-password)).
    * For DanaRS v3, **AAPS** asks you to press OK on the pump and type the 2 sequences of numbers and letters shown on the pump. Keep the pump display on by pressing the minus button until you have finished. Napauta sitten **Valmis**.
    * For Dana-i and Dana-i2, the standard Android pairing dialog appears. Enter the 6-digit number shown on the pump.

* Kun näkyviin tulee **Pariksi yhdistäminen onnistui!**, napauta **Valmis**.
    
    ![Pariksi yhdistäminen onnistui!](../images/v4/Pumps/dana_i_rs_pairing_success.png)
    
    You are back on the pump screen, which now shows your pump's status.
    
    ![Dana-i/RS pump screen after pairing](../images/v4/Pumps/dana_i_rs_pump_screen_paired.png)

* Valitse kohdasta **Asetukset** **Bolusnopeus**, jos haluat muuttaa boluksen oletusnopeutta (12 s/U, 30 s/U tai 60 s/U).

* Set basal step on pump to 0.01 U/h using Doctors menu (see pump user guide).
* Set bolus step on pump to 0.05 U using Doctors menu (see pump user guide). **AAPS** reads the basal and bolus steps from the pump and uses them for every bolus, so a bolus always matches the step set on the pump. Pumppunäkymä näyttää ne **Basaalin/boluksen askel** -rivillä.
* Enable extended boluses on pump

### Options shown only for some models

* **Automaattinen lukitus**: Dana-i2-pumpussa **Käyttäjän asetukset** -näkymässä (pumppunäkymässä, **Hallinta** > **Pumppu**) on **Automaattinen lukitus** -kytkin pumpun automaattisen lukituksen asetukselle. Paina muutoksen jälkeen **Tallenna asetukset pumppuun**.
* **Easy mode**: pumppumalleissa, joissa on helppo valikkotila, pumppunäkymässä näkyy **Easy mode** -rivi, jonka arvo on **Päällä** tai **Pois**.
* Jos Dana-i2 hylkää boluksen, **AAPS** näyttää syyn, esimerkiksi *Pumppua ei ole esitäytetty*, *Säiliössä ei ole tarpeeksi insuliinia* tai *Pumpussa on Easy sleep -tila päällä*.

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

(DanaRS-Insulin-Pump-dana-rs-specific-errors)=

## Dana RS specific errors

### Error during insulin delivery

In case the connection between AAPS and Dana RS is lost during bolus insulin delivery (i.e. you walk away from phone while Dana RS is pumping insulin) you will see the following message and hear an alarm sound.

![Alarm insulin delivery](../images/DanaRS_Error_bolus.png)

* In most cases this is just a communication issue and the correct amount of insulin is delivered.
* Check in the pump history that the correct bolus was given. Voit tehdä tämän pumpulla tai **AAPS**:ssä pumppunäkymässä (**Hallinta** > **Pumppu**) > **Pumpun historia** > **Bolukset**.
* Delete the error entry in [treatments](#screens-bolus-carbs) if you wish.
* The real amount is read and recorded at the next connection. Voit pakottaa tämän napauttamalla pumppunäkymässä **Päivitä** tai odottaa seuraavaa yhteyttä.

## Special note when switching phone

When switching to a new phone the following steps are necessary:

* [Export settings](../Maintenance/ExportImportSettings.md) on your old phone
* Transfer settings from old to new phone

### DanaRS v1

* **Manually pair** Dana RS with the new phone
* Jos valitset tuonnin yhteydessä **Korvaa myös pumpun asetukset**, myös pumpun yhteysasetukset tuodaan, jolloin uuden puhelimen AAPS ”tuntee” pumpun jo eikä aloita Bluetooth-hakua. Therefore new phone and pump must be paired manually.
* Install AAPS on the new phone.
* [Import settings](../Maintenance/ExportImportSettings.md) on your new phone

### DanaRS v3, Dana-i, Dana-i2

* Start pairing procedure as described [above](#DanaRS-Insulin-Pump-pairing-pump).
* Sometimes you may need to clear the pairing information in **AAPS** first. Napauta pumppunäkymässä (**Hallinta** > **Pumppu**) **Pura pariliitos** ja vahvista **Nollataanko pariliitoksen tiedot?**. Napauta sitten uudelleen **Pariksi yhdistäminen**.

## Timezone traveling with DanaRS, Dana-i and Dana-i2 pumps

For information on traveling across time zones see section [Timezone traveling with pumps](#timezone-traveling-danarv2-danars).

## Where to get help

Development of the DanaRS/Dana-i/Dana-i2 driver is done by the community on a **volunteer** basis. Before requesting help, please:

1. **Read** the relevant section of this documentation to confirm how the feature is meant to work.
2. **Ask** on the *#AAPS* channel on [Discord](https://discord.gg/4fQUWHZ4Mw), or in one of the other [community channels](../GettingHelp/WhereCanIGetHelp.md).
3. **Report a bug** by searching the [existing issues](https://github.com/nightscout/AndroidAPS/issues); if yours is not listed, open a [new issue](https://github.com/nightscout/AndroidAPS/issues) and attach your [log files](../GettingHelp/AccessingLogFiles.md).

When asking for help, include your phone make and model, Android version, **AAPS** version, and a plain-English description of the problem (what changed, when it last worked).