# Aikavyöhykkeen vaihto ja kesäaika

Kun puhelimen aikavyöhyke vaihtuu, **AAPS** laskee **IOB**:n, basaalin ja herkkyyden menneelle ajalle uudelleen alusta noin 10 sekuntia muutoksen jälkeen. Tämän aikana päänäkymän kuvaajien ja arvojen päivittyminen voi kestää hetken.

(timezone-traveling-with-pumps)=

## Aikavyöhykkeen vaihto: Omnipod Dash

* Päivitä pumpun tila kohdassa **Hallinta → Pumppu**
* Valitse tilapäisesti toinen **profiili** ja vaihda sitten takaisin alkuperäiseen tai haluamaasi **profiiliin**

## Aikavyöhykkeen vaihto: DanaR, korealainen DanaR

Aikavyöhykkeen vaihtaminen puhelimessa ei aiheuta ongelmia, koska pumpun historiaa ei käytetä

(timezone-traveling-danarv2-danars)=

## Aikavyöhykkeen vaihto: DanaRv2, DanaRS, Dana-i

Nämä pumput vaativat erityistä huolellisuutta, koska **AAPS** käyttää pumpun historiaa, mutta pumpun tallenteissa ei ole aikavyöhykemerkintää. **Tämä tarkoittaa, että jos vaihdat puhelimen aikavyöhykettä, tallenteet luetaan eri aikavyöhykkeellä ja ne tulevat kahteen kertaan.**

Tämän välttämiseksi on kaksi vaihtoehtoa:

### Vaihtoehto 1: Pidä kotiaika ja siirrä profiilia ajassa

* Kytke puhelimen asetuksista pois 'Automatic date and time' (aikavyöhykkeen vaihto käsin).

* Puhelimen on pidettävä kotisi normaaliaika koko matkan ajan.

