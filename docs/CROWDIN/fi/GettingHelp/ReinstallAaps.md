(reinstall-aaps)=
# Reinstalling AAPS with a new keystore

Every **AAPS** apk is signed with a **keystore**. An update only installs over your current **AAPS** if it is signed with the **same keystore**: all your settings and data are then kept. That's why it is recommended to store the keystore and its password in a safe place.

If you try to install an apk signed with a different keystore than before, you will get an error message explaining that the installation failed!

(reinstall-aaps-when)=
## When do you need to reinstall?

You need to uninstall and reinstall **AAPS** when your new apk is signed with a different keystore, for example:

- You cannot find your old keystore or its password.
- You created a new keystore, for example with [Option 1 of the browser build](../SettingUpAaps/BrowserBuildKeystore.md) or **Create a new key** in [AAPS Builder](../SettingUpAaps/BrowserBuildAapsBuilder.md).
- You build on a new computer and did not copy your keystore to it.

If you still have your keystore, you don't need this page: reuse it and [update **AAPS**](../Maintenance/UpdateToNewVersion.md) in place.

(reinstall-aaps-before)=
## Before you start

- **AAPS**:n poistaminen poistaa kaikki sen asetukset, [tehtäväsi](../SettingUpAaps/CompletingTheObjectives.md) ja nykyisen pumppuyhteyden. You get them back by importing your **settings file**, so make sure you have a recent one.
- The settings file does not contain your treatment and glucose history. If you upload to [Nightscout](../SettingUpAaps/SettingUpTheReportingServer.md), you can load it back after the reinstall (step 8).
- You need your [**master password**](#Preferences-master-password): the settings file is encrypted with it. Resetting a forgotten master password does not help here: a settings file can only be imported with the password it was exported with (see [How to reset the master password?](#FAQ-reset-master-password)).
- **Omnipod and Medtrum users:** read [Tubeless pumps](#ExportImportSettings-tubeless-pumps) first. Your settings file must have been exported during the pod or patch you are wearing now.
- [Määritä tarvittaessa CGM:n tai verensokerilähteen vastaanotin](../Getting-Started/CompatiblesCgms.md) ennen kuin aloitat.

(reinstall-aaps-steps)=
## Steps

The pictures show a move from **AAPS** 3.4 (steps 1 to 3) to **AAPS** 4 (steps 6 to 8). Other versions look slightly different.

(reinstall-aaps-export)=
### 1. Export your settings

Export your settings with the **AAPS** currently installed on your phone. See [Settings Export](#ExportImportSettings-Settings-Export) for details.

**AAPS** 3.4:ssä: avaa **Ylläpito** ja napauta **Export options**. Under **User Settings**, tick **Local Storage** and tap **OK**.

*Note: you can also use [Cloud Storage](#preferences-maintenance-cloud) to have a safety backup copy: that's a good idea, but keep Local Storage for recovering settings quickly.*

![Export options with User Settings set to Local Storage](../images/ReinstallAaps/reinstall_export_options_local.png)

The button now reads **Export settings (local)**. Tap it.

![Ylläpito-näkymä ja Vie asetukset (Paikallinen) -painike](../images/ReinstallAaps/reinstall_export_settings_local.png)

**AAPS** shows the name of the file it will create. Tap **OK**, type your master password and tap **OK**.

![Export settings confirmation with the file name](../images/ReinstallAaps/reinstall_export_confirm.png)

**AAPS** 4:ssä: avaa **Ylläpito**, valitse **Vie asetukset** -kohdan vierestä **Paikallinen** ja napauta **Vie asetukset**.

(reinstall-aaps-copy)=
### 2. Copy the settings file off your phone

The file is in the **preferences** folder of your [**AAPS** directory](#SetupWizard-StoragePermission), named like `2026-10-13_222735_full.json`. Copy or upload it to an external location (i.e. your computer, cloud storage service...). The file normally stays on your phone after the uninstall, but keep a copy elsewhere in case.

(reinstall-aaps-nightscout-before)=
### 3. Synchronize with Nightscout

This step is not mandatory but recommended if you use [DynISF](#Open-APS-features-DynamicISF): it will allow you to resume directly with the current settings instead of waiting 5 days to build necessary data for the plugin. NSClient V3 needs to be [enabled and configured](../SettingUpAaps/SettingUpTheReportingServer.md).

Make sure Nightscout has all your data before you uninstall.

Avaa **NSClient**, napauta näytön alareunan **Täysi synkronointi** -painiketta ja sitten **OK**.

![NSClient screen with the Full synchronization button](../images/ReinstallAaps/reinstall_ns_fullsync_menu_before.png)

*Note: the time necessary depends on your Nightscout hosting service.*

![Full synchronization confirmation](../images/ReinstallAaps/reinstall_ns_fullsync_confirm.png)

**AAPS** then offers to clean up its database. **OK** removes data older than 3 months from the phone, which makes the synchronization much faster. **Peruuta** synkronoi siivoamatta. The phone database is deleted when you uninstall anyway, so both are fine.

![Database cleanup question](../images/ReinstallAaps/reinstall_ns_fullsync_cleanup.png)

Leave **AAPS** running until the synchronization is finished.

(reinstall-aaps-build)=
### 4. Build the new apk

[Build](../SettingUpAaps/BuildingAaps.md) a new signed apk with your new keystore and transfer it to your phone.

(reinstall-aaps-uninstall)=
### 5. Uninstall AAPS

Napauta puhelimesi kohdassa **Asetukset** > **Sovellukset** > **AAPS** **Poista asennus** ja vahvista valitsemalla **OK**.

![App info of AAPS with the Uninstall button](../images/ReinstallAaps/reinstall_uninstall_appinfo.png)

(reinstall-aaps-install)=
### 6. Install and start the new AAPS

[Install](../SettingUpAaps/TransferringAndInstallingAaps.md) the new apk and start **AAPS**. [Ohjattu käyttöönotto](../SettingUpAaps/SetupWizard.md) pyytää **AAPS**:n tarvitsemat käyttöoikeudet: napauta jokaisen kohdalla **Myönnä**. This also turns [battery optimization](#setup-wizard-bluetooth-battery-optimisation) off again.

![Ohjatun käyttöönoton Permissions Required -luettelo](../images/ReinstallAaps/reinstall_permissions.png)

Valitse kohtaan **AAPS-kansio** sama **AAPS**-kansio kuin aiemmin (se, jossa on **preferences**-kansio), napauta **Käytä tätä kansiota** ja **Salli**.

![Selecting the existing AAPS folder](../images/ReinstallAaps/reinstall_aaps_directory.png)

Kun **AAPS** löytää viedyt asetuksesi, ohjattu käyttöönotto näyttää [Tallennettuja asetuksia löytyi](#setup-wizard-import-settings) -näkymän, jossa voit tuoda ne. Voit myös sulkea ohjatun toiminnon ja tuoda asetukset **Ylläpito**-näkymästä alla kuvatulla tavalla.

(reinstall-aaps-import)=
### 7. Import your settings

If the settings file is no longer on your phone, copy it back to the **preferences** folder of your **AAPS** directory.

Avaa valikko (☰) > **Ylläpito**, valitse **Tuo asetukset** -kohdan vierestä **Paikallinen** ja napauta **Tuo asetukset**.

![Ylläpito-näkymä ja Tuo asetukset](../images/ReinstallAaps/reinstall_maintenance_import.png)

The list shows each file with its **AAPS** version and how old it is. Choose the file you exported in step 1.

![List of settings files to import](../images/ReinstallAaps/reinstall_import_file_list.png)

You don't need to set a master password in the new **AAPS** first. Kirjoita kenttään **Salauksen purkamisen salasana** pääsalasana, jota käytit viennissä, ja napauta **Pura salaus**. Ilmoitus **Tiedosto salattiin eri salasanalla** on odotettu: uusi **AAPS** ei vielä tunne salasanaasi. The import restores it with your other settings.

![Decryption password for the settings file](../images/ReinstallAaps/reinstall_import_password.png)

Valitse **Korvaa myös pumpun asetukset**: ilman sitä pumppuasi ja sen asetuksia ei palauteta. Omnipod and Medtrum users: only tick it if the file was exported during your current pod or patch (see [Tubeless pumps](#ExportImportSettings-tubeless-pumps)).

![Korvaa myös pumpun asetukset valittuna](../images/ReinstallAaps/reinstall_import_replace_pump.png)

Napauta **Tuo**, sitten **OK** ottaaksesi asetukset käyttöön ja vielä **OK** ilmoituksessa **Asetukset otettu käyttöön**.

![Apply imported settings confirmation](../images/ReinstallAaps/reinstall_import_apply.png)

(reinstall-aaps-nightscout-after)=
### 8. Get your history back from Nightscout

Avaa valikko (☰) > [**Kokoonpano**](../SettingUpAaps/ChangeAapsConfiguration.md) > **Viestintä** ja napauta **NSClientV3**-kohdan alla **Avaa lisäosa**. Tarkista, että tilana näkyy **Yhdistetty**. If it doesn't, see [Troubleshooting NSClient](TroubleshootingNsClient.md).

![Communication with the NSClientV3 Open plugin button](../images/ReinstallAaps/reinstall_ns_open_plugin.png)

Napauta näytön alareunan **Täysi synkronointi** -painiketta ja **OK**. The database is new, so you can answer the cleanup question either way.

![NSClientV3 screen with the Full synchronization button](../images/ReinstallAaps/reinstall_ns_fullsync_menu_after.png)

**AAPS** loads your data from Nightscout. The log shows **Full sync finished** when it is done.

![NSClientV3 log with Full sync finished](../images/ReinstallAaps/reinstall_ns_fullsync_finished.png)

(reinstall-aaps-check)=
### 9. Check and keep looping

Check that your pump is connected and your CGM values arrive, then keep on looping.

(reinstall-aaps-afterwards)=
## Afterwards

Always keep using your new keystore from now on, and store it with its password somewhere safe, off your phone. See [Creating back-ups](../Maintenance/ExportImportSettings.md).
