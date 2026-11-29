# DanaR

*Nämä ohjeet koskevat sovelluksen ja pumpun asetuksia, jos sinulla on DanaR. Jos sinulla on sen sijaan vuonna 2017 julkaistu DanaRS, katso sivu [DanaRS-insuliinipumppu](./DanaRS-Insulin-Pump.md).*

## Pumpun ominaisuudet AAPS:n kanssa

* Viestii **AAPS**:n kanssa puhelimen oman Bluetoothin kautta, ilman erillistä viestintälaitetta.
* Aikavyöhykkeen ja kesäajan muutokset eivät vaadi erityistoimia, koska pumppu ei käytä omaa historiaansa.

## Käyttöönotto

* Siirry pumpulla kohtaan Main Menu > Setting > User Option
* Ota käyttöön ”8. Extended Bolus”

![DanaR-pumppu](../images/danar1.png)

* Siirry kohtaan Main Menu > Setting > Discovery
* Siirry puhelimen asetuksissa Bluetoothiin, hae lähellä olevia laitteita, valitse DanaR-pumppusi sarjanumero ja syötä salasana (pariksi yhdistämisen salasana on 0000). Jos DanaR ei näy haussa, käynnistä puhelin uudelleen, ota DanaR:n paristo pois, aseta se takaisin ja tee nämä kaksi vaihetta uudelleen.

* Avaa **AAPS**:ssä vasemman yläkulman **valikko** (☰), siirry kohtaan **Kokoonpano** > **Pumppu** ja valitse oma DanaR-tyyppisi (**DanaR**, **DanaR Korean** tai **DanaRv2**).
  
  ![Kokoonpano > Pumppu ja DanaR-lisäosat](../images/v4/Configuration/configuration_pump_list_1.png)

* Avaa pumppunäkymä: napauta DanaR-kortin **Avaa lisäosa** (tai siirry kohtaan **Hallinta** > **Pumppu**).

* Napauta **Pariksi yhdistäminen**. Pariksi yhdistämisen näkymässä: 
  * Syötä pumpun salasana kohtaan **Pumpun salasana** (oletussalasana on 1234).
  * Napauta kohdassa **Valitse pariksi yhdistetty laite** DanaR-pumppusi sarjanumeroa. Jos luettelo on tyhjä, napauta **Avaa Bluetooth-asetukset** ja yhdistä pumppu ensin puhelimeen pariksi (katso edellinen vaihe). Kun palaat **AAPS**:ään, pumppu näkyy luettelossa. Jos se ei näy, napauta päivityskuvaketta.
  * Napauta **Pariksi yhdistäminen**. **AAPS** muodostaa yhteyden pumppuun ja tarkistaa salasanan.
* Voit muuttaa ajurin asetuksia napauttamalla DanaR-kortin **Asetukset** kohdassa **Kokoonpano** > **Pumppu**: 
  * **Bolusnopeus** (DanaR ja DanaRv2): muuta boluksen oletusnopeutta (12 s/U, 30 s/U tai 60 s/U).
  * **Käytä jatkettuja boluksia, kun yli 200 %** (DanaR ja DanaR Korean): ota tämä käyttöön, jos haluat **AAPS**:n sallivan yli 200 %:n basaalitason. Huomaa, että tällöin et voi käyttää loopia suurilla TBR:illä, kun käytät jatkettuja boluksia ruokailuun.
* Aseta pumpun basaalin askelkooksi 0,01 U/h
* Aseta pumpun boluksen askelkooksi 0,1 U. **AAPS** lukee boluksen askelkoon pumpulta ja käyttää sitä jokaisessa boluksessa.
* Ota jatketut bolukset käyttöön pumpulla

## Aikavyöhykkeet matkoilla Dana R -pumpun kanssa

Tietoa aikavyöhykkeiden ylittämisestä matkoilla on kohdassa [Aikavyöhykkeet matkoilla pumppujen kanssa](#timezone-traveling-danarv2-danars).

## Mistä saat apua

DanaR-ajurin kehittää yhteisö **vapaaehtoisvoimin**. Ennen kuin pyydät apua:

1. **Lue** tämän dokumentaation asiaa koskeva kohta ja varmista, miten ominaisuuden on tarkoitus toimia.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md).
3. **Ilmoita viasta**: hae ensin [olemassa olevista ilmoituksista (issues)](https://github.com/nightscout/AndroidAPS/issues); jos ongelmaasi ei ole listattu, avaa [uusi ilmoitus](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).

Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, **AAPS**-versio sekä selkeä kuvaus ongelmasta (mikä muuttui ja milloin se viimeksi toimi).