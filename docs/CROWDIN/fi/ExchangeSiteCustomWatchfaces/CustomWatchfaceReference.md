# Mukautetun kellotaulun viiteopas

Tämä sivu on tarkoitettu uusien kellotaulujen suunnittelijoille. Sivulla luetellaan kaikki avainsanat ja ominaisuudet, joita voit käyttää, kun haluat luoda tai animoida uuden kellotaulun.

- Custom Watchface V2:n uudet ominaisuudet ja avaimet (Wear apk 3.3.0 tai uudempi) löytyvät [täältä](#cwf-reference-new-v2-features)

## Mukautetun kellotaulun muoto

Custom Watchface on avoin muoto, joka on suunniteltu AAPS:lle. Se liittyy uuteen kellotauluun ”AAPS (Custom)”, joka on saatavilla kellossa.

Kellotaulutiedosto on tavallinen zip-tiedosto, mutta jotta se tunnistetaan kellotaulutiedostoksi, zip-tiedostossa pitää olla seuraavat tiedostot:

- Yksi kuvatiedosto, jonka nimi on CustomWatchface (se voi olla bittikarttatiedosto `CustomWatchface.jpg` tai `CustomWatchface.png` tai vektoritiedosto `CustomWatchface.svg`). Tämä tiedosto on pieni kuvake, jonka avulla kellotaulu valitaan, kun napautat painiketta ”Lataa kellotaulu”. Se on myös kuva, joka näkyy AAPS:n Wear-lisäosassa.
- Yksi tiedosto, jonka nimi on `CustomWatchface.json` (katso alla [JSON-rakenne](#cwf-reference-json-structure)). Tämä toinen tiedosto on päätiedosto. Siinä on kaikki tiedot, joita kellotaulun suunnitteluun tarvitaan. Tämän json-tiedoston pitää olla kelvollinen (tämä on luultavasti hankalin kohta, kun muokkaat tiedostoa käsin tekstieditorilla, koska yksi puuttuva tai ylimääräinen pilkku riittää rikkomaan json-muodon). Tässä JSON-tiedostossa pitää olla myös lohko `"metadata"`, jossa on avain `"name"`, jonka arvo ei ole tyhjä. Tämä on mukautetun kellotaulusi nimi (katso alla [Metatietoasetukset](#cwf-reference-metadata-settings))
- tämän zip-tiedoston pitää olla mahdollisimman pieni (alle noin 500 kt). Jos tämä tiedosto on liian suuri, se estetään eikä sitä lähetetä kelloon.

Zip-tiedostossa voi olla myös joitakin lisäresurssitiedostoja:

- Kiinteät kuvien tiedostonimet, joita käytetään kellotaulun vakionäkymissä (kuten `Background`, `CoverChart`... katso alla [Kiinteiden resurssitiedostojen luettelo](#cwf-reference-list-of-hardcoded-resource-files)). Kaikki nämä tiedostot voivat olla `jpg`-, `png`- tai `svg`-muodossa. mutta useimmille niistä sinun pitää käyttää `png`- tai `svg`-muotoa, jotka tukevat läpinäkyvyyttä (jpg-tiedostot ovat pienempiä kuin png-tiedostot, mutta niissä ei ole läpinäkyvyyttä). Huomaa, että paras laatu pienimmällä koolla saadaan yleensä svg-tiedostoilla (vektorimuoto).
- Lisäresurssitiedostot, joiden nimet voit valita vapaasti. Nämä lisätiedostot voivat olla kuvatiedostoja tai fonttitiedostoja (fonteille hyväksytään `ttf`- ja `otf`-muoto). Huomaa, että näiden lisätiedostojen `filename` (ilman tiedostopäätettä) toimii json-tiedostossa avaimen arvona, jolla määritetään, missä tai milloin näitä tiedostoja käytetään.
  - kuvatiedostoja käytetään usein tekstinäkymien taustana tai dynaamiseen animaatioon (esim. akun varaus 0 %:sta 100 %:iin)
  - fonttitiedostojen avulla voit käyttää kellotaulussasi omia fontteja

(cwf-reference-json-structure)=

## JSON-rakenne

JSON-tiedostoja voi muokata Notepad- (tai notepad++-) tekstieditorilla (käytä mieluummin notepad++:aa, joka tunnistaa JSONin ja käyttää värimuotoilua)

- se sisältää merkkijonoavaimia `"string_key":` ja avainten arvoja, jotka voivat olla merkkijonoja, kuten `"key value"`, kokonaislukuja, totuusarvoja, kuten `true` tai `false`, tai tietolohkoja.
- arvot erotetaan toisistaan pilkulla `,`
- Tietolohko alkaa merkillä `{`  ja päättyy merkkiin `}`
- json-tiedosto on yksi kokonainen lohko, joten se alkaa merkillä  `{`  ja päättyy merkkiin `}`. Tiedoston sisällä kaikki sisäkkäiset lohkot liittyvät avaimeen `"key"`, jonka pitää olla lohkossa yksilöllinen
- Jotta json-tiedostoa on helpompi lukea, se yleensä sisennetään (jokainen uusi avain on omalla rivillään, ja jokainen uusi lohko siirretään oikealle 4 välilyönnin verran)

(cwf-reference-metadata-settings)=

### Metatietoasetukset

Tämä lohko on json-tiedoston ensimmäinen lohko, ja se on pakollinen. Siinä ovat kaikki tähän kellotauluun liittyvät tiedot, kuten nimi, tekijä, luonti- tai päivityspäivä, tekijän versio tai lisäosan versio.

Alla on esimerkki metatietolohkosta:

```text
"metadata": {
    "name": "Default Watchface",
    "author": "myName",
    "created_at": "07\/10\/2023",
    "author_version": "1.0",
    "cwf_version": "1.0",
    "comment": "Default watchface, you can click on EXPORT WATCHFACE button to generate a template"
},
```

Huomaa, että päivämäärässä käytetty `/` on erikoismerkki. Jotta json-tiedosto lukee sen oikein, sen eteen pitää laittaa ”escape”-merkki `\`

Joissakin json-tiedostoissa voi olla lisäavain `"filename"`. Tämä avain luodaan tai päivitetään automaattisesti, kun mukautettu kellotaulu ladataan AAPS:ään (sen avulla käyttäjälle näytetään zip-tiedoston nimi exports-kansiossa). Voit siis poistaa tämän avaimen metatietolohkosta.

(cwf-reference-general-parameter-settings)=

### Yleiset parametrit

Metatietolohkon jälkeen asetat joitakin yleisiä parametreja (katso alla [Yleisten parametrien luettelo](#cwf-reference-list-of-general-parameters)). Niillä voit asettaa kuvaajan värit (hiilihydraatit, bolus, verensokeriarvot...) sekä oletusvärit arvoille tavoitealueella, hyper tai hypo (verensokeriarvon ja nuolten oletusvärit)

Alla on esimerkki yleisistä parametreista

```text
"highColor": "#FFFF00",
"midColor": "#00FF00",
"lowColor": "#FF0000",
"lowBatColor": "#E53935",
"carbColor": "#FB8C00",
"basalBackgroundColor": "#0000FF",
"basalCenterColor": "#64B5F6",
"gridColor": "#FFFFFF",
"pointSize": 2,
"enableSecond": true,
```
(cwf-reference-imageview-settings)=

### ImageView-asetukset

Mukautettua kuvaa voi muokata käyttämällä oikeaa tiedostonimeä, joka liittyy kuhunkin mukautetun kellotaulun asettelun ImageView-näkymään. Json-lohkossa määritetään silloin vain sijainti, koko, onko näkymä näkyvissä vai ei, ja haluttaessa väri:

Alla on esimerkki Image-lohkosta second_hand-näkymälle (tässä tapauksessa zip-tiedostossa ei ole kuvaa, joten käytetään sekuntiviisarin oletuskuvaa, mutta omalla värillä).

```text
"second_hand": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "visibility": "visible",
    "color": "#BC906A"
}
```
Jos haluat värittää second_hand-näkymän verensokerin oletusvärillä (lowRange, midRange tai highRange), muuta vain viimeinen rivi avaimen arvoon `bgColor`

```json
    "color": "bgColor"
```

(cwf-reference-textview-settings)=

### TextView-asetukset

TextView-näkymässä on enemmän parametreja kuin ImageView-näkymässä: voit säätää kiertoa (kokonaisluku asteina), tekstin kokoa (kokonaisluku pikseleinä), tasausta (gravity: onko tekstiarvo keskitetty (oletusarvo) vai tasattu vasemmalle tai oikealle), asettaa fontin, fontStyle- ja fontColor-arvot sekä TextView-näkymän taustan värin

```text
"basalRate": {
    "width": 91,
    "height": 32,
    "topmargin": 133,
    "leftmargin": 249,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#BDBDBD"
},
```
Huomaa, että jos et halua käyttää jotakin näkymää kellotaulussasi, aseta avaimen `"visibility"` arvoksi `"gone"`, mutta aseta myös koko ja sijainti näkyvän alueen ulkopuolelle näin:

```text
"second": {
    "width": 0,
    "height": 0,
    "topmargin": 0,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "gone",
    "textsize": 46,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#BDBDBD"
},
```
Jos koko ja sijainti ovat näkyvällä alueella, piilotettu arvo voi ”välähtää” näkyviin, kun kellotaulu päivittyy.

Jos haluat mukauttaa tekstinäkymän taustakuvaa, voit käyttää avainta `"background":` ja antaa avaimen arvoksi zip-tiedostoon sisältyvän kuvan tiedostonimen. Voit myös vain vaihtaa taustan värin avaimella `"color:"`.

```json
"background": "fileName"
```

Lisäksi on 4 erityistä tekstinäkymää (nimet freetext1–freetext4), joilla on erityinen parametri `"textvalue":`. Sillä voit asettaa esimerkiksi otsikon

(cwf-reference-chartview-settings)=

### ChartView-asetukset

Kuvaajanäkymä on hyvin erityinen näkymä, jolla voi olla samoja parametreja kuin ImageView- tai TextView-näkymällä...

Tämän näkymän perusasetukset ovat hyvin yksinkertaiset:

```text
"chart": {
    "width": 400,
    "height": 170,
    "topmargin": 230,
    "leftmargin": 0,
    "visibility": "visible"
},
```
Kuvaajanäkymään voit lisätä 2 lisäparametria: taustavärin (oletus on läpinäkyvä) avaimella `"color"` tai taustakuvan avaimella `"background"`.

(cwf-reference-how-to-build-watchface)=

## Ensimmäisen kellotaulun rakentaminen ja suunnittelu

### Tarvittavat työkalut

- Tekstieditori: suosittelen NotePad++:aa (tai vastaavaa). Se on yksinkertainen tekstieditori, mutta sen etu on, että teksti näkyy muotoiltuna värikoodein, joten virheet on helpompi löytää. mikä tahansa yksinkertainen tekstieditori käy. Koska tarkoitus on muokata json-tietoja.
- Kuvankäsittelyohjelma (bittikartta ja/tai vektori)
  - Jos käytät bittikarttaa
    - Kuvankäsittelyohjelman pitää tukea läpinäkyvyyttä (tarvitaan kaikissa kuvissa taustan päällä) ja png-muotoa (jos käytät bittikarttakuvia)
    - Taustakuva voi olla jpg-muodossa (pienempi kuin png)
    - Kuvankäsittelyohjelmalla pitää pystyä mittaamaan graafisten kohteiden (voi olla yksinkertainen neliö) mitat pikseleinä (ylä, vasen, leveys, korkeus)
    - Kuvankäsittelyohjelman pitää näyttää värit RRGGBB-koodina heksadesimaalimuodossa
    - Kuvankäsittelyohjelman pitää pystyä muuttamaan kuvan kooksi 400 px x 400 px (on hyvin tärkeää käyttää tätä tarkkuutta)
  - Jos käytät vektoria
    - Vektorikuva pitää viedä svg-muodossa

### Pohjan hakeminen, jotta et aloita tyhjästä

Kun suunnittelet ensimmäistä kellotauluasi, on parasta aloittaa oletuskellotaulusta (näin saat varmasti uusimman version, jossa kaikki käytettävissä olevat näkymät ovat oikeassa järjestyksessä)

- Saat zip-tiedoston napauttamalla Wear-lisäosassa painiketta ”Vie pohja”. Zip-tiedosto tallentuu kansioon AAPS/exports
- Huomaa, että kellon pitää olla yhdistetty AAPS:ään, jotta näet mukautetun kellotaulun painikkeet (kello tarvitaan joka tapauksessa mukautetun kellotaulun tarkistamiseen, testaamiseen ja hienosäätöön)

Oletuskellotaulu on hyvin yksinkertainen, ja zip-tiedostossa on vain 2 tiedostoa:

- CustomWatchface.png (oletuskellotaulun kuva kellotaulun valintaa varten)
- CustomWatchface.json

### Tiedostojen järjestäminen tietokoneella

Helpoin tapa työskennellä on yhdistää puhelin tietokoneeseen ja käyttää kahta tiettyä kansiota:

- yksi resurssienhallinta auki kansiossa, jossa ovat kaikki tiedostot (json, bittikarttakuvat, vektorikuvat, fontit) ja niiden lisäksi CustomWatchface.zip-tiedosto
- toinen resurssienhallinta (tai sopivasti avattu kansiopuu), jossa on auki kansio Puhelin/AAPS/exports

Näin työskentely on hyvin helppoa: aina kun muokkaat json-tiedostoa tekstieditorilla tai kuvaa kuvankäsittelyohjelmalla (bittikartta tai vektori), sinun pitää vain:

1. tallentaa muutokset kussakin sovelluksessa
2. vetää ja pudottaa kaikki tiedostot CustomWatchface.zip-tiedostoon
3. vetää ja pudottaa CustomWatchface.zip puhelimen kansioon AAPS/exports
4. lähettää CustomWatchface kelloon ja tarkistaa tulos

### Kellotaulun mukauttamisen aloittaminen

Ensimmäiseksi sinun pitää määrittää kellotaulun nimi (tarvitaan, jotta se on helppo valita testausta varten) ja alkaa muokata metatietoavaimia json-tiedoston alussa

Sitten sinun pitää päättää, mitä tietoja haluat näyttää, eli mitkä näkymät ovat näkyvissä ja mitkä piilossa.

- näytätkö sekunnit vai et?
- haluatko suunnitella analogisen kellon vai digitaalisen kellon (tai molemmat...)

Nyt voit alkaa muokata json-tiedostoa: aseta kunkin näkymän avaimen `"visibility":` arvoksi `"visible"` tai `"gone"` (sen mukaan, haluatko pitää näkymän vai et)

Voit myös alkaa säätää ylä- ja vasemman reunuksen sekä leveyden ja korkeuden arvoja suunnilleen, jotta saat kellotaulun järjestettyä (näitä arvoja hienosäädetään myöhemmin kuvankäsittelyohjelmalla)

Huom.: kaikki suunnitellaan **400 px x 400 px -kokoisen suorakulmion** sisällä. Kaikki sijoitetaan siis absoluuttisilla koordinaateilla tämän koon sisälle.

Kun suunnittelet ensimmäistä kellotauluasi, sinun pitää tietää, että kaikki on järjestetty kerroksiin takimmaisesta päällimmäiseen. Siksi jokainen näkymä (ImageView tai TextView) voi peittää jotain, mikä on sen takana...



![CustomWatchface-kerrokset](../images/CustomWatchface_1.jpg)



Json-tiedostossa kaikki näkymät on järjestetty takimmaisesta päällimmäiseen (tämä auttaa muistamaan, mikä on minkäkin takana...)

Kun suunnittelet tai muokkaat ensimmäistä mukautettua kellotauluasi, aloita yksinkertaisista asioista: muuta joidenkin näkymien näkyvyyttä, lisää oma taustakuva muuttamatta json-tiedostoa...

### Värien hallinta

Json-tiedostossa on useita avaimia värien määrittämiseen: `"color"` ja `"fontColor"` näkymille, mutta myös `"highColor"`, `"midColor"`, `"lowColor"`, ... (katso [Yleisten parametrien luettelo](#cwf-reference-list-of-general-parameters))

Värit määritetään tekstikentällä, joka alkaa merkillä `#`, ja sen perässä ovat RRGGBB-arvot (punainen, vihreä, sininen) heksadesimaalimuodossa:

- `"#FFFFFF"` on valkoinen, `"#000000"` on musta, `"#FF0000"` on punainen...

Voit myös lisätä 2 arvoa alfakanavalle ja määrittää läpinäkyvyyden tason (AARRGGBB):

- `"#00000000"` on täysin läpinäkyvä ja `"#FF000000"` täysin peittävä ( `"#FF000000"` on siis sama kuin  `"#000000"`)

Voit myös käyttää erityistä avaimen arvoa `"bgColor"`, jolloin käytetään automaattisesti yleisissä parametreissa määritettyjä värejä `"highColor"`, `"midColor"` ja `"lowColor"` verensokeriarvon mukaan:

- `"fontColor": "bgColor",` asettaa näkymän fontin värin automaattisesti verensokeriarvon mukaan
- Huomaa, että näkymät `sgv` (verensokeriarvo) ja `direction` (trendinuoli) käyttävät automaattisesti yleisissä parametreissa asetettuja verensokerin värejä (jos haluat näille 2 näkymälle eri värit, sinun pitää käyttää edistynyttä [dynData](#cwf-reference-dyndata-feature)-ominaisuutta yhden askeleen värillä...)

Lisätietoja ImageView-näkymistä ja avaimesta `"color":` on alla omassa luvussaan [Kuvan värin muokkaaminen](#cwf-reference-tune-image-color).

### Kiinteiden kuvien lisääminen

helpoin tapa aloittaa kellotaulun muokkaaminen on lisätä zip-tiedostoon kuvia, joilla on tietyt nimet (katso [Kiinteiden resurssitiedostojen luettelo](#cwf-reference-list-of-hardcoded-resource-files))

- Kuvan pitää olla `.jpg`-, `.png`- tai `.svg`-muodossa. mutta ole varovainen: jpg ei tue läpinäkyvyyttä, joten sitä pitää käyttää vain taustakerroksessa. Kaikissa välikerroksissa (cover_chart, cover_plate, hands) käytä joko `.png`- tai `.svg`-kuvaa

- Jos sinulla on vektorikuvien muokkausohjelma (esimerkiksi Illustrator), käytä mieluummin tätä muotoa. Se tuottaa pieniä tekstitiedostoja, joiden tiedostopääte on `.svg`, ja paras laatu.
- Käytä tarkalleen oikeaa tiedostonimeä (myös isot ja pienet kirjaimet)

Jos haluat oman taustakuvan, lisää vain zip-tiedostoon tiedosto nimeltä `Background.jpg` (muuta ei tarvitse muuttaa). Lähetä zip-tiedosto kelloon ja tarkista tulos!

Jos haluat mukauttaa analogisen kellon näkymiä hour_hand, minute_hand tai second_hand, lisää vain tiedostot `HourHand.png` (tai `HourHand.svg`), `MinuteHand.png` ja `SecondHand.png`.

- nämä kuvat kiertyvät automaattisesti kuvan keskipisteen ympäri, joten kuvien pitää näyttää aikaa 00:00:00 (ja ”koko ruudun” analogiselle kellolle käytä kokoa 400 x 400 px sijainnilla ylhäältä 0 ja vasemmalta 0)

Huomaat myös [Kiinteiden resurssitiedostojen luettelosta](#cwf-reference-list-of-hardcoded-resource-files), että jokaiselle kuvanäkymälle on kaksi kiinteää lisätiedostonimeä `High` ja `Low` (voit esimerkiksi lisätä zip-tiedostoon muut kuvat nimillä `BackgroundHigh.jpg` ja `BackgroundLow.jpg`). silloin kuva vaihtuu automaattisesti verensokeritasosi mukaan (tavoitealueella, hyper tai hypo). Katso esimerkkinä AIMICO-kellotaulu.

(cwf-reference-tune-image-color)=

### Kuvan värin muokkaaminen

Avaimella `"color"` voi muokata kuvan oletusväriä:

- taustanäkymässä se asettaa taustan värin (oletus musta)
- cover_plate-näkymässä (yksinkertainen numerotaulu) tai viisareissa se vaihtaa oletuskuvan (valkoinen) annettuun väriin (myös `"bgColor"`)

Kun käytät avainta `"color"` bittikarttakuvaan (`.jpg` tai `.png`), väri vaikuttaa kiinnostavasti värikylläisyyteen. Tunnistat siis edelleen bittikarttakuvasi.

Lopuksi: `.svg`-kuvatiedostoon avaimella `"color"` ei ole vaikutusta. Vektoritiedostojen väri on kiinteä osa kuvaa. Jos haluat vaihtaa värejä, sinun pitää lisätä useita `svg`-tiedostoja ja vaihtaa niitä edistyneellä [dynData](#cwf-reference-dyndata-feature)-ominaisuudella

### Lisäfonttien käyttäminen TextView-näkymissä

Wear apk:ssa on jo valmiina useita oletusfontteja (katso fonttiavaimet luvusta [Avainten arvot](#cwf-reference-key-values)). Jos kuitenkin haluat käyttää lisäfontteja, joita ei ole oletuksena, voit lisätä lisäfontteja zip-tiedostoon:

- hyväksytyt 2 fonttimuotoa ovat `.ttf`- ja `.otf`-tiedostot
- jos lisäät zip-tiedostoon oman fontin, esimerkiksi tiedoston `myCustomFont.ttf`, sinun pitää käyttää TextView-näkymän json-tiedostossa sen tiedostonimeä:

```
"font": "myCustomFont",
```

Muista, että jotkin fontit voivat olla suuria tiedostoja (ja zip-tiedoston koolla on yläraja). Jos käytät vain hyvin vähän merkkejä (numerot, `.`, `,`), voit poistaa käyttämättömät merkit ilmaisilla työkaluilla (esimerkiksi [täällä](https://products.aspose.app/font/generator/ttf-to-ttf)) ja pienentää näin fontin kokoa.

(cwf-reference-advanced-features)=

## Lisäominaisuudet

(cwf-reference-preference-feature)=

### Asetusominaisuus

CustomWatchface voi muuttaa joitakin kellon asetuksia automaattisesti, jotta kellotaulu näkyy oikein (jos käyttäjä on antanut luvan Wear-asetuksissa).

Tätä ominaisuutta pitää kuitenkin käyttää varoen. Asetukset ovat yhteisiä kaikkien muiden kellotaulujen kanssa. Tässä ominaisuudessa pitää siis noudattaa muutamia sääntöjä:

- älä koskaan aseta asetuksia, jotka koskevat piilotettuja näkymiä
- yritä pitää mahdollisimman monta näkymää näkyvissä
- voit hyvin tehdä joistakin näkymistä tavallista leveämpiä:
  - TBR voidaan näyttää prosentteina (kapea) mutta myös absoluuttisina arvoina (paljon leveämpi)
  - delta tai keskimääräinen delta yksityiskohtaisine tietoineen voi olla leveä
  - sama koskee iob2:ta: tässä näkymässä voi olla IOB yhteensä, mutta jos yksityiskohtainen IOB on valittu, teksti voi olla hyvin pitkä

Jos tarvitset silti hyvin erityisiä asetuksia, jotta näyttö on oikein (alla olevassa esimerkissä, jos yksityiskohtaiselle IOB:lle ei ole tarpeeksi tilaa, voit ”pakottaa” kellosi tämän parametrin arvoksi `false`), voit lisätä metatietolohkoon asetusrajoituksen tähän tapaan

```text
"metadata": {
    "name": "Default Watchface",
    "author": "myName",
    "created_at": "07\/10\/2023",
    "author_version": "1.0",
    "cwf_version": "1.0",
    "comment": "Default watchface, you can click on EXPORT WATCHFACE button to generate a template",
    "key_show_detailed_iob": false
},
```

Jos käyttäjä sallii mukautetun kellotaulun muuttaa kellon parametreja (asetus Wear-lisäosassa), asetus ”Näytä yksityiskohtainen IOB” asetetaan pois käytöstä ja lukitaan pois käytöstä (tätä parametria ei voi muuttaa, ennen kuin lupa poistetaan Wear-lisäosan asetuksista tai valitaan toinen kellotaulu)

- Huomaa, että kun käyttäjä valitsee kellotaulun, hän näkee valinnan aikana ”pakollisten parametrien” määrän

Alla olevassa esimerkissä Gota-kellotaululla on yksi pakollinen parametri. Jos lupaa ei ole annettu, luku näkyy valkoisena. Jos lupa on annettu, tämä parametri asetetaan ja lukitaan kellossa (silloin luku on oranssi)

![Pakolliset parametrit](../images/CustomWatchface_2.jpg)



(cwf-reference-twinview-feature)=

### TwinView-ominaisuus

Kaksosnäkymät (twin views) ovat helppo tapa säätää näkymän sijaintia sen mukaan, mitkä näkymät ovat näkyvissä. Tämä ei ole yhtä tehokas kuin kokonaan LinearLayoutista tehty asettelu, mutta se toimii monissa tavallisissa tapauksissa.

Alla olevassa esimerkissä näet AAPS (Cockpit) -kellotaulun, jossa kaikki näkymät ovat asetuksissa näkyvissä, ja saman kellotaulun, jossa ”Näytä laitteiston akku” ja ”Näytä keskimääräinen delta” ovat pois käytöstä

![Kaksosnäkymät](../images/CustomWatchface_3.jpg)

Näet, että kun toinen kaksosnäkymistä on piilossa, toista siirretään niin, että se on keskellä

tässä esimerkissä näet, että lohkoon `"uploader_battery"` on lisätty avain `"twinView":`, joka määrittää näkymän `"rig_battery"`, ja lohkossa `"rig_battery"` avain `"twinView":` määrittää kaksoseksi näkymän `"uploader_battery"`. Sitten lisäavain `"leftOffsetTwinHidden":` määrittää, montako pikseliä näkymää siirretään, kun sen kaksonen on piilossa.

Tämän luvun laskemiseksi näet, että kaksosnäkymien leftMargin-arvojen ero on 50 pikseliä. Jotta näkymä pysyy keskellä, siirtymä on puolet tästä jompaankumpaan suuntaan.

Jos kaksosnäkymät ovat pystysuunnassa, sinun pitää käyttää avainta `"topOffsetTwinHidden":`

```text
"uploader_battery": {
    "width": 49,
    "height": 30,
    "topmargin": 354,
    "leftmargin": 150,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "roboto_condensed_bold",
    "fontStyle": "bold",
    "fontColor": "#FFFFFF",
    "twinView": "rig_battery",
    "leftOffsetTwinHidden": 25
},
"rig_battery": {
    "width": 49,
    "height": 30,
    "topmargin": 354,
    "leftmargin": 200,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 23,
    "gravity": "center",
    "font": "roboto_condensed_bold",
    "fontStyle": "bold",
    "fontColor": "#FFFFFF",
    "twinView": "uploader_battery",
    "leftOffsetTwinHidden": -25
},
```
(cwf-reference-dyndata-feature)=

### DynData-ominaisuus

DynData on tehokkain ominaisuus, jos haluat lisätä kellotauluusi animaatiota joidenkin sisäisten arvojen mukaan (kuten verensokeriarvo, verensokeritaso, delta, akun varaus prosentteina... katso käytettävissä olevien tietojen luettelo [täällä](#cwf-reference-dyndata-key-values))

Käytän tämän ominaisuuden esimerkkinä AAPS (SteamPunk) -kellotaulua:

![CustomWatchface_4](../images/CustomWatchface_4.png)

Tässä kellotaulussa pitää hallita oikealla olevan [verensokeriarvon kiertoa](#cwf-reference-background-management) (30 asteesta 330 asteeseen), [avg_delta-arvon dynaamista aluetta](#cwf-reference-avg-delta-management) (asteikko 5 mg/dL, 10 mg/dL tai 20 mg/dL arvon mukaan), [osoittimen kiertoa](#cwf-reference-dynamic-rotation-management), joka pitää tahdistaa asteikkoon, sekä näkymien eri kerroksia...

Jotta voit hallita tätä kellotaulua, alla ovat kaikki zip-tiedostoon sisältyvät kuvat:

Huom.: jotta läpinäkyvyys näkyy, kaikki nämä kuvat ovat keltaisella taustalla ja punaisen neliön ympäröiminä

![Steampunk-kuvat](../images/CustomWatchface_5.jpg)

- Ensimmäisellä rivillä Background.jpg ja CoverPlate.png yhdistetään automaattisesti niihin kuuluviin näkymiin (näkymien oletustiedostonimet), ja steampunk_pointer.png-tiedostoa hallitaan dynDatalla
- Toisella rivillä näet avg_delta-arvon dynaamisen alueen 3 asteikkoa, joita myös hallitaan dynDatalla
- Kolmannella rivillä chartBackground.jpg linkitetään käsin kuvaajanäkymään, ja HourHand.png- ja MinuteHand.png-tiedostot yhdistetään automaattisesti niihin kuuluviin näkymiin

(cwf-reference-background-management)=

#### Taustan hallinta

Ensinnäkin verensokeriarvon kuvalle ei ole vaihtoehtoja: se voi olla vain taustakerroksessa (muuten se olisi kuvaajanäkymän edessä, eikä kuvaaja näkyisi!). Meidän pitää siis yhdistää verensokeriarvo taustaan ja sitten kiertää taustakuvaa verensokeriarvon mukaan.

Lohkoon `"background"` lisätään 2 erityistä avainta tätä kiertoa varten:

```text
"background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "dynData": "rotateSgv",
    "rotationOffset": true,
    "visibility": "visible"
},
```
Avain `"dynData":` määrittää, mitä lohkoa käytetään animaation määrittämiseen (arvo, alue, muunnos...). Tässä lohkon nimi on ”rotateSgv” (valitse selkeä nimi, kun käytät tätä ominaisuutta),

`"rotationOffset": true,` määrittää, että arvon mukainen animaatio on kierto. (muut käytettävissä olevat avaimet ovat `"leftOffset"` ja `"topOffset"`, jos haluat tehdä liukusäätimen)

Siirrytään nyt tiedoston loppuun, viimeisen näkymän jälkeen:

```text
"second_hand": {
    "width": 120,
    "height": 120,
    "topmargin": 140,
    "leftmargin": 140,
    "visibility": "gone"
},
"dynData": {
    "rotateSgv": {
        "valueKey": "sgv",
        "minData": 30,
        "maxData": 330
    },
```
Näet, että viimeisen näkymän (`"second_hand"`) jälkeen lisättiin uusi lohko `"dynData": { ... }`, jossa ovat kaikki animaatiot:

Näkymässä `"background"` määritetyn lohkon nimi oli `"rotateSgv"`. Se on ensimmäinen lohko, jonka löydät lohkosta `"dynData"`!

Tämä lohko on yksinkertainen: siinä on ensin avain `"valueKey":`, jolla määritetään, mitä arvoa käytetään. tässä tapauksessa `"sgv"` on ”keyValue”, joka tarkoittaa verensokeriarvoa (huomaa, että useimmiten keyValue-arvolla on sama nimi kuin näkymällä, joka näyttää tämän tiedon).

Verensokeriarvon oletusarvoinen min data on 39 mg/dL ja max data 400 mg/dL (katso alla [DynData-avainten arvot](#cwf-reference-dyndata-key-values), jossa ovat kaikki käytettävissä olevat keyValue-arvot ja niiden min/max data -arvot).

Lohkossa `"rotateSgv"` kahdella lisäavaimella (`"minData":` ja `"maxData":`) asetetaan pienin ja suurin arvo: 30 ja 330. Näillä min- ja max-arvoilla voimme käyttää tiedon arvoa suoraan (ilman muunnosta) taustan kiertämiseen asteina. Tässä tilanteessa kaikki yli 330 mg/dL:n verensokeriarvot rajataan arvoon 330, joka on kuvan yläraja.

#### Kuvaajan hallinta

Kuvaajan oletustausta on läpinäkyvä. Jotta taustakuvan verensokeriasteikko peittyy, kuvaajaan pitää lisätä oma taustakuva (tässä kuvassa ovat Steampunk-kellotaulun yleiset varjot). Linkki chartBackground.jpg-tiedostoon tehdään avaimella `"background":`

Näkymän koko ja sijainti pitää tietenkin asettaa pikselin tarkkuudella!

```text
"chart": {
    "width": 216,
    "height": 107,
    "topmargin": 280,
    "leftmargin": 80,
    "visibility": "visible",
    "background": "chartBackground"
},
```
(cwf-reference-avg-delta-management)=

#### Keskimääräisen deltan hallinta

Keskimääräisen deltan dynaamisen alueen hallintaan käytämme neljää freetext-näkymää. freetext1 hallitsee kuvan asteikkoa, ja freetext2–freetext4 hallitsevat osoittimen kiertoa asteikon mukaan.

**freetext1**

Kuten aiemmin kerrottiin, freetext-näkymät ovat kuvaajan ja taustan edessä. Siksi kuviin on tehty läpinäkyvä alue, jotta nämä kuvat näkyvät (kuvan oikea reuna ja alareuna)

Huomaa, että näistä kuvista poistettua alaosaa on käytetty kuvaajan taustana, jotta kokonaisuus sopii täydellisesti yhteen.

```text
"freetext1": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDeltaBackground"
},
```
Tässä näkymässä lisätään linkki toiseen `"dynData"`-lohkoon, jonka nimi on `avgDeltaBackground`. Tämä lohko hallitsee avgDelta-asteikkoa avgDelta-arvon mukaan.

```text
"avgDeltaBackground": {
    "valueKey": "avg_delta",
    "minData": -20,
    "maxData": 20,
    "invalidImage": "steampunk_gauge_mgdl_5",
    "image1": "steampunk_gauge_mgdl_20",
    "image2": "steampunk_gauge_mgdl_20",
    "image3": "steampunk_gauge_mgdl_10",
    "image4": "steampunk_gauge_mgdl_5",
    "image5": "steampunk_gauge_mgdl_5",
    "image6": "steampunk_gauge_mgdl_10",
    "image7": "steampunk_gauge_mgdl_20",
    "image8": "steampunk_gauge_mgdl_20"
},
```
- `"valueKey":` linkittää arvoon `"avg_delta"`
- min- ja max-arvot rajaavat myös alueen suurimpaan arvoon, joka tässä kellotaulussa on käytettävissä (-20 mg/dL:stä 20 mg/dL:iin). mmol/L-yksiköiden käyttäjät: muista, että AAPS:ssä kaikki sisäiset arvot ovat aina mg/dL-yksiköissä.

Seuraavaksi katsotaan, miten dynaamista taustakuvaa hallitaan arvon mukaan.

`"invalidImage":` on avain, jolla määritetään kuva, joka näytetään, kun tieto on virheellinen (tai puuttuu). Tässä linkitetään zip-tiedostoon sisältyvään lisäkuvaan, jossa on 5 mg/dL:n asteikko

Sitten käytämme sarjaa kuvia alkaen kuvasta `"image1":` kuvaan `"image8":` asti. Annettujen kuvien määrä määrittää askelten määrän arvojen `minData` ja `maxData` välillä.

- `image1` määrittää kuvan, joka näytetään, kun avg_delta on yhtä suuri tai lähellä arvoa `minData`, ja suurimmalla numerolla oleva kuva (tässä `image8`) määrittää kuvan, joka näytetään, kun avg_delta on yhtä suuri tai lähellä arvoa `maxData`
- välillä -20 mg/dL ja 20 mg/dL koko alue on 40 mg/dL. Kun se jaetaan 8:lla (annettujen kuvien määrä), saadaan 8 askelta, kukin 5 mg/dL
- Nyt voimme yhdistää taustakuvat avg_delta-arvoon alkaen pienimmistä arvoista: välillä -20 ja -15 sekä välillä -15 ja -10 käytämme asteikkona kuvaa  `steampunk_gauge_mgdl_20`, sitten välillä -10 ja -5 kuvaa `steampunk_gauge_mgdl_10` ja niin edelleen aina väliin +15 ja +20 asti, jossa käytämme taas taustakuvaa `steampunk_gauge_mgdl_20`

(cwf-reference-dynamic-rotation-management)=

**freetext2–freetext4**

Näissä näkymissä yhdistämme dynaamiset kuvat ja aiemmin selitetyn kierto-ominaisuuden:

```text
"freetext2": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta5",
    "rotationOffset": true
},
"freetext3": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta10",
    "rotationOffset": true
},
"freetext4": {
    "width": 276,
    "height": 276,
    "topmargin": 64,
    "leftmargin": 64,
    "rotation": 0,
    "visibility": "visible",
    "dynData": "avgDelta20",
    "rotationOffset": true
},
```
Tässä jokainen näkymä on tarkoitettu tietylle asteikolle (eli se on linkitetty omaan dynData-lohkoonsa). Huomaat myös, että avain `"rotationOffset":` on käytössä näissä 3 näkymässä. Katsotaan nyt ensimmäistä dynData-lohkoa:

```text
"avgDelta5": {
    "valueKey": "avg_delta",
    "minData": -20,
    "maxData": 20,
    "rotationOffset": {
        "minValue": -120,
        "maxValue": 120
    },
    "invalidImage": "null",
    "image1": "null",
    "image2": "null",
    "image3": "null",
    "image4": "steampunk_pointer",
    "image5": "steampunk_pointer",
    "image6": "null",
    "image7": "null",
    "image8": "null"
},
```
Vaikka dynaamista aluetta käytetään tässä vain avg_delta-tiedon välillä -5 ja +5, on tärkeää pitää koko alue -20, +20 mg/dL, jotta osoitin pysyy tahdissa taustan kanssa, kun asteikko vaihtuu. Siksi pidämme saman koko alueen kuin lohkossa `avgDeltaBackground`  ja saman askelmäärän (8 kuvaa).

Huomaa, että sekä `"invalidImage"` että useat `"imagexx"`-avaimet saavat avaimen arvon `"null"` (se voi olla mikä tahansa merkkijono, jota ei ole tiedostonimenä zip-tiedostossa). Kun tiedostonimeä ei löydy, näkymän taustakuva on läpinäkyvä. Asetus varmistaa siis, että osoitin näkyy vain askelissa 4 ja 5 (keskimääräinen delta välillä -5 mg/dL ja +5 mg/dL) eikä näy tämän alueen ulkopuolella.

Nyt näemme uuden lohkon `"rotationOffset":`, jonka sisällä on kaksi avainta `"minValue":` ja `"maxValue":`. Näillä arvoilla tehdään muunnos sisäisen tiedon (mg/dL) ja halutun kiertokulman välillä.

- Steampunk-kellotaulu on suunniteltu niin, että osoittimen kierto on enintään -30 asteesta 30 asteeseen. Asteikon mukaan (tässä -5 mg/dL:stä 5 mg/dL:iin) haluamme siis näille arvoille 30 astetta. Koska `minData` ja `maxData` ovat 4 kertaa suurempia, vastaavat minValue- ja maxValue-arvot ovat 4 * 30 astetta eli -120 ja +120 astetta. Mutta kaikilla kierroilla, jotka ovat yli tai alle +-30 astetta, osoitin on piilossa (kuvaa ei näy), ja osoitin näkyy vain arvoilla -5 ja +5 mg/dL välillä... Juuri niin kuin tässä halutaan.

Muut dynData-lohkot määritetään samalla tavalla arvoille `"avgDelta10"` ja `"avgDelta20"`

#### loop-näkymä

Steampunk-kellotaulussa loopin vihreät ja punaiset nuolet (tilaa varten) ovat poissa käytöstä. Tätäkin hallitaan erillisellä dynData-lohkolla, joka liittyy loop-näkymään.

```text
    "loopArrows": {
        "invalidImage": "greyArrows",
        "image1": "greenArrows",
        "image2": "redArrows"
    }
```
Koska tätä lohkoa kutsuu vain loop-näkymä ja tämän näkymän oletustieto on loopin tieto, avain `"valueKey":` on valinnainen.

Loopin oletusarvot `minData` ja `maxData` ovat 0 min ja 28 min. Kahdella kuvalla kaikki alle 14 min arvot näytetään taustalla `image1` ja kaikki yli 14 min arvot kuvalla `image2`. 14 min on juuri se raja, jossa vihreä nuoli vaihtuu punaiseksi.

Tässä esimerkissä tiedostoja `greyArrows`, `greenArrows` ja `redArrows` ei ole zip-tiedostossa, joten nämä nuolet yksinkertaisesti poistuvat (näkymättömät). Voit kuitenkin käyttää tätä lohkoa sellaisenaan, jos haluat muokata tilanuolia omilla taustakuvilla.

#### rig_battery- ja uploader_battery-näkymät

dynData-ominaisuuden esittelyn lopuksi katsotaan akun varauksen hallintaa. Ajatuksena on muuttaa tekstin väriä akun varauksen mukaan (0–100 %)

```text
"uploader_battery": {
    "width": 60,
    "height": 28,
    "topmargin": 100,
    "leftmargin": 170,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 20,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#00000000",
    "dynData": "batteryIcons",
    "twinView": "rig_battery",
    "topOffsetTwinHidden": -13
},
"rig_battery": {
    "width": 60,
    "height": 28,
    "topmargin": 74,
    "leftmargin": 170,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 20,
    "gravity": "center",
    "font": "default",
    "fontStyle": "bold",
    "fontColor": "#00000000",
    "dynData": "batteryIcons",
    "twinView": "uploader_battery",
    "topOffsetTwinHidden": 13
},
```
Näet tässä, että molemmat näkymät käyttävät samaa `dynData`-lohkoa, jonka nimi on `batteryIcons`. Tämä on mahdollista, koska oletuksena liitetty tieto on näkymän oma tieto (kun lohkossa  `batteryIcons` ei määritetä avainta  `"valueKey":`, lohkoa käytetään näkymän mukaan joko `uploader_battery`-tietoon tai `rig_battery`-tietoon).

Huomaa, että nämä kaksi näkymää käyttävät myös TwinView-ominaisuutta, joka on selitetty [täällä](#cwf-reference-twinview-feature).

Katsotaan nyt dynData-lohkoa:

```text
"batteryIcons": {
    "invalidFontColor": "#00000000",
    "fontColor1": "#A00000",
    "fontColor2": "#000000",
    "fontColor3": "#000000",
    "fontColor4": "#000000",
    "fontColor5": "#000000"        
},
```
Tässä käytetään täsmälleen samaa logiikkaa kuin dynaamisessa taustakuvassa, mutta omilla avaimilla (`"invalidFontColor"` ja  `"fontColor1"`–`"fontColor5"`, joilla määritetään 5 askelta, kukin 20 %).

- `"fontColor1"` (tummanpunainen) käytetään kaikilla alle 20 %:n arvoilla, ja valkoista käytetään kaikilla tätä rajaa suuremmilla arvoilla.
- Jos haluat laskea rajan arvoon ”alle 10 %”, lisää vain 5 avainta lisää: `"fontColor6"`–`"fontColor10"` , mutta voit myös säätää jokaista väriä, jos haluat liukuvan muutoksen vihreästä keltaiseen, oranssiin ja punaiseen...

(cwf-reference-dynpref-feature)=

### DynPref-ominaisuus

Ennen kuin luet tämän luvun, sinun pitää ymmärtää, miten [dynData](#cwf-reference-dyndata-feature) toimii, koska DynPref on DynDatan edistynyt käyttötapa: voit nyt säätää jokaista DynData-lohkoa käyttäjän asettamien asetusten mukaan:

Käytämme DynPref-ominaisuuden esittelyyn kahta esimerkkiä:

- Steampunk-kellotaulu (yksinkertainen käyttö: samaan kellotauluun sisältyvät mg/dL- ja mmol/L-versiot, ja kellotaulu vaihtuu automaattisesti AAPS:ssä valitun yksikön mukaan).
- AAPS V2 -kellotaulu yhdistää eri asetuksia, jotta tekstin väriä ja taustaa voidaan hallita asetusten Tumma ja Taustan värinen erotin mukaan.

#### dynPrefin yksinkertainen käyttö Steampunk-kellotaulussa

Steampunkissa on kaksi kuvasarjaa yksikön mukaan: `background`-kuva, jossa on verensokeriasteikko ja joka kiertyy verensokeriarvon mukaan. ja `freeText1`, jossa on dynaaminen asteikko avgDelta-arvon mukaan. Jotta yksi kellotaulu näyttää automaattisesti oikeat yksiköt, kuva pitää valita valitun yksikön mukaan.

Tätä varten korvaamme näkymälohkossa avaimen `dynData` avaimella `dynPref`:

```text
 "background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "dynPref": "rotateSgv",
    "rotationOffset": true,
    "visibility": "visible"
},
```
`dynPref`-avaimia käytetään hyvin samalla tavalla kuin edellisessä luvussa selitettyjä `dynData`-avaimia

Katsotaan nyt json-tiedoston loppua lohkon `dynData` jälkeen:

```text
"dynData": {
    ...
},
"dynPref": {
    "rotateSgv": {
        "prefKey": "key_units",
        "true": {
            "valueKey": "sgv",
            "minData": 30,
            "maxData": 330,
            "invalidImage": "Background_mgdl",
            "image1": "Background_mgdl"
        },
        "false": {
            "valueKey": "sgv",
            "minData": 30,
            "maxData": 330,
            "invalidImage": "Background_mmol",
            "image1": "Background_mmol"
        }
    },
    ...
}
```
Näet, että näkymälohkossa `background` määritetty dynPref-avain (`"dynPref": "rotateSgv"`) on json-tiedoston lopussa olevassa json-lohkossa `dynPref`:

Tässä lohkossa pitää olla avain `"prefKey"`, joka määrittää, mitä asetusta käytetään. Tässä esimerkissä avain `"key_units"` on linkitetty puhelimen AAPS:ssä valittuihin yksiköihin. Arvo on `"true"`, jos valittu yksikkö on mg/dL, ja `"false"`, jos valittu yksikkö on mmol/L.

Sitten löydät kaksi json-lohkoa, jotka käyttävät ”dynData”-muotoa ja joita käytetään valitun asetuksen mukaan

Huomaa, että taustakuvan ”kiinteä” tiedostonimi korvataan nyt dynaamisella kuvalla, joka on sama verensokeriarvosta riippumatta (tiedosto `Background_mgdl.png`, jos key_units on ”true”, ja `Background_mmol.png`, jos key_units on false). Lisäksi lisäämme avaimen `"invalidImage"`, jotta taustakuva näkyy aina, vaikka puhelimesta ei olisi saatu tietoja.

#### Eri asetusten yhdistäminen dynPrefissä: AAPS V2

Useimmiten asetusta ei aseteta ”dynaamisen toiminnan” vuoksi vaan vain valinnan mukaisen tuloksen vuoksi. dynPrefissä sitä pidetään kuitenkin dynaamisena ominaisuutena...

- kun `dynData`-lohkossa määrität yhden kokonaisen parametrilohkon (kuvat, fontColor, Color, ...), `dynPref`-lohkolla voit yhdistellä kutakin parametria jonkin tietyn asetuksen mukaan.
- Tässä katsotaan, miten asetus Taustan värinen erotin yhdistetään Tumma-asetukseen, jotta kun se on käytössä (true), näytetään valkoinen teksti mustalla taustalla tummassa kellotaulussa (Tumma-parametri true) tai musta teksti valkoisella taustalla vaaleassa kellotaulussa (Tumma false)...

Katsotaan ensin json-tiedoston alkua:

```text
"dynPrefColor": "prefColorDark",
"pointSize": 2,
"enableSecond": false,
"background": {
    "width": 400,
    "height": 400,
    "topmargin": 0,
    "leftmargin": 0,
    "visibility": "visible",
    "dynPref": "dark"
},
```
`"dynPrefColor": "prefColorDark"` määrittää dynPref-lohkon kaikille näkymien ulkopuolisille oletusväreille. Näitä värejä muokataan Tumma-parametrin mukaan lohkossa `"prefColorDark"`:

Lopussa lohkon `dynPref` sisällä on oletusvärejä varten erityinen dynPref-lohko:

```text
"prefColorDark": {
    "prefKey": "key_dark",
    "true": {
        "highColor": "#FFFF00",
        "midColor": "#00FF00",
        "lowColor": "#FF0000",
        "lowBatColor": "#E53935",
        "carbColor": "#FB8C00",
        "basalBackgroundColor": "#0000FF",
        "basalCenterColor": "#64B5F6",
        "gridColor": "#FFFFFF"
    },
    "false": {
        "highColor": "#A0A000",
        "midColor": "#00A000",
        "lowColor": "#A00000",
        "lowBatColor": "#E53935",
        "carbColor": "#D07C00",
        "basalBackgroundColor": "#0000A0",
        "basalCenterColor": "#64B5F6",
        "gridColor": "#303030"
    }
}
```
Ero tämän dynPref-lohkon ja näkymissä käytettyjen tavallisten dynPref-lohkojen välillä on se, että tässä ei ole dynData-lohkoa parametrin `"key_dark"` jokaiselle arvolle, vaan vain päävärien luettelo (`highColor`, `midColor` , ...)

Katsotaan nyt ”erotinpalkin” kohteita (alla olevassa esimerkissä näkymä `"basalRate"`, joka on linkitetty dynPref-näkymään `"matchDivider"`):

```text
"basalRate": {
    "width": 90,
    "height": 32,
    "topmargin": 127,
    "leftmargin": 242,
    "rotation": 0,
    ...
    "leftOffsetTwinHidden": 33,
    "dynPref": "matchDivider"
},
```
Sitten dynPref-lohkossa näet, että Taustan värinen erotin -parametrissa (avain `key_match_divider`) on 2 lohkoa ”true” ja ”false”. Näillä kahdella lohkolla määritetään vain, käyttääkö näkymä ”dark”-dynBlockia (eli täsmälleen samaa taustan ja tekstin väriä kuin muut näkymät palkin ulkopuolella) vai ”white”-dynBLockia, joka asettaa taustalle ja tekstille vastakkaiset värit...

```text
"matchDivider": {
    "prefKey": "key_match_divider",
    "true": {
        "dynPref": "dark"
    },
    "false": {
        "dynPref": "white"
    }
},
"dark": {
    "prefKey": "key_dark",
    "true": {
        "color1": "#000000",
        "fontColor1": "#FFFFFF"
    },
    "false": {
        "color1": "#FFFFFF",
        "fontColor1": "#000000"
    }
},
```
Huomaa, että olet nyt ”dynData”-lohkon sisällä. Värin tai fontColorin määrittämiseen käytetään siis dynDataa (ei määritetty tässä) ja yhtä askelta (käytetään `"color1"` ja `'fontColor1'`)

- kaikilla muilla parametreilla kuin `image` oletusarvoinen ”virheellinen arvo” (jos sitä ei ole erikseen asetettu avaimella `"invalidColor"` tai avaimilla `"invalidFontColor"`) on `"color1"` ja `"fontColor1"`.



Sitten katsotaan kolmatta esimerkkiä IOB-näkymillä (`iob1` ja `iob2`), joissa käytämme pienempää tekstiä yksityiskohtaiselle IOB:lle ja suurempaa tekstiä IOB:lle yhteensä:

```text
"iob1": {
    "width": 125,
    "height": 33,
    "topmargin": 168,
    "leftmargin": 275,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 19,
    ...
    "dynPref": "prefIob1"
},
"iob2": {
    "width": 125,
    "height": 33,
    "topmargin": 196,
    "leftmargin": 275,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 24,
    ...
    "leftOffsetTwinHidden": -10,
    "dynPref": "prefIob2"
},
```
Näet näkymän oletusasetuksissa tekstin koon (19 näkymässä `iob1` ja 24 näkymässä `iob2`) sekä kaksi eri `dynPref`-lohkoa, joiden pitää muokata tekstin kokoa (yksityiskohtaisen IOB:n parametrin mukaan) ja värejä (Tumma-parametrin mukaan)

```text
"prefIob1": {
    "prefKey": "key_show_detailed_iob",
    "true": {
        "dynPref": "dark",
        "textsize1": 24
    },
    "false": {
        "dynPref": "dark"
    }
},
"prefIob2": {
    "prefKey": "key_show_detailed_iob",
    "true": {
        "dynPref": "dark",
        "textsize1": 19
    },
    "false": {
        "dynPref": "dark"
    }
},
```
Näet tässä, että yksityiskohtaisen IOB:n parametrin (avain `"key_show_detailed_iob"`) mukaan, kun se on ”true”, tekstin koko asetetaan kiinteään arvoon, joka on oletusta suurempi (24 eikä 19). Tämä tehdään textsize-ominaisuuden ”askeleilla”, mutta vain yhdellä arvolla eli yhdellä askeleella... (huomaa, että kaikilla muilla parametreilla kuin kuvilla, jos invalidTextSize-arvoa ei ole asetettu, virheelliselle tiedolle käytetään arvoa textsize1)

Sitten ”dark”-dynPref-lohkolla asetetaan color ja fontColor

Tässä esimerkissä iob1-näkymälle käytetään tätä dynData-lohkoa, jos yksityiskohtainen IOB on käytössä ja Tumma on käytössä:

```text
{
    "color1": "#000000",
    "fontColor1": "#FFFFFF",
    "textsize1": 24
},
```

Teksti on siis valkoista mustalla taustalla, ja koko 24 korvaa näkymässä asetetun oletuskoon 19

Saman iob1-näkymän dynData-lohko, kun yksityiskohtainen IOB ei ole käytössä ja Tumma ei ole käytössä, on:

```text
{
    "color1": "#FFFFFF",
    "fontColor1": "#000000"
},
```

Nyt teksti on mustaa valkoisella taustalla, ja sen koko on 19

#### Vinkkejä dynPrefin käyttöön

- Voit yhdistää niin monta asetusta kuin haluat, mutta ole varovainen: kuvattavien lohkojen määrä voi kasvaa hyvin nopeasti (eksponentiaalisesti). Jos ketjutat 3 parametria ja haluat määrittää kaikki tilanteet, sinun pitää kuvata 8 lohkoa, vaikka jokaisella parametrilla on vain 2 arvoa...
- Varo tekemästä ”ikuista silmukkaa” (esimerkiksi jos dynpref1-lohko täydennetään dynpref2-lohkolla, joka täydennetään dynpref1-lohkolla...). Tässä tapauksessa dynPref-lohkoja pidetään virheellisinä...
- Älä unohda lisätä numeroindeksiä avaimen perään (kun käytät näkymässä esimerkiksi avainta `"textsize"`, dynPref-arvolohkossa pitää käyttää avainta `"textsize1"`, koska se on ”dynData”-muodossa eli linkitetty arvoon, tässä tapauksessa yhdellä askeleella)
- Yhdelle näkymälle pitää asettaa vain yksi avain `"valueKey"`. Jos lopullinen `dynData`-lohko rakennetaan useista `dynPref`-lohkoista, älä lisää useita `"valueKey"`-avaimia  (ja niihin liittyviä avaimia `"minData"`, `"maxData"`, ...)

(cwf-reference-new-v2-features)=

### CustomWatchface V2:n uudet ominaisuudet (AAPS V3.3.0 tai uudempi)

Huomaa, että näitä uusia ominaisuuksia tai näkymiä käyttävät kellotaulut tarvitsevat uusimman wear apk:n, joka on rakennettu AAPS:n versiosta 3.3.0.

Jos käytät ”v2”-zipiä kellossa, jossa on CustomWatchface V1, kellotaulusta puuttuu tietoja tai sisältö on väärä.

CustomWatchface V2 sisältää nämä uudet ominaisuudet:

- [Uusi status-näkymä](#cwf-reference-new-status-feature)
- [Uusi tilapäisen tavoitteen näkymä (TempTarget)](#cwf-reference-new-temp-target-feature)
- [Uusi säiliön tason näkymä (Reservoir Level)](#cwf-reference-new-reservoir-level-feature)
- [Uusi muotoiluominaisuus](#cwf-reference-new-formating-feature)
- [Ulkoisten tietojen näyttäminen seuraajalle](#cwf-reference-show-external-datas) (enintään 3 tietojoukkoa yhdessä kellotaulussa: AAPS, AAPSCLIENT ja AAPSCLIENT2)

(cwf-reference-new-status-feature)=

#### Uusi status-näkymä

Tämän näkymän avain on `"status"`, ja siihen liittyvä lohko sisältyy automaattisesti pohjaan, joka viedään wear apk:sta ”Custom Watchface V2” (rakennettu AAPS:n versiosta 3.3.0 tai uudemmasta)

Tämä näkymä oli mukana aiemmissa kellotauluissa AAPS (NoChart), AAPS (BigChart) ja AAPS (Large), ja se sisältää merkkijonoarvon (joka rakennetaan wear apk:ssa).

Nämä aiemmat kellotaulut on poistettu ja korvattu 3 uudella mukautetulla kellotaululla AAPS 3.3.0:ssa.

- vähimmäistieto on IOB-arvo (näkyy aina kellon IOB-parametrista riippumatta)
- sitten yksityiskohtaiset IOB-arvot (BolusIOB|BasalIOB), jos ne ovat käytössä asetuksissa
- ja BGI-arvo (myös jos se on käytössä asetuksissa)

Tämä `"status"`-näkymä liittyy avaimeen `"key_show_loop_status"` (dynPrefissä), jolla hallitaan näkyvyyttä.

V1:ssä tätä näkymää voitiin hallita olemassa olevilla näkymillä `"iob1"`, `"iob2"` ja `"bgi"`  mutta silloin tarvittiin monimutkaisia dynPref-asetuksia, jotta tietojen väliset välit sopivat kellossa valittuihin eri asetuksiin.

(cwf-reference-new-temp-target-feature)=

#### Uusi tilapäisen tavoitteen näkymä (TempTarget)

Tämän näkymän avain on `"tempTarget"`, ja siihen liittyvä lohko sisältyy automaattisesti pohjaan, joka viedään wear apk:sta ”Custom Watchface V2” (rakennettu AAPS:n versiosta 3.3.0 tai uudemmasta).

Se näyttää kellotaulussa:

- Profiilin tavoitteen (yksi arvo tai min–max-tavoitearvot) (oletusväri valkoinen)
- Loopin säätämän tavoitteen (oletusväri vihreä)
- Käyttäjän asettaman tilapäisen tavoitteen (oletusväri keltainen)

Tämä `"tempTarget"`-näkymä liittyy avaimeen `"key_show_temp_target"` (dynPrefissä), jolla hallitaan näkyvyyttä.

DynData-avain (joka liittyy väritietoon) on `"tempTarget"` (TempTarget-näkymän oletusarvoinen DynData-avain)

DynData-arvo on:

- 0 (profiilin tavoite),
- 1 (loopin tavoite) tai
- 2 (käyttäjän tilapäinen tavoite)

Huomaa, että tämä näkymä on käytettävissä myös ulkoisille tiedoille (katso [alla](#cwf-reference-show-external-datas)) avaimilla `"tempTarget_Ext1"` ja  `"tempTarget_Ext2"` (näkymä ja DynData)

(cwf-reference-new-reservoir-level-feature)=

#### Uusi säiliön tason näkymä (Reservoir Level)

Tämän näkymän avain on `"reservoir"`, ja siihen liittyvä lohko sisältyy automaattisesti pohjaan, joka viedään wear apk:sta ”Custom Watchface V2” (rakennettu AAPS:n versiosta 3.3.0 tai uudemmasta).

Tämä näkymä näyttää säiliön tason (yksikkönä `U`). Oletusväri on valkoinen, keltainen varoitustasolla ja punainen kiireellisellä tasolla

Tämä `"reservoir"`-näkymä liittyy avaimeen `"key_show_reservoir_level"` (dynPrefissä), jolla hallitaan näkyvyyttä.

Säiliön tasoon liittyvät DynData-avaimet ovat:

-  `"reservoir"`  (Reservoir Level -näkymän oletusarvoinen DynData-avain), joka liittyy insuliinin määrään yksikkönä `U`
  - Pienin arvo on 0,0 U
  - Suurin arvo on 500,0 U
-  `"reservoirLevel"`
  - 0 (normaali taso, oletuksena valkoinen väri)
  - 1 (varoitustaso, oletuksena keltainen väri)
  - 2 (kiireellinen taso, oletuksena punainen väri)

Huomaa, että tämä näkymä on käytettävissä myös ulkoisille tiedoille (katso [alla](#cwf-reference-show-external-datas)) avaimilla `"reservoir_Ext1"`, `"reservoir_Ext2"`, `"reservoirLevel_Ext1"` ja  `"reservoirLevel_Ext2"` (näkymä ja DynData).

(cwf-reference-new-formating-feature)=

#### Uusi muotoiluominaisuus DynDatalle tai DynPrefille

Voit nyt muotoilla itse raaka-arvoja, jotka kello vastaanottaa ja jotka ovat alla olevassa [dynData-avainten arvojen taulukossa](#cwf-reference-dyndata-key-values).

Tämän ominaisuuden toiminnan havainnollistamiseksi otetaan esimerkiksi AAPS (Large) -kellotaulu ja katsotaan tuloksia ”aika sitten -arvon” mukaan ja sen mukaan, onko uusi ”status”-näkymä näkyvissä vai ei:

![AAPS (Large)](../images/CustomWatchface_6.jpg)

- Ensimmäisessä kuvakaappauksessa vasemmalla status-näkymä on näkyvissä (IOB, yksityiskohtainen IOB ja BGI), joten aikaleiman näyttämiseen on käytettävissä vain 1/3 rivistä (hyvin tiivis tieto `1'`, ja lähettävän laitteen akun tieto `U: 55%`)
- Toisessa kuvakaappauksessa `status`-näkymä on nyt piilotettu kellon parametreissa, joten tilaa on paljon aikaleiman ja lähettävän laitteen akun koko otsikon näyttämiseen (`1 minute ago` ja `Uploader : 55%`)
- Kolmannessa kuvakaappauksessa oikealla kellossa on täsmälleen sama asetus, mutta nyt aikaleima on muuttunut ja on yli ”1”. nyt mukautettu kellotaulu voi näyttää päivitetyn otsikon niin, että monikko on oikein (`2 minutes ago`)

En selitä alla, miten kaikkia näkymiä hallitaan zip-tiedostossa (kunkin näkymän sijainti eri asetusten mukaan), vaan keskityn vain siihen, miten muotoiluominaisuutta ja siihen liittyvää dynaamista arvoa hallitaan AAPS (Large) -kellotaulussa.



**Tämä ominaisuus vaatii ”dynaamisen lohkon”** (se voi olla joko `dynData`-lohko tai `dynPref`-lohko)

- AAPS (Large) -kellotaulussa halusimme muodon, joka muuttuu parametrien mukaan (lyhyt tai pitkä muoto `status`-näkymän näkyvyyden mukaan), joten käytimme siihen `dynPref`-lohkoa.

Aloitetaan näkymistä:

```text
"uploader_battery": {
    "width": 200,
    "height": 50,
    "topmargin": 175,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 25,
    "gravity": "center",
    "font": "roboto_condensed_light",
    "fontStyle": "normal",
    "dynPref": "uploader",
    "dynValue": false,
    "fontColor": "#BDBDBD"
},

"timestamp": {
    "width": 200,
    "height": 50,
    "topmargin": 175,
    "leftmargin": 0,
    "rotation": 0,
    "visibility": "visible",
    "textsize": 25,
    "gravity": "center",
    "font": "roboto_condensed_light",
    "fontStyle": "normal",
    "dynPref": "timestamp",
    "dynValue": false,
    "fontColor": "#FFFFFF"
},
```
tässä tärkein avain on `"dynValue"`: tämä avain ottaa käyttöön raaka-arvon dynaamisen hallinnan. sen perässä oleva totuusarvo (true tai false) määrittää, ”muunnetaanko” arvo vai ei

- `false`: raaka-arvoa käytetään sellaisenaan ilman rajausta tai muunnosta
- `true`: raaka-arvo muunnetaan (käyttäen dynData-lohkon avaimia `minData` ja `maxData` sekä dynDatassa määritettyjä arvoja `minValue` ja `maxValue`)

Tässä kellotaulussa raaka-arvoja käytetään ilman muunnosta, joten molemmissa näkymissä avain `"dynValue"` on asetettu arvoon `false`.



Katsotaan nyt lohkoa `"uploader"`, joka on määritetty lohkossa `"dynPref"`:

```text
"uploader": {
    "prefKey": "key_show_loop_status",
    "true": {
        "dynPref": "uploader_true_ago",
        "invalidTextvalue": "U: --",
        "textvalue1": "U: %.0f%%"
    },
    "false": {
        "dynPref": "uploader_false_ago",
        "invalidTextvalue": "Uploader: --",
        "textvalue1": "Uploader: %.0f%%"
    }
},
```
Oletuksena  näkymä `"uploader_battery"` on linkitetty tietoon `"uploader_battery"` , joten erillistä riviä ei tarvitse lisätä:

`"valueKey": "uploader_battery"` (pienin arvo 0, suurin arvo 100, ja raaka-arvo on puhelimen akun varaus prosentteina)

Muotoilumerkkijono on avaimessa `"textvalue1"` (avaimet `"textvalue1"`, `"textvalue2"` jne. on linkitetty avaimeen `"textvalue"`, joka voi olla lohkossa `view`)

- Avainta `"textvalue"`  voi käyttää muotoilutiedon kanssa näkymälohkossa (silloin muoto on kiinteä arvosta tai asetuksista riippumatta)
- Jos haluat muuttaa muotoilutietoja asetusten tai arvojen mukaan, kaikkia dynData-ominaisuuksia voi käyttää. Omat avaimet ovat `"invalidTextValue"` (ilman ”muotoilutietoa”, koska arvo ei ole kelvollinen) ja `"textvalue1"`, `"textvalue2"`... (ja niin monta arvoa kuin haluat käyttää askeliin minDatan ja maxDatan välillä)
- muilla `"dynPref"`-avaimilla määritetään muut lohkot sijainnin ja värin vaihtelulle näkyvien näkymien sekä asetusten Tumma ja Taustan värinen erotin mukaan

Muotoilumerkkijonon syntaksi on seuraava: `%[flags][width][.precision]f`

- `%` aloittaa muotoilun, ja `f` on sen loppu. Sitä käytetään Double-arvon muuntamiseen.
  - Huomaa, että jos haluat käyttää merkkijonossasi merkkiä `%`, sinun pitää kirjoittaa `%%`. Näin merkitään, että kyse ei ole muotoilumerkkijonosta vaan prosenttimerkistä.
- `[flag]` on valinnainen. Se voi olla lähinnä `+`, jos haluat aina etumerkin luvun eteen, tai `(`, jos haluat negatiiviset arvot sulkeisiin
- `[width]`  on valinnainen. Se määrittää tulostettavien merkkien vähimmäismäärän
- `[.precision]` määrittää desimaalipilkun jälkeisten numeroiden määrän.
  - Huomaa, että arvot ovat Double-tyyppisiä, joten tarkkuus kannattaa aina asettaa (jotta desimaalipilkun jälkeen ei tule paljon merkkejä Kotlinin tarkkuuden vuoksi)

Yllä olevassa esimerkissä `%.0f` näyttää siis Double-arvon kokonaislukuna



Katsotaan nyt timestamp-näkymän dynPref-lohkoa, jolla hallitaan monikkoa:

```text
"timestamp": {
    "prefKey": "key_show_loop_status",
    "true": {
        "dynPref": "timestamp_true_uploader",
        "invalidTextvalue": "U: --",
        "textvalue1": "%.0f'"
    },
    "false": {
        "dynPref": "timestamp_false_uploader",
        "minData": 0,
        "maxData": 3,
        "invalidTextvalue": "-- minute ago",
        "textvalue1": "%.0f minute ago",
        "textvalue2": "%.0f minutes ago"
    }
},
```
- tässä jos `status`-näkymä on näkyvissä (eli avain  `"key_show_loop_status"` on `true`), käytetään yhtä muotoa (`"textvalue1"`), ja ”yksikkönä” on `'`
- jos  `status`-näkymä on piilossa, käytössä on 2 eri muotoa: yksi arvoille 0 tai 1 yksikössä ja toinen muoto arvoille 2 ja yli monikossa
  - `"minData"` ja `"maxData"` määrittävät alueen ja varmistavat, että vaihto yksiköstä monikkoon tapahtuu arvojen 1 ja 2 välillä
  - Huomaa, että `"maxData"` (kokonaisluku) on asetettu arvoon 3 eikä 2, koska järjestelmän käsittelemä Double-tieto ei ole kokonaisluku. Siksi arvo, joka on vähän yli tai alle 1, voi saada yksikkö- tai monikkomuodon, vaikka kokonaisluvuksi pyöristettynä arvo on 1.

- `timestamp`-näkymässä on tärkeää asettaa avain `"dynValue"` arvoon `false`,  muuten muotoilun (yksikkö/monikko) vuoksi kaikki yli 3:n arvot rajataan muotoon `3 minutes ago`, koska muunnos käyttää arvoa `maxData`...



**Lisähuomioita muotoiluominaisuudesta**

- muista, että ainoat käytettävissä olevat dynaamiset arvot ovat ne, jotka on lueteltu [täällä](#cwf-reference-dyndata-key-values)
- Kaikki `BG`-arvot ovat mg/dL-yksiköissä. Jos haluat näyttää arvot mmol/L-yksiköissä muotoiluominaisuudella, sinun pitää hoitaa muunnos mg/dL:stä mmol/L:ään itse. `dynData`- tai `dynPref`-lohkossa sen avaimen, jolla nimetään lohko, jossa ovat arvon muunnoksen `"minValue"` ja `"maxValue"`, nimen pitää olla `"dynValue": { ...  }`. (katso [DynData-avaimet](#cwf-reference-dyndata-keys))
- Jos haluat käyttää näkymässä kiinteää muotoilumerkkijonoa niin, että avain `"textvalue"` määrittää muodon ja avain `"dynValue"` dynaamisen arvon käytön, sinun pitää käyttää myös lohkoa `"dynData"` tai `"dynPref"` (vaikka se olisi tyhjä), jotta muotoiluominaisuus toimii.
- Avaimia `"textvalue1"`, `"textvalue2"` – textvalue*n* voi käyttää ilman muotoiluominaisuutta, jolloin double-arvon askel korvataan omalla tekstillä (esimerkiksi avaimen arvolla `"day_name"` ja seitsemällä askeleella voit määrittää viikonpäiville omat nimet, ... )

- Koko dokumentaatio on sivulla [Class Formatter](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html)

(cwf-reference-show-external-datas)=

#### Ulkoisten tietojen näyttäminen seuraajalle

Custom Watchface voi nyt näyttää samassa kellotaulussa enintään 3 tietojoukkoa: AAPS, AAPSCLIENT ja AAPSCLIENT2

Tämän ominaisuuden käyttäminen edellyttää, että:

- puhelimessa on asennettuna vähintään 2 seuraavista 3 sovelluksesta (AAPS, AAPSCLIENT, AAPSCLIENT2)
- otat AAPSCLIENTissa ja/tai AAPSCLIENT2:ssa käyttöön asetuksen ”Jaa tiedot kelloon” (Broadcast data), jotta tiedot lähetetään pääsovellukseen, joka synkronoidaan CustomWatchfacen kanssa (AAPS tai AAPSCLIENT)
- käytät CustomWatchfacea, jossa on näkymiä, joiden avaimessa on `_Ext1` tai `_Ext2` (katso alla [Avainten ja avainten arvojen viite](#cwf-reference-key-and-keyvalue-reference))

Huomaa, että jos puhelimen pääsovellus on AAPSCLIENT ja toissijainen tietoja jakava sovellus on AAPSCLIENT2, sinun pitää ottaa käyttöön parametri `Vaihda ulkoiset tiedot kellotaulussa` mukautetun kellotaulun omissa parametreissa, jos käytät kellotaulua, jossa on vakionäkymät ja Ext1-lisänäkymät (Ext1 on linkitetty AAPSCLIENTiin ja Ext2 AAPSCLIENT2:een)

Lisäksi on lisätty kolme uutta näkymää (`"patient_name"` , `"patient_name_Ext1"`  ja `"patient_name_Ext2"` *), joilla potilaan nimi (asetetaan AAPS:n asetuksissa) voidaan lisätä kellotauluun automaattisesti (katso esimerkki alla)

![CustomWatchface_7](../images/CustomWatchface_7.png)

(cwf-reference-key-and-keyvalue-reference)=

## Avainten ja avainten arvojen viite

(cwf-reference-list-of-metadata-keys)=

### Metatietoavainten luettelo

(cwf-reference-list-of-standard-metadata-keys)=

#### Vakiotietojen metatietoavainten luettelo

| Avain              | Kommentti                                                                                                                    |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `"name"`           | Mukautetun kellotaulun nimi                                                                                                  |
| `"author"`         | Tekijän tai tekijöiden nimi tai nimimerkki                                                                                   |
| `"created_at"`     | Luonti- (tai päivitys)päivä. Ole varovainen: `/` on erikoismerkki, joten jos käytät sitä päivämäärässä, laita sen eteen `\` |
| `"cwf_version"`    | Kellotaululisäosa, joka on yhteensopiva kellotaulusi suunnittelun kanssa                                                     |
| `"author_version"` | Tekijä voi ilmoittaa tässä kellotaulunsa version                                                                             |
| `"comment"`        | Vapaa teksti, jolla voi antaa tietoja kellotaulusta tai kertoa sen rajoituksista                                             |

(cwf-reference-preference-keys)=

#### Asetusavaimet

| Avain                         | Oletusarvo ja kommentti                                                                                                                                                                                                                                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"key_show_detailed_iob"`     | true lukitsee yksityiskohtaisen IOB-tiedon näkymään `iob2`, ja silloin `iob1` (jos se on näkyvissä eikä sen tilalla ole kuvaketta) näyttää IOB:n yhteensä.<br />false lukitsee IOB:n yhteensä näkymään `iob2`. voidaan käyttää, jos `iob2`-näkymä on liian kapea yksityiskohtaisen IOB:n näyttämiseen oikein |
| `"key_show_detailed_delta"`   | false (vain jos suunnittelu ei sovi yksityiskohtaisen deltan leveyteen näkymissä `delta` ja `avg_delta`)                                                                                                                                                                                                           |
| `"key_show_bgi"`              | true, jos suunnittelusi tarvitsee tiedon `bgi`                                                                                                                                                                                                                                                                     |
| `"key_show_iob"`              | true, jos suunnittelusi tarvitsee näkymät `iob1` tai `iob2`                                                                                                                                                                                                                                                        |
| `"key_show_cob"`              | true, jos suunnittelusi tarvitsee näkymät `cob1` tai `cob2`                                                                                                                                                                                                                                                        |
| `"key_show_delta"`            | true, jos suunnittelusi tarvitsee tiedon `delta`                                                                                                                                                                                                                                                                   |
| `"key_show_avg_delta"`        | true, jos suunnittelusi tarvitsee tiedon `avg_delta`                                                                                                                                                                                                                                                               |
| `"key_show_temp_target"`      | true, jos suunnittelusi tarvitsee tiedon `tempTarget`                                                                                                                                                                                                                                                              |
| `"key_show_reservoir_level"`  | true, jos suunnittelusi tarvitsee tiedon `reservoir`                                                                                                                                                                                                                                                               |
| `"key_show_uploader_battery"` | true, jos suunnittelusi tarvitsee tiedon `uploader_battery` (puhelimen akku)                                                                                                                                                                                                                                       |
| `"key_show_rig_battery"`      | true, jos suunnittelusi tarvitsee tiedon `rig_battery`                                                                                                                                                                                                                                                             |
| `"key_show_temp_basal"`       | true, jos suunnittelusi tarvitsee tiedon `basalRate`                                                                                                                                                                                                                                                               |
| `"key_show_direction"`        | true, jos suunnittelusi tarvitsee tiedon `direction` (verensokerin muutoksen nuolet)                                                                                                                                                                                                                               |
| `"key_show_ago"`              | true, jos suunnittelusi tarvitsee tiedon `timestamp` (minuutteja viimeisimmästä vastaanotetusta verensokeriarvosta)                                                                                                                                                                                                |
| `"key_show_bg"`               | true, jos suunnittelusi tarvitsee tiedon `sgv` (verensokeriarvo)                                                                                                                                                                                                                                                   |
| `"key_show_loop_status"`      | true, jos suunnittelusi tarvitsee tiedon `loop` (loopin tila ja aika)                                                                                                                                                                                                                                              |
| `"key_show_week_number"`      | true, jos suunnittelusi tarvitsee tiedon `week_number`                                                                                                                                                                                                                                                             |
| `"key_show_date"`             | true, jos suunnittelusi tarvitsee tiedon `Date`, `Month` tai `Day of the week`                                                                                                                                                                                                                                     |

#### Sisäiset avaimet

| Avain                 | Kommentti                                                                                                                                             |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"filename"`          | Tämä avain luodaan (tai päivitetään) automaattisesti, kun kellotaulu ladataan, ja siinä on paikallisen zip-tiedoston nimi exports-kansiossa           |
| `"cwf_authorization"` | tämä avain luodaan (kun kellotaulu ladataan) ja päivitetään aina, kun lupa-asetusta muutetaan Wear-asetuksissa. Sen avulla lupa synkronoidaan kelloon |

(cwf-reference-list-of-general-parameters)=

### Yleisten parametrien luettelo

| Avain                    | Kommentti                                                                                                                                                                                                                            |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"highColor"`            | `"#FFFF00"`(oletus keltainen): verensokeriarvon, trendinuolten ja kuvaajan verensokeriarvojen väri, kun verensokeri on ylärajan yläpuolella (hyper)                                                                                  |
| `"midColor"`             | `"#00FF00"`(oletus vihreä): verensokeriarvon, trendinuolten ja kuvaajan verensokeriarvojen väri, kun verensokeri on tavoitealueella                                                                                                  |
| `"lowColor"`             | `"#FF0000"`(oletus punainen): verensokeriarvon, trendinuolten ja kuvaajan verensokeriarvojen väri, kun verensokeri on alarajan alapuolella (hypo)                                                                                    |
| `"lowBatColor"`          | `"#E53935"`(oletus tummanpunainen): `uploader_battery`-näkymän väri, kun arvo on matala (alle 30 %)                                                                                                                                  |
| `"carbColor"`            | `"#FB8C00"`(oletus oranssi): hiilihydraattipisteiden väri kuvaajassa                                                                                                                                                                 |
| `"basalBackgroundColor"` | `"#0000FF"`(oletus tummansininen): TBR-käyrän väri kuvaajassa                                                                                                                                                                        |
| `"basalCenterColor"`     | `"#64B5F6"`(oletus vaaleansininen): bolus- tai SMB-pisteiden väri kuvaajassa                                                                                                                                                         |
| `"gridColor"`            | `"#FFFFFF"`(oletus valkoinen): kuvaajan viivojen ja asteikon tekstin väri                                                                                                                                                            |
| `"pointSize"`            | 2 (oletus): kuvaajan pisteiden koko (1 pienille pisteille, 2 suurille pisteille)                                                                                                                                                     |
| `"enableSecond"`         | false (oletus): määrittää, näyttääkö kellotaulu sekunnit näkymissä `time`, `second` tai `second_hand`. on tärkeää, että näkymien näkyvyys ja tämä yleinen asetus sopivat yhteen. Asetus sallii aikatiedon päivittämisen joka sekunti |
| `"dayNameFormat"`        | "E" (oletus): "E"–"EEEE" määrittää viikonpäivän nimen muodon (numero, lyhyt nimi, koko nimi)                                                                                                                                         |
| `"monthFormat"`          | "MMM" (oletus): "M"–"MMMM" määrittää kuukauden muodon (numero, lyhyt nimi, koko nimi)                                                                                                                                                |

(cwf-reference-list-of-hardcoded-resource-files)=

### Kiinteiden resurssitiedostojen luettelo

Useimmissa kuvissa päätteillä High ja Low voi muokata kuvaa verensokeritason mukaan (tavoitealueella, hyper tai hypo)

| Tiedostonimet                                                   | Kommentti                                                                                                                                                                     |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CustomWatchface                                                 | Kuva, joka näytetään kellotaulun valinnassa ja Wear-lisäosassa                                                                                                                |
| Background,<br />BackgroundHigh,<br />BackgroundLow | ei mitään (oletus musta): taustakuva. tausta näkyy aina, ja oletusväri on musta, jos kuvaa ei ole annettu. Väriä voi muuttaa kellotaulun suunnitteluun sopivaksi              |
| CoverChart,<br />CoverChartHigh,<br />CoverChartLow | ei mitään (oletus): kuva kuvaajan edessä (läpinäkyvyys tarvitaan, jotta kuvaaja näkyy takana). Voidaan käyttää kuvaajan reunojen rajaamiseen                                  |
| CoverPlate,<br />CoverPlateHigh,<br />CoverPlateLow | yksinkertainen numerotaulu (oletus): kuva kaikkien tekstiarvojen edessä. läpinäkyvyys on pakollinen, jotta kaikki takana olevat arvot näkyvät                                 |
| HourHand,<br />HourHandHigh,<br />HourHandLow       | hour_hand (oletus): tuntiviisarin kuva. oletuskuva on valmiina, ja sen voi värittää analogiseen suunnitteluun sopivaksi. Huomaa, että kierron akseli on kuvan keskipiste      |
| MinuteHand,<br />MinuteHandHigh,<br />MinuteHandLow | minute_hand (oletus): minuuttiviisarin kuva. oletuskuva on valmiina, ja sen voi värittää analogiseen suunnitteluun sopivaksi. Huomaa, että kierron akseli on kuvan keskipiste |
| SecondHand,<br />SecondHandHigh,<br />SecondHandLow | second_hand (oletus): sekuntiviisarin kuva. oletuskuva on valmiina, ja sen voi värittää analogiseen suunnitteluun sopivaksi. Huomaa, että kierron akseli on kuvan keskipiste  |
| ArrowNone                                                       | ?? (oletus): kuva, joka näytetään, kun kelvollista nuolta ei ole.                                                                                                             |
| ArrowDoubleUp                                                   | ↑↑ (oletus): kaksoisnuoli ylös -kuva                                                                                                                                          |
| ArrowSingleUp                                                   | ↑ (oletus): yksi nuoli ylös -kuva                                                                                                                                             |
| Arrow45Up                                                       | ↗ (oletus): 45 asteen nuoli ylös -kuva                                                                                                                                        |
| ArrowFlat                                                       | → (oletus): vaakanuolen kuva                                                                                                                                                  |
| Arrow45Down                                                     | ↘ (oletus): 45 asteen nuoli alas -kuva                                                                                                                                        |
| ArrowSingleDown                                                 | ↓ (oletus): yksi nuoli alas -kuva                                                                                                                                             |
| ArrowDoubleDown                                                 | ↓↓ (oletus): kaksoisnuoli alas -kuva                                                                                                                                          |

Kaikkien yllä olevien tiedostonimien tiedostopääte voi olla `.jpg`, `.png` tai `.svg`. Mutta ole varovainen: `.jpg` ei tue läpinäkyvyyttä (joten useimpien tiedostojen pitää olla .png- tai .svg-muodossa, jotta ne eivät peitä takana olevia näkymiä...)

(cwf-reference-list-of-view-keys)=

### Näkymäavainten luettelo

Tämä luettelo on järjestetty taustasta etualalle. Tämä järjestys on hyvin tärkeää tietää, kun järjestät kellotauluasi, koska muut kuvat voivat peittää joitakin kuvia tai tekstejä.

Huom.: kaikki avaimet, joiden lopussa on `_Ext1` tai `_Ext2`, ovat uusia ja tarkoitettu usean käyttäjän kellotauluille.

| Avain                                                                                  | Näkymän tyyppi                       | Liitetty tieto                                                                                                                          | DynData-avain                                                                                                                                    |
| -------------------------------------------------------------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"background"`                                                                         | Kuvanäkymä (Image View)              |                                                                                                                                         |                                                                                                                                                  |
| `"chart"`                                                                              | Erityinen kuvaajanäkymä (Chart View) | Graafiset käyrät                                                                                                                        |                                                                                                                                                  |
| `"cover_chart"`                                                                        | Kuvanäkymä (Image View)              |                                                                                                                                         |                                                                                                                                                  |
| `"freetext1"`                                                                          | Tekstinäkymä (Text View)             |                                                                                                                                         |                                                                                                                                                  |
| `"freetext2"`                                                                          | Tekstinäkymä (Text View)             |                                                                                                                                         |                                                                                                                                                  |
| `"freetext3"`                                                                          | Tekstinäkymä (Text View)             |                                                                                                                                         |                                                                                                                                                  |
| `"freetext4"`                                                                          | Tekstinäkymä (Text View)             |                                                                                                                                         |                                                                                                                                                  |
| `"patient_name"` *<br/>`"patient_name_Ext1"` *<br/>`"patient_name_Ext2"` * | Tekstinäkymä (Text View)             | Potilaan nimi                                                                                                                           |                                                                                                                                                  |
| `"iob1"`<br/>`"iob1_Ext1"` *<br/>`"iob1_Ext2"` *                           | Tekstinäkymä (Text View)             | IOB-otsikko tai IOB yhteensä                                                                                                            |                                                                                                                                                  |
| `"iob2"`<br/>`"iob2_Ext1"` *<br/>`"iob2_Ext2"` *                           | Tekstinäkymä (Text View)             | IOB yhteensä tai yksityiskohtainen IOB                                                                                                  |                                                                                                                                                  |
| `"cob1"`<br/>`"cob1_Ext1"` *<br/>`"cob1_Ext2"` *                           | Tekstinäkymä (Text View)             | Hiilihydraattien otsikko                                                                                                                |                                                                                                                                                  |
| `"cob2"`<br/>`"cob2_Ext1"` *<br/>`"cob2_Ext2"` *                           | Tekstinäkymä (Text View)             | COB-arvo                                                                                                                                |                                                                                                                                                  |
| `"delta"`<br/>`"delta_Ext1"` *<br/>`"delta_Ext2"` *                        | Tekstinäkymä (Text View)             | Lyhyt delta (5 min)                                                                                                                     | delta<br/>delta_Ext1<br/>delta_Ext2                                                                                                  |
| `"avg_delta"`<br/>`"avg_delta_Ext1"` *<br/>`"avg_delta_Ext2"` *            | Tekstinäkymä (Text View)             | Keskimääräinen delta (15 min)                                                                                                           | avg_delta<br/>avg_delta_Ext1<br/>avg_delta_Ext2                                                                                  |
| `"tempTarget"`*<br/>`"tempTarget_Ext1"` *<br/>`"tempTarget_Ext2"` *        | Tekstinäkymä (Text View)             | Verensokerin tavoite (yksi arvo tai min–max-tavoitearvot)                                                                               | tempTarget<br/>tempTarget_Ext1<br/>tempTarget_Ext2                                                                                   |
| `"reservoir"`*<br/>`"reservoir_Ext1"` *<br/>`"reservoir_Ext2"` *           | Tekstinäkymä (Text View)             | Säiliön taso                                                                                                                            | reservoir<br/>reservoirLevel<br/>reservoir_Ext1<br/>reservoirLevel_Ext1<br/>reservoir_Ext2<br/>reservoirLevel_Ext2 |
| `"uploader_battery"`                                                                   | Tekstinäkymä (Text View)             | puhelimen akun varaus (%)                                                                                                               | uploader_battery                                                                                                                                 |
| `"rig_battery"`<br/>`"rig_battery_Ext1"` *<br/>`"rig_battery_Ext2"` *      | Tekstinäkymä (Text View)             | laitteiston akun varaus (%)                                                                                                             | rig_battery<br/>rig_battery_Ext1<br/>rig_battery_Ext2                                                                            |
| `"basalRate"`<br/>`"basalRate_Ext1"` *<br/>`"basalRate_Ext2"` *            | Tekstinäkymä (Text View)             | % tai absoluuttinen arvo                                                                                                                |                                                                                                                                                  |
| `"bgi"`<br/>`"bgi_Ext1"` *<br/>`"bgi_Ext2"` *                              | Tekstinäkymä (Text View)             | mg/dL/(5 min) tai mmol/L/(5 min)                                                                                                        |                                                                                                                                                  |
| `"status"` *<br/>`"status_Ext1"` *<br/>`"status_Ext2"` *                   | Tekstinäkymä (Text View)             | IOB:n yhteenveto (kellon IOB-asetuksesta riippumatta), yksityiskohtainen IOB (kellon asetuksen mukaan) ja BGI (kellon asetuksen mukaan) |                                                                                                                                                  |
| `"time"`                                                                               | Tekstinäkymä (Text View)             | HH:MM tai HH:MM:SS                                                                                                                      |                                                                                                                                                  |
| `"hour"`                                                                               | Tekstinäkymä (Text View)             | HH                                                                                                                                      |                                                                                                                                                  |
| `"minute"`                                                                             | Tekstinäkymä (Text View)             | MM                                                                                                                                      |                                                                                                                                                  |
| `"second"`                                                                             | Tekstinäkymä (Text View)             | SS                                                                                                                                      |                                                                                                                                                  |
| `"timePeriod"`                                                                         | Tekstinäkymä (Text View)             | AM tai PM                                                                                                                               |                                                                                                                                                  |
| `"day_name"`                                                                           | Tekstinäkymä (Text View)             | viikonpäivän nimi (ks. dayNameFormat)                                                                                                   | day_name                                                                                                                                         |
| `"day"`                                                                                | Tekstinäkymä (Text View)             | DD päivämäärä                                                                                                                           | day                                                                                                                                              |
| `"week_number"`                                                                        | Tekstinäkymä (Text View)             | (WW) viikkonumero                                                                                                                       | week_number                                                                                                                                      |
| `"month"`                                                                              | Tekstinäkymä (Text View)             | kuukauden nimi (ks. monthFormat)                                                                                                        |                                                                                                                                                  |
| `"loop"`<br/>`"loop_Ext1"` *<br/>`"loop_Ext2"` *                           | Tekstinäkymä (Text View)             | minuutteja viimeisestä ajosta ja tila (värilliset nuolet taustalla). Värillisiä nuolia voi muokata DynDatalla                           | loop                                                                                                                                             |
| `"direction"`<br/>`"direction_Ext1"` *<br/>`"direction_Ext2"` *            | Kuvanäkymä (Image View)              | Trendinuolet                                                                                                                            | direction                                                                                                                                        |
| `"timestamp"`<br/>`"timestamp_Ext1"` *<br/>`"timestamp_Ext2"` *            | Tekstinäkymä (Text View)             | kokonaisluku (minuuttia sitten)                                                                                                         | timestamp                                                                                                                                        |
| `"sgv"`<br/>`"sgv_Ext1"` *<br/>`"sgv_Ext2"` *                              | Tekstinäkymä (Text View)             | sgv-arvo (mg/dL tai mmol/L)                                                                                                             | sgv<br />sgvLevel<br/>sgv_Ext1<br />sgvLevel_Ext1<br/>sgv_Ext2<br />sgvLevel_Ext2                                  |
| `"cover_plate"`                                                                        | Kuvanäkymä (Image View)              |                                                                                                                                         |                                                                                                                                                  |
| `"hour_hand"`                                                                          | Kuvanäkymä (Image View)              |                                                                                                                                         |                                                                                                                                                  |
| `"minute_hand"`                                                                        | Kuvanäkymä (Image View)              |                                                                                                                                         |                                                                                                                                                  |
| `"second_hand"`                                                                        | Kuvanäkymä (Image View)              |                                                                                                                                         |                                                                                                                                                  |

**Näkymä lisätty Custom Watchface V2.0:ssa tai uudemmassa (saatavilla AAPS 3.3.0 wear apk:ssa tai uudemmassa)*

(cwf-reference-list-of-json-keys)=

### Json-avainten luettelo

(cwf-reference-common-keys)=

#### Yhteiset avaimet

 joita voi käyttää kaikissa näkymätyypeissä (Text View, Image View, kuvaajanäkymä)

| Avain                    | tyyppi  | kommentti / arvo                                                                                                                                                                                     |
| ------------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"width"`                | int     | näkymän leveys pikseleinä                                                                                                                                                                            |
| `"height"`               | int     | näkymän korkeus pikseleinä                                                                                                                                                                           |
| `"topmargin"`            | int     | yläreunuksen koko pikseleinä                                                                                                                                                                         |
| `"leftmargin"`           | int     | vasemman reunuksen koko pikseleinä                                                                                                                                                                   |
| `"rotation"`             | int     | kiertokulma asteina                                                                                                                                                                                  |
| `"visibility"`           | string  | katso avainten arvojen taulukko                                                                                                                                                                      |
| `"dynData"`              | string  | avainlohkon nimi, joka määrittää linkitettävän dynaamisen tiedon ja siihen liittyvän animaation (värit, kuva, siirto, kierto)<br />`"dynData": "customName",` (katso alla )                    |
| `"leftOffset"`           | boolean | lisää tämä avain arvolla true, jos haluat ottaa käyttöön vaakasuuntaisen siirron (positiivinen tai negatiivinen arvo) dynData-arvon mukaan                                                           |
| `"topOffset"`            | boolean | lisää tämä avain arvolla true, jos haluat ottaa käyttöön pystysuuntaisen siirron (positiivinen tai negatiivinen arvo) dynData-arvon mukaan                                                           |
| `"rotationOffset"`       | boolean | lisää tämä avain arvolla true, jos haluat ottaa käyttöön kierron (positiivinen tai negatiivinen arvo) dynData-arvon mukaan                                                                           |
| `"twinView"`             | string  | toisen näkymän avain (yleensä toisessa näkymässä on myös twinView-parametri, jossa on tämän näkymän avain)                                                                                           |
| `"topOffsetTwinHidden"`  | int     | montako pikseliä näkymää siirretään pystysuunnassa, jos kaksosnäkymä on piilossa (positiivinen tai negatiivinen arvo)<br />topOffsetTwinHidden = (topOffset twinView - topOffset thisView)/2   |
| `"leftOffsetTwinHidden"` | int     | montako pikseliä näkymää siirretään vaakasuunnassa, jos kaksosnäkymä on piilossa (positiivinen tai negatiivinen arvo)<br />leftOffsetTwinHidden= (leftOffset twinView - leftOffset thisView)/2 |
| `"dynPref"`              | string  | avainlohkon nimi, joka määrittää linkitettävän dynaamisen asetuksen ja siihen liittyvän animaation (värit, kuva, siirto, kierto)<br />`"dynPref": "customName",` (katso alla )                 |

(cwf-reference-textview-keys)=

#### TextView-avaimet

| Avain          | tyyppi  | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"textsize"`   | int     | fontin koko pikseleinä (muista, että fontissa voi olla ylä- ja alareunus, joten todellinen tekstin koko on yleensä pienempi kuin asetettu pikselimäärä). Huomaa, että koon pitää olla pienempi kuin näkymän korkeus, jotta tekstiä ei katkaista                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `"gravity"`    | string  | katso avainten arvojen taulukko                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `"font"`       | string  | käytettävissä olevat fontit: katso avainten arvojen taulukko.<br />Voi olla myös fonttitiedoston nimi (ilman tiedostopäätettä) zip-tiedostoon sisältyville fonteille                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `"fontStyle"`  | string  | katso avainten arvojen taulukko                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `"fontColor"`  | string  | Hallitsee fontin väriä<br />`"#RRGGBB"`: värikoodi RGB-muodossa, heksadesimaaliarvot, #FF0000 on punainen<br />`"#AARRGGBB"`: AA sisältää alfatiedon (läpinäkyvyys), 00 on läpinäkyvä, FF on peittävä<br />`"bgColor"`: avaimen arvo bgColor on helppo tapa käyttää värejä highColor, midColor tai lowColor verensokeriarvon mukaan                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `"allCaps"`    | boolean | true, jos haluat tekstin isoilla kirjaimilla (lähinnä viikonpäivän tai kuukauden nimi)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `"background"` | string  | `resource_filename` voit lisätä resurssikuvan tekstinäkymän taustaksi (resurssitiedoston koko muutetaan tekstinäkymän korkeuteen ja leveyteen sopivaksi, mutta kuvasuhde säilyy). tekstiarvo on taustakuvan edessä.<br />- Huomaa, että tätä avainta voi käyttää myös `chart`-näkymässä, jolloin kuvaajalle asetetaan oma tausta taustakuvan eteen                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `"color"`      | string  | Hallitsee näkymän taustan väriä tai muokkaa kuvan väriä (vain bittikartta)<br />`"#RRGGBB"`: värikoodi RGB-muodossa, heksadesimaaliarvot, #FF0000 on punainen<br />`"#AARRGGBB"`: AA sisältää alfatiedon (läpinäkyvyys), 00 on läpinäkyvä, FF on peittävä<br />`"bgColor"`: avaimen arvo bgColor on helppo tapa käyttää värejä highColor, midColor tai lowColor verensokeriarvon mukaan<br />- Sisäänrakennettuun oletuskuvaan (viisari, numerotaulu) väri käytetään suoraan, bittikarttakuvaan (jpg tai png) käytetään kylläisyyden liukuväri-suodinta<br />- Svg-kuviin tällä parametrilla ei ole vaikutusta (svg-tiedostojen väriä ei voi muuttaa)<br />- Huomaa, että tätä avainta voi käyttää myös `chart`-näkymässä, jolloin kuvaajalle asetetaan oma tausta taustakuvan eteen |
| `"textvalue"`  | string  | Avain koskee vain asetteluun sisältyviä 4 vapaan tekstin näkymää (freetext1–freetext4). Sillä voit asettaa näytettävän tekstin (se voi olla otsikko tai vain `:`, jos haluat lisätä erottimen tunti- ja minuuttinäkymän väliin...)  
Custom Watchface -lisäosan versiosta v2 (AAPS 3.3) alkaen textvalue-avaimella voi lisätä muotoilumerkkijonon myös muihin tekstinäkymiin (käytetään avaimen `dynValue` ja lohkon `dynData` tai `dynPref` kanssa). esimerkiksi                                                                                                                                                                                                                                                                                                                                                        |
| `"dynValue"`*  | boolean | true, jos haluat käyttää raaka-arvoa (double). Hyödyllinen avaimen `textvalue` kanssa, jos haluat näyttää arvon omassa muodossa                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

**Avain lisätty Custom Watchface V2.0:ssa tai uudemmassa (saatavilla AAPS 3.3.0 wear apk:ssa tai uudemmassa)*

(cwf-reference-imageview-keys)=

#### ImageView-avaimet

| Avain     | tyyppi | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| --------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"color"` | string | Hallitsee näkymän taustan väriä tai muokkaa kuvan väriä (vain bittikartta)<br />`"#RRGGBB"`: värikoodi RGB-muodossa, heksadesimaaliarvot, #FF0000 on punainen<br />`"#AARRGGBB"`: AA sisältää alfatiedon (läpinäkyvyys), 00 on läpinäkyvä, FF on peittävä<br />`"bgColor"`: avaimen arvo bgColor on helppo tapa käyttää värejä highColor, midColor tai lowColor verensokeriarvon mukaan<br />- Sisäänrakennettuun oletuskuvaan (viisari, numerotaulu) väri käytetään suoraan, bittikarttakuvaan (jpg tai png) käytetään kylläisyyden liukuväri-suodinta<br />- Svg-kuviin tällä parametrilla ei ole vaikutusta (svg-tiedostojen väriä ei voi muuttaa)<br />- Huomaa, että tätä avainta voi käyttää myös `chart`-näkymässä, jolloin kuvaajalle asetetaan oma tausta taustakuvan eteen |

(cwf-reference-chartview-keys)=

#### ChartView-avaimet

| Avain          | tyyppi | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"color"`      | string | Hallitsee näkymän taustan väriä tai muokkaa kuvan väriä (vain bittikartta)<br />`"#RRGGBB"`: värikoodi RGB-muodossa, heksadesimaaliarvot, #FF0000 on punainen<br />`"#AARRGGBB"`: AA sisältää alfatiedon (läpinäkyvyys), 00 on läpinäkyvä, FF on peittävä<br />`"bgColor"`: avaimen arvo bgColor on helppo tapa käyttää värejä highColor, midColor tai lowColor verensokeriarvon mukaan<br />- Sisäänrakennettuun oletuskuvaan (viisari, numerotaulu) väri käytetään suoraan, bittikarttakuvaan (jpg tai png) käytetään kylläisyyden liukuväri-suodinta<br />- Svg-kuviin tällä parametrilla ei ole vaikutusta (svg-tiedostojen väriä ei voi muuttaa)<br />- Huomaa, että tätä avainta voi käyttää myös `chart`-näkymässä, jolloin kuvaajalle asetetaan oma tausta taustakuvan eteen |
| `"background"` | string | `resource_filename` voit lisätä resurssikuvan tekstinäkymän taustaksi (resurssitiedoston koko muutetaan tekstinäkymän korkeuteen ja leveyteen sopivaksi, mutta kuvasuhde säilyy). tekstiarvo on taustakuvan edessä.<br />- Huomaa, että tätä avainta voi käyttää myös `chart`-näkymässä, jolloin kuvaajalle asetetaan oma tausta taustakuvan eteen                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

(cwf-reference-key-values)=

### Avainten arvot

| Avaimen arvo                 | avain      | kommentti                                                                                             |
| ---------------------------- | ---------- | ----------------------------------------------------------------------------------------------------- |
| `"gone"`                     | visibility | näkymä piilossa                                                                                       |
| `"visible"`                  | visibility | näkymä näkyvissä kellotaulussa (mutta näkyvyyden voi ottaa käyttöön tai poistaa käytöstä asetuksissa) |
| `"center"`                   | gravity    | teksti on keskitetty näkymään pysty- ja vaakasuunnassa                                                |
| `"left"`                     | gravity    | teksti on keskitetty pystysuunnassa mutta tasattu näkymän vasempaan reunaan                           |
| `"right"`                    | gravity    | teksti on keskitetty pystysuunnassa mutta tasattu näkymän oikeaan reunaan                             |
| `"sans_serif"`               | font       |                                                                                                       |
| `"default"`                  | font       |                                                                                                       |
| `"default_bold"`             | font       |                                                                                                       |
| `"monospace"`                | font       |                                                                                                       |
| `"serif"`                    | font       |                                                                                                       |
| `"roboto_condensed_bold"`    | font       |                                                                                                       |
| `"roboto_condensed_light"`   | font       |                                                                                                       |
| `"roboto_condensed_regular"` | font       |                                                                                                       |
| `"roboto_slab_light"`        | font       |                                                                                                       |
| `"normal"`                   | fontStyle  |                                                                                                       |
| `"bold"`                     | fontStyle  |                                                                                                       |
| `"bold_italic"`              | fontStyle  |                                                                                                       |
| `"italic"`                   | fontStyle  |                                                                                                       |

(cwf-reference-dyndata-keys)=

### DynData-avaimet

| Avain                     | tyyppi | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"dynData"`               | block  | määrittää lohkon, jossa ovat kaikki näkymissä käytettävät dynaamisen tiedon lohkot. yleensä viimeisen näkymän jälkeen.<br />Kaikkia tämän lohkon sisällä määritettyjä avaimia käytetään avaimen arvona näkymälohkossa:<br />`"dynData": { dynData blocks }`<br />ja jokainen lohko määritetään omalla nimellä ja sen sisällä olevilla avaimilla:<br />`"customName": { one dynData block }`                                                                                                |
| `"valueKey"`              | string | käytettävän dynaamisen tiedon nimi (yleensä sama kuin siihen liittyvän näkymän avain).<br />Jos sitä ei ole, oletuksena käytetään sen näkymän arvoja, joka käyttää tätä lohkoa. <br />voit esimerkiksi määrittää yhden lohkon akun varauksen prosenttiarvon mukauttamiseen ilman valueKey-avainta ja käyttää sitten samaa lohkoa näkymien uploader_battery ja rig_battery mukauttamiseen                                                                                                             |
| `"minData"`               | int    | määrittää pienimmän AAPS-tiedon arvon, joka otetaan huomioon: esimerkiksi jos arvo on sgv (sisäisesti mg/dL-yksiköissä) ja minData on 50, kaikki alle 50 mg/dL:n verensokeriarvot asetetaan arvoon 50.<br />- Huomaa, että minData- ja maxData-arvoilla lasketaan dynaamiset arvot (pikseleinä tai asteina).                                                                                                                                                                                                 |
| `"maxData"`               | int    | määrittää suurimman AAPS-tiedon arvon, joka otetaan huomioon: esimerkiksi jos arvo on sgv (sisäisesti mg/dL-yksiköissä) ja maxData on 330, kaikki yli 330 mg/dL:n verensokeriarvot asetetaan arvoon 330.                                                                                                                                                                                                                                                                                                           |
| `"leftOffset"`            | block  | Määrittää näkymän vaakasuuntaisen siirron pikseleinä min- ja max-arvojen mukaan.<br />- Se sisältää avaimet `minValue`, `maxValue` ja `invalidValue` (valinnainen)<br />- Jos tieto on pienempi tai yhtä suuri kuin minData, näkymää siirretään minValue pikseliä, ja jos tieto on suurempi tai yhtä suuri kuin maxData, näkymää siirretään maxValue pikseliä<br />Huomaa, että siirto toimii vain, jos näkymässä `leftOffset` on asetettu arvoon true                                           |
| `"topOffset"`             | block  | Määrittää näkymän pystysuuntaisen siirron pikseleinä min- ja max-arvojen mukaan.<br />- Se sisältää avaimet `minValue`, `maxValue` ja `invalidValue` (valinnainen)<br />- Jos tieto on pienempi tai yhtä suuri kuin minData, näkymää siirretään minValue pikseliä, ja jos tieto on suurempi tai yhtä suuri kuin maxData, näkymää siirretään maxValue pikseliä<br />Huomaa, että siirto toimii vain, jos näkymässä topOffset on asetettu arvoon true                                              |
| `"rotationOffset"`        | block  | Määrittää näkymän kiertokulman asteina min- ja max-arvojen mukaan.<br />- Se sisältää avaimet `minValue`, `maxValue` ja `invalidValue` (valinnainen)<br />- Jos tieto on pienempi tai yhtä suuri kuin `minData`, näkymä kiertyy `minValue` astetta, ja jos tieto on suurempi tai yhtä suuri kuin `maxData`, näkymä kiertyy `maxValue` astetta<br />Huomaa, että kierto toimii vain, jos näkymässä `rotationOffset` on asetettu arvoon true                                                       |
| `"dynValue"`*             | block  | Määrittää dynValue-muunnoksen min–max-alueelta min- ja max-arvoihin.<br />- Se sisältää avaimet `minValue`, `maxValue` ja `invalidValue` (valinnainen)<br />- Jos tieto on pienempi tai yhtä suuri kuin `minData`, lähetetty dynValue on minValue (muunnettuna double-arvoksi), ja jos tieto on suurempi tai yhtä suuri kuin `maxData`, laskettu dynValue on maxValue (muunnettuna double-arvoksi)<br />Huomaa, että muunnos toimii vain, jos näkymässä avain `dynValue` on asetettu arvoon true |
| `"minValue"`              | int    | näkymään käytettävä tulosarvo (avain on käytössä vain leftOffset-, topOffset- tai rotationOffset-lohkossa)                                                                                                                                                                                                                                                                                                                                                                                                         |
| `"maxValue"`              | int    | näkymään käytettävä tulosarvo (avain on käytössä vain leftOffset-, topOffset- tai rotationOffset-lohkossa)                                                                                                                                                                                                                                                                                                                                                                                                         |
| `"invalidValue"`          | int    | näkymään käytettävä tulosarvo, jos tieto on virheellinen (avain on käytössä vain leftOffset-, topOffset- tai rotationOffset-lohkossa)                                                                                                                                                                                                                                                                                                                                                                              |
| `"invalidImage"`          | string | `resource_filename`, jota käytetään ImageView-näkymässä tai TextView-näkymän taustana, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                   |
| image*1_to_n*           | string | `resource_filename` kuva, jota käytetään jokaisessa askeleessa minDatan (tai sen lähellä) kuvasta `"image1"` maxDatan (tai sen lähellä) kuvaan image*n*<br />Jos lisäät esimerkiksi 5 kuvaa (image1–image5), minDatan ja maxDatan välinen alue jaetaan 5 askeleeseen, ja tiedon arvon mukaan näytetään vastaava kuva                                                                                                                                                                                         |
| `"invalidFontColor"`      | string | Hallitsee fontColor-askeleita, jos tieto on virheellinen<br />`"#RRGGBB"` tai `"#AARRGGBB"`: väri, jota käytetään, jos vastaanotettu tieto on virheellinen (voi olla läpinäkyvä, jos AA=00)                                                                                                                                                                                                                                                                                                                  |
| fontColor*1_to_n*       | string | Hallitsee fontColor-askeleita<br />`"#RRGGBB"` tai `"#AARRGGBB"`: väri jokaiselle askeleelle minDatan (tai sen lähellä) arvosta `"fontColor1"` maxDatan (tai sen lähellä) arvoon fontColor*n*                                                                                                                                                                                                                                                                                                                |
| `"invalidColor"`          | string | Hallitsee taustan värin tai kuvan värin askeleita, jos tieto on virheellinen<br />`"#RRGGBB"` tai `"#AARRGGBB"`: väri, jota käytetään, jos vastaanotettu tieto on virheellinen (voi olla läpinäkyvä, jos AA=00)                                                                                                                                                                                                                                                                                              |
| color*1_to_n*           | string | Hallitsee taustan värin tai kuvan värin askeleita<br />`"#RRGGBB"` tai `"#AARRGGBB"`: väri jokaiselle askeleelle minDatan (tai sen lähellä) arvosta `"color1"` maxDatan (tai sen lähellä) arvoon color*n*                                                                                                                                                                                                                                                                                                    |
| `"invalidTextSize"`       | int    | Hallitsee tekstin koon askeleita, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| textsize*1_to_n*        | int    | Hallitsee tekstin kokoa jokaisessa askeleessa minDatan (tai sen lähellä) arvosta `"textsize1"` maxDatan (tai sen lähellä) arvoon textsize*n*                                                                                                                                                                                                                                                                                                                                                                       |
| `"invalidLeftOffset"`     | int    | Hallitsee leftOffset-askeleita, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| leftOffset*1_to_n*      | int    | Hallitsee leftOffset-arvoa jokaisessa askeleessa minDatan (tai sen lähellä) arvosta `"leftOffset1"` maxDatan (tai sen lähellä) arvoon leftOffset*n*<br />Huom.: voidaan käyttää dynPrefin kanssa näkymän siirtämiseen, kun toinen näkymä on piilossa...                                                                                                                                                                                                                                                      |
| `"invalidTopOffset"`      | int    | Hallitsee topOffset-askeleita, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| topOffset*1_to_n*       | int    | Hallitsee topOffset-arvoa jokaisessa askeleessa minDatan (tai sen lähellä) arvosta topOffset1 maxDatan (tai sen lähellä) arvoon topOffset*n*<br />Huom.: voidaan käyttää dynPrefin kanssa näkymän siirtämiseen, kun toinen näkymä on piilossa...                                                                                                                                                                                                                                                             |
| `"invalidRotationOffset"` | int    | Hallitsee rotationOffset-askeleita, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| rotationOffset*1_to_n*  | int    | Hallitsee rotationOffset-arvoa jokaisessa askeleessa minDatan (tai sen lähellä) arvosta rotationOffset1 maxDatan (tai sen lähellä) arvoon rotationOffset*n*                                                                                                                                                                                                                                                                                                                                                        |
| `"invalidTextvalue"`*     | string | Hallitsee textvalue-arvoa, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| textvalue*1_to_n* *     | string | Hallitsee textvalue-arvoa jokaisessa askeleessa minDatan (tai sen lähellä) arvosta textvalue1 maxDatan (tai sen lähellä) arvoon textvalue*n*<br />Huom.: voi sisältää muotoilumerkkijonon, jos `"dynValue"` on asetettu näkymässä arvoon true                                                                                                                                                                                                                                                                |

**Avain lisätty Custom Watchface V2.0:ssa tai uudemmassa (saatavilla AAPS 3.3.0 wear apk:ssa tai uudemmassa)*

(cwf-reference-dyndata-key-values)=

### DynData-avainten arvot

| Avaimen arvo                                                                                | avain    | kommentti                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"sgv"`<br/>`"sgv_Ext1"` *<br>`"sgv_Ext2"` *                                    | valueKey | oletus minData = 39 mg/dL<br />oletus maxData = 400 mg/dL<br />- Huomaa, että todellinen maxData riippuu sensoristasi ja että sisäiset arvot ovat aina mg/dL-yksiköissä                                                             |
| `"sgvLevel"`<br/>`"sgvLevel_Ext1"` *<br/>`"sgvLevel_Ext2"` *                    | valueKey | oletus minData = -1 (hypo)<br />oletus maxData = 1 (hyper)<br />jos verensokeri on tavoitealueella = 0                                                                                                                              |
| `"direction"`<br/>`"direction_Ext1"` *<br/>`"direction_Ext2"` *                 | valueKey | oletus minData = 1 (kaksoisnuoli alas)<br />oletus maxData = 7 (kaksoisnuoli ylös)<br />vaakanuolen arvo = 4<br />Virhe tai puuttuva tieto = 0                                                                                |
| `"delta"`<br/>`"delta_Ext1"` *<br/>`"delta_Ext2"` *                             | valueKey | oletus minData = -25 mg/dL<br />oletus maxData = 25 mg/dL<br />- Huomaa, että todelliset min- ja maxData-arvot voivat olla suurempia ja että sisäiset arvot ovat aina mg/dL-yksiköissä                                              |
| `"avg_delta"`<br/>`"avg_delta_Ext1"` *<br/>`"avg_delta_Ext2"` *                 | valueKey | oletus minData = -25 mg/dL<br />oletus maxData = 25 mg/dL<br />- Huomaa, että todelliset min- ja maxData-arvot voivat olla suurempia ja että sisäiset arvot ovat aina mg/dL-yksiköissä                                              |
| `"tempTarget"`*<br/>`"tempTarget_Ext1"` *<br/>`"tempTarget_Ext2"` *             | valueKey | oletus minData = 0 (profiilin tavoite)<br />oletus maxData = 2 (tilapäinen tavoite)<br />Loop on säätänyt tavoitetta = 1<br/>Oletus tai puuttuva tieto = 0                                                                    |
| `"reservoir"`*<br/>`"reservoir_Ext1"` *<br/>`"reservoir_Ext2"` *                | valueKey | oletus minData = 0 U<br />oletus maxData = 500 U                                                                                                                                                                                          |
| `"reservoirLevel"`*<br/>`"reservoirLevel_Ext1"` *<br/>`"reservoirLevel_Ext2"` * | valueKey | oletus minData = 0 (normaali väri)<br/>oletus maxData = 2 (kiireellinen väri)<br/>Varoitusväri = 1                                                                                                                                  |
| `"uploader_battery"`                                                                        | valueKey | oletus minData = 0 %<br />oletus maxData = 100 %                                                                                                                                                                                          |
| `"rig_battery"`<br/>`"rig_battery_Ext1"` *<br/>`"rig_battery_Ext2"` *           | valueKey | oletus minData = 0 %<br />oletus maxData = 100 %                                                                                                                                                                                          |
| `"timestamp"`<br/>`"timestamp_Ext1"` *<br/>`"timestamp_Ext2"` *                 | valueKey | oletus minData = 0 min<br />oletus maxData = 60 min                                                                                                                                                                                       |
| `"loop"`<br/>`"loop_Ext1"` *<br/>`"loop_Ext2"` *                                | valueKey | oletus minData = 0 min<br />oletus maxData = 28 min<br />- Huomaa, että tilanuolet ovat vihreitä alle 14 min ja punaisia yli 14 min. Jos lisäät 2 kuvaa, voit korvata tilan taustan omilla kuvillasi oletusarvoilla min- ja maxData |
| `"day"`                                                                                     | valueKey | oletus minData = 1<br />oletus maxData = 31                                                                                                                                                                                               |
| `"day_name"`                                                                                | valueKey | oletus minData = 1<br />oletus maxData = 7                                                                                                                                                                                                |
| `"month"`                                                                                   | valueKey | oletus minData = 1<br />oletus maxData = 12                                                                                                                                                                                               |
| `"week_number"`                                                                             | valueKey | oletus minData = 1<br />oletus maxData = 53                                                                                                                                                                                               |

**Avain lisätty Custom Watchface V2.0:ssa tai uudemmassa (saatavilla AAPS 3.3.0 wear apk:ssa tai uudemmassa)*

(cwf-reference-dynpref-keys)=

### DynPref-avaimet

| Avain            | tyyppi | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"dynPref"`      | block  | määrittää lohkon, jossa ovat kaikki näkymissä käytettävät dynaamisen asetuksen lohkot. Yleensä viimeisen näkymän tai dynData-lohkon jälkeen.<br />Kaikkia tämän lohkon sisällä määritettyjä avaimia käytetään avaimen arvona näkymälohkossa:<br />`"dynPref": { dynPref blocks }`<br />ja jokainen lohko määritetään omalla nimellä ja sen sisällä olevilla avaimilla:<br />`"customName": { one dynPref block }`                                                                                                  |
| `"dynPref"`      | string | *Näkymälohkon sisällä*<br />käytettävän dynPref-lohkon nimi (yleensä sama kuin siihen liittyvän näkymän avain tai siihen liittyvä asetus).                                                                                                                                                                                                                                                                                                                                                                                           |
| `"dynPref"`      | string | *dynPref-lohkoon sisältyvän osittaisen dynData-lohkon sisällä*<br />sen dynPref-lohkon nimi, jolla dynData-lohko täydennetään. Näin voit muokata dynData-lohkoa useiden asetusten mukaan                                                                                                                                                                                                                                                                                                                                             |
| `"dynPrefColor"` | string | tämä avain koskee vain päälohkoa, jossa ovat kaikki päävärit (highColor, midColor, lowColor, kuvaajan värit...). käytät sitä, jos haluat muokata päävärejä asetusten mukaan                                                                                                                                                                                                                                                                                                                                                                |
| `"prefKey"`      | string | määrittää asetusavaimen arvon, jolla käyttäjän asetukset haetaan (katso alla [PrefKey-arvot](#cwf-reference-prefkey-values)). Tätä avainta pitää käyttää `dynPref`-lohkon sisällä.<br />Asetusavaimen mukaan `dynPref`-lohkossa pitää sitten olla yhtä monta avainta kuin prefKey-avaimella on arvoja.<br />Huomaa, että useimmiten asetukset ovat totuusarvoja (”Boolean”), joten dynPref-lohkosta löytyy yleensä nämä kaksi dynData-lohkoa: <br />`"true": { dynData Block },`<br />`"false": { dynData Block }` |
| `"true"`         | block  | useimmat asetukset asettavat totuusarvon `"true"` tai `"false"`. Määrität dynData-lohkon, jota käytetään, jos käyttäjän valitsema asetus on true.<br />Huomaa, että jos lohkossa on myös avain `"dynPref":`, dynData-lohko yhdistetään toiseen lohkoon. Näin voit muokata esimerkiksi väriä yhden asetuksen mukaan ja tekstin kokoa toisen asetuksen mukaan                                                                                                                                                                          |
| `"false"`        | block  | useimmat asetukset asettavat totuusarvon `"true"` tai `"false"`. Määrität dynData-lohkon, jota käytetään, jos käyttäjän valitsema asetus on false.<br />Huomaa, että jos lohkossa on myös avain `"dynPref":`, dynData-lohko yhdistetään toiseen lohkoon. Näin voit muokata esimerkiksi väriä yhden asetuksen mukaan ja tekstin kokoa toisen asetuksen mukaan                                                                                                                                                                         |

(cwf-reference-prefkey-values)=

### PrefKey-arvot

Kaikkia yllä olevan luvun [Asetusavaimet](#cwf-reference-preference-keys) avaimia voi käyttää näkymän parametrien muokkaamiseen

Voit myös käyttää näitä alla olevia lisäavaimia, jotka sisältyvät AAPS (Custom) -kellotaulun omiin parametreihin:

| Avain                 | tyyppi  | kommentti                                                                                                                                                                                                                                                                                                                                                            |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"key_units"`         | boolean | *true*: jos AAPS:ssä valittu yksikkö on mg/dL<br />*false*: jos AAPS:ssä valittu yksikkö on mmol/L                                                                                                                                                                                                                                                             |
| `"key_dark"`          | boolean | *true*: tumma tausta<br />*false*: vaalea tausta<br />Huom.: tätä parametria käytetään usein aiemmissa AAPS-kellotauluissa (AAPS, AAPS V2...)                                                                                                                                                                                                            |
| `"key_match_divider"` | boolean | *true*: erotin sisältyy AAPS:ään, AAPS v2 -kellotaulut eivät näy<br />*false*: erotin sisältyy AAPS:ään, AAPS v2 -kellotaulut näkyvät<br />Huom.: tätä asetusta yhdistetään usein Tumma-asetukseen (käyttämällä avainta `dynPref` lohkossa `dynData`), jotta tekstin väri (ja tausta) asetetaan samaksi tai vastakkaiseksi kuin Tumma-parametrin väri... |
