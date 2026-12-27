(Extended-Carbs-extended-carbs-ecarbs)=
# Jatketut hiilihydraatit / ”eCarbs”

## Mitä eCarbs ovat ja milloin niistä on hyötyä?

Tavallisessa pumppuhoidossa jatkettu bolus on hyvä tapa hoitaa rasvaisia tai muuten hitaasti imeytyviä aterioita, jotka nostavat verensokeria pidempään kuin insuliini vaikuttaa. Loopin yhteydessä jatketut bolukset eivät kuitenkaan ole yhtä järkeviä (ja niihin liittyy teknisiä vaikeuksia), koska ne ovat käytännössä kiinteä korkea tilapäinen basaali. Se on ristiriidassa loopin toiminnan kanssa, sillä loop säätää basaalitasoa dynaamisesti. Lisätietoja on alla kohdassa [jatkettu bolus](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment).

Tällaisia aterioita on silti hoidettava. Siksi AAPS tukee niin sanottuja jatkettuja hiilihydraatteja eli eCarbs-hiilihydraatteja.

eCarbs ovat hiilihydraatteja, jotka jaetaan usean tunnin ajalle. Tavallisilla aterioilla, joissa on enemmän hiilihydraatteja kuin rasvaa/proteiinia, hiilihydraattien syöttäminen heti (ja tarvittaessa aloitusboluksen pienentäminen) yleensä riittää estämään liian aikaisen insuliinin annostelun.  Hitaammin imeytyvillä aterioilla, joilla kaikkien hiilihydraattien syöttäminen heti johtaa SMB:n vuoksi liian suureen aktiiviseen insuliiniin (IOB), eCarbs-toiminnolla voidaan kuvata tarkemmin, miten hiilihydraatit (ja muista makroravinteista syöttämäsi hiilihydraattivastineet) imeytyvät ja vaikuttavat verensokeriin. Näiden tietojen avulla loop voi annostella SMB:t asteittain näiden hiilihydraattien hoitamiseksi. Tätä voi pitää dynaamisena jatkettuna boluksena (tämän pitäisi toimia myös ilman SMB:tä, mutta se on luultavasti tehottomampaa).

**Huomautus:** eCarbs eivät rajoitu rasvaisiin / runsasproteiinisiin aterioihin: niistä voi olla apua missä tahansa tilanteessa, jossa jokin nostaa verensokeria, esim. muut lääkkeet kuten kortikosteroidit.

## eCarbs-toiminnon käyttö

Syötä eCarbs avaamalla **Hiilihydraatit**-valintaikkuna (**Hoidot** → **Hiilihydraatit**), syötä hiilihydraattien kokonaismäärä, aseta **Kesto** ja siirrä halutessasi alkua asetuksella **Hiilihydraattien aika** (*alla olevat luvut ovat vain esimerkkejä; sinun on kokeiltava omia arvojasi, jotta saat tilanteisiisi sopivan glukoosivasteen*):

![Syötä hiilihydraatit](../images/eCarbs_Dialog.png)

eCarbs päänäkymässä: **COB**-kentän sulkeissa oleva luku näyttää vielä tulossa olevat hiilihydraatit, ja **COB**-kuvaaja näyttää jokaisen tulevan eCarbs-merkinnän oranssina merkkinä. Jos **COB**-kuvaajaa ei näy, lisää se kuvaajien alla olevalla painikkeella **Lisää kuvaaja** (katso [AAPS:n näkymät](../DailyLifeWithAaps/AapsScreens.md)).

![eCarbs COB-kentässä ja COB-kuvaajassa](../images/eCarbs_Graph.png)

(AapsScreens-carbs-type)=
## Hiilihydraattien tyyppi boluslaskurissa: Leipä, Kakku tai Pizza