* Siirrä **profiiliasi** ajassa kotiajan ja kohteen ajan erotuksen mukaan.
   
   * Avaa [profiilinäkymä](#ProfileSwitch-manage-v4) napauttamalla päänäkymässä **profiilin** nimeä
   * Valitse **profiilisi** ja napauta **▶ Aktivoi**
   * Aseta '**Ajansiirto**' (aikasiirto) kohteesi mukaan ja napauta **Aktivoi**.
   
   ![Profiilin vaihto ajansiirrolla](../images/v4/Profiles/ProfileSwitchTimeShift2.png)
   
   * esim. Wien -> New York: **profiilin vaihto** +6 tuntia
   * esim. Wien -> Sydney: **profiilin vaihto** -8 tuntia

### Vaihtoehto 2: Poista pumpun historia

* Kytke puhelimen asetuksista pois 'Automatic date and time' (aikavyöhykkeen vaihto käsin)

Kun nouset koneesta:

* sammuta pumppu
* vaihda aikavyöhyke puhelimessa
* sammuta puhelin, käynnistä pumppu
* tyhjennä pumpun historia
* vaihda pumpun aika
* käynnistä puhelin
* anna puhelimen yhdistää pumppuun ja hienosäätää aika

(timezone-traveling-insight)=

## Aikavyöhykkeen vaihto: Insight

Ajuri säätää pumpun ajan automaattisesti puhelimen aikaan.

Insight tallentaa historiaan myös sen hetken, jolloin aikaa muutettiin, sekä mistä (vanhasta) ajasta mihin (uuteen) aikaan. Näin **AAPS** pystyy määrittämään oikean ajan kellonajan muutoksesta huolimatta.

Se voi aiheuttaa epätarkkuuksia **TDD**-arvoihin (päivän kokonaisinsuliiniannos). Sen ei kuitenkaan pitäisi olla ongelma.

Insightin käyttäjän ei siis tarvitse huolehtia aikavyöhykkeen tai kellonajan muutoksista. Tähän sääntöön on yksi poikkeus: Insight-pumpussa on pieni sisäinen paristo, joka pitää kellon ym. käynnissä sillä aikaa, kun vaihdat ”oikeaa” paristoa. Jos pariston vaihto kestää liian kauan, tämän sisäisen pariston virta loppuu, kello nollautuu ja sinua pyydetään syöttämään aika ja päivämäärä uuden pariston asettamisen jälkeen. Tällöin kaikki ennen pariston vaihtoa tallennetut merkinnät jätetään pois AAPS:n laskennasta, koska oikeaa aikaa ei voida määrittää luotettavasti.

## Aikavyöhykkeen vaihto: Accu-Chek Combo

[Combo-ajuri](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) säätää pumpun ajan automaattisesti puhelimen aikaan. Combo ei pysty tallentamaan aikavyöhykkeitä, vain paikallisen ajan, ja juuri sen ajuri ohjelmoi pumppuun. Lisäksi se tallentaa aikavyöhykkeen AAPS:n paikallisiin asetuksiin, jotta pumpun paikallinen aika voidaan muuntaa täydeksi aikaleimaksi, jossa on aikavyöhykkeen siirtymä. Käyttäjän ei tarvitse tehdä mitään; jos Combon aika poikkeaa liikaa puhelimen nykyisestä ajasta, pumpun aika säädetään automaattisesti.

Huomaa kuitenkin, että tämä vie jonkin aikaa, koska sen voi tehdä vain remote-terminal-tilassa, joka on yleensä hidas. Tämä on Combon rajoitus, jota ei voi kiertää.

## Aikavyöhykkeen vaihto: Medtrum

Ajuri säätää pumpun ajan automaattisesti puhelimen aikaan.

Aikavyöhykkeen vaihto säilyttää historian ennallaan, vain TDD voi muuttua. Puhelimen ajan muuttaminen käsin voi aiheuttaa ongelmia historiassa ja **IOB**:ssä. Jos muutat aikaa käsin, tarkista **IOB** huolellisesti.

Kun aikavyöhyke tai aika vaihtuu, käynnissä olevat **TBR**:t pysäytetään.

(time-adjustment-daylight-savings-time-dst)=

## KESÄAIKA (DST)

Ajan säätö kesäaikaa varten.

Pumpusta ja CGM-kokoonpanosta riippuen ajan hyppäykset voivat estää **AAPS**:ää toimimasta oikein. Joissakin pumpuissa aikavyöhyke kannattaa säätää hereillä ollessa ennen kesäaikaan siirtymistä eikä yöllä.

### Kesäajan automaattinen säätö useimmissa pumpuissa

* **Loop** kuitenkin poistetaan käytöstä 3 tunniksi kesäaikaan siirtymisen JÄLKEEN (yleensä kello 1:stä alkaen), ja **AAPS** käyttää tällöin **profiilissasi** valittua perusbasaalia. Tämä tehdään turvallisuussyistä – **IOB** voi olla liian suuri, jos ennen kesäaikaan siirtymistä annettu bolus on kirjattu kahteen kertaan.
* Kun kesäaikaan on siirrytty, tee **profiilin vaihto** haluamaasi **profiiliin**, jotta **loop** otetaan käyttöön: napauta profiilin nimeä päänäkymässä ja sitten pyöreää **▶**-painiketta (katso [Profiilin aktivointi](#ProfileSwitch-manage-v4)).
* Saat myös **AAPS**:n päänäkymään ennen kesäaikaan siirtymistä ilmoituksen siitä, että **loop** on poistettu tilapäisesti käytöstä. Tämä viesti näkyy ilman merkkiääntä, värinää tai muuta vastaavaa ääntä.

Jos annat boluksen **AAPS**:n boluslaskurilla, älä käytä **COB**- ja **IOB**-tietoja, ellet ole varma, että ne ovat täysin oikein. Ole varovainen äläkä käytä tätä toimintoa muutamaan tuntiin kesäaikaan siirtymisen jälkeen.

### Kesäaika: Accu-Chek Insight

* Siirtyminen kesäaikaan tapahtuu automaattisesti. Toimia ei tarvita.

### Kesäaika: Accu-Chek Combo

* Siirtyminen kesäaikaan tapahtuu automaattisesti. Toimia ei tarvita.

### Kesäaika: Medtrum

* Siirtyminen kesäaikaan tapahtuu automaattisesti. Toimia ei tarvita.

### Kesäaika: Omnipod Dash

* Voit joko antaa **AAPS**:n käyttää tilapäisesti perusbasaalia kesäaikaan siirtymisen jälkeen yllä kuvatulla tavalla.
* Tai jos et halua **AAPS**:n käyttävän tilapäisesti perusbasaalia yöllä, voit vaihtaa aikavyöhykkeen kesäaikaan siirtymistä edeltävänä päivänä, jotta yö sujuu häiriöittä. HUOMAA, ETTÄ TÄMÄ VAIHTOEHTO VOI SAADA PODISI VANHENEMAAN ENNENAIKAISESTI. OTA TARVIKKEITA MUKAAN, JOS VALITSET ALLA KUVATUN TOIMINNON.

#### Toimet ennen kellonajan vaihtumista

1. Kytke pois kaikki puhelimen asetukset, jotka asettavat puhelimen aikavyöhykkeen automaattisesti, jotta voit vaihtaa haluamaasi aikavyöhykkeeseen, jossa ei käytetä kesäaikaa. Tämän käyttöönotto riippuu älypuhelimestasi ja Android-versiosta.
   
   * Joissakin puhelimissa on kaksi asetusta: toinen ajan automaattiseen asetukseen (sen kannattaa pitää päällä) ja toinen aikavyöhykkeen automaattiseen asetukseen (se sinun on kytkettävä POIS: **Set automatically** kohdassa **Time zone** alla olevassa kuvakaappauksessa).
   * Valitettavasti joissakin Android-versioissa on vain yksi kytkin, joka ottaa käyttöön sekä ajan että aikavyöhykkeen automaattisen asetuksen. Sinun on kytkettävä tämä toistaiseksi pois.

![Screenshot_20260329-110315 (1)](../images/android_date_time_automatic.png)

2. Etsi aikavyöhyke, jossa on sama aika kuin nykyisessä sijainnissasi, mutta jossa ei käytetä kesäaikaa.
   
   * Luettelo näistä maista on saatavilla osoitteessa [https://greenwichmeantime.com/countries](https://greenwichmeantime.com/countries/)
   * Keski-Euroopan ajassa (CET) tämä voisi olla ”Brazzaville” (Kongo). Vaihda puhelimesi aikavyöhykkeeksi Kongo.

![Screenshot_20260329-111830](../images/android_date_time_manual.png)

3. Päivitä pumppu **AAPS**:ssä ja vaihda haluamaasi **profiiliin**.

4. Tarkista **AAPS**:n **IOB** ja **COB**, ja jos ne ovat epätarkkoja, poista **loop** käytöstä vähintään yhden DIA:n ajaksi tai hiilihydraattien enimmäisimeytymisajan (**Imeytymisen enimmäisaika**) ajaksi sen mukaan, kumpi on pidempi.

5. Toimet kellonajan vaihtumisen jälkeen. Paikalliseen aikavyöhykkeeseen kannattaa palata, kun **IOB** on pieni. Esim. tuntia ennen ateriaa, kuten aamiaista. Mieluiten sekä **COB**:n että **IOB**:n pitäisi olla lähellä nollaa.