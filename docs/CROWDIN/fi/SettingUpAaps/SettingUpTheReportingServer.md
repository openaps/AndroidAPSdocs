# Raportointipalvelimen käyttöönotto

**AAPS**:n kanssa voi tällä hetkellä käyttää kahta raportointipalvelinta:

- [Nightscout](https://nightscout.github.io/)
- [Tidepool](https://www.tidepool.org/)

![Raportointipalvelimet](../images/Building-the-App/ReportingServer.png)

Suosittelemme Nightscoutin käyttöä.

(SettingUpTheReportingServer-nightscout)=
## Nightscout

Nightscout on verkkosovellus, joka voi tallentaa ja näyttää CGM-tietosi ja **AAPS**-tietosi sekä luoda raportteja. Se on tehokas alusta, joka on ollut integroituna **AAPS**:ään jo vuosia. Sen avulla käyttäjät ja heidän omaisensa voivat seurata potilaan diabetestietoja lähes reaaliajassa (tietojen vastaanoton ja tietojen saataville tulon välillä voi kulua vain muutama sekunti, jos kaikkien osien välillä on riittävä Internet-yhteys). Sen kautta kulkevat myös etäkomennot, joita omaiset lähettävät **AAPS**:lle **AAPSClient**-sovelluksesta (katso [Master ↔ Client -ohjaus](#client-master-control)).

Nightscout on avointa lähdekoodia. Kuka tahansa voi luoda ja ylläpitää Nightscout-palvelinta joko ilmaisten tai maksullisten palvelujen avulla.

Lisätietoa löydät [Nightscout-projektin verkkosivustolta](http://nightscout.github.io/).

### Vaihtoehto 1 – Ota Nightscout-palvelin käyttöön itse

Oman Nightscout-raportointipalvelimen luominen voi vaatia yhden tai useamman verkkopohjaisen sovelluksen, joita on ylläpidettävä. Jotta palvelu pysyy täysin ilmaisena, voit joutua siirtämään Nightscout-sivustosi ja tietosi muualle, jos ja kun palveluntarjoajat poistavat ilmaisen tason.

Kuvaus siitä, miten voit ottaa Nightscoutin käyttöön, sekä eri käyttövaihtoehtojen edut ja haitat ja arvio kustannuksista löytyvät [täältä](https://nightscout.github.io/nightscout/new_user/#free-diy).

### Vaihtoehto 2 – Maksa ylläpidetystä Nightscout-palvelusta

Eri palveluntarjoajat tarjoavat myös vaihtoehtoja, joissa ne ylläpitävät Nightscoutia puolestasi kuukausimaksua vastaan. Kustannukset ovat kohtuulliset, ja ylläpidetyn vaihtoehdon etu on, että sinun ei tarvitse olla IT-osaaja eikä sinulla tarvitse olla omaa käyttöinfrastruktuuria.


Nykyiset Nightscout-käyttäjät voivat aika ajoin miettiä uudelleen, missä ja miten heidän Nightscout-palvelintaan ylläpidetään, ja vaihtaa toiseen vaihtoehtoon, jos se sopii heille paremmin.

Joitakin ylläpidettyjä Nightscout-palveluja on lueteltu [täällä](https://nightscout.github.io/nightscout/new_user/#vendors-comparison-table).

### Nightscoutin lisämääritykset

Kun Nightscout-instanssisi on käynnissä, katso lisähuomioita [Nightscoutin määrityssivulta](../SettingUpAaps/Nightscout.md).

(SettingUpTheReportingServer-tidepool)=
## Tidepool

Tidepool on ollut käytettävissä **AAPS**:ssä versiosta 3.2 lähtien, joka julkaistiin loppuvuodesta 2023.

```{admonition} Tidepool with **AAPS** is only for reporting
:class: danger
Koska **AAPS**:ää käytettäessä tietojen saapumisen ja raportoinnin välillä on kolmen tunnin viive, Tidepool ei sovellu reaaliaikaisten tietojen jakamiseen omaisten kanssa.  
Toisaalta Tidepool voi olla erinomainen ratkaisu raporttien jakamiseen potilaan endokrinologin kanssa, jos Nightscout ei ole hyväksytty ratkaisu.  
```

Tidepool on [avoimen lähdekoodin](https://github.com/tidepool-org) projekti. Se tarjoaa maksuttoman tilin Tidepoolin palvelimilla.

Lisätietoa Tidepoolin käyttöönotosta AAPS:n kanssa löytyy [täältä](../SettingUpAaps/Tidepool.md).

```{admonition} **AAPS** has the uploader for Tidepool integrated
:class: note
Sinun **ei** tarvitse käyttää Tidepoolin lähetyssovellusta (uploader): **AAPS** lähettää verensokerin, hoidot ja basaalin puolestasi. Tarvitset vain henkilökohtaisen Tidepool-tilin. Älä lähetä tietojasi erillisellä Tidepool uploader -työkalulla, koska se johtaa päällekkäisiin arvoihin.  
```

## Seuraava vaihe

Kun olet ottanut raportointipalvelimen käyttöön, voit määrittää **AAPS**:n puhelimessasi [ohjatulla käyttöönotolla](./SetupWizard.md), joka myös yhdistää **AAPS**:n raportointipalvelimeesi.