# DanaRS, Dana-i ja Dana-i2

*Nämä ohjeet koskevat sovelluksen ja pumpun asetuksia, jos sinulla on vuonna 2017 tai myöhemmin valmistettu DanaRS, Dana-i tai Dana-i2. Jos sinulla on sen sijaan alkuperäinen DanaR, katso sivu [DanaR-insuliinipumppu](./DanaR-Insulin-Pump.md).*

**Dana-i2:ta voi käyttää AAPS:n versiosta 4.0 alkaen.** Se käyttää samaa **Dana-i/RS**-ajuria kuin Dana-i.

* DanaRS/i/i2-pumpussa sovellus käyttää ”BASAL A” -profiilia. Siinä olevat tiedot korvataan.

    {contents} Sisällysluettelo
    :depth: 1
    :local: true

## Pumpun ominaisuudet AAPS:n kanssa

* Viestii **AAPS**:n kanssa puhelimen oman Bluetoothin kautta, ilman erillistä viestintälaitetta.
* Kesäajan ja aikavyöhykkeen muutokset on hoidettava käsin (katso [Aikavyöhykkeet matkoilla](#timezone-traveling-danarv2-danars)).

(DanaRS-Insulin-Pump-pairing-pump)=

## Pumpun yhdistäminen pariksi

* Avaa **AAPS**:n päänäkymän vasemman yläkulman **valikko** (☰) ja valitse **Kokoonpano**.
* Napauta **Pumppu** ja valitse **Dana-i/RS**.
    
    ![Kokoonpano > Pumppu ja Dana-i/RS-lisäosa](../images/v4/Configuration/configuration_pump_list_2.png)
    
    Kun se on valittu, **Dana-i/RS**-kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:
    
    ![Dana-i/RS-lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/dana_i_rs_enabled.png)
    
    **Asetukset** avaa Dana-i/RS-ajurin asetukset:
    
    ![Dana-i/RS-ajurin asetukset](../images/v4/Pumps/dana_i_rs_settings.png)
    
    **Avaa lisäosa** (tai **Hallinta** > **Pumppu**) avaa Dana-i/RS:n pumppunäkymän. Ennen kuin pumppu on yhdistetty pariksi, näkymä näyttää tältä:
    
    ![Dana-i/RS:n pumppunäkymä ennen pariksi yhdistämistä](../images/v4/Pumps/dana_i_rs_pump_screen.png)

* Napauta pumppunäkymässä **Pariksi yhdistäminen**. **AAPS** hakee lähellä olevia pumppuja.

* Napauta pumppusi kohtaa luettelossa. Jos puhelimessasi on vielä vanha Bluetooth-pariliitos tähän pumppuun (esimerkiksi jos pariliitos purettiin pumpulla tai pumppu yhdistettiin pariksi toisen puhelimen kanssa), **AAPS** poistaa sen ensin ja aloittaa uuden pariksi yhdistämisen. Sinun ei tarvitse poistaa pumppua Androidin Bluetooth-asetuksista.
    
    ![Pariksi yhdistäminen -näkymä, jossa haku on löytänyt Dana-pumpun](../images/DanaRS_i_Pairing.png)

* **Sinun on vahvistettava pariksi yhdistäminen pumpulla!** Tämä toimii samalla tavalla kuin muutkin tutut Bluetooth-pariliitokset (esimerkiksi älypuhelin ja auton äänijärjestelmä).
    
    ![Dana RS: pariksi yhdistämisen vahvistus](../images/DanaRS_Pairing.png)

* Yhdistä pumppu pariksi sen tyypin ja laiteohjelmiston mukaisella tavalla:
    
    * DanaRS v1 -pumpussa **AAPS** kysyy **Pumpun salasana (vain v1)** -salasanaa. Syötä pumpun salasana (katso [Oletussalasana](#DanaRS-Insulin-Pump-default-password)).
    * DanaRS v3 -pumpussa **AAPS** pyytää painamaan pumpun OK-painiketta ja kirjoittamaan pumpun näytössä näkyvät 2 numero- ja kirjainsarjaa. Pidä pumpun näyttö päällä painamalla miinuspainiketta, kunnes olet valmis. Napauta sitten **Valmis**.
    * Dana-i- ja Dana-i2-pumpuissa näkyviin tulee Androidin tavallinen pariliitospyyntö. Syötä pumpun näytössä näkyvä 6-numeroinen luku.

* Kun näkyviin tulee **Pariksi yhdistäminen onnistui!**, napauta **Valmis**.
    
    ![Pariksi yhdistäminen onnistui!](../images/v4/Pumps/dana_i_rs_pairing_success.png)
    
    Palaat pumppunäkymään, joka näyttää nyt pumppusi tilan.
    
    ![Dana-i/RS:n pumppunäkymä pariksi yhdistämisen jälkeen](../images/v4/Pumps/dana_i_rs_pump_screen_paired.png)

* Valitse kohdasta **Asetukset** **Bolusnopeus**, jos haluat muuttaa boluksen oletusnopeutta (12 s/U, 30 s/U tai 60 s/U).

* Aseta pumpun basaalin askelkooksi 0,01 U/h Doctors-valikosta (katso pumpun käyttöopas).
* Aseta pumpun boluksen askelkooksi 0,05 U Doctors-valikosta (katso pumpun käyttöopas). **AAPS** lukee basaalin ja boluksen askelkoot pumpulta ja käyttää niitä jokaisessa boluksessa, joten bolus vastaa aina pumpulle asetettua askelkokoa. Pumppunäkymä näyttää ne **Basaalin/boluksen askel** -rivillä.
* Ota jatketut bolukset käyttöön pumpulla

### Vain joissakin malleissa näkyvät asetukset

* **Automaattinen lukitus**: Dana-i2-pumpussa **Käyttäjän asetukset** -näkymässä (pumppunäkymässä, **Hallinta** > **Pumppu**) on **Automaattinen lukitus** -kytkin pumpun automaattisen lukituksen asetukselle. Paina muutoksen jälkeen **Tallenna asetukset pumppuun**.
* **Easy mode**: pumppumalleissa, joissa on helppo valikkotila, pumppunäkymässä näkyy **Easy mode** -rivi, jonka arvo on **Päällä** tai **Pois**.
* Jos Dana-i2 hylkää boluksen, **AAPS** näyttää syyn, esimerkiksi *Pumppua ei ole esitäytetty*, *Säiliössä ei ole tarpeeksi insuliinia* tai *Pumpussa on Easy sleep -tila päällä*.

(DanaRS-Insulin-Pump-default-password)=

### Oletussalasana

* DanaRS-pumpuissa, joissa on laiteohjelmisto v1 tai v2, oletussalasana on 1234.
* DanaRS-pumpuissa, joissa on laiteohjelmisto v3, ja Dana-i-pumpuissa oletussalasana johdetaan valmistuspäivästä muodossa KKPP, jossa KK on pumpun valmistuskuukausi ja PP valmistuspäivä (esim. '0124' tarkoittaa kuukautta 01 ja päivää 24).
    
    * Valitse MAIN MENU -valikosta REVIEW ja avaa sitten alavalikosta SHIPPING INFORMATION
    * Numero 3 on valmistuspäivä. 
    * v3/i-pumpuissa tätä salasanaa käytetään vain pumpun valikon lukitsemiseen. Sitä ei käytetä tiedonsiirtoon, eikä sitä tarvitse syöttää AAPS:ään.

(DanaRS-Insulin-Pump-change-password-on-pump)=

## Salasanan vaihtaminen pumpulla

* Paina pumpun OK-painiketta
* Valitse päävalikosta ”OPTION” (siirry oikealle painamalla nuolipainiketta useita kertoja)
    
    ![DanaRS:n päävalikko](../images/DanaRSPW_01_MainMenu.png)

* Valitse asetusvalikosta ”USER OPTION”
    
    ![DanaRS:n asetusvalikko](../images/DanaRSPW_02_OptionMenu.png)

* Vieritä nuolipainikkeella alas kohtaan ”11. password”
    
    ![DanaRS 11. Salasana](../images/DanaRSPW_03_11PW.png)

* Syötä vanha salasana painamalla OK.

* Syötä **vanha salasana** (oletussalasana: katso [yllä](#DanaRS-Insulin-Pump-default-password)) ja paina OK
    
    ![DanaRS: vanhan salasanan syöttäminen](../images/DanaRSPW_04_11PWenter.png)

* Jos tähän syötetään väärä salasana, virheestä ei näytetä mitään ilmoitusta!

* Aseta **uusi salasana** (muuta numeroita + ja - -painikkeilla / siirry oikealle nuolipainikkeella).
    
    ![DanaRS: uusi salasana](../images/DanaRSPW_05_PWnew.png)

* Vahvista OK-painikkeella.

* Tallenna asetus painamalla OK.
    
    ![DanaRS: uuden salasanan tallennus](../images/DanaRSPW_06_PWnewSave.png)

* Siirry alas kohtaan ”14. EXIT” ja poistu painamalla OK.
    
    ![DanaRS: poistuminen](../images/DanaRSPW_07_Exit.png)

(DanaRS-Insulin-Pump-dana-rs-specific-errors)=

## Dana RS:n omat virheet

### Virhe insuliinin annostelun aikana

Jos AAPS:n ja Dana RS:n välinen yhteys katkeaa bolusinsuliinin annostelun aikana (esim. kävelet pois puhelimen luota, kun Dana RS annostelee insuliinia), näet seuraavan ilmoituksen ja kuulet hälytysäänen.

![Hälytys insuliinin annostelusta](../images/DanaRS_Error_bolus.png)

* Useimmiten kyse on vain tiedonsiirto-ongelmasta, ja oikea määrä insuliinia annostellaan.
* Tarkista pumpun historiatiedoista, että oikea bolus annettiin. Voit tehdä tämän pumpulla tai **AAPS**:ssä pumppunäkymässä (**Hallinta** > **Pumppu**) > **Pumpun historia** > **Bolukset**.
* Poista halutessasi virhemerkintä [hoidoista](#screens-bolus-carbs).
* Todellinen määrä luetaan ja kirjataan seuraavan yhteyden aikana. Voit pakottaa tämän napauttamalla pumppunäkymässä **Päivitä** tai odottaa seuraavaa yhteyttä.

## Erityishuomautus puhelinta vaihdettaessa

Kun vaihdat uuteen puhelimeen, tarvitaan seuraavat vaiheet:

* [Vie asetukset](../Maintenance/ExportImportSettings.md) vanhassa puhelimessa
* Asetusten siirtäminen vanhasta puhelimesta uuteen

### DanaRS v1

* **Yhdistä käsin pariksi** Dana RS ja uusi puhelin
* Jos valitset tuonnin yhteydessä **Korvaa myös pumpun asetukset**, myös pumpun yhteysasetukset tuodaan, jolloin uuden puhelimen AAPS ”tuntee” pumpun jo eikä aloita Bluetooth-hakua. Siksi uusi puhelin ja pumppu on yhdistettävä pariksi käsin.
* Asenna AAPS uuteen puhelimeen.
* [Tuo asetukset](../Maintenance/ExportImportSettings.md) uudessa puhelimessa

### DanaRS v3, Dana-i, Dana-i2

* Aloita pariksi yhdistäminen [yllä](#DanaRS-Insulin-Pump-pairing-pump) kuvatulla tavalla.
* Joskus voit joutua ensin poistamaan pariliitoksen tiedot **AAPS**:stä. Napauta pumppunäkymässä (**Hallinta** > **Pumppu**) **Pura pariliitos** ja vahvista **Nollataanko pariliitoksen tiedot?**. Napauta sitten uudelleen **Pariksi yhdistäminen**.

## Aikavyöhykkeet matkoilla DanaRS-, Dana-i- ja Dana-i2-pumppujen kanssa

Tietoa aikavyöhykkeiden ylittämisestä matkoilla on kohdassa [Aikavyöhykkeet matkoilla pumppujen kanssa](#timezone-traveling-danarv2-danars).

## Mistä saat apua

DanaRS/Dana-i/Dana-i2-ajurin kehittää yhteisö **vapaaehtoisvoimin**. Ennen kuin pyydät apua:

1. **Lue** tämän dokumentaation asiaa koskeva kohta ja varmista, miten ominaisuuden on tarkoitus toimia.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md).
3. **Ilmoita viasta**: hae ensin [olemassa olevista ilmoituksista (issues)](https://github.com/nightscout/AndroidAPS/issues); jos ongelmaasi ei ole listattu, avaa [uusi ilmoitus](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).

Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, **AAPS**-versio sekä selkeä kuvaus ongelmasta (mikä muuttui ja milloin se viimeksi toimi).