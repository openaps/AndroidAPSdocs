(global-search)=
# Yleinen haku

**AAPS** v4:n päänäkymän yläreunassa on **yleinen haku** -kenttä. Kirjoita sana, niin haku käy läpi koko sovelluksen kerralla — lisäosat, valintaikkunat, asetusnäkymät ja yksittäiset asetukset — ja, jos olet verkossa, myös **AndroidAPS-dokumentaation**. Se on nopein tapa siirtyä asetukseen tai näkymään, vaikka et muistaisi, missä se on.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Haun avaaminen

Napauta **🔍 Hae** -kenttää **päänäkymän** yläreunassa (☰-valikon vieressä). Aloita kirjoittaminen. Tulokset näkyvät kirjoittaessasi (lyhyen tauon jälkeen) luokittain ryhmiteltyinä:

![Yleisen haun tulokset luokittain ryhmiteltyinä](../images/v4/Search/search_results.png)

Kun kenttä on tyhjä, **AAPS** näyttää **Viimeisimmät haut** -luettelon, uusin ensin (enintään kymmenen). Suorita haku uudelleen napauttamalla sitä, tai poista vain kyseinen haku luettelosta napauttamalla rivin lopussa olevaa **✕**-painiketta. Haku lisätään luetteloon, kun avaat yhden sen tuloksista, joten puoliksi kirjoitettuja sanoja ei tallenneta. Luettelo tallennetaan vain tähän puhelimeen: se ei sisälly asetusten vientiin, eikä sitä lähetetä **AAPSClient**-sovellukseen.

Tyhjennä kenttä **✕**-painikkeella tai sulje haku laitteen **Takaisin**-painikkeella.

---

## Hae englanniksi *tai* omalla kielelläsi

Tämä kannattaa tietää: haku vertaa hakusanaa **sekä** **valitsemasi kielen** tekstiin **että** alkuperäiseen **englanninkieliseen** tekstiin.

- Jos sovelluksesi on esimerkiksi saksaksi tai tšekiksi, voit kirjoittaa **käännetyn** sanan **tai** **englanninkielisen** sanan — kumpi tahansa löytää asetuksen.
- Osuma **käännettyyn** otsikkoon on järjestyksessä ensimmäisenä, sitten **englanninkielinen** otsikko ja sen jälkeen käännetyt ja englanninkieliset **kuvaukset**.
- Haku ei huomioi **tarkkeita** (joten *ů* vastaa *u*:ta ja *é* vastaa *e*:tä), eikä se **erottele isoja ja pieniä kirjaimia**.

Näin englanniksi kirjoitettu ohje tai foorumiviesti vie sinut silti oikeaan asetukseen, vaikka puhelimesi näyttäisi kaiken käännettynä.

---

## Mitä haku kattaa

Tulokset on ryhmitelty näihin luokkiin:

