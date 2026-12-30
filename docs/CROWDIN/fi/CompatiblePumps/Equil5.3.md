# Equil

Nämä ohjeet koskevat Equil-insuliinipumpun määrittämistä.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pumpun ominaisuudet AAPS:n kanssa

* Letkuton patch-pumppu, joka viestii **AAPS**:n kanssa puhelimesi oman Bluetoothin kautta ilman erillistä viestintälaitetta.
* **AAPS** käsittelee Equilia patch-pumppuna, jossa on 200 U:n säiliö: päänäkymässä näkyvät patch-pumpun tilavalot. Säiliön täyttäminen, esitäyttö (priming) ja akun vaihto tehdään pumpun ohjatuissa toiminnoissa, joten **Pumpun pariston vaihto** -toimintoa ei tarjota.
* **Esitäyttö/täyttö** on tarjolla **Hallinta**-paneelissa, pikatoimintopalkissa ja päänäkymän laajennetussa tilapaneelissa. Käytä sitä vain, kun pumppu on **irti pohjalevystään**, jolloin insuliini menee ilmaan: kuten mitään muutakaan esitäyttöä, sitä ei lasketa IOB:hen, joten esitäyttö pumpun ollessa kiinnitettynä antaa insuliinia, josta loop ei tiedä.
* Kun pumppu on keskeytetty tai pysäytetty, **AAPS** kirjaa 0 U/h:n tilapäisen basaalin, joten basaali-insuliinia ei lasketa mukaan IOB:hen.
* Kesäajan ja aikavyöhykkeen muutokset on hoidettava käsin.

## Laitteisto- ja ohjelmistovaatimukset
* **Yhteensopivat Equil-laitteet**

  **AAPS** tukee tämän taulukon pumppuja. Se tarkistaa sarjanumeron ja laiteohjelmiston version, kun yhdistät pumpun pariksi:

  | Sarjanumeron alku | Laiteohjelmisto |
  | ----------------- | --------------- |
  | A, D, 0, 1 tai 3  | 5.3 tai uudempi |
  | A                 | 2.x             |
  | 6, 7, 8 tai 9     | 1.0 tai uudempi |

  Kaikki muut pumput hylätään pariksi yhdistämisen yhteydessä, ja näkyviin tulee viesti ”*AAPS ei tue tätä pumppua tai sen laiteohjelmiston versiota*”. Jos tällainen pumppu on jo yhdistetty pariksi, se toimii edelleen, mutta **AAPS** näyttää saman viestin, kun aloitat säiliön vaihdon, eikä aloita täyttöä.

* **AAPS** rakennettuna ja asennettuna [AAPS:n rakentaminen](../SettingUpAaps/BuildingAaps.md) -ohjeiden mukaan

## Käyttöönotto

### Valitse Equil-pumppu

