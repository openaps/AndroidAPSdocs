# AAPS:n ohjattu käyttöönotto

```{contents} In this page
:backlinks: entry
:depth: 2
```

Kun käynnistät **AAPS**:n ensimmäisen kerran, ”**Ohjattu käyttöönotto**” opastaa sinua, jotta voit tehdä sovelluksen kaikki perusmääritykset nopeasti yhdellä kertaa. **Ohjattu käyttöönotto** opastaa sinua, jotta et unohda mitään tärkeää. For example, the **permission settings** are fundamental for setting up **AAPS** correctly.

Kaikkea ei kuitenkaan tarvitse määrittää valmiiksi heti ensimmäisellä kerralla, kun käytät **Ohjattua käyttöönottoa**, vaan voit helposti poistua siitä ja palata siihen myöhemmin. **Ohjatun käyttöönoton** jälkeen määrityksiä voi optimoida tai muuttaa kolmella tavalla. These will be explained in the next section. Voit siis hyvin ohittaa joitakin ohjatun käyttöönoton kohtia ja määrittää ne helposti myöhemmin.

**Ohjatun käyttöönoton** aikana ja heti sen jälkeen et ehkä huomaa **AAPS**:ssä merkittäviä näkyviä muutoksia. Jotta voit ottaa **AAPS**-loopin käyttöön, sinun on edettävä **tehtävien** mukaan ja otettava toiminnot käyttöön yksi kerrallaan. Aloitat **tehtävän 1** ohjatun käyttöönoton lopussa. You are the master of **AAPS**, not the other way around.

```{admonition} Preview Objectives
:class: note
Jos haluat tietää, miten tehtävät rakentuvat, lue [Tehtävien suorittaminen](../SettingUpAaps/CompletingTheObjectives.md), mutta palaa sitten tänne ja käy ohjattu käyttöönotto läpi ensin.

```

From previous experience, we are aware that new starters often put themselves under pressure to setup **AAPS** as fast as possible, which can lead to frustration as it is a big learning curve.

So, please take your time in configuring your loop, the benefits of a well-running **AAPS** loop are huge.

```{admonition} Ask for Help
:class: note
If there is an error in the documentation or you have a better idea for how something can be explained, you can ask for help from the community as explained at [Connect with other users](../GettingHelp/WhereCanIGetHelp.md).
```
## Welcome message

Kun ohjattu käyttöönotto avautuu, se tervehtii sinua lyhyellä tervetuloviestillä ja näyttää heti näytön alareunassa ”**Käyttöoikeuksia tarvitaan**” -paneelin (katso seuraava osio).

Kun olet myöntänyt käyttöoikeudet, paneeli sulkeutuu ja tervetulonäyttöön tulee ”**Seuraava**”-painike. Press "**NEXT**" to continue:

![Welcome](../images/setup-wizard/Wizard-Welcome.png)

## Required permissions

**AAPS** needs a few permissions to operate correctly. Ohjattu käyttöönotto kokoaa ne yhteen ”**Käyttöoikeuksia tarvitaan**” -paneeliin, ja jokaisella on oma ”**Myönnä**”-painikkeensa. Grant them one by one — the icon next to each item turns into a tick once it is done.

![Permissions](../images/setup-wizard/Wizard-Permissions.png)

### Battery optimization

Battery consumption on smartphones is a consideration, as the performance of batteries is still quite limited. Therefore, the Android operating system on your smartphone is restrictive about allowing applications to run and consume CPU time, and therefore battery power.

However, **AAPS** needs to run regularly, _e.g._ to receive the glucose readings every few minutes and then apply the algorithm to decide how to deal with your glucose levels, based on your specifications. Therefore it must be excluded from battery optimization.

Paina ”**Akun optimointi**” -kohdan vieressä ”**Myönnä**” ja valitse sitten ”Let app always run in background?” -valintaikkunassa ”**Salli**”:

![Allow Background](../images/setup-wizard/Wizard-Permissions-Battery.png)

(SetupWizard-StoragePermission)=

### AAPS Directory

**AAPS** needs to store its settings and log information on the permanent storage of your smartphone. Permanent storage means that it will be available even after rebooting your smartphone. Other information is just lost, as it is not saved to permanent storage.

