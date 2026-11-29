# Accu-Chek Combo

**Tämä ohjelmisto on osa tee-se-itse-ratkaisua eikä se ole valmis tuote, vaan SINUN on luettava, opeteltava ja ymmärrettävä järjestelmä ja sen käyttö. Se ei hoida diabetestasi puolestasi, mutta sen avulla voit parantaa diabeteksesi hoitoa ja elämänlaatuasi, jos olet valmis käyttämään siihen tarvittavan ajan. Älä kiirehdi, vaan anna itsellesi aikaa oppia. Olet itse yksin vastuussa siitä, mitä teet sillä.**

```{admonition} Accu-Chek Combo is being phased out
:class: note

Roche vetäytyy insuliinipumppumarkkinoilta ja keskittää diabetestuotteensa Accu-Chek SmartGuide -CGM-järjestelmään. Se on ilmoittanut sekä Accu-Chek Combo- että Accu-Chek Insight -pumppujen myynnin päättymisestä; myös sen jäljellä olevan Accu-Chek Solo -mikropumpun myynti ajetaan alas (viimeiset toimitukset Saksassa vuoden 2025 lopussa). Muutos toteutetaan alueittain Saksasta alkaen, ja muiden Euroopan markkinoiden odotetaan seuraavan. Jos olet riippuvainen tästä pumpusta, suunnittele ajoissa siirtyminen tuettuun pumppuun.
```

```{contents} Table of contents
:depth: 1
:local: true
```

## Pumpun ominaisuudet AAPS:n kanssa

* Viestii **AAPS**:n kanssa puhelimen oman Bluetoothin kautta, ilman erillistä viestintälaitetta.
* Kesäajan ja aikavyöhykkeiden automaattinen käsittely.

## Laitteisto- ja ohjelmistovaatimukset

