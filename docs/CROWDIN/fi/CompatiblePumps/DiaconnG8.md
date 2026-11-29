# Diaconn G8

```{contents} Table of contents
:depth: 1
:local: true
```

## Pumpun ominaisuudet AAPS:n kanssa

* Viestii **AAPS**:n kanssa puhelimen oman Bluetoothin kautta, ilman erillistä viestintälaitetta.
* Kesäajan ja aikavyöhykkeen muutokset on hoidettava käsin.

## Insuliinipumpun yhdistäminen pariksi Bluetoothilla

- Napauta vasemman yläkulman **valikkoa** (☰).

![Valikko, jossa on Kokoonpano-kohta](../images/v4/Configuration/configuration_menu.png)

- Napauta **Kokoonpano** > **Pumppu** ja valitse **Diaconn G8**.

![Kokoonpano > Pumppu ja Diaconn G8 -lisäosa](../images/v4/Configuration/configuration_pump_list_3.png)

Kun se on valittu, **Diaconn G8** -kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![Diaconn G8 -lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/diaconn_g8_enabled.png)

**Asetukset** avaa Diaconn G8 -ajurin asetukset (katso alla [Diaconn G8 -insuliinipumpun asetukset](#diaconn-g8-insulin-pump-option-setting)).

**Avaa lisäosa** (tai **Hallinta** > **Pumppu**) avaa Diaconn G8:n pumppunäkymän. Ennen kuin pumppu on yhdistetty pariksi, näkymä näyttää tältä:

![Diaconn G8:n pumppunäkymä ennen pariksi yhdistämistä](../images/v4/Pumps/diaconn_g8_pump_screen.png)

![kuva](../images/DiaconnG8/DiaconnG8_04.jpg)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä yhdistäminen aloitetaan pumppunäkymän **Yhdistä pariksi** -painikkeesta; **Valittu pumppu** -asetusta ei ole.
```

- Napauta pumppunäkymässä **Yhdistä pariksi**. **Diaconn-pumpun pariksi yhdistäminen** -näkymä avautuu, ja **AAPS** hakee lähellä olevia pumppuja.
- Napauta insuliinipumppusi mallinumeroa, kun se näkyy luettelossa (esimerkiksi **DIACONN-65010**).

![Diaconn-pumpun pariksi yhdistäminen -näkymä hakee pumppuja](../images/DiaconnG8/DiaconnG8_05.png)

- Voit tarkistaa mallinumeron kahdella tavalla:

1. Pumpun takana olevan sarjanumeron (SN) viisi viimeistä numeroa.
2. Paina O-painiketta > Information > BLE > viisi viimeistä numeroa.

![kuva](../images/DiaconnG8/DiaconnG8_06.jpg)

- Kun valitset pumpun, näkyviin tulee ikkuna, joka pyytää PIN-koodia. Viimeistele yhteys syöttämällä pumpun näytössä näkyvä PIN-koodi.

 ![kuva](../images/DiaconnG8/DiaconnG8_07.jpg)

- Kun näkyviin tulee **Pariksi yhdistäminen onnistui!**, palaa pumppunäkymään napauttamalla **OK**.

## Pumpun tilan tarkistus ja lokien synkronointi

- Kun pumppu on yhdistetty, avaa pumppunäkymä (**Hallinta** > **Pumppu**). Siinä näkyy pumpun tila (paristo, säiliö, viimeisin yhteys, viimeisin bolus, basaalitaso ja muuta).
- Napauttamalla **Päivitä** muodostat yhteyden pumppuun, päivität tilan ja synkronoit lokit.
- Napauttamalla **Pumpun historia** näet pumpulta luetut historiatiedot.

![kuva](../images/DiaconnG8/DiaconnG8_08.jpg)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä pumpun tila näkyy pumppunäkymässä (**Hallinta** > **Pumppu**), ja se synkronoidaan **Päivitä**-painikkeella.
```

(diaconn-g8-bluetooth-troubleshooting)=

## Bluetooth-vianmääritys

**Mitä tehdä, jos Bluetooth-yhteys pumppuun on epävakaa.**

### Tapa 1) Käynnistä AAPS uudelleen ja tarkista sitten pumppu uudelleen

- Napauta vasemman yläkulman **valikkoa** (☰).
- Napauta valikon alaosassa **Poistu**.

![Valikko, jonka alaosassa on Poistu-kohta](../images/v4/Configuration/configuration_menu.png)

- Käynnistä **AAPS** uudelleen ja tarkista yhteys pumppuun.

### Tapa 2) Jos ensimmäinen tapa ei auta, katkaise Bluetooth-yhteys ja muodosta se uudelleen.

- Pidä yläosan Bluetooth-painiketta painettuna noin 3 sekuntia.

![kuva](../images/DiaconnG8/DiaconnG8_11.jpg)

- Napauta pariksi yhdistetyn Diaconn G8 -insuliinipumpun kohdalla Setting-painiketta.

![kuva](../images/DiaconnG8/DiaconnG8_12.jpg)

- Pura pariliitos.

![kuva](../images/DiaconnG8/DiaconnG8_13.jpg)

- Avaa **AAPS**:ssä pumppunäkymä (**Hallinta** > **Pumppu**), napauta **Pura pariliitos** ja vahvista **Nollataanko pariliitoksen tiedot?**.
- Toista pumpun yhdistäminen pariksi Bluetoothilla (katso yllä).

## Lisätietoja

(diaconn-g8-insulin-pump-option-setting)=

### Diaconn G8 -insuliinipumpun asetukset

- **Kokoonpano** > **Pumppu** > **Diaconn G8** > **Asetukset**
- Tai napauta pumppunäkymässä (**Hallinta** > **Pumppu**) oikean yläkulman asetuskuvaketta (ratas).

![Diaconn G8 -ajurin asetukset](../images/v4/Pumps/diaconn_g8_settings.png)

- **Bolusnopeus** määrittää, kuinka nopeasti pumppu antaa boluksen.
- Jos **Kirjaa säiliön vaihto** -asetus on käytössä, tiedot lähetetään automaattisesti careportaliin, kun pumpussa tapahtuu ”Insulin Change” -tapahtuma.
- Jos **Kirjaa neulan vaihto** -asetus on käytössä, tiedot lähetetään automaattisesti careportaliin, kun pumpussa tapahtuu ”Site Change” -tapahtuma.
- Jos **Kirjaa letkun vaihto** -asetus on käytössä, tiedot lisätään automaattisesti muistiinpanoksi, kun pumpussa tapahtuu ”Tube Change” -tapahtuma.
- Jos **Kirjaa pariston vaihto** -asetus on käytössä, tiedot lähetetään automaattisesti careportaliin, kun pumpussa tapahtuu ”Battery Change” -tapahtuma. Voit myös kirjata pariston vaihdon itse valitsemalla **Hallinta** > **Pumpun pariston vaihto**. (Huomautus: Ennen pariston vaihtoa pysäytä kaikki käynnissä olevat annostelutoiminnot.)
- **Diaconn-pilvisynkronointi** lähettää pumpun lokit Diaconn Cloudiin.

![Diaconn G8:n toimintovalikko](../images/DiaconnG8/DiaconnG8_15.jpg)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä pariston vaihto kirjataan valitsemalla **Hallinta** > **Pumpun pariston vaihto**; **Toiminnot**-välilehteä ei ole.
```

### Jatkettu bolus -toiminto

- Jatketun boluksen käyttö poistaa closed loopin käytöstä.
- Katso [tältä sivulta](#extended-bolus-and-why-they-wont-work-in-closed-loop-environment), miksi jatkettu bolus ei toimi closed loop -käytössä.

## Mistä saat apua

Diaconn G8 -ajurin kehittää yhteisö **vapaaehtoisvoimin**. Ennen kuin pyydät apua:

1. **Lue** tämän dokumentaation asiaa koskeva kohta ja varmista, miten ominaisuuden on tarkoitus toimia.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md).
3. **Ilmoita viasta**: hae ensin [olemassa olevista ilmoituksista (issues)](https://github.com/nightscout/AndroidAPS/issues); jos ongelmaasi ei ole listattu, avaa [uusi ilmoitus](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).

Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, **AAPS**-versio sekä selkeä kuvaus ongelmasta (mikä muuttui ja milloin se viimeksi toimi).