Paina ”**AAPS-kansio**” -kohdan vieressä ”**Myönnä**”. This opens the file system on your phone and lets you choose where **AAPS** stores its information.

```{tip}
Choosing the default AAPS directory is recommended.</br>
Do **not** select a subdirectory of AAPS.
```

The default directory is **AAPS**, but you can use any dedicated directory of your liking. Create the directory if necessary, enter it and choose "**USE THIS FOLDER**":

![Select folder](../images/setup-wizard/Wizard-Permissions-Directory.png)

Confirm with "**ALLOW**" that you wish to grant access to **AAPS** to the selected directory:

![Allow access to the folder](../images/setup-wizard/Wizard-Permissions-Directory-Allow.png)

### Notifications

Android requires special permission for apps if they want to send you notifications.

While it is a good feature to disable notifications _e.g._ from social media apps, it is essential that you allow **AAPS** to send you notifications.

Paina ”**Ilmoitukset**” -kohdan vieressä ”**Myönnä**” ja valitse järjestelmän kehotteessa ”**Salli**”:

![Allow notifications](../images/setup-wizard/Wizard-Permissions-Notifications.png)

### Alarms and reminders

**Android 14:ssä ja uudemmissa** **AAPS** tarvitsee ”**Hälytykset ja muistutukset**” -käyttöoikeuden, jotta hälytykset voivat herättää näytön, kun **AAPS** on taustalla, ja jotta muistutukset (esimerkiksi **Automaatio**-toiminnosta) tulevat ajallaan.

This item is only shown while it is needed. Once **AAPS** is excluded from battery optimization (see above), Android grants exact alarms automatically and the item disappears. Jos kohta on edelleen luettelossa, paina ”**Hälytykset ja muistutukset**” -kohdan vieressä ”**Myönnä**”. This opens a system settings screen for **AAPS**; enable the toggle and return to **AAPS**. On Android 13 and older this item does not appear and no action is needed.

Kun kaikissa käyttöoikeuksissa näkyy valintamerkki (kolme, tai Android 14:ssä ja uudemmissa neljä), ”**Käyttöoikeuksia tarvitaan**” -paneeli sulkeutuu itsestään ja voit jatkaa painamalla tervetulonäytössä ”**Seuraava**”.

(setup-wizard-bluetooth-battery-optimisation)=
### Bluetooth battery optimization

```{admonition} Extra Android setting, not part of the Wizard
:class: note
Seuraavat ovat Androidin lisämäärityksiä, jotka tehdään ohjatun käyttöönoton ulkopuolella. Tämä ei ole yksi yllä olevista ”Myönnä”-painikkeista, mutta se on tärkeää luotettavan pumppuyhteyden kannalta.
```

Newer versions of Android have added battery optimization to the system Bluetooth application too.

As well as disabling battery optimization for **AAPS**, you will likely need to also disable this for the Bluetooth system app. Failure to do this may lead to pump connection dropouts and issues.

