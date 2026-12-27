(tweaking-the-aaps-profile)=
# Profiilin hienosäätöopas

```{admonition} This is NOT a medical advice
:class: warning
Tee diabeteksesi hoitoon liittyvää yhteistyötä hoitotiimisi kanssa ja pyydä heiltä tukea ja neuvoja.</br>
Käytä tätä opasta vasta, kun olet [määrittänyt **profiilisi** oikein](https://androidaps.readthedocs.io/en/latest/SettingUpAaps/YourAapsProfile.md) ja suorittanut kaikki **AAPS**:n tehtävät.
```

Tämä opas selittää OpenAPS-algoritmin tulosten logiikan tietyllä __profiililla__ ja kertoo, mitä arvoja **AAPS**:ssä voi säätää, kun havaitaan tiettyjä tilanteita tai kaavoja. Alla olevat basaalin testausta koskevat ehdotukset voivat poiketa hoitotiimisi neuvoista.

**Closed loopin** käyttö voi helpottaa basaalin testausta ja vähentää merkittävästi hypoglykemian riskiä, jos __profiilisi__ basaali on liian vahva.

## Profiilin asetusten muuttaminen: näin etenet

1. Varmista, että olet lukenut ja ymmärtänyt __AAPS:n__ alla olevat suositellut asetukset ja neuvot. Jos et noudata näitä neuvoja, säätäminen voi vaikeutua eikä hyvin hienosäädettyä __profiilia__ ole yhtä todennäköistä saada
2. Tarkkaile ja vertaa huolellisesti **usean päivän ajan**, mitä __verensokerillesi__ ja __IOB__:lle tapahtuu.
3. Pidä silmällä **AAPS**:n kanssa esiintyviä kaavoja, jotka toistuvat (lähes) joka päivä samoihin aikoihin.
4. On tärkeää tehdä tämä usean päivän ajan. Jos __profiilin__ säätöpäätökset tehdään yhden päivän tietojen perusteella, tulokset ovat yleensä huonoja.
5. Vasta kun olet havainnut toistuvan kaavan, esim. verensokerisi (__VS__) nousee piikkiin klo 13 tai __IOB__-arvo on negatiivinen, aloita pienet muutokset __profiiliisi__.
6. On tärkeää muuttaa vain yhtä asiaa kerrallaan. Esim. nosta basaalia 10 % noin klo 13.
7. Jokaisen muutoksen jälkeen on tärkeää seurata sen vaikutusta __verensokeriisi__ ja __IOB__:hen muutaman seuraavan päivän ajan.
8. Toista tätä kaavaa: tarkkaile, päätä, säädä tarvittaessa uudelleen

Älä kiirehdi, etene hitaasti!

## Suositellut asetukset ja neuvot basaalia säädettäessä

