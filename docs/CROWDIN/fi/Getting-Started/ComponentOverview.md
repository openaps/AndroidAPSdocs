# Järjestelmän osat

**AAPS** ei ole pelkkä (itse koottu) sovellus; se on yksi closed loop -järjestelmäsi useista osista. Ennen kuin valitset osat, kannattaa tutustua niiden dokumentaatioon.

![Järjestelmän osat](../images/modules.png)

```{admonition} IMPORTANT SAFETY NOTICE
:class: important

Tässä dokumentaatiossa kuvatut **AAPS**:n turvaominaisuudet perustuvat järjestelmäsi rakentamiseen käytettyjen laitteiden turvaominaisuuksiin. Jotta voit sulkea automaattisen insuliinin annostelun loopin, on äärimmäisen tärkeää käyttää vain insuliinipumppua ja CGM-järjestelmää, jotka on testattu, toimivat täysin ja jotka maasi viranomaiset ovat hyväksyneet. Näihin osiin tehdyt laitteisto- tai ohjelmistomuutokset voivat aiheuttaa odottamatonta insuliinin annostelua, mikä on käyttäjälle merkittävä riski. Jos löydät tai sinulle tarjotaan rikkinäisiä, muokattuja tai itse tehtyjä insuliinipumppuja tai CGM-vastaanottimia, **älä käytä** niitä **AAPS**-järjestelmän rakentamiseen.

Lisäksi on yhtä tärkeää käyttää vain alkuperäisiä tarvikkeita, kuten asettimia, kanyyleja ja insuliinisäiliöitä, jotka valmistaja on hyväksynyt käytettäväksi pumppusi tai CGM:si kanssa. Testaamattomat tai muokatut tarvikkeet voivat tehdä CGM-arvoista epätarkkoja ja aiheuttaa virheitä insuliinin annostelussa. Väärin annosteltuna insuliini on erittäin vaarallista - älä leiki hengelläsi muokkaamalla tarvikkeitasi.

Lopuksi: et saa käyttää SGLT2:n estäjiä (gliflotsiineja), koska ne laskevat verensokeria arvaamattomasti. Yhdistelmä järjestelmän kanssa, joka laskee basaalitasoja verensokerin nostamiseksi, on erityisen vaarallinen: gliflotsiinin vuoksi verensokeri ei ehkä nouse, ja seurauksena voi olla vaarallinen insuliinin puute. [Lisätietoja täällä](#PreparingForAaps-no-sglt-2-inhibitors).
```

## Välttämättömät osat

### Hyvä yksilöllinen annostusalgoritmi diabeteksesi hoitoon

Vaikka tätä ei voi tehdä tai ostaa, se on luultavasti aliarvioiduin ”osa” — mutta se on välttämätön. Kun annat algoritmin auttaa diabeteksesi hoidossa, sen on tiedettävä oikeat asetukset, jotta se ei tee vakavia virheitä. Vaikka sinulta puuttuisi vielä muita osia, voit jo tarkistaa ja säätää **profiiliasi** yhdessä diabetestiimisi kanssa.

**Profiiliin** kuuluvat:

- BR (basaalitasot): antaa taustainsuliinin;
- ISF (insuliiniherkkyys): kuinka paljon 1 yksikkö insuliinia laskee verensokeriasi;
- CR (hiilihydraattisuhde): kuinka monta grammaa hiilihydraattia yksi yksikkö insuliinia kattaa.

Useimmat loopin käyttäjät käyttävät vuorokaudenajan mukaan vaihtelevia BR-, ISF- ja CR-arvoja, jotka mukautuvat päivän aikana hormonien vuoksi vaihtelevaan insuliiniherkkyyteen.

**Profiilin** lisäksi sinun on määritettävä **insuliinisi** kohdassa **Hallinta → Insuliiniasetukset**, mukaan lukien sen DIA (insuliinin vaikutusaika) — katso [Insuliiniasetukset](#Config-Builder-insulin-dia).

Lisätietoja **profiilista** on [sitä käsittelevällä sivulla](../SettingUpAaps/YourAapsProfile.md).

### Puhelin

Katso erillinen sivu [Puhelimet](../Getting-Started/Phones.md).

### Insuliinipumppu

Katso erillinen sivu [Yhteensopivat pumput](../Getting-Started/CompatiblePumps.md).

**Joidenkin pumppumallien hyvät ja huonot puolet**

Combo, Insight ja vanhemmat Medtronic-pumput ovat luotettavia pumppuja, ja niitä voi käyttää loopin kanssa. Comboon on valittavana paljon enemmän infuusiosettityyppejä, koska siinä on tavallinen Luer-Lock-liitin. Lisäksi sen paristo on tavallinen paristo, jonka voi ostaa miltä tahansa huoltoasemalta tai ympäri vuorokauden auki olevasta kaupasta, ja hätätilanteessa sen voi varastaa/lainata hotellihuoneen kaukosäätimestä ;-).

DanaR/RS- ja Dana-i-pumppujen edut Comboon verrattuna ovat kuitenkin:

- Ensimmäinen pariksi yhdistäminen on helpompaa Dana-i/RS-pumpulla. Tämä tehdään kuitenkin yleensä vain kerran, joten sillä on merkitystä vain, jos haluat testata uutta ominaisuutta eri pumpuilla.
- Toistaiseksi Combo toimii lukemalla pumpun näyttöä (screen parsing). Yleensä se toimii hyvin, mutta se on hidas. Loopin kannalta tällä ei ole suurta merkitystä, koska kaikki tapahtuu taustalla. Silti yhteyden täytyy olla auki paljon pidempään, joten on myös enemmän aikaa, jolloin Bluetooth-yhteys voi katketa. Se ei ole kovin kätevää, jos kävelet pois puhelimesi luota bolusta annettaessa ja ruokaa laittaessa.
- Combo värisee tilapäisen basaalin (TBR) päättyessä, DanaR värisee (tai piippaa) SMB:n yhteydessä. Yöllä käytät todennäköisesti enemmän tilapäisiä basaaleja (TBR) kuin SMB:tä.  Dana-i/RS-pumpun voi asettaa niin, että se ei piippaa eikä värise.
- Koska Dana-i/RS-pumpun historian ja hiilihydraatit voi lukea muutamassa sekunnissa, puhelinta on helppo vaihtaa ilman verkkoyhteyttä, ja loop voi jatkua heti, kun ensimmäiset CGM-arvot ovat tulleet.
- Kaikki pumput, joiden kanssa **AAPS** voi viestiä, ovat toimitettaessa vedenpitäviä. Vain Dana-pumput ovat lisäksi ”takuun puolesta vedenpitäviä” suljetun paristokotelon ja säiliön täyttöjärjestelmän ansiosta.

### Verensokerilähde

Katso erillinen sivu [Yhteensopivat CGM-järjestelmät](../Getting-Started/CompatiblesCgms.md).

### **AAPS**-.apk-tiedosto

Järjestelmän pääosa. Jotta voit asentaa sovelluksen, sinun on ensin rakennettava (build) apk-tiedosto itse. Ohjeet ovat [täällä](../SettingUpAaps/BuildingAaps.md).

### Raportointipalvelin

Raportointipalvelin näyttää glukoosi- ja hoitotietosi ja luo raportteja tarkkaa analyysia varten. AAPS:n kanssa voi tällä hetkellä käyttää kahta raportointipalvelinta: [Nightscout](#SettingUpTheReportingServer-nightscout) ja [Tidepool](#SettingUpTheReportingServer-tidepool). Molemmilla voi tarkastella diabetestietojasi pitkältä ajalta, ja ne antavat tilastoja **tavoitealueella vietetystä ajasta** (TIR) ja muista mittareista.

Raportointipalvelin on riippumaton muista osista. Jos et halua käyttää raportointipalvelinta, se ei ole pakollinen **AAPS**:n pitkäaikaisessa käytössä. Sinun on kuitenkin otettava se käyttöön, koska sitä tarvitaan [**tehtävän 1**](#objectives-objective1) suorittamiseen.

Lisätietoja raportointipalvelimen käyttöönotosta on [täällä](../SettingUpAaps/SettingUpTheReportingServer.md).

## Valinnaiset osat

### Älykello

Voit valita minkä tahansa älykellon, jossa on **Wear OS 3** tai uudempi. Lisätietoja on sivulla [Älykellot](../Getting-Started/Watches.md).

Käyttäjät kokoavat [luetteloa testatuista puhelimista ja kelloista](#Phones-list-of-tested-phones). **AAPS**:n kanssa voi käyttää erilaisia kellotauluja, jotka löydät [täältä](../WearOS/WearOsSmartwatch.md).

### xDrip

Vaikka et tarvitsisi xDrip-sovellusta **verensokerilähteeksi**, voit silti käyttää sitä esimerkiksi hälytyksiin tai verensokerin näyttämiseen eri tavalla. Voit luoda niin monta hälytystä kuin haluat, määrittää, milloin hälytys on käytössä, valita, saako se ohittaa äänettömän tilan, jne. Tietoja xDripistä on [täällä](../CompatibleCgms/xDrip.md). Huomaa, että tämän sovelluksen dokumentaatio ei ole aina ajan tasalla, koska sovellus muuttuu nopeasti.

## Mitä tehdä odottaessa osia

Kaikkien loopin sulkemiseen tarvittavien osien hankkiminen kestää joskus jonkin aikaa. Ei hätää, odottaessa voi tehdä paljon asioita. Basaalitasot (BR), hiilihydraattisuhde (IC), insuliiniherkkyyskertoimet (ISF) jne. on **välttämätöntä** tarkistaa ja tarvittaessa mukauttaa. Myös open loop voi olla hyvä tapa testata järjestelmää ja tutustua **AAPS**:ään. Tässä tilassa **AAPS** antaa hoitosuosituksia, jotka voit toteuttaa käsin.

Voit jatkaa tämän dokumentaation lukemista, olla yhteydessä muihin loopin käyttäjiin verkossa tai kasvokkain, [lukea](../UsefulLinks/BackgroundReading.md) dokumentaatiota tai sitä, mitä muut loopin käyttäjät kirjoittavat (ole kuitenkin varovainen: kaikki ei ole oikein tai sopivaa sinulle).

**Valmista?** Jos sinulla on kaikki **AAPS**-järjestelmän osat koossa (onnittelut!) tai ainakin tarpeeksi open loop -tilan aloittamiseen, lue ensin [tehtävien kuvaus](../SettingUpAaps/CompletingTheObjectives.md) ennen jokaista uutta tehtävää ja ota laitteistosi käyttöön.
