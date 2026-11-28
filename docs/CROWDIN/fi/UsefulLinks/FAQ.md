# FAQ for loopers

How to add questions to the FAQ: Follow these [instructions](../SupportingAaps/HowToEditTheDocs.md)

## General

### Can I just download the AAPS installation file?

No. There is no downloadable apk file for AAPS. You have to [build](../SettingUpAaps/BuildingAaps.md) it yourself. Here's the reason why:

AAPS is used to control your pump and give insulin. Under current regulations in Europe, all systems classed as IIa or IIb are medical devices that require regulatory approval (a CE mark) which needs various studies and sign offs. Distributing an unregulated device is illegal. Similar regulations exist in other parts of the world.

This regulation is not restricted just to sales (in the meaning of getting money for something) but applies to any distribution (even giving away for free). Building a medical device for yourself is the only way to use the app within these regulations.

That’s why apks aren’t available.

(FAQ-how-to-begin)=

### How to begin?

Start with [Preparing to start with AAPS](../Getting-Started/PreparingForAaps.md): it walks you through everything below in more detail.

First of all, you have to **get loopable hardware components**:

* A [supported insulin pump](../Getting-Started/CompatiblePumps.md), 
* an [Android smartphone](../Getting-Started/Phones.md) (Apple iOS is not supported by AAPS - you can check [iOS Loop](https://loopkit.github.io/loopdocs/)) and
* a [continuous glucose monitoring system](../Getting-Started/CompatiblesCgms.md). 

Secondly, you have to **setup your software components**: [AAPS](../SettingUpAaps/BuildingAaps.md), [CGM/FGM source](../Getting-Started/CompatiblesCgms.md) and a [reporting server](../SettingUpAaps/SettingUpTheReportingServer.md).

Thirdly, you have to learn and **understand the OpenAPS reference design to check your treatment factors**. The founding principle of closed looping is that your [basal rate and carb ratio](../SettingUpAaps/YourAapsProfile.md) are accurate. All recommendations assume that your basal needs are met and any peaks or troughs you're seeing are a result of other factors which therefore require some one-off adjustments (exercise, stress etc.). The adjustments the closed loop can make for safety have been limited (see maximum allowed temporary basal rate in [OpenAPS Reference Design](https://openaps.org/reference-design/)), which means that you don't want to waste the allowed dosing on correcting a wrong underlying basal. If for example you are frequently low temping on the approach of a meal then it is likely your basal needs adjusting. You can use [Autotune](#autotune-how-autotune-calculates-adjustments) to consider a large pool of data to suggest whether and how basals and/or ISF need to be adjusted, and also whether carb ratio needs to be changed. Or you can test and set your basal the [old-fashioned way](https://integrateddiabetes.com/basal-testing/).

### What practicalities of looping do I have?

#### Password protection

If you don't want your settings to be easily changed, you can protect them with a password, a PIN or your phone's biometric authentication (fingerprint, face). Avaa **Asetukset** > **Suojaus** > **Asetusten suojaus** ja valitse suojauksen tyyppi. You can also protect the whole app or only boluses in the same place. See [Settings protection](#Preferences-settings-protection) for details.

#### Android Wear Smartwatches

Jos annat bolukset tai muutat asetuksia AAPS:n kellosovelluksella, jokainen pyyntö on vahvistettava kellossa: lähettämisen jälkeen kello näyttää yhteenvedon ja **VAHVISTA**-painikkeen. See [Remote control from a Wear OS watch](../RemoteFeatures/RemoteControlWearOS.md).

(FAQ-disconnect-pump)=

#### Disconnect pump

If you take your pump off for showering, bathing, swimming, sports or other activities you must let AAPS know that no insulin is delivered to keep IOB correct.

Pumpun voi irrottaa AAPS:n päänäkymän [loop-kuvakkeella](#AapsScreens-loop-status): paina sitä ja valitse **Irrota pumppu** ja tarvitsemasi kesto. If the activity takes longer than planned, press the icon again and pick a new duration: you don't need to reconnect first. See [Disconnecting the pump for showering or activity](#pumps-cannulas-disconnecting) for how to avoid a lack of insulin during long disconnections.

#### Recommendations not only based on one single CGM reading

For safety, recommendations made are based on not one CGM reading but the average delta. Therefore, if you miss some readings it may take a while after getting data back before AAPS kicks in looping again.

#### Further readings

There are several blogs with good tips to help you understand the practicalities of looping. Some of them are no longer online: the links below marked "archived copy" open a saved copy on the Internet Archive.

    * [Fine-tuning Settings](https://web.archive.org/web/20171029031305/http://seemycgm.com/2017/10/29/fine-tuning-settings/) See my CGM (archived copy)
    * [Why DIA matters](https://web.archive.org/web/20231130035027/http://seemycgm.com/2017/08/09/why-dia-matters/) See my CGM (archived copy)
    * [Limiting meal spikes](https://diyps.org/2016/07/11/picture-this-how-to-do-eating-soon-mode/) #DIYPS
    * [Hormones and autosens](https://web.archive.org/web/20170902081839/http://seemycgm.com/2017/06/06/hormones-2/) See my CGM (archived copy)
    

(what-emergency-equipment-is-recommended-to-take-with-me)= (FAQ-emergency-equipment)=

### What emergency equipment is recommended to take with me?

You have to have the same emergency equipment with you like every other T1D with insulin pump therapy. When looping with AAPS it is strongly recommended to have the following additional equipment with or near to you:

* Battery pack and cables to charge your smartphone, watch and (if needed) BT reader or Link device
* Pump batteries
* Pääsy varmuuskopioihisi sekä puhelimessa että pilvessä (esim. Google Drive, Dropbox), jotta voit ottaa AAPS:n uudelleen käyttöön toisessa puhelimessa (katso [Varmuuskopioiden luominen ja palauttaminen](../Maintenance/ExportImportSettings.md)): 
  * the current [apk](../SettingUpAaps/BuildingAaps.md) of AAPS and of any other apps you use (e.g. xDrip, Juggluco, BYODA).
  * your keystore file (from building the apk) and its password,
  * your latest settings export files from AAPS and your other apps,
  * your **AAPS** master password: you cannot import the settings file without it. If you forgot it, see [How to reset the master password?](#FAQ-reset-master-password)

(FAQ-organize-backups)=

#### How to organize my backups?

Vie asetukset hyvin säännöllisesti: jokaisen podin tai säiliön vaihdon jälkeen, kun olet muuttanut profiiliasi, kun olet suorittanut tehtävän, jos vaihdat pumppua… Vaikka mikään ei muuttuisi, vie asetukset kerran kuukaudessa. Keep several old export files.

**AAPS** can do this for you: it can export your settings automatically (for example with an [Automation](#ExportImportSettings-Automating-Settings-Export) after each pod change) and save the export directly to a cloud folder (Google Drive). Katso [Varmuuskopioiden luominen ja palauttaminen](../Maintenance/ExportImportSettings.md).

### How can I safely and securely attach the CGM/FGM?

You can tape it. There are several pre-perforated 'overpatches' for common CGM systems available (search Google, eBay or Amazon). Some loopers use the cheaper standard kinesiology tape or rocktape.

You can fix it. You can also purchase upper arm bracelets that fix the CGM/FGM with a band (search Google, eBay or Amazon).

## APS algorithm

### Why does OpenAPS AMA show "dia: 3" even though I have a different DIA in my profile?

Kun **OpenAPS AMA** on valittu kohdassa **Kokoonpano** > **APS**, **Avaa lisäosa** näyttää algoritmille lähetetyt tiedot. Sen **Profiili**-osiossa `dia` on aina 3.0 tai vähemmän:

![OpenAPS AMA plugin screen with dia 3.0 in the profile data](../images/screens/openaps_ama_plugin.png)

In AMA, DIA actually doesn't mean the 'duration of insulin acting'. It is a parameter, which used to be connected to the DIA. Now, it means, 'in which time should the correction be finished'. It has nothing to do with the calculation of the IOB. In OpenAPS SMB, there is no need for this parameter any longer.

## Other settings

### Nightscout settings

(FAQ-nsclient-blocked)=

#### AAPSClient (or AAPS) does not upload data: "Blocked by…". What can I do?

The NSClient status shows why no data is sent:

* **Estetty yhteysasetusten vuoksi**: yhteysasetukset eivät salli nykyistä yhteyttä. For example, you are on cellular data but only Wi-Fi is allowed, or you are not on one of the allowed Wi-Fi networks (SSIDs).
* **Estetty latausasetusten vuoksi**: yhteysasetukset sallivat synkronoinnin vain puhelimen latautuessa (tai vain akkuvirralla), eikä niin ole juuri nyt.
* **Ei yhteyttä**: puhelimella ei ole internetyhteyttä.

Tarkista [NSClientin yhteysasetukset](#Preferences-nsclient): **Käytä mobiilidataa**, **Käytä verkkovierailua**, **Käytä WiFi-yhteyttä**, **WiFi SSID**, **Synkronoi akkuvirralla** ja **Synkronoi latauksen aikana**.

### CGM settings

(FAQ-advanced-filtering)=

#### Miksi AAPS sanoo ”SMB aina ja hiilihydraattien jälkeen poistettu käytöstä, koska aktiivinen verensokerilähde ei tue edistynyttä suodatusta”?

**Ota SMB aina käyttöön** ja **Ota SMB käyttöön hiilihydraattien jälkeen** ovat käytettävissä vain [luotetun verensokeritietojen lähteen](#GettingStarted-TrustedBGSource) kanssa: sensorin ja CGM-sovelluksen, joka pystyy kertomaan **AAPS**:lle, mistä sensorista lukemat tulevat. With any other BG source, **AAPS** switches these two options off and shows this message. Check the list of trusted sources and, if your sensor is listed, make sure you use one of the CGM apps shown for it. Katso myös [Verensokeritietojen tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md).

### Pump

#### Batteries

Looping can reduce the pump battery faster than normal use because the system interacts through Bluetooth far more than a manual user does. It is best to change battery at 25% as communication becomes challenging then. You can set warning alarms for pump battery by using the PUMP_WARN_BATT_P variable in your Nightscout site. Tricks to increase battery life include:

* reduce the length of time the LCD stays on (within pump settings menu)
* reduce the length of time the backlight stays on (within pump settings menu)
* select notification settings to a beep rather than vibrate (within pump settings menu)
* paina pumpun painikkeita vain uudelleenlatausta varten, ja katso koko historia, pariston varaus ja säiliön insuliinimäärä AAPS:stä.
* AAPS app may often be closed to save energy or free RAM on some phones. When AAPS is reinitialized at each startup it establishes a Bluetooth connection to the pump, and re-reads the current basal rate and bolus history. This consumes battery. Voit selvittää, tapahtuuko näin, ottamalla käyttöön asetuksen **Kirjaa sovelluksen käynnistys** NSClientin kohdassa **Lisäasetukset**: Nightscout saa tapahtuman jokaisesta AAPS:n uudelleenkäynnistyksestä, mikä helpottaa ongelman seuraamista. To reduce this happening, turn off battery optimization for AAPS so that the phone stops closing it down: see [battery savings](#FAQ-battery-savings) below.
* clean battery terminals with alcohol wipe to ensure no manufacturing wax/grease remains.
* for [Dana R/RS pumps](../CompatiblePumps/DanaRS-Insulin-Pump.md) the startup procedure draws a high current across the battery to purposefully break the passivation film (prevents loss of energy while in storage) but it doesn't always work to break it 100%. Joko poista paristo ja aseta se takaisin 2–3 kertaa, kunnes näytössä näkyy 100 %, tai käytä paristoavainta oikosulkeaksesi pariston hetkeksi ennen asettamista: kosketa sillä molempia napoja sekunnin murto-osan ajan.
* see also more tips for [particular types of battery](#Accu-Chek-Combo-Tips-for-Basic-usage-battery-type-and-causes-of-short-battery-life)

#### Changing reservoirs and cannulas

The reservoir must be changed directly on the pump, then the change is recorded in **AAPS**. Follow the step-by-step [guide for changing the pump reservoir and cannula](#pumps-cannulas-changing-reservoir-and-cannula).

### Wallpaper

You can find the AAPS wallpaper for your phone on the [phones page](#Phones-phone-wallpaper).

### Daily usage

Many of the situations below can be prepared once as a [scene](#scenes): a preset that switches profile, temp target and other settings with one tap. **AAPS** tarjoaa valmiita malleja, esimerkiksi *Liikunta*, *Uni*, *Alkoholi* tai *Kylpeminen*.

#### Hygiene

(what-to-do-when-taking-a-shower-or-bath)=

##### What to do when taking a shower or bath?

You can remove the pump while taking a shower or bath. For this short period of time you may not need it, but you should tell AAPS that you've disconnected so that the IOB calculations are correct. See [description above](#FAQ-disconnect-pump). [Tilannepohja](#scenes) *Kylpeminen* tekee tämän puolestasi.

#### Work

Depending on your job, you may choose to use different treatment factors on workdays. As a looper you should consider a [profile switch](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md) for your typical working day. For example, you may switch to a profile higher than 100% if you have a less demanding job (e.g. sitting at a desk), or less than 100% if you are active and on your feet all day. You could also consider a high or low temporary target or a [time shift of your profile](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) when working much earlier or later than regular, or if you work different shifts. You can also create a second profile (e.g. 'home' and 'workday') and do a daily profile switch to the profile you actually need, or save your workday settings as a [scene](#scenes).

### Leisure activities

(FAQ-sports)=

#### Sports

You have to rework your old sports habits from pre-loop times. If you simply consume one or more sports carbs as before, the closed loop system will recognize them and correct them accordingly.

So, you would have more carbohydrates on board, but at the same time the loop would counteract and release insulin.

When looping you should try these steps:

* Tee [profiilin vaihto](#ProfileSwitch-change-percentage) alle 100 %:iin: napauta profiilin nimeä päänäkymässä, napauta pyöreää **▶**-painiketta ja aseta sitten **Prosenttiosuus** ja **Kesto**.
* Set an [activity temp target](#TempTargets-activity-temp-target) above your standard target. Kun prosenttiosuus on alle 100 % ja kesto on asetettu, samassa **Aktivoi**-näkymässä on **Tilapäinen tavoite / Aktiivisuus** -kytkin, joka käynnistää molemmat kerralla.
* Jos käytät SMB:tä, varmista, että [”Ota SMB käyttöön korkealla tilapäisellä tavoitteella”](#Open-APS-features-enable-smb-with-high-temp-targets) ja [”Ota SMB aina käyttöön”](#Open-APS-features-enable-smb-always) ovat pois päältä.

Pre- and post-processing of these settings is important. Tee muutokset ajoissa ennen liikuntaa ja ota huomioon lihasten glykogeenivarastojen täyttymisen vaikutus.

[Tilannepohjat](#scenes) *Liikunta* ja *Liikunnan jälkeinen yö* kokoavat nämä asetukset yhteen, joten voit käynnistää ne yhdellä napautuksella. If you do sports regularly at the same time (i.e. sports class in your gym) you can consider using [automation](../DailyLifeWithAaps/Automations.md) to start the profile switch and TT, or the scene. Location based automation might also be an idea but makes preprocessing more difficult.

The percentage of the profile switch, the value for your activity temp target and best time for the changes are individual. Start on the safe side if you are looking for the right value for you (start with lower percentage and higher TT).

#### Sex

You can remove the pump to be 'free', but you should tell AAPS so that the IOB calculations are correct. See [description above](#FAQ-disconnect-pump).

#### Drinking alcohol

Drinking alcohol is risky in closed loop mode as the algorithm cannot predict the alcohol influenced BG correctly. You have to check out your own method for treating this using the following functions in AAPS:

* Deactivating closed loop mode and treating the diabetes manually or
* setting high temp targets and deactivating UAM to avoid the loop increasing IOB due to an unannounced meal or
* do a [profile switch](#ProfileSwitch-change-percentage) to noticeably less than 100% 

[Tilannepohja](#scenes) *Alkoholi* on lähtökohta, jota voit muokata oman tapasi mukaan.

When drinking alcohol, you always have to have an eye on your CGM to manually avoid a hypoglycemia by eating carbs.

#### Sleeping

##### How can I loop during the night without mobile and Wi-Fi radiation?

Many users turn the phone into airplane mode at night. If you want the loop to support you when you are sleeping, proceed as follows (this will only work if your CGM app runs on the same phone as AAPS, such as xDrip, Juggluco or BYODA; it will NOT work if you get the BG-readings via Nightscout):

1. Turn on airplane mode in your mobile.
2. Wait until the airplane mode is active.
3. Turn on Bluetooth.

You are not receiving calls now, nor are you connected to the internet. But the loop is still running.

Some people have discovered problems with local broadcast (AAPS not receiving BG values from xDrip) when phone is in airplane mode. In xDrip, go to Settings > Inter-app settings > Identify receiver and enter `info.nightscout.androidaps`.

![xDrip Basic Inter-app Settings Identify receiver](../images/xDrip_InterApp_NS.png)

Jos haluat yöksi eri asetukset (esimerkiksi korkeamman tavoitteen), [tilannepohja](#scenes) *Uni* on hyvä lähtökohta.

#### Traveling

##### How to deal with time zone changes?

With Dana R and Dana R Korean you don't have to do anything. For other pumps see [time zone traveling](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md) page for more details.

### Medical topics

#### Hospitalization

If you want to share some information about AAPS and DIY looping with your clinicians, you can print out the [guide to AAPS for clinicians](../UsefulLinks/ClinicianGuideToAaps.md).

#### Medical appointment with your endocrinologist

##### Reporting

You can either show your Nightscout reports (https://YOUR-NS-SITE.com/report) or check [Nightscout Reporter](https://nightscout-reporter.zreptil.de/).

## Frequent questions on Discord and their answers...

### My problem is not listed here.

See [where to get help](../GettingHelp/WhereCanIGetHelp.md). If you found the solution yourself, **remind us to add it to this list!**

### Building and installing

(FAQ-build-errors)=

#### I have problems, errors building the app.

Please check the troubleshooting page for the way you build **AAPS** (see [Building AAPS](../SettingUpAaps/BuildingAaps.md)):

* building with a browser: [Browser build: troubleshooting](#aaps-ci-troubleshooting),
* building with Android Studio: [Troubleshooting Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md).

(FAQ-build-error-file-name-too-long)=

#### Build error: file name too long

This error can happen when building with Android Studio: the build stops with an error stating the file name is too long. Possible solutions: Move your sources to a directory closer to the root directory of your drive (e.g. "C:\src\AndroidAPS").

From Android Studio: Make sure "Gradle" is done syncing and indexing after opening the project and pulling from GitHub. Execute a Build->Clean Project before doing a Rebuild Project. Execute File->Invalidate Caches and Restart Android Studio.

(FAQ-running-dev-version)=

#### Alert: Running dev version. Closed loop is disabled

**AAPS** shows this message when you run a development (dev) version without engineering mode: in a dev version, closed loop only works in engineering mode.

The dev version is meant for testing, not for actual looping: read [Development branch](../AdvancedOptions/DevBranch.md) before going further.

To turn on engineering mode:

1. Place a file named `engineering_mode` in the `extra` subfolder of your AAPS directory (the folder you chose in the setup wizard, usually `AAPS/extra`). Any file will do as long as it is properly named.
2. Restart **AAPS** so that it finds the file.

Hint: Make a copy of an existing logfile and rename it to "engineering_mode" (note: no file extension!).

### Objectives

#### Olen jumissa tehtävässä ja tarvitsen apua.

Lue ensin [Tehtävien suorittaminen](../SettingUpAaps/CompletingTheObjectives.md). If you are still stuck, screen capture the question and answers and post them on the Discord AAPS channel. Don't forget to tell which options you choose (or not) and why. You'll get hints and help but you'll need to find the answers.

### Settings, passwords and backups

(FAQ-reset-master-password)=

#### How to reset the master password?

If you forgot your master password, you can reset it to your pump's serial number:

1. Create an empty file named `PasswordReset` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`).
2. Restart **AAPS**. Pumpun on oltava yhdistettynä: **AAPS** näyttää ”Odotetaan pumppua…” ja sen on luettava pumpun sarjanumero 30 sekunnin kuluessa.
  
  Käynnistä uudelleen sulkemalla **AAPS** kohdasta **valikko** (☰) > **Poistu** ja avaamalla se sitten uudelleen. **AAPS** only looks for the file when it starts from scratch. Closing the screen or swiping the app away is not enough, because **AAPS** keeps running in the background. Jos ”Odotetaan pumppua…” ei tule näkyviin, käytä **AAPS**:n Androidin **Sovelluksen tiedot** -näkymässä **Pakota lopetus** -toimintoa tai käynnistä puhelin uudelleen. Installing your current **AAPS** apk again over the installed app also works: it keeps your settings.

3. **AAPS** näyttää ”Salasana asetettu!”: pääsalasanasi on nyt **pumpun sarjanumero**. The `PasswordReset` file is deleted automatically.

4. Avaa **Asetukset** > **Suojaus** > **Pääsalasana** ja aseta uusi salasana.

If the pump is not reached in time, nothing changes: check the pump connection and try again.

This only resets the master password. A settings, application or bolus password or PIN is not reset, but you can always use the master password instead of them.

    {admonition} Old settings files
    :class: warning
    Settings files exported with the old master password can only be imported with that old password.

(FAQ-where-are-settings-files)=

#### Where can I find settings files?

Settings files are stored in the `preferences` subfolder of the AAPS directory you chose in the [setup wizard](#SetupWizard-StoragePermission) (for example `/internal storage/AAPS/preferences`). If you set up a cloud folder (Google Drive), your exports can also be saved there. Katso [Varmuuskopioiden luominen ja palauttaminen](../Maintenance/ExportImportSettings.md).

WARNING: Make sure not to lose your password as without it you will not be able to import an encrypted settings file!

(FAQ-import-settings-earlier-versions)=

#### How do I import settings from earlier versions of AAPS into AAPS v3 or v4 ?

You can only import settings (in AAPS v3 or v4) that were exported using AAPS v2.8x or later. If you were using a version of AAPS older than v2.8x or you need to use setting exports older than v2.8x, then you need to install AAPS v2.8 first. Import the older settings of v2.x in v2.8. After checking that all is OK, you can export settings from v2.8. Install the current AAPS version and import v2.8 settings in it.

If you use the same key to build the old and the new version, you won't even have to import settings. You can install the new version over the old one.

Uusia tehtäviä on lisätty. You'll need to validate them.

(FAQ-delete-treatments)=

#### Where can I delete treatments?

Avaa **valikko** (☰) ja valitse **Hoitohistoria**. Long press an entry to select it, tap more entries if needed, then tap the **trash can** icon and confirm. Katso [Hoitohistoria](#aaps-screens-treatments).

### Phone and connection problems

(FAQ-aaps-stops)=

#### AAPS stops everyday around the same time.

* Google Play Protect may shut down **AAPS** every morning on some phones. If this happens, go to the Google Play options and disable **Google Play Protect**.
* Check for "cleaning" apps (ie CCleaner etc) and uninstall them.
* Turn off all battery optimizations for **AAPS** (see [battery savings](#FAQ-battery-savings) below).

(FAQ-battery-savings)=

#### How to configure battery savings?

Your phone may suspend **AAPS** and related apps (CGM app, Bluetooth) when you are not using it. Silloin **AAPS** ei voi tehdä työtään, ja Bluetooth-yhteydet sensoriin ja pumppuun (tai RileyLinkiin) voivat katketa, mikä aiheuttaa ”Pumppu ei ole tavoitettavissa” -hälytyksiä ja tiedonsiirtovirheitä.

Turn off battery optimization for **AAPS**, your CGM app (e.g. xDrip) and the Bluetooth system app. The way to do this depends on the phone's brand, model and Android version:

* see [Battery optimization](#generaltroubleshooting-android-related-issues) for Pixel, Samsung and Huawei phones,
* avaa **AAPS**:ssä **valikko** (☰) > **Tietoja** ja napauta **Don't kill my app?**, tai muille merkeille käy sivustolla [Don't kill my app](https://dontkillmyapp.com/).

If you are not sure that battery savings cause your problem, you can temporarily turn off all battery savings on the phone: your battery will drain faster, but you will quickly see if the problem goes away.

(FAQ-pump-unreachable-alerts)=

#### Pump unreachable alerts several times a day or at night.

Your phone may be suspending **AAPS** or even Bluetooth, causing it to lose the connection to the pump or RileyLink (see [battery savings](#FAQ-battery-savings) above).

Voit myös muuttaa, milloin hälytys annetaan: paina päänäkymän oikeassa yläkulmassa olevaa **Asetukset**-kuvaketta (ratas) ja valitse sitten **Paikalliset hälytykset** > **Pumpun yhteyskatkon raja** (30–300 minuuttia). Check your pump's page: some recommend a value, e.g. 120 minutes for [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md).

(FAQ-link-unresponsive)=

#### My link/pump/pod is unresponsive (RL/OL/EmaLink…)

With some phones, there are Bluetooth disconnects from the Links (RL/OL/EmaLink).

Some also have non responsive Links (AAPS says that they are connected but the Links can't reach or command the pump).

Kokeile ensin pumppunäkymän **Nollaa RileyLink** -painiketta (katso pumppusi sivu: [Medtronic](#MedtronicPump-what-to-do-if-i-loose-connection-to-rileylink-and-or-pump), [Omnipod Eros](#OmnipodEros-reset-rileylink-config-notes)). If this does not help, the easiest way to get all these parts working together is:

1. Power off the Link.
2. Sulje **AAPS** (**valikko** (☰) > **Poistu**).
3. Long press the **AAPS** icon, open the Android **App info**, tap **Force stop**, then **Storage** > **Clear cache** (do NOT clear storage/data!).
4. Rarely some phones may need a reboot here. You can try without reboot.
5. Power on the Link.
6. Start **AAPS**.
7. Napauta pumppunäkymässä **Yhdistä RileyLink pariksi** ja valitse Link-laitteesi uudelleen.

### Remote control

(FAQ-aapsclient)=

#### Configuring and Using the AAPSClient remote app

**AAPSClient** is a separate app that lets a caregiver follow and control **AAPS** remotely. Since **AAPS** v4, controlling **AAPS** from AAPSClient needs a one-time pairing between the two apps. See:

* [The AAPSClient app](#aapsclient-app): installing, first start and pairing,
* [Master ↔ Client control](#client-master-control): what can be controlled and how pairing works,
* [AAPSClient on a smartwatch](#remotecontrol-smartwatches).

(FAQ-hardened-mode)=

#### Treatments I enter on the Nightscout website are not applied

That is [hardened mode](#client-master-control-hardened-mode). While client control is on — always in Simple Mode — **AAPS** takes changes only from paired clients, not from the Nightscout website or other apps. Enter them on a paired **AAPSClient** instead.

### Alerts and warnings

#### I have a red warning badge (red triangle) / AAPS won't enable closed loop / Loop stays in LGS / I had a yellow triangle

The red warning badge on the BG source shortcut is a security feature in AAPS. See [BG warning sign](#aaps-screens-bg-warning-sign) for the full explanation.

A red warning badge on the BG source shortcut in the bottom bar (the red triangle of older versions) means that you have duplicate BGs and AAPS can't calculate precisely the deltas. A closed loop is switched to **Low Glucose Suspend** mode: it still reduces or suspends your basal to protect you against lows, but it gives no correction insulin. You need to delete one BG of each duplicated value in order to clear the warning. Tap the shortcut to open your [BG source screen](#aaps-screens-bg-source): the duplicate is highlighted in red. Long press one line you want to delete, check one of each lines that are doubled and tap the trash icon. You may need to reset the AAPS databases if there are too many double BGs. In this case, you'll also lose stats, IOB, COB, selected profile.

Once the warning is gone, AAPS does not go back to **Closed Loop** by itself. Press the loop icon on the main screen and select **Closed Loop** again.

Ongelman mahdollinen syy: xDrip ja/tai NS täydentää verensokeriarvoja jälkikäteen (backfill).

The yellow triangle of older versions meant unstable delay between each BG reading (BGs not received every 5 min regularly, or missing BGs), which often happens with Libre or after a G6 transmitter change. **AAPS** 4 no longer shows it: it recalculates the values in the background and the loop works correctly.

### Omnipod DASH

(FAQ-move-dash-pod)=

#### Can I move an active DASH Pod to another phone?

The Pod state is included in the exported settings, so an active Pod can be moved to another phone by exporting the settings right before the move and importing them on the other phone. This is not officially supported and there is a risk of losing the Pod: if possible, try it when your Pod is about to expire.

Read these sections first:

* [Asetusten vienti ja tuonti](#omnipod-dash-export-import) Omnipod DASH -sivulla ja [Letkuttomat pumput](#ExportImportSettings-tubeless-pumps): valitse uudessa puhelimessa **Korvaa myös pumpun asetukset** ja käytä tiedostoa, joka on viety nykyisen podisi ollessa käytössä,
* [Discarding a pod](#omnipod-dash-discard-pod), to remove the Pod from the old phone afterwards. Keep the old phone in airplane mode until the Pod is discarded, so that the two phones never talk to the Pod at the same time.