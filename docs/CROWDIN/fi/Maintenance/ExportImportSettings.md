# Varmuuskopioiden luominen ja palauttaminen

Kun asennat AAPS:n puhelimeesi, siitä tulee ”lääkinnällinen laite”, johon luotat päivittäin. On erittäin suositeltavaa tehdä varasuunnitelma sen varalle, että puhelimesi rikkoutuu, varastetaan tai katoaa. Siksi on tärkeää varautua kysymällä itseltäsi: ”Entä jos?”

Jotta voit palauttaa AAPS-asetuksesi nykyiseen tai uuteen puhelimeen, on tärkeää säilyttää seuraavat asiat turvallisessa paikassa (eli ei puhelimessasi). Paras käytäntö on säilyttää vähintään kaksi erillistä varmuuskopiota: paikallisella kiintolevyllä, USB-tikulla ja (suositeltavaa) pilvitallennuksessa, kuten Google Drivessa tai Microsoft 365 OneDrivessa. Kun säilytät varmuuskopiot pilvessä, kaikki asetustesi palauttamiseen tarvittava on aina saatavilla puhelimeltasi missä ja milloin tahansa.

Harkitse erillisen varapuhelimen hankkimista ja harjoittele AAPS:n palauttamista varmistaaksesi, että varapuhelin toimii odotetusti. Tämä vaihe antaa sinulle varmuuden siitä, että varasuunnitelmasi toimii ja että voit jatkaa AAPS:n käyttöä sujuvasti, jos pääpuhelimesi ei ole käytettävissä.

```{admonition} Android backups and phone-transfer tools do not carry your AAPS settings
:class: warning
**AAPS** 4.0:sta lähtien asetukset säilytetään puhelimessa salatussa tallennustilassa, eivätkä ne sisälly Googlen varmuuskopioon eivätkä tietojen siirtoon vanhasta puhelimesta uuteen. Asetusten vienti tällä sivulla kuvatulla tavalla on ainoa tapa siirtää ne.
```

Palauttamista varten on tärkeää, että sinulla on käsillä seuraavat asiat:

- **Android Studion keystore-tiedostosi** ja siihen liittyvä **salasana**: tarvitaan AAPS:n .APK-asennustiedoston (uudelleen)rakentamiseen.
- Tuore kopio **AAPS:n .APK-asennustiedostosta**
- Tuore **asetusten vientitiedosto**: tärkeiden asetusten palauttamiseen (sisältää myös tehtäväsi!).
- **AAPS:n pääsalasanasi**
- Lisätyökalujen, kuten BYODA:n ja/tai xDripin, varmuuskopiot.
- Omat muistiinpanot kokoonpanostasi.

Alla ovat asiat, joista on suositeltavaa pitää varmuuskopiot.

## Varmuuskopioiden luominen

