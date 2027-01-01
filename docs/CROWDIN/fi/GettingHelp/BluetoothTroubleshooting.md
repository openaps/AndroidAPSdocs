(bluetoothtroubleshooting-bluetooth-related-issues)=

(bluetooth-related-issues)=

# Bluetooth-ongelmien ratkaiseminen

Joillakin käyttäjillä on ollut ongelmia Omnipod DASH -podien aktivoinnin epäonnistumisen, Medtrum Nano -yhteysongelmien ja muiden Bluetoothiin liittyvien podivirheiden kanssa. Monet näistä ongelmista johtuvat jostakin seuraavista syistä.

Osa näistä ongelmista koskee todennäköisesti myös muita Bluetooth-insuliinipumppuja: Medtrum Nanolla on tunnettuja ongelmia ”Nearby devices” -luvan (lähellä olevat laitteet) kanssa, kuten myös Omnipod DASHilla.

---

(bluetoothtroubleshooting-cannot-start-omnipod-with-android-16)=

## Omnipodia ei voi käynnistää Android 16:lla
- Android 16 vaatii Omnipod DASHin oikeaan toimintaan vähintään **AAPS**-version 3.3.2.1, koska tähän versioon on lisätty korjauksia nimenomaan Android 16:n Omnipodille aiheuttamiin tunnettuihin ongelmiin.

---

(bluetoothtroubleshooting-bluetooth-battery-optimisation)=

## Bluetoothin akun optimointi

Androidin uudemmissa versioissa akun optimointi on otettu käyttöön järjestelmän Bluetooth-sovellukselle. Tämän tiedetään aiheuttavan ongelmia Bluetooth-pumpuille ja CGM-järjestelmille.

Jos noudatit [ohjattua käyttöönottoa](../SettingUpAaps/SetupWizard.md) ja sen [Bluetoothin akun optimointi](#setup-wizard-bluetooth-battery-optimisation) -osion asetuksia, tämän asetuksen pitäisi olla oikein. Jos kuitenkin noudatit tämän oppaan vanhempaa versiota, et ehkä ole muuttanut tätä asetusta.

Tarkista, että tämä on määritetty oikein, jos pumpun ja CGM:n yhteys katkeilee.

---

(bluetoothtroubleshooting-apps-using-nearby-device-permission)=

## Sovellukset, jotka käyttävät Androidin ”Lähellä olevat laitteet” -lupaa, voivat aiheuttaa yhteyskatkoja ja podin aktivointiongelmia

Androidissa voit lupien avulla määrittää, mitä kukin sovellus saa tehdä tai käyttää puhelimessasi. Voit sallia tai estää kunkin asennetun sovelluksen tietyt luvat, esim. pääsyn laitteen tiedostoihin, pääsyn Bluetoothiin, lähellä olevien laitteiden haun jne.

**AAPS** tarvitsee toimiakseen useita erityisiä lupia, ja yksi podien toiminnalle välttämättömistä on ”Lähellä olevat laitteet” -lupa. Monet muutkin sovellukset tarvitsevat tämän luvan, ja yhteisö on huomannut, että useat sovellukset voivat joissakin laitteissa aiheuttaa ongelmia uusien podien aktivoinnissa, kun niille on annettu tämä lupa.

(bluetoothtroubleshooting-apps-using-nearby-device-permission-known-apps)=

### Sovellukset, jotka käyttävät ”Nearby device” -lupia ja joiden tiedetään aiheuttaneen ongelmia:

Tämän luettelon sovellusten on yhteisössä yhdessä tai useammassa paikassa kerrottu aiheuttaneen ongelmia Omnipod DASH -laitteille ja joissakin tapauksissa myös Medtrum Nanolle.

```{admonition} Updating the list
:class: note
Jos haluat ehdottaa sovelluksia tähän luetteloon, ota yhteyttä käyttäjään @XiTatiON Discordin #omnipod-dash-kanavalla.
```

- **myBMW** MyBMW häiritsi Medtrum Nanoa ja Omnipod DASHia. MyBMW-sovellus kysyy ”find nearby devices” -lupaa vain kerran; jos et anna lupaa, sovellus toimii silti täysin normaalisti

- **Amazon Alexa**  ”Lähellä olevat laitteet” -luvan poistaminen Alexa-sovellukselta ratkaisi ongelman joillakin, mutta silloin Matter IoT -laitteita ei voi enää yhdistää

- **MINI app**  Sovellus näyttää perustuvan myBMW-sovellukseen, joten se voi toimia samalla tavalla

- **BM2** Aurinkoakun valvontasovellus, jota käytetään joissakin matkailuautojen ja retkeilyn aurinkosähköjärjestelmissä: kun sovellus oli käynnissä, uuden podin aktivointi ei onnistunut. Ongelman voi kiertää pakottamalla sovelluksen pysähtymään (Force stop) uuden podin aktivoinnin ajaksi. Sovelluksen käyttäminen sen jälkeen ei näyttänyt häiritsevän Dashin toimintaa (Pixel 8 Pro, Android 16).

(bluetoothtroubleshooting-revoke-nearby-device-permission)=

### Muiden sovellusten ”Nearby device” -lupien peruminen:
Jos uuden podin aktivoinnissa on ongelmia ja käytät Android-versiollesi oikeaa tuettua **AAPS**-versiota, lupa voi olla tarpeen perua muilta sovelluksilta uuden podin aktivoinnin ajaksi.

Peru ”Nearby device” -lupa kaikilta sovelluksilta paitsi **AAPS**:ltä näin:

```{admonition} Menus and settings
:class: note
Tämän oppaan kuvakaappaukset ja ohjeet ovat Google Pixel 8 Pro -puhelimesta, jossa on muokkaamaton (Vanilla) Android 16. Muiden valmistajien laitteiden valikot ja asetukset eivät todennäköisesti vastaa täsmälleen näitä kuvauksia. Sovella vaiheita omaan laitteeseesi, ja jos jäät jumiin, katso osiosta [Mistä saa apua Dashin kanssa](#omnipod-dash-where-to-get-help-for-dash), miten saat tukea yhteisöltä.
```

1. Avaa puhelimen Android-asetukset, vieritä alas ja paina **Security and privacy (1)**.

    ![android_settings_sec_priv](../images/android_16/android_settings_sec_priv.png)

2. Vieritä alas ja paina **Privacy controls (1)**.

   ![android_sec_priv](../images/android_16/android_sec_priv.png)

3. Paina **Permission manager (1)**.

   ![android_priv_control](../images/android_16/android_priv_control.png)

3. Vieritä alas ja paina **Lähellä olevat laitteet (1)**.

   ![android_perm_man_nearby_dev](../images/android_16/android_perm_man_nearby_dev.png)

4. Selaa sovellusluetteloa ja paina sovellusta, jolta haluat perua **Lähellä olevat laitteet** -luvat.

   Tässä oppaassa perumme luvan sovellukselta **Android Auto (1)**.

   Jotta podeja ei pilaantuisi lisää, suosittelemme aluksi kaikille luvan perumista kaikilta sovelluksilta paitsi **AAPS**:ltä.

```{admonition} Which app to select?
:class: tip
Jos et ole varma, mikä sovellus aiheuttaa ongelman, poista lupa kaikilta (muista tarkistaa myös tunnettujen ongelmasovellusten luettelo ja aloita niistä). Jos sinulla on varaa menettää muutama podi matkan varrella, anna lupa yhdelle uudelle sovellukselle ennen jokaista uuden podin aktivointia, kunnes saat selville, mikä sovellus tarkalleen aiheuttaa podiongelmasi. Jos löydät uusia ongelmallisia sovelluksia, kerro niistä meille Discordin #omnipod-dash-kanavalla.
```

   ![android_nearby_dev](../images/android_16/android_nearby_dev.png)

5. Peru lupa painamalla **Don't allow (1)** ja sitten **Don't allow anyway (2)**. Jos teit tämän oikein, valittuna vaihtoehtona näkyy **Don't allow (3)**. Voit nyt palata **Nearby device** -valikkoon painamalla **Back arrow (4)** (takaisin-nuoli) ja muuttaa asetusta tarvittaessa muissakin sovelluksissa.

   ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dev.png) ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow_anyway.png)  ![android_auto_nearby_dev](../images/android_16/android_auto_nearby_dont_allow.png)

(bluetoothtroubleshooting-re-enable-nearby-device-permission)=

### ”Nearby device” -lupien palauttaminen järjestelmäsovelluksille ja muille sovelluksille:

1. Katso tarvittaessa osiosta **”Muiden sovellusten 'Nearby device' -lupien peruminen”**, miten pääset sovellusten tietosuoja-asetuksiin, ja kun olet **Nearby device** -asetuksissa, jatka kohtaan 2.

2. Selaa sovellusluetteloa ja paina sovellusta, jolle haluat antaa **Lähellä olevat laitteet** -luvat.

   Tässä oppaassa annamme luvan sovellukselle **Android Auto (1)**.

   Huomaat, että **Android Auto (1)** puuttuu sovellusluettelosta, kun lupa on peruttu. Tämä johtuu siitä, että **Android Auto** on **järjestelmäsovellus**, ja järjestelmäsovellukset on oletuksena piilotettu.

   ![android_auto_nearby_dev_missing](../images/android_16/android_auto_nearby_dev_missing.png)

3. Näytä piilotetut järjestelmäsovellukset painamalla oikean yläkulman **kolmen pisteen valikkoa (⋮) (1)** ja sitten **”Show system” (2)**. Nyt piilotetun järjestelmäsovelluksen pitäisi näkyä luettelossa: **Android Auto (3)**.

```{admonition} Find your app
:class: tip
Jos sovelluksen lupa on peruttu, sinun on vieritettävä alas, kunnes näet luettelon alempana perutut sovellukset.
```

   ![android_auto_nearby_dev_missing_hamburger](../images/android_16/android_auto_nearby_dev_missing_hamburger.png) ![android_auto_nearby_show_system](../images/android_16/android_auto_nearby_show_system.png) ![android_nearby_dev_system](../images/android_16/android_nearby_dev_system.png)

5. Palauta luvat kullekin sovellukselle noudattamalla osion **”Muiden sovellusten 'Nearby device' -lupien peruminen”** ohjeita käänteisessä järjestyksessä.

---

(bluetoothtroubleshooting-android-15-bluetooth-connection-problems)=

## Android 15: toistuvat Bluetooth-yhteysongelmat

Kun Android on päivitetty tai olet siirtynyt uudempaan puhelimeen, **AAPS** menettää usein Bluetooth-yhteyden pumppuun. Ongelma häviää tilapäisesti, kun puhelin käynnistetään uudelleen. Jos käytät **Omnipod DASHia** ja puhelimessasi on Android 15, **Bluetooth-sidonta** -asetuksen kytkeminen päälle voi parantaa Bluetooth-yhteyden vakautta. Kytke se päälle näin:

```{admonition} Android 16
:class: warning
Kytke **Bluetooth-sidonta** päälle vain Android 15:ssä ja vain, jos sinulla on yhteysongelmia. ÄLÄ kytke sidontaa (bonding) päälle Android 16:ssa.
```

1. Avaa [Dash-asetukset](#omnipod-dash-settings): avaa DASH-pumppunäkymä valinnalla **Hallinta** > **Pumppu** ja paina oikean yläkulman **Asetukset**-kuvaketta (ratas).

   ![DASH-pumppunäkymä](../images/v4/Pumps/dash_pump_screen.png)

2. Avaa **Lisäasetukset** -osio ja kytke **Bluetooth-sidonta** päälle.

   ![Bluetooth-sidonta Lisäasetukset-osiossa](../images/v4/Pumps/dash_settings_advanced.png)

3. Jos puhelin pyytää yhdistämään laitteet pariksi, hyväksy pyyntö.

4. Käynnistä puhelin uudelleen.
