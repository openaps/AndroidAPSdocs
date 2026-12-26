# xDrip-asetukset

Jos et ole vielä ottanut sitä käyttöön, lataa ja asenna uusin xDrip-versio [xDripin julkaisusivulta](https://github.com/NightscoutFoundation/xDrip/releases).

Poista akun optimointi käytöstä ja salli taustatoiminta xDrip-sovellukselle.

## Perusasetukset kaikille CGM- & FGM-järjestelmille

### Poista Nightscout-lähetys käytöstä

Älä anna minkään muun sovelluksen lähettää tietoja (verensokeriarvoja ja hoitotapahtumia) Nightscoutiin.

→ Hamburger Menu (1) → Settings (2) → Cloud Upload (3) → Nightscout Sync (REST-API) (4) → kytke `Enabled` **OFF**-tilaan (5)

![xDripin perusasetukset 1](../images/xDrip_Basic1.png)

#### Poista automaattinen kalibrointi ja hoitotietojen käsittely käytöstä

Varmista, että `Automatic Calibration` (7) on poistettu käytöstä. Jos `Automatic Calibration` -valintaruutu on valittuna, ota `Download treatments` (6) kerran käyttöön, poista sitten `Automatic Calibration` -valintaruudun valinta ja poista `Download treatments` taas käytöstä.

![xDripin perusasetukset 2](../images/xDrip_Basic2.png)

Napauta `Extra Options`(8)

    {admonition} Turvallisuusvaroitus
    :class: warning
    Sinun on poistettava xDripistä käytöstä ”Upload treatments”, muuten hoidot voivat kahdentua Nightscoutissa ja AAPSClientissa, mikä johtaa niissä vääriin COB- ja IOB-arvoihin.

Poista `Upload treatments`(9) käytöstä ja varmista, että **ET** käytä asetusta `Back-fill data` (11).

Myös asetus `Alert on failures` kannattaa poistaa käytöstä (10). Muuten saat hälytyksen 5 minuutin välein, jos Wi-Fi- tai matkapuhelinverkossa on ongelmia tai palvelin ei ole käytettävissä.

![xDripin perusasetukset 3](../images/xDrip_Basic3.png)

### **Inter-app Settings** (broadcast, lähetys sovellusten välillä)

Jos käytät AAPS:ää, sinun on otettava lähetys (broadcast) käyttöön xDripin Inter-App settings -asetuksissa, jotta tiedot välitetään AAPS:lle.

→ Hamburger Menu (1) → Settings (2) → Inter-app settings (3) → Broadcast locally **ON** (4)

Jotta arvot ovat AAPS:ssä samat kuin xDripissä, ota käyttöön `Send the displayed glucose value` (5).

Ota käyttöön Compatible Broadcast (6).

![xDripin perusasetukset 4](../images/xDrip_Basic4.png)

Jos olet lisäksi ottanut käyttöön xDripissä asetuksen `Accept treatments` ja AAPS:n xDrip-lisäosassa asetuksen `Enable broadcasts to xDrip`, xDrip saa AAPS:ltä tiedot insuliinista, hiilihydraateista ja basaalitasosta.

Jos otat käyttöön asetuksen `Accept Calibrations`, xDrip käyttää AAPS:n kalibrointeja. Ole varovainen, kun käytät tätä toimintoa Dexcom-sensoreiden kanssa: lue ensin [tämä](https://navid200.github.io/xDrip/docs/Calibrate-G6.html).

Muista poistaa Import Sounds käytöstä, jotta xDrip ei soita äänimerkkiä aina, kun AAPS lähettää basaalin tai profiilin muutoksen.

![xDripin perusasetukset 5](../images/xDrip_Basic5.png)

(xdrip-identify-receiver)=

#### Identify receiver (vastaanottajan tunnistus)

- Jos paikallisessa lähetyksessä (local broadcast) on ongelmia (AAPS ei saa verensokeriarvoja xDripistä), siirry kohtaan → Hamburger Menu (1) Settings (2) → Inter-app settings (3) → Identify receiver (7) ja kirjoita AAPS:lle `info.nightscout.androidaps` (jos käytät PumpControl-varianttia, kirjoita sen sijaan `info.nightscout.aapspumpcontrol`!!).
- Huomio: automaattinen korjaus muuttaa joskus i-kirjaimen isoksi kirjaimeksi. Sinun **on käytettävä vain pieniä kirjaimia**, kun kirjoitat `info.nightscout.androidaps` (tai `info.nightscout.aapspumpcontrol` PumpControlille). Iso I estäisi sovellusta saamasta verensokeriarvoja xDripistä.
    
    ![xDrip Basic Inter-app Settings Identify receiver](../images/xDrip_InterApp_NS.png)

## AAPS:n käyttö kalibrointiin xDripissä

- Jos haluat kalibroida AAPS:n kautta, siirry xDripissä kohtaan Settings → Interapp Compatibility → Accept Calibrations ja valitse ON. 
- Voit myös tarkistaa asetukset kohdassa Settings → Less Common Settings → Advanced Calibration Settings.

## Dexcom-sensorit

Kaikki itse Dexcom-sensoriin ja -lähettimeen liittyvä (käynnistys, pysäytys, vaihto, kalibrointi, vianmääritys) on kuvattu ja pidetään ajan tasalla [xDripin Dexcom-dokumentaatiossa](https://navid200.github.io/xDrip/docs/Dexcom_page.html). Noudata niitä ohjeita sensorin osalta; xDripin ja **AAPS**:n yhdistävät asetukset (kuvattu yllä tällä sivulla) ovat ainoa AAPS:ään liittyvä osa.

### Dexcom G6 ja ONE

- Määritä xDrip [suositeltujen asetusten](https://navid200.github.io/xDrip/docs/G6-Recommended-Settings.html) mukaan.
- Dexcom G6- ja ONE-lähettimet voivat olla yhtä aikaa yhteydessä Dexcomin näyttölaitteeseen (tai vaihtoehtoisesti t:slim-pumppuun) ja yhteen puhelimesi sovellukseen.
- Kun xDrip vastaanottaa tiedot lähettimeltä, poista ensin Dexcom-sovellus. **xDripiä ja Dexcom-sovellusta ei voi yhdistää lähettimeen samanaikaisesti!**
- Jos tarvitset Clarityä ja haluat hyödyntää xDripin toimintoja, käytä [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app) -sovellusta paikallisella lähetyksellä (local broadcast) xDripiin, tai käytä xDripiä rinnakkaissovelluksena (Companion app), joka vastaanottaa ilmoitukset virallisesta Dexcom-sovelluksesta (verensokerilukemat voivat viivästyä).

#### Sensorin uudelleenkäynnistykset

- Nykyisten lähettimien kanssa xDrip käyttää aina lähettimen [omaa algoritmia (native algorithm)](https://navid200.github.io/xDrip/docs/Native-Algorithm.html); sitä ei ole syytä poistaa käytöstä.
- [Ennakoivat uudelleenkäynnistykset (preemptive restarts)](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) toimivat vain vanhoissa lähettimissä (laiteohjelmisto 1.6.5.25 tai vanhempi), joissa niitä tarvitaan estämään sensorin pysähtyminen 10 päivän jälkeen. Uudet (Firefly) lähettimet jättävät ne huomiotta.
- Sensorin uudelleenkäynnistys Firefly-lähettimellä vaatii [lähettimen irrottamisen](https://navid200.github.io/xDrip/docs/Remove-transmitter.html), ja lukemat voivat olla uudelleenkäynnistyksen jälkeen huomattavan virheellisiä, mikä on vaarallista loopin käytössä: lue [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) kokonaan ja [kalibroi huolellisesti](https://navid200.github.io/xDrip/docs/Calibrate-after-G6Restart.html).

(xdrip-connect-g6-transmitter-for-the-first-time)=

#### Sensoreiden käynnistys, pysäytys ja vaihto

Noudata ohjeita:

- [Start a G6 or ONE transmitter](https://navid200.github.io/xDrip/docs/Starting-G6.html)
- [Stop and start a G6 or ONE sensor](https://navid200.github.io/xDrip/docs/Dexcom/StartG6Sensor.html)
- [Remove the transmitter from a sensor](https://navid200.github.io/xDrip/docs/Remove-transmitter.html)
- [Lähettimen käyttöikää](https://navid200.github.io/xDrip/docs/Transmitter-lifetime.html) voi pidentää ([hard reset](https://navid200.github.io/xDrip/docs/Hard-Reset.html)) vain lähettimissä, joihin on vaihdettu paristo tai joita on muokattu, ei Firefly-lähettimissä.

(xdrip-replace-transmitter)=

#### Lähettimen vaihto

- Sammuta alkuperäinen Dexcomin näyttölaite (jos käytössä) äläkä käynnistä sitä uudelleen ennen kuin xDrip näyttää lukemia.
- Unohda laite xDripissä (System Status → Forget Device) JA älypuhelimen Bluetooth-asetuksissa (näkyy nimellä DexcomXX, jossa XX on lähettimen sarjanumeron kaksi viimeistä numeroa).
- Pidä vanha lähetin Bluetooth-kantaman ulkopuolella, jotta se ei yhdisty uudelleen.
- Noudata sitten ohjetta [Start a G6 or ONE transmitter](https://navid200.github.io/xDrip/docs/Starting-G6.html).

### Dexcom G7, ONE+ ja Stelo

- Noudata [G7-, ONE+- ja Stelo-ohjeita](https://navid200.github.io/xDrip/docs/Dexcom/G7.html) (tarvitset tuoreen xDrip-version – katso linkitetty sivu).
- Katso myös [Dexcom G7, ONE+ ja Stelo -sivulta](../CompatibleCgms/DexcomG7.md) käytettävissä olevat kokoonpanot **AAPS**:n kanssa.

(xdrip-troubleshooting-dexcom-g5-g6-and-xdrip)=

### Dexcomin ja xDripin vianmääritys

- [G6/ONE connectivity troubleshooting](https://navid200.github.io/xDrip/docs/Connectivity-troubleshoot.html)
- [G7/ONE+/Stelo troubleshooting](https://navid200.github.io/xDrip/docs/Dexcom/G7_Troubleshooting.html)
- [Problem when starting a new sensor](https://navid200.github.io/xDrip/docs/Dexcom/SensorFailedStart.html)
- Koko luettelo: katso **Troubleshooting** [xDripin Dexcom-sivulla](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

## Libre 1

- Määritä NFC–Bluetooth-siltasi (bridge) xDripissä
    
    → Hamburger Menu (1) → Settings (2) → Less common settings (3) → Bluetooth Settings (4)

- Valitse Bluetooth Settings -kohdan valintaruudut täsmälleen kuten alla olevissa kuvakaappauksissa (5)
    
    - Poista watchdog-toiminnot käytöstä, koska ne nollaavat puhelimen Bluetoothin ja katkaisevat pumppuyhteytesi.
    
    ![xDripin Libre-Bluetooth-asetukset 1](../images/xDrip_Libre_BTSettings1.png)

- Voit kokeilla ottaa käyttöön seuraavat asetukset (7)
    
    - Use scanning
    - Trust Auto-Connect
    - Use Background Scans

- Jos yhteys siltaan (bridge) katkeaa helposti tai sen palauttamisessa on vaikeuksia, **POISTA NE KÄYTÖSTÄ** (8).
    
    ![xDripin Libre-Bluetooth-asetukset 2](../images/xDrip_Libre_BTSettings2.png)

- Jätä kaikki muut vaihtoehdot pois käytöstä, ellet tiedä, miksi haluat ottaa ne käyttöön.
    
    ![xDripin Libre-Bluetooth-asetukset 3](../images/xDrip_Libre_BTSettings3.png)

### Libre-älylukijan (smart reader) akun varaustaso

- Siltalaitteiden, kuten MiaoMiaon, akun varaustaso voidaan näyttää AAPS:ssä (ei Bluconin).
- Lisätietoja on [näkymien kuvaussivulla](#screens-sensor-level-battery).

### Libre-lähettimen yhdistäminen & sensorin käynnistys

- Jos sensorisi vaatii sitä (Libre 2 EU ja Libre 1 US), asenna uusin OOP-algoritmi (out of process algorithm).

- Sensorisi on oltava jo käynnistetty valmistajan sovelluksella tai lukulaitteella (xDrip ei voi käynnistää eikä pysäyttää Libre-sensoreita).

- Aseta tietolähteeksi Libre Bluetooth.
    
    → Hamburger Menu (1) → Settings (2) → valitse Libre Bluetooth kohdassa Hardware Data source (3)
    
    ![xDrip Start Libre Transmitter & Sensor 1](../images/xDrip_Libre_Transmitter01.png)

- Hae Bluetooth-laitteita ja yhdistä silta (bridge).
    
    → Hamburger Menu (1) → Scan Bluetooth (2) → Scan (3)
    
    - Jos xDrip ei löydä siltaa (bridge), varmista, ettei se ole yhteydessä valmistajan sovellukseen. Laita se lataukseen ja nollaa se.
    
    ![xDrip Start Libre Transmitter & Sensor 2](../images/xDrip_Libre_Transmitter02.png)

- Käynnistä sensori xDripissä.
    
        {admonition} Turvallisuusvaroitus
        :class: warning
        Älä käytä sensorin tietoja ennen kuin yhden tunnin lämpenemisvaihe on ohi: arvot voivat olla erittäin korkeita ja johtaa vääriin päätöksiin AAPS:ssä.
    
    → Hamburger Menu (1) → Start sensor (2) → Start sensor (3) → Aseta tarkka aika, jolloin käynnistit sensorin lukulaitteella tai valmistajan sovelluksella. Jos et käynnistänyt sitä tänään, vastaa ”Not Today” (4).

![xDrip Start Libre Transmitter & Sensor 3](../images/xDrip_Libre_Transmitter03.png)

(xdrip-libre2-patched-app)=

## Muokattu (patched) Libre 2 -sovellus

- Aseta tietolähteeksi Libre patched app.
    
    → Hamburger Menu (1) → Settings (2) → valitse Libre (patched App) kohdassa Hardware Data source (3)
    
    ![xDrip Libre Patched app 1](../images/xDrip_Libre_Patched01.png)

- Voit lisätä `BgReading:d,xdrip libre_receiver:v` kohtaan Less Common Settings->Extra Logging Settings->Extra tags for logging. Tämä kirjaa lokiin lisää virheilmoituksia vianmääritystä varten.

![xDrip LibreLink -lokitus](../images/Libre2_Tags.png)