# Creating and restoring back-ups

When installing AAPS on your phone it becomes a "medical device" you rely on daily. It is highly recommended to have an emergency backup plan for when your phone gets defective, stolen or lost. Therefore, it is essential to prepare by asking yourself: "What if?"

To restore your AAPS setup to an existing or new phone, it's important to keep following items in a secure location (read: not on your phone). Paras käytäntö on säilyttää vähintään kaksi erillistä varmuuskopiota: paikallisella kiintolevyllä, USB-tikulla ja (suositeltavaa) pilvitallennuksessa, kuten Google Drivessa tai Microsoft 365 OneDrivessa. By storing your backups in the cloud you'll always have everything needed accessible from your phone to restore your setup anywhere and anytime.

Consider acquiring a secondary backup phone and practicing restoring AAPS to ensure the backup phone works as expected. This step will give you confidence that your emergency plan is effective and that you can seamlessly continue using AAPS if your primary phone becomes unavailable.

```{admonition} Android backups and phone-transfer tools do not carry your AAPS settings
:class: warning
Since **AAPS** 4.0 the settings are kept in an encrypted store on the phone, and they are left out of the Google backup and of the phone-to-phone transfer of a new phone. A settings export, as described on this page, is the only way to carry them over.
```

To be able to restore, having the following items at hand is important:

- Your **Android Studio keystore file** and associated **password**: Needed for (re)building the AAPS .APK installer file.
- A recent copy of the **AAPS installer .APK**
- Tuore **asetusten vientitiedosto**: tärkeiden asetusten palauttamiseen (sisältää myös tehtäväsi!).
- Your **AAPS master password**
- Backups of additional utilities: Such as BYODA and/or xDrip.
- Personal notes on your setup.

Below are the items that are recommended for keeping back-ups.

## Creating back-ups

