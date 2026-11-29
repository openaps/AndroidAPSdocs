(Sensitivity-detection-and-COB-sensitivity-detection)=

# Herkkyyden tunnistus

## Herkkyysalgoritmi

**AAPS** tarjoaa tällä hetkellä 3 herkkyyden tunnistusmallia:

* Sensitivity AAPS
* Sensitivity WeightedAverage
* Sensitivity Oref1

### Sensitivity AAPS

Herkkyys lasketaan samalla tavalla kuin Oref1:ssä, mutta voit määrittää, kuinka pitkältä ajalta taaksepäin tarkastellaan. Hiilihydraattien vähimmäisimeytyminen lasketaan asetuksissa määritetystä hiilihydraattien enimmäisimeytymisajasta.

### Sensitivity WeightedAverage

Herkkyys lasketaan poikkeamien painotettuna keskiarvona. Voit määrittää, kuinka pitkältä ajalta taaksepäin tarkastellaan. Uudemmilla poikkeamilla on suurempi painoarvo. Hiilihydraattien vähimmäisimeytyminen lasketaan asetuksissa määritetystä hiilihydraattien enimmäisimeytymisajasta. Tämä algoritmi seuraa herkkyyden muutoksia nopeimmin.

(SensitivityDetectionAndCob-sensitivity-oref1)=

### Sensitivity Oref1

Herkkyys lasketaan viimeisten 8 tunnin tiedoista tai viimeisimmästä kanyylin vaihdosta alkaen, jos se on tehty alle 8 tuntia sitten. Hiilihydraatit (jos ne eivät ole imeytyneet) poistetaan laskennasta asetuksissa määritetyn ajan jälkeen. Vain Oref1-algoritmi tukee ilmoittamattomia aterioita (UAM). Tämä tarkoittaa, että ajat, joina on havaittu UAM, jätetään herkkyyslaskennan ulkopuolelle. Jos siis käytät SMB:tä UAM:n kanssa, sinun on valittava Oref1-algoritmi, jotta se toimii oikein. Lisätietoja UAM:sta on [Super Micro Bolus (SMB)](#Open-APS-features-super-micro-bolus-smb) -osiossa.

Oref1 on suositeltu vaihtoehto: se on ainoa, joka pystyy tunnistamaan UAM:n ja toimimaan uudemman algoritmin, [OpenAPS SMB:n](#Open-APS-features-super-micro-bolus-smb), kanssa.

## Samanaikaiset hiilihydraatit

Sensitivity AAPS- ja WeightedAverage-algoritmien ja toisaalta Oref1:n välillä on merkittävä ero, kun useat ateriat menevät päällekkäin.

* Oref1 olettaa, että vain yksi ateria imeytyy kerrallaan: toinen ateria alkaa imeytyä vasta, kun ensimmäinen on imeytynyt kokonaan.
* Sensitivity AAPS ja WeightedAverage alkavat laskea imeytymistä heti, kun syötät hiilihydraatit. Jos aktiivisia aterioita on useampi kuin yksi, hiilihydraattien vähimmäisimeytyminen mukautuu aterian koon ja enimmäisimeytymisajan mukaan. Vähimmäisimeytyminen on näin ollen suurempi kuin Oref1:ssä.