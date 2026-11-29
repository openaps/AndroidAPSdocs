# EOPatch2

Patch-pumppu tarvitsee nopeavaikutteista U-100-insuliinia, kuten NovoRapidia tai Humalogia. Käytä lääkärisi sinulle määräämää nopeavaikutteista insuliinia.

Pienin annos, jonka patch-pumppu voi antaa, on 0,05 U. Aseta **profiilisi** jokaiseksi basaalitasoksi vähintään 0,05 U/h, 0,05 U/h:n välein. Muuten **AAPS** pyöristää jokaisen tason lähimpään 0,05 U/h:iin (ei koskaan alas nollaan) ja käyttää tasoja, jotka patch-pumppu todella antaa, joten päivän kokonaisinsuliinimäärä poikkeaa hieman **profiilistasi**. Samalla tavalla boluksien on oltava vähintään 0,05 U.

```{contents} Table of contents
:depth: 1
:local: true
```

## Pumpun ominaisuudet AAPS:n kanssa

* Viestii **AAPS**:n kanssa puhelimen oman Bluetoothin kautta, ilman erillistä viestintälaitetta.
* Kesäajan ja aikavyöhykkeen muutokset on hoidettava käsin.

## Pumpun asetukset

1. Avaa **AAPS**:n päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Kokoonpano**.
1. Valitse **Pumppu**-osiossa **EOPatch2**.
1. Palaa päänäkymään Takaisin-näppäimellä.

![Valikko, jossa on Kokoonpano-kohta](../images/v4/Configuration/configuration_menu.png) ![Kokoonpano > Pumppu ja EOPatch2-lisäosa](../images/v4/Configuration/configuration_pump_list_3.png)

Kun se on valittu, **EOPatch2**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![EOPatch2-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/eopatch2_enabled.png)

## Asetukset

Avaa EOPatch2-asetukset jommallakummalla kahdesta tavasta:

* paina **Kokoonpano**-näkymän **EOPatch2**-kortissa **Asetukset**, tai
* avaa pumppunäkymä (**Hallinta** → **Pumppu**) ja paina oikean yläkulman rataskuvaketta.

Asetuksia on kolme:

![EOPatch2-asetukset](../images/v4/Pumps/eopatch_settings.png)

### Säiliö vähissä -hälytykset

Varoitus tulee näkyviin, kun patch-pumpussa jäljellä olevan insuliinin määrä laskee tähän arvoon tai sen alle. Voit asettaa sen välille 10–50 U, 5 U:n välein. Oletusarvo on 10 U.

### Patchin vanhenemisen muistutus

Muistuttaa, kuinka paljon aikaa on jäljellä, ennen kuin nykyinen patch-pumppu vanhenee. Voit asettaa sen välille 1–24 tuntia, 1 tunnin välein. Oletusarvo on 4 tuntia.

### Patchin äänimuistutukset

Kun tämä on päällä, patch-pumppu piippaa, kun bolus, jatkettu bolus tai tilapäinen basaali alkaa ja kun se päättyy. Sillä ei ole vaikutusta tavalliseen basaaliisi. Oletuksena se on pois päältä.

## Uuden patch-pumpun aktivointi

### Avaa aktivoinnin ohjattu toiminto

Avaa pumppunäkymä valitsemalla **Hallinta** → **Pumppu** (tai paina **Kokoonpano**-näkymän **EOPatch2**-kortissa **Avaa lisäosa**). Kun mikään patch-pumppu ei ole aktiivinen, näytössä lukee **Ei aktivoitu**, ja alareunassa on **Aktivoi patch** -painike.

Käynnistä ohjattu toiminto painamalla **Aktivoi patch**.

![EOPatch2-pumppunäkymä ja Aktivoi patch -painike](../images/v4/Pumps/eopatch_pump_screen.png)

Ohjattu toiminto opastaa sinut jokaisen vaiheen läpi. Yläreunan pisterivi näyttää, kuinka pitkällä olet.

```{note}
Jos et ole koskaan aktivoinut **profiilia** **AAPS**:ssä, ohjattu toiminto näyttää ensin **Profiili vaaditaan** -sivun. Valitse käytettävä profiili ja paina **Aktivoi profiili**.
```

### Insuliinin täyttö

Työnnä ruiskun neula patch-pumpun insuliinin täyttöaukkoon. Täytä patch-pumppu painamalla mäntää hitaasti. Kun patch-pumpussa on yli 80 U, se piippaa kerran ja käynnistyy.

Kun kuulet piippauksen, paina **Aloita pariksi yhdistäminen**.

![Insuliinin täyttö -vaihe ja Aloita pariksi yhdistäminen -painike](../images/v4/Pumps/eopatch_activate_filling.png)

```{warning}
- Älä käännä neulan käyttövipua ennen kuin ohjattu toiminto kehottaa sinua tekemään niin. Jos käännät sen liian aikaisin, täytön tai turvatarkistuksen aikana voi syntyä vakavia ongelmia.
- Patch-pumppuun mahtuu 80–200 U. Jos laitat siihen alle 80 U, patch-pumppu ei toimi.
- Ota insuliini jääkaapista 15–30 minuuttia ennen täyttöä, jotta se lämpenee huoneenlämpöiseksi. Insuliinin on oltava vähintään 10 °C.
```

### Patchin pariksi yhdistäminen

**AAPS** yrittää nyt yhdistää patch-pumpun pariksi automaattisesti. Pariksi yhdistämisen aikana näkyviin tulee kaksi Androidin Bluetooth-pariliitospyyntöä. Paina ensimmäisessä **OK**. Paina **OK** myös toisessa, jossa näkyy tunnusluku (passkey).

```{warning}
- Pidä patch-pumppu ja puhelin enintään 30 cm:n etäisyydellä toisistaan pariksi yhdistämisen aikana.
- Kun patch-pumppu on käynnistynyt, se piippaa 3 minuutin välein, kunnes pariksi yhdistäminen on valmis.
- Sinun on saatava patch-pumpun aktivointi valmiiksi 60 minuutin kuluessa sen käynnistymisestä. Jos et onnistu, hävitä patch-pumppu.
```

![Patchin pariksi yhdistäminen -vaihe](../images/EOPatch/eopatch_pairing.png) ![Ensimmäinen Bluetooth-pariliitospyyntö](../images/EOPatch/eopatch_bluetooth_pairing_request.png) ![Toinen Bluetooth-pariliitospyyntö ja tunnusluku](../images/EOPatch/eopatch_bluetooth_passkey.png)

```{admonition} Older screenshot
:class: note
Kaksi Bluetooth-pariliitoksen kuvakaappausta ovat aiemmasta **AAPS**-versiosta: Androidin pariliitospyynnön takana näkyvä **AAPS**-näkymä näyttää erilaiselta **AAPS** 4:ssä.
```

### Insuliinin valinta

Valitse insuliini, jolla täytit patch-pumpun, ja paina **Seuraava**. **AAPS** tekee aktivoinnin jälkeen profiilin vaihdon tällä insuliinilla.

### Valmistele patchin kiinnitys

Poista kiinnitysteippi patch-pumpusta ja paina sitten **Seuraava**.

Jos neula työntyy ulos tai jos patch-pumppu on märkä tai likainen tai sen kiinnitysteippi on taittunut, paina sen sijaan **Hävitä** ja käytä uutta patch-pumppua.

![Valmistele patchin kiinnitys -vaihe](../images/EOPatch/eopatch_prepare_attaching.png)

### Pistokohdan sijainti

Tämä vaihe näkyy vain, jos **Hallitse pumpun pistokohtien kiertoa** on otettu käyttöön pistokohtien kierron asetuksissa. Napauta kehokaaviosta kohtaa, johon kiinnität patch-pumpun, ja paina **Seuraava**, tai paina **Ohita**.

### Patchin kiinnittäminen

Insuliinin pitäisi mennä kohtaan, jossa ihon alla on rasvakudosta mutta vähän hermoja tai verisuonia. Vatsa, käsivarsi tai reisi ovat hyviä vaihtoehtoja. Puhdista ja kuivaa pistokohta ja kiinnitä patch-pumppu ihollesi.

Tarkista pistokohta ja paina sitten **Aloita turvatarkistus**.

```{warning}
- Paina patch-pumpun kiinnitysteipin reunat tasaisesti alas, jotta koko patch-pumppu tarttuu tiukasti ihoosi.
- Jos patch-pumppu ei tartu kokonaan, patch-pumpun ja ihon väliin voi päästä ilmaa. Tämä heikentää patch-pumpun kiinnitystä ja vedenkestävyyttä.
```

![Patchin kiinnittäminen -vaihe](../images/EOPatch/eopatch_attaching.png)

### Turvatarkistus

Turvatarkistus kestää noin 30 sekuntia. Kun se on valmis, patch-pumppu piippaa kerran. Jos se epäonnistuu, paina **Yritä uudelleen**.

```{warning}
Turvallisen käytön vuoksi älä käännä neulan käyttövipua ennen kuin turvatarkistus on valmis.
```

![Patchin kiinnittäminen -vaihe ja Aloita turvatarkistus -painike](../images/EOPatch/eopatch_start_safety_check.png) ![Turvatarkistus käynnissä](../images/EOPatch/eopatch_safety_check_in_progress.png)

```{admonition} Older screenshot
:class: note
Kuvakaappaukset vaiheista **Valmistele patchin kiinnitys**–**Turvatarkistus** ovat aiemmasta **AAPS**-versiosta ja voivat näyttää erilaisilta **AAPS** 4:ssä.
```

### Neulan asettaminen

Pidä patch-pumpusta tiukasti kiinni. Vie neula ihon alle kääntämällä neulan käyttövipua ylöspäin yli 100°. Patch-pumppu piippaa kerran, kun neula on asetettu oikein. Jatka sitten vivun kääntämistä loppuun asti poistaaksesi sen. Paina **Seuraava**.

```{caution}
Jos siirryt seuraavaan vaiheeseen kuulematta piippausta, näkyviin tulee **Neulan asetusvirhe**. Varmista piippaus ja paina **Yritä uudelleen**. Jos virhe ei poistu, deaktivoi patch-pumppu painamalla **Hävitä**.
```

### Patchin aktivointi on valmis

Viimeinen sivu vahvistaa, että patch-pumppu on aktiivinen ja että se muistuttaa sinua, kun sen vanhenemisaika lähestyy. Palaa pumppunäkymään painamalla **Valmis**.

## Patch-pumpun hävittäminen

Vaihda patch-pumppu, kun siinä on vähän insuliinia, kun se vanhenee tai jos se on viallinen. Suosittelemme käyttämään kutakin patch-pumppua enintään 84 tuntia sen käynnistymisestä.

1. Avaa pumppunäkymä (**Hallinta** → **Pumppu**). Kun patch-pumppu on aktiivinen, paina **Hävitä patch**.
1. **Hävitä patch** -sivulla näkyvät patch-pumpun jäljellä oleva aika ja jäljellä oleva insuliini. Paina **Hävitä patch**.
1. Valintaikkuna pyytää sinua vahvistamaan. Paina **Hävitä patch** uudelleen.
1. Kun patch-pumppu on deaktivoitu, ohjattu toiminto näyttää tekstin **Patch on hävitetty.** Irrota patch-pumppu kehostasi ja paina **Vahvista**.

Sen jälkeen ohjattu toiminto jatkaa suoraan uuden patch-pumpun aktivointiin (katso yllä). Paina takaisin-nuolta, jos haluat lopettaa tähän.

Kun mikään patch-pumppu ei ole aktiivinen, **AAPS** näyttää pumpun keskeytettynä ja kirjaa 0 U/h:n tilapäisen basaalin, joten basaali-insuliinia ei lasketa IOB:hen ennen kuin seuraava patch-pumppu on aktivoitu.

![EOPatch2-pumppunäkymä ja Hävitä patch / Vaihda patch -painike](../images/EOPatch/eopatch_pump_screen_discard.png) ![Hävitä patch -sivu](../images/EOPatch/eopatch_discard_patch.png) ![Hävitä patch -vahvistusikkuna](../images/EOPatch/eopatch_discard_confirm.png) ![Patch on hävitetty](../images/EOPatch/eopatch_discard_completed.png)

```{admonition} Older screenshot
:class: note
Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä pumppunäkymä avataan valitsemalla **Hallinta** → **Pumppu**, ja sen painikkeen nimi on **Hävitä patch**.
```