### Keystore-tiedosto tietokoneelta, jolla rakensit APK:n
Kun rakennat .APK-asennustiedoston Android Studiolla, se käyttää **keystore-tiedostoa ja salasanaa .APK-asennustiedoston allekirjoittamiseen**. Jotta voit päivittää nykyisen AAPS-asennuksesi, päivityksen .APK-asennustiedosto on allekirjoitettava samalla keystorella, jota käytettiin ensimmäisessä asennuksessa. Päivitettäessä kaikki asetukset ja AAPS:n tietokanta säilyvät. Huomaa, että ilman tätä sinun on ensin poistettava nykyinen sovellus ja sitten [asennettava](#reinstall-aaps) ja määritettävä AAPS uudelleen.

Kun säilytät keystoren ja siihen liittyvän salasanan, APK:n päivittäminen on tulevaisuudessa paljon helpompaa, varsinkin jos joudut rakentamaan sovelluksen uudella tietokoneella. Katso kohdasta [AAPS:n päivittäminen uuteen versioon](../Maintenance/UpdateToNewVersion.md) lisätietoja keystoren käytöstä, kun rakennat uuden APK:n.

**Milloin varmuuskopioidaan:** Keystore kannattaa varmuuskopioida heti, kun olet rakentanut **AAPS**:n .APK-asennustiedoston ensimmäisen kerran.

**Miten varmuuskopioidaan:** Etsi keystoresi polku. Jos et muista sitä, löydät sen Android Studiosta valitsemalla **Build > APK > Next**. Polku näkyy kohdassa ”Key store path”. Siirry tiedostonhallinnalla tähän polkuun ja tee kopio keystore-tiedostostasi (tiedostopääte `.jks`). Tallenna se turvalliseen pilvipalveluun siltä varalta, että tietokoneesi ei ole enää käytettävissä. Kirjoita muistiin myös keystoren salasana, avaimen alias (key alias) ja avaimen salasana (key password).

### Kopiot uusimmasta APK:sta
Jos pääasiallinen **AAPS**-puhelimesi katoaa tai vaurioituu, APK:n kopion avulla voit nopeasti jatkaa **AAPS**:n käyttöä uudella puhelimella. Huomautus: tarvitset myös asetustesi varmuuskopion alla kuvatulla tavalla.

**Milloin varmuuskopioidaan:** Säilytä varmuuskopio uusimmasta APK:sta, jonka asensit pääasialliseen **AAPS**-puhelimeesi. Voit säilyttää myös yhden aiemman version siltä varalta, että sinun on jostain syystä palattava siihen.

**Miten varmuuskopioidaan:** Säilytä kopio tietokoneella, jolla rakensit APK:n Android Studiolla. Lisäksi on suositeltavaa tallentaa kopio APK-asennustiedostosta pilvipalveluun. Varmista, että osaat tarvittaessa löytää molemmat varmuuskopiot. Harkitse erillisten kansioiden luomista näille varmuuskopioille.

### AAPS:n asetustiedosto (kutsutaan myös nimellä ”Asetukset”)

```{admonition} Where are preferences stored on my phone?
:class: tip
Löydät asetuksesi kansiosta, jonka valitsit kohtaan **AAPS-kansio** [AAPS:n käyttöönotossa](#SetupWizard-StoragePermission).</br>
Voit myös vaihtaa **AAPS-kansio**-asetuksen **Ylläpito**-näkymässä (**valikko** (☰) > **Ylläpito**), katso [Paikallisen AAPS-hakemiston asettaminen](#preferences-maintenance-logdirectory).
```

APK-asennustiedoston kopion (katso yllä) ja **Asetukset**-tiedostosi avulla pääset nopeasti alkuun nykyisellä tai uudella puhelimella.

**Asetukset**-tiedostolla AAPS-sovellus mukautetaan juuri sinun kokoonpanoosi sopivaksi. Niihin kuuluvat esimerkiksi **Kokoonpano**-asetukset, tehtävien tila, kolmansien osapuolten yhteysasetukset (esim. Nightscout, Tidepool), automaatiot ja profiilit.

Kun viet AAPS:n asetukset tiedostoon, voit palauttaa sen kokoonpanon tiettyyn ajankohtaan. Kuten mainittiin, kaikkien kokoonpanoasetusten lisäksi vientitiedosto sisältää myös tehtäviesi tilan, joka sinun on palautettava, kun **(uudelleen)asennat** AAPS:n. Ilman sitä sinun on tehtävä kaikki tehtävät uudelleen alusta, jotta voit ottaa closed loopin käyttöön. Asetustiedostojen avulla voit myös palauttaa ”viimeksi toimineet” asetukset ja perua kokoonpanon muutokset.

**Milloin AAPS:n asetukset varmuuskopioidaan:**
* Aina kun suoritat tehtävän, jotta edistymisesi ei katoa. _Ilman **Asetukset**-kopiota joudut suorittamaan kaikki tehtävät uudelleen, jos joudut asentamaan AAPS:n uudelleen tai vaihtamaan puhelimesi._

* Aina kun aiot tehdä merkittäviä muutoksia kokoonpanoosi (muutat SMB-asetuksia, vaihdat insuliinityyppiä, vaihdat pumppua tai muutat automaatioita), varmuuskopioi **Asetukset** ennen muutoksia ja niiden jälkeen. Näin sinulla on uusimmat asetuksesi sekä kopio siitä, millaiset ne olivat ennen muutoksia, jos sinun on palattava niihin.

* Vain letkuttomien pumppujen (kuten Omnipod ja Medtrum) käyttäjät: **Asetukset**-tiedosto sisältää nykyisen podisi yhteystiedot, ja sen avulla voit palauttaa yhteyden kyseiseen podiin uudella puhelimella. Jos sinulla ei ole kopiota asetuksista, jotka on viety nykyisen podin käynnistämisen jälkeen, sinun on käynnistettävä uusi podi, jos joudut vaihtamaan nykyisen puhelimesi.

**Näin varmuuskopioit käsin:**

1. Jos tuot tai viet **Asetukset**-tiedoston ensimmäistä kertaa, sinun on asetettava pääsalasana kohdassa [Asetukset > Suojaus](#Preferences-master-password). Aseta salasana ja kirjoita se muistiin turvalliseen paikkaan. _Et pääse käsiksi **Asetukset**-varmuuskopioihisi ilman tätä salasanaa._

2. Avaa **AAPS**:n päänäkymästä **valikko** (☰) > **Ylläpito**. Valitse tiedoston tallennuspaikka **Vie asetukset** -rivin vieressä olevilla **Paikallinen**- ja **Pilvi**-painikkeilla (katso alta **Exporting or Importing Settings**) ja napauta sitten **Vie asetukset**. **AAPS** näyttää, minne tiedosto tallennetaan: tiedoston nimen, kun valittuna on **Paikallinen**, ja **Google Drive**, kun valittuna on **Pilvi**. Napauta **OK**.

   ![Asetusten vienti paikalliseen tiedostoon](../images/Maintenance/export_settings_confirm_local.png)

   ![Asetusten vienti Google Driveen](../images/Maintenance/export_settings_confirm_cloud.png)

   Kirjoita yllä asetettu pääsalasana ja napauta **OK**.

   ![Viennin pääsalasana](../images/Maintenance/export_settings_password.png)

   Ilmoitus **Asetukset viety** (paikallinen) tai **Pilvivienti onnistui** (pilvi) vahvistaa viennin.

   ![Ilmoitus ”Asetukset viety”](../images/Maintenance/export_settings_done_local.png)

   ![Ilmoitus ”Pilvivienti onnistui”](../images/Maintenance/export_settings_done_cloud.png)

3. Siirry puhelimesi tiedostonhallinnalla (yleensä nimeltään ”Files” tai ”My Files”) kohtaan Internal Storage > AAPS > preferences. Täällä näet kopion kaikista viedyistä asetustiedostoista. Tiedoston nimen pitäisi olla `YYYY-MM-DD_Time_appname.json`. Lähetä tämä tiedosto valitsemaasi pilvipalveluun. Lataa sitten pilvipalvelusta kopio myös omalle tietokoneellesi.

(ExportImportSettings-Settings-Export)=

## Asetusten vienti

```{admonition} Where are preferences stored on my phone?
:class: tip
Löydät asetuksesi kansiosta, jonka valitsit kohtaan **AAPS-kansio** [AAPS:n käyttöönotossa](#SetupWizard-StoragePermission).</br>
Voit myös vaihtaa **AAPS-kansio**-asetuksen **Ylläpito**-näkymässä (**valikko** (☰) > **Ylläpito**), katso [Paikallisen AAPS-hakemiston asettaminen](#preferences-maintenance-logdirectory).
```

Asetukset on suositeltavaa viedä säännöllisesti, varsinkin ennen kokoonpanon muutoksia ja niiden jälkeen. Voit viedä asetukset **käsin tai (suositeltavaa) automaation avulla**. Kirjoita AAPS:n pääsalasana muistiin ja varmuuskopioi asetustiedostosi kopioimalla ne pois puhelimestasi esimerkiksi pilvitallennukseen.

**Huomautus**: _Viedyt asetukset salataan AAPS:n pääsalasanallasi: ilman vientiin käytettyä pääsalasanaa et voi tuoda asetustiedostoa!_

Jos unohdit pääsalasanasi, voit [nollata sen](#FAQ-reset-master-password), mutta vanhalla salasanalla viedyt asetustiedostot tarvitsevat edelleen vanhan salasanan.

### Asetusten vienti tai tuonti
Kun haluat viedä tai tuoda asetuksia, avaa **valikko** (☰) ja valitse **Ylläpito**. Kohdassa **Tiedostojen hallinta** **Vie asetukset**- ja **Tuo asetukset** -rivien vieressä olevat **Paikallinen**- ja **Pilvi**-painikkeet valitsevat, mihin asetustiedosto tallennetaan tai mistä se luetaan: **Paikallinen** on puhelimesi AAPS-hakemisto, **Pilvi** on käytettävissä, kun [Pilvikansio](#preferences-maintenance-cloud) on määritetty. Painikkeen napauttaminen kytkee sen päälle tai pois; vähintään yksi on aina valittuna, ja molemmat rivit käyttävät samaa valintaa. Aloita sitten napauttamalla itse **Vie asetukset** tai **Tuo asetukset**.

![Ylläpito-valikko, jossa ovat rivit Vie asetukset ja Tuo asetukset](../images/Maintenance/maintenance_export_import.png)

(ExportImportSettings-Automating-Settings-Export)=
### Asetusten viennin automatisointi

Automatisoidaksesi asetusten viennin [(**katso Automaatiot**)](#automating-preference-settings-export) avaa [**Asetukset** > **Ylläpito**](#preferences-maintenance-settings), laajenna **Asetusten automaattinen vienti** ja kytke päälle **Ota automaattinen asetusten vienti käyttöön**.

Voit nyt määrittää [automaation](#automating-preference-settings-export) viemään asetukset joko säännöllisesti (_esim._ kerran viikossa) tai podin vaihdon jälkeen.

_**Huomautus:** Kun tuot asetuksia, sinun on aina syötettävä AAPS:n pääsalasana!_

![Asetukset > Ylläpito > Asetusten automaattinen vienti ja Ota automaattinen asetusten vienti käyttöön -kytkin](../images/Maintenance/settings_unattended_export.png)

(ExportImportSettings-restoring-from-your-backups-on-a-new-phone-or-fresh-installation-of-aaps)=
## Palauttaminen varmuuskopioista uuteen puhelimeen tai AAPS:n uuteen asennukseen

```{admonition} Where are preferences stored on my phone?
:class: tip
Löydät asetuksesi kansiosta, jonka valitsit kohtaan **AAPS-kansio** [AAPS:n käyttöönotossa](#SetupWizard-StoragePermission).</br>
Voit myös vaihtaa **AAPS-kansio**-asetuksen **Ylläpito**-näkymässä (**valikko** (☰) > **Ylläpito**), katso [Paikallisen AAPS-hakemiston asettaminen](#preferences-maintenance-logdirectory).</br>
Jos **AAPS** menettää pääsyn tähän hakemistoon (näin voi käydä uudelleenasennuksen tai sovelluksen tallennustilan tyhjentämisen jälkeen), se näyttää ilmoituksen **Access to the AAPS directory was lost** eikä tallenna asetuksia puhelimeen ennen kuin [valitset hakemiston uudelleen](#preferences-maintenance-logdirectory).
```

Käytä näitä ohjeita, jos sinulla on APK:n ja **Asetukset**-tiedoston varmuuskopio, jonka haluat ladata uuteen puhelimeen, tai jos jouduit jostain syystä poistamaan APK:n ja asentamaan sen uudelleen nykyiseen puhelimeesi.

_Jos päivität **AAPS**:n APK:lla, joka on rakennettu samalla keystorella, sinun ei pitäisi tarvita tätä menettelyä. Varmuuskopio kannattaa kuitenkin silti tehdä ennen kuin asennat päivityksen._

Jos päivität **AAPS**:n sen jälkeen, kun alkuperäinen keystore on kadonnut tai vaihtunut (esim. käytät uutta tietokonetta rakentamiseen etkä siirtänyt keystorea), varmuuskopioi ensin kaikki asetukset yllä kuvatulla tavalla ja poista sitten puhelimestasi nykyinen **AAPS**-versio. Katso koko menettely kohdasta [AAPS:n uudelleenasennus uudella keystorella](#reinstall-aaps).

Määritä tarvittaessa [CGM-järjestelmäsi tai verensokerilähteesi](../Getting-Started/CompatiblesCgms.md) ennen alla lueteltuja vaiheita

(ExportImportSettings-tubeless-pumps)=
```{admonition} Tubeless pumps (Omnipod and Medtrum) users
:class: warning
**Asetukset**-tiedosto sisältää sen podin tai patchin käyttöjakson, joka oli aktiivinen, kun veit tiedoston.
- **Vie asetukset heti jokaisen podin tai patchin aktivoinnin jälkeen** ja kopioi tiedosto pois puhelimestasi.
- **Sama puhelin, podi edelleen käynnissä:** jätä **Korvaa myös pumpun asetukset** valitsematta. Nykyinen podisi säilyy, ja vain muut asetukset tuodaan.
- **Uusi puhelin ottaa podin käyttöön:** valitse **Korvaa myös pumpun asetukset** ja käytä vain tiedostoa, joka on viety nyt käyttämäsi podin aikana. Aiemman podin aikana viety tiedosto korvaa nykyisen podisi käyttöjakson, ja sinun on käynnistettävä uusi podi.
- **Vanha podin käyttöjakso tuotiin vahingossa:** **AAPS** yrittää jatkuvasti saada yhteyden siihen podiin, etkä voi aktivoida uutta. Deaktivoi se; jos se ei onnistu, hävitä se (katso esimerkiksi Omnipod DASH -podeille [Podin hävittäminen](#omnipod-dash-discard-pod)).
```

```{admonition} Pump settings are kept unless you say otherwise
:class: note
Oletuksena tuonti ei muuta pumppuasetuksiasi: **Kokoonpano**-kohdassa valittu pumppu, sen yhdistäminen ja kaikki sen muut asetukset pysyvät tässä puhelimessa ennallaan. Valitse tuontinäytössä **Korvaa myös pumpun asetukset** vain, kun palautat asetuksia uuteen puhelimeen, jonka on määrä ottaa sama pumppu käyttöön. Tuonti ei koskaan poista asetuksia, jotka eivät ole tiedostossa.
```

1. Käytä yllä mainittua APK:n varmuuskopiota ja noudata [uuden asennuksen](../SettingUpAaps/TransferringAndInstallingAaps.md) ohjeita

2. Käynnistä **AAPS** ja anna kaikki pyydetyt käyttöoikeudet

3. Poistu ohjatusta käyttöönotosta. Tuomme kaikki tarvittavat asetukset **Asetukset**-varmuuskopiosta

4. Paina **AAPS**:n päänäkymässä **Myönnä** ja anna kaikki käyttöoikeudet, jotka on lueteltu yläreunan **Käyttöoikeuksia tarvitaan** -paneelissa

5. Aseta **AAPS**:n päänäkymästä kohdassa [Asetukset > Suojaus](#Preferences-master-password) pääsalasanaksi sama salasana, jota käytit varmuuskopioissasi.

6. Jos et ole vielä tehnyt sitä, [aseta **AAPS-kansio**](#preferences-maintenance-logdirectory): avaa **AAPS**:n päänäkymästä **valikko** (☰) > **Ylläpito** > **AAPS-kansio**.

7. Avaa **AAPS**:n päänäkymästä **valikko** (☰) > **Ylläpito** > **Vie asetukset** > kirjoita yllä asetettu pääsalasana > **OK**. Tämä luo preferences-kansion, jos sitä ei vielä ole puhelimessasi.

8. Lataa **Asetukset**-tiedostosi varmuuskopio pilvipalvelustasi.

9. Siirrä tiedosto tiedostonhallinnalla (yleensä nimeltään ”Tiedostot” tai ”Omat tiedostot”) latauksista kansioon `/internal storage/AAPS/preferences`, jos **AAPS-kansio** on asetettu kansioon `/internal storage/AAPS`

10. Avaa **AAPS**:n päänäkymästä **valikko** (☰) > **Ylläpito** ja napauta **Tuo asetukset**. Valitse asetustiedosto, josta haluat palauttaa (uusin on ylimpänä). Varmista, että valitset oikean asetustiedoston: kaikki preferences-kansion (tai **Pilvi**-valinnalla pilvihakemiston) .json-tiedostot näytetään.

    ![Luettelo tuotavista asetustiedostoista](../images/Maintenance/import_settings_files.png)

    **AAPS** näyttää tiedoston tiedot. Kirjoita yllä asetettu pääsalasana ja napauta **Pura salaus ja tarkista**.

11. Kun tiedoston salaus on purettu, päätä, mitä teet pumppuasetuksille. Jos uusi puhelin ottaa käyttöön saman pumpun, valitse **Korvaa myös pumpun asetukset**, jolloin yhdistäminen ja pumppuasetukset tulevat tiedostosta. Jätä ruutu valitsematta, jos haluat säilyttää pumpun, johon tämä puhelin on jo yhdistetty pariksi. Napauta sitten **Tuo**.

    ![Salauksesta purettu asetustiedosto, jossa on Korvaa myös pumpun asetukset -ruutu ja Tuo-painike](../images/Maintenance/import_settings_review.png)

12. **AAPS** kysyy **Otetaanko tuodut asetukset käyttöön?** ja kertoo, kuinka monta asetusta muuttuu ja, jos jätit ruudun valitsematta, kuinka monta pumppuasetusta säilyy. Mitään ei ole vielä kirjoitettu, joten **Peruuta** jättää puhelimesi täsmälleen ennalleen. Ota asetukset käyttöön napauttamalla **OK**.

    ![Valintaikkuna ”Otetaanko tuodut asetukset käyttöön?”](../images/Maintenance/import_settings_apply.png)

13. **AAPS** ottaa tuodut asetukset käyttöön heti ilman uudelleenkäynnistystä. Vain ne lisäosat, joiden asetukset muuttuivat, käynnistetään uudelleen. Tämän aikana **AAPS** näyttää **Otetaan asetuksia käyttöön…**; jos pumppu on varattu, se näyttää **Odotetaan pumppua…** ja ottaa asetukset käyttöön, kun pumppu on vapaana. Jos pumppu on yhä varattu minuutin kuluttua, **AAPS** tarjoaa mahdollisuuden yrittää uudelleen. Ilmoitus **Asetukset otettu käyttöön** vahvistaa, että tuodut asetukset ovat käytössä. Kaikki hoidot, jotka olivat jonossa tuonnin aikana, hylätään, ja **AAPS** kertoo, että ne peruttiin, joten mitään ei lähetetä pumppuun kahdesti.

    ![Ilmoitus ”Asetukset otettu käyttöön”](../images/Maintenance/import_settings_applied.png)

Jos tiedostossa on valittu pumppu, jota tässä **AAPS**-versiossa ei ole, **AAPS** vaihtaa **Virtuaalipumppu** -pumppuun ja kertoo siitä sinulle. Valitse pumppusi uudelleen kohdassa **Kokoonpano** ja tarkista sen asetukset.

14. Vain letkuttomien pumppujen (Omnipod ja Medtrum) käyttäjät: jos valitsit **Korvaa myös pumpun asetukset** eikä **Asetukset**-varmuuskopiota ole tehty samasta podista, jota käytät nyt, sinun on käynnistettävä uusi podi, jotta insuliinin annostelu alkaa.

**Vianmääritys:** jos et pysty asettamaan aktiivista profiilia **AAPS**:n päänäkymästä, avaa vasemmasta yläkulmasta **valikko** (☰) > **Kokoonpano** > **Pumppu** > vaihda **Virtuaalipumppu** -pumppuun > vaihda sitten takaisin omaan pumpputyyppiisi

(ExportImportSettings-import-from-aaps-3)=

### Asetustiedoston tuonti AAPS 3.x:stä

Voit tuoda **AAPS**:n versiosta 3.3 tai 3.4 viedyn asetustiedoston samoilla vaiheilla. Tiedoston on oltava salattu vienti (suojattu pääsalasanallasi).

- Tiedostoluettelossa **AAPS** varoittaa, että tiedosto on peräisin eri pääversiosta. Tämä on odotettua: tarkista asetuksesi tuonnin jälkeen.
- Asetukset, joiden nimi on muuttunut **AAPS** v4:ssä, muunnetaan, kun napautat **OK**. Mitään ei muuteta ennen sitä.
- Kohdassa **Otetaanko tuodut asetukset käyttöön?** näkyvä asetusten määrä voi olla pienempi kuin todellisuudessa muuttuvien asetusten määrä.
- Profiilisi, kohdassa **Kokoonpano** valitut lisäosat, tehtäväsi ja loopin käyttötila tuodaan. Jos käytit **Dynamic ISF** -lisäosaa, **AAPS** valitsee **SMB**:n ja kytkee **Dynamic ISF** -toiminnon päälle.
- Insuliiniasi ei tuoda. Tarkista tuonnin jälkeen insuliini, jonka merkintä on **AKTIIVINEN** kohdassa **Hallinta → Insuliiniasetukset**, katso [Käytössä olevaa insuliinia ei voi muokata](#v4changes-active-insulin).
- **AAPS**:n versiosta 3.3 viety tiedosto sisältää vielä vanhat Tidepool-kirjautumistiedot. Ne poistetaan, ja sinun on [kirjauduttava Tidepooliin](../SettingUpAaps/Tidepool.md) uudelleen.
- Tähän puhelimeen kuuluvia asetuksia, kuten tietoa siitä, kuinka pitkälle synkronointi Nightscoutin, xDrip+:n tai Tidepoolin kanssa on edennyt, ei koskaan tuoda. Asetukset, joita tämä **AAPS**-versio ei tunne, ohitetaan.

### Huomautus Dana RS -käyttäjille

- Jos valitsit **Korvaa myös pumpun asetukset**, myös pumpun yhteysasetukset tuodaan: uuden puhelimesi **AAPS** ”tuntee” pumpun jo valmiiksi eikä siksi aloita Bluetooth-hakua.
- Yhdistä uusi puhelin ja pumppu pariksi käsin.