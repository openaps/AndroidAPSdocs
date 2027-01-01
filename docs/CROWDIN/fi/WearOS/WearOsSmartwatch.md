# AAPS:n määrittäminen Wear OS -kelloon

Alla olevat ohjeet koskevat **AAPS Wear** -apk:ta, joka sinun on rakennettava. Jos et ole vielä rakentanut sitä, katso ohje [täältä](../WearOS/BuildingAapsWearOS.md). Käytä rakentaessasi samaa keystore-tiedostoa, jota käytit puhelimen **AAPS**-apk:lle.

Osa tiedoista pätee myös **AAPSClient**- ja **PumpControl** **Wear** -apk:hon. Kukin **Wear**-sovellus toimii yhdessä sitä vastaavan puhelinsovelluksen kanssa. Esimerkiksi **AAPSClient Wear** -sovelluksella voi näyttää **AAPSClient**-sovelluksen tietoja, ei **AAPS**:n tietoja. Kun useita client-versioita (**AAPSClient**, **AAPSClient2**, **AAPSClient3**) on asennettu rinnakkain, kunkin ruuduissa on pieni otsikko kyseisen version korostusvärillä, jotta erotat ne toisistaan pyyhkäistessäsi.

## Wear OS -versiot ja yhteensopivuus

(wearos-watchface-changes)=

### Wear OS -kellotaulujen muutokset (vaikutus AAPS-kellotauluihin)

```{admonition} Why newer Wear OS watches break AAPS watchfaces
:class: warning

Kesäkuussa 2025 Google [ilmoitti muutoksista](https://android-developers.googleblog.com/2025/06/upcoming-changes-to-wear-os-watch-faces.html), joilla vanha kellotaulumoottori (AndroidX / Wearable Support Library eli ”WSL”-moottori) poistetaan vähitellen käytöstä uudemman deklaratiivisen **Watch Face Format** -muodon hyväksi. **AAPS**:n mukautetut kellotaulut perustuvat vanhaan moottoriin. Mitä uudempi Wear OS -versio, sitä todennäköisemmin AAPS-kellotaulu toimii virheellisesti tai lakkaa toimimasta.

Tämä koskee nimenomaan **kellotauluja** — AAPS:n **komplikaatioihin**, ruutuihin ja etäohjaustoimintoihin muutos ei vaikuta. Siksi myös **Wear OS -kellon laiteohjelmisto- tai järjestelmäpäivitys voi rikkoa AAPS-kellotaulut**, eikä kelloa voi sen jälkeen palauttaa vanhempaan Wear OS -versioon. Jos AAPS-kellotaulusi toimii nyt, **poista kellon automaattiset päivitykset käytöstä**.
```

Alla oleva taulukko kertoo, miten Googlen muutos vaikuttaa AAPS-kellotauluihin (vanha moottori) eri Wear OS -versioissa:

| Wear OS -versio         | Android-perusversio | API-taso | Vaikutus AAPS-kellotauluihin (vanha moottori)                                                                                                                                                                                      |
| ----------------------- | ------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wear OS 6               | Android 16          | 36       | **Vanhat kellotaulut eivät ole enää käytettävissä** — AAPS asentaa niiden sijaan [Watch Face Format -kellotaulun](#wearos-aaps-v4-watchface): mukautetun kellotaulusi, AAPS V4 -komplikaatiokellotaulun tai yleisnäkymäkellotaulun |
| Wear OS 5               | Android 14          | 34       | **Vakava** — aktiivinen (vuorovaikutteinen) tila ei usein toimi, komplikaatiot jäätyvät, animaatiot pysähtyvät                                                                                                                     |
| Wear OS 4               | Android 13          | 33       | **Kohtalainen** — rajoitettu päivitystahti, päivityksiä jää väliin, osittaisia häiriöitä                                                                                                                                           |
| Wear OS 3.0 / 3.2 / 3.5 | Android 11          | 30       | **Vähäinen** — vanhaa moottoria tuetaan yhä                                                                                                                                                                                        |

Jos kellossasi on versio, jossa AAPS-kellotaulut eivät toimi luotettavasti, voit sen sijaan näyttää AAPS:n tiedot **komplikaatioina** yhteensopivassa kellotaulussa tai käyttää [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler)-sovellusta komplikaation kanssa. Tiedot sille lähettää **AAPS**:n lisäosa [Ulkoiset kumppanisovellukset](#external-companion-apps). **Wear OS 6:ssa ja uudemmissa** AAPS asentaa korvaavan, uudessa muodossa tehdyn kellotaulun — katso alta.

(wearos-aaps-v4-watchface)=

### Wear OS 6 ja uudemmat — AAPS:n asentama kellotaulu

Kellot, joissa on **Wear OS 6 tai uudempi**, eivät voi käyttää perinteisiä AAPS-kellotauluja kellotauluina. Näitä kelloja varten AAPS:n kellosovelluksessa on kolme kellotaulua, jotka on tehty Googlen uudessa **Watch Face Format** -muodossa. Wear OS sallii sovelluksen asentaa vain **yhden** kellotaulun, joten valitset, mikä niistä on kellossa:

- **Mukautettu kellotaulu** (oletus): näyttää mukautetun kellotaulun, jonka latasit puhelimesta **Lataa kellotaulu** -toiminnolla (katso [AAPS-kellotauluun vaihtaminen](#WearOS_changing-to-AAPS-watchface)). Kello piirtää suunnittelemasi kellotaulun kuvana, joten jokainen olemassa oleva mukautettu kellotaulu toimii. Mukautetun kellotaulun mahdolliset komplikaatiopaikat **eivät ole käytettävissä** tässä kuvassa, koska Wear OS toimittaa komplikaatioiden tiedot vain oikealle kellotaululle. Paina kellotaulua pitkään, niin pääset sen ainoaan asetukseen: näyttääkö aina päällä oleva näyttö pelkän kellon vai oman, himmennetyn kellotaulusi.
- **Komplikaatiokellotaulu** (**AAPS V4** -kellotaulu): sen **seitsemässä komplikaatiopaikassa** on **valmiiksi AAPS:n tiedot**: verensokeriarvo, IOB, COB, [VS-kuvaaja-komplikaatio](#Watchfaces-complications), basaalitaso / tilapäinen tavoite sekä **Käyttötila**-kuvake vasemmassa yläpaikassa (napauta sitä vaihtaaksesi loopin tilaa kellosta). Napauta ylhäällä olevaa kellonaikaa, niin kellon herätyssovellus avautuu. Voit muuttaa kunkin paikan sisältöä kellotaulun muokkaimessa.
- **Yleisnäkymäkellotaulu** {bdg-info}`AAPS 4.0.2+`: yksinkertainen, helppolukuinen kellotaulu, joka näyttää samalta kuin puhelimen yleisnäkymä. Siinä näkyvät verensokeriympyrä, IOB, COB ja yksi rivi, joka kertoo, mitä loop tekee insuliinille nyt. Katso [Yleisnäkymäkellotaulu](#wearos-overview-watchface).

Valinta tehdään puhelimessa: avaa **Wear**-lisäosa ja katso kohtaa **Kelloon asennettu kellotaulu**. Tämä kortti näkyy vain, kun Wear OS 6 -kello tai uudempi on yhdistetty.

{bdg-info}`AAPS 4.0.2+` Jokaisella kellotaululla on kortti, jossa on esikatselukuva ja lyhyt kuvaus. Näet muut kortit pyyhkäisemällä sivulle. Kellossa olevan kellotaulun kortissa on kehys ja teksti **Kellossa**. Vaihda kellotaulu napauttamalla toisen kortin painiketta **Käytä kellossa**. (**AAPS** 4.0.1 ja sitä vanhemmat näyttävät luettelon, jossa on kaksi ensimmäistä kellotaulua.)

![Wear-lisäosa ja kellotaulukortit, yleisnäkymäkellotaulu on kellossa](../images/wearos/wear_plugin_watchface_cards.png)

**AAPS** pyytää sinua vahvistamaan valinnan, koska kello vaihtaa kellotaulunsa heti. Kun vaihdat **Komplikaatiokellotaulusta** tai **Yleisnäkymäkellotaulusta** toiseen kellotauluun, kellotaulun muokkaimessa muuttamasi komplikaatiot palautuvat oletusarvoihin. Vahvistus kertoo siitä. Mukautetun kellotaulun painikkeet (**Lataa kellotaulu** ja muut) näkyvät vain, kun **Mukautettu kellotaulu** -kortti on näkyvissä. Jos lataat mukautetun kellotaulun, kun kellossa on toinen kellotaulu, **AAPS** muistuttaa sinua valitsemaan kohdan **Mukautettu kellotaulu**.

Kortissa voi painikkeen paikalla lukea **Päivitä kellon AAPS, jotta voit käyttää tätä kellotaulua**. Silloin kellon **AAPS**-sovellus on vanhempi kuin puhelimen. Asenna kelloon sama versio **AAPS Wear** -sovelluksesta.

- Valittu kellotaulu **asennetaan ja otetaan käyttöön automaattisesti**, kun AAPS:n kellosovellus käynnistyy tällaisessa kellossa ensimmäisen kerran, ja se **päivittyy automaattisesti** kellosovelluksen mukana.
- Jos poistit kellotaulun, kellon AAPS-sovelluksen **päävalikon** alaosaan ilmestyy kohta **Asenna kellotaulu** — asenna kellotaulu uudelleen napauttamalla sitä.

Kun yhdistettynä on kello, jossa on Wear OS 5 tai vanhempi, **Kelloon asennettu kellotaulu** -korttia ei näytetä lainkaan (sen käyttämä mekanismi vaatii Wear OS 6:n); perinteiset kellotaulut toimivat niissä kuten ennenkin.

(wearos-complications-watchface-setup)=

### Komplikaatiokellotaulu — suositellut asetukset

**Komplikaatiokellotaulussa** on seitsemän komplikaatiopaikkaa. Paina kellotaulua pitkään, napauta **Muokkaa** (Customize) ja valitse kullekin paikalle tietolähde. Paikat on numeroitu kuten kellotaulun muokkaimessa: **1** vasen, **2** keski, **3** oikea, **4** kuvaaja, **5** ala, **6** vasen ylä ja **7** oikea ylä.

| Oletusasetus                                                                                  | Vaihtoehtoinen asetus                                                                                      |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| ![Komplikaatiokellotaulu, oletusasetus](../images/wearos/complications_watchface_default.png) | ![Komplikaatiokellotaulu, vaihtoehtoinen asetus](../images/wearos/complications_watchface_alternative.png) |

| Paikka | Sijainti            | Oletus                                                                                    | Vaihtoehto                                         |
| ------ | ------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------- |
| 1      | Vasemmalla          | IOB-kuvake                                                                                | CoB & IoB                                          |
| 2      | Keskellä            | Verensokeri                                                                               | Verensokeri                                        |
| 3      | Oikealla            | COB-kuvake                                                                                | Basaalitaso & tavoite                              |
| 4      | Kuvaaja             | VS-kuvaaja                                                                                | VS-kuvaaja                                         |
| 5      | Alhaalla            | Basaalitaso & tavoite                                                                     | Lähettävän laitteen/puhelimen akku                 |
| 6      | Ylhäällä vasemmalla | Käyttötila                                                                                | Käyttötila                                         |
| 7      | Ylhäällä oikealla   | Lähettävän laitteen/puhelimen akku tai sovelluksen pikakuvake **AAPS: hälytyksen torkku** | Sovelluksen pikakuvake **AAPS: hälytyksen torkku** |

**AAPS: hälytyksen torkku** -pikakuvake valitaan kellon omista **Sovelluksen pikakuvake** (App shortcut) -komplikaatioista. Sen napauttaminen torkuttaa puhelimessa soivan hälytyksen.

```{tip}
Ota kellossa käyttöön **Aina päällä -näyttö** (Always-on display) (**Asetukset** > **Näyttö**). Kellotaulu näyttää silloin glukoosiarvosi myös ranteen ollessa alhaalla, eikä tyhjää näyttöä tai pelkkää kelloa.
```

```{admonition} No complication data while the watch is locked
:class: note
Jos kohdassa **Asetukset** > **Turvallisuus ja yksityisyys** (Security and privacy) on asetettu **Lukitustyyppi** (Lock type), kello piilottaa komplikaatioiden tiedot lukittuna, ja kellotaulussa näkyy tyhjiä paikkoja, kunnes avaat lukituksen. Jotta tiedot pysyvät näkyvissä, poista samasta valikosta käytöstä **Piilota tiedot** (Hide information).
```

(wearos-overview-watchface)=

### Yleisnäkymäkellotaulu

{bdg-info}`AAPS 4.0.2+`

**Yleisnäkymäkellotaulu** on yksinkertainen, helppolukuinen kellotaulu. Se näyttää samalta kuin puhelimen yleisnäkymä, joten sinun ei tarvitse opetella kahta erilaista näkymää. Ohje sen asettamiseen kelloon: katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface).

| Kellotaulu                                                        | Myöhemmät hiilihydraatit                                                                                              | Aina päällä -näyttö                                                                               |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| ![Yleisnäkymäkellotaulu](../images/wearos/overview_watchface.png) | ![Yleisnäkymäkellotaulu, jossa näkyy myöhempiä hiilihydraatteja](../images/wearos/overview_watchface_carbs_later.png) | ![Yleisnäkymäkellotaulu aina päällä -näytössä](../images/wearos/overview_watchface_always_on.png) |

Mitä se näyttää:

- Yleisnäkymän **verensokeriympyrä**: glukoosiarvo, delta, lukeman ikä ja trendi. Käyttötilan nuoli ja SMB-merkki ovat renkaassa, kuten puhelimessa. SMB-merkki on pieni kolmio. Se on täytetty, kun viimeisin loop-kierros salli SMB:n. Se on pelkkä ääriviiva, kun loop-kierros ei sallinut SMB:tä, esimerkiksi korkean tilapäisen tavoitteen aikana. Kolmiota ei ole, kun SMB on pois. Syyt löydät puhelimen päänäkymän kohdasta [SMB-kolmio](#aaps-screens-smb-triangle).
- **IOB** ja **COB** ympyrän alla. Hiilihydraatit, jotka syötit myöhempään ajankohtaan, näkyvät nimen **COB** paikalla, esimerkiksi ”32 g myöhemmin”.
- **Insuliini nyt**: yksi rivi, joka kertoo, mitä loop tekee insuliinille nyt. Siinä näkyvät tilapäinen basaali prosentteina (%) ja viimeisin SMB. Kun loop ei ole käynnissä (loop keskeytetty, pumppu irrotettu tai loop poistettu käytöstä), rivillä näkyy jäljellä oleva aika. Jos tilalla ei ole päättymisaikaa, rivillä näkyy tilan nimi.
- **Kaksi sivupalkkia** näytön reunoilla. Oletuksena vasen palkki näyttää **AAPS**-puhelimen akun varauksen ja oikea palkki säiliössä jäljellä olevan insuliinin. Voit muuttaa, mitä kumpikin palkki näyttää, esimerkiksi tavoitteesi, katso [Sivupalkit](#wearos-overview-watchface-side-bars).

Napautus avaa kellosovelluksen vastaavan näkymän:

| Napauta             | Avautuu                |
| ------------------- | ---------------------- |
| Verensokeriympyrä   | _VS-kuvaaja_           |
| Käyttötilan nuoli   | _Käyttötilan valitsin_ |
| IOB                 | _Bolus_                |
| COB                 | _Laskuri_              |
| Insuliini nyt -rivi | _Loopin tila_          |

Napautukset toimivat näin, kun **Komplikaation napautustoiminto** on jätetty arvoon **Oletus**, katso [Komplikaatioihin liittyvät asetukset](#WearOsSmartwatch-complication-settings). Kun **Wear-ohjaus** on pois puhelimessa, käyttötilan nuoli, IOB ja COB avaavat päävalikon.

(wearos-overview-watchface-side-bars)=

**Sivupalkit.** Paina kellotaulua pitkään, napauta **Muokkaa** (Customize) ja valitse tietolähde kohtiin **Ympyrän vasemmalla puolella** ja **Ympyrän oikealla puolella**. Vain näitä kahta sivupalkkia voi muuttaa. Kellotaulun muut osat ovat kiinteitä.

Sivupalkissa on kuvake palkin yläpuolella ja arvo sen alapuolella. Nämä tietolähteet sopivat sivupalkkiin:

- **AAPS**:n **Lähettävän laitteen/puhelimen akku** ja **Säiliö**. Nämä ovat oletukset.
- **AAPS**:n **Tavoite**: tavoitteesi, tai tilapäinen tavoite ja sen jäljellä oleva aika.
- Kellon ja muiden sovellusten tietolähteet, esimerkiksi kellon akku, askeleet tai syke.

Palkki täyttyy, kun tietolähde lähettää arvon, jolla on vaihteluväli tai tavoite, esimerkiksi askeleet kohti päivätavoitettasi. Tietolähde, joka lähettää vain tekstin, näyttää kuvakkeensa ja arvonsa ilman palkkia. Sivupalkin napautus avaa sen tietolähteen näkymän. **AAPS**:n tietolähteet: katso [Komplikaatiot](#Watchfaces-complications).

**Tavoite sivupalkissa.** Valitse **Tavoite**, niin näet tavoitteesi kellotaulussa.

| Ei tilapäistä tavoitetta                                                                                         | Tilapäinen tavoite on käynnissä                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| ![Yleisnäkymäkellotaulu, jossa tavoite on oikeassa sivupalkissa](../images/wearos/overview_watchface_target.png) | ![Yleisnäkymäkellotaulu, jossa tilapäinen tavoite on oikeassa sivupalkissa](../images/wearos/overview_watchface_temp_target.png) |

- **Ei tilapäistä tavoitetta:** tavoitekuvake on palkin yläpuolella ja tavoitteesi sen alapuolella. Palkki on tyhjä.
- **Tilapäinen tavoite on käynnissä:** jäljellä oleva aika on palkin yläpuolella kuvakkeen paikalla. Tilapäinen tavoite on palkin alapuolella. Palkki näyttää, kuinka paljon ajasta on jäljellä: se on alussa täynnä ja lopussa tyhjä.
- **Tilapäinen tavoite ilman päättymisaikaa**, esimerkiksi [tilanteesta](#scenes), jolla ei ole kestoa: palkki on täynnä, eikä aikaa näytetä.

Toisessa kuvassa SMB-kolmio on pelkkä ääriviiva. Tilapäinen tavoite on korkea ja **Ota SMB käyttöön korkealla tilapäisellä tavoitteella** on pois, joten loop ei anna SMB:tä.

Tämän sivupalkin napautus avaa [Tilapäinen tavoite -valitsimen](#WearOsSmartwatch-temp-target-picker). Kun **Wear-ohjaus** on pois puhelimessa, se avaa päävalikon.

**Aina päällä -näyttö.** Aina päällä -näytössä näkyvät kellonaika ja sama verensokeriympyrä himmeämpänä, lukema valkoisena. Kellotaulun muokkaimen kaksi kytkintä näyttävät tai piilottavat muut osat: **Aina päällä: IOB ja COB** ja **Aina päällä: insuliini nyt**. Molemmat ovat oletuksena päällä. Sivupalkkeja ei näytetä aina päällä -näytössä. Lukeman ikä kasvaa itsestään, myös kellon ollessa lepotilassa.

**Vanhat tiedot.** Yli 12 minuuttia vanha lukema on yliviivattu. Kun kello ei ole saanut puhelimesta tietoja 12 minuuttiin, käyttötilan nuoli ja SMB-merkki katoavat. Insuliini nyt -rivi on silloin tyhjä, ja IOB:n ja COB:n kohdalla näkyy ”--”.

### Wear OS 3

Asenna **AAPS Wear** -apk käyttämällä [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) -sovellusta, Easy Fire Toolsia (kuvattu alla) tai ADB:tä.  
**AAPS Wear** -toiminnoissa ei ole rajoituksia.

(BuildingAapsWearOs-WearOS5)=

### Wear OS 4 ja Wear OS 5

Esimerkki: Galaxy Watch 4, 5, 6, 7 ja Ultra tai Pixel Watch, joita **ei** ole vielä päivitetty Wear OS 6:een. Tarkista versio kohdasta **Asetukset** > **Tietoja kellosta** > **Ohjelmisto** (Settings > About watch > Software).

Asenna **AAPS Wear** -apk käyttämällä [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) -sovellusta (Wear OS 5:ssä seuraa [tätä videota](https://www.youtube.com/watch?v=yef_qGvcCnk)). Kaikki **AAPS Wear** -toiminnot toimivat, mutta perinteisiä **AAPS**-kellotauluja rajoittaa yllä olevassa taulukossa kuvattu: Wear OS 4:ssä päivitystahtia rajoitetaan, Wear OS 5:ssä ne pettävät usein.

```{admonition} Wear OS 5
:class: warning
Wear OS 5:ssä AAPS-kellotaulu on valittava Wear Installer 2:lla heti Wear-sovelluksen asentamisen jälkeen: asennusohjelma tarjoaa asennuksen lopussa kellotaulua **AAPS (Custom)**. Jos vaihdat vahingossa toiseen kellotauluun, toista asennus. Kellotaulun asetusten (Tumma, Taustan värinen erotin jne.) muuttaminen ei ehkä ole mahdollista.

Jos perinteinen kellotaulu toimii sinulla nyt, **poista kellon automaattiset päivitykset käytöstä**: seuraava laiteohjelmistopäivitys todennäköisesti rikkoo sen. Jos päivität kuitenkin Wear OS 6:een, lue yllä oleva osio: **AAPS** asentaa silloin oman, uudessa muodossa tehdyn kellotaulunsa.
```

Jos kellotaulu on liian epäluotettava, harkitse sen sijaan [GlucoDataHandler](https://play.google.com/store/apps/details?id=de.michelinside.glucodatahandler)-sovellusta komplikaation kanssa. Se vaatii, että [Ulkoiset kumppanisovellukset](#external-companion-apps) -lisäosa on otettu käyttöön **AAPS**:ssä.

### Wear OS 6 ja uudemmat

Esimerkki: Galaxy Watch 4 ja uudemmat, joissa on One UI 8 Watch, sekä Pixel Watch vuoden 2025 päivityksen jälkeen. Useimmat Galaxy- ja Pixel-kellot ovat saaneet tämän päivityksen.

Asenna **AAPS Wear** -apk käyttämällä [Wear Installer 2](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV) -sovellusta. Perinteiset kellotaulut eivät ole käytettävissä; **AAPS** asentaa puhelimessa valitun kellotaulun automaattisesti, katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface). **AAPS Wear** -toiminnoissa ei ole rajoituksia.

## Samsung Galaxy Watch 4 -älykellon käyttöönotto **AAPS**:n kanssa

Tämä osio olettaa, että älykellot ovat sinulle täysin uusia. Se esittelee suositun kellon, **Galaxy Watch 4**:n, perustoiminnot ja neuvoo sitten vaihe vaiheelta, miten **AAPS** otetaan käyttöön kellossa.

_Tämä ohje on kirjoitettu Galaxy Watchille, jossa on Wear OS 3._ Wear OS 4:ssä ja uudemmissa kello pyytää **pariliitoskoodia**, kun puhelin tai tietokone yhdistää siihen ADB:n kautta. Sekä Wear Installer 2 että [alla](#BuildingAapsWearOs-WearOS5-TShoot) kuvattu päätteen käyttö tukevat sitä.

Tässä perusasennusoppaat kelloille [Galaxy Watch 5](https://www.youtube.com/watch?v=Y5upzOIxwTU) ja [Galaxy Watch 6](https://www.youtube.com/watch?v=D6bq20KzPW0)

## Älykellon perusteet

Kun olet tehnyt kellon perusasetukset yllä olevan videon mukaan, avaa puhelimessa Play Kauppa ja lataa seuraavat sovellukset: ”Galaxy Wearable”, ”Samsung” ja joko ”Easy Fire tools” tai ”Wear Installer 2”.

YouTubessa on paljon muiden tekemiä videoita, jotka auttavat sinua tutustumaan uuteen älykelloosi, esimerkiksi:

[https://www.youtube.com/watch?v=tSVkqWNmO2c](https://www.youtube.com/watch?v=tSVkqWNmO2c)

”Galaxy Wearable” -sovelluksessa on myös käyttöohjeosio. Avaa Galaxy Wearable puhelimessa, etsi kello ja yritä yhdistää kello pariksi puhelimen kanssa. Versiostasi riippuen sinua voidaan pyytää asentamaan Play Kaupasta vielä yksi sovellus, ”galaxy watch 4 plugin” (lataus kestää jonkin aikaa). Asenna tämä puhelimeen ja yritä sitten uudelleen yhdistää kello ja puhelin pariksi Wearable-sovelluksessa. Käy läpi joukko valikoita ja valitse haluamasi asetukset.

## Samsung-tilin luominen

Varmista, että sähköpostitilissä, jolla luot Samsung-tilin, on syntymäaika, jonka mukaan käyttäjä on vähintään 13-vuotias. Muuten Samsungin käyttöoikeuksien hyväksyminen on todella vaikeaa. Jos olet antanut alle 13-vuotiaalle lapsellesi Gmail-tilin ja käytät sitä sähköpostiosoitetta, et voi vain muuttaa sitä aikuisen tiliksi. Yksi kiertotie on muuttaa nykyistä syntymäaikaa niin, että nykyinen ikä on 12 vuotta ja 364 päivää. Seuraavana päivänä tili muuttuu aikuisen tiliksi, ja voit jatkaa Samsung-tilin luomista.

(remote-control-transferring-the-aaps-wear-app-onto-your-aaps-phone)=

## **AAPS**:n Wear-sovelluksen siirtäminen **AAPS**-puhelimeesi

Wear.apk:n voi siirtää Android Studiosta puhelimeesi kahdella tavalla:

a)  siirrä **AAPS**:n Wear-apk-tiedosto USB-kaapelilla puhelimeen ja asenna se sieltä kelloon (”side-load”). Siirrä Wear.apk USB:n kautta puhelimen Lataukset-kansioon; tai

b)  leikkaa ja liitä Wear.apk Android Studiosta Google Driveesi.


Voit asentaa AAPS:n kelloon (side-load) jollakin näistä: 1) Wear Installer 2 2) Easy Fire tools 3) Android Debug Bridge (ADB) Suosittelemme tässä Wear Installer 2:ta, koska videon ohjeet ja vaiheet ovat hyvin selkeitä ja hyvin selitettyjä. Jos Wear Installer 2 ei toimi sinulla, kokeile Easy Fire Toolsia tai ADB:tä, jotka molemmat on kuvattu alla.

### **AAPS** Wearin asentaminen puhelimesta kelloon Wear Installer 2:lla

 ![Wear Installer 2 -sovelluksen kuvake](../images/wearos/wear_installer2_icon.png)

[Malcolm Bryantin](https://www.youtube.com/@Freepoc) kehittämän Wear Installer 2 -sovelluksen voi ladata Google Playsta puhelimeesi. Sillä voit asentaa AAPS:n Wear-sovelluksen kelloon (side-load). Sovelluksessa on kätevä ”how to sideload” -[video.](https://youtu.be/abgN4jQqHb0?si=5L7WUeYMSd_8IdPV)

```{tip}
Wear OS 5 -kelloissa seuraa [tätä videota](https://www.youtube.com/watch?v=yef_qGvcCnk).
Katso vianmääritysvinkit [alta](#BuildingAapsWearOs-WearOS5-TShoot).
```

Siinä on kaikki tarvittavat tiedot (video kannattaa avata toisella laitteella, jotta voit katsoa sitä samalla, kun teet puhelimen asetuksia).

Kuten videossa mainitaan, poista valmiina kellosta käytöstä ADB-virheenkorjaus (ADB debugging), jotta älykellon akku ei tyhjene.

Vaihtoehtoisesti voit (ei kuitenkaan Wear OS 5:ssä):

### **AAPS** Wearin asentaminen kelloon Easy Fire toolsilla

1)   Lataa _[Easy Fire Tools](https://play.google.com/store/apps/details?id=de.agondev.easyfiretools&hl=en)_ Play Kaupasta puhelimeen

![kuva](../images/wearos/easyfire01.png)

2)  Ota kellon kehittäjätila käyttöön (kun kello on otettu käyttöön ja yhdistetty puhelimeen):

Siirry kohtaan **Asetukset** > **Järjestelmä** > **Tietoja** > **Versiot** (Settings > System > About > Versions; valikoiden nimet vaihtelevat kellomerkin mukaan — joissakin kelloissa se on **Tietoja kellosta** > **Ohjelmistotiedot** > **Ohjelmistoversio**).

![kuva](../images/wearos/easyfire02.png)

Napauta nopeasti useita kertoja kohtaa **Koontiversion numero** (Build number) tai **Ohjelmistoversio** (Software version), kunnes ilmoitus kertoo, että olet nyt kehittäjä.

![kuva](../images/wearos/easyfire03.png)

Palaa kohtaan **Asetukset** > **Järjestelmä**: siellä näkyy nyt uusi valikko **Kehittäjäasetukset** (Developer options).

Ota kohdassa **Kehittäjäasetukset** käyttöön **ADB-virheenkorjaus** (ADB debugging) ja **Langaton virheenkorjaus** (Wireless debugging) ja vahvista kehotteet. Langaton virheenkorjaus näyttää sitten kellon kohdan **IP-osoite ja portti** (IP address & Port), esimerkiksi: **192.168.1.214** : 5555. Tarvitset vain IP-osoitteen (tässä **192.168.1.214**), et kaksoispisteen jälkeistä porttinumeroa. Huomaa, että IP-osoite voi muuttua, esimerkiksi aina kun vaihdat AAPS:lle uuden puhelimen.

![kuva](../images/wearos/easyfire04.png)

VAIHE 3)     Syötä IP-osoite, _esim._ **192.168.1.214**, puhelimen Easy Fire toolsiin (avaa vasemmalta hamburger-valikko, valitse asetukset ja syötä IP-osoite).

![kuva](../images/wearos/easyfire05.png)

Napsauta sitten oikean yläkulman pistorasiakuvaketta. Se muuttuu vihreäksi, kun yhteys on muodostettu.

![kuva](../images/wearos/easyfire06.png)


VAIHE 4) Asenna aaps-wear.apk älykelloon (side-load eli siirto) Easy Fire toolsilla [näiden](https://wearablestouse.com/blog/2022/01/04/install-apps-apk-samsung-galaxy-watch-4/?utm_content=cmp-true) ohjeiden mukaan


![kuva](../images/wearos/easyfire07.png)


(BuildingAapsWearOs-WearOS5-TShoot)=

### Päätteen käyttäminen
Yhdistä älykello ja tietokone samaan Wi-Fi-verkkoon.

- Lataa ADB asennusta varten osoitteesta: https://developer.android.com/tools/releases/platform-tools
- Avaa pääte.
- Luo Windowsissa levylle `C:` uusi kansio nimeltä `adb`. Avaa edellä lataamasi tiedosto `platform-tools-latest-windows.zip`. Kopioi kaikki `platform-tools`-kansion tiedostot kansioon `C:\adb` ja avaa tämä kansio komentokehotteessa (napsauta hiiren oikealla ja valitse Open in Terminal). Kirjoita alla oleva komento, joka asettaa polun ADB:n kansioon: `setx PATH "%PATH%;C:\adb"`
- Macissa voit asentaa sen käsin asentamisen sijaan homebrew'lla: `brew install android-platform-tools`

Kellossa:
- Siirry kohtaan Asetukset → Tietoja kellosta → **Ohjelmistotiedot** (Settings → About watch → Software Information)
- Napauta Ohjelmistoversio-kohtaa (Software version) 7 kertaa, kunnes näet ilmoituksen kehittäjätilan käyttöönotosta (Developer mode enabled).
- Siirry kohtaan Asetukset → Kehittäjäasetukset (Settings → Developer options). Ota käyttöön **ADB-virheenkorjaus** (ADB debugging)
- Siirry kohtaan Asetukset → Kehittäjäasetukset → Langaton virheenkorjaus → **Muodosta laitepari uuden laitteen kanssa** (Settings → Developer options → Wireless debugging → Pair new device)

Näkyviin tulevat Wi-Fi-pariliitoskoodi sekä IP-osoite ja portti:

![Kellon näyttö, jossa näkyvät Wi-Fi-pariliitoskoodi sekä IP-osoite ja portti](../images/wearos/watch_wifi_pairing_code.png)

- Kirjoita päätteeseen: `adb pair ipaddress:port` Esim. `adb pair 10.10.1.125:36299`
- Sinulta kysytään pariliitoskoodia. Syötä se.
- Näet vastauksen:<br> `Successfully paired to 10.10.1.125:36299 [guid=adb-RXXXW20LMKJY-eh5zBj]`<br>
- Kirjoita päätteeseen: <br>`adb devices`.<br> Näet jotain tällaista:<br> `List of devices attached`<br> `10.10.1.125:36299  offline`<br> `adb-RFAW20LMKJY-eh5zBj._adb-tls-connect._tcp   device`<br>

- Siirry nyt tietokoneellasi kansioon, jossa Wear-apk on, ja kirjoita<br> `adb install wear-full.apk` <br>ja korvaa wear-full.apk oman apk-tiedostosi nimellä.
- Näet:<br> `Performing Streamed Install`<br> `Success`


(wear-os-5-troubleshooting)=

### Yleisiä vianmääritysohjeita Wear OS 5:lle

- Älä käytä Wi-Fi Tethering -toimintoa. Se ei toimi.
- Sinun ei tarvitse ottaa ADB-virheenkorjausta (adb debugging) käyttöön puhelimessa (vain kellossa). Poista ADB-virheenkorjaus (adb debugging) käytöstä puhelimessa.
- Varmista, että yhdistät paikalliseen verkkoon, jossa puhelin ja kello näkevät toisensa (älä yhdistä Wi-Fi-vierasverkkoon).
- Varmista, että kello ja puhelin ovat samassa verkossa ja samassa Wi-Fi-laitteessa. Erityisesti Wi-Fi-toistimet tai tukiasemat voivat aiheuttaa ongelmia.
- Ole lähellä pääreititintäsi ja käynnistä sitten sekä puhelin että kello uudelleen.

**Pariliitos:**

- Kello: Langaton virheenkorjaus (Wireless Debugging): kirjoita IP-osoite muistiin.
- Wear Installer: syötä IP-osoite Wear Installer -sovellukseen.
- Valitse Muodosta laitepari (Pair new) ja kirjoita muistiin näytetty yhdistämiskoodi ja porttinumero.
- Wear Installer: syötä pariliitoskoodi + välilyönti + porttinumero.
- Wear Installerin pitäisi ilmoittaa, että pariliitos onnistui. Jos ei, sulje Wear Installer ja yritä uudelleen.

Kun laitteet on yhdistetty pariksi, voit asentaa AAPS:n Wear-apk:n:

- Poistu Wear Installerista / sulje se ja käynnistä se uudelleen.
- Kirjoita Langaton virheenkorjaus (Wireless debugging) -näkymästä muistiin IP-osoite ja porttinumero ja tarkista tai syötä ne Wear Installeriin.
- Huomaa: porttinumero on eri kuin pariliitoksessa käytetty!

## Kellon ja puhelimen välisen yhteyden määrittäminen **AAPS**:ssä

Viimeinen vaihe on määrittää puhelimen **AAPS** toimimaan yhdessä kellon **Wear.apk**:n kanssa. Ota tätä varten käyttöön Wear-lisäosa:

* Avaa puhelimen **AAPS**-sovellus

* Avaa vasemman yläkulman **valikko** (☰) ja siirry kohtaan **Kokoonpano** > **Viestintä**

* Valitse ruutu **Wear**

![Kokoonpano > Viestintä, Wear käytössä](../images/v4/Configuration/configuration_communication_wear.png)

Jos haluat antaa boluksia tai tehdä muita toimintoja kellosta, ota käyttöön myös **Wear-ohjaus** kohdassa [Asetukset > Wear](#preferences-wear).

Jos haluat vaihtaa toiseen **AAPS**-kellotauluun, paina kellon aloitusnäytössä kellotaulua pitkään ja napauta **Muokkaa** (Customize). Pyyhkäise sitten oikealle, kunnes näet kaikki **AAPS**-kellotaulut.

Jos **AAPS**:n Wear.apk on asennettu älykelloon onnistuneesti, se näyttää tältä:


![Wear-lisäosa, jossa näkyy yhdistetty Galaxy Watch, ja AAPS-sovellus kellossa](../images/wearos/wear_apk_installed.png)


Joissakin älykelloissa, kuten Samsung Galaxyssa, Samsung Galaxyn lisäominaisuuksien (Advanced Features) asetuksen ”Etäyhteys” (Remote Connection) on oltava **päällä**, jotta **Wear.apk**:ta ja **AAPS**:ää voi käyttää etänä Wi-Fin kautta.

![Galaxy Wearable, lisäominaisuudet (Advanced features), etäyhteys (Remote connection) päällä](../images/wearos/galaxy_wearable_remote_connection.png)

(wear-os-watch-phone-communication)=

### **AAPS**-kellon ja **AAPS**-puhelimen välisen yhteyden vianmääritys

1.  Jos EasyFire tools ei yhdistä tai saat ilmoituksen ”authorisation failed” > tarkista, että IP-osoite on syötetty oikein.
2.  Tarkista, että älykello on yhteydessä internetiin (eikä vain yhdistetty puhelimeen Bluetoothilla).
3.  Tarkista, että **AAPS**-puhelin ja älykello on yhdistetty pariksi tai linkitetty Samsung-sovelluksessa.
4.  Voi myös auttaa, jos käynnistät puhelimen ja älykellon kokonaan uudelleen (eli sammutat puhelimen ja käynnistät sen uudelleen)
5.  Jos olet onnistunut lataamaan Wear.apk:n puhelimeesi, mutta et saa verensokeritietoja, _tarkista_, että olet asentanut kelloon oikean **AAPS**:n Wear-apk:n: selainrakennuksen kellosovellus on tiedosto `aaps-wear-….apk`, katso [Wear-sovelluksen rakentaminen](../WearOS/BuildingAapsWearOS.md). Jos asentamasi tiedosto on jokin seuraavista: a) **AAPSClient**:n Wear-apk (kun puhelimessa on **AAPS**); b) `.aab`-tiedosto; tai c) tiedosto, jonka nimessä on sana ”debug”, et ole valinnut oikeaa Wear OS -apk:ta rakentamisen aikana.
6.  Tarkista, ettei reitittimesi eristä laitteita toisistaan.

Lisää vianmääritysvinkkejä löytyy [täältä](https://freepoc.org/wear-installer-help-page/#:~:text=If%20you%20are%20having%20problems,your%20phone%20and%20your%20watch.)

(WearOS_changing-to-AAPS-watchface)=

## AAPS-kellotauluun vaihtaminen WearOS-kellossa

AAPS:n Wear OS -APK:n tavallisessa versiossa on useita kellotauluja. Ne ovat käytettävissä, kun olet asentanut AAPS:n Wear-APK:n kelloosi. Näin valitset niistä yhden:

1. Paina kellossasi (oletuksena WearOS) pitkään nykyistä kellotaulua, jolloin kellotaulun valintanäyttö avautuu. Vieritä aivan oikealle, kunnes näet painikkeen ”Lisää kellotaulu” (Add Watch Face), ja valitse se

![Kellotaulun valintanäyttö ja Lisää kellotaulu (Add watch face) -painike](../images/wearos/watchface_add.png)

2. Vieritä luetteloa, kunnes löydät kohdan ”AAPS (Custom)” (kellosta riippuen asennettujen sovellusten kellotaulut näkyvät osiossa ”Ladatut” (Downloaded) tai sovelluksittain ryhmiteltyinä), ja napsauta kuvan keskeltä lisätäksesi sen nykyisten kellotaulujen pikaluetteloosi. Älä välitä ”AAPS (Custom)” -kellotaulun nykyisestä ulkoasusta. Valitset haluamasi ulkoasun seuraavassa vaiheessa.

![AAPS-kellotaulujen luettelo, jossa AAPS (Custom)](../images/wearos/watchface_list_aaps.png)

3. Avaa nyt AAPS puhelimessasi ja avaa Wear-lisäosa: **Kokoonpano** > **Viestintä** > **Wear** > **Avaa lisäosa** (valitse ensin **Wear**, jos se ei ole käytössä).

![Wear-lisäosa ja Mukautettu kellotaulu -kortti](../images/wearos/wear_plugin_custom_watchface.png)

4. Napsauta painiketta ”Lataa kellotaulu” ja valitse haluamasi kellotaulu

![Valitse mukautettu kellotaulu -luettelo](../images/wearos/select_custom_watchface.png)

5. Tarkista kellosi: ”AAPS (Custom)” -kellotaulun pitäisi nyt näyttää valitsemasi ulkoasu. Anna sille muutama sekunti aikaa päivittyä. Puhelimen **Wear**-näkymässä näkyy nyt ladatun kellotaulun nimi ja sen esikatselu. **Kellotaulun tiedot** näyttää kellotaulun tiedot ja sen sisältämät kentät, ja **Lisää kellotauluja** avaa [vaihtosivuston](../ExchangeSiteCustomWatchfaces/index.md), josta voit ladata muita mukautettuja kellotauluja. Voit nyt mukauttaa komplikaatioita ym. painamalla kellotaulua pitkään ja painamalla sitten kellotaulun kuvan alla olevaa painiketta ”Muokkaa” (Customize).

```{admonition} Complications on a custom watchface
:class: note
Mukautetun kellotaulun muodon versiolla 3.0 tai uudemmalla tehdyissä mukautetuissa kellotauluissa voi olla enintään viisi komplikaatiopaikkaa, joiden sijainnin ja koon kellotaulu määrittää (**Komplikaatioiden asettelu**). Paina kellossa kellotaulua pitkään, napauta **Muokkaa** (Customize) ja napauta kohtia **Komplikaatio 1**–**Komplikaatio 5** valitaksesi kunkin paikan tietolähteen. Samat rivit näkyvät kellon AAPS-sovelluksessa kohdassa **Asetukset** > **AAPS(Custom)**; rivin napauttaminen avaa saman valitsimen. **Komplikaatiotyypin etusija** määrää, suosiiko paikka arvoa tai mittaria, tekstiä vai kuvaketta, kun tietolähde tarjoaa useita. Muutettu prioriteetti tulee voimaan vasta, kun valitset kyseiselle paikalle seuraavan kerran tietolähteen.

Nämä paikat toimivat vain kelloissa, joissa on **Wear OS 5 tai vanhempi**, jolloin mukautettu kellotaulu toimii oikeana kellotauluna. **Wear OS 6:ssa ja uudemmissa** mukautettu kellotaulu näytetään kuvana ilman komplikaatiopaikkoja, eikä yllä olevia vaiheita 1 ja 2 tarvita: varmista, että puhelimen **Wear**-lisäosassa on kohdassa **Kelloon asennettu kellotaulu** valittuna **Mukautettu kellotaulu** (katso [AAPS:n asentama kellotaulu](#wearos-aaps-v4-watchface)).
```

## AAPSv2-kellotaulu – selite

![AAPSv2-kellotaulun selite](../images/wearos/Watchface_Legend.png)

A - aika edellisestä loopin ajosta

B - CGM-lukema

C - minuutteja edellisestä CGM-lukemasta

D - muutos edelliseen CGM-lukemaan (mmol tai mg/dL)

E - CGM-lukeman keskimääräinen muutos viimeisten 15 minuutin aikana

F - puhelimen akku

G - basaalitaso (tavallisella tasolla yksikössä U/h, tilapäisen basaalin (TBR) aikana prosentteina)

H - BGI (blood glucose impact, verensokerivaikutus) -> kuinka paljon verensokerin ”pitäisi” nousta tai laskea pelkän insuliinin vaikutuksen perusteella.

I - hiilihydraatit (aktiiviset hiilihydraatit | tulevat jatketut hiilihydraatit)

J - aktiivinen insuliini (boluksesta | basaalista)