```{admonition} If the patch does not respond
:class: warning
Jos **AAPS** ei saa yhteyttä patchiin, se voi näyttää sivun patchin hälytyksen sammuttamisesta käsin: irrota patch kehostasi, irrota liimateippi ja paina klipsillä tiukasti insuliinin täyttöaukon vieressä olevaan reikään.

**Hävitä patch** -sivulla on myös **Pakotettu nollaus** -painike. Se vain poistaa patch-pumpun **AAPS**:stä lähettämättä patch-pumpulle mitään komentoa. Patch-pumppu jatkaa insuliinin annostelua, kunnes sen paristo loppuu tai sammutat sen käsin. Käytä sitä vain, jos tavallinen hävittäminen epäonnistuu, ja irrota patch-pumppu kehostasi.
```

## Insuliinin annostelun keskeyttäminen ja jatkaminen

Insuliinin annostelun keskeyttäminen peruu myös mahdollisen jatketun boluksen ja tilapäisen basaalin. Kun jatkat annostelua, niitä **ei** käynnistetä uudelleen. Kun insuliinin annostelu on keskeytetty, patch-pumppu piippaa 15 minuutin välein.

### Insuliinin annostelun keskeyttäminen

1. Avaa pumppunäkymä (**Hallinta** → **Pumppu**) ja paina **Keskeytä pumppu**.
1. Valintaikkuna kertoo, mitä keskeytetään. Paina **Vahvista**.
1. Valitse **Basaalin keskeytysaika** -ikkunassa, kuinka pitkäksi aikaa annostelu keskeytetään: 30 min, 1 h, 1 h 30 min tai 2 h. Paina **Vahvista**.

Insuliinin annostelu keskeytetään valitsemaksesi ajaksi.

![EOPatch2-pumppunäkymä ja KESKEYTÄ-painike](../images/EOPatch/eopatch_pump_screen_suspend.png) ![Keskeytyksen vahvistusikkuna](../images/EOPatch/eopatch_suspend_confirm.png) ![Basaalin keskeytysaika -ikkuna](../images/EOPatch/eopatch_suspend_duration.png)

```{admonition} Older screenshot
:class: note
Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä pumppunäkymä avataan valitsemalla **Hallinta** → **Pumppu**, ja sen painikkeen nimi on **Keskeytä pumppu**.
```

### Insuliinin annostelun jatkaminen

1. Avaa pumppunäkymä (**Hallinta** → **Pumppu**) ja paina **Jatka pumppua**.
1. Paina **Jatka insuliinin annostelua** -ikkunassa **Vahvista**.

![EOPatch2-pumppunäkymä ja JATKA-painike](../images/EOPatch/eopatch_pump_screen_resume.png) ![Jatka insuliinin annostelua -ikkuna](../images/EOPatch/eopatch_resume_confirm.png)

```{admonition} Older screenshot
:class: note
Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä pumppunäkymä avataan valitsemalla **Hallinta** → **Pumppu**, ja sen painikkeen nimi on **Jatka pumppua**.
```

```{warning}
Kun keskeytysaika päättyy, **AAPS** näyttää **Insuliinin annostelun keskeytys päättyi** -varoituksen. Insuliinin annostelu **ei** käynnisty uudelleen, ennen kuin vahvistat sen. Jos et vahvista, sinulle voi kehittyä hyperglykemia (korkea verensokeri).
```

(eopatch2-alarms-and-warnings)=

## Hälytykset ja varoitukset

### Hälytykset

Hälytykset koskevat kiireellisiä, korkeimman prioriteetin tilanteita, ja ne vaativat toimiasi heti. **AAPS** antaa hälytyksen, joka jatkuu, kunnes kuittaat sen, ja näyttää viestin ilmoituksena **yleisnäkymässä**. Hälytys tarkoittaa, että käytössä olevassa patch-pumpussa on ongelma. Monissa tapauksissa patch-pumppu on hävitettävä ja vaihdettava uuteen.

Kun painat ilmoituksessa **Vahvista**, **AAPS** käsittelee hälytyksen. Useimmissa hälytyksissä tämä poistaa patch-pumpun käytöstä. **Sopimaton lämpötila** -hälytyksessä painike on **Yritä uudelleen**.