* Roche Accu-Chek Combo -pumppu (mikä tahansa laiteohjelmisto, kaikki toimivat).
* Smartpix- tai Realtyme-laite sekä 360 Configuration Software -ohjelmisto pumpun asetusten määrittämiseen. (Roche lähettää Smartpix-laitteita ja asetusohjelmiston asiakkailleen pyynnöstä maksutta.)
* Yhteensopiva puhelin, jossa on Android 12 tai uudempi. Lisätietoja on [julkaisutiedoissa](#maintenance-android-version-aaps-version).
* **AAPS**-sovellus asennettuna puhelimeesi.

Jotkin puhelimet voivat toimia paremmin kuin toiset, riippuen niiden Bluetooth-tuen laadusta ja siitä, onko niissä lisäksi hyvin aggressiivisia virransäästötoimintoja. Luettelo puhelimista on sivulla [Yhteensopivat puhelimet](#Phones-list-of-tested-phones). Huomaa, että luettelo ei ole kattava, vaan se perustuu käyttäjien omiin kokemuksiin. Kirjaa mielellään myös omat kokemuksesi ja auta näin muita (näissä projekteissa autetaan aina eteenpäin).

(combov2-before-you-begin)=
## Ennen kuin aloitat

**TURVALLISUUS ENSIN** – älä tee tätä tilanteessa, jossa et pysty korjaamaan mahdollista virhettä. Pidä Smartpix- tai Realtyme-laite ja 360 Configuration Software -ohjelmisto käden ulottuvilla. Varaa noin tunti kaiken määrittämiseen ja sen tarkistamiseen, että kaikki toimii oikein.

Huomaa seuraavat rajoitukset:

* Jatkettua bolusta ja yhdistelmäbolusta ei tällä hetkellä tueta (voit käyttää sen sijaan [jatkettuja hiilihydraatteja (eCarbs)](../DailyLifeWithAaps/ExtendedCarbs.md)).
* Vain yhtä basaaliprofiilia (ensimmäistä) tuetaan.
* **Profiilisi** pienin basaalitaso on 0,05 U/h. **AAPS** hylkää **profiilin**, jossa on pienempi taso. Combo pyöristää basaalitasot omiin askeliinsa (0,01 U/h alle 1 U/h:n tasoilla, 0,05 U/h 10 U/h:iin asti, 0,1 U/h sen yli). **AAPS** käyttää tasoja, jotka pumppu todella antaa.
* Tilapäiset basaalit on rajoitettu 500 %:iin nykyisestä basaalitasosta. **AAPS** ottaa tämän rajan huomioon.
* Loop ei ole käytössä, jos pumpun aktiivinen profiili ei ole profiili nro 1. Tämä jatkuu, kunnes profiili nro 1 on otettu aktiiviseksi. Kun se on tehty, AAPS huomaa seuraavalla yhteyskerralla (joko itsestään jonkin ajan kuluttua tai kun napautat **Päivitä** Accu-Chek Combon pumppunäkymässä), että profiili nro 1 on nykyinen profiili, ja ottaa loopin taas käyttöön.
* Jos loop pyytää peruuttamaan käynnissä olevan tilapäisen basaalin (TBR), Combo asettaa sen sijaan 15 minuutin TBR:n, jonka taso on 90 % tai 110 %. Tämä johtuu siitä, että TBR:n todellinen peruuttaminen aiheuttaa pumpussa hälytyksen, joka saa aikaan runsaasti värinää, eikä tätä värinää voi poistaa käytöstä.
* Bluetooth-yhteyden vakaus vaihtelee puhelimesta toiseen, mikä aiheuttaa ”Pumppu ei ole tavoitettavissa” -varoituksia, jolloin pumppuun ei enää saada yhteyttä. Jos tämä virhe ilmenee, varmista, että Bluetooth on käytössä, ja napauta pumppunäkymässä (**Hallinta** > **Pumppu**) **Päivitä** nähdäksesi, johtuiko virhe tilapäisestä ongelmasta. Jos yhteyttä ei vieläkään muodostu, käynnistä puhelin uudelleen, mikä yleensä korjaa tilanteen.
* On myös toinen ongelma, jossa uudelleenkäynnistys ei auta, vaan pumpun painiketta on painettava (mikä nollaa pumpun Bluetooth-pinon), ennen kuin pumppu hyväksyy taas yhteydet puhelimesta.
* Älä aseta TBR:ää pumpulla, koska loop ohjaa tilapäisiä basaaleja. Pumpulla asetetun uuden TBR:n havaitseminen voi kestää jopa 20 minuuttia, ja TBR:n vaikutus otetaan huomioon vasta havaitsemishetkestä alkaen. Pahimmassa tapauksessa 20 minuutin TBR ei siis näy IOB:ssä.

Ajuri tukee tällä hetkellä seuraavia Combon kieliä. (Tämä ei liity AAPS:n kieleen – kyse on Combon oman LCD-näytön kielestä.)

* englanti
* espanja
* ranska
* italia
* venäjä
* turkki
* puola
* tšekki
* unkari
* slovakki
* romania
* kroatia
* hollanti
* kreikka
* suomi
* norja
* portugali
* ruotsi
* tanska
* saksa
* sloveeni
* liettua

**Tärkeää**: Jos pumppusi kieli ei ole tässä luettelossa, ota yhteyttä kehittäjiin ja vaihda pumpun kieleksi jokin luettelon kielistä. Muuten ajuri ei toimi oikein.

## Puhelimen asetukset

On erittäin tärkeää varmistaa, että akun optimointi on poistettu käytöstä. AAPS tunnistaa jo itse, jos akun optimointi koskee sitä, ja pyytää käyttöliittymässään poistamaan sen käytöstä. Uusissa Android-puhelimissa Bluetooth on _itsekin_ sovellus (järjestelmäsovellus). Ja tavallisesti tämä ”Bluetooth-sovellus” toimii _oletuksena akun optimointi päällä_. Tämän vuoksi Bluetooth voi lakata vastaamasta, kun puhelin yrittää säästää virtaa ja sulkee Bluetooth-sovelluksen. Siksi akun optimointi on poistettava käytöstä myös Bluetooth-järjestelmäsovelluksen asetuksista. Valitettavasti Bluetooth-järjestelmäsovelluksen löytäminen vaihtelee puhelimesta toiseen. Perus-Androidissa siirry kohtaan Settings -> Apps -> See all N apps (N = puhelimesi sovellusten määrä). Avaa sitten oikean yläkulman valikko ja napauta ”Show system”, ”Show system apps” tai ”All apps”. Etsi nyt laajentuneesta sovellusluettelosta ”Bluetooth”-sovellus. Valitse se ja napauta sen ”Sovellustiedot” (App info) -näkymässä ”Akku” (Battery). Poista siellä akun optimointi käytöstä (kohdan nimi on joskus ”battery usage”).

## Combon asetukset

* Määritä pumpun asetukset Accu-Chek 360 Configuration Software -ohjelmistolla. Jos sinulla ei ole ohjelmistoa, ota yhteyttä Accu-Chekin asiakaspalveluun. Rekisteröityneille käyttäjille lähetetään yleensä CD-levy, jolla on ”360° Pump Configuration Software”, sekä SmartPix-laite (USB–infrapuna-yhteys). Myös Realtyme-laite toimii, jos sinulla on sellainen.

  - **Pakolliset asetukset** (merkitty kuvakaappauksiin vihreällä):

     * Aseta tai jätä valikkoasetukseksi ”Standard”. Tällöin pumppu näyttää vain tuetut valikot ja toiminnot ja piilottaa tukemattomat (jatkettu bolus / yhdistelmäbolus, useat basaaliprofiilit). Niiden käyttö rajoittaa loopin toimintaa, koska loopia ei voi silloin käyttää turvallisesti.
     * Tarkista, että _Quick Info Text_ -asetuksena on ”QUICK INFO” (ilman lainausmerkkejä; löytyy kohdasta _Insulin Pump Options_).
     * Aseta TBR:n _Maximum Adjustment_ -arvoksi 500 %
     * Poista käytöstä _Signal End of Temporary Basal Rate_
     * Aseta TBR:n _Duration increment_ -arvoksi 15 min
     * Ota Bluetooth käyttöön

  - **Suositellut asetukset** (merkitty kuvakaappauksiin sinisellä)

     * Aseta ampulli lähes tyhjä -hälytys mieleiseksesi
     * Määritä hoitoosi sopiva maksimibolus suojaksi ohjelmistovirheiltä
     * Määritä samoin TBR:n enimmäiskesto turvarajaksi. Salli vähintään 3 tuntia, koska pumpun irrottaminen 3 tunniksi asettaa 0 %:n tason 3 tunniksi.
     * Ota pumpun näppäinlukko käyttöön, jotta pumpulla ei voi antaa bolusta. Tämä on tärkeää erityisesti, jos pumppua on käytetty aiemmin ja pikaboluksen antaminen on ollut tapana.
     * Aseta näytön aikakatkaisuksi ja valikon aikakatkaisuksi pienimmät arvot, 5,5 ja 5. Näin AAPS toipuu virhetilanteista nopeammin, ja virhetilanteissa syntyvän värinän määrä vähenee

  ![Kuvakaappaus käyttäjävalikon asetuksista](../images/combo/combo-menu-settings.png)

  ![Kuvakaappaus TBR-asetuksista](../images/combo/combo-tbr-settings.png)

  ![Kuvakaappaus bolusasetuksista](../images/combo/combo-bolus-settings.png)

  ![Kuvakaappaus insuliiniampullin asetuksista](../images/combo/combo-insulin-settings.png)

## Ajurin aktivointi ja pariksi yhdistäminen Combon kanssa

* Avaa vasemman yläkulman **valikko** (☰), siirry kohtaan [**Kokoonpano** > **Pumppu**](../SettingUpAaps/ConfigBuilder.md) ja valitse **Accu-Chek Combo**.

  ![Kokoonpano > Pumppu, valittuna Accu-Chek Combo -lisäosa](../images/v4/Configuration/configuration_pump_list_1.png)

  Kun se on valittu, **Accu-Chek Combo** -kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

  ![Accu-Chek Combo -lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/accu_chek_combo_enabled.png)

  **Asetukset** avaa Accu-Chek Combo -ajurin asetukset (katso [Asetukset](#combov2-preferences) alempana):

  ![Accu-Chek Combo -ajurin asetukset](../images/v4/Pumps/accu_chek_combo_settings.png)

  **Avaa lisäosa** (tai **Hallinta** > **Pumppu**) avaa Accu-Chek Combon pumppunäkymän. Ennen kuin pumppu on yhdistetty, näkymässä lukee **Pumppua ei ole yhdistetty pariksi**:

  ![Accu-Chek Combon pumppunäkymä ennen pariksi yhdistämistä](../images/v4/Pumps/accu_chek_combo_pump_screen.png)

* Napauta pumppunäkymässä **Pariksi yhdistäminen**. **Yhdistä pariksi pumpun kanssa** -näkymä avautuu. Noudata näytön ohjeita ja napauta sitten **Aloita pariksi yhdistäminen**. Kun Android pyytää lupaa näyttää puhelin muille Bluetooth-laitteille, napauta **Allow**. Lopulta Combo näyttää näytöllään 10-numeroisen pariksi yhdistämisen PIN-koodin, ja **AAPS** kysyy sitä. Syötä PIN-koodi kenttään **10-numeroinen PIN**.

  ![Yhdistä pariksi pumpun kanssa -näkymä ja Aloita pariksi yhdistäminen -painike](../images/combo/combov2-pairing-screen-1.png)

  ![Android pyytää lupaa näyttää puhelin muille Bluetooth-laitteille](../images/combo/combov2-pairing-bt-visible-prompt.png)

  ![Comboa yhdistetään pariksi, pumppua haetaan](../images/combo/combov2-pairing-screen-2.png)

  Seuraavat kuvat ovat **AAPS**:n vanhemmasta versiosta. Vaiheet ja tekstit ovat samat, mutta näkymät näyttävät hieman erilaisilta.

  ![Kuvakaappaus Combon pariksi yhdistämisen näkymästä 3](../images/combo/combov2-pairing-screen-3.png)

  ![Kuvakaappaus Combon pariksi yhdistämisen näkymästä 4](../images/combo/combov2-pairing-screen-4.png)

  ![Kuvakaappaus Combon pariksi yhdistämisen näkymästä 4](../images/combo/combov2-pairing-screen-5.png)

* Jos PIN-koodi syötetään väärin, **AAPS** näyttää ilmoituksen **PIN ei toiminut. Tarkista, onko siinä kirjoitusvirhe. Jos tämä toistuu, peru pariksi yhdistäminen ja yritä uudelleen.**

  ![Kuvakaappaus Combon pariksi yhdistämisen näkymästä 3](../images/combo/combov2-pairing-screen-incorrect-pin.png)

* Kun näkyviin tulee **Yhdistetty pariksi Combon kanssa**, napauta **OK**. Palaat pumppunäkymään, jossa näkyy nyt pumpun tila (katso [Accu-Chek Combon pumppunäkymän sisältö](#combov2-tab-contents) alempana). **Pariksi yhdistäminen** -painikkeen tilalle tulee **Pura pariliitos**.

* Tarkista asetukset (pumppu turvallisuuden vuoksi **irrotettuna** kaikista kanyyleista!) asettamalla AAPS:llä 15 minuutin TBR, jonka taso on 500 %, ja antamalla bolus. Pumpussa pitäisi nyt olla TBR käynnissä ja bolus historiatiedoissa. Myös AAPS:n pitäisi näyttää aktiivinen TBR ja annettu bolus.

* Combossa on suositeltavaa ottaa näppäinlukko käyttöön, jotta pumpulla ei voi antaa bolusta. Tämä on tärkeää erityisesti, jos pumppua on käytetty aiemmin ja ”quick bolus” -toiminnon (pikabolus) käyttö on ollut tapana.

## Huomioita pariksi yhdistämisestä

Accu-Chek Combo kehitettiin ennen Bluetooth 4.0:n julkaisua ja vain vuosi ensimmäisen Android-version julkaisun jälkeen. Siksi sen tapa muodostaa pari muiden laitteiden kanssa ei ole täysin yhteensopiva sen kanssa, miten Android sen nykyään tekee. Tämän ongelman täydellinen ratkaiseminen vaatisi AAPS:ltä järjestelmätason käyttöoikeuksia, jotka ovat käytettävissä vain järjestelmäsovelluksille. Puhelinvalmistajat asentavat ne puhelimeen – käyttäjät eivät voi asentaa järjestelmäsovelluksia.

Tämän vuoksi pariksi yhdistäminen ei koskaan onnistu täysin ongelmitta. Erityisesti pariksi yhdistämisen aikana Androidin Bluetooth-PIN-ikkuna voi näkyä hetken ja kadota itsestään. Joskus se kuitenkin jää näytölle ja pyytää 4-numeroista PIN-koodia. (Tätä ei pidä sekoittaa Combon 10-numeroiseen pariksi yhdistämisen PIN-koodiin.) Älä syötä mitään, vaan paina Peruuta (cancel). Jos pariksi yhdistäminen ei jatku, yritä sitä uudelleen näytön ohjeiden mukaan.

(combov2-tab-contents)=
## Accu-Chek Combon pumppunäkymän sisältö

Avaa pumppunäkymä kohdasta **Hallinta** > **Pumppu**. Kun pumppu on yhdistetty pariksi, näkymässä näkyvät seuraavat tiedot (ylhäältä alas):

![Kuvakaappaus Accu-Chek Combon pumppunäkymästä pariksi yhdistämisen jälkeen (AAPS:n vanhempi versio)](../images/combo/combov2-tab-with-pairing.png)

1. **Ajurin tila**: Ajuri voi olla jossakin seuraavista tiloista:
   - **Ei yhteyttä**: Bluetooth-yhteyttä ei ole; ajuri on tässä tilassa suurimman osan ajasta ja muodostaa yhteyden pumppuun vain tarvittaessa – tämä säästää virtaa
   - **Yhdistetään**
   - **Tarkistetaan pumppua**: pumppu on yhdistetty, mutta ajuri tekee parhaillaan turvatarkistuksia varmistaakseen, että kaikki on kunnossa ja ajan tasalla
   - **Valmis**: ajuri on valmis vastaanottamaan komentoja AAPS:ltä
   - **Keskeytetty**: pumppu on pysäytetty (Combossa näkyy ”stopped”)
   - Kuvaus suoritettavasta komennosta, esimerkiksi **Asetetaan basaaliprofiilia** tai **Päivitetään pumpun tilaa**
   - **Virhe**: tapahtui virhe; yhteys katkaistiin ja käynnissä ollut komento keskeytettiin
2. **Viimeisin yhteys**: kuinka monta minuuttia sitten ajuri muodosti onnistuneesti yhteyden Comboon; jos aikaa on kulunut yli 30 minuuttia, kohta näkyy punaisena
3. **Paristo**: pariston varaus; Combo ilmoittaa vain **Täysi**, **Vähissä** tai **Tyhjä** eikä tarjoa tarkempaa tietoa (kuten prosenttia), joten tässä näkyvät vain nämä kolme tasoa
4. **Säiliö**: kuinka monta IU:ta (yksikköä) Combon säiliössä on nyt
5. **Viimeisin bolus**: kuinka monta minuuttia sitten viimeisin bolus annettiin; jos bolusta ei ole annettu AAPS:n käynnistämisen jälkeen, kohtaa ei näytetä
6. **Tilapäinen basaali**: tiedot parhaillaan aktiivisesta tilapäisestä basaalista; jos mikään ei ole aktiivinen, kohtaa ei näytetä
7. **Perusbasaalitaso**: parhaillaan aktiivinen perusbasaalitaso (”perus” tarkoittaa basaalitasoa ilman aktiivisen TBR:n vaikutusta basaalikertoimeen)
8. **Sarjanumero**: pumpun ilmoittama Combon sarjanumero (sama kuin Combon takapuolella näkyvä sarjanumero)
9. **Bluetooth-osoite**: Combon 6-tavuinen Bluetooth-osoite muodossa `XX:XX:XX:XX:XX:XX`

Kun ajuri tekee jotakin (esimerkiksi asettaa basaaliprofiilia), luettelon alla oleva laatikko kuvaa nykyistä toimintoa, ja ohut edistymispalkki näyttää edistymisen.

Comboa voi käyttää Bluetoothin kautta _remote-terminal_-tilassa tai _command_-tilassa. Remote-terminal-tila vastaa Combon mittarin ”kauko-ohjaustilaa”, joka jäljittelee pumpun LCD-näyttöä ja neljää painiketta. Ajurin on suoritettava jotkin komennot tässä tilassa, koska command-tilassa ei ole niille vastinetta. Command-tila on paljon nopeampi, mutta kuten sanottu, sen toiminnot ovat rajalliset. Kun remote-terminal-tila on käytössä, nykyinen remote-terminal-näyttö näkyy kentässä, joka on heti Combo-piirroksen yläpuolella. Kun ajuri siirtyy command-tilaan, kenttä jää kuitenkin tyhjäksi.

(Et voi vaikuttaa tähän; ajuri päättää täysin itse, mitä tilaa se käyttää. Tämä on vain tiedoksi, jotta tiedät, miksi kentässä näkyy joskus Combon näyttökuvia.)

Alareunassa ovat seuraavat painikkeet:

- **Päivitä**: päivittää pumpun tilan heti. Sillä myös kerrotaan AAPS:lle, että aiemmin havaittu virhe on nyt korjattu ja AAPS voi tarkistaa uudelleen, että kaikki on kunnossa (lisää tästä alempana [hälytyksiä käsittelevässä kohdassa](#combov2-alerts)). Sitä voi napauttaa vain, kun ajurilla ei ole yhteyttä, se on keskeytetty tai se on virhetilassa.
- **Pura pariliitos**: purkaa yhdistetyn Combon yhdistämisen **AAPS**:stä ja Androidista, kun olet vahvistanut kysymyksen **Haluatko varmasti purkaa pumpun pariliitoksen?**. Kun pumppua ei ole yhdistetty, tämän painikkeen tilalla on **Pariksi yhdistäminen**.

(combov2-preferences)=
## Asetukset

Combo-ajurille ovat käytettävissä seuraavat asetukset (**Kokoonpano** > **Pumppu** > **Accu-Chek Combo** > **Asetukset** tai pumppunäkymän asetuskuvake (hammasratas)). Kohdat on lueteltu ylhäältä alas:

1. **Haun kesto (sekunteina)**: Yhdistämisen aikana ajuri tekee puhelimesta pumpulle näkyvän. Tämä määrittää, kuinka kauan näkyvyys kestää. Oletuksena on valittu enimmäisaika (300 sekuntia = 5 minuuttia). Android ei salli näkyvyyden kestää loputtomiin, joten kesto on valittava.
2. **Tunnista insuliinisäiliön vaihto ja kirjaa se automaattisesti**: Jos tämä on käytössä, ajuri kirjaa ”säiliön vaihdon”, jonka tavallisesti kirjaisit itse kohdassa **Hallinta** > **Esitäyttö/täyttö**. Tätä selitetään [tarkemmin alempana](#combov2-autodetections).
3. **Tunnista pariston vaihto ja kirjaa se automaattisesti**: Jos tämä on käytössä, ajuri kirjaa ”pariston vaihdon”, jonka tavallisesti kirjaisit itse kohdassa **Hallinta** > **Pumpun pariston vaihto**. Tätä selitetään [tarkemmin alempana](#combov2-autodetections).
4. **Ota käyttöön Combon yksityiskohtainen lokitus**: Tämä lisää huomattavasti ajurin kirjaamien lokitietojen määrää. **HUOMIO**: Älä ota tätä käyttöön, ellei kehittäjä pyydä sitä. Muuten se voi lisätä **AAPS**:n lokeihin paljon turhaa tietoa ja heikentää niiden hyödyllisyyttä.

Pariksi yhdistäminen ja pariliitoksen purkaminen tehdään pumppunäkymässä, ei asetuksissa (katso yllä).

(combov2-autodetections)=
## Pariston ja säiliön vaihdon automaattinen tunnistus ja kirjaus

Ajuri pystyy tunnistamaan pariston ja säiliön vaihdon seuraamalla pariston varausta ja säiliön insuliinimäärää. Jos Combo ilmoitti paristotason matalaksi edellisellä pumpun tilan päivityskerralla ja nyt uudessa päivityksessä paristotaso näkyy normaalina, ajuri päättelee, että käyttäjä on vaihtanut pariston. Samaa logiikkaa käytetään säiliön insuliinimäärään: jos se on nyt suurempi kuin aiemmin, se tulkitaan säiliön vaihdoksi.

Tämä toimii vain, jos paristo ja säiliö vaihdetaan silloin, kun niiden taso ilmoitetaan matalaksi, _ja_ uusi paristo ja säiliö ovat riittävän täynnä.

Nämä automaattiset tunnistukset voi poistaa käytöstä ajurin [asetuksista](#combov2-preferences).

(combov2-alerts)=
## Hälytykset (varoitukset ja virheet) ja niiden käsittely

Combo näyttää hälytykset remote-terminal-näyttöinä. Varoitukset näytetään ”Wx”-koodilla (x on numero) ja lyhyellä kuvauksella. Yksi esimerkki on ”W7”, ”TBR OVER”. Virheet näkyvät samalla tavalla, mutta niissä on sen sijaan ”Ex”-koodi.

Ajuri kuittaa tietyt varoitukset automaattisesti. Nämä ovat:

- W1 ”reservoir low” : ajuri muuttaa tämän varoitukseksi ”Pumpun säiliön insuliini on vähissä”, joka näkyy AAPS:n päänäkymässä
- W2 ”battery low” : ajuri muuttaa tämän varoitukseksi ”Pumpun paristo on vähissä”, joka näkyy AAPS:n päänäkymässä
- W3, W6, W7, W8 : nämä ovat kaikki käyttäjälle vain tiedoksi, joten ajuri voi turvallisesti kuitata ne automaattisesti

Muita varoituksia _ei_ kuitata automaattisesti. Myöskään virheitä ei _koskaan_ kuitata automaattisesti. Molemmat käsitellään samalla tavalla: ajuri näyttää hälytysikkunan AAPS:n käyttöliittymän päällä ja keskeyttää kaikki käynnissä olevat komennot. Ajuri siirtyy sitten virhetilaan (katso [Accu-Chek Combon pumppunäkymän sisältö yllä](#combov2-tab-contents)). Tässä tilassa komentoja ei voi suorittaa. Käyttäjän on käsiteltävä virhe pumpulla; esimerkiksi tukosvirhe voi vaatia kanyylin vaihtamista. Kun käyttäjä on hoitanut virheen, normaali toiminta jatkuu napauttamalla **Päivitä** Accu-Chek Combon pumppunäkymässä. Ajuri muodostaa sitten yhteyden Comboon ja päivittää sen tilan sekä tarkistaa muun muassa, näkyykö näytöllä yhä virhe. Ajuri päivittää pumpun tilan myös automaattisesti jonkin ajan kuluttua, joten painikkeen painaminen käsin ei ole pakollista.

Bolus on erikoistapaus. Se annetaan Combon command-tilassa, joka ei ilmoita kesken boluksen ilmenneestä hälytyksestä. Tämän vuoksi ajuri ei voi kuitata varoituksia automaattisesti boluksen _aikana_. Valitettavasti pumppu siis piippaa, kunnes bolus on annettu loppuun. Yleisin kesken boluksen ilmenevä hälytys on tavallisesti W1 ”reservoir low” (säiliö lähes tyhjä). **Älä** kuittaa Combon varoituksia käsin pumpulla boluksen aikana. Saatat keskeyttää boluksen. Ajuri käsittelee varoituksen, kun bolus on annettu.

Ajuri ei huomaa hälytyksiä, jotka ilmenevät, kun ajurilla ei ole yhteyttä Comboon. Combo ei pysty lähettämään hälytystä puhelimeen itse; yhteyden muodostaa aina puhelin. Tämän vuoksi hälytys pysyy voimassa, kunnes ajuri muodostaa yhteyden pumppuun. Voit napauttaa pumppunäkymässä **Päivitä**, jolloin yhteys muodostetaan ja ajuri käsittelee varoituksen saman tien (sen sijaan, että odotettaisiin, kunnes AAPS itse päättää muodostaa yhteyden).

**TÄRKEÄÄ**: Jos ilmenee virhe tai varoitus, jota ei kuitata automaattisesti, ajuri siirtyy virhetilaan. Tässä tilassa loop **ON ESTETTY**, kunnes pumpun tila päivitetään! Esto poistuu, kun pumpun tila on päivitetty (joko napauttamalla **Päivitä** tai ajurin automaattisella päivityksellä) eikä virhettä enää näy.

## Huomioitavaa Combon käytössä

* Muista, että tämä ei ole valmis tuote. Erityisesti alussa käyttäjän on seurattava ja ymmärrettävä järjestelmä, sen rajoitukset ja se, miten se voi pettää. Järjestelmää EI suositella käytettäväksi, jos sen käyttäjä ei pysty ymmärtämään järjestelmää täysin.
* Combon kauko-ohjaustoiminnon toimintatavan vuoksi monet toiminnot (erityisesti basaaliprofiilin asettaminen) ovat hitaita muihin pumppuihin verrattuna. Tämä on Combon valitettava rajoitus, jota ei voi kiertää.
* Älä aseta tai peruuta TBR:ää pumpulla. Loop ohjaa tilapäisiä basaaleja eikä voi muuten toimia luotettavasti, koska pumpulla käyttäjän asettaman TBR:n alkamisaikaa ei voi selvittää.
* Älä paina pumpun painikkeita, kun AAPS on yhteydessä pumppuun (pumpussa näkyy Bluetooth-logo, kun se on yhteydessä AAPS:ään). Se katkaisee Bluetooth-yhteyden. Tee tämä vain, jos yhteyden muodostamisessa on ongelmia (katso [yllä oleva kohta ”Ennen kuin aloitat”](#combov2-before-you-begin)).
* Älä paina mitään painikkeita, kun pumppu antaa bolusta. Älä varsinkaan yritä kuitata hälytyksiä painikkeita painamalla. Katso tarkempi selitys syystä [hälytyksiä käsittelevästä kohdasta](#combov2-alerts).

## Tarkistuslista, kun Comboon ei saada yhteyttä

Ajuri tekee parhaansa yhteyden muodostamiseksi Comboon ja käyttää muutamaa keinoa luotettavuuden parantamiseksi. Joskus yhteys ei silti muodostu. Tässä on joitakin toimia, joilla voit yrittää korjata tilanteen.

1. Paina jotakin Combon painiketta. Joskus Combon Bluetooth-pino lakkaa vastaamasta eikä enää hyväksy yhteyksiä. Kun painat Combon painiketta ja LCD-näytölle tulee jotakin näkyviin, Bluetooth-pino nollautuu. Useimmiten tämä on ainoa toimi, jota yhteysongelmien korjaaminen vaatii.
2. Käynnistä puhelin uudelleen. Tämä voi olla tarpeen, jos ongelma on puhelimen omassa Bluetooth-pinossa.
3. Jos Combon paristokansi on vanha, harkitse sen vaihtamista. Vanhat paristokannet voivat aiheuttaa ongelmia Combon virransyötössä, mikä vaikuttaa Bluetoothiin.
4. Jos yhteyden muodostaminen epäonnistuu edelleen, harkitse pumpun pariliitoksen purkamista ja pumpun yhdistämistä pariksi uudelleen.

(combov2-tips-for-basic-usage)=
## Vinkkejä peruskäyttöön

### Näin varmistat sujuvan toiminnan

* **Pidä älypuhelin aina mukanasi**, ja jätä se yöksi sängyn viereen. Koska pumppu voi olla nukkuessasi kehosi takana tai alla, korkeampi paikka (hylly tai taso) toimii parhaiten.
* Varmista aina, että pumpun paristo on mahdollisimman täynnä. Paristoa koskevia vinkkejä löydät paristoa käsittelevästä kohdasta.
* Käytä pumppua aina kun mahdollista vain AAPS-sovelluksen kautta. Tämän helpottamiseksi ota pumpun näppäinlukko käyttöön kohdassa **PUMP SETTINGS / KEY LOCK / ON**. Pumpun painikkeita tarvitsee käyttää vain pariston tai ampullin vaihdossa.

![Näppäinlukko](../images/combo/combo-tips-keylock.png)

### Pumppua ei tavoiteta. Mitä tehdä?

#### Ota käyttöön hälytys, kun pumppua ei tavoiteta
* Napauta **AAPS**:ssä päänäkymän oikeassa yläkulmassa olevaa **Asetukset**-kuvaketta (hammasratas), siirry kohtaan **Paikalliset hälytykset**, ota käyttöön **Hälytä, jos pumppuun ei saada yhteyttä** ja aseta **Pumpun yhteyskatkon raja** -arvoksi **31** minuuttia.
* Näin hälytys ei laukea, kun poistut huoneesta ja puhelin jää pöydälle, mutta saat tiedon, jos pumppua ei tavoiteta pidempään kuin tilapäisen basaalin kesto.

#### Pumpun tavoitettavuuden palauttaminen

* Kun AAPS ilmoittaa **Pumppu ei ole tavoitettavissa** -hälytyksestä, avaa ensin näppäinlukko ja **paina mitä tahansa pumpun painiketta** (esim. ”alas”-painiketta). Heti kun pumpun näyttö on sammunut, napauta **Päivitä** Accu-Chek Combon pumppunäkymässä (**Hallinta** > **Pumppu**). Yleensä yhteys toimii silloin taas.
* Jos se ei auta, käynnistä älypuhelin uudelleen. Uudelleenkäynnistyksen jälkeen AAPS aktivoituu uudelleen ja muodostaa uuden yhteyden pumppuun.

* Eri älypuhelimilla tehdyt testit ovat osoittaneet, että tietyt älypuhelimet aiheuttavat ”Pumppu ei ole tavoitettavissa” -virheen useammin kuin toiset. Onnistuneesti testatut älypuhelimet löydät sivulta [Yhteensopivat puhelimet](#Phones-list-of-tested-phones).

#### Toistuvien yhteysvirheiden syyt ja seuraukset
* Puhelimissa, joissa on **vähän muistia** (tai **aggressiiviset virransäästöasetukset**), AAPS suljetaan usein. Tämän huomaa siitä, että päänäkymän hoitopainikkeet (pikatoimintopalkki) eivät näy AAPS:ää avattaessa, koska järjestelmä on vasta käynnistymässä. Tämä voi laukaista käynnistyksen yhteydessä ”Pumppu ei ole tavoitettavissa” -hälytyksiä. Pumppunäkymän (**Hallinta** > **Pumppu**) **Viimeisin yhteys** -kentästä näet, milloin AAPS viimeksi oli yhteydessä pumppuun.

![Ei yhteyttä pumppuun](../images/combo/combov2-tips-no-connection-to-pump.png)

* Tämä virhe voi kuluttaa pumpun paristoa nopeammin, koska basaaliprofiili luetaan pumpusta, kun sovellus käynnistetään uudelleen.
* Se myös lisää todennäköisyyttä virheelle, jonka vuoksi pumppu hylkää kaikki saapuvat yhteydet, kunnes pumpun painiketta painetaan.

### Tilapäisen basaalin peruuttaminen epäonnistuu
* Joskus AAPS ei pysty kuittaamaan **TBR CANCELED** -varoitusta automaattisesti. Silloin sinun on joko napautettava **Päivitä** Accu-Chek Combon pumppunäkymässä tai kuitattava hälytys pumpulla.

### Huomioita pumpun paristosta

#### Pariston vaihtaminen
* **Low battery** -hälytyksen jälkeen paristo kannattaa vaihtaa mahdollisimman pian, jotta virtaa riittää aina luotettavaan Bluetooth-yhteyteen älypuhelimen kanssa, vaikka puhelin olisi kauempana pumpusta.
* Paristoa voi käyttää vielä pitkäänkin **low battery** -hälytyksen jälkeen. On kuitenkin suositeltavaa pitää aina uusi paristo mukana, kun ”low battery” -hälytys on soinut.
* Ennen pariston vaihtamista paina päänäkymän **Loop**-symbolia ja valitse **Keskeytä loop** 1 tunniksi.
* Odota, että puhelin on yhteydessä pumppuun ja pumpun Bluetooth-logo häviää.

![Bluetooth käytössä](../images/combo/combo-tips-compo.png)

* Avaa pumpun näppäinlukko, aseta pumppu stop-tilaan, kuittaa mahdollinen tilapäisen basaalin peruutus ja vaihda paristo nopeasti.
* Pumpun kelloa ei tarvitse asettaa uudelleen pariston vaihdon jälkeen: AAPS päivittää pumpun päivämäärän ja kellonajan automaattisesti.
* Aseta sitten pumppu takaisin käyntitilaan ja valitse **Jatka** painamalla päänäkymän **Loop keskeytetty** -kuvaketta.
* AAPS asettaa tarvittavan tilapäisen basaalin uudelleen, kun seuraava verensokeriarvo saapuu.

(Accu-Chek-Combo-Tips-for-Basic-usage-battery-type-and-causes-of-short-battery-life)=
#### Paristotyyppi ja lyhyen paristokeston syyt
* Koska tiivis Bluetooth-viestintä kuluttaa paljon energiaa, käytä vain **laadukkaita paristoja**, kuten Energizer Ultimate Lithium -paristoja tai ”suuren” Accu-Chek-huoltopakkauksen ”power one” -paristoja. Jos haluat käyttää ladattavaa paristoa, käytä Eneloop-paristoja.

![Energizer](../images/combo/combo-tips-energizer.jpg) ![OnePower](../images/combo/combo-tips-power-one.png)

Eri paristotyyppien tyypilliset käyttöajat ovat seuraavat:
* **Energizer Ultimate Lithium**: 4–7 viikkoa
* **Power One Alkaline** (Varta) huoltopakkauksesta: 2–4 viikkoa
* **Eneloop rechargeable** -ladattavat paristot (BK-3MCCE): 1–3 viikkoa

Jos paristosi kestää huomattavasti lyhyemmän ajan kuin yllä mainitaan, tarkista seuraavat mahdolliset syyt:
* Combo-pumpun kierrettävästä paristokannesta on joitakin versioita, jotka aiheuttavat paristoon osittaisen oikosulun ja tyhjentävät sen nopeasti. Kannet, joissa tätä ongelmaa ei ole, tunnistaa kullanvärisistä metallikoskettimista.
* Jos pumpun kello ei ”selviä” lyhyestä pariston vaihdosta, todennäköisesti kondensaattori, joka pitää kellon käynnissä lyhyen virtakatkon ajan, on rikki. Tällöin Rochen tekemä pumpun vaihto voi auttaa, mikä ei ole ongelma takuuaikana.
* Älypuhelimen laitteisto ja ohjelmisto (Android-käyttöjärjestelmä ja Bluetooth-pino) vaikuttavat myös pumpun pariston kestoon, vaikka tarkkoja tekijöitä ei vielä täysin tunneta. Jos sinulla on mahdollisuus, kokeile toista älypuhelinta ja vertaa paristojen kestoa.

### Jatkettu bolus, yhdistelmäbolus
OpenAPS-algoritmi ei tue rinnakkaista jatkettua bolusta tai yhdistelmäbolusta. Samankaltaisen hoidon voi kuitenkin toteuttaa seuraavilla vaihtoehdoilla:
* Käytä **e-Carbs**-toimintoa, kun syötät hiilihydraatteja tai käytät boluslaskuria: syötä koko aterian hiilihydraatit ja aika, jonka kuluessa odotat hiilihydraattien siirtyvän glukoosina vereesi. Järjestelmä laskee sitten pieniä hiilihydraattimääriä tasaisesti jaettuna koko ajalle, jolloin algoritmi annostelee vastaavan määrän insuliinia ja seuraa samalla jatkuvasti verensokerin kokonaisnousua tai -laskua. Yhdistelmäbolusta vastaavaan tapaan voit myös yhdistää pienemmän välittömän boluksen ja e-carbsit.
* Aseta ennen syömistä useiksi tunneiksi **Ateria pian** -tilapäinen tavoite 80 mg/dL (4,4 mmol/L) (paina päänäkymän tavoitetta tai valitse **Hallinta** > **Tilapäinen tavoite**). Keston tulisi perustua aikaväliin, jonka valitsisit jatketulle bolukselle. Näin tavoitteesi pysyy tavallista matalampana, ja annosteltavan insuliinin määrä kasvaa.
* Syötä sitten aterian kaikki hiilihydraatit **Boluslaskuri**-toiminnolla, mutta älä hyväksy sen ehdottamia arvoja suoraan. Jos tarkoitus on antaa yhdistelmäbolusta muistuttava bolus, pienennä insuliiniannosta. Aterian mukaan algoritmin on nyt annettava lisää SMB:itä tai korkeampia tilapäisiä basaaleja verensokerin nousun torjumiseksi. Tässä basaalin turvarajoja (Max U/h, Maximum basal IOB) kannattaa kokeilla hyvin varovasti ja tarvittaessa muuttaa tilapäisesti.

* Älä käytä jatkettua bolusta tai yhdistelmäbolusta suoraan pumpulla. Ajuri ei tue niitä (katso [Ennen kuin aloitat](#combov2-before-you-begin)); jos pumpulla kuitenkin annetaan yhdistelmäbolus, **AAPS** kirjaa sen pumpun historiasta tavalliseksi bolukseksi ja jatketuksi bolukseksi, joten se lasketaan IOB:hen. Jatkettu bolus ei toimi closed loop -käytössä (lisätietoja on [tällä sivulla](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment)).

### Hälytykset boluksen annon yhteydessä
* Jokaisen boluksen jälkeen ajuri lukee pumpun bolushistorian. Tämä on turvamekanismi, jolla aktiivinen insuliini (IOB) lasketaan oikein silloinkin, kun bolus annetaan suoraan pumpulla.
* Jos pumpun historiassa on ennen bolusta bolus, josta **AAPS** ei tiennyt (esimerkiksi suoraan pumpulla annettu bolus), pyydettyä bolusta **ei anneta**, koska se laskettiin ilman tätä insuliinia. **AAPS** näyttää ilmoituksen **Pumpun historiassa on bolus, josta AAPS ei tiennyt. Pyydettyä bolusta ei annettu...** Tarkista pumpun bolushistoria ja IOB:si. Jos bolusta tarvitaan yhä, laske se uudelleen. Tämä koskee myös tilannetta, jossa tuntematon bolus löytyy uuden yhteyden yhteydessä.
* Jos bolus annettiin, mutta pumpun historiassa oli myös muita boluksia, joista **AAPS** ei tiennyt, ne kirjataan nyt ja **AAPS** pyytää sinua tarkistamaan IOB:n ennen seuraavaa bolusta.
* Jos yhteys pumppuun katkeaa boluksen **aikana**, **AAPS** ei kirjaa 0 U: se näyttää, kuinka paljon pumppu oli siihen mennessä antanut, ja varoittaa, että pumppu saattaa vielä antaa loput. **Älä anna bolusta uudelleen.** **AAPS** lukee todellisen määrän pumpun historiasta seuraavalla yhteyskerralla.
* Jos yhteys katkeaa, kun **AAPS** lähettää bolusta, ei tiedetä, saiko pumppu sen. Tarkista pumpun bolushistoria ennen seuraavaa bolusta.
* Jos **AAPS** ei pysty vahvistamaan, että bolus annettiin, se näyttää ilmoituksen **Boluksen annostelu epäonnistui. Näyttää siltä, että bolusta ei annosteltu. Tarkista varmuuden vuoksi pumppu, jotta vältät kaksinkertaisen boluksen, ja anna sitten bolus uudelleen.** Bolusta ei koskaan yritetä uudelleen automaattisesti.

## Mistä saat apua

Combo-ajurin kehittää yhteisö **vapaaehtoisvoimin**. Ennen kuin pyydät apua:

1. **Lue** tämän dokumentaation asiaa koskeva kohta ja varmista, miten ominaisuuden on tarkoitus toimia.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md).
3. **Ilmoita viasta**: hae ensin [olemassa olevista ilmoituksista (issues)](https://github.com/nightscout/AndroidAPS/issues); jos ongelmaasi ei ole listattu, avaa [uusi ilmoitus](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).

Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, **AAPS**-versio sekä selkeä kuvaus ongelmasta (mikä muuttui ja milloin se viimeksi toimi).
