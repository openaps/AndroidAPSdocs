# AAPS:n määrittäminen Wear OS -kelloon

The instructions below apply to the **AAPS Wear** apk that you need to build. If you haven’t built it yet, see the linked guide [here](../WearOS/BuildingAapsWearOS.md). When building, make sure to use the same keystore file that you used for the phone **AAPS** apk.

You can also use some of the information for the **AAPSClient** and **PumpControl** **Wear** apk. Each **Wear** app will communicate with its matching phone app. For example: the **AAPSClient Wear** app can be used to display **AAPSClient** data and not **AAPS** data. Kun useita client-versioita (**AAPSClient**, **AAPSClient2**, **AAPSClient3**) on asennettu rinnakkain, kunkin ruuduissa on pieni otsikko kyseisen version korostusvärillä, jotta erotat ne toisistaan pyyhkäistessäsi.

## Wear OS Versions and compatibility

(wearos-watchface-changes)=

### Wear OS watch face changes (impact on AAPS watchfaces)

```{admonition} Why newer Wear OS watches break AAPS watchfaces
:class: warning

In June 2025 Google [announced changes](https://android-developers.googleblog.com/2025/06/upcoming-changes-to-wear-os-watch-faces.html) that phase out the legacy watch face engine (the AndroidX / Wearable Support Library, or "WSL", engine) in favour of the newer declarative **Watch Face Format**. The **AAPS** custom watchfaces are built on the legacy engine, so the newer the Wear OS version, the more likely an AAPS watchface is to misbehave or stop working.

Tämä koskee nimenomaan **kellotauluja** — AAPS:n **komplikaatioihin**, ruutuihin ja etäohjaustoimintoihin muutos ei vaikuta. It is also why **a firmware/system update on a Wear OS watch can break AAPS watchfaces**, and a watch cannot be rolled back to an older Wear OS version afterwards. If your AAPS watchface currently works, **disable automatic watch updates**.
```

The table below summarises how Google's change affects the AAPS (legacy-engine) watchfaces by Wear OS version:

| Wear OS version         | Base Android | API level | Impact on AAPS (legacy) watchfaces                                                                                                                                                                         |
| ----------------------- | ------------ | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wear OS 6               | Android 16   | 36        | **Vanhat kellotaulut eivät ole enää käytettävissä** — AAPS asentaa niiden sijaan [Watch Face Format -kellotaulun](#wearos-aaps-v4-watchface): mukautetun kellotaulusi tai AAPS V4 -komplikaatiokellotaulun |
| Wear OS 5               | Android 14   | 34        | **Vakava** — aktiivinen (vuorovaikutteinen) tila ei usein toimi, komplikaatiot jäätyvät, animaatiot pysähtyvät                                                                                             |
| Wear OS 4               | Android 13   | 33        | **Moderate** — throttling, missed updates, partial failures                                                                                                                                                |
| Wear OS 3.0 / 3.2 / 3.5 | Android 11   | 30        | **Low** — legacy engine still supported                                                                                                                                                                    |

Jos kellossasi on versio, jossa AAPS-kellotaulut eivät toimi luotettavasti, voit sen sijaan näyttää AAPS:n tiedot **komplikaatioina** yhteensopivassa kellotaulussa tai käyttää [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler)-sovellusta komplikaation kanssa. Tiedot sille lähettää **AAPS**:n lisäosa [Ulkoiset kumppanisovellukset](#external-companion-apps). On **Wear OS 6 and newer**, AAPS installs a replacement watchface built in the new format — see below.

(wearos-aaps-v4-watchface)=

### Wear OS 6 and newer — the watchface AAPS installs

Watches running **Wear OS 6 or newer** cannot run the classic AAPS watchfaces as watchfaces. For these watches the AAPS watch app brings two watchfaces built in Google's new **Watch Face Format**. Wear OS lets an app install only **one** watchface, so you choose which of the two is on the watch:

- **Mukautettu kellotaulu** (oletus): näyttää mukautetun kellotaulun, jonka latasit puhelimesta **Lataa kellotaulu** -toiminnolla (katso [AAPS-kellotauluun vaihtaminen](#WearOS_changing-to-AAPS-watchface)). The watch draws your design as a picture, so every existing custom watchface works. Mukautetun kellotaulun mahdolliset komplikaatiopaikat **eivät ole käytettävissä** tässä kuvassa, koska Wear OS toimittaa komplikaatioiden tiedot vain oikealle kellotaululle. Long-press the face to reach its one setting: whether the always-on display shows a plain clock or your own design, dimmed.
- **Komplikaatiokellotaulu** (**AAPS V4** -kellotaulu): sen **seitsemässä komplikaatiopaikassa** on **valmiiksi AAPS:n tiedot**: verensokeriarvo, IOB, COB, [VS-kuvaaja-komplikaatio](#Watchfaces-complications), basaalitaso / tilapäinen tavoite sekä **Käyttötila**-kuvake vasemmassa yläpaikassa (napauta sitä vaihtaaksesi loopin tilaa kellosta). Tap the time at the top to open the watch's alarm app. You can change what each slot shows in the watch face editor.

Valinta tehdään puhelimessa: avaa **Wear**-lisäosa ja valitse kohdassa **Kelloon asennettu kellotaulu** toinen kahdesta. This card is only shown while a Wear OS 6 or newer watch is connected. **AAPS** asks you to confirm, because the watch replaces its face immediately. Kun vaihdat pois **Komplikaatiokellotaulusta**, myös kellotaulun muokkaimessa muuttamasi komplikaatiot palautuvat oletusarvoihin, ja vahvistusikkuna kertoo siitä. Kun **Komplikaatiokellotaulu** on valittuna, mukautetun kellotaulun painikkeet piilotetaan ja niiden sijaan näytetään kellotaulun esikatselu. Jos lataat mukautetun kellotaulun, kun **Komplikaatiokellotaulu** on valittuna, **AAPS** muistuttaa sinua vaihtamaan kohtaan **Mukautettu kellotaulu**, jotta näet sen kellossa.

- The selected watchface is **installed and activated automatically** the first time the AAPS watch app runs on such a watch, and it is **updated automatically** together with the watch app.
- Jos poistit kellotaulun, kellon AAPS-sovelluksen **päävalikon** alaosaan ilmestyy kohta **Asenna kellotaulu** — asenna kellotaulu uudelleen napauttamalla sitä.

Kun yhdistettynä on kello, jossa on Wear OS 5 tai vanhempi, **Kelloon asennettu kellotaulu** -korttia ei näytetä lainkaan (sen käyttämä mekanismi vaatii Wear OS 6:n); perinteiset kellotaulut toimivat niissä kuten ennenkin.

(wearos-complications-watchface-setup)=

### Komplikaatiokellotaulu — suositellut asetukset

**Komplikaatiokellotaulussa** on seitsemän komplikaatiopaikkaa. Paina kellotaulua pitkään, napauta **Muokkaa** (Customize) ja valitse kullekin paikalle tietolähde. Paikat on numeroitu kuten kellotaulun muokkaimessa: **1** vasen, **2** keski, **3** oikea, **4** kuvaaja, **5** ala, **6** vasen ylä ja **7** oikea ylä.

| Default setup                                                                                 | Alternative setup                                                                                          |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| ![Komplikaatiokellotaulu, oletusasetus](../images/wearos/complications_watchface_default.png) | ![Komplikaatiokellotaulu, vaihtoehtoinen asetus](../images/wearos/complications_watchface_alternative.png) |

| Slot | Position  | Default                                                                                   | Alternative                                        |
| ---- | --------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------- |
| 1    | Left      | IOB-kuvake                                                                                | CoB & IoB                                          |
| 2    | Centre    | Verensokeri                                                                               | Verensokeri                                        |
| 3    | Right     | COB-kuvake                                                                                | Basaalitaso & tavoite                              |
| 4    | Kuvaaja   | VS-kuvaaja                                                                                | VS-kuvaaja                                         |
| 5    | Bottom    | Basaalitaso & tavoite                                                                     | Lähettävän laitteen/puhelimen akku                 |
| 6    | Top-left  | Käyttötila                                                                                | Käyttötila                                         |
| 7    | Top-right | Lähettävän laitteen/puhelimen akku tai sovelluksen pikakuvake **AAPS: hälytyksen torkku** | Sovelluksen pikakuvake **AAPS: hälytyksen torkku** |

**AAPS: hälytyksen torkku** -pikakuvake valitaan kellon omista **Sovelluksen pikakuvake** (App shortcut) -komplikaatioista. Sen napauttaminen torkuttaa puhelimessa soivan hälytyksen.

```{tip}
Ota kellossa käyttöön **Aina päällä -näyttö** (Always-on display) (**Asetukset** > **Näyttö**). The watchface then keeps showing your glucose when the wrist is down, instead of a blank or a plain clock.
```

```{admonition} No complication data while the watch is locked
:class: note
Jos kohdassa **Asetukset** > **Turvallisuus ja yksityisyys** (Security and privacy) on asetettu **Lukitustyyppi** (Lock type), kello piilottaa komplikaatioiden tiedot lukittuna, ja kellotaulussa näkyy tyhjiä paikkoja, kunnes avaat lukituksen. Jotta tiedot pysyvät näkyvissä, poista samasta valikosta käytöstä **Piilota tiedot** (Hide information).
```

### Wear OS 3

Install the **AAPS Wear** apk using [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV), Easy Fire Tools (described below) or ADB.  
No limitation in **AAPS Wear** operations.

(BuildingAapsWearOs-WearOS5)=

### Wear OS 4 and Wear OS 5

Example: Galaxy Watch 4, 5, 6, 7 and Ultra or Pixel Watch that have **not** been updated to Wear OS 6 yet. Tarkista versio kohdasta **Asetukset** > **Tietoja kellosta** > **Ohjelmisto** (Settings > About watch > Software).

Install the **AAPS Wear** apk using [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) (for Wear OS 5 follow [this video](https://www.youtube.com/watch?v=yef_qGvcCnk)). All **AAPS Wear** functions work, but the classic **AAPS** watchfaces are limited as described in the table above: throttled on Wear OS 4, often failing on Wear OS 5.

```{admonition} Wear OS 5
:class: warning
On Wear OS 5 the AAPS watchface has to be selected with Wear Installer 2 right after installing the Wear app: the installer offers the **AAPS (Custom)** watchface at the end of the installation. If you accidentally switch to another watchface, repeat the installation. Kellotaulun asetusten (Tumma, Taustan värinen erotin jne.) muuttaminen ei ehkä ole mahdollista.

If the classic watchface currently works for you, **disable automatic watch updates**: the next firmware update is likely to break it. If you update to Wear OS 6 anyway, read the section above: **AAPS** then installs its own watchface in the new format.
```

Jos kellotaulu on liian epäluotettava, harkitse sen sijaan [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler)-sovellusta komplikaation kanssa. Se vaatii, että [Ulkoiset kumppanisovellukset](#external-companion-apps) -lisäosa on otettu käyttöön **AAPS**:ssä.

### Wear OS 6 and newer

Example: Galaxy Watch 4 and newer with One UI 8 Watch, Pixel Watch after the 2025 update. Most Galaxy and Pixel watches have received this update.

Install the **AAPS Wear** apk using [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV). The classic watchfaces are not available; **AAPS** installs the watchface selected on the phone automatically, see [the watchface AAPS installs](#wearos-aaps-v4-watchface). No limitation in **AAPS Wear** operations.

## How to set up a Samsung Galaxy Watch 4 smartwatch with **AAPS**

This section assumes you are totally new to Smartwatches, and gives you basic orientation of a popular watch, the **Galaxy Watch 4**, followed by a step-by-step guide to setup **AAPS** on the watch.

_This guide was written for a Galaxy Watch running Wear OS 3._ On Wear OS 4 and later the watch asks for a **pairing code** when a phone or computer connects over ADB. Wear Installer 2 and the terminal procedure [below](#BuildingAapsWearOs-WearOS5-TShoot) both support it.

Here are basic setup guides for the [Galaxy Watch 5](https://www.youtube.com/watch?v=Y5upzOIxwTU) and [Galaxy Watch 6](https://www.youtube.com/watch?v=D6bq20KzPW0)

## Basic smartwatch familiarity

After basic setup of your watch according to the video above, go to the playstore on the phone and download the following apps: "Galaxy Wearable", “Samsung” and either “Easy Fire tools” or "Wear Installer 2".

There are plenty of 3rd party YouTube videos which will help you with getting familiar with your new smartwatch, for example:

[https://www.youtube.com/watch?v=tSVkqWNmO2c](https://www.youtube.com/watch?v=tSVkqWNmO2c)

The app “Galaxy Wearable” also has an instruction manual section in it. Open galaxy wearable on the phone, search for the watch, attempt to pair the watch with the phone. Depending on your version, this may prompt you to install one more app, “galaxy watch 4 plugin”, from the playstore (takes a while to download). Install this on the phone, and then attempt to pair the watch and phone again in the wearable app. Go through a series of menus and tick various preferences.

## Setting up a Samsung account

You need to make sure that the email account you use to set up the Samsung account has a date-of-birth such that the user is age 13+, as otherwise the Samsung permissions are really difficult to approve. If you have given your child under 13 a Gmail account and are using that email address, you cannot simply change it to an adult account. One way around this is to modify the current date-of-birth to make the current age 12 years and 364 days old. The following day, the account will be converted to an adult account, and you can progress with the setup of the Samsung account.

(remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)=

## Transferring the **AAPS** Wear app onto your **AAPS** phone

Loading the Wear.apk from Android Studio to your phone can be done either by:

a)  using a USB cable to put the **AAPS** wear apk file onto the phone, and then “side-load” it to the watch. Transfer Wear.apk to the phone via USB into the downloads folder; or

b)  cut and paste Wear.apk from Android Studio onto your Gdrive.


To side-load AAPS onto the watch You can use either: 1) Wear Installer 2 2) Easy Fire tools 3) Android Debug Bridge (ADB) Here we recommend Wear Installer 2, because the instructions and process in the video are so clear and well-explained. If Wear Installer 2 does not work for you, try Easy Fire Tools or ADB, both described below.

### Using Wear Installer 2 to side-load **AAPS** Wear from the phone onto the watch

 ![Wear Installer 2 app icon](../images/wearos/wear_installer2_icon.png)

Wear Installer 2, developed by [Malcolm Bryant](https://www.youtube.com/@Freepoc) can be downloaded from Google Play onto your phone and can be used to side-load the AAPS wear app onto the watch. The app includes a handy ‘how to sideload’ [video.](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV)

```{tip}
For Wear OS 5 watches follow [this video](https://www.youtube.com/watch?v=yef_qGvcCnk).
See troubleshooting tips [below](#BuildingAapsWearOs-WearOS5-TShoot).
```

This provides all the necessary detail (best to open the video on a separate device so you can watch it while setting up the phone).

Kuten videossa mainitaan, poista valmiina kellosta käytöstä ADB-virheenkorjaus (ADB debugging), jotta älykellon akku ei tyhjene.

Alternatively, but not for Wear OS 5, you can:

### Use Easy Fire tools to side-load the **AAPS** wear on the watch

1)   Download _[Easy Fire Tools](https://play.google.com/store/apps/details?id=de.agondev.easyfiretools&hl=en)_ from the Play Store onto phone

![image](../images/wearos/easyfire01.png)

2)  Make yourself a developer in the watch (once set up and connected to phone):

Siirry kohtaan **Asetukset** > **Järjestelmä** > **Tietoja** > **Versiot** (Settings > System > About > Versions; valikoiden nimet vaihtelevat kellomerkin mukaan — joissakin kelloissa se on **Tietoja kellosta** > **Ohjelmistotiedot** > **Ohjelmistoversio**).

![image](../images/wearos/easyfire02.png)

Napauta nopeasti useita kertoja kohtaa **Koontiversio** (Build number) tai **Ohjelmistoversio** (Software version), kunnes ilmoitus kertoo, että olet nyt kehittäjä.

![image](../images/wearos/easyfire03.png)

Palaa kohtaan **Asetukset** > **Järjestelmä**: siellä näkyy nyt uusi valikko **Kehittäjäasetukset** (Developer options).

Ota kohdassa **Kehittäjäasetukset** käyttöön **ADB-virheenkorjaus** (ADB debugging) ja **Langaton virheenkorjaus** (Wireless debugging) ja vahvista kehotteet. Langaton virheenkorjaus näyttää sitten kellon kohdan **IP-osoite ja portti** (IP address & Port), esimerkiksi: **192.168.1.214** : 5555. You only need the IP address (here **192.168.1.214**), not the port number after the colon. Note that the IP address can change, for example every time you change to a new phone handset for AAPS.

![image](../images/wearos/easyfire04.png)

STEP 3)     Enter IP address _e.g._ **192.168.1.214** into Easy Fire tools on the phone (go into the left hamburger, settings and enter the IP address).

![image](../images/wearos/easyfire05.png)

Then click the plug socket icon on the top right. It will turn green when connected.

![image](../images/wearos/easyfire06.png)


STEP 4) Follow the instructions [here](https://wearablestouse.com/blog/2022/01/04/install-apps-apk-samsung-galaxy-watch-4/?utm_content=cmp-true) to side-load (i.e. transfer)  aaps-wear.apk onto the smartwatch using Easy Fire tools


![image](../images/wearos/easyfire07.png)


(BuildingAapsWearOs-WearOS5-TShoot)=

### Using the terminal
Connect your smartwatch and computer to the same Wi-Fi network.

- To install ADB download it from: https://developer.android.com/tools/releases/platform-tools
- Open a terminal.
- For Windows, create a new folder named `adb` under your disk `C:`. Open the `platform-tools-latest-windows.zip` file you downloaded above. Copy all files inside `platform-tools` to `C:\adb` and open this folder with a command prompt (right click and Open in Terminal). Type the command below to set the path to the folder where ADB is located: `setx PATH "%PATH%;C:\adb"`
- For Mac instead of installing manually you can use homebrew: `brew install android-platform-tools`

On the watch:
- Siirry kohtaan Asetukset → Tietoja kellosta → **Ohjelmistotiedot** (Settings → About watch → Software Information)
- Napauta Ohjelmistoversio-kohtaa (Software version) 7 kertaa, kunnes näet ilmoituksen kehittäjätilan käyttöönotosta (Developer mode enabled).
- Siirry kohtaan Asetukset → Kehittäjäasetukset (Settings → Developer options). Ota käyttöön **ADB-virheenkorjaus** (ADB debugging)
- Siirry kohtaan Asetukset → Kehittäjäasetukset → Langaton virheenkorjaus → **Muodosta laitepari uuden laitteen kanssa** (Settings → Developer options → Wireless debugging → Pair new device)

You will see a Wi-Fi pairing code and IP address and port appearing:

![Watch screen showing the Wi-Fi pairing code and IP address and port](../images/wearos/watch_wifi_pairing_code.png)

- In the terminal: `adb pair ipaddress:port` E.g. `adb pair 10.10.1.125:36299`
- You will be asked for the pairing code. Enter it.
- You will see a response:<br> `Successfully paired to 10.10.1.125:36299 [guid=adb-RXXXW20LMKJY-eh5zBj]`<br>
- In the terminal type: <br>`adb devices`.<br> You should see something like:<br> `List of devices attached`<br> `10.10.1.125:36299  offline`<br> `adb-RFAW20LMKJY-eh5zBj._adb-tls-connect._tcp   device`<br>

- Now go to the folder on your computer where the Wear apk is and type<br> `adb install wear-full.apk` <br>with wear-full.apk replaced by the name of your apk file.
- You will see:<br> `Performing Streamed Install`<br> `Success`


(wear-os-5-troubleshooting)=

### General troubleshooting recommendations for Wear OS 5

- Do not use Wi-Fi Tethering. That won't work.
- Sinun ei tarvitse ottaa ADB-virheenkorjausta (adb debugging) käyttöön puhelimessa (vain kellossa). Poista ADB-virheenkorjaus (adb debugging) käytöstä puhelimessa.
- Make sure you are connecting to your local network where phone and watch can see each other (do not use your Wi-Fi guest network to connect).
- Make sure both watch and phone are on the same network and Wi-Fi device. Especially Wi-Fi repeaters or access points may create problems.
- Make sure to be near your main router, then restart both phone and watch.

**Pairing :**

- Kello: Langaton virheenkorjaus (Wireless Debugging): kirjoita IP-osoite muistiin.
- Wear Installer: Enter the IP in the Wear Installer app.
- Valitse Muodosta laitepari (Pair new) ja kirjoita muistiin näytetty yhdistämiskoodi ja porttinumero.
- Wear Installer: enter the pairing code + space + port number.
- Wear installer should report pairing was successful. If it does not, exit the Wear Installer, then try again.

Once paired you should be able to install the AAPS wear apk:

- Exit/close, then restart Wear Installer.
- Kirjoita Langaton virheenkorjaus (Wireless debugging) -näkymästä muistiin IP-osoite ja porttinumero ja tarkista tai syötä ne Wear Installeriin.
- Note: the port number is different from the one used for pairing!

## Setting up the connection between the watch and the phone from **AAPS**

The final step is to configure **AAPS** on the phone to interact with **Wear.apk** on the watch. To do this, enable the Wear plugin:

* Go to the **AAPS** app on the phone

* Avaa vasemman yläkulman **valikko** (☰) ja siirry kohtaan **Kokoonpano** > **Viestintä**

* Tick the **Wear** box

![Kokoonpano > Viestintä, Wear käytössä](../images/v4/Configuration/configuration_communication_wear.png)

Jos haluat antaa boluksia tai tehdä muita toimintoja kellosta, ota käyttöön myös **Wear-ohjaus** kohdassa [Asetukset > Wear](#preferences-wear).

Jos haluat vaihtaa toiseen **AAPS**-kellotauluun, paina kellon aloitusnäytössä kellotaulua pitkään ja napauta **Muokkaa** (Customize). Then swipe right until you get to all the **AAPS**  faces.

If the **AAPS** Wear.apk has been successfully side-loaded onto the smartwatch, it will look like this:


![Wear plugin showing the connected Galaxy Watch, and the AAPS app on the watch](../images/wearos/wear_apk_installed.png)


Joissakin älykelloissa, kuten Samsung Galaxyssa, Samsung Galaxyn lisäominaisuuksien (Advanced Features) asetuksen ”Etäyhteys” (Remote Connection) on oltava **päällä**, jotta **Wear.apk**:ta ja **AAPS**:ää voi käyttää etänä Wi-Fin kautta.

![Galaxy Wearable, lisäominaisuudet (Advanced features), etäyhteys (Remote connection) päällä](../images/wearos/galaxy_wearable_remote_connection.png)

(wear-os-watch-phone-communication)=

### Troubleshooting the **AAPS** watch- **AAPS** phone communication

1.  If EasyFire tools does not connect or if you are receiving ‘authorisation failed’ > check IP address has been correctly entered.
2.  Check that the smartwatch is connected to the internet (and not just connected to the phone via Bluetooth).
3.  Check that the **AAPS** Phone and smartwatch are paired or linked in Samsung app.
4.  It may also help to do a hard restart of Phone and smartwatch (meaning turning phone on and off)
5.  Jos olet onnistunut lataamaan Wear.apk:n puhelimeesi, mutta et saa verensokeritietoja, _tarkista_, että olet asentanut kelloon oikean **AAPS**:n Wear-apk:n: selainrakennuksen kellosovellus on tiedosto `aaps-wear-….apk`, katso [Wear-sovelluksen rakentaminen](../WearOS/BuildingAapsWearOS.md). If the file you installed is any of the following: a) an **AAPSClient** Wear apk (while the phone runs **AAPS**); b) a `.aab` file; or c) a file with the word ‘debug’ in its name, you have not selected the correct Wear OS apk during the build.
6.  Check that your router is not isolating the devices from one another.

More troubleshooting tips can be found [here](https://freepoc.org/wear-installer-help-page/#:~:text=If%20you%20are%20having%20problems,your%20phone%20and%20your%20watch.)

(WearOS_changing-to-AAPS-watchface)=

## Changing to an AAPS Watchface on your WearOS watch

There are a number of watchfaces available in the standard build of the AAPS Wear OS APK build. Once you have installed the AAPS Wear APK on your watch, they will be available. Here are the steps for selecting one:

1. Paina kellossasi (oletuksena WearOS) pitkään nykyistä kellotaulua, jolloin kellotaulun valintanäyttö avautuu. Vieritä aivan oikealle, kunnes näet painikkeen ”Lisää kellotaulu” (Add Watch Face), ja valitse se

![Kellotaulun valintanäyttö ja Lisää kellotaulu (Add watch face) -painike](../images/wearos/watchface_add.png)

2. Vieritä luetteloa, kunnes löydät kohdan ”AAPS (Custom)” (kellosta riippuen asennettujen sovellusten kellotaulut näkyvät osiossa ”Ladatut” (Downloaded) tai sovelluksittain ryhmiteltyinä), ja napsauta kuvan keskeltä lisätäksesi sen nykyisten kellotaulujen pikaluetteloosi. Don't worry about the current appearance of the "AAPS (Custom)" watchface, we will select your preferred skin in the next step.

![List of AAPS watchfaces, with AAPS (Custom)](../images/wearos/watchface_list_aaps.png)

3. Avaa nyt AAPS puhelimessasi ja avaa Wear-lisäosa: **Kokoonpano** > **Viestintä** > **Wear** > **Avaa lisäosa** (valitse ensin **Wear**, jos se ei ole käytössä).

![Wear-lisäosa ja Mukautettu kellotaulu -kortti](../images/wearos/wear_plugin_custom_watchface.png)

4. Napsauta painiketta ”Lataa kellotaulu” ja valitse haluamasi kellotaulu

![Valitse mukautettu kellotaulu -luettelo](../images/wearos/select_custom_watchface.png)

5. Check your watch, the "AAPS (Custom)" watchface should now be displaying the skin that you have selected. Give it a few seconds to refresh. The **Wear** screen on the phone now shows the name of the loaded watchface and a preview of it. **Kellotaulun tiedot** näyttää kellotaulun tiedot ja sen sisältämät kentät, ja **Lisää kellotauluja** avaa [vaihtosivuston](../ExchangeSiteCustomWatchfaces/index.md), josta voit ladata muita mukautettuja kellotauluja. Voit nyt mukauttaa komplikaatioita ym. painamalla kellotaulua pitkään ja painamalla sitten kellotaulun kuvan alla olevaa painiketta ”Muokkaa” (Customize).

```{admonition} Complications on a custom watchface
:class: note
Mukautetun kellotaulun muodon versiolla 3.0 tai uudemmalla tehdyissä mukautetuissa kellotauluissa voi olla enintään viisi komplikaatiopaikkaa, joiden sijainnin ja koon kellotaulu määrittää (**Komplikaatioiden asettelu**). Paina kellossa kellotaulua pitkään, napauta **Muokkaa** (Customize) ja napauta kohtia **Komplikaatio 1**–**Komplikaatio 5** valitaksesi kunkin paikan tietolähteen. Samat rivit näkyvät kellon AAPS-sovelluksessa kohdassa **Asetukset** > **AAPS(Custom)**; rivin napauttaminen avaa saman valitsimen. **Komplikaatiotyypin etusija** määrää, suosiiko paikka arvoa tai mittaria, tekstiä vai kuvaketta, kun tietolähde tarjoaa useita. A changed priority only applies the next time you pick a data source for that slot.

These slots only work on watches running **Wear OS 5 or older**, where the custom watchface runs as a real watchface. **Wear OS 6:ssa ja uudemmissa** mukautettu kellotaulu näytetään kuvana ilman komplikaatiopaikkoja, eikä yllä olevia vaiheita 1 ja 2 tarvita: varmista, että puhelimen **Wear**-lisäosassa on kohdassa **Kelloon asennettu kellotaulu** valittuna **Mukautettu kellotaulu** (katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface)).
```

## AAPSv2 watchface - Legend

![Legend AAPSv2 watchface](../images/wearos/Watchface_Legend.png)

A - time since last loop run

B - CGM reading

C - minutes since last CGM reading

D - change compared to last CGM reading (in mmol or mg/dL)

E - average change CGM reading last 15 minutes

F - phone battery

G - basal rate (shown in U/h during standard rate and in % during TBR)

H - BGI (blood glucose impact) -> the degree to which BG “should” be rising or falling based on insulin activity alone.

I - carbs (carbs on board | e-carbs in the future)

J - insulin on board (from bolus | from basal)
