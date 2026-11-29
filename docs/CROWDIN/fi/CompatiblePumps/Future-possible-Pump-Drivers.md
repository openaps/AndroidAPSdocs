# Tulevat (mahdolliset) pumput

Tämä on luettelo joistakin markkinoilla olevista pumpuista, niiden tuesta muissa loop-järjestelmissä ja niiden tilasta AAPS:ssä. Lopussa on tietoa siitä, mitä pumpulta vaaditaan, jotta se on ”loop-kelpoinen”.

    {contents} Sisällysluettelo
    :depth: 1
    :local: true

## Pumput, joiden AAPS-integraatio on työn alla

**Tulossa pian:** näiden pumppujen ajurit ovat kehitteillä, ja ne toimivat jo testiversioissa.

Omnipod 5 ([Kotisivu](https://www.omnipod.com/))

![Omnipod 5 -ajuri on kehitteillä](../images/future-pumps/omnipod5-driver.png)

Katso sivulta [Omnipod 5](../CompatiblePumps/Omnipod5.md), miten kehitteillä oleva ajuri toimii.

Tandem: t:Mobi ([Kotisivu](https://www.tandemdiabetes.com/))

![Tandem t:Mobi -ajuri on kehitteillä](../images/future-pumps/tandem-mobi-driver.png)

## Pumput, joita voi käyttää loopin kanssa

### Kaleido ([Kotisivu](https://www.hellokaleido.com/))

**Loop-tila:** Pumppu on loop-ehdokas, mutta sen protokolla ei ole toistaiseksi tiedossa. Valmistaja ei ole kiinnostunut avoimesta lähdekoodista.

**AAPS:n laitteistovaatimus:** ei mitään. Siinä näyttää olevan Bluetooth.

### Tandem: t:slim X3 ([Kotisivu](https://www.tandemdiabetes.com/about-us/pipeline))

**Loop-tila:** Mahdollinen tuleva loop-ehdokas. Toiveena on, että t:slim X3:a voisi ohjata kokonaan puhelimesta, mikä mahdollistaisi AAPS-tuen, mutta aikataulu ja ominaisuudet ovat vielä tuntemattomia.

**AAPS:n laitteistovaatimus:** ei mitään. Siinä odotetaan olevan Bluetooth.

**Kommentit:** Ei vielä julkaistu. t:slim X3 näyttää siirtyvän Tandemin tiekartalla toistuvasti t:Mobin (myös letkuttoman version) ja Sigin (yrityksen patch-pumppu) taakse.

### Twiist ([Kotisivu](https://www.twiist.com/))

**Loop-tila:** Loop-ehdokas.

**AAPS:n laitteistovaatimus:** ei mitään. Siinä on Bluetooth.

### Willcare-insuliinipumppu ([Kotisivu](http://shinmyungmedi.com/en/))

**Loop-tila:** Tällä hetkellä se ei ole loop-ehdokas, mutta yrityksen henkilökunta otti meihin yhteyttä, ja he ovat kiinnostuneita tekemään pumpusta loop-kelpoisen (siitä näyttää puuttuvan vain profiilin haku- ja asetuskomennot).

**AAPS:n laitteistovaatimus:** ei mitään. Siinä näyttää olevan Bluetooth.

**Kommentit:** Koska yritys on kiinnostunut integroinnista AAPS:ään, se saattaa tehdä toteutuksen itse.

### Ypsopump ([Kotisivu](https://www.ypsomed.com/))

**Loop-tila:** Loop-ehdokas. Yhteisö on selvittänyt pumpun Bluetooth-protokollan takaisinmallinnuksella (reverse engineering), joten sen kanssa viestiminen on periaatteessa mahdollista.

**AAPS:n laitteistovaatimus:** ei mitään. Siinä on Bluetooth.

**Kommentit:** Ypsopump suojaa Bluetooth-viestintänsä vahvalla kolmannen osapuolen salauksella. Sen kanssa työskentely on teknisesti vaativaa, minkä vuoksi luotettavan ajurin tekeminen ja ylläpito on vaikeaa. Tuotantokäyttöön valmista AAPS-ajuria ei vielä ole.

## Pumput, joita ei enää myydä (yritykset lopettaneet toimintansa)

### Animas Vibe

### Animas Ping

### Cellnovo

### Accu-Chek Insight

**Kommentit:** Tuki päättyi maaliskuussa 2025.

## Pumput, joita ei voi käyttää loopin kanssa

### Medtronic Bluetooth

**Kommentit:** Medtronic [vetäytyi](https://www.tidepool.org/blog/tidepool-loop-partner-update-ace-pumps).

### Tandem: t:slim X2 ([Kotisivu](https://www.tandemdiabetes.com/))

**Kommentit:** Tandemin Bluetooth-protokolla on selvitetty takaisinmallinnuksella, mutta t:slim X2:lla voi antaa vain boluksia – basaalin annostelua ei voi ohjata –, joten sitä ei voi käyttää turvallisesti loopin kanssa. Tämä tuskin muuttuu, ellei Tandem salli X2:n täyttä ohjausta puhelimesta, mikä tulee todennäköisemmin vasta t:slim X3:n myötä.

### Accu-Chek Solo

**Kommentit:** Yhteisö ei ole onnistunut viestimään Solo-pumpun kanssa.

## Vaatimukset, jotta pumppua voi käyttää loopin kanssa

**Edellytys**

- Pumpun on tuettava jonkinlaista etäohjausta. (BT, radiotaajuus jne.)
- Protokolla on murrettu, dokumentoitu tms.

**Vähimmäisvaatimus**

- Tilapäisen basaalitason asettaminen
- Tilan hakeminen
- Tilapäisen basaalitason peruminen

**Oref1:lle (SMB) tai bolusten antamiseen:**

- Boluksen antaminen

**Hyvä olla**

- Boluksen peruminen
- Basaaliprofiilin hakeminen (lähes pakollinen)
- Basaaliprofiilin asettaminen (hyvä olla)
- Historiatietojen lukeminen 

**Muut (ei pakollisia, mutta hyvä olla)**

- Jatketun boluksen antaminen
- Jatketun boluksen peruminen
- Historiatietojen lukeminen
- Päivän kokonaisinsuliiniannoksen (TDD) lukeminen

### Muiden pumppujen tuki

Jos haluat tietää jonkin muun pumpun tilanteen, ota meihin yhteyttä Discordissa.