![EOPatch2-hälytys](../images/EOPatch/eopatch_alarm.png) ![EOPatch2-hälytys sen jälkeen, kun patch-pumppu on poistettu käytöstä](../images/EOPatch/eopatch_alarm_patch_deactivated.png)

```{admonition} Older screenshot
:class: note
Hälytysten kuvakaappaukset ovat aiemmasta **AAPS**-versiosta ja voivat näyttää erilaisilta **AAPS** 4:ssä.
```

Eri hälytykset selitetään alla.

| Hälytys                               | Selitys                                                                                                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Säiliö tyhjä                          | Patch-pumpusta on loppunut insuliini.                                                                                                                         |
| Patch vanhentunut                     | Patch-pumpun käyttöaika on päättynyt, eikä se voi enää annostella insuliinia.                                                                                 |
| Tukos                                 | Patch-pumpun insuliinireitti näyttää olevan tukossa.                                                                                                          |
| Käynnistyksen itsetestaus epäonnistui | Patch-pumppu havaitsi odottamattoman virheen käynnistyksen jälkeisessä itsetestissä.                                                                          |
| Sopimaton lämpötila                   | Patch-pumppu on normaalin käyttölämpötilansa ulkopuolella, kun aktivoit tai käytät sitä. Siirrä patch-pumppu paikkaan, jossa lämpötila on sopiva (4,4–37 °C). |
| Neulan asetusvirhe                    | Neulaa ei asetettu oikein aktivoinnin aikana. Tarkista, että patch-pumpun neulan sisäänvientireuna ja neulan käyttövipu ovat suorassa linjassa.               |
| Patchin paristovirhe                  | Patch-pumpun sisäinen paristo on loppumassa, ja patch-pumppu sammuu.                                                                                          |
| Patchin aktivointivirhe               | Patch-pumppua ei aktivoitu kokonaan 60 minuutin kuluessa käynnistymisestä.                                                                                    |
| Patch-virhe                           | Patch-pumppu havaitsi odottamattoman virheen aktivoinnin tai käytön aikana.                                                                                   |

### Varoitukset

Varoitukset koskevat keskitason tai matalan prioriteetin tilanteita. Varoitus näkyy ilmoituksena **yleisnäkymässä**.

![EOPatch2-varoitus Yleisnäkymässä](../images/EOPatch/eopatch_warning_overview.png)

```{admonition} Older screenshot
:class: note
Tämä kuvakaappaus on aiemmasta **AAPS**-versiosta: **AAPS** 4:ssä varoitus näkyy päänäkymässä, joka näyttää erilaiselta.
```

Eri varoitukset selitetään alla.

| Varoitus                     | Selitys                                                                                                                                    |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Insuliinin keskeytys päättyi | Valitsemasi keskeytysaika on päättynyt. Käynnistä insuliinin annostelu uudelleen painamalla ilmoituksessa **Jatka pumppua**.               |
| Säiliö vähissä               | Patch-pumpussa jäljellä oleva insuliini on vähemmän kuin **Säiliö vähissä -hälytykset** -asetuksessa asetettu määrä.                       |
| Patchin käyttöaika päättynyt | Patch-pumpun käyttöjakso on päättynyt.                                                                                                     |
| Patch vanhenee pian          | Patch-pumppu on hävitettävä 1 tunnin kuluessa.                                                                                             |
| Patchin aktivointi kesken    | Patch-pumpun aktivointi keskeytyi yli 3 minuutiksi pariksi yhdistämisen jälkeen. Avaa pumppunäkymä ja vie patch-pumpun aktivointi loppuun. |
| Patchin paristo vähissä      | Patch-pumpun paristo on vähissä.                                                                                                           |

## Mistä saat apua

EOPatch2-ajurin kehittää yhteisö **vapaaehtoisvoimin**. Ennen kuin pyydät apua:

1. **Lue** tämän dokumentaation asiaa koskeva kohta ja varmista, miten ominaisuuden on tarkoitus toimia.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md).
3. **Ilmoita viasta**: hae ensin [olemassa olevista ilmoituksista (issues)](https://github.com/nightscout/AndroidAPS/issues); jos ongelmaasi ei ole listattu, avaa [uusi ilmoitus](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).

Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, **AAPS**-versio sekä selkeä kuvaus ongelmasta (mikä muuttui ja milloin se viimeksi toimi).