- Tee kaikki testaus niin, että [closed loop on käytössä](#AapsScreens-loop-status).
- **Kytke <u>POIS</u> kaikki [automaatiot](../DailyLifeWithAaps/Automations.md)**
- **Kytke <u>POIS</u> [DynISF](#Open-APS-features-DynamicISF), [AutoISF](#Open-APS-features-auto-isf), [AutoSens](#Open-APS-features-autosens)**, jotta ne eivät yritä mukauttaa profiiliasi.
- Älä tee testauksen aikana manuaalisia toimia (manuaalinen bolus, tilapäiset tavoitteet jne.): anna järjestelmän käyttää vain **profiilin** asetuksia.
- [Lisäkuvaajia](#AapsScreens-section-g-additional-graphs) varten: käytä kuvaajassa 1 kohtia ”Aktiivinen insuliini” ja ”Basaali”. Käytä kuvaajassa 2 kohtaa ”Aktiiviset hiilihydraatit” (ja ”Herkkyyden muutos”). Käytä kuvaajassa 3 kohtia ”Poikkeamat” ja ”Vaikutus verensokeriin”. Kun pyydät neuvoja, ota nämä aina mukaan kuvakaappauksiisi.
- COB=0[*](#profiletuning-cob-zero)

Muita asioita, joita olisi hyvä välttää, koska ne vaikuttavat tietoihin ja voivat johtaa vääriin päätelmiin:
- Ei liikuntaa.
- Ei stressiä.
- Ei sairautta.
- Ei äärimmäisiä sääolosuhteita, kuten kovaa kuumuutta tai pakkasta.
- Ei epäonnistuneita pumpun tai CGM:n käyttöjaksoja.
- Ei ilmoittamattomia hiilihydraatteja.

Huomaa myös:
- Jos [basaaliprofiilisi](#your-aaps-profile-basal-rates) on oikea, pysyt jatkuvasti tavoitteessa **ISF**:stäsi riippumatta, kun olet tavoitteessa ja COB=0[*](#profiletuning-cob-zero) ja IOB=0 (**ISF**:ää käytetään vain, kun olet **verensokeri**tavoitteesi yläpuolella).
- Sinun on tarkistettava nykyinen **IOB**, mutta myös **IOB**-kuvaaja, jotta näet, miten **IOB** on kehittynyt muutaman viime tunnin aikana.

(profiletuning-cob-zero)=

***COB = 0**

Tarkoittaa, että ateria on sulanut eikä elimistössäsi ole enää hiilihydraatteja.

**AAPS** voi näyttää [COB=0, vaikka elimistössäsi on vielä aktiivisia hiilihydraatteja](../DailyLifeWithAaps/CobCalculation.md).

(profiletuning-cob-zero-early)=

**COB menee nollaan liian aikaisin**

Jos COB menee arvoon 0, kun verensokerisi vielä nousee aterian vuoksi, ja näet COB-kuvaajassa oransseja pisteitä, **AAPS** poisti hiilihydraatit [hiilihydraattien vähimmäisimeytymisen](#cob-calculation-oref1) mukaan nopeammin kuin ne imeytyivät.

- Tarkista ensin IC ja ISF: katso [Miksi algoritmi ei tunnista COB-arvoa oikein?](#cob-calculation-why-not-detected).
- Kun ateria imeytyy hitaasti, [jatketut hiilihydraatit](../DailyLifeWithAaps/ExtendedCarbs.md) jakavat hiilihydraatit usealle tunnille.
- Voit pienentää asetusta **SMB: hiilihydraattien vähimmäisvaikutus / 5 min** (katso [min_5m_carbimpact](#Preferences-min_5m_carbimpact)). Lue ensin alla oleva varoitus.
- **Sensitivity AAPS** ja **Sensitivity WeightedAverage** laskevat vähimmäisarvon kunkin aterian koosta. Mutta vain **Sensitivity Oref1** tunnistaa ilmoittamattomat ateriat (UAM): katso [Herkkyyden tunnistus](../DailyLifeWithAaps/SensitivityDetectionAndCob.md).

```{admonition} Be careful when you change this value
:class: warning
- **Liian suuri** arvo vie COB:n nollaan liian aikaisin. Loop antaa silloin vähemmän insuliinia, ja verensokerisi voi pysyä korkeana jonkin aikaa.
- **Liian pieni** arvo pitää COB:n voimassa tuntikausia sen jälkeen, kun hiilihydraatit ovat imeytyneet. Loop antaa silloin insuliinia hiilihydraateille, joita ei enää ole, ja tämä voi aiheuttaa hypoglykemian. Tämä suunta on vaarallisempi.

Muuta arvoa pienin askelin ja seuraa COB:tä ja verensokeriasi aterioiden jälkeen useiden päivien ajan.
```

## [Profiilin](../SettingUpAaps/YourAapsProfile.md) määritelmät

Liian **vahva profiili** viittaa johonkin seuraavien yhdistelmään:

- [ISF](#your-aaps-profile-insulin-sensitivity-factor)-luku on liian pieni.
- [Basaali](#your-aaps-profile-basal-rates)luku on liian suuri.
- [I:C](#your-aaps-profile-insulin-to-carbs-ratio)-luku on liian pieni.

## IOB-havainnot

*Huomautus: voit myös käyttää Nightscoutin raporttien Loopalyzer-IOB-kuvaajaa nähdäksesi IOB:n usean päivän ajalta.*

Jos havaitset muutaman päivän jälkeen seuraavia kaavoja, harkitse seuraavia muutoksia:

### IOB positiivinen

- **Profiilin** basaali ei ehkä ole tarpeeksi vahva (syynä voi olla myös esim. ilmoittamaton ruoka, sairaus, huono imeytyminen pistokohdasta jne.)

![Positiivinen IOB](../images/troubleshooting/profiletuning/PositiveInsulin.png)

### IOB negatiivinen

- Perusbasaali liian vahva.
- Voi olla aiemman liikunnan tai fyysisen rasituksen vaikutusta.

![Negatiivinen IOB](../images/troubleshooting/profiletuning/NegativeInsulin.png)

- Edellinen ateria: liikaa bolusta (mistä seurasi hyvin pitkä nollabasaali)

![Negatiivinen IOB](../images/troubleshooting/profiletuning/NegativeInsulin2.png)

## Havainnot verensokeritavoitteesta

### Jumissa korkealla

- __ISF__-luku on suuri eikä tarpeeksi vahva (laskettu insuliini on liian heikko)

![Jumissa korkealla](../images/troubleshooting/profiletuning/StuckHigh.png)

- __Profiilin__ basaali ei ehkä ole tarpeeksi vahva (**SMB**:illä ei ole tarpeeksi ”basaalivarantoa” käytettäväksi)
- Jokin turvarajoitus ([MaxIOB](#Open-APS-features-maximum-total-iob-openaps-cant-go-over)?) on ehkä tullut voimaan ja rajoittaa insuliinin annostelua. Tarkista asia **APS**-lisäosan näkymästä (**Kokoonpano → APS → Avaa lisäosa**); katso [SMB](#Open-APS-features-super-micro-bolus-smb).
- Tekninen ongelma: imeytyminen pistokohdasta, infuusiosetti, ...

### Jumissa matalalla

- __ISF__ liian vahva, ja lukua on nostettava suuremmaksi
- __Profiilin__ basaali liian vahva (jos myös IOB on negatiivinen)

### Vuoristorata (nousuja ja laskuja)

- **ISF** liian vahva? Katso [AAPS-profiilisi](#your-aaps-profile-insulin-sensitivity-factor)

![Vuoristorata](../images/troubleshooting/profiletuning/StrongISF.png)

## Havainnot verensokerista aterioiden jälkeen

### Nopea nousu ja verensokeri nousee korkealle

- Ruoassa on nopeita hiilihydraatteja (kuten hedelmämehua).
- Harkitse ennakkobolusta tai hieman aikaisempaa ennakkobolusta.
- Bolus (IC tai pistetty %) ei ole tarpeeksi vahva.

![Nousu korkealle](../images/troubleshooting/profiletuning/FastRise.png)

### Nopea nousu ja sen jälkeen verensokeri laskee matalaksi

- Harkitse ennakkobolusta; **profiilisi** voi olla liian aggressiivinen (nousun ylikorjaus)
- Bolus liian vahva.



## [Näin lasket hiilihydraattisuhteesi (I:C)](#your-aaps-profile-insulin-to-carbs-ratio)

1. Ensin tarvitset **profiiliisi** oikeat perusbasaaliasetukset.
2. Aloita tavoitteessa, mieluiten ilman negatiivista IOB:tä.
3. Kirjaa annetun insuliinin kokonaismäärä kohdasta **Hallinta → Pumppu** (tai pumpun historiasta) ja kutsu sitä aloitusinsuliiniksi (Start insulin). Mittaa hyvin tarkasti tunnettu hiilihydraattiannos ja kirjaa aloitusaika ja aloitus-IOB (Start IOB). Syötä sitten hiilihydraatit ja bolustiedot **AAPS**:ään boluslaskurilla (nykyisellä määritetyllä I:C-suhteella). Älä unohda syödä hiilihydraatteja ;)
4. Muutaman tunnin kuluttua, kun COB=0[*](#profiletuning-cob-zero) ja olet taas tavoitteessa, kirjaa lopetusaika ja lopetus-IOB (End IOB), tarkista annetun insuliinin kokonaismäärä samalla tavalla kuin aiemmin ja kutsu sitä lopetusinsuliiniksi (End insulin). *HUOMAUTUS: Ajanjakson pituudella EI ole merkitystä, kunhan se on pidempi kuin ruoansulatuksesi kesto*
5. Vähennä aloitus- ja lopetusinsuliinin erotuksesta erotus lopetus-IOB - aloitus-IOB tai lisää se siihen. Vähennä sitten basaali-insuliini, joka on laskettu **profiilisi** asetusten perusteella.
6. Jos __verensokeri__ on tavoitteessa, saat insuliinin kokonaismäärän, joka kului hiilihydraattiesi ”sulattamiseen”. Laske **I:C**-suhteesi.

### Selitykset I:C-laskelmiin

- Kun **profiilissa** on oikea perusbasaalitaso, sinun pitäisi pysyä tavoitteessa millä tahansa ajanjaksolla ja IOB:n pitäisi olla lähellä 0:aa. Saat vain **profiilisi** basaalin.
- Lisäät tähän hiilihydraatit ja boluksen. Odota, kunnes elimistösi on sulattanut kaikki hiilihydraatit ja olet taas **verensokeri**tavoitteessa. Käyttämäsi insuliini on basaalin ja hiilihydraatteihin tarvittavan insuliinin summa. Lasket basaaliin käytetyn insuliinin (**profiilisi** avulla), ja ylijäämä on hiilihydraattien sulattamiseen käytetty insuliini.
- Jos ajanjakso on liian lyhyt, osa hiilihydraateista on vielä sulamatta, joten ”hiilihydraatteihin tarvittava insuliini” on väärin.
- Jos ajanjakso on liian pitkä, mitään pahaa ei tapahdu. Kaikki hiilihydraattisi käytetään, ja saat enemmän basaalia. Lopuksi vähennät basaalin käytetyn insuliinin kokonaismäärästä, joten pidennetty ajanjakso (jossa basaalia kuluu enemmän) ei vaikuta tulokseen.

Alun perin kirjoittanut @Robby (Discord) vinkkeinä **AAPS-profiilin** hienosäätöön; yhteisö on tarkistanut ja muokannut tekstiä (kiitos!).
