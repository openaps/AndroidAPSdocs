# Accu-Chek Insight

**Tämä ohjelmisto on osa tee-se-itse-keinohaimaratkaisua eikä se ole valmis tuote, vaan SINUN on luettava, opeteltava ja ymmärrettävä järjestelmä ja sen käyttö. Se ei hoida diabetestasi puolestasi, mutta sen avulla voit parantaa diabeteksesi hoitoa ja elämänlaatuasi, jos olet valmis käyttämään siihen tarvittavan ajan. Älä kiirehdi, vaan anna itsellesi aikaa oppia. Olet itse yksin vastuussa siitä, mitä teet sillä.**

```{admonition} Accu-Chek Insight poistuu markkinoilta :class: note

Roche vetäytyy insuliinipumppumarkkinoilta ja keskittää diabetestuotevalikoimansa Accu-Chek SmartGuide CGM -järjestelmään. Se on ilmoittanut sekä Accu-Chek Combo- että Accu-Chek Insight -pumppujen myynnin päättymisestä; myös sen jäljellä olevan Accu-Chek Solo -mikropumpun myynti ajetaan alas (viimeiset toimitukset Saksassa vuoden 2025 lopussa). Muutos toteutetaan alueittain Saksasta alkaen, ja muiden Euroopan markkinoiden odotetaan seuraavan. Insightin tuki on jo merkitty päättyneeksi (katso [Pumput, joita ei enää myydä](./Future-possible-Pump-Drivers.md)). Jos olet riippuvainen tästä pumpusta, suunnittele ajoissa siirtyminen tuettuun pumppuun.

    <br />```{note}
    Ennen kuin **AAPS**:ssä oli oma Insight-ajuri, Insightia ohjattiin erillisellä [SightRemote](https://github.com/TebbeUbben/SightRemote)-sovelluksella. SightRemotea ei enää tarvita eikä ylläpidetä: jos se on yhä asennettuna noilta ajoilta, poista se ja käytä sen sijaan **AAPS**:n nykyistä versiota.
    

```{contents} Sisällysluettelo :depth: 1 :local: true

    <br />## Pumpun ominaisuudet AAPS:n kanssa
    
    * Viestii **AAPS**:n kanssa puhelimen oman Bluetoothin kautta, ilman erillistä viestintälaitetta.
    * Kesäajan ja aikavyöhykkeen muutokset käsitellään automaattisesti.
    
    ## Laitteisto- ja ohjelmistovaatimukset
    
    * Roche Accu-Chek Insight -pumppu (mikä tahansa laiteohjelmisto, kaikki toimivat)
    
    Huomautus: AAPS kirjoittaa tiedot aina **pumpun ensimmäiseen basaaliprofiiliin**.
    
    * Android-puhelin, jossa on Android 12 tai uudempi (katso [Yhteensopivat puhelimet](../Getting-Started/Phones.md))
    * AAPS-sovellus asennettuna puhelimeesi
    
    ## Käyttöönotto
    
    * Insight-pumpun tulee olla yhdistettynä vain yhteen laitteeseen kerrallaan. Jos olet aiemmin käyttänyt Insightin kaukosäädintä (mittaria), sinun on poistettava mittari pumpun pariksi yhdistettyjen laitteiden luettelosta: **Menu** > **Settings** > **Communication** > **Remove device**.
    
       ![Kuvakaappaus: Insight, mittarin poistaminen](../images/Insight_RemoveMeter.png)
    
    * Valitse kohdassa [Kokoonpano > Pumppu](#Config-Builder-pump) **Accu-Chek Insight** -kortti. Vain yksi pumppu voi olla aktiivisena kerrallaan.
    
       ![Kokoonpano > Pumppu ja Accu-Chek Insight -lisäosa](../images/v4/Configuration/configuration_pump_list_1.png)
    
       Kun se on valittu, **Accu-Chek Insight** -kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:
    
       ![Accu-Chek Insight -lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/accu_chek_insight_enabled.png)
    
       **Asetukset** avaa Accu-Chek Insight -ajurin asetukset (katso [Asetukset AAPS:ssä](#Accu-Chek-Insight-Pump-settings-in-aaps)).
    
       **Avaa lisäosa** (tai **Hallinta → Pumppu**) avaa Accu-Chek Insightin pumppunäkymän. Ennen kuin pumppu on yhdistetty, näkymä näyttää tältä:
    
       ![Accu-Chek Insightin pumppunäkymä ennen yhdistämistä](../images/v4/Pumps/accu_chek_insight_pump_screen.png)
    
    (accu-chek-insight-pairing)=
    ### Yhdistäminen
    
    * Napauta pumppunäkymässä **Insightin pariksi yhdistäminen**. Ohjattu pariksi yhdistäminen avautuu ja hakee lähellä olevia Bluetooth-laitteita (alla olevan kuvan yläosa).
    * Siirry Insight-pumpulla kohtaan **Menu** > **Settings** > **Communication** > **Add Device**. Pumppu näyttää seuraavan näytön (alla olevan kuvan alaosa), jossa on pumpun sarjanumero.
    
       ![Kuvakaappaus: Insight-yhdistäminen 1](../images/Insight_Pairing1.png)
    
    * Napauta puhelimessa Bluetooth-laitteiden luettelosta pumpun sarjanumeroa. Jos Android pyytää vahvistamaan yhdistämisen, napauta **Muodosta laitepari** (Pair).
    
       ![Kuvakaappaus: Insight-yhdistäminen 2](../images/Insight_Pairing2.png)
    
    * Sekä pumppu että puhelin näyttävät koodin. Tarkista, että koodit ovat samat molemmissa laitteissa. Vahvista pumpulla ja napauta puhelimessa **Kyllä**. (Napauta **Ei**, jos koodit eivät täsmää.)
    
       ![Kuvakaappaus: Insight-yhdistäminen 3](../images/Insight_Pairing3.png)
    
    * Puhelin näyttää ilmoituksen **Pariksi yhdistäminen valmis**. Palaa pumppunäkymään napauttamalla **Poistu**.
    
       ![Kuvakaappaus: Insight-yhdistäminen 4](../images/Insight_Pairing4.png)
    
    * Tarkista, että kaikki on kunnossa, katsomalla pumppunäkymää (**Hallinta → Pumppu**). Kun pumppu on yhdistetty, näkymässä on tietoja pumpusta, kuten **Sarjanumero**, **Valmistuspäivä**, **Julkaisuohjelmiston versio** ja **Bluetooth-osoite**.
    
       ![Kuvakaappaus: Insight-yhdistämisen tiedot](../images/Insight_PairingInformation.png)
    
       ```{admonition} Vanhempi kuvakaappaus
       :class: note
       Ensimmäisen kuvan yläosaa lukuun ottamatta yllä olevat pariksi yhdistämisen kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta ja voivat näyttää erilaisilta **AAPS** 4:ssä.
       ```
    
    * Voit poistaa yhdistämisen napauttamalla pumppunäkymässä **Pura pariliitos** ja vahvistamalla **Nollataanko pariliitoksen tiedot?**. Tämän jälkeen **Insightin pariksi yhdistäminen** -painike näkyy taas.
    
    Huomautus: Pumpun ja puhelimen välillä ei ole pysyvää yhteyttä. **AAPS** muodostaa yhteyden vain tarvittaessa (esimerkiksi asettaakseen tilapäisen basaalin, antaakseen boluksen tai lukeakseen pumpun historiatiedot). Muuten puhelimen akku ja pumpun paristo tyhjenisivät aivan liian nopeasti.
    
    (Accu-Chek-Insight-Pump-settings-in-aaps)=
    ## Asetukset AAPS:ssä
    
    Avaa asetukset **Accu-Chek Insight** -kortin **Asetukset**-painikkeella kohdassa **Kokoonpano** > **Pumppu** tai pumppunäkymän oikean yläkulman ratas-kuvakkeella.
    
    ![Accu-Chek Insight -ajurin asetukset](../images/v4/Pumps/accu_chek_insight_settings.png)
    
    **AAPS**:n Insight-asetuksissa voit ottaa käyttöön seuraavat asetukset:
    
    * **Kirjaa säiliön vaihdot**: kirjaa automaattisesti insuliiniampullin vaihdon, kun vaihdat ampullin pumppuun.
    
    * **Kirjaa letkun vaihdot**: lisää **AAPS**:n tietokantaan muistiinpanon, kun ajat pumpulla ”tube filling” -ohjelman (letkun täyttö).
    
    * **Kirjaa kanyylin vaihdot**: lisää **AAPS**:n tietokantaan muistiinpanon, kun ajat pumpulla ”cannula filling” -ohjelman (kanyylin täyttö). **Huomautus: Kanyylin vaihto nollaa myös Autosensin.**
    
    * **Kirjaa pariston vaihdot**: kirjaa pariston vaihdon, kun asetat pumppuun uuden pariston.
    
    * **Kirjaa käyttötilan muutokset**: lisää **AAPS**:n tietokantaan muistiinpanon aina, kun käynnistät, pysäytät tai keskeytät pumpun.
    
    * **Kirjaa hälytykset**: lisää **AAPS**:n tietokantaan muistiinpanon aina, kun pumppu antaa varoituksen (paitsi muistutuksia sekä boluksen ja TBR:n peruutuksia, joita ei kirjata).
    
    * **Ota TBR-emulointi käyttöön**: Insight-pumppu voi asettaa tilapäisiä basaaleja (TBR) vain 250 %:iin asti. Tämän rajan kiertämiseksi TBR-emulointi käskee pumppua antamaan lisäinsuliinin jatkettuna boluksena, jos pyydetään yli 250 %:n TBR:ää.
    
      **Huomautus: Käytä vain yhtä jatkettua bolusta kerrallaan. Useat samanaikaiset jatketut bolukset voivat aiheuttaa virheitä.**
    
    * **Poista värinä käytöstä manuaalisen boluksen annostelussa**: estää Insight-pumppua värisemästä, kun se antaa käsin annetun boluksen (tai jatketun boluksen). Käytettävissä vain Insightin laiteohjelmistossa 3.x.
    
    * **Poista värinä käytöstä automaattisen boluksen annostelussa**: estää Insight-pumppua värisemästä, kun se antaa automaattisen boluksen (SMB tai tilapäinen basaali TBR-emuloinnilla). Käytettävissä vain Insightin laiteohjelmistossa 3.x.
    
    * **Palautuksen vähimmäiskesto [s]** ja **Palautuksen enimmäiskesto [s]**: kuinka kauan **AAPS** odottaa ennen uutta yritystä epäonnistuneen yhteysyrityksen jälkeen. Voit valita 0–20 sekuntia. Jos sinulla on yhteysongelmia, valitse pidempi odotusaika.
        <br><br>Esimerkki: palautuksen vähimmäiskesto = 5 ja palautuksen enimmäiskesto = 20
        <br><br>ei yhteyttä -> odota <b>5</b> s.
          <br>  uusi yritys -> ei yhteyttä -> odota <b>6</b> s.
          <br>  uusi yritys -> ei yhteyttä -> odota <b>7</b> s.
          <br>  uusi yritys -> ei yhteyttä -> odota <b>8</b> s.
          <br>...
          <br>uusi yritys -> ei yhteyttä -> odota <b>20</b> s.
          <br>uusi yritys -> ei yhteyttä -> odota <b>20</b> s.
          <br>...
    
    * **Yhteyden katkaisun viive [s]**: kuinka kauan (sekunteina) **AAPS** odottaa ennen kuin se katkaisee yhteyden pumppuun toiminnon päätyttyä. Voit valita 0–15 sekuntia. Oletusarvo on 5 sekuntia.
    
    Ajanjaksoille, joina pumppu oli pysäytettynä, **AAPS** kirjaa 0 %:n tilapäisen basaalin.
    
    ### Pumppunäkymä
    
    Accu-Chek Insightin pumppunäkymä (**Hallinta → Pumppu**) näyttää pumpun nykyisen tilan, esimerkiksi **Tila**, **Viimeksi yhdistetty**, **Käyttötila**, **Paristo**, **Säiliön taso**, tämän päivän kokonaisannokset (**TDD-bolus**, **TDD-basaali**), basaalitasot ja viimeisimmän boluksen. Kun pumppu on yhdistetty, näkymässä on nämä painikkeet:
    
    * **Päivitä**: päivittää pumpun tilan.
    * **Ota TBR:n päättymisilmoitus käyttöön (pumpun asetus)** / **Poista TBR:n päättymisilmoitus käytöstä (pumpun asetus)**: tavallinen Insight-pumppu antaa hälytyksen, kun TBR päättyy. Tällä painikkeella hälytyksen voi kytkeä päälle tai pois ilman asetusohjelmistoa.
    * **Pura pariliitos**: poistaa yhdistämisen pumppuun (katso [Yhdistäminen](#accu-chek-insight-pairing)).
    
    ![Kuvakaappaus: Insightin tila](../images/Insight_Status2.png)
    
    ```{admonition} Vanhempi kuvakaappaus
    :class: note
    Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä pumppunäkymä näyttää erilaiselta, ja siinä on myös **Pura pariliitos** -painike.
    

## Pumpun asetukset

Määritä pumpun hälytykset seuraavasti:

* Menu > Settings > Device settings > Mode settings > Quiet > Signal > Sound
* Menu > Settings > Device settings > Mode settings > Quiet > Volume > 0 (poista kaikki palkit)
* Menu > Modes > Signal mode > Quiet

Tämä hiljentää kaikki pumpun hälytykset, jolloin AAPS voi päättää, onko hälytys sinulle merkityksellinen. Jos AAPS ei kuittaa hälytystä, sen voimakkuus kasvaa (ensin merkkiääni, sitten värinä).

(Accu-Chek-Insight-Pump-vibration)=

### Värinä

Pumpun laiteohjelmiston versiosta riippuen Insight värisee lyhyesti aina, kun bolus annetaan (esimerkiksi kun AAPS antaa SMB:n tai kun TBR-emulointi antaa jatketun boluksen).

* Laiteohjelmisto 1.x: ei värinää lainkaan (suunniteltu näin).
* Laiteohjelmisto 2.x: värinää ei voi poistaa käytöstä.
* Laiteohjelmisto 3.x: AAPS antaa boluksen äänettömästi.

Laiteohjelmiston version löydät valikosta.

## Pariston vaihto

Insightin pariston kesto loopin kanssa on 10–14 päivää, enintään 20 päivää. Tästä ilmoittanut käyttäjä käyttää Energizerin litiumparistoja.

Insight-pumpussa on pieni sisäinen akku, joka pitää tärkeät toiminnot, kuten kellon, käynnissä sillä aikaa, kun vaihdat irrotettavan pariston. Jos pariston vaihto kestää liian kauan, tämä sisäinen akku voi tyhjentyä, jolloin kello nollautuu ja sinua pyydetään syöttämään uusi aika ja päivämäärä uuden pariston asettamisen jälkeen. Jos näin käy, mitään AAPS:n ennen pariston vaihtoa tehtyjä merkintöjä ei enää oteta mukaan laskelmiin, koska oikeaa aikaa ei voida määrittää luotettavasti.

(Accu-Chek-Insight-Pump-insight-specific-errors)=

## Insightin omat virheet

### Jatkettu bolus

Käytä vain yhtä jatkettua bolusta kerrallaan, sillä useat samanaikaiset jatketut bolukset voivat aiheuttaa virheitä.

### Aikakatkaisu

Joskus Insight-pumppu ei vastaa, kun **AAPS** muodostaa yhteyttä. **AAPS** näyttää silloin ilmoituksen ”Aikakatkaisu kättelyn aikana - nollaa Bluetooth”.

![Insight: Bluetoothin nollaus](../images/Insight_ResetBT.png)

Jos näin käy, kytke Bluetooth pois päältä pumpusta JA puhelimesta noin 10 sekunniksi ja kytke se sitten takaisin päälle.

## Aikavyöhykkeiden ylittäminen Insight-pumpun kanssa

Tietoa aikavyöhykkeiden ylittämisestä matkoilla on kohdassa [Aikavyöhykkeet matkoilla pumppujen kanssa](#timezone-traveling-insight).

## Mistä saat apua

Insight-ajurin kehittää yhteisö **vapaaehtoisvoimin**. Ennen kuin pyydät apua:

1. **Lue** tämän dokumentaation asiaa koskeva kohta ja varmista, miten ominaisuuden on tarkoitus toimia.
2. **Kysy** [Discordin](https://discord.gg/4fQUWHZ4Mw) *#AAPS*-kanavalla tai jollakin muulla [yhteisön kanavalla](../GettingHelp/WhereCanIGetHelp.md).
3. **Ilmoita viasta**: hae ensin [olemassa olevista ilmoituksista (issues)](https://github.com/nightscout/AndroidAPS/issues); jos ongelmaasi ei ole listattu, avaa [uusi ilmoitus](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).

Kun pyydät apua, kerro puhelimesi merkki ja malli, Android-versio, **AAPS**-versio sekä selkeä kuvaus ongelmasta (mikä muuttui ja milloin se viimeksi toimi).