- **Lisäosat** — jokainen buildissasi näkyvä lisäosa (samat, jotka on lueteltu [kokoonpanossa](../SettingUpAaps/ConfigBuilder.md)). Jokaisella lisäosarivillä on oma **käyttöönottokytkin**, joten voit ottaa lisäosan käyttöön tai poistaa sen käytöstä suoraan tuloksista. Kun napautat käytöstä poistetun (kytkettävän) lisäosan riviä, lisäosa otetaan käyttöön. If your settings are [protected](#Preferences-settings-protection), switching a plugin asks for your settings password.
- **Valintaikkunat** — hoito-, toiminto- ja hallintanäkymät (Boluslaskuri, Insuliini, Jatkettu bolus, Kalibrointi, Tilapäinen tavoite, Profiili, …). Näkymät, jotka eivät koske buildiasi, jätetään pois (esimerkiksi *Yhdistä pariksi masterin kanssa* master-laitteessa ja *Valtuutetut clientit* client-laitteessa).
- **Asetusryhmät** — asetusten **näkymät** ja alanäkymät, sekä sisäänrakennetut (Yleiset, Ulkoasu, Suojaus, Hälytykset, Ylläpito, …) että lisäosien omat, sekä dialogeista avattavat pienet asetusryhmät (Täyttö-painikkeet, Insuliini- ja Hiilihydraatit-painikkeiden askeleet, tilavalojen kynnysarvot, boluslaskurin asetukset, …).
- **Asetukset** — jokainen **yksittäinen asetus**, jolla on otsikko. Ne suodatetaan sovellusversiosi ja käyttötilasi mukaan, joten näet vain asetukset, jotka todella koskevat sinua (APS / NSClient / pumpun ohjaus).
- **Dokumentaatio** — sivut verkossa olevasta **AndroidAPS-dokumentaatiosta** (katso alla).

```{admonition} Settings that belong to a disabled plugin
:class: note
Asetus, jonka lisäosa on tällä hetkellä **poistettu käytöstä**, näkyy silti — **harmaana** eikä sitä voi napauttaa — ja siinä on huomautus *”Lisäosa … ei ole käytössä”*. Näin tiedät, että asetus on olemassa ja mikä lisäosa on otettava käyttöön, jotta pääset siihen.

![Harmaana näkyvä asetus käytöstä poistetusta lisäosasta](../images/v4/Search/search_disabled_plugin.png)
```

---

## Dokumentaatiotulokset (verkossa)

Paikallisen haun aikana **AAPS** hakee samanaikaisesti myös virallisesta **AndroidAPS-dokumentaatiosta** (ReadTheDocs-palvelussa). Osuvat sivut näkyvät alareunassa **Dokumentaatio**-ryhmässä, kukin 📖-kuvakkeen, osion otsikon ja lyhyen otteen kanssa:

![Dokumentaation (wikin) tulokset otteineen](../images/v4/Search/search_documentation.png)

- Jos dokumentaatio on käännetty sovelluksesi kielelle, **AAPS** hakee käännetyiltä ja englanninkielisiltä sivuilta samaan aikaan. Omankieliset sivut tulevat ensin, sitten ne englanninkieliset sivut, joita ei ollut jo löydetty.
- Kun napautat dokumentaatiotulosta, sivu avautuu **selaimessasi**.
- Dokumentaatiohaku vaatii **internetyhteyden** — kun olet offline-tilassa, näet sen sijaan huomautuksen *“Dokumentaation haku vaatii internetyhteyden”*, ja paikalliset (sovelluksen sisäiset) tulokset toimivat edelleen normaalisti.

---

## Tuloksen avaaminen

Napauta tulosta, niin siirryt suoraan siihen:

- **Lisäosa** → avaa lisäosan.
- **Valintaikkuna** → avaa näkymän tai valintaikkunan.
- **Asetusluokka** → avaa asetusnäkymän.
- **Asetus** → avaa asetuksen **paikallaan** (siirtyy siihen sen omassa näkymässä).
- **Dokumentaatio** → avaa sivun selaimessasi.

Asetusten ja suojattujen toimintojen avaaminen noudattaa edelleen **[suojausta](#Preferences-protection)** (PIN-koodi/salasana) täsmälleen samoin kuin jos olisit siirtynyt sinne itse. Kun olet käyttänyt tulosta, voit palata hakutuloksiin painamalla **Takaisin**.

---

## Oikoteitä kokeneille käyttäjille

Kaksi erityistä hakua listaa kokonaisen luokan kerralla:

- `%PLUGINS%` — listaa **kaikki** lisäosat.
- `%DIALOGS%` — listaa **kaikki** valintaikkunat ja toimintonäkymät.

---

```{admonition} The index stays current
:class: note
Hakuindeksi rakennetaan, kun haet ensimmäisen kerran, ja se pidetään sen jälkeen valmiina. Se rakennetaan automaattisesti uudelleen, kun **otat lisäosan käyttöön tai poistat sen käytöstä** tai **vaihdat sovelluksen kieltä**, joten tulokset vastaavat aina nykyisiä asetuksiasi.
```

---


<!-- =====================================================================
     Screenshots captured from a real master device (query "bolus"):
       - search_results.png        (categorized local results: Dialogs / Preference categories / Preferences)
       - search_disabled_plugin.png (greyed-out preference from a disabled plugin)
       - search_documentation.png   (online ReadTheDocs results with 📖 icon + snippets)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