***NOTE: The xDrip documentation covers how to do this here: [xDrip documentation](https://navid200.github.io/xDrip/docs/BluetoothBatteryOpt.html)***

Follow these steps on Android 16; other versions will vary slightly from the provided screenshots:

1. Open Android settings and search for **Apps**, and open the Apps settings.

   ![settings_apps](../images/setup-wizard/settings_apps.png)

2. You will see the App settings, however we need to expand to see all apps, click on **See all apps** to expand.

   ![settings_apps](../images/setup-wizard/apps_not_expanded.png)

3. As the Bluetooth app is a system app, it's hidden by default, so we need to show system apps. Click on the **three dots** (⋮) on the top right (1). Then click on **Show system** (2).

   ![settings_apps](../images/setup-wizard/show_system.png)

4. Search for the `Bluetooth` app and click on `Bluetooth` and/or `Legacy Bluetooth` if both are present ensure the procedure is followed for both.

   ***NOTE: It's safe to ignore the `Bluetooth MIDI Service` this is not used by AAPS***

   ![settings_apps_1](../images/setup-wizard/apps_search_blue_13-14.png)    ![settings_apps_2](../images/setup-wizard/apps_search_blue_12.png)    ![settings_apps_3](../images/setup-wizard/apps_search_blue_15.png)

   1. On Android 12 click on `Battery`, on Android 13+ click on `App battery usage`.

   ![settings_apps_16](../images/setup-wizard/app_bluetooth.png)   ![settings_apps_12](../images/setup-wizard/app_bluetooth_12.png)

5. On Android 12+ select the `Unrestricted` option, on Android 15+ you need to expand the `Allow background usage` setting, click on the section highlighted in red to do this then follow step 6 to complete.

   ![bluetooth_settings_apps_12](../images/setup-wizard/app_bluetooth_unrestricted_12-14.png)    ![bluetooth_settings_apps_15](../images/setup-wizard/app_bluetooth_allow_background.png)

6. On Android 16 Select `Unrestricted`

   ![settings_apps](../images/setup-wizard/app_bluetooth_allow_background_unrestrict.png)

## License agreement

In the end user license agreement there is important information about the legal aspects of using **AAPS**. Please read it carefully.

If you don't understand, or can't agree to the end user license agreement please don't use **AAPS** at all!

Jos ymmärrät ja hyväksyt, paina ”**YMMÄRRÄN JA HYVÄKSYN**” -painiketta ja jatka ohjatun käyttöönoton ohjeiden mukaan:

![EULA](../images/setup-wizard/Wizard-EULA.png)

”**Seuraava**”-painike tulee näkyviin, kun olet hyväksynyt. Press "**NEXT**".

Seuraavassa näytössä, ”**Käyttöoikeudet**”, käyttöoikeudet luetellaan uudelleen. They should all show a tick, as you granted them at the start. Jos jokin puuttuu, paina sen vieressä ”**Myönnä**”. Press "**NEXT**" to continue:

![Permissions granted](../images/setup-wizard/Wizard-Permissions-Granted.png)

## Master password

As the configuration of **AAPS** contains some sensitive data (_e.g._ the access token for your Nightscout server) it is encrypted by a password you set here.

Ohjattu käyttöönotto näyttää tekstin ”**Salasanaa ei ole asetettu**”. Paina ”**Aseta**”:

![Master password not set](../images/setup-wizard/Wizard-MasterPassword-NotSet.png)

Tämä avaa ”**Suojaus**”-näkymän. Paina ”**Pääsalasana**” (näkyy tekstinä ”Salasanaa ei ole asetettu”):

![Protection](../images/setup-wizard/Wizard-Protection.png)

Enter the same password in both fields and press "**OK**":

![Password](../images/setup-wizard/Wizard-Password.png)

Go back with the arrow in the top left corner. Ohjattu käyttöönotto näyttää nyt tekstin ”**Salasana asetettu!**”:

![Master password set](../images/setup-wizard/Wizard-MasterPassword-Set.png)

```{admonition} Do not lose your Master Password
:class: danger
Please **DO NOT LOSE YOUR MASTER PASSWORD**. Make a note of it _e.g._ on Google Drive, which is a good place as it is backed up by Google for you. Your smartphone or PC can crash and you may have no actual copy. Jos unohdat pääsalasanasi, profiilimääritystesi ja **Tehtävät**-edistymisesi palauttaminen myöhemmin voi olla vaikeaa. See [How to reset the master password?](#FAQ-reset-master-password)
```

When you are done, press "**NEXT**" to go to the next screen.

(setup-wizard-import-settings)=
## Import settings

Tämä näyttö näytetään vain, jos **AAPS** löytää **AAPS**-hakemistosta aiemmin viedyt asetukset (”Tallennettuja asetuksia löytyi”), esimerkiksi kun asennat sovelluksen uudelleen tai siirryt uuteen puhelimeen.

- Jos haluat palauttaa aiemmat määrityksesi, paina ”**Tuo asetukset**” – katso [Asetusten vienti ja tuonti](../Maintenance/ExportImportSettings.md). Onnistuneen tuonnin jälkeen ohjattu käyttöönotto sulkeutuu: tuodut asetukset korvaavat jäljellä olevat vaiheet.
- Jos haluat aloittaa uusilla määrityksillä, paina ”**Seuraava**” ja jatka ohjattua käyttöönottoa.

![Import settings](../images/setup-wizard/Wizard-ImportSettings.png)

## Units (mg/dL <-> mmol/L)

Please select if your glucose values are in mg/dL or mmol/L, then press the "**NEXT**" button:

![Yksiköt](../images/setup-wizard/Wizard-Units.png)

## Display Settings

Tässä asetat sensorin glukoosinäytölle rajat ”**ALARAJA**” ja ”**YLÄRAJA**”. Näiden kahden rajan väliset glukoosiarvot näytetään tavoitealueella oleviksi. You can leave the default values (72 and 180 mg/dL) for now, and edit them later.

Valitsemasi arvot vaikuttavat vain kuvaajan esitykseen, eivät mihinkään muuhun.

Your glucose target _e.g._ is configured separately in your profile.

Your range to analyze TIR (time in range) is configured separately in your reporting server.

Adjust the marks with the "−" / "+" buttons if needed, then press the "**NEXT**" button:

![Display Settings](../images/setup-wizard/Wizard-Display.png)

(SetupWizard-synchronization-with-the-reporting-server-and-more)=
## Communication

”**Viestintä**”-näkymässä luetellaan lisäosat, joilla tietojasi ladataan, synkronoidaan ja lähetetään:

- **SMS-viestintä** – **AAPS**:n etäohjaus SMS-komennoilla
- **NSClientV3** – synchronizes your data with Nightscout using the v3 API
- **Tidepool** – uploads data to Tidepool
- **xDrip** – sends data to xDrip
- **Open Humans** – upload and donate your diabetes data to scientific projects
- **Wear** – monitor and control **AAPS** from a WearOS watch
- **Ulkoiset kumppanisovellukset** – tietojen lähetys erilaisiin ulkoisiin sovelluksiin
- **Garmin** – connection to a Garmin device

![Communication](../images/setup-wizard/Wizard-Communication.png)

Scroll down to see the rest of the list:

![Communication more](../images/setup-wizard/Wizard-Communication-More.png)

You could configure several of these now, but for the first run we will just focus on the reporting server. If you are not able to set it up at the moment, skip it for now — you can configure it later.

In this example we use Nightscout as reporting server. Tick the box on the right of "**NSClientV3**" to enable it. For Tidepool it is even simpler, as you only need your personal login information.

Kun se on käytössä, määritä se painamalla NSClientV3:n alla ”**Asetukset**”:

![NSClientV3](../images/setup-wizard/Wizard-Communication-NSClient.png)

Here you configure the Nightscout reporting server. The NSClientV3 settings are shown as one scrollable page:

![NSClientV3 settings](../images/setup-wizard/Wizard-NSClientV3.png)

Press "**Nightscout URL**" and enter your personal Nightscout server address (the URL you set up yourself, or were given by your service provider). Confirm with "**OK**".

Paina ”**Nightscoutin käyttötunniste**” ja kirjoita Nightscout-palvelimesi käyttötunniste (access token). Without this token, access will not work. If you don't have it yet, please check the documentation for setting up the reporting server.

Jätä ”**Käytä websocketeja**” käyttöön, jotta yhteys Nightscoutiin toimii reaaliajassa. Websockets are **mandatory** for remote control from **AAPSClient**, on both phones.

The remaining sections can be left at their defaults for now. They are described here so you know where to find them later:

**Hälytysasetukset** – Nightscoutin hälytykset, tiedotteet ja vanhojen tietojen raja-arvot. Leave the switches off for now; we only open them so you are aware of the options.

**Yhteysasetukset** – valitse, miten tiedot siirretään. Omaisten on otettava käyttöön ”**Käytä mobiilidataa**”, muuten hoidettavan henkilön (_esim._ lapsen) puhelin ei voi ladata tietoja Wi-Fi-verkon kantaman ulkopuolella, _esim._ koulumatkalla. Other users can disable cellular transfer to save data or battery. If in doubt, leave everything enabled.

![Connection settings](../images/setup-wizard/Wizard-NSClientV3-Connection.png)

**Lisäasetukset** – ota käyttöön ”**Kirjaa sovelluksen käynnistys**”, jos haluat nähdä Nightscoutissa, milloin sovellus käynnistyy uudelleen (hyödyllistä omaisille). Pidä ”**Luo tiedotteet virheistä**” ja ”**Luo tiedotteet hiilihydraattitarpeesta**” käytössä. Jätä ”**Käytä hidasta synkronointia**” pois päältä; sitä tarvitaan vain, jos Nightscout-palvelin käsittelee suuria tietomääriä hitaasti.

![Advanced settings](../images/setup-wizard/Wizard-NSClientV3-Advanced.png)

Go back to the list of plugins and press "**NEXT**" to go to the next screen.

## Client-ohjaus

**AAPS**-versiosta 4 alkaen **AAPSClient**-sovellusta käyttävät client-laitteet voidaan **yhdistää pariksi** tämän puhelimen (**master**) kanssa, ja ne voivat ohjata sitä Nightscoutin kautta lähetetyillä allekirjoitetuilla komennoilla. This is the new recommended way to control **AAPS** remotely — see [Master ↔ Client control](../RemoteFeatures/ClientMasterControl.md) for the full explanation and setup.

Tässä näytössä sinun ei tarvitse nyt määrittää mitään; voit yhdistää client-laitteita milloin tahansa myöhemmin kohdasta **Hallinta → Valtuutetut clientit**. Siellä lisäät client-laitteen **QR-koodilla** (se määrittää Nightscoutin myös client-laitteeseen) tai **PIN-koodilla** ja annat sille **roolin**.

- ”**Valtuutetut clientit**” – hallitse yhdistettyjä client-laitteita, joilla on lupa ohjata tätä master-puhelinta.
- ”**Tietojen vastaanotto Nightscoutista**” – suoraan Nightscoutiin syötettyjen hoitojen ja tietojen hyväksyminen (vanha, vähemmän turvallinen tapa) on nyt oletuksena pois päältä. Only open these settings if you still need it, _e.g._ to enter data through Nightscout or third-party apps.

Kun client-ohjaus on jo käytössä – [yksinkertaisessa tilassa](#preferences-simple-mode) aina – tämä puhelin on [kovennetussa tilassa](#client-master-control-hardened-mode): se ottaa muutoksia vastaan vain yhdistetyiltä client-laitteilta, joten näytössä selitetään kovennettu tila eikä tarjota ”**Tietojen vastaanotto Nightscoutista**” -asetuksia.

![Client-ohjaus](../images/setup-wizard/Wizard-ClientControl.png)

”**Tietojen vastaanotto Nightscoutista**” avaa ”**Synkronointi**”-asetukset, joissa jokaisella Nightscoutista vastaanotettavalla tietotyypillä on oma kytkimensä:

![Tietojen vastaanotto Nightscoutista -asetukset](../images/setup-wizard/Wizard-ClientControl-Synchronization.png)

Press "**NEXT**" to go to the next screen.

(setup-wizard-instance-name)=
## Who is using this phone?

Here you enter the name of the person using this phone. It tells this **AAPS** instance apart from others in reports and when synchronizing, for example if two children in your family use **AAPS**. It is also used in the names of exported settings files and shown on the watch.

It can be anything. Voit muuttaa sitä myöhemmin kohdassa **Asetukset → Yleiset → Instanssin nimi**.

Press "**NEXT**" to go to the next screen.

![Name](../images/setup-wizard/Wizard-Name.png)

## Patient type

Tässä valitset ”Potilastyyppi” -asetuksen. Se on tärkeä, koska **AAPS**-ohjelmistossa on potilaan iän mukaan erilaiset rajat. This is important for security and safety reasons.

Here is where you also configure the **maximum allowed bolus** for a meal. That is, the largest bolus you need to give to cover your typical meals. It's a security feature to help avoid accidentally overdosing when you are bolusing for a meal.

The second limit is similar in concept, but relates to the max carbohydrate intake you expect.

After setting these values, press "**NEXT**" to go to the next screen:

![Patient](../images/setup-wizard/Wizard-PatientType.png)

## Insulin

Here you configure the insulin used in your pump. New insulin profiles require a **DIA of at least 5 h**.

Avaa insuliinieditori painamalla ”**Insuliini**”-painiketta:

![Insulin](../images/setup-wizard/Wizard-Insulin.png)

Editorissa voit antaa insuliinille **lempinimen** ja asettaa sen **Huippu**-arvon (minuutteina) ja **DIA**-arvon (tunteina). Nopein tapa on ladata valmis esiasetus kohdasta ”**Lataa huippuaika lähteestä**” – valitse **Novorapid**, **Fiasp** tai **Lyumjev** – jolloin huippu täytetään puolestasi. Alareunan kuvaaja näyttää esikatselun tuloksena syntyvästä insuliinin vaikutuskäyrästä.

![Insulin editor](../images/setup-wizard/Wizard-Insulin-Novorapid.png)

Pick the preset that matches your insulin, for example **Fiasp**:

![Insulin Fiasp](../images/setup-wizard/Wizard-Insulin-Fiasp.png)

```{admonition} Use your insulin brand's preset peak
:class: danger
Please don't change the peak unless you are an expert — usually the preset values work well for each branded insulin.
```

If you are a new **AAPS** user, set **DIA** to 9 hours — see [Duration of insulin action (DIA) and peak](#Config-Builder-insulin-dia) to understand why.

```{admonition} "Insulin configuration changed" dialog
:class: note
Jos yhdistetty client-laite (_esim._ toinen puhelin) on muuttanut insuliinimäärityksiä, näkyviin tulee valintaikkuna. Lataa sen muutokset painamalla **OK** tai jatka muokkaamista painamalla **Peruuta** (seuraava tallennuksesi korvaa sen muutokset).
```

![Insulin changed](../images/setup-wizard/Wizard-Insulin-Changed.png)

Press the save icon (top right), then press "**NEXT**" to go to the next screen.

## Blood sugar source

Here you select where **AAPS** gets its glucose data from. Please read the documentation for your [BG source](../Getting-Started/CompatiblesCgms.md).

Many sources are available — scroll through the list and select the one you use:

![BG Source](../images/setup-wizard/Wizard-BGSource.png)

Kun valitset lähteen, sen kortti laajenee ja näyttää kaksi painiketta: ”**Asetukset**”, jolla säädetään tietojen vastaanottoa, ja ”**Avaa lisäosa**”, joka avaa lähteen oman näkymän. In the example below, **BYODA** is selected. Some sources have nothing to configure at this stage, so you can usually go straight to the next screen:

![BG Source settings](../images/setup-wizard/Wizard-BGSource-Settings.png)

After making your selection, press "**NEXT**" to go to the next screen.

(setup-wizard-profile)=
## Profile

Nyt siirrymme ohjatun käyttöönoton hyvin tärkeään osaan.

Please read the documentation about [profiles](../SettingUpAaps/YourAapsProfile.md) before you try to enter your profile details on the following screen.

```{admonition} Working profile required - no exceptions here !
:class: danger
An accurate profile is necessary to control the safe action of **AAPS**.

It's required that you have determined and discussed your profile with your doctor, and that it has been proven to work by successful basal rate, ISF and IC testing!

If a robot has an incorrect input it will fail - consistently. **AAPS** can only work with the information it is given. If your profile is too strong, you risk hypoglycemia, and if it is too weak, you risk hyperglycemia. 
```

Avaa profiilieditori painamalla ”**Profiili**”-painiketta:

![Profile](../images/setup-wizard/Wizard-Profile.png)

Editori avautuu tyhjänä (”Ei tietueita”). Press the "**+**" button at the bottom to create a new profile:

![Profile empty](../images/setup-wizard/Wizard-Profile-Empty.png)

You can have several profiles in the long-term if needed. We only create one here.

```{admonition} Profile only for tutorial - not for your usage
:class: note
The example profile here is only to show you how to enter data.

It is not intended to be an accurate profile or something very well optimized, because each person's needs are so different.

Don't use it for actually looping!
```

Uudessa profiilissa (esimerkiksi ”**LocalProfile1**”) on neljä välilehteä: **IC**, **ISF**, **BAS** ja **TAV**. Press the pencil next to the profile name to rename it. Fill in every tab — a tab stays red and shows an error message until it contains valid values:

![New profile with errors](../images/setup-wizard/Wizard-Profile-New-Error.png)

Press "**IC**" and enter your [IC](#your-aaps-profile-insulin-to-carbs-ratio) values. Use the "**+**" button to add more time blocks:

![IC](../images/setup-wizard/Wizard-Profile-IC.png)

Press "**ISF**" and enter your [ISF values](#your-aaps-profile-insulin-sensitivity-factor):

![ISF](../images/setup-wizard/Wizard-Profile-ISF.png)

Press "**BAS**" and enter your [basal values](#your-aaps-profile-basal-rates):

![BAS](../images/setup-wizard/Wizard-Profile-BAS.png)

Paina ”**TAV**” ja syötä verensokerin tavoitearvosi.

For open looping this target can be a wider range, as otherwise **AAPS** notifies you permanently to change the temporary basal rate or another setting, which can be exhausting.

Later, for closed looping, you will generally have only one value for top and bottom. That makes it easier for **AAPS** to hit the target and give you better overall diabetes control.

![TARG](../images/setup-wizard/Wizard-Profile-TARG.png)

When all four tabs are valid, the **save icon** (top right) becomes active. Press it to save the profile:

![Save icon](../images/setup-wizard/Wizard-Profile-SaveIcon.png)

Close the editor with the "**X**" in the top left corner. Profiilin yhteenvedossa näkyvät sitten sen nimi, päivän kokonaisbasaali (∑), yksiköt sekä IC- ja ISF-arvot kuvaajineen:

![Save](../images/setup-wizard/Wizard-Profile-Save.png)

```{admonition} Several defined but only one active profile
:class: note
You can have several profiles defined, but only one activated profile running at any given time.
```

Press the "**▶**" (activate) button at the bottom right. ”**Aktivoi**”-näkymä avautuu. As no insulin is in use yet, it first asks you to select the insulin you are using, so that the profile switch can record it. ”**Aktivoi**”-painike pysyy harmaana, kunnes teet sen:

![Select the insulin first](../images/setup-wizard/Wizard-Profile-Switch-NoInsulin.png)

Paina ”**Valitse insuliini**” ja valitse aiemmin määrittämäsi insuliini. Jätä prosenttiosuudeksi 100 % ja paina ”**Aktivoi**”:

![Activate](../images/setup-wizard/Wizard-Profile-Activate.png)

A profile switch dialog appears. In this case let it stay as preset and confirm with "**OK**":

```{admonition} Profile switch dialog
:class: note
You will learn later how to use this general dialog to handle situations like illness or sport, where you need to change your profile to suit the circumstances.
```

![Switch](../images/setup-wizard/Wizard-Profile-Switch.png)

Your profile is now active. Press "**NEXT**" to go to the next screen.

## Insulin pump

Now you select your insulin pump. Please read the documentation for your [insulin pump](../Getting-Started/CompatiblePumps.md).

Scroll the list and select your pump. Tässä esimerkissä käytämme ”**Virtuaalipumppu**” -lisäosaa, joka on hyödyllinen silloin, kun vielä opettelet etkä ole vielä yhdistänyt oikeaa pumppua:

![Pump](../images/setup-wizard/Wizard-Pump.png)

Many pumps are supported — scroll down to find yours:

![Pump more](../images/setup-wizard/Wizard-Pump-More.png)

When you select a real pump, **AAPS** asks for a confirmation, because it will copy the basal rates of your profile to the pump and overwrite the basal rates stored there. Paina ”**OK**” vain, jos **AAPS**-profiilisi basaalitasot ovat oikein; muuten paina ”**Peruuta**” ja vaihda pumppuun myöhemmin:

![Confirmation when selecting a hardware pump](../images/setup-wizard/Wizard-Pump-Confirmation.png)

Jos valitsemasi pumppu viestii Bluetoothin kautta, **AAPS** pyytää lupaa yhdistää lähellä oleviin laitteisiin, kun olet käynyt ohjatun käyttöönoton loppuun (katso [Bluetooth-käyttöoikeus](#setup-wizard-bluetooth-permission)).

If you have already set up your profile and know how to connect your pump, feel free to connect it now. Muuten jätä toistaiseksi valinnaksi **Virtuaalipumppu** – voit vaihtaa sen milloin tahansa tai poistua ohjatusta käyttöönotosta vasemman yläkulman nuolella ja antaa **AAPS**:n ensin näyttää sinulle verensokeriarvoja.

Press "**NEXT**" to go to the next screen.

## APS algorithm

Use the OpenAPS SMB algorithm as your APS algorithm. Nimestä huolimatta algoritmin SMB-toiminto on poissa käytöstä, kunnes olet tutustunut AAPS:ään ja käynyt läpi ensimmäiset tehtävät. OpenAPS SMB is newer and generally better than OpenAPS AMA anyway.

SMB is disabled at the start because the SMB feature reacts faster to a blood sugar increase, using a Super Micro Bolus instead of increasing the basal rate percentage. Because your profile is generally not as good in the beginning as it is after some experience, the feature is disabled at first.

```{admonition} Only use the older algorithm **OpenAPS AMA** if you know what you are doing
:class: note
OpenAPS AMA is the most basic algorithm which does not support micro boluses to correct high values. There might be circumstances where it is better to use this algorithm but it is not the recommendation.
```

Valitse ”**OpenAPS SMB**” ja katso tiedot painamalla ”**Asetukset**”:

![APS](../images/setup-wizard/Wizard-APS.png)

Ainoa vaihtoehto tässä on ”**Käytä dynaamista herkkyyttä**”. Leave it off and change nothing for now — just read the text.

**Tehtävien** asettamien rajoitusten vuoksi et voi tällä hetkellä joka tapauksessa käyttää ”closed loop”- etkä ”SMB”-toimintoja.

Go back and press "**NEXT**" to go to the next screen:

![APS settings](../images/setup-wizard/Wizard-APS-Settings.png)

## Sensitivity detection

Leave "**Sensitivity Oref1**" selected as the standard sensitivity plugin:

![Sensitivity](../images/setup-wizard/Wizard-Sensitivity.png)

Jos painat ”**Asetukset**”, voit tarkistaa imeytymisasetukset; oletusarvot (_esim._ 6 h:n imeytymisen katkaisuaika) sopivat toistaiseksi.

![Sensitivity settings](../images/setup-wizard/Wizard-Sensitivity-Settings.png)

Press "**NEXT**" to go to the next screen.

## Tehtävän 1 aloittaminen

Siirryt nyt tehtäviin – ne ovat edellytys **AAPS**:n muiden toimintojen käyttöön saamiselle.

Paina ”**Avaa Tehtävät**”:

![Objectives](../images/setup-wizard/Wizard-Objectives.png)

Tässä aloitamme tehtävän 1, vaikka asetuksemme eivät vielä ole täysin valmiita tämän tehtävän onnistuneeseen suorittamiseen. But this is the start.

Paina **tehtävän 1** ”**Aloita**”-painiketta:

![Tehtävät-luettelo](../images/setup-wizard/Wizard-Objectives-List.png)

The objective expands to show its individual checks. You can see that you already made some progress, while other items are still to be done:

![Objective started](../images/setup-wizard/Wizard-Objectives-Started.png)

Palaa takaisin ja viimeistele ohjattu käyttöönotto painamalla ”**VALMIS**”:

![Finish](../images/setup-wizard/Wizard-Objectives-Finish.png)

Kun olet painanut ”**VALMIS**”, siirryt **AAPS**:n päänäkymään. ”**Ilmoitus**”-paneeli voi avautua tiedotusviesteineen, esimerkiksi juuri tekemästäsi profiilin vaihdosta – poista kukin viesti painamalla sen alla ”**Hylkää**”.

Jos poistut vahingossa ohjatusta käyttöönotosta missä tahansa vaiheessa, voit joko käynnistää sen uudelleen tai muuttaa [AAPS-loopin määrityksiä](../SettingUpAaps/ChangeAapsConfiguration.md) käsin.

(setup-wizard-bluetooth-permission)=
## Bluetooth permission

If you select a pump that connects over Bluetooth (for example **Omnipod Dash**), a banner reminds you that **AAPS** needs Bluetooth permission. Voit toistaiseksi painaa ”**Hylkää**” – käyttöoikeus myönnetään, kun olet käynyt ohjatun käyttöönoton loppuun:

![Bluetooth needed](../images/setup-wizard/Wizard-Pump-Bluetooth.png)

Kun ohjattu käyttöönotto on valmis, **AAPS**:n päänäkymässä näkyy ”**Käyttöoikeuksia tarvitaan**” -paneeli. Muut käyttöoikeudet on jo myönnetty; paina ”**Bluetooth**”-kohdan vieressä ”**Myönnä**”:

![Bluetooth Grant](../images/setup-wizard/Wizard-Bluetooth-Permission.png)

Select "**Allow**" so **AAPS** can find and connect to your pump:

![Bluetooth Allow](../images/setup-wizard/Wizard-Bluetooth-Allow.png)

Jos **AAPS**-looppisi on nyt kokonaan määritetty, siirry seuraavaan osioon [”Tehtävien suorittaminen”](../SettingUpAaps/CompletingTheObjectives.md).