[Boluslaskuri](#aaps-screens-bolus-wizard)-näkymässä **Hiilihydraatit**-kentän alla olevilla kolmella painikkeella valitset, kuinka nopeasti ateriasi imeytyy. Valitse yksi ennen kuin vahvistat. Tyypin mukaan **AAPS** ottaa osan syöttämistäsi hiilihydraateista tavallisina hiilihydraatteina ja lisää hitaille, runsaille aterioille myöhemmin [jatkettuja hiilihydraatteja (”eCarbs”)](#Extended-Carbs-extended-carbs-ecarbs). Paina painikkeiden vieressä olevaa **(i)**-kuvaketta, niin näet valitun tyypin tyypillisiä ruokia ja sen, miten tyyppi vaikuttaa hiilihydraatteihisi.

| Tyyppi             | Tyypillisiä ruokia (esimerkkejä sovelluksesta)                                                                                           | Hiilihydraatit nyt, käytetään bolukseen | Lisätyt eCarbs                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- | ----------------------------------------------------------- |
| **Leipä** (oletus) | Leipä, suolaiset leivonnaiset, jogurtti, hedelmät, perunat, riisi, kaurapuuro, kasvikset                                                 | 100 %                                   | Ei tasoitusta                                               |
| **Kakku**          | Taikinanyytit, pasta, hiilihydraatti- ja rasvapitoiset aasialaiset ruoat, makeat leivonnaiset ja hiivaleivonnaiset, murot, hunaja, hillo | 90 %                                    | 20 %, alkaa 60 minuuttia myöhemmin, jaetaan 2 tunnin ajalle |
| **Pizza**          | Lasagne, pizza, hampurilaiset, ranskalaiset perunat, uuniperunat, perunalastut                                                           | 80 %                                    | 35 %, alkaa 60 minuuttia myöhemmin, jaetaan 3 tunnin ajalle |

**Esimerkki**: syötät 100 g ja valitset **Pizza**. Bolus lasketaan 80 g:lle, joka kirjataan nyt. 35 g eCarbs-hiilihydraatteja alkaa tunnin kuluttua ja jaetaan 3 tunnin ajalle.

Hyvä tietää:
* Tämä ei ole pelkkä jako: **Kakku**- ja **Pizza**-tyypeillä kirjattujen hiilihydraattien summa on **enemmän kuin syötit** (110 % ja 115 %). Ylimäärä on vain eCarbs-hiilihydraateissa.
* Bolus kattaa vain nyt kirjatut hiilihydraatit. **AAPS** ei anna etukäteen bolusta eCarbs-hiilihydraateille: loop ottaa ne huomioon, kun ne alkavat, kuten mitkä tahansa muut [eCarbs](#Extended-Carbs-extended-carbs-ecarbs).
* Jos asetat **Hiilihydraattien aika** -ajan, eCarbs alkavat 60 minuuttia sen jälkeen.
* Vahvistusikkuna näyttää eCarbs omalla rivillään, _esim._ ”eCarbs 35 g / 3 h (+60 min)”.
* Grammat pyöristetään alaspäin kokonaislukuihin.
* Prosentit, viiveet ja kestot ovat kiinteitä; niitä ei voi muuttaa asetuksista.
* Valintaa ei muisteta: boluslaskuri avautuu joka kerta valinnalla **Leipä**.

______________________________________________________________________

Yksi tapa käsitellä rasvaa ja proteiinia tällä toiminnolla on kuvattu tässä: [https://adriansloop.blogspot.com/2018/04/page-margin-0.html](https://adriansloop.blogspot.com/2018/04/page-margin-0.html)

______________________________________________________________________

## Suositellut asetukset, esimerkkitilanne ja tärkeitä huomautuksia

Suositeltu asetus on käyttää OpenAPS SMB -algoritmilisäosaa niin, että SMB:t ovat käytössä ja myös asetus *Ota SMB käyttöön COB:n aikana* on päällä.

Esimerkiksi pizzan kanssa voit antaa (osittaisen) boluksen heti *boluslaskurilla* ja syöttää sitten loput hiilihydraatit *Hiilihydraatit*-valintaikkunassa 4–6 tunnin kestolla niin, että ne alkavat 1 tai 2 tunnin kuluttua.

Nopeampaa aloitusta varten *Boluslaskuri* voi lisätä eCarbs puolestasi: valitse **Hiilihydraatit**-kentän alta [hiilihydraattien tyypiksi](#AapsScreens-carbs-type) **Kakku** tai **Pizza** (katso yllä). Määrät ja ajoitus ovat kiinteitä, joten käytä sen sijaan *Hiilihydraatit*-valintaikkunaa, jos haluat muita arvoja.

**Tärkeitä huomautuksia:** Sinun on tietysti kokeiltava, mitkä arvot toimivat sinulla. Voit myös varovasti säätää asetusta *Basaalin enimmäisminuutit SMB:n rajoittamiseen*, jotta algoritmi toimii aggressiivisemmin tai varovaisemmin. Vähähiilihydraattisilla, runsaasti rasvaa/proteiinia sisältävillä aterioilla voi riittää, että käytät pelkkiä eCarbs-hiilihydraatteja ilman käsin annettuja boluksia (katso yllä oleva blogikirjoitus). Kun eCarbs luodaan, samalla luodaan myös Careportal-merkintä, johon kaikki syötteet tallennetaan. Näin syötteitä on helpompi kokeilla ja parantaa.

(extended-bolus-and-why-they-wont-work-in-closed-loop-environment)=
## Jatketut bolukset ja miksi ne eivät toimi closed loop -käytössä

Kuten yllä mainittiin, jatketut bolukset tai yhdistelmäbolukset eivät oikein toimi closed loop -käytössä. [Katso lisätietoja](#why-extended-boluses-won-t-work-in-a-closed-loop-environment) alta

(Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)=
### Jatkettu bolus ja vaihto open loop -tilaan – vain Dana- ja Insight-pumput

Jotkut ovat kuitenkin pyytäneet mahdollisuutta käyttää jatkettua bolusta AAPS:ssä, koska he haluavat hoitaa tiettyjä ruokia totutulla tavalla.

Siksi **AAPS** tarjoaa jatketun boluksen Dana- ja Insight-pumppujen käyttäjille: avaa **Hallinta** ja valitse **Jatkettu bolus**.

**AAPS** varoittaa ensin, että closed loop pysäytetään jatketun boluksen ajaksi. Jatka napauttamalla **OK**:

![Varoitus: jatkettu bolus pysäyttää closed loop -tilan](../images/extended_bolus_stops_loop.png)

Syötä **Insuliini**-määrä ja **Kesto**, napauta sitten alareunan vahvistuspainiketta ja **OK**:

![Jatketun boluksen ikkuna: 2 U 60 minuutin aikana](../images/extended_bolus_dialog.png)

Insight-pumpussa jatkettu bolus *ei ole käytettävissä*, jos käytössä on [TBR-emulointi](#Accu-Chek-Insight-Pump-settings-in-aaps).

Kun jatkettu bolus on käynnissä, loop toimii **Open Loop** -tilassa (päänäkymän profiilipainikkeessa näkyy **Open Loop**, ja verensokeriympyrän ympärillä oleva nuoli muuttuu siniseksi), ja closed loop kytketään automaattisesti takaisin päälle, kun jatkettu bolus päättyy:

![Open Loop -kuvake päänäkymässä jatketun boluksen aikana](../images/extended_bolus_main_screen.png)

**Hallinta**-valikossa näkyy **Peruuta**-painike, jossa on annosnopeus ja kulunut / kokonaisaika (esimerkiksi **Cancel 2.00 U/h 1/60'**). Lopeta jatkettu bolus etuajassa napauttamalla sitä:

![Jatketun boluksen Peruuta-painike Hallinta-valikossa](../images/extended_bolus_running_manage.png)

(why-extended-boluses-won-t-work-in-a-closed-loop-environment)=
### Miksi jatketut bolukset eivät toimi closed loop -käytössä

1. Loop päättää, että nyt annostellaan 1,55 U/h. Algoritmille ei ole merkitystä, annostellaanko tämä jatkettuna boluksena vai tilapäisenä basaalina (TBR). Itse asiassa jotkin pumput käyttävät jatkettua bolusta. Mitä silloin pitäisi tapahtua? Useimmat pumppuajurit pysäyttävät silloin jatketun boluksen -> Sitä ei olisi tarvinnut edes aloittaa.

2. Jos jatkettu bolus olisi syötteenä, mitä mallissa pitäisi tapahtua?

   1. Pitäisikö sitä pitää neutraalina yhdessä basaalitason kanssa ja loopata sen päällä? Silloinhan loopin pitäisi myös pystyä pienentämään bolusta, jos esimerkiksi verensokeri laskee liian matalalle ja kaikki ”neutraali” insuliini otetaan pois?
   2. Pitäisikö jatkettu bolus vain lisätä? Pitäisikö loopin siis vain antaa jatkaa? Jopa pahimmassa hypossa? Tämä ei mielestäni ole kovin hyvä: hypo on ennakoitavissa, mutta sitä ei saa estää?

3. Jatketun boluksen kerryttämä IOB toteutuu 5 minuutin kuluttua seuraavassa ajossa. Sen mukaisesti loop antaisi vähemmän basaalia. Mikään ei siis juuri muutu... paitsi että mahdollisuus estää hypo menetetään.
