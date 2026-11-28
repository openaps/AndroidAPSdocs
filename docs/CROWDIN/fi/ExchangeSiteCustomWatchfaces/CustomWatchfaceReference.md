# Mukautetun kellotaulun viiteopas

Tämä sivu on tarkoitettu uusien kellotaulujen suunnittelijoille. Sivulla luetellaan kaikki avainsanat ja ominaisuudet, joita voit käyttää, kun haluat luoda tai animoida uuden kellotaulun.

- Custom Watchface V2:n uudet ominaisuudet ja avaimet (Wear apk 3.3.0 tai uudempi) löytyvät [täältä](#cwf-reference-new-v2-features)

## Mukautetun kellotaulun muoto

Custom Watchface on avoin muoto, joka on suunniteltu AAPS:lle. Se liittyy uuteen kellotauluun ”AAPS (Custom)”, joka on saatavilla kellossa.

Kellotaulutiedosto on tavallinen zip-tiedosto, mutta jotta se tunnistetaan kellotaulutiedostoksi, zip-tiedostossa pitää olla seuraavat tiedostot:

- Yksi kuvatiedosto, jonka nimi on CustomWatchface (se voi olla bittikarttatiedosto `CustomWatchface.jpg` tai `CustomWatchface.png` tai vektoritiedosto `CustomWatchface.svg`). Tämä tiedosto on pieni kuvake, jonka avulla kellotaulu valitaan, kun napautat painiketta ”Lataa kellotaulu”. Se on myös kuva, joka näkyy AAPS:n Wear-lisäosassa.
- Yksi tiedosto, jonka nimi on `CustomWatchface.json` (katso alla [JSON-rakenne](#cwf-reference-json-structure)). Tämä toinen tiedosto on päätiedosto. Siinä on kaikki tiedot, joita kellotaulun suunnitteluun tarvitaan. Tämän json-tiedoston pitää olla kelvollinen (tämä on luultavasti hankalin kohta, kun muokkaat tiedostoa käsin tekstieditorilla, koska yksi puuttuva tai ylimääräinen pilkku riittää rikkomaan json-muodon). This JSON file must also include a `"metadata"` block with a `"name"` key with not empty value. Tämä on mukautetun kellotaulusi nimi (katso alla [Metatietoasetukset](#cwf-reference-metadata-settings))
- tämän zip-tiedoston pitää olla mahdollisimman pieni (alle noin 500 kt). Jos tämä tiedosto on liian suuri, se estetään eikä sitä lähetetä kelloon.

Zip-tiedostossa voi olla myös joitakin lisäresurssitiedostoja:

- Kiinteät kuvien tiedostonimet, joita käytetään kellotaulun vakionäkymissä (kuten `Background`, `CoverChart`... katso alla [Kiinteiden resurssitiedostojen luettelo](#cwf-reference-list-of-hardcoded-resource-files)). Kaikki nämä tiedostot voivat olla `jpg`-, `png`- tai `svg`-muodossa. mutta useimmille niistä sinun pitää käyttää `png`- tai `svg`-muotoa, jotka tukevat läpinäkyvyyttä (jpg-tiedostot ovat pienempiä kuin png-tiedostot, mutta niissä ei ole läpinäkyvyyttä). Huomaa, että paras laatu pienimmällä koolla saadaan yleensä svg-tiedostoilla (vektorimuoto).
- Additional resource files with free names. Nämä lisätiedostot voivat olla kuvatiedostoja tai fonttitiedostoja (fonteille hyväksytään `ttf`- ja `otf`-muoto). Huomaa, että näiden lisätiedostojen `filename` (ilman tiedostopäätettä) toimii json-tiedostossa avaimen arvona, jolla määritetään, missä tai milloin näitä tiedostoja käytetään.
  - kuvatiedostoja käytetään usein tekstinäkymien taustana tai dynaamiseen animaatioon (esim. akun varaus 0 %:sta 100 %:iin)
  - fonttitiedostojen avulla voit käyttää kellotaulussasi omia fontteja

(cwf-reference-json-structure)=

## JSON-rakenne

JSON files can be edited in Notepad (or notepad++) text editor (prefer notepad++ that recognize JSON and use color formatting)

- se sisältää merkkijonoavaimia `"string_key":` ja avainten arvoja, jotka voivat olla merkkijonoja, kuten `"key value"`, kokonaislukuja, totuusarvoja, kuten `true` tai `false`, tai tietolohkoja.
- each value is separated by a comma `,`
- Tietolohko alkaa merkillä `{`  ja päättyy merkkiin `}`
- the json file is a whole block so it starts by  `{`  and ends by `}`, and inside this file all embedded blocks are associated to a `"key"` that should be unique within the block
- To improve readability of json file, it's generally indented (each new key is on a new line, each new block is shifted on the right by 4 spaces characters)

(cwf-reference-metadata-settings)=

### Metatietoasetukset

Tämä lohko on json-tiedoston ensimmäinen lohko, ja se on pakollinen. It contains all the information associated to this watchface, like the name, the author, the date of creation or update, the author version or the plugin version.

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
To have second_hand colored with default BG color (lowRange, midRange or highRange), you just have to modify the latest line with the keyValue `bgColor`

```json
    "color": "bgColor"
```

(cwf-reference-textview-settings)=

### TextView-asetukset

TextView have more available parameters compare to ImageView: you can tune rotation (integer value in degrees), textsize (integer value in pixel), gravity (to define if text value will be centered (default value), or aligned left or right), set the font, fontStyle and fontColor, and also background color of the TextView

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

- Text editor: My advice is to use NotePad++ (or equivalent) that is a simple text editor, but added value is you can see formatted text with color code, so it's easier to detect errors. any simple text editor will do the job. Since the purpose is to tune json information.
- Kuvankäsittelyohjelma (bittikartta ja/tai vektori)
  - Jos käytät bittikarttaa
    - Kuvankäsittelyohjelman pitää tukea läpinäkyvyyttä (tarvitaan kaikissa kuvissa taustan päällä) ja png-muotoa (jos käytät bittikarttakuvia)
    - Taustakuva voi olla jpg-muodossa (pienempi kuin png)
    - Image editor should allow you to measure in pixel graphical objects (can be a simple square) (top, left, width, height)
    - Image editor should be able to show you colors with RRGGBB code in hexadecimal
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

The easiest way to work is to have phone connected to the computer, and work with two specific folders:

- yksi resurssienhallinta auki kansiossa, jossa ovat kaikki tiedostot (json, bittikarttakuvat, vektorikuvat, fontit) ja niiden lisäksi CustomWatchface.zip-tiedosto
- toinen resurssienhallinta (tai sopivasti avattu kansiopuu), jossa on auki kansio Puhelin/AAPS/exports

Näin työskentely on hyvin helppoa: aina kun muokkaat json-tiedostoa tekstieditorilla tai kuvaa kuvankäsittelyohjelmalla (bittikartta tai vektori), sinun pitää vain:

1. tallentaa muutokset kussakin sovelluksessa
2. vetää ja pudottaa kaikki tiedostot CustomWatchface.zip-tiedostoon
3. vetää ja pudottaa CustomWatchface.zip puhelimen kansioon AAPS/exports
4. lähettää CustomWatchface kelloon ja tarkistaa tulos

### Kellotaulun mukauttamisen aloittaminen

First step you will have to define a watchface Name (necessary to select it easily for testing), and start to tune metadata keys at the beginning of json file

Sitten sinun pitää päättää, mitä tietoja haluat näyttää, eli mitkä näkymät ovat näkyvissä ja mitkä piilossa.

- näytätkö sekunnit vai et?
- haluatko suunnitella analogisen kellon vai digitaalisen kellon (tai molemmat...)

Nyt voit alkaa muokata json-tiedostoa: aseta kunkin näkymän avaimen `"visibility":` arvoksi `"visible"` tai `"gone"` (sen mukaan, haluatko pitää näkymän vai et)

You can also start to tune approximately top, left margin and width height values to start organizing the watchface (these values will be tuned later using image editor)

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

- `"#00000000"`is completely transparent, and `"#FF000000"` is completely opaque ( so  `"#FF000000"` is equivalent to  `"#000000"`)

Voit myös käyttää erityistä avaimen arvoa `"bgColor"`, jolloin käytetään automaattisesti yleisissä parametreissa määritettyjä värejä `"highColor"`, `"midColor"` ja `"lowColor"` verensokeriarvon mukaan:

- `"fontColor": "bgColor",` asettaa näkymän fontin värin automaattisesti verensokeriarvon mukaan
- Huomaa, että näkymät `sgv` (verensokeriarvo) ja `direction` (trendinuoli) käyttävät automaattisesti yleisissä parametreissa asetettuja verensokerin värejä (jos haluat näille 2 näkymälle eri värit, sinun pitää käyttää edistynyttä [dynData](#cwf-reference-dyndata-feature)-ominaisuutta yhden askeleen värillä...)

Lisätietoja ImageView-näkymistä ja avaimesta `"color":` on alla omassa luvussaan [Kuvan värin muokkaaminen](#cwf-reference-tune-image-color).

### Kiinteiden kuvien lisääminen

helpoin tapa aloittaa kellotaulun muokkaaminen on lisätä zip-tiedostoon kuvia, joilla on tietyt nimet (katso [Kiinteiden resurssitiedostojen luettelo](#cwf-reference-list-of-hardcoded-resource-files))

- Kuvan pitää olla `.jpg`-, `.png`- tai `.svg`-muodossa. but be careful, jpg doesn't manage transparency, so should be only used for background layer. For all intermediate layers (cover_chart, cover_plate, hands) use either `.png`or `.svg` image

- Jos sinulla on vektorikuvien muokkausohjelma (esimerkiksi Illustrator), käytä mieluummin tätä muotoa. Se tuottaa pieniä tekstitiedostoja, joiden tiedostopääte on `.svg`, ja paras laatu.
- Käytä tarkalleen oikeaa tiedostonimeä (myös isot ja pienet kirjaimet)

Now if you want a dedicated background image, you only have to include within the zip file a file named `Background.jpg` (without changing anything else). Send the zip file to the watch and check the result!

Jos haluat mukauttaa analogisen kellon näkymiä hour_hand, minute_hand tai second_hand, lisää vain tiedostot `HourHand.png` (tai `HourHand.svg`), `MinuteHand.png` ja `SecondHand.png`.

- nämä kuvat kiertyvät automaattisesti kuvan keskipisteen ympäri, joten kuvien pitää näyttää aikaa 00:00:00 (ja ”koko ruudun” analogiselle kellolle käytä kokoa 400 x 400 px sijainnilla ylhäältä 0 ja vasemmalta 0)

Huomaat myös [Kiinteiden resurssitiedostojen luettelosta](#cwf-reference-list-of-hardcoded-resource-files), että jokaiselle kuvanäkymälle on kaksi kiinteää lisätiedostonimeä `High` ja `Low` (voit esimerkiksi lisätä zip-tiedostoon muut kuvat nimillä `BackgroundHigh.jpg` ja `BackgroundLow.jpg`). silloin kuva vaihtuu automaattisesti verensokeritasosi mukaan (tavoitealueella, hyper tai hypo). Katso esimerkkinä AIMICO-kellotaulu.

(cwf-reference-tune-image-color)=

### Kuvan värin muokkaaminen

Avaimella `"color"` voi muokata kuvan oletusväriä:

- taustanäkymässä se asettaa taustan värin (oletus musta)
- cover_plate-näkymässä (yksinkertainen numerotaulu) tai viisareissa se vaihtaa oletuskuvan (valkoinen) annettuun väriin (myös `"bgColor"`)

When you apply `"color"` key on a bitmap image (`.jpg` or `.png`), color will apply an interesting effect on color saturation. Tunnistat siis edelleen bittikarttakuvasi.

Lopuksi: `.svg`-kuvatiedostoon avaimella `"color"` ei ole vaikutusta. Vektoritiedostojen väri on kiinteä osa kuvaa. Jos haluat vaihtaa värejä, sinun pitää lisätä useita `svg`-tiedostoja ja vaihtaa niitä edistyneellä [dynData](#cwf-reference-dyndata-feature)-ominaisuudella

### Lisäfonttien käyttäminen TextView-näkymissä

Wear apk:ssa on jo valmiina useita oletusfontteja (katso fonttiavaimet luvusta [Avainten arvot](#cwf-reference-key-values)). But if you want to use additional fonts not available as default, you can include additional fonts within zip file:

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
  - TBR can be shown as percentage (small width, but also as absolute values much wider)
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

DynData is the most powerful feature if you want to include some animation within you watchface, according to some internal values (like BG value, BG level, delta, % of battery... see list of available data [here](#cwf-reference-dyndata-key-values))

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

#### Background management

First, concerning BG value image, no choice here, it can only be in the background layer (otherwise it will be in front of the chart view and chart will not be visible!). Meidän pitää siis yhdistää verensokeriarvo taustaan ja sitten kiertää taustakuvaa verensokeriarvon mukaan.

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
`"dynData":` key will define which block should be used to define the animation (value, range, conversion...) here this block was named "rotateSgv" (choose an explicit name when you use this feature),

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

Lohkossa `"rotateSgv"` kahdella lisäavaimella (`"minData":` ja `"maxData":`) asetetaan pienin ja suurin arvo: 30 ja 330. With these min and max values, we will be able to directly use data value (without any conversion) to rotate background in degrees. Tässä tilanteessa kaikki yli 330 mg/dL:n verensokeriarvot rajataan arvoon 330, joka on kuvan yläraja.

#### Chart management

Kuvaajan oletustausta on läpinäkyvä. Jotta taustakuvan verensokeriasteikko peittyy, kuvaajaan pitää lisätä oma taustakuva (tässä kuvassa ovat Steampunk-kellotaulun yleiset varjot). The link to chartBackground.jpg file is done with `"background":` key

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

#### Avg delta management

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

Then we will use a series of images, starting from `"image1":` to `"image8":`. Annettujen kuvien määrä määrittää askelten määrän arvojen `minData` ja `maxData` välillä.

- `image1` määrittää kuvan, joka näytetään, kun avg_delta on yhtä suuri tai lähellä arvoa `minData`, ja suurimmalla numerolla oleva kuva (tässä `image8`) määrittää kuvan, joka näytetään, kun avg_delta on yhtä suuri tai lähellä arvoa `maxData`
- between -20mgdl and 20mgdl, the overall range is 40mgdl, divided by 8 (number of images provided), we will have 8 steps of 5mgdl
- Nyt voimme yhdistää taustakuvat avg_delta-arvoon alkaen pienimmistä arvoista: välillä -20 ja -15 sekä välillä -15 ja -10 käytämme asteikkona kuvaa  `steampunk_gauge_mgdl_20`, sitten välillä -10 ja -5 kuvaa `steampunk_gauge_mgdl_10` ja niin edelleen aina väliin +15 ja +20 asti, jossa käytämme taas taustakuvaa `steampunk_gauge_mgdl_20`

(cwf-reference-dynamic-rotation-management)=

**freetext2–freetext4**

For these views we will combine dynamic images and rotation feature explained before:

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
Here each view is dedicated to a specific scale (so is linked to a dedicated dynData block), you can also notice that `"rotationOffset":` key is enabled for these 3 views.Now take a look on the first dynData block:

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
Here, even if dynamic range will be used only between -5 and +5 avg_delta data, it's important to keep the overall range of -20, +20mgdl to ensure that the pointer will be synchronize with the background during scale switches. That's why we keep the same overall range than for `avgDeltaBackground`  and the same number of steps (8 images).

Huomaa, että sekä `"invalidImage"` että useat `"imagexx"`-avaimet saavat avaimen arvon `"null"` (se voi olla mikä tahansa merkkijono, jota ei ole tiedostonimenä zip-tiedostossa). Kun tiedostonimeä ei löydy, näkymän taustakuva on läpinäkyvä. Asetus varmistaa siis, että osoitin näkyy vain askelissa 4 ja 5 (keskimääräinen delta välillä -5 mg/dL ja +5 mg/dL) eikä näy tämän alueen ulkopuolella.

Nyt näemme uuden lohkon `"rotationOffset":`, jonka sisällä on kaksi avainta `"minValue":` ja `"maxValue":`. These values are used to make the conversion between internal data (in mgdl), and the angle rotation we want to have.

- Steampunk-kellotaulu on suunniteltu niin, että osoittimen kierto on enintään -30 asteesta 30 asteeseen. Asteikon mukaan (tässä -5 mg/dL:stä 5 mg/dL:iin) haluamme siis näille arvoille 30 astetta. Koska `minData` ja `maxData` ovat 4 kertaa suurempia, vastaavat minValue- ja maxValue-arvot ovat 4 * 30 astetta eli -120 ja +120 astetta. Mutta kaikilla kierroilla, jotka ovat yli tai alle +-30 astetta, osoitin on piilossa (kuvaa ei näy), ja osoitin näkyy vain arvoilla -5 ja +5 mg/dL välillä... Juuri niin kuin tässä halutaan.

The other dynData blocks are defined the same way to tune `"avgDelta10"`and `"avgDelta20"`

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

Within Steampunk, we have two sets of images according to units: `background` image that will have BG scale and will turn according to BG value. ja `freeText1`, jossa on dynaaminen asteikko avgDelta-arvon mukaan. Jotta yksi kellotaulu näyttää automaattisesti oikeat yksiköt, kuva pitää valita valitun yksikön mukaan.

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

Note that the "HardCoded" file name for Background image is now replaced by a dynamic image that will be the same whatever the BG value (`Background_mgdl.png`file if key_units is "true", `Background_mmol.png` if key_units is false), and we also include an `"invalidImage"` key to always have a background image even if no data has been received from the phone.

#### Eri asetusten yhdistäminen dynPrefissä: AAPS V2

Most of the time, when you set a preference, it's not to get "dynamic behavior", but only the results according to what you select, but within dynPref, it's considered as a dynamic feature...

- kun `dynData`-lohkossa määrität yhden kokonaisen parametrilohkon (kuvat, fontColor, Color, ...), `dynPref`-lohkolla voit yhdistellä kutakin parametria jonkin tietyn asetuksen mukaan.
- Here we will see how match divider preference will be associated to dark preference to show when it's enabled (true) white text on black background on dark watchface (dark parameter true) or black text on white background on light watchface (dark false)...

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

Lets now take a look on items included into the "divider banner" (in example below `"basalRate"` view linked to `"matchDivider"` dynPref view):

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
Then within dynPref block, you can see that Match divider parameter (`key_match_divider` key), include the 2 blocks "true" and "false", but these two blocks are only used to define that view will use either "dark" dynBlock (so exactly the same background and text color than the otherviews outside the banner), or "white" dynBLock that will set opposite colors for background and text...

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



Then we will see a third example with iob views (`iob1` and `iob2`), where we will use smaller text for detailed iob and bigger text for total iob:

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

Then "dark" dynPref block will be used to set color and fontColor

Tässä esimerkissä iob1-näkymälle käytetään tätä dynData-lohkoa, jos yksityiskohtainen IOB on käytössä ja Tumma on käytössä:

```text
{
    "color1": "#000000",
    "fontColor1": "#FFFFFF",
    "textsize1": 24
},
```

So the text will be in white on black background and the size 24 will replace default size of 19 set into the view

Saman iob1-näkymän dynData-lohko, kun yksityiskohtainen IOB ei ole käytössä ja Tumma ei ole käytössä, on:

```text
{
    "color1": "#FFFFFF",
    "fontColor1": "#000000"
},
```

Nyt teksti on mustaa valkoisella taustalla, ja sen koko on 19

#### Vinkkejä dynPrefin käyttöön

- You can combine as many pref than you want, but be careful, the number of blocks to describe can increase very fast (it's exponential): if you chain 3 parameters and you want to define all situations, you will have 8 blocks to describe, if each parameter has only 2 values...
- Be careful to not build "infinite loop" (for example if dynpref1 block should be completed by dynpref2 block that should be completed by dynpref1 block...). Tässä tapauksessa dynPref-lohkoja pidetään virheellisinä...
- Do not forget to include the numeric index after the key (when you use for example `"textsize"`key within a view, you will have to use `"textsize1"`within the dynPref  value block, because it's a "dynData" format, so linked to value with a single step in this case)
- Yhdelle näkymälle pitää asettaa vain yksi avain `"valueKey"`. Jos lopullinen `dynData`-lohko rakennetaan useista `dynPref`-lohkoista, älä lisää useita `"valueKey"`-avaimia  (ja niihin liittyviä avaimia `"minData"`, `"maxData"`, ...)

(cwf-reference-new-v2-features)=

### CustomWatchface V2:n uudet ominaisuudet (AAPS V3.3.0 tai uudempi)

Huomaa, että näitä uusia ominaisuuksia tai näkymiä käyttävät kellotaulut tarvitsevat uusimman wear apk:n, joka on rakennettu AAPS:n versiosta 3.3.0.

If you use a zip "v2" with a watch that includes CustomWatchface V1, you will have missing information or wrong content into the watchface.

CustomWatchface V2 sisältää nämä uudet ominaisuudet:

- [Uusi status-näkymä](#cwf-reference-new-status-feature)
- [Uusi tilapäisen tavoitteen näkymä (TempTarget)](#cwf-reference-new-temp-target-feature)
- [Uusi säiliön tason näkymä (Reservoir Level)](#cwf-reference-new-reservoir-level-feature)
- [New Formatting Feature](#cwf-reference-new-formating-feature)
- [Show External data for Follower](#cwf-reference-show-external-datas) (up to 3 set of data within one single Watchface, for AAPS, AAPSCLIENT and AAPSCLIENT2)

(cwf-reference-new-status-feature)=

#### Uusi status-näkymä

Tämän näkymän avain on `"status"`, ja siihen liittyvä lohko sisältyy automaattisesti pohjaan, joka viedään wear apk:sta ”Custom Watchface V2” (rakennettu AAPS:n versiosta 3.3.0 tai uudemmasta)

Tämä näkymä oli mukana aiemmissa kellotauluissa AAPS (NoChart), AAPS (BigChart) ja AAPS (Large), ja se sisältää merkkijonoarvon (joka rakennetaan wear apk:ssa).

These previous watchfaces have been removed and replaced by 3 new custom watchfaces in AAPS 3.3.0.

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

Note that this view is also available for external data (see [below](#cwf-reference-show-external-datas)) with `"tempTarget_Ext1"` and  `"tempTarget_Ext2"` keys (View and DynData)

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

Note that this view is also available for external data (see [below](#cwf-reference-show-external-datas)) with `"reservoir_Ext1"`, `"reservoir_Ext2"`, `"reservoirLevel_Ext1"` and  `"reservoirLevel_Ext2"` keys (View and DynData).

(cwf-reference-new-formating-feature)=

#### New Formatting feature for DynData or DynPref

You can now manage a custom formatting of raw values received by the watch and included in [dyndata key value table](#cwf-reference-dyndata-key-values) below.

Tämän ominaisuuden toiminnan havainnollistamiseksi otetaan esimerkiksi AAPS (Large) -kellotaulu ja katsotaan tuloksia ”aika sitten -arvon” mukaan ja sen mukaan, onko uusi ”status”-näkymä näkyvissä vai ei:

![AAPS (Large)](../images/CustomWatchface_6.jpg)

- Ensimmäisessä kuvakaappauksessa vasemmalla status-näkymä on näkyvissä (IOB, yksityiskohtainen IOB ja BGI), joten aikaleiman näyttämiseen on käytettävissä vain 1/3 rivistä (hyvin tiivis tieto `1'`, ja lähettävän laitteen akun tieto `U: 55%`)
- Toisessa kuvakaappauksessa `status`-näkymä on nyt piilotettu kellon parametreissa, joten tilaa on paljon aikaleiman ja lähettävän laitteen akun koko otsikon näyttämiseen (`1 minute ago` ja `Uploader : 55%`)
- Kolmannessa kuvakaappauksessa oikealla kellossa on täsmälleen sama asetus, mutta nyt aikaleima on muuttunut ja on yli ”1”. now the custom watchface is able to show the label updated with plural management (`2 minutes ago`)

I will not explain below how the whole views are managed within zip file (positioning of each view according to different settings), but I will only focus on the way we manage formatting feature and associated dynamic value within AAPS (Large) watchface.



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

- `false`: raw value will be use as it is without any limitation or conversion
- `true`: raaka-arvo muunnetaan (käyttäen dynData-lohkon avaimia `minData` ja `maxData` sekä dynDatassa määritettyjä arvoja `minValue` ja `maxValue`)

For this watchface, raw values are used without any conversion, so for both views, `"dynValue"` key as been set to `false`.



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

The formatting string is included into `"textvalue1"` key (`"textvalue1"`, `"textvalue2"`, etc keys are linked to `"textvalue"` key that could be included into `view` block)

- `"textvalue"`  key can be used with formatting information within the view block (in this situation format will be static, whatever the value or the settings)
- If you want to modify formatting information according to settings or values, then all dynData feature can be applied, and the dedicated keys are `"invalidTextValue"` key (without "formatting information" because value is not valid) and `"textvalue1"`, `"textvalue2"`... (and as many values that you want to manage steps between minData and maxData)
- muilla `"dynPref"`-avaimilla määritetään muut lohkot sijainnin ja värin vaihtelulle näkyvien näkymien sekä asetusten Tumma ja Taustan värinen erotin mukaan

Concerning now the formatting string, syntax is the following: `%[flags][width][.precision]f`

- `%` is the beginning of a formatting, `f` is the end and should be used for Double value conversion.
  - Note that if you want to use `%` character within your string, you will have to use `%%` to specify that it's not a formatting string but percentage character.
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
- here if `status` view is visible (so  `"key_show_loop_status"` key is `true`), a single format is used (`"textvalue1"`), with `'`  as "unit"
- jos  `status`-näkymä on piilossa, käytössä on 2 eri muotoa: yksi arvoille 0 tai 1 yksikössä ja toinen muoto arvoille 2 ja yli monikossa
  - `"minData"` ja `"maxData"` määrittävät alueen ja varmistavat, että vaihto yksiköstä monikkoon tapahtuu arvojen 1 ja 2 välillä
  - Huomaa, että `"maxData"` (kokonaisluku) on asetettu arvoon 3 eikä 2, koska järjestelmän käsittelemä Double-tieto ei ole kokonaisluku. Siksi arvo, joka on vähän yli tai alle 1, voi saada yksikkö- tai monikkomuodon, vaikka kokonaisluvuksi pyöristettynä arvo on 1.

- For `timestamp` view, it's important to set `"dynValue"` key to `false`,  otherwise because of formatting (singular/plural), all values above 3 will be limited to `3 minutes ago` with conversion using `maxData`...



**Additional comment concerning formatting feature**

- muista, että ainoat käytettävissä olevat dynaamiset arvot ovat ne, jotka on lueteltu [täällä](#cwf-reference-dyndata-key-values)
- All `BG` values are in mgdl unit, if you want to use formatting feature to show values in mmol units, you will have to manage mgdl to mmol conversion. Within a `dynData` or `dynPref` block, the key that should be used to name the block that will include `"minValue"`and `"maxValue"` for value conversion should be named `"dynValue": { ...  }`. (katso [DynData-avaimet](#cwf-reference-dyndata-keys))
- If within a view you want to use a static formatting string, with `"textvalue"` key to define format, and `"dynValue"` key to define usage of dynamic value, then you will have to also use a `"dynData"` or a `"dynPref"`block (even if empty), to be able to use formatting feature.
- `"textvalue1"`, `"textvalue2"` to textvalue*n* can be used without formatting feature to replace double value step by a dedicated text label (for example with `"day_name"` key value and  seven steps to define custom name of the dayx of the week, ... )

- Koko dokumentaatio on sivulla [Class Formatter](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html)

(cwf-reference-show-external-datas)=

#### Show External data for Follower

Custom Watchface voi nyt näyttää samassa kellotaulussa enintään 3 tietojoukkoa: AAPS, AAPSCLIENT ja AAPSCLIENT2

Tämän ominaisuuden käyttäminen edellyttää, että:

- have at least 2 of the 3 following apps installed in phone (AAPS, AAPSCLIENT, AAPSCLIENT2)
- otat AAPSCLIENTissa ja/tai AAPSCLIENT2:ssa käyttöön asetuksen ”Jaa tiedot kelloon” (Broadcast data), jotta tiedot lähetetään pääsovellukseen, joka synkronoidaan CustomWatchfacen kanssa (AAPS tai AAPSCLIENT)
- Use a CustomWatchface that implement Views with Key including `_Ext1` or `_Ext2` (see [Key and KeyValue reference](#cwf-reference-key-and-keyvalue-reference) below)

Note that if main app in phone is AAPSCLIENT and secondary app which broadcast data is AAPSCLIENT2, you will have to enable `Switch external data in watchface` parameter within Custom Watchface dedicated parameter if you use a watchface which use standard views and Ext1 additional views (Ext1 is linked to AAPSCLIENT and Ext2 is linked to AAPSCLIENT2)

Additionally three new views (`"patient_name"` , `"patient_name_Ext1"`  and `"patient_name_Ext2"` *) have been added to be able to automatically include patient name (set within AAPS preferences) within watchface (see example below)

![CustomWatchface_7](../images/CustomWatchface_7.png)

(cwf-reference-key-and-keyvalue-reference)=

## Avainten ja avainten arvojen viite

(cwf-reference-list-of-metadata-keys)=

### Metatietoavainten luettelo

(cwf-reference-list-of-standard-metadata-keys)=

#### Vakiotietojen metatietoavainten luettelo

| Avain              | Kommentti                                                                                                      |
| ------------------ | -------------------------------------------------------------------------------------------------------------- |
| `"name"`           | Mukautetun kellotaulun nimi                                                                                    |
| `"author"`         | Tekijän tai tekijöiden nimi tai nimimerkki                                                                     |
| `"created_at"`     | Creation (or update) date, be careful `/` is a special character, so if you use it for the date put `\`before |
| `"cwf_version"`    | Kellotaululisäosa, joka on yhteensopiva kellotaulusi suunnittelun kanssa                                       |
| `"author_version"` | Tekijä voi ilmoittaa tässä kellotaulunsa version                                                               |
| `"comment"`        | Vapaa teksti, jolla voi antaa tietoja kellotaulusta tai kertoa sen rajoituksista                               |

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
| `"key_show_week_number"`      | true if your design requires `week_number` information                                                                                                                                                                                                                                                             |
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
| `"lowBatColor"`          | `"#E53935"`(default Dark Red): Color of `uploader_battery` when value is low (below 30%)                                                                                                                                             |
| `"carbColor"`            | `"#FB8C00"`(oletus oranssi): hiilihydraattipisteiden väri kuvaajassa                                                                                                                                                                 |
| `"basalBackgroundColor"` | `"#0000FF"`(oletus tummansininen): TBR-käyrän väri kuvaajassa                                                                                                                                                                        |
| `"basalCenterColor"`     | `"#64B5F6"`(oletus vaaleansininen): bolus- tai SMB-pisteiden väri kuvaajassa                                                                                                                                                         |
| `"gridColor"`            | `"#FFFFFF"`(oletus valkoinen): kuvaajan viivojen ja asteikon tekstin väri                                                                                                                                                            |
| `"pointSize"`            | 2 (oletus): kuvaajan pisteiden koko (1 pienille pisteille, 2 suurille pisteille)                                                                                                                                                     |
| `"enableSecond"`         | false (oletus): määrittää, näyttääkö kellotaulu sekunnit näkymissä `time`, `second` tai `second_hand`. on tärkeää, että näkymien näkyvyys ja tämä yleinen asetus sopivat yhteen. Asetus sallii aikatiedon päivittämisen joka sekunti |
| `"dayNameFormat"`        | "E" (default): from "E" to "EEEE" specify dayname format (number, short name, full name)                                                                                                                                             |
| `"monthFormat"`          | "MMM" (oletus): "M"–"MMMM" määrittää kuukauden muodon (numero, lyhyt nimi, koko nimi)                                                                                                                                                |

(cwf-reference-list-of-hardcoded-resource-files)=

### Kiinteiden resurssitiedostojen luettelo

Useimmissa kuvissa päätteillä High ja Low voi muokata kuvaa verensokeritason mukaan (tavoitealueella, hyper tai hypo)

| Tiedostonimet                                                   | Kommentti                                                                                                                                                                     |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CustomWatchface                                                 | Kuva, joka näytetään kellotaulun valinnassa ja Wear-lisäosassa                                                                                                                |
| Background,<br />BackgroundHigh,<br />BackgroundLow | ei mitään (oletus musta): taustakuva. background is always visible and default color is black if no image provided. Väriä voi muuttaa kellotaulun suunnitteluun sopivaksi     |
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

Kaikkien yllä olevien tiedostonimien tiedostopääte voi olla `.jpg`, `.png` tai `.svg`. But be careful, `.jpg`doesn't manage transparency (so most of the files should be with .png or .svg to not hide view that are behind...)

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
| `"height"`               | int     | height of view in pixel                                                                                                                                                                              |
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

| Avain          | tyyppi  | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"textsize"`   | int     | fontin koko pikseleinä (muista, että fontissa voi olla ylä- ja alareunus, joten todellinen tekstin koko on yleensä pienempi kuin asetettu pikselimäärä). Note that size should be smaller than view height to not be truncated                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `"gravity"`    | string  | katso avainten arvojen taulukko                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `"font"`       | string  | käytettävissä olevat fontit: katso avainten arvojen taulukko.<br />Voi olla myös fonttitiedoston nimi (ilman tiedostopäätettä) zip-tiedostoon sisältyville fonteille                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `"fontStyle"`  | string  | katso avainten arvojen taulukko                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `"fontColor"`  | string  | Manage color of the font<br />`"#RRGGBB"`: color code in RGB format, hexadecimal values #FF0000 is red<br />`"#AARRGGBB"`: AA include Alpha information (transparency), 00 is transparent, FF is opaque<br />`"bgColor"`: keyValue bgColor is an easy way to use highColor, midColor or lowColor according to BG value                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `"allCaps"`    | boolean | true, jos haluat tekstin isoilla kirjaimilla (lähinnä viikonpäivän tai kuukauden nimi)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `"background"` | string  | `resource_filename` you can include a resource image as background of the text view (resource file will be resized to fit height and width of text view, but keeping image ratio). text value will be in front of background image.<br />- Note that this key can also be used for `chart` view to set a custom background to the chart, in front of background image                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `"color"`      | string  | Manage the color of view Background or tune color of image (if bitmap only)<br />`"#RRGGBB"`: color code in RGB format, hexadecimal values #FF0000 is red<br />`"#AARRGGBB"`: AA include Alpha information (transparency), 00 is transparent, FF is opaque<br />`"bgColor"`: keyValue bgColor is an easy way to use highColor, midColor or lowColor according to BG value<br />- For default embedded image (hand, dial) color will be applied directly, for bitmap image (jpg or png) this will apply a saturation gradient filter on image<br />- For svg this parameter will have no effect (color of svg files cannot be modified)<br />- Note that this key can also be used for `chart` view to set a custom background to the chart, in front of background image |
| `"textvalue"`  | string  | Avain koskee vain asetteluun sisältyviä 4 vapaan tekstin näkymää (freetext1–freetext4). Sillä voit asettaa näytettävän tekstin (se voi olla otsikko tai vain `:`, jos haluat lisätä erottimen tunti- ja minuuttinäkymän väliin...)  
Custom Watchface -lisäosan versiosta v2 (AAPS 3.3) alkaen textvalue-avaimella voi lisätä muotoilumerkkijonon myös muihin tekstinäkymiin (käytetään avaimen `dynValue` ja lohkon `dynData` tai `dynPref` kanssa). esimerkiksi                                                                                                                                                                                                                                                                                                                                            |
| `"dynValue"`*  | boolean | true, jos haluat käyttää raaka-arvoa (double). Useful with `textvalue` key if you want a dedicated format to show value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

**Avain lisätty Custom Watchface V2.0:ssa tai uudemmassa (saatavilla AAPS 3.3.0 wear apk:ssa tai uudemmassa)*

(cwf-reference-imageview-keys)=

#### ImageView-avaimet

| Avain     | tyyppi | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| --------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"color"` | string | Manage the color of view Background or tune color of image (if bitmap only)<br />`"#RRGGBB"`: color code in RGB format, hexadecimal values #FF0000 is red<br />`"#AARRGGBB"`: AA include Alpha information (transparency), 00 is transparent, FF is opaque<br />`"bgColor"`: keyValue bgColor is an easy way to use highColor, midColor or lowColor according to BG value<br />- For default embedded image (hand, dial) color will be applied directly, for bitmap image (jpg or png) this will apply a saturation gradient filter on image<br />- For svg this parameter will have no effect (color of svg files cannot be modified)<br />- Note that this key can also be used for `chart` view to set a custom background to the chart, in front of background image |

(cwf-reference-chartview-keys)=

#### ChartView-avaimet

| Avain          | tyyppi | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `"color"`      | string | Manage the color of view Background or tune color of image (if bitmap only)<br />`"#RRGGBB"`: color code in RGB format, hexadecimal values #FF0000 is red<br />`"#AARRGGBB"`: AA include Alpha information (transparency), 00 is transparent, FF is opaque<br />`"bgColor"`: keyValue bgColor is an easy way to use highColor, midColor or lowColor according to BG value<br />- For default embedded image (hand, dial) color will be applied directly, for bitmap image (jpg or png) this will apply a saturation gradient filter on image<br />- For svg this parameter will have no effect (color of svg files cannot be modified)<br />- Note that this key can also be used for `chart` view to set a custom background to the chart, in front of background image |
| `"background"` | string | `resource_filename` you can include a resource image as background of the text view (resource file will be resized to fit height and width of text view, but keeping image ratio). text value will be in front of background image.<br />- Note that this key can also be used for `chart` view to set a custom background to the chart, in front of background image                                                                                                                                                                                                                                                                                                                                                                                                                                  |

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

| Avain                     | tyyppi | kommentti                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"dynData"`               | block  | määrittää lohkon, jossa ovat kaikki näkymissä käytettävät dynaamisen tiedon lohkot. yleensä viimeisen näkymän jälkeen.<br />Kaikkia tämän lohkon sisällä määritettyjä avaimia käytetään avaimen arvona näkymälohkossa:<br />`"dynData": { dynData blocks }`<br />ja jokainen lohko määritetään omalla nimellä ja sen sisällä olevilla avaimilla:<br />`"customName": { one dynData block }`                                                                                           |
| `"valueKey"`              | string | käytettävän dynaamisen tiedon nimi (yleensä sama kuin siihen liittyvän näkymän avain).<br />Jos sitä ei ole, oletuksena käytetään sen näkymän arvoja, joka käyttää tätä lohkoa. <br />voit esimerkiksi määrittää yhden lohkon akun varauksen prosenttiarvon mukauttamiseen ilman valueKey-avainta ja käyttää sitten samaa lohkoa näkymien uploader_battery ja rig_battery mukauttamiseen                                                                                                        |
| `"minData"`               | int    | specify the minimum value to take into account for AAPS data : for example if value is sgv (unit mgdl internally), if minData is set to 50, all bg values below 50mgdl will be set to 50.<br />- Note that minData and maxData will be used to calculate dynamic values (in pixel or in degrees).                                                                                                                                                                                                       |
| `"maxData"`               | int    | specify the maximum value to take into account for AAPS data : for example if value is sgv (unit mgdl internally), if maxData is set to 330, all bg values above 330mgdl will be set to 330.                                                                                                                                                                                                                                                                                                                  |
| `"leftOffset"`            | block  | Specify the horizontal shift of the view according to min and max values in pixels.<br />- It includes `minValue` key, `maxValue` key and `invalidValue` key (optional)<br />- If data is below or equal minData, then the view will be shifted to minValue pixels, and if data is above or equal to maxData, then the view will be shifted to maxValue pixels<br />Note that to apply this shift, `leftOffset` should be set to true within the view                                       |
| `"topOffset"`             | block  | Specify the vertical shift of the view according to min and max values in pixels.<br />- It includes `minValue` key, `maxValue` key and `invalidValue` key (optional)<br />- If data is below or equal minData, then the view will be shifted to minValue pixels, and if data is above or equal to maxData, then the view will be shifted to maxValue pixels<br />Note that to apply this shift topOffset should be set to true within the view                                             |
| `"rotationOffset"`        | block  | Specify the rotation angle in degrees of the view according to min and max values.<br />- It includes `minValue` key, `maxValue` Key and `invalidValue` key (optional)<br />- If data is below or equal `minData`, then the view will rotate by `minValue` degrees, and if data is above or equal to `maxData`, then the view will rotate by `maxValue` degrees<br />Note that to apply this rotation, `rotationOffset` should be set to true within the view                               |
| `"dynValue"`*             | block  | Specify the dynValue conversion from min and max range to min and max values.<br />- It includes `minValue` key, `maxValue` Key and `invalidValue` key (optional)<br />- If data is below or equal `minData`, then the dynValue sent will be minValue (converted to double) , and if data is above or equal to `maxData`, then the dynValue calculated will be maxValue (converted to double)<br />Note that to apply this conversion, `dynValue` key should be set to true within the view |
| `"minValue"`              | int    | näkymään käytettävä tulosarvo (avain on käytössä vain leftOffset-, topOffset- tai rotationOffset-lohkossa)                                                                                                                                                                                                                                                                                                                                                                                                    |
| `"maxValue"`              | int    | näkymään käytettävä tulosarvo (avain on käytössä vain leftOffset-, topOffset- tai rotationOffset-lohkossa)                                                                                                                                                                                                                                                                                                                                                                                                    |
| `"invalidValue"`          | int    | näkymään käytettävä tulosarvo, jos tieto on virheellinen (avain on käytössä vain leftOffset-, topOffset- tai rotationOffset-lohkossa)                                                                                                                                                                                                                                                                                                                                                                         |
| `"invalidImage"`          | string | `resource_filename`, jota käytetään ImageView-näkymässä tai TextView-näkymän taustana, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                              |
| image*1_to_n*           | string | `resource_filename` kuva, jota käytetään jokaisessa askeleessa minDatan (tai sen lähellä) kuvasta `"image1"` maxDatan (tai sen lähellä) kuvaan image*n*<br />Jos lisäät esimerkiksi 5 kuvaa (image1–image5), minDatan ja maxDatan välinen alue jaetaan 5 askeleeseen, ja tiedon arvon mukaan näytetään vastaava kuva                                                                                                                                                                                    |
| `"invalidFontColor"`      | string | Manage fontColor steps if the data is invalid<br />`"#RRGGBB"` or `"#AARRGGBB"`: Color to use if an invalid data is received (can be transparent if AA=00)                                                                                                                                                                                                                                                                                                                                              |
| fontColor*1_to_n*       | string | Manage fontColor steps<br />`"#RRGGBB"` or `"#AARRGGBB"`: color to use for each step between minData (or close to minData) with `"fontColor1"` and maxData (or close to maxData) with fontColor*n*                                                                                                                                                                                                                                                                                                      |
| `"invalidColor"`          | string | Manage background color or image color steps if the data is invalid<br />`"#RRGGBB"` or `"#AARRGGBB"`: Color to use if an invalid data is received (can be transparent if AA=00)                                                                                                                                                                                                                                                                                                                        |
| color*1_to_n*           | string | Manage background color or image Color steps<br />`"#RRGGBB"` or `"#AARRGGBB"`: color to use for each step between minData (or close to minData) with `"color1"` and maxData (or close to maxData) with color*n*                                                                                                                                                                                                                                                                                        |
| `"invalidTextSize"`       | int    | Hallitsee tekstin koon askeleita, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| textsize*1_to_n*        | int    | Hallitsee tekstin kokoa jokaisessa askeleessa minDatan (tai sen lähellä) arvosta `"textsize1"` maxDatan (tai sen lähellä) arvoon textsize*n*                                                                                                                                                                                                                                                                                                                                                                  |
| `"invalidLeftOffset"`     | int    | Hallitsee leftOffset-askeleita, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| leftOffset*1_to_n*      | int    | Manage leftOffset to use for each step between minData (or close to minData) with `"leftOffset1"` and maxData (or close to maxData) with leftOffset*n*<br />Note, can be used with dynPref to shift a view when another is hidden...                                                                                                                                                                                                                                                                    |
| `"invalidTopOffset"`      | int    | Hallitsee topOffset-askeleita, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| topOffset*1_to_n*       | int    | Hallitsee topOffset-arvoa jokaisessa askeleessa minDatan (tai sen lähellä) arvosta topOffset1 maxDatan (tai sen lähellä) arvoon topOffset*n*<br />Huom.: voidaan käyttää dynPrefin kanssa näkymän siirtämiseen, kun toinen näkymä on piilossa...                                                                                                                                                                                                                                                        |
| `"invalidRotationOffset"` | int    | Hallitsee rotationOffset-askeleita, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| rotationOffset*1_to_n*  | int    | Hallitsee rotationOffset-arvoa jokaisessa askeleessa minDatan (tai sen lähellä) arvosta rotationOffset1 maxDatan (tai sen lähellä) arvoon rotationOffset*n*                                                                                                                                                                                                                                                                                                                                                   |
| `"invalidTextvalue"`*     | string | Hallitsee textvalue-arvoa, jos tieto on virheellinen                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| textvalue*1_to_n* *     | string | Manage textvalue to use for each step between minData (or close to minData) with textvalue1 and maxData (or close to maxData) with textvalue*n*<br />Note, can include formatting string if `"dynValue"` is set to true within view                                                                                                                                                                                                                                                                     |

**Avain lisätty Custom Watchface V2.0:ssa tai uudemmassa (saatavilla AAPS 3.3.0 wear apk:ssa tai uudemmassa)*

(cwf-reference-dyndata-key-values)=

### DynData-avainten arvot

| Avaimen arvo                                                                                | avain    | kommentti                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"sgv"`<br/>`"sgv_Ext1"` *<br>`"sgv_Ext2"` *                                    | valueKey | oletus minData = 39 mg/dL<br />oletus maxData = 400 mg/dL<br />- Huomaa, että todellinen maxData riippuu sensoristasi ja että sisäiset arvot ovat aina mg/dL-yksiköissä                                                             |
| `"sgvLevel"`<br/>`"sgvLevel_Ext1"` *<br/>`"sgvLevel_Ext2"` *                    | valueKey | oletus minData = -1 (hypo)<br />oletus maxData = 1 (hyper)<br />jos verensokeri on tavoitealueella = 0                                                                                                                              |
| `"direction"`<br/>`"direction_Ext1"` *<br/>`"direction_Ext2"` *                 | valueKey | default minData = 1 (double Down)<br />default maxData = 7 (double Up)<br />flat arrow data = 4<br />Error or missing data = 0                                                                                                |
| `"delta"`<br/>`"delta_Ext1"` *<br/>`"delta_Ext2"` *                             | valueKey | oletus minData = -25 mg/dL<br />oletus maxData = 25 mg/dL<br />- Huomaa, että todelliset min- ja maxData-arvot voivat olla suurempia ja että sisäiset arvot ovat aina mg/dL-yksiköissä                                              |
| `"avg_delta"`<br/>`"avg_delta_Ext1"` *<br/>`"avg_delta_Ext2"` *                 | valueKey | oletus minData = -25 mg/dL<br />oletus maxData = 25 mg/dL<br />- Huomaa, että todelliset min- ja maxData-arvot voivat olla suurempia ja että sisäiset arvot ovat aina mg/dL-yksiköissä                                              |
| `"tempTarget"`*<br/>`"tempTarget_Ext1"` *<br/>`"tempTarget_Ext2"` *             | valueKey | default minData = 0 (Profile Target)<br />default maxData = 2 (Temp Target)<br />Target is adjusted by the loop = 1<br/>Default or missing information = 0                                                                    |
| `"reservoir"`*<br/>`"reservoir_Ext1"` *<br/>`"reservoir_Ext2"` *                | valueKey | default minData = 0 U<br />default maxData = 500 U                                                                                                                                                                                        |
| `"reservoirLevel"`*<br/>`"reservoirLevel_Ext1"` *<br/>`"reservoirLevel_Ext2"` * | valueKey | default minData = 0 (Standard Color)<br/>default maxData = 2 (Urgent Color)<br/>Warning Color = 1                                                                                                                                   |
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
| `"true"`         | block  | useimmat asetukset asettavat totuusarvon `"true"` tai `"false"`. You will specify the dynData block to use if preference selected by user is true.<br />Note that if the block also contains a `"dynPref":`key, the dynData block will be merged with other block. Näin voit muokata esimerkiksi väriä yhden asetuksen mukaan ja tekstin kokoa toisen asetuksen mukaan                                                                                                                                                               |
| `"false"`        | block  | useimmat asetukset asettavat totuusarvon `"true"` tai `"false"`. You will specify the dynData block to use if preference selected by user is false.<br />Note that if the block also contains a `"dynPref":`key, the dynData block will be merged with other block. Näin voit muokata esimerkiksi väriä yhden asetuksen mukaan ja tekstin kokoa toisen asetuksen mukaan                                                                                                                                                              |

(cwf-reference-prefkey-values)=

### PrefKey-arvot

Kaikkia yllä olevan luvun [Asetusavaimet](#cwf-reference-preference-keys) avaimia voi käyttää näkymän parametrien muokkaamiseen

You can also use these additional keys below included into AAPS (Custom) specific parameters:

| Avain                 | tyyppi  | kommentti                                                                                                                                                                                                                                                                                                                                                            |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `"key_units"`         | boolean | *true*: jos AAPS:ssä valittu yksikkö on mg/dL<br />*false*: jos AAPS:ssä valittu yksikkö on mmol/L                                                                                                                                                                                                                                                             |
| `"key_dark"`          | boolean | *true*: to use a dark background<br />*false*: to use a light background<br />Note: this parameter is often used in previous AAPS watchfaces (AAPS, AAPS V2...)                                                                                                                                                                                          |
| `"key_match_divider"` | boolean | *true*: erotin sisältyy AAPS:ään, AAPS v2 -kellotaulut eivät näy<br />*false*: erotin sisältyy AAPS:ään, AAPS v2 -kellotaulut näkyvät<br />Huom.: tätä asetusta yhdistetään usein Tumma-asetukseen (käyttämällä avainta `dynPref` lohkossa `dynData`), jotta tekstin väri (ja tausta) asetetaan samaksi tai vastakkaiseksi kuin Tumma-parametrin väri... |
