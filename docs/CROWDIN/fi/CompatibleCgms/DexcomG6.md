# Dexcom G6 ja ONE

## Perusasiat ensin

-   Noudata yleisiä CGM-hygienian ja sensorin asettamisen suosituksia, jotka löytyvät [täältä](../CompatibleCgms/GeneralCGMRecommendation.md).

## Yleisiä vinkkejä loopin käyttöön G6:n ja ONE:n kanssa

- Uusimpia lähettimiä kutsutaan nimellä Firefly. Sensoreita ei voi käynnistää uudelleen irrottamatta lähetintä, eikä lähetintä itseään voi nollata. Ne eivät myöskään tuota raakadataa.

- Jos käynnistät sensoreita uudelleen, ole valmis kalibroimaan ja seuraa arvojen vaihtelua.

- Jos tehdaskalibroitu G6/ONE asetetaan etukäteen ennen käynnistystä (pre-soak), tulokset todennäköisesti vaihtelevat. Jos asetat sensorin etukäteen (pre-soak), joudut parhaan tuloksen saamiseksi todennäköisesti kalibroimaan sensorin.

Lue lisää Tim Streetin [www.diabettech.com](https://www.diabettech.com)-sivustolla julkaisemasta [artikkelista](https://www.diabettech.com/artificial-pancreas/diy-looping-and-cgm/).

## Jos käytät G6:ta tai ONE:ta xDripin kanssa

- Jos et ole vielä ottanut sitä käyttöön, lataa [xDrip](https://github.com/NightscoutFoundation/xDrip) ja säädä sen asetukset [xDrip-asetukset-sivun](../CompatibleCgms/xDrip.md) ohjeiden mukaan.
- Valitse xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).
- Dexcom G6- ja ONE-lähettimet voivat olla yhtä aikaa yhteydessä Dexcomin näyttölaitteeseen (tai vaihtoehtoisesti t:slim-pumppuun) ja yhteen puhelimesi sovellukseen.
- Kun xDrip vastaanottaa tiedot lähettimeltä, poista ensin Dexcom-sovellus. **xDripiä ja Dexcom-sovellusta ei voi yhdistää lähettimeen samanaikaisesti!**
- Jos tarvitset Clarityä ja haluat hyödyntää xDripin hälytyksiä, käytä [BYODA](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)-sovellusta (vain G6) paikallisella lähetyksellä (local broadcast) xDripiin.
- Voit käyttää xDripiä myös virallisen Dexcom-sovelluksen rinnakkaissovelluksena (companion app), mutta verensokerilukemat voivat viivästyä. Jos haluat lukea Dexcom-sovelluksen ilmoitukset ilman xDripiä luotettuna tietolähteenä, käytä [Ilmoitusten lukijaa](#DexcomG6-notification-reader).
- Nykyisten lähettimien kanssa xDrip käyttää aina lähettimen [omaa algoritmia (native algorithm)](https://navid200.github.io/xDrip/docs/Native-Algorithm.html); sitä ei ole syytä poistaa käytöstä. [Ennakoivat uudelleenkäynnistykset (preemptive restarts)](https://navid200.github.io/xDrip/docs/Preemptive-Restart.html) toimivat vain vanhoissa lähettimissä (laiteohjelmisto 1.6.5.25 tai vanhempi), joissa niitä tarvitaan estämään sensorin pysähtyminen 10 päivän jälkeen; uudet (Firefly) lähettimet jättävät ne huomiotta. Lue [Restart a sensor](https://navid200.github.io/xDrip/docs/Restart-G6-sensor.html) ennen kuin yrität käynnistää sensoria uudelleen.
- Kaikki itse sensoriin ja lähettimeen liittyvä on kuvattu [xDripin Dexcom-sivulla](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

(DexcomG6-if-using-g6-with-build-your-own-dexcom-app)=
## Jos käytät G6:ta Build Your Own Dexcom App -sovelluksen kanssa

```{admonition} Old app version
:class: warning
Dexcom BYODA on nyt hyvin vanha sovellusversio, eikä sitä voi päivittää.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750) (BYODA) tukee paikallista lähetystä (local broadcast) AAPS:ään ja/tai xDripiin

-   Tämän sovelluksen avulla voit käyttää Dexcom G6 -järjestelmää millä tahansa Android-älypuhelimella.
-   Poista alkuperäinen Dexcom-sovellus tai muokattu (patched) Dexcom-sovellus, jos olet käyttänyt jompaakumpaa aiemmin (**älä pysäytä** käynnissä olevaa sensoria)
-   Asenna ladattu apk-tiedosto
-   Syötä sensorin koodi ja lähettimen sarjanumero muokattuun (patched) sovellukseen.
-   Siirry puhelimen asetuksissa kohtaan apps > Dexcom G6 > permissions > additional permissions ja paina 'Access Dexcom app'.
-   Hetken kuluttua BYODA:n pitäisi löytää lähettimen signaali.

### AAPS:n asetukset

-   Valitse **BYODA** kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).

-   Jos et saa arvoja, valitse jokin muu tietolähde ja valitse sitten **BYODA** uudelleen, jotta käyttöoikeuspyyntö käynnistyy ja AAPS:n ja BYODA-lähetyksen (broadcast) välille muodostuu yhteys.

### xDripin asetukset

-   Valitse tietolähteeksi '640G/Eversense'.
-   Jotta saat arvoja, xDripissä on suoritettava komento 'start sensor'. Tämä ei vaikuta nykyiseen sensoriisi, jota Build Your Own Dexcom App ohjaa.

(DexcomG6-notification-reader)=
## Jos käytät G6:ta tai ONE:ta Ilmoitusten lukijan kanssa

Virallinen Dexcom G6- tai ONE-sovellus pysyy yhteydessä lähettimeen. **AAPS** lukee glukoosiarvon suoraan Dexcom-sovelluksen ilmoituksesta ilman muita sovelluksia välissä.

```{admonition} Trusted data source
:class: note
Dexcom G6- ja ONE-sovellusten lukemat ovat [luotettu verensokeritietojen lähde](#GettingStarted-TrustedBGSource): SMB:t voidaan sallia aina.
```

BYODA:an tai xDripiin verrattuna Ilmoitusten lukijalla on rajoituksia:

- **Sovellus ei anna trendinuolta**: **AAPS** laskee trendin itse viimeisten 4–15 minuutin lukemistasi. Heti katkon jälkeen lukemassa ei ole trendinuolta.
- **Ei puuttuvien lukemien täydennystä (backfill)**: lukemat, jotka jäivät saamatta puhelimen ollessa pois päältä tai kantaman ulkopuolella, menetetään.
- Jokainen lukema saa ajan, jolloin ilmoitus ilmestyi, eikä sensorilukeman tarkkaa aikaa.
- Vain arvot välillä 40–405 mg/dL (2,2–22,5 mmol/L) luetaan. ”LOW”- ja ”HIGH”-arvoja ei lueta.

### Dexcom-sovelluksen käyttöönotto

-   Pidä Dexcom-sovellus asennettuna ja yhteydessä lähettimeen.
-   Varmista, että Dexcom-sovellus näyttää nykyisen glukoosiarvon ilmoituksessaan. Sen ilmoitusten on pysyttävä näkyvissä: älä mykistä tai piilota niitä.
-   Käytä Dexcom-sovelluksessa samoja glukoosiyksiköitä (mg/dL tai mmol/L) kuin **AAPS**:ssä. Muuten **AAPS** ei pysty lukemaan arvoa.

### AAPS:n asetukset

-   Valitse **Ilmoitusten lukija** kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source) ja vahvista vaihto.

    ![Verensokerilähde: Ilmoitusten lukija valittuna](../images/NotificationReader_BgSource.png)

-   Kun palaat päänäkymään, **AAPS** näyttää ilmoituksen **Käyttöoikeuksia tarvitaan**. Napauta **Ilmoitusten käyttöoikeus** -kohdan vieressä **Myönnä**.

    ![Käyttöoikeuksia tarvitaan: Ilmoitusten käyttöoikeus](../images/NotificationReader_Permissions.png)

-   Android avaa luettelon sovelluksista, joilla on ilmoitusten käyttöoikeus (sen nimi riippuu Android-versiosta, esimerkiksi *Notification read, reply & control*). Valitse **AAPS**, ota käyttöön **Allow notification access** ja vahvista valitsemalla **Allow**.

    ![Android pyytää sallimaan ilmoitusten käyttöoikeuden AAPS:lle](../images/NotificationReader_AllowDialog.png)

    Android varoittaa, että **AAPS** voisi lukea kaikki ilmoituksesi. **AAPS** lukee vain tuettujen CGM-sovellusten ilmoitukset ja jättää kaikki muut huomiotta.

    ![Ilmoitusten käyttöoikeus sallittu AAPS:lle](../images/NotificationReader_AccessOn.png)

-   Jos **Salli ilmoitusten käyttöoikeus** on harmaana (*Rajoitetun asetuksen hallitsema*), Android estää sen, koska **AAPS**:ää ei ole asennettu Play Kaupasta. Avaa **AAPS**:n sovelluksen tiedot (paina pitkään **AAPS**-kuvaketta > **Sovelluksen tiedot**), napauta oikean yläkulman kolmen pisteen valikkoa ja valitse **Salli rajoitetut asetukset**. Palaa sitten ilmoitusten käyttöoikeusnäyttöön ja salli käyttöoikeus.
-   Lukemat näkyvät **AAPS**:ssä, kun Dexcom-sovellus näyttää uuden arvon.

```{warning}
Jos Dexcom-sovelluksen ilmoituksessa näkyy useampi kuin yksi glukoosiarvo tai ei yhtään, **AAPS** ohittaa kyseisen ilmoituksen.
```


(DexcomG6-troubleshooting-g6)=
## G6:n ja ONE:n vianmääritys

### Dexcom G6/ONE: laitekohtainen vianmääritys

-   Vieritä alas kohtaan **Troubleshooting** [tällä sivulla](https://navid200.github.io/xDrip/docs/Dexcom_page.html).

### Yleinen vianmääritys

CGM-järjestelmien yleinen vianmääritys löytyy [täältä](#general-cgm-troubleshooting).

### Uusi lähetin käynnissä olevaan sensoriin

Jos vaihdat lähettimen kesken sensorin käyttöjakson, voit yrittää irrottaa lähettimen vahingoittamatta sensorin kiinnikettä. Video löytyy [täältä](https://navid200.github.io/xDrip/docs/Remove-transmitter.html). Jos valitset sen sijaan [tämän ratkaisun](https://youtu.be/tx-kTsrkNUM), varo, ettet [vahingoita sensorin kontakteja](https://navid200.github.io/xDrip/docs/Petroleum-jelly-in-Dexcom-G6-Sensor.html) liuskalla.