Avaa vasemman yläkulman **valikko** (☰), valitse **[Kokoonpano](#Config-Builder-pump)** ja valitse kohdasta **Pumppu** vaihtoehto **Equil**.

Kun se on valittu, **Equil**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![Equil-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/equil_enabled.png)

**Avaa lisäosa** (tai **Hallinta** → **Pumppu**) avaa Equil-pumppunäkymän. Ennen kuin pumppu on yhdistetty pariksi, näkymä näyttää tältä:

![Equil-pumppunäkymä ennen pariksi yhdistämistä](../images/v4/Pumps/equil_pump_screen.png)

### Asetukset

Avaa Equil-asetukset **Equil**-kortin **Asetukset**-painikkeella tai pumppunäkymän oikean yläkulman rataskuvakkeella.

![Equil-ajurin asetukset](../images/v4/Pumps/equil_settings.png)

* **Paristo vähissä -hälytys**: varoittaa, kun pumpun akun varaus on vähissä.
* **Säiliö vähissä -hälytys**: varoittaa, kun säiliössä on vähän insuliinia.
* **Hälytysääni**: miten pumppu hälyttää: **Äänetön**, **Vain värinä**, **Vain ääni** tai **Värinä ja ääni**.
* **Bolusnopeus**: kuinka nopeasti bolus annetaan: **1,5 U/min (vakio)** tai **3 U/min**. Nopeampi bolus voi aiheuttaa enemmän tukoshälytyksiä.

  **AAPS**-versiosta 4.0.2 alkaen nopeuksia 6 U/min ja 12 U/min ei enää tarjota. Testit oikealla pumpulla osoittivat, että pumppu antaa näillä nopeuksilla vain osan boluksesta. Jos olit valinnut toisen niistä, **AAPS** muuttaa nopeudeksi itse **3 U/min**.

![Bolusnopeus-vaihtoehdot Equil-asetuksissa](../images/v4/Pumps/equil_bolus_speed.png)

```{admonition} Max basal and max bolus on the patch
:class: note
Patch-pumppu itse hylkää kaikki basaalitasot, jotka ylittävät **AAPS**:n siihen ohjelmoiman enimmäisarvon. **AAPS** käyttää suurempaa arvoista: **maksimibasaalitaso**-[asetuksesi](../SettingUpAaps/Preferences.md) tai **profiilisi** suurin tuntikohtainen basaalitaso, joten patch-pumppu hyväksyy aina profiilisi ja loopin pyytämät tilapäiset basaalit. **AAPS** lähettää patch-pumpulle myös suurimman sallitun boluksesi.

Kun muutat **maksimibasaalitasoa** tai **maksimibolusta**, **AAPS** lähettää uudet arvot patch-pumpulle automaattisesti. Ne lähetetään myös jokaisen profiilin vaihdon yhteydessä. Patch-pumpussa itsessään ei ole mitään asetettavaa.
```

### Yhdistä pumppu pariksi

Paina pumppunäkymässä **Yhdistä pariksi**. Ohjattu toiminto opastaa sinut jokaisen vaiheen läpi. Yläreunan pisterivi näyttää, kuinka pitkällä olet.

Jos Android kysyy, saako **AAPS** etsiä lähellä olevia laitteita ja muodostaa niihin yhteyden, paina **Salli**. **AAPS** tarvitsee tätä löytääkseen pumpun.

![Android pyytää lupaa lähellä olevien laitteiden etsimiseen](../images/Equil/activate1.png)

Ohjatussa toiminnossa on nämä vaiheet. Paina **Seuraava** siirtyäksesi eteenpäin tai **Peruuta** poistuaksesi ohjatusta toiminnosta.

1. **Profiili vaaditaan**: näytetään vain, jos et ole koskaan aktivoinut **profiilia** **AAPS**:ssä. Valitse käytettävä profiili ja paina **Aktivoi profiili**.
1. **Kokoa pumppu**: kokoa pumppu, täytetty säiliö ja ladattu akku yhteen.

   ![Kokoa pumppu -vaihe](../images/Equil/activate2.png)

1. **Etsi pumppu**: **AAPS** etsii lähellä olevia Equil-pumppuja. Valitse pumppusi luettelosta.

   ![Etsi pumppu -vaihe, luettelossa Equil-pumppu](../images/Equil/find_pump.png)
1. **Yhdistä laite pariksi**: voit syöttää yhdistämisen salasanan kohtaan **Aseta pariksi yhdistämisen salasana**. Sen on oltava 4 merkkiä pitkä, ja merkit valitaan joukosta `ABCDEF0123456789`. Paina **Yhdistä pariksi**.

   ![Yhdistä laite pariksi -vaihe ja pariksi yhdistämisen salasana](../images/Equil/activate3.png)

1. **Valitse insuliini**: näytetään vain, jos olet määrittänyt useamman kuin yhden insuliinin. Valitse säiliössä oleva insuliini.
1. **Esitäyttö/täyttö**: pumppu **ei** saa olla pohjalevyllään. Paina **Esitäyttö/täyttö** ja täytä säiliötä, kunnes neulan kärjessä on insuliinipisara. Paina **Seuraava**.

   ![Esitäyttö / täyttö -vaihe](../images/Equil/prime_fill.png)
1. **Pistokohtien kierto**: näytetään vain, jos **Hallitse pumpun pistokohtien kiertoa** on otettu käyttöön pistokohtien kierron asetuksissa. Napauta kohtaa, johon kiinnität pumpun, tai paina **Ohita**.
1. **Kiinnitä pumppu**: kiinnitä pumppu pohjalevyynsä.

   ![Kiinnitä pumppu -vaihe](../images/Equil/attach_pump.png)
1. **Kanyylin esitäyttö**: kun pumppu on pohjalevyllä, paina **Poista ilma** poistaaksesi ilman kanyylista. Paina **Seuraava**.

   ![Kanyylin esitäyttö -vaihe ja Poista ilma -painike](../images/Equil/prime_cannula.png)

1. **Vahvista**: kiinnitä pumppu kehoosi ja paina **Valmis**.

   ![Vahvista-vaihe ja Valmis-painike](../images/Equil/confirm.png)

```{warning}
Jos asetat oman pariksi yhdistämisen salasanan (suositeltavaa turvallisuutesi vuoksi), säilytä se turvallisessa paikassa. Salasana tallennetaan pumppuun. Pumppu kysyy sitä jokaisessa uudessa pariksi yhdistämisessä, kunnes purat pariliitoksen asianmukaisesti **AAPS**:ssä. Siihen asti pumppua ei voi käyttää myöskään alkuperäisen käsiohjaimen (PDA) kanssa.
```

### Pumppunäkymä pariksi yhdistämisen jälkeen

Kun pumppu on yhdistetty pariksi, pumppunäkymässä näkyvät nämä painikkeet:

* **Päivitä**: lukee pumpun tilan ja historiatiedot heti.
* **Keskeytä** / **Jatka annostelua**: keskeyttää tai käynnistää uudelleen insuliinin annostelun.
* **Vaihda säiliö**: opastaa sinut irrottamaan pumpun, asentamaan uuden säiliön (ja tarvittaessa uuden akun), täyttämään ja kiinnittämään sen uudelleen. Ensimmäisessä vaiheessa kysytään *Asetatko myös uuden infuusiosetin (pohjalevy ja kanyyli)?*
  * **Kyllä, uusi infuusiosetti**: valitset pistokohdan, kanyyli täytetään ja **AAPS** kirjaa insuliinin vaihdon ja kanyylin vaihdon.
  * **Ei, vain säiliö tai paristo**: kanyylia ei täytetä, ja **AAPS** kirjaa vain insuliinin vaihdon. **AAPS**-versiosta 4.0.2 alkaen ohjatussa toiminnossa on vaihe **Poista ilma** ennen kuin laitat pumpun takaisin pohjalevylle: pumpun neula on tyhjä vaihdon jälkeen. Pumppu **ei** saa olla pohjalevyllään. Paina **Poista ilma**, kunnes neulan kärjessä on insuliinipisara, ja paina sitten **Seuraava**. Jos pisara näkyy jo täytön jälkeen, paina suoraan **Seuraava**.

  Säiliön vaihdon jälkeen akun varaustasona näkyy **-**, kunnes **AAPS** lukee sen uudelleen pumpusta.

  ![Vaihda säiliö -toiminnon ensimmäinen vaihe kysyy uudesta infuusiosetistä](../images/Equil/change_reservoir_question.png)

* **Historia**: näyttää pumpun kirjaamat tapahtumat.
* **Pura laitteen pariliitos**: opastaa sinut irrottamaan pumpun ja purkamaan sen yhdistämisen **AAPS**:stä. Tämä pysäyttää insuliinin annostelun, siirtää pumpun männän takaisin pohjaan ja purkaa pariliitoksen.

### Hälytykset

* Matalan insuliinimäärän hälytys kuuluu kerran kullakin tasolla (10 U, 5 U ja 2 U) sekä silloin, kun säiliö on tyhjä. Paristo vähissä -hälytys kuuluu kerran 10 %:n ja kerran 5 %:n kohdalla. Kukin taso hälyttää vain kerran seuraavaan säiliön vaihtoon asti.
* Pumpun hälytykset ja pysähdykset kirjataan myös hoitoihin tiedotteina sillä hetkellä, jolloin pumppu ne kirjasi, joten näet myöhemmin, milloin ja miksi pumppu pysähtyi.
* Jos säiliö tyhjenee boluksen aikana, **AAPS** kirjaa vain siihen mennessä annetun insuliinin ja kertoo sinulle molemmat määrät.

## Mistä saat apua

Equil-ajurin kehittää yhteisö **vapaaehtoisvoimin**. Ennen kuin pyydät apua:

1. **Lue** tämän dokumentaation asiaa koskeva kohta ja varmista, miten ominaisuuden on tarkoitus toimia.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md).
3. **Ilmoita viasta**: hae ensin [olemassa olevista ilmoituksista (issues)](https://github.com/nightscout/AndroidAPS/issues); jos ongelmaasi ei ole listattu, avaa [uusi ilmoitus](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).

Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, **AAPS**-versio sekä selkeä kuvaus ongelmasta (mikä muuttui ja milloin se viimeksi toimi).
