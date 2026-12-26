# Dexcom G7, ONE+ ja Stelo


## Tärkeää tietää etukäteen

On huomattava, että G7-, ONE+- ja Stelo-järjestelmät eivät G6:sta poiketen tasoita arvoja, eivät sovelluksessa eivätkä näyttölaitteessa. Lisätietoja [täällä](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app).

```{admonition} Smoothing method 
Lue Dexcom G7/ONE+/Stelo -järjestelmille suositellut [tasoitusmenetelmät](../CompatibleCgms/SmoothingBloodGlucoseData.md)
```

## 1. xDrip (suora yhteys G7:ään, ONE+:aan tai Steloon)

- xDrip muodostaa yhteyden suoraan sensoriin: poista Dexcom-sovellus, koska vain yksi sovellus voi olla yhteydessä sensoriin. Jos haluat pitää Dexcom-sovelluksen, käytä sen sijaan [xDrip Companion App](#DexcomG7-xdrip-companion-app) -tilaa.
- Noudata näitä ohjeita: [xDrip G7, ONE+ and Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html). Tarvitset tuoreen xDrip-version – katso vähimmäisversio linkitetyltä sivulta.
- Valitse xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).

- Säädä xDripin asetukset xDrip-asetukset-sivun ohjeiden mukaan: [xDrip-asetukset](../CompatibleCgms/xDrip.md).

## 2. Build Your Own Dexcom App (vain G7)

```{admonition} Old app version
:class: warning
Dexcom BYODA on nyt hyvin vanha sovellusversio, eikä sitä voi päivittää. Ei saatavilla ONE+:lle eikä Stelolle.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) tukee paikallista lähetystä (local broadcast) AAPS:ään

-   Tämän sovelluksen avulla voit käyttää Dexcom G7 -järjestelmää millä tahansa Android-älypuhelimella.
-   Poista alkuperäinen Dexcom-sovellus
-   Asenna ladattu apk-tiedosto
-   Syötä sensorin koodi muokattuun (patched) sovellukseen
-   Hetken kuluttua BYODA:n pitäisi löytää sensorin signaali.

(DexcomG7-xdrip-companion-app)=

## 3. xDrip Companion App (G7, ONE+ ja Stelo)

Virallinen Dexcom-sovellus pysyy yhteydessä sensoriin. xDrip lukee glukoosiarvot Dexcom-sovelluksen ilmoituksista ja lähettää ne **AAPS**:lle.

```{admonition} Not a trusted data source
:class: note
**AAPS** ei pidä Companion App -tilassa olevaa xDripiä [luotettuna verensokeritietojen lähteenä](#GettingStarted-TrustedBGSource): SMB:itä ei sallita aina.

Jos haluat lukea Dexcom-sovelluksen ilmoitukset ilman xDripiä luotettuna tietolähteenä, käytä [Ilmoitusten lukijaa](#DexcomG7-notification-reader).
```

### Dexcom-sovelluksen ilmoitusten lukeminen

- Pidä Dexcom-sovellus asennettuna ja yhteydessä sensoriin. Sen ilmoitusten on pysyttävä näkyvissä: älä mykistä tai piilota niitä.
- Lataa ja asenna [xDrip](https://github.com/NightscoutFoundation/xDrip). Käytä xDripissä samoja glukoosiyksiköitä kuin Dexcom-sovelluksessa.
- Siirry xDripissä kohtaan **Settings** > **Hardware Data Source** ja valitse **Companion App**.

  ![xDrip Hardware Data Source: Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip pyytää lupaa lukea ilmoituksia. Napauta **OK**, valitse sitten luettelosta **xDrip** ja ota käyttöön **Allow notification access**.

  ![Ilmoitusten käyttöoikeusluettelo](../images/xDrip_Companion_NotificationAccess1.png)

- Jos **Salli ilmoitusten käyttöoikeus** on harmaana (*Rajoitetun asetuksen hallitsema*), Android estää sen, koska xDripiä ei ole asennettu Play Kaupasta:

  ![Ilmoitusten käyttöoikeutta hallitsee rajoitettu asetus](../images/xDrip_Companion_Restricted.png)

  Avaa xDripin sovelluksen tiedot (paina pitkään xDrip-kuvaketta > **Sovelluksen tiedot**), napauta oikean yläkulman kolmen pisteen valikkoa ja valitse **Salli rajoitetut asetukset**. Palaa sitten ilmoitusten käyttöoikeusnäyttöön ja salli käyttöoikeus.

  ![Sovelluksen tiedot: Salli rajoitetut asetukset](../images/xDrip_Companion_AllowRestricted.png)

  ![Ilmoitusten käyttöoikeus sallittu xDripille](../images/xDrip_Companion_NotificationAccess2.png)

- Lukemat näkyvät xDripissä, kun Dexcom-sovellus näyttää uuden arvon. Jos mitään ei näy, sinun on ehkä käynnistettävä sensori xDripissä: tämä ei vaikuta oikeaan sensoriin. Tässä tilassa Stelo antaa lukeman 15 minuutin välein.

### Companion Bluetooth (G7)

Kun Dexcom-sovellus on yhteydessä G7-sensoriin, xDrip voi myös kuunnella lukemia, joita sensori lähettää Dexcom-sovellukselle Bluetoothin kautta. xDrip ei yhdisty sensoriin pariksi, eikä sinun tarvitse syöttää sensorin koodia: Dexcom-sovellus pysyy ohjauksessa.

**Companion Bluetooth** -toiminnon avulla xDrip saa sensorilta kunkin lukeman tarkan ajan ja trendin ilmoituksen ilmestymisajan sijaan, ja se täyttää aukot, kun puhelin on ollut kantaman ulkopuolella (backfill).

- Siirry xDripissä kohtaan **Settings** > **Less common settings** > **Bluetooth Settings** ja ota käyttöön **Companion Bluetooth**.

  ![xDrip Bluetooth Settings: Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- Tämä ei toimi kaikissa puhelimissa ja Android-versioissa. Poista se käytöstä, jos huomaat ongelmia.
- Jos vanha Dexcom-sensori on yhä puhelimen Bluetooth-luettelossa, xDrip saattaa kuunnella väärää sensoria: unohda käyttämättömät sensorit Androidin kohdassa **Asetukset** > **Yhdistetyt laitteet**.
- Companion Bluetooth on tehty G7:lle. ONE+:n ja Stelon kanssa luota ilmoituksiin.

### AAPS:n asetukset

- Valitse xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).
- Säädä xDripin asetukset xDrip-asetukset-sivun ohjeiden mukaan: [xDrip-asetukset](../CompatibleCgms/xDrip.md).

## 4. Juggluco (G7 ja ONE+)

Vaatii version 9.0 tai uudemman

- Poista käytöstä sovellus, joka oli aiemmin yhteydessä sensoriin: poista sovellus tai käytä toimintoa ”Force Stop”. Poista sovelluksen asetuksista käyttöoikeus ”Nearby Devices”. Rajoita sovelluksen akun käyttöä.

- Unohda sensori Bluetooth-asetuksissa: etsi Androidin asetuksista sensori pariksi yhdistettyjen laitteiden (bonded devices) joukosta ja valitse ”Unohda”. Dexcom G7 -sensoreiden nimet alkavat kirjaimilla DXCM.

- Vältä muiden sensoreiden aiheuttamia häiriöitä: pidä vanhat Dexcom-sensorit Bluetooth-kantaman ulkopuolella.

- Yhdistä G7-sensori Jugglucoon: avaa Juggluco → Left menu → Photo. Skannaa data matrix -koodi G7-sensorin asettimesta. Odota enintään 5 minuuttia, että Juggluco löytää sensorin.

- Pariksi yhdistämisen edellytykset: hyväksy sensorin yhdistäminen pariksi Jugglucon kanssa. Varmista, ettei näyttö ole lukittuna yhdistämisen aikana. Jos yhdistäminen epäonnistuu, odota 5 minuuttia ennen kuin yrität uudelleen.

- Poikkeus: Wear OS -kellot voivat yhdistyä pariksi (bond) ilman hyväksyntäpainikkeen painamista.

(DexcomG7-notification-reader)=

## 5. Ilmoitusten lukija (G7, ONE+ ja Stelo)

Virallinen Dexcom-sovellus pysyy yhteydessä sensoriin. **AAPS** lukee glukoosiarvon suoraan Dexcom-sovelluksen ilmoituksesta ilman muita sovelluksia välissä.

```{admonition} Trusted data source
:class: note
Dexcom G7-, ONE+- ja Stelo-sovellusten lukemat ovat [luotettu verensokeritietojen lähde](#GettingStarted-TrustedBGSource): SMB:t voidaan sallia aina.
```

Muihin tällä sivulla kuvattuihin tapoihin verrattuna Ilmoitusten lukijalla on rajoituksia:

- **Sovellus ei anna trendinuolta**: **AAPS** laskee trendin itse viimeisten 4–15 minuutin lukemistasi. Heti katkon jälkeen lukemassa ei ole trendinuolta.
- **Ei puuttuvien lukemien täydennystä (backfill)**: lukemat, jotka jäivät saamatta puhelimen ollessa pois päältä tai kantaman ulkopuolella, menetetään.
- Jokainen lukema saa ajan, jolloin ilmoitus ilmestyi, eikä sensorilukeman tarkkaa aikaa.
- Vain arvot välillä 40–405 mg/dL (2,2–22,5 mmol/L) luetaan. ”LOW”- ja ”HIGH”-arvoja ei lueta.
- Stelo antaa lukeman 15 minuutin välein.

### Dexcom-sovelluksen käyttöönotto

- Pidä Dexcom-sovellus asennettuna ja yhteydessä sensoriin.
- Varmista, että Dexcom-sovellus näyttää nykyisen glukoosiarvon ilmoituksessaan. Sen ilmoitusten on pysyttävä näkyvissä: älä mykistä tai piilota niitä.
- Käytä Dexcom-sovelluksessa samoja glukoosiyksiköitä (mg/dL tai mmol/L) kuin **AAPS**:ssä. Muuten **AAPS** ei pysty lukemaan arvoa.

### AAPS:n asetukset

- Valitse **Ilmoitusten lukija** kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source) ja vahvista vaihto.

  ![Verensokerilähde: Ilmoitusten lukija valittuna](../images/NotificationReader_BgSource.png)

- Kun palaat päänäkymään, **AAPS** näyttää ilmoituksen **Käyttöoikeuksia tarvitaan**. Napauta **Ilmoitusten käyttöoikeus** -kohdan vieressä **Myönnä**.

  ![Käyttöoikeuksia tarvitaan: Ilmoitusten käyttöoikeus](../images/NotificationReader_Permissions.png)

- Android avaa luettelon sovelluksista, joilla on ilmoitusten käyttöoikeus (sen nimi riippuu Android-versiosta, esimerkiksi *Notification read, reply & control*). Valitse **AAPS**, ota käyttöön **Allow notification access** ja vahvista valitsemalla **Allow**.

  ![Android pyytää sallimaan ilmoitusten käyttöoikeuden AAPS:lle](../images/NotificationReader_AllowDialog.png)

  Android varoittaa, että **AAPS** voisi lukea kaikki ilmoituksesi. **AAPS** lukee vain tuettujen CGM-sovellusten ilmoitukset ja jättää kaikki muut huomiotta.

  ![Ilmoitusten käyttöoikeus sallittu AAPS:lle](../images/NotificationReader_AccessOn.png)

- Jos **Salli ilmoitusten käyttöoikeus** on harmaana (*Rajoitetun asetuksen hallitsema*), Android estää sen, koska **AAPS**:ää ei ole asennettu Play Kaupasta. Avaa **AAPS**:n sovelluksen tiedot (paina pitkään **AAPS**-kuvaketta > **Sovelluksen tiedot**), napauta oikean yläkulman kolmen pisteen valikkoa ja valitse **Salli rajoitetut asetukset**. Palaa sitten ilmoitusten käyttöoikeusnäyttöön ja salli käyttöoikeus.
- Lukemat näkyvät **AAPS**:ssä, kun Dexcom-sovellus näyttää uuden arvon.

```{warning}
Jos Dexcom-sovelluksen ilmoituksessa näkyy useampi kuin yksi glukoosiarvo tai ei yhtään, **AAPS** ohittaa kyseisen ilmoituksen.
```