### Keystore file from the computer you used to build the APK
When building your .APK installer file from Android Studio, it uses the **keystore file and password to sign the .APK installer file**. To update your current AAPS installation, it is required to sign the update .APK installer file with the same keystore used for the initial installation. When updating, all settings and the AAPS database will be kept. Note that without this, you are required to first uninstall the current application and then [reinstall](#reinstall-aaps) and reconfigure AAPS.

Maintaining the keystore and associated password will greatly reduce the complexity of updating the APK in the future, especially if you need to build the app from a new computer. See the [Updating AAPS](../Maintenance/UpdateToNewVersion.md) section for details on using the keystore when building a new APK.

**When to back-up:** The keystore should be backed up after you first build the **AAPS** .APK installer file.

**How to back-up:** Locate your keystore path. If you don’t remember it you can find it in Android Studio by selecting **Build > APK > Next**. The path will be listed in “Key store path”. Using your file explorer, navigate to this path and make a copy of your keystore file (ending in file extension `.jks`). Save it to a safe cloud location should your computer become unavailable. Make sure to also record your key store password, key alias and key password.

### Copies of the most recent APK
In case your main **AAPS** phone is lost or damaged, having a copy of the APK available will allow you to quickly resume using **AAPS** with a new phone. Note: you will also need your preferences backed up as noted below.

**When to back-up:** You should maintain a back-up of the most recent APK that you installed on your main **AAPS** phone. You may want to also maintain one earlier version in case you need to roll back to that for any reason.

**How to back-up:** Maintain a copy on the computer used to build the APK with Android Studio. Additionally, it is recommended to use a cloud platform to store a copy of the installer APK. Make sure you know how to locate both backups when needed. Consider setting up dedicated folders to store these backups.

### AAPS:n asetustiedosto (kutsutaan myös nimellä ”Asetukset”)

```{admonition} Where are preferences stored on my phone?
:class: tip
Löydät asetuksesi kansiosta, jonka valitsit kohtaan **AAPS-kansio** [AAPS:n käyttöönotossa](#SetupWizard-StoragePermission).</br>
Voit myös vaihtaa **AAPS-kansio**-asetuksen **Ylläpito**-näkymässä (**valikko** (☰) > **Ylläpito**), katso [Paikallisen AAPS-hakemiston asettaminen](#preferences-maintenance-logdirectory).
```

APK-asennustiedoston kopion (katso yllä) ja **Asetukset**-tiedostosi avulla pääset nopeasti alkuun nykyisellä tai uudella puhelimella.

**Asetukset**-tiedostolla AAPS-sovellus mukautetaan juuri sinun kokoonpanoosi sopivaksi. Niihin kuuluvat esimerkiksi **Kokoonpano**-asetukset, tehtävien tila, kolmansien osapuolten yhteysasetukset (esim. Nightscout, Tidepool), automaatiot ja profiilit.

Exporting the AAPS settings to file enables you to restore its configuration to a specific point in time. Kuten mainittiin, kaikkien kokoonpanoasetusten lisäksi vientitiedosto sisältää myös tehtäviesi tilan, joka sinun on palautettava, kun **(uudelleen)asennat** AAPS:n. Ilman sitä sinun on tehtävä kaikki tehtävät uudelleen alusta, jotta voit ottaa closed loopin käyttöön. Settings files also enable you to restore "last known good" settings for undoing any configuration changes.

**When to back-up AAPS settings:**
* Aina kun suoritat tehtävän, jotta edistymisesi ei katoa. _Ilman **Asetukset**-kopiota joudut suorittamaan kaikki tehtävät uudelleen, jos joudut asentamaan AAPS:n uudelleen tai vaihtamaan puhelimesi._

* Aina kun aiot tehdä merkittäviä muutoksia kokoonpanoosi (muutat SMB-asetuksia, vaihdat insuliinityyppiä, vaihdat pumppua tai muutat automaatioita), varmuuskopioi **Asetukset** ennen muutoksia ja niiden jälkeen. This way you have your most recent settings as well as a copy of what they were before the changes in case you need to revert back to them.

* Vain letkuttomien pumppujen (kuten Omnipod ja Medtrum) käyttäjät: **Asetukset**-tiedosto sisältää nykyisen podisi yhteystiedot, ja sen avulla voit palauttaa yhteyden kyseiseen podiin uudella puhelimella. If you do not have a copy of your preferences exported after you started your current pod you will need to start a new pod in the event you need to replace your current phone.

**How to back-up manually:**

1. Jos tuot tai viet **Asetukset**-tiedoston ensimmäistä kertaa, sinun on asetettava pääsalasana kohdassa [Asetukset > Suojaus](#Preferences-master-password). Set a password and record this in a safe place. _Et pääse käsiksi **Asetukset**-varmuuskopioihisi ilman tätä salasanaa._

2. Avaa **AAPS**:n päänäkymästä **valikko** (☰) > **Ylläpito**. Valitse tiedoston tallennuspaikka **Vie asetukset** -rivin vieressä olevilla **Paikallinen**- ja **Pilvi**-painikkeilla (katso alta **Exporting or Importing Settings**) ja napauta sitten **Vie asetukset**. **AAPS** näyttää, minne tiedosto tallennetaan: tiedoston nimen, kun valittuna on **Paikallinen**, ja **Google Drive**, kun valittuna on **Pilvi**. Tap **OK**.

   ![Export settings to a local file](../images/Maintenance/export_settings_confirm_local.png)

   ![Export settings to Google Drive](../images/Maintenance/export_settings_confirm_cloud.png)

   Type the master password set above and tap **OK**.

   ![Master password for the export](../images/Maintenance/export_settings_password.png)

   Ilmoitus **Asetukset viety** (paikallinen) tai **Pilvivienti onnistui** (pilvi) vahvistaa viennin.

   ![Settings exported message](../images/Maintenance/export_settings_done_local.png)

   ![Ilmoitus ”Pilvivienti onnistui”](../images/Maintenance/export_settings_done_cloud.png)

3. Using the file explorer on your phone (commonly called “Files” or “My Files”) navigate to Internal Storage > AAPS > preferences. Here you will see a copy of all exported preferences files. The file name should be `YYYY-MM-DD_Time_appname.json`. Upload this file to the cloud platform of your choice. Then from the cloud platform, also download a copy to your local computer.

(ExportImportSettings-Settings-Export)=

## Settings Export

```{admonition} Where are preferences stored on my phone?
:class: tip
Löydät asetuksesi kansiosta, jonka valitsit kohtaan **AAPS-kansio** [AAPS:n käyttöönotossa](#SetupWizard-StoragePermission).</br>
Voit myös vaihtaa **AAPS-kansio**-asetuksen **Ylläpito**-näkymässä (**valikko** (☰) > **Ylläpito**), katso [Paikallisen AAPS-hakemiston asettaminen](#preferences-maintenance-logdirectory).
```

It is recommended to do regular settings exports, especially before and after making configuration changes. You can choose to do exports **manually or (preferred) through automation**. Kirjoita AAPS:n pääsalasana muistiin ja varmuuskopioi asetustiedostosi kopioimalla ne pois puhelimestasi esimerkiksi pilvitallennukseen.

**Note**: _The exported settings will be encrypted with your AAPS master password: without the master password used for exporting you will be unable to import the settings file!_

If you forgot your master password, you can [reset it](#FAQ-reset-master-password), but settings files exported with the old password still need the old one.

### Exporting or Importing Settings
Kun haluat viedä tai tuoda asetuksia, avaa **valikko** (☰) ja valitse **Ylläpito**. Kohdassa **Tiedostojen hallinta** **Vie asetukset**- ja **Tuo asetukset** -rivien vieressä olevat **Paikallinen**- ja **Pilvi**-painikkeet valitsevat, mihin asetustiedosto tallennetaan tai mistä se luetaan: **Paikallinen** on puhelimesi AAPS-hakemisto, **Pilvi** on käytettävissä, kun [Pilvikansio](#preferences-maintenance-cloud) on määritetty. Tapping a chip turns it on or off; at least one always stays selected, and both rows share the same choice. Aloita sitten napauttamalla itse **Vie asetukset** tai **Tuo asetukset**.

![Ylläpito-valikko, jossa ovat rivit Vie asetukset ja Tuo asetukset](../images/Maintenance/maintenance_export_import.png)

(ExportImportSettings-Automating-Settings-Export)=
### Automating Settings Export

Automatisoidaksesi asetusten viennin [(**katso Automaatiot**)](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export) avaa [**Asetukset** > **Ylläpito**](#preferences-maintenance-settings), laajenna **Asetusten automaattinen vienti** ja kytke päälle **Ota automaattinen asetusten vienti käyttöön**.

You can now configure [Automation](../DailyLifeWithAaps/Automations.md#automating-preference-settings-export) to export settings, either on a regular basis (_i.e._ each week), or after a pod change.

_**Note:** On importing settings, the user always needs to enter the AAPS master password!_

![Asetukset > Ylläpito > Asetusten automaattinen vienti ja Ota automaattinen asetusten vienti käyttöön -kytkin](../images/Maintenance/settings_unattended_export.png)

(ExportImportSettings-restoring-from-your-backups-on-a-new-phone-or-fresh-installation-of-aaps)=
## Restoring from your backups on a new phone or fresh installation of AAPS

```{admonition} Where are preferences stored on my phone?
:class: tip
Löydät asetuksesi kansiosta, jonka valitsit kohtaan **AAPS-kansio** [AAPS:n käyttöönotossa](#SetupWizard-StoragePermission).</br>
Voit myös vaihtaa **AAPS-kansio**-asetuksen **Ylläpito**-näkymässä (**valikko** (☰) > **Ylläpito**), katso [Paikallisen AAPS-hakemiston asettaminen](#preferences-maintenance-logdirectory).</br>
Jos **AAPS** menettää pääsyn tähän hakemistoon (näin voi käydä uudelleenasennuksen tai sovelluksen tallennustilan tyhjentämisen jälkeen), se näyttää ilmoituksen **Access to the AAPS directory was lost** eikä tallenna asetuksia puhelimeen ennen kuin [valitset hakemiston uudelleen](#preferences-maintenance-logdirectory).
```

Käytä näitä ohjeita, jos sinulla on APK:n ja **Asetukset**-tiedoston varmuuskopio, jonka haluat ladata uuteen puhelimeen, tai jos jouduit jostain syystä poistamaan APK:n ja asentamaan sen uudelleen nykyiseen puhelimeesi.

_If you are updating **AAPS** using an APK built with the same keystore you should not need to follow this process. However, it is still advised to create a back-up before you apply the update._

If you are updating **AAPS** after you lost or replaced your original keystore (i.e. using a new build computer without transferring the keystore), ensure that you back up all settings per the above and then uninstall the existing version of **AAPS** on your phone. See [Reinstalling AAPS with a new keystore](#reinstall-aaps) for the full procedure.

If needed, [set up your CGM/BG source receiver](../Getting-Started/CompatiblesCgms.md) prior to the steps listed below

(ExportImportSettings-tubeless-pumps)=
```{admonition} Tubeless pumps (Omnipod and Medtrum) users
:class: warning
**Asetukset**-tiedosto sisältää sen podin tai patchin käyttöjakson, joka oli aktiivinen, kun veit tiedoston.
- **Export right after every pod or patch activation** and copy the file off your phone.
- **Sama puhelin, podi edelleen käynnissä:** jätä **Korvaa myös pumpun asetukset** valitsematta. Your current pod is kept and only the other settings are imported.
- **Uusi puhelin ottaa podin käyttöön:** valitse **Korvaa myös pumpun asetukset** ja käytä vain tiedostoa, joka on viety nyt käyttämäsi podin aikana. A file from an earlier pod replaces your current pod session, and you will need to start a new pod.
- **An old pod session was imported by mistake:** **AAPS** keeps trying to reach that pod and you cannot activate a new one. Deactivate it; if that fails, discard it (see for example [Discarding a pod](#omnipod-dash-discard-pod) for Omnipod DASH).
```

```{admonition} Pump settings are kept unless you say otherwise
:class: note
Oletuksena tuonti ei muuta pumppuasetuksiasi: **Kokoonpano**-kohdassa valittu pumppu, sen yhdistäminen ja kaikki sen muut asetukset pysyvät tässä puhelimessa ennallaan. Valitse tuontinäytössä **Korvaa myös pumpun asetukset** vain, kun palautat asetuksia uuteen puhelimeen, jonka on määrä ottaa sama pumppu käyttöön. Settings that are not in the file are never deleted by an import.
```

1. Using the back-up copy of your APK from above, follow the instructions for a [new installation](../SettingUpAaps/TransferringAndInstallingAaps.md)

2. Launch **AAPS** and allow any requested permissions

3. Poistu ohjatusta käyttöönotosta. Tuomme kaikki tarvittavat asetukset **Asetukset**-varmuuskopiosta

4. Paina **AAPS**:n päänäkymässä **Myönnä** ja anna kaikki käyttöoikeudet, jotka on lueteltu yläreunan **Käyttöoikeuksia tarvitaan** -paneelissa

5. From the **AAPS** main screen, set the master password in [Settings > Protection](#Preferences-master-password) to the same password as you used with your back-ups.

6. Jos et ole vielä tehnyt sitä, [aseta **AAPS-kansio**](#preferences-maintenance-logdirectory): avaa **AAPS**:n päänäkymästä **valikko** (☰) > **Ylläpito** > **AAPS-kansio**.

7. Avaa **AAPS**:n päänäkymästä **valikko** (☰) > **Ylläpito** > **Vie asetukset** > kirjoita yllä asetettu pääsalasana > **OK**. This will create the preferences folder if it does not already exist on your phone.

8. Lataa **Asetukset**-tiedostosi varmuuskopio pilvipalvelustasi.

9. Siirrä tiedosto tiedostonhallinnalla (yleensä nimeltään ”Tiedostot” tai ”Omat tiedostot”) latauksista kansioon `/internal storage/AAPS/preferences`, jos **AAPS-kansio** on asetettu kansioon `/internal storage/AAPS`

10. Avaa **AAPS**:n päänäkymästä **valikko** (☰) > **Ylläpito** ja napauta **Tuo asetukset**. Select the preferences file you want to restore from (the newest is at the top). Varmista, että valitset oikean asetustiedoston: kaikki preferences-kansion (tai **Pilvi**-valinnalla pilvihakemiston) .json-tiedostot näytetään.

    ![List of settings files to import](../images/Maintenance/import_settings_files.png)

    **AAPS** shows the details of the file. Kirjoita yllä asetettu pääsalasana ja napauta **Pura salaus ja tarkista**.

11. Once the file is decrypted, decide what to do with the pump settings. Jos uusi puhelin ottaa käyttöön saman pumpun, valitse **Korvaa myös pumpun asetukset**, jolloin yhdistäminen ja pumppuasetukset tulevat tiedostosta. Leave the box unticked to keep the pump this phone is already paired with. Napauta sitten **Tuo**.

    ![Salauksesta purettu asetustiedosto, jossa on Korvaa myös pumpun asetukset -ruutu ja Tuo-painike](../images/Maintenance/import_settings_review.png)

12. **AAPS** kysyy **Otetaanko tuodut asetukset käyttöön?** ja kertoo, kuinka monta asetusta muuttuu ja, jos jätit ruudun valitsematta, kuinka monta pumppuasetusta säilyy. Mitään ei ole vielä kirjoitettu, joten **Peruuta** jättää puhelimesi täsmälleen ennalleen. Tap **OK** to apply.

    ![Apply imported settings dialog](../images/Maintenance/import_settings_apply.png)

13. **AAPS** applies the imported settings straight away, without restarting. Only the plugins whose settings changed are restarted. Tämän aikana **AAPS** näyttää **Otetaan asetuksia käyttöön…**; jos pumppu on varattu, se näyttää **Odotetaan pumppua…** ja ottaa asetukset käyttöön, kun pumppu on vapaana. If the pump is still busy after one minute, **AAPS** offers to try again. Ilmoitus **Asetukset otettu käyttöön** vahvistaa, että tuodut asetukset ovat käytössä. Any treatment you had queued while the import ran is dropped and **AAPS** tells you that it was cancelled, so nothing is sent to the pump twice.

    ![Settings applied message](../images/Maintenance/import_settings_applied.png)

Jos tiedostossa on valittu pumppu, jota tässä **AAPS**-versiossa ei ole, **AAPS** vaihtaa **Virtuaalipumppu** -pumppuun ja kertoo siitä sinulle. Valitse pumppusi uudelleen kohdassa **Kokoonpano** ja tarkista sen asetukset.

14. Vain letkuttomien pumppujen (Omnipod ja Medtrum) käyttäjät: jos valitsit **Korvaa myös pumpun asetukset** eikä **Asetukset**-varmuuskopiota ole tehty samasta podista, jota käytät nyt, sinun on käynnistettävä uusi podi, jotta insuliinin annostelu alkaa.

**Vianmääritys:** jos et pysty asettamaan aktiivista profiilia **AAPS**:n päänäkymästä, avaa vasemmasta yläkulmasta **valikko** (☰) > **Kokoonpano** > **Pumppu** > vaihda **Virtuaalipumppu** -pumppuun > vaihda sitten takaisin omaan pumpputyyppiisi

### Note for Dana RS users

- Jos valitsit **Korvaa myös pumpun asetukset**, myös pumpun yhteysasetukset tuodaan: uuden puhelimesi **AAPS** ”tuntee” pumpun jo valmiiksi eikä siksi aloita Bluetooth-hakua.
- Please pair new phone and pump manually.