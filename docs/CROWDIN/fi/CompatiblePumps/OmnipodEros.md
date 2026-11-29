# Omnipod Eros

Nämä ohjeet koskevat Omnipod Eros -sukupolven pumpun määrittämistä (**EI Omnipod Dash**).

```{admonition} Omnipod Eros is being phased out
:class: note

Alkuperäinen [Omnipod System](https://www.omnipod.com/current-podders/resources/omnipod-system) -järjestelmä (johon kuuluvat sekä PDM-laite (Personal Diabetes Manager) että podi) poistuu käytöstä, ja päättymispäivä vaihtelee maittain. Esimerkiksi Kanadassa se ei ole enää saatavilla 30.6.2026 jälkeen. Jos käytät Eros-pumppua, suunnittele ajoissa siirtyminen tuettuun pumppuun.
```

**Tämä ohjelmisto on osa tee-se-itse (DIY) -keinohaimaratkaisua. Se ei ole valmis tuote, vaan SINUN on luettava, opittava ja ymmärrettävä järjestelmä ja sen käyttö. Olet itse yksin vastuussa siitä, mitä teet sillä.**

```{contents} Table of contents
:depth: 1
:local: true
```

## Laitteisto- ja ohjelmistovaatimukset

- **Podin viestintälaite**

> Osa, joka välittää viestinnän AAPS-puhelimestasi Eros-sukupolven podeihin.
> 
> > - ![OrangeLink](../images/omnipod/OrangeLink.png)  [OrangeLink-verkkosivusto](https://getrileylink.org/product/orangelink)
> > - ![RileyLink](../images/omnipod/RileyLink.png) [433MHz RileyLink](https://getrileylink.org/product/rileylink433)
> > - ![EmaLink](../images/omnipod/EmaLink.png)  [Emalink-verkkosivusto](https://github.com/sks01/EmaLink) - [Yhteystiedot](mailto:getemalink@gmail.com)
> > - ![DiaLink](../images/omnipod/DiaLink.png)  DiaLink - [Yhteystiedot](mailto:Boshetyn@ukr.net)
> > - ![LoopLink](../images/omnipod/LoopLink.png)  [LoopLink-verkkosivusto](https://www.getlooplink.org/) - [Yhteystiedot](https://jameswedding.substack.com/) - Testaamaton

- ![Android_phone](../images/omnipod/Android_phone.png)  **Matkapuhelin**

> Osa, jossa AAPS toimii ja joka lähettää ohjauskomennot podin viestintälaitteelle.
> 
> > - Tuettu [Android-puhelin](#Phones-list-of-tested-phones), johon **AAPS** ja siihen liittyvät osat on määritetty.

- ![Omnipod_Pod](../images/omnipod/Omnipod_Pod.png)  **Insuliinin annostelulaite**

> Osa, joka tulkitsee podin viestintälaitteelta vastaanotetut komennot, jotka ovat lähtöisin AAPS-puhelimestasi.
> 
> > - Uusi Omnipod-podi (Eros-sukupolvi – **EI DASH**)

Nämä ohjeet olettavat, että aloitat uuden podin käyttöjakson. Jos näin ei ole, ole kärsivällinen ja aloita tämä prosessi seuraavan podin vaihdon yhteydessä.

Tällä sivulla **RileyLink** tarkoittaa mitä tahansa yllä luetelluista podin viestintälaitteista.

## Ennen kuin aloitat

**TURVALLISUUS ENSIN** – älä tee tätä tilanteessa, jossa et pysty toipumaan virheestä (varapodit, insuliini, ladattu RileyLink ja puhelin ovat välttämättömiä).

**Omnipod PDM -laitteesi ei enää toimi, kun AAPS:n Omnipod-ajuri on aktivoinut podisi**. Aiemmin lähetit komennot Omnipod Eros -podiisi Omnipod PDM -laitteella. Omnipod Eros -podi sallii viestinnän vain yhdeltä laitteelta. Laite, joka aktivoi podin onnistuneesti, on siitä lähtien ainoa laite, joka saa viestiä podin kanssa. Tämä tarkoittaa, että kun aktivoit Omnipod Eros -podin RileyLinkillä AAPS:n Omnipod-ajurin kautta, **et voi enää käyttää PDM-laitettasi kyseisen podin kanssa**. AAPS:n Omnipod-ajuri ja RileyLink toimivat nyt PDM-laitteenasi. *Tämä EI tarkoita, että sinun pitäisi heittää PDM-laitteesi pois. Sitä kannattaa säilyttää varalaitteena ja hätätilanteita varten, jos AAPS ei toimi oikein.*

**Vain yksi RileyLink kerrallaan voi viestiä podin kanssa.** **AAPS** muistaa yhden pariksi yhdistetyn RileyLinkin. Jos yhdistät pariksi toisen, se korvaa aiemman.

**Podisi ei sammu, kun RileyLink on kantaman ulkopuolella.** Kun RileyLink on kantaman ulkopuolella tai signaali ei pääse aktiiviseen podiin, podi jatkaa basaali-insuliinin annostelua. Kun podi aktivoidaan, AAPS:ssä määritetty basaaliprofiili ohjelmoidaan uuteen podiin. Jos yhteys podiin katkeaa, podi palaa tähän basaaliprofiiliin. Et voi antaa uusia komentoja ennen kuin RileyLink on taas kantaman sisällä ja yhteys on palautunut.

**30 minuutin basaalitasoprofiileja EI tueta AAPS:ssä.** Jos olet uusi AAPS:n käyttäjä ja määrität basaalitasoprofiiliasi ensimmäistä kertaa, huomaa, että puolelta tunnilta alkavia basaalitasoja ei tueta. Sinun on muutettava basaalitasoprofiilisi niin, että tasot alkavat tasatunnein. Jos sinulla on esimerkiksi basaalitaso 1,1 yksikköä, joka alkaa klo 9.30 ja kestää 2 tuntia päättyen klo 11.30, se ei toimi.  Sinun on muutettava tämä 1,1 yksikön basaalitaso joko aikavälille 9.00–11.00 tai 10.00–12.00.  Vaikka Omnipod-laitteisto itsessään tukee basaalitasoprofiilin 30 minuutin jaksoja, AAPS:n algoritmit eivät tällä hetkellä pysty ottamaan niitä huomioon.

## Omnipod-ajurin käyttöönotto AAPS:ssä

Voit ottaa Omnipod-ajurin käyttöön AAPS:ssä **kahdella tavalla**:

### Vaihtoehto 1: Ohjattu käyttöönotto

Kun olet asentanut AAPS:n uuden version, **Ohjattu käyttöönotto** käynnistyy automaattisesti. Jos olet jo vienyt asetuksesi aiemmasta asennuksesta, voit tuoda ne ohjatussa käyttöönotossa. Jos kyseessä on uusi asennus, jatka alla olevien ohjeiden mukaan.

Etene [ohjatussa käyttöönotossa](../SettingUpAaps/SetupWizard.md), kunnes pääset **Pumppu**-vaiheeseen, ja valitse sitten **Omnipod Eros** (kuvauksessa lukee ”Pumppuintegraatio Omnipod Eros -pumpulle”).

![Ohjatun käyttöönoton Pumppu-vaihe, jossa Omnipod Eros](../images/setup-wizard/Wizard-Pump-Omnipod.png)

Ohjattu käyttöönotto ei yhdistä RileyLinkiäsi. Kun olet käynyt ohjatun käyttöönoton loppuun, avaa Omnipod-pumppunäkymä ja yhdistä RileyLink pariksi osion [RileyLinkin käyttöönotto](#OmnipodEros-rileylink-setup) ohjeiden mukaisesti.

**TAI**

### Vaihtoehto 2: Kokoonpano-näkymä

Avaa vasemman yläkulman **valikko** (☰) > **Kokoonpano** > **Pumppu** ja valitse **Omnipod Eros** -kohdan **valintanappi**.

Kun se on valittu, **Omnipod Eros** -kortissa näkyy kaksi painiketta, **Asetukset** ja **Avaa lisäosa**:

![Omnipod Eros -lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/omnipod_enabled.png)

**Asetukset** avaa Omnipod-ajurin asetukset (katso [Omnipodin asetukset](#OmnipodEros-omnipod-settings)):

![Omnipod-ajurin asetukset](../images/v4/Pumps/omnipod_settings.png)

**Avaa lisäosa** avaa Omnipod-pumppunäkymän. Voit avata sen myös milloin tahansa päänäkymästä valitsemalla **Hallinta** > **Pumppu**. Tällä sivulla siitä käytetään nimeä **Omnipod-pumppunäkymä**. Ennen kuin RileyLink on yhdistetty pariksi ja podi aktivoitu, näkymä näyttää tältä:

![Omnipod-pumppunäkymä ennen pariksi yhdistämistä](../images/v4/Pumps/omnipod_pump_screen.png)

### Omnipod-ajurin valinnan tarkistaminen

Voit varmistaa, että Omnipod-ajuri on käytössä, avaamalla päänäkymästä **Hallinta** > **Pumppu**. Sinun pitäisi nähdä yllä näytetty **Omnipod Eros** -pumppunäkymä. Jos et ole vielä yhdistänyt RileyLinkiä, **RileyLinkin tila** -kentässä lukee **Ei käynnistetty** ja **Podin tila** -kentässä **Ei aktiivista podia**.

## Omnipodin määritys

Kaikki podin ja RileyLinkin toiminnot ovat painikkeita [Omnipod-pumppunäkymässä](#OmnipodEros-omnipod-pod-tab) (**Hallinta** > **Pumppu**). Osa painikkeista näkyy vain tietyissä tilanteissa, esimerkiksi kun podi on aktiivinen.

> ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png) Päivitä podin yhteys ja tila
> 
> ![pod_management](../images/omnipod/ICONS/omnipod_overview_pod_management.png) Pod Management (podin hallinta: Aktivoi podi, Deaktivoi podi, Soita testiääni, RileyLink-tilastot ja Podin historia)

```{admonition} Older screenshot
:class: note
Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä ei ole **POD MGMT** -painiketta eikä Pod Management -valikkoa: **Päivitä** ja kaikki podin hallintatoiminnot ovat painikkeita Omnipod-pumppunäkymässä.
```

(OmnipodEros-rileylink-setup)=

### RileyLinkin käyttöönotto

Jos olet jo yhdistänyt RileyLinkin pariksi, jatka alla olevaan osioon [Podin aktivointi](#OmnipodEros-activating-a-pod).

*Huomautus: Hyvä visuaalinen merkki siitä, että RileyLink ei ole yhdistettynä, on se, että päänäkymän hoitopainikkeet (pikatoimintopalkki) puuttuvat. Näin käy myös noin 30 sekunnin ajan AAPS:n käynnistymisen jälkeen, kun se muodostaa yhteyttä RileyLinkiin.*

1. Varmista, että RileyLink on täyteen ladattu ja päällä.

2. Aseta RileyLink [lähelle puhelintasi](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) (noin 30 cm tai lähemmäs).

3. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Yhdistä RileyLink pariksi**.

4. **Yhdistä RileyLink pariksi** -näyttö alkaa heti etsiä Bluetooth-laitteita. Napauta RileyLinkiäsi löydettyjen laitteiden luettelossa.

   ![Yhdistä RileyLink pariksi -näyttö etsimässä laitteita](../images/omnipod/eros_pair_rileylink_scanning.png)

5. Kun näkyviin tulee **RileyLink yhdistetty pariksi** ja laitteesi nimi ja osoite, paina **OK**.

6. Tarkista Omnipod-pumppunäkymässä, että **RileyLinkin tila** muuttuu tilaan **Yhdistetty**. **Podin tila** -kentässä pitäisi lukea **Ei aktiivista podia**. Jos RileyLink ei yhdisty, paina **Nollaa RileyLink** tai käynnistä **AAPS** uudelleen.

![RileyLink_Setup_1](../images/omnipod/RileyLink_Setup_1.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_3](../images/omnipod/RileyLink_Setup_3.png) ![RileyLink_Setup_4](../images/omnipod/RileyLink_Setup_4.png)

![RileyLink_Setup_5](../images/omnipod/RileyLink_Setup_5.png)

![RileyLink_Setup_6](../images/omnipod/RileyLink_Setup_6.png)

```{admonition} Older screenshot
:class: note
Yllä olevat kuusi kuvakaappausta (vaiheen 6 jälkeen) ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä RileyLink yhdistetään Omnipod-pumppunäkymän **Yhdistä RileyLink pariksi** -painikkeella eikä Omnipodin asetusten kohdassa **RileyLink Configuration**, ja laitteiden etsintä alkaa automaattisesti.
```

```{note}
Jos haluat vaihtaa toiseen RileyLinkiin (esimerkiksi varalaitteeseen), paina uudelleen **Yhdistä RileyLink pariksi** ja valitse uusi laite. Se korvaa aiemmin pariksi yhdistetyn laitteen. Vanhaa laitetta ei tarvitse poistaa ensin.
```

(OmnipodEros-activating-a-pod)=

### Podin aktivointi

Ennen kuin voit aktivoida podin, varmista, että RileyLink on yhdistetty ja **RileyLinkin tila** -kentässä lukee **Yhdistetty**. **Aktivoi podi** -painike pysyy pois käytöstä, kunnes RileyLink on valmis.

*MUISTUTUS: Podin viestinnän kantama on podin aktivoinnin pariksi yhdistämisen aikana turvallisuussyistä rajallinen. Ennen pariksi yhdistämistä podin radiosignaali on heikompi, mutta pariksi yhdistämisen jälkeen se toimii täydellä signaaliteholla. Varmista näiden toimenpiteiden aikana, että podi on* [lähellä](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) *(noin 30 cm tai lähempänä) mutta ei RileyLinkin päällä tai aivan sen vieressä.*

01. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Aktivoi podi**.

    Jos et ole koskaan aktivoinut profiilia, ensin tulee näkyviin **Profiili vaaditaan** -vaihe. Valitse profiili, jota käytetään aktivoinnissa.

    > ![Activate_Pod_1](../images/omnipod/Activate_Pod_1.png) ![Activate_Pod_2](../images/omnipod/Activate_Pod_2.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Aktivoi podi** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
    > ```

02. Näkyviin tulee **Täytä podi** -näyttö. Täytä uusi podi 3 päivän tarvetta vastaavalla insuliinimäärällä ja kuuntele kahta piippausta. Ne tarkoittavat, että vähimmäismäärä 80 yksikköä on täytetty. Tyhjennä täyttöruisku kokonaan, vaikka olisit jo kuullut kaksi piippausta. Kun lasket 3 päivän insuliinin kokonaistarvetta, huomioi, että podin esitäyttö kuluttaa 12–15 yksikköä. Älä vielä poista podin neulansuojusta.

    > ![Activate_Pod_3](../images/omnipod/Activate_Pod_3.png)
    > 
    > Varmista, että uusi podi ja RileyLink ovat lähellä toisiaan (noin 30 cm tai lähempänä), ja paina **Seuraava**.

03. **Valitse insuliini** (näkyy vain, jos olet määrittänyt useamman kuin yhden insuliinin): valitse insuliini, jolla täytät podin, ja paina **Seuraava**. Aktivoinnin jälkeen tehdään profiilin vaihto tällä insuliinilla.

04. **Alusta podi** -näytössä podi aloittaa täytön (kuulet napsahduksen ja sen jälkeen sarjan tikittäviä ääniä, kun podi täyttää itsensä). Jos RileyLink on aktivoitavan podin kantaman ulkopuolella, saat virheilmoituksen **Ei vastausta podilta**. Jos näin käy, [siirrä RileyLink lähemmäs](#OmnipodEros-optimal-omnipod-and-rileylink-positioning) podia (noin 30 cm tai lähemmäs), mutta ei podin päälle tai aivan sen viereen, ja paina **Yritä uudelleen**.

    > ![Activate_Pod_4](../images/omnipod/Activate_Pod_4.png) ![Activate_Pod_5](../images/omnipod/Activate_Pod_5.png)

05. Kun täyttö onnistuu, näkyviin tulee vihreä valintamerkki ja **Seuraava**-painike tulee käyttöön. Paina **Seuraava**.

    > ![Activate_Pod_6](../images/omnipod/Activate_Pod_6.png)

06. **Pistokohdan sijainti** (näkyy vain, jos **Hallitse pumpun pistokohtien kiertoa** on käytössä kohdassa [Site Rotation](#Aapsscreens-site-rotation)): valitse, mihin kohtaan kehoa kiinnität podin, ja paina **Seuraava**.

07. Näkyviin tulee **Kiinnitä podi** -näyttö. Valmistele uuden podin pistokohta. Irrota podin muovinen neulansuojus ja kiinnitystarran valkoinen taustapaperi ja kiinnitä podi valitsemaasi kohtaan kehossasi. Jos kanyyli työntyy ulos, paina **Peruuta** ja hävitä podi. Kun olet valmis, paina **Seuraava**.

    > ![Activate_Pod_7](../images/omnipod/Activate_Pod_7.png)

08. Näkyviin tulee vahvistusikkuna: ”Kun painat OK, kanyyli asetetaan”. **Paina OK VAIN, jos olet valmis asettamaan kanyylin**.

    > ![Activate_Pod_8](../images/omnipod/Activate_Pod_8.png)

09. **Aseta kanyyli** -näytössä voi kestää jonkin aikaa, ennen kuin Omnipod vastaa ja asettaa kanyylin (enintään 1–2 minuuttia), joten ole kärsivällinen.

    > Jos RileyLink on aktivoitavan podin kantaman ulkopuolella, saat virheilmoituksen **Ei vastausta podilta**. Jos näin käy, siirrä RileyLink lähemmäs podia (noin 30 cm tai lähemmäs), mutta ei podin päälle tai aivan sen viereen, ja paina **Yritä uudelleen**.
    > 
    > Jos RileyLink on Bluetooth-kantaman ulkopuolella tai sillä ei ole aktiivista yhteyttä puhelimeen, saat virheilmoituksen **Ei vastausta RileyLinkiltä**. Jos näin käy, siirrä RileyLink lähemmäs puhelinta ja paina **Yritä uudelleen**.
    > 
    > *HUOM.: Ennen kanyylin asettamista on hyvä nipistää ihoa kanyylin asetuskohdan vierestä. Näin neula menee sisään helpommin, ja tukosten riski pienenee.*
    > 
    > ![Activate_Pod_9](../images/omnipod/Activate_Pod_9.png)
    > 
    > ![Activate_Pod_10](../images/omnipod/Activate_Pod_10.png) ![Activate_Pod_11](../images/omnipod/Activate_Pod_11.png)

10. Kun kanyyli on asetettu onnistuneesti, näkyviin tulee vihreä valintamerkki, ja **Seuraava**-painike tulee käyttöön. Paina **Seuraava**.

    > ![Activate_Pod_12](../images/omnipod/Activate_Pod_12.png)

11. Näkyviin tulee **Podi aktivoitu** -näyttö. Tarkista, että kanyyli on asettunut oikein, ja vaihda podi, jos epäilet, ettei se ole. Paina **Valmis**. Onnittelut! Olet nyt aloittanut uuden aktiivisen podin käyttöjakson.

    > ![Activate_Pod_13](../images/omnipod/Activate_Pod_13.png) 
    > 
    > ```{admonition} Older screenshot
    >     :class: note
    >     Vaiheiden 2–11 kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta, ja ne voivat näyttää erilaisilta **AAPS** 4:ssä. Vaiheet **Valitse insuliini** ja **Pistokohdan sijainti** eivät näy kuvissa.
    > ```

12. Palaat Omnipod-pumppunäkymään. **Aktivoi podi** -painikkeen tilalle tulee **Deaktivoi podi**, koska et voi aktivoida toista podia deaktivoimatta ensin aktiivista podia.

    Pumppunäkymässä näkyy nyt tietoja aktiivisesta podistasi, kuten nykyinen basaalitaso, säiliön taso, annosteltu insuliini, podin virheet ja hälytykset. Lisätietoja on osiossa [Omnipod-pumppunäkymä](#OmnipodEros-omnipod-pod-tab).

    ![Activate_Pod_14](../images/omnipod/Activate_Pod_14.png) ![Activate_Pod_15](../images/omnipod/Activate_Pod_15.png)

    ```{admonition} Older screenshot
    :class: note
    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä ei ole Pod Management -valikkoa: palaat suoraan Omnipod-pumppunäkymään, jossa **Deaktivoi podi** korvaa **Aktivoi podi** -painikkeen.
    ```

```{note}
Jos aktivointi keskeytyi täytön jälkeen (esimerkiksi sovellus suljettiin), paina uudelleen **Aktivoi podi**. Ohjattu toiminto jatkuu kanyylin asettamisen vaiheista.
```

### Podin deaktivointi

Normaalisti podin käyttöikä on kolme päivää (72 tuntia) ja lisäksi 8 tuntia podin vanhenemisvaroituksen jälkeen, eli podia voi käyttää yhteensä 80 tuntia.

Podin deaktivointi (joko vanhenemisen tai podin vian vuoksi):

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Deaktivoi podi**.

   > ![Deactivate_Pod_1](../images/omnipod/Deactivate_Pod_1.png) ![Deactivate_Pod_2](../images/omnipod/Deactivate_Pod_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Deaktivoi podi** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
   > ```

2. Varmista **Deaktivoi podi** -näytössä ensin, että RileyLink on lähellä podia mutta ei podin päällä tai aivan sen vieressä. Paina sitten **Seuraava**. Ikkunassa kysytään *Deaktivoitua podia ei voi käyttää uudelleen. Deaktivoidaanko tämä podi nyt?* Paina **OK** aloittaaksesi podin deaktivoinnin tai **Peruuta** säilyttääksesi sen. Deaktivointi keskeyttää kaiken insuliinin annostelun, eikä sitä voi perua.

   > ![Deactivate_Pod_3](../images/omnipod/Deactivate_Pod_3.png)

3. Näkyviin tulee **Deaktivoidaan podia** -näyttö, ja podi antaa vahvistuspiippauksen deaktivoinnin onnistumisesta.

   > ![Deactivate_Pod_4](../images/omnipod/Deactivate_Pod_4.png)
   > 
   > **JOS deaktivointi epäonnistuu** etkä kuule vahvistuspiippausta, saatat saada viestin **Ei vastausta RileyLinkiltä** tai **Ei vastausta podilta**. Yritä deaktivointia uudelleen painamalla **Yritä uudelleen**. Jos deaktivointi epäonnistuu toistuvasti, paina **Hävitä podi** ja vahvista. **AAPS** unohtaa sen jälkeen podin. Insuliinin annostelua **ei** ole keskeytetty, joten irrota podi kehostasi. Jos podisi hälyttää jatkuvasti (”screaming”), saatat joutua vaientamaan sen käsin (neulalla tai paperiliittimellä), koska **Hävitä podi** ei vaienna sitä.
   > 
   > > ![Deactivate_Pod_5](../images/omnipod/Deactivate_Pod_5.png)  ![Deactivate_Pod_6](../images/omnipod/Deactivate_Pod_6.png)

4. Vihreä valintamerkki tulee näkyviin, kun deaktivointi onnistuu. Paina **Seuraava**, niin näkyviin tulee **Podi deaktivoitu** -näyttö. Voit nyt irrottaa podin, koska aktiivinen käyttöjakso on deaktivoitu.

   > ![Deactivate_Pod_7](../images/omnipod/Deactivate_Pod_7.png)

5. Palaa Omnipod-pumppunäkymään painamalla **Valmis**.

   > ![Deactivate_Pod_8](../images/omnipod/Deactivate_Pod_8.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Vaiheiden 2–5 kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta, ja ne voivat näyttää erilaisilta **AAPS** 4:ssä.
   > ```

6. Tarkista Omnipod-pumppunäkymässä, että **RileyLinkin tila** -kentässä lukee **Yhdistetty** ja **Podin tila** -kentässä **Ei aktiivista podia**.

   > ![Deactivate_Pod_9](../images/omnipod/Deactivate_Pod_9.png)  ![Deactivate_Pod_10](../images/omnipod/Deactivate_Pod_10.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Valmis** palauttaa sinut suoraan Omnipod-pumppunäkymään; Pod Management -valikkoa tai **Omnipod (POD)** -välilehteä ei ole.
   > ```

### Insuliinin annostelun keskeyttäminen ja jatkaminen

Alla kuvataan, miten insuliinin annostelu keskeytetään ja miten sitä jatketaan.

*HUOMAUTUS – jos et näe **Keskeytä**-painiketta*, se on oletuksena piilotettu. Ota käyttöön **Näytä Keskeytä annostelu -painike pumppunäkymässä** [Omnipodin asetusten](#OmnipodEros-omnipod-settings) kohdassa **Muut**.

#### Insuliinin annostelun keskeyttäminen

Tällä komennolla asetat aktiivisen podin keskeytettyyn tilaan. Keskeytetyssä tilassa podi ei annostele lainkaan insuliinia. Tämä komento jäljittelee keskeytystoimintoa, jonka alkuperäinen Omnipod PDM -laite lähettää aktiiviselle podille.

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Keskeytä**. Keskeytyskomento lähetetään RileyLinkin kautta aktiiviselle podille.

2. Kun podi on keskeyttänyt kaiken insuliinin annostelun, **Podin tila** -kentässä lukee **Keskeytetty** ja **Keskeytä**-painikkeen tilalle tulee **Jatka annostelua**.

   > ![Suspend_Insulin_Delivery_1](../images/omnipod/Suspend_Insulin_Delivery_1.png) ![Suspend_Insulin_Delivery_2](../images/omnipod/Suspend_Insulin_Delivery_2.png)
   > 
   > ![Suspend_Insulin_Delivery_3](../images/omnipod/Suspend_Insulin_Delivery_3.png)
   > 
   > ![Suspend_Insulin_Delivery_4](../images/omnipod/Suspend_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä nämä vaiheet tehdään Omnipod-pumppunäkymässä eikä **Omnipod (POD)** -välilehdellä, ja tulos näkyy **Podin tila** -kentässä.
   > ```

Jos komento epäonnistuu, **Varoitus**-ikkunassa näkyy ”Annostelun keskeyttäminen epäonnistui” ja syy. Tarkista RileyLinkin yhteys ja yritä uudelleen.

#### Insuliinin annostelun jatkaminen

Tällä komennolla käsket aktiivista, tällä hetkellä keskeytettyä podia jatkamaan insuliinin annostelua. Kun komento on käsitelty onnistuneesti, insuliinin annostelu jatkuu normaalisti nykyisellä basaalitasolla, joka määräytyy aktiivisen basaaliprofiilin ja kellonajan mukaan. Podi hyväksyy taas bolus-, TBR- ja SMB-komennot.

1. Avaa Omnipod-pumppunäkymä ja tarkista, että **Podin tila** -kentässä lukee **Keskeytetty**. Paina **Jatka annostelua**.

2. Kun komento onnistuu, **Podin tila** -kentässä lukee taas **Käynnissä** ja **Jatka annostelua** -painike katoaa (**Keskeytä**-painike näkyy taas, jos olet ottanut sen käyttöön).

   > ![Resume_Insulin_Delivery_1](../images/omnipod/Resume_Insulin_Delivery_1.png) ![Resume_Insulin_Delivery_2](../images/omnipod/Resume_Insulin_Delivery_2.png)
   > 
   > ![Resume_Insulin_Delivery_3](../images/omnipod/Resume_Insulin_Delivery_3.png)
   > 
   > ![Resume_Insulin_Delivery_4](../images/omnipod/Resume_Insulin_Delivery_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä nämä vaiheet tehdään Omnipod-pumppunäkymässä eikä **Omnipod (POD)** -välilehdellä, ja tulos näkyy **Podin tila** -kentässä.
   > ```

Jos komento epäonnistuu, **Varoitus**-ikkunassa näkyy ”Annostelun jatkaminen epäonnistui” ja syy. Tarkista RileyLinkin yhteys ja yritä uudelleen.

### Podin hälytysten hiljentäminen

*HUOMAUTUS – **Hiljennä hälytykset** -painike näkyy Omnipod-pumppunäkymässä vain, kun podilla on aktiivinen hälytys (esimerkiksi podin vanheneminen tai säiliö lähes tyhjä), ja vain jos **Hiljennä podin hälytykset automaattisesti** ei ole käytössä.*

Alla kuvataan, miten vaiennat podin piippaukset, jotka alkavat, kun podi saavuttaa varoitusajan ennen vanhenemistaan. Tämä varoitusaika asetetaan Omnipodin **Hälytykset**-asetusten kohdassa **Hälytys tuntia ennen sammumista (80 tuntia)**. Podin enimmäiskäyttöikä on 80 tuntia (3 päivää 8 tuntia), mutta Insulet suosittelee, ettei 72 tunnin (3 päivän) rajaa ylitetä.

*HUOMAUTUS – Jos olet ottanut käyttöön Omnipodin **Hälytykset**-asetusten kohdan **Hiljennä podin hälytykset automaattisesti**, **AAPS** vaientaa hälytyksen automaattisesti seuraavan podin kanssa tapahtuvan viestinnän yhteydessä, eikä sinun tarvitse tehdä sitä käsin.*

1. Kun varoitusaika saavutetaan, podi piippaa kertoakseen, että se vanhenee pian ja on vaihdettava. Omnipod-pumppunäkymän **Podi vanhenee** -kenttä näyttää podin tarkan vanhenemisajan (72 tuntia aktivoinnin jälkeen); se muuttuu **keltaiseksi** 4 tuntia ennen sitä. **Podin ehdoton päättymisaika** näyttää, milloin podi lopettaa insuliinin annostelun. **Podin aktiiviset hälytykset** -kentässä lukee **Podi vanhenee pian**, ja **Hiljennä hälytykset** -painike tulee näkyviin. **AAPS** näyttää myös ilmoituksen podin lähestyvästä vanhenemisesta.

   > ![Acknowledge_Alerts_1](../images/omnipod/Acknowledge_Alerts_1.png) ![Acknowledge_Alerts_2](../images/omnipod/Acknowledge_Alerts_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **ACK ALERTS** -painikkeen nimi on **Hiljennä hälytykset**, ja se on Omnipod-pumppunäkymässä.
   > ```

2. Paina **Hiljennä hälytykset**. RileyLink lähettää podille komennon lopettaa vanhenemisvaroituksen piippaukset.

   > ![Acknowledge_Alerts_3](../images/omnipod/Acknowledge_Alerts_3.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä painikkeen nimi on **Hiljennä hälytykset**.
   > ```

3. Kun hälytykset on vaiennettu, podi piippaa kahdesti. **Podin aktiiviset hälytykset** -kentässä ei enää näy varoitusta, **Hiljennä hälytykset** -painike katoaa ja podi lopettaa vanhenemisvaroituksen piippaukset.

   > ![Acknowledge_Alerts_4](../images/omnipod/Acknowledge_Alerts_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä tulos näkyy Omnipod-pumppunäkymässä: varoitus katoaa **Podin aktiiviset hälytykset** -kentästä.
   > ```

Jos komento epäonnistuu (esimerkiksi RileyLink on podin kantaman ulkopuolella), **Varoitus**-ikkunassa näkyy ”Hälytysten hiljentäminen epäonnistui” ja syy. Siirrä RileyLink lähemmäs podia ja yritä uudelleen.

![Acknowledge_Alerts_5](../images/omnipod/Acknowledge_Alerts_5.png)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä **Varoitus**-ikkunassa näkyy ”Hälytysten hiljentäminen epäonnistui” ja syy.
```

(OmnipodEros-view-pod-history)=

### Podin historiatietojen tarkastelu

Tässä osiossa näytetään, miten voit tarkastella aktiivisen podisi historiaa ja suodattaa sitä eri toimintoluokkien mukaan. Podin historiatyökalulla näet toiminnot ja tulokset, jotka on lähetetty tällä hetkellä aktiiviselle podillesi sen kolmen päivän (72–80 tunnin) käyttöiän aikana.

Tämä toiminto on hyödyllinen, kun haluat tarkistaa annetut bolukset, TBR:t ja basaalimuutokset, joiden onnistumisesta et ole varma. Muut luokat ovat yleisesti hyödyllisiä ongelmien vianmäärityksessä ja vikaan johtaneiden tapahtumien järjestyksen selvittämisessä.

*HUOMAUTUS:* **Epävarmat komennot** näkyvät podin historiassa, mutta niiden luonteen vuoksi et voi varmistaa niiden paikkansapitävyyttä.

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Podin historia**.

   > ![Pod_History_1](../images/omnipod/Pod_History_1.png) ![Pod_History_2](../images/omnipod/Pod_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Podin historia** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
   > ```

2. **Podin historia** -näytössä luetellaan kaikki podin toiminnot ja niiden tulokset uusimmasta alkaen päivittäin ryhmiteltyinä. Oletuksena on valittuna **Kaikki**. Napauta jotakin yläreunan suodatinpainikkeista, jos haluat näyttää vain yhden luokan. Palaa Omnipod-pumppunäkymään vasemman yläkulman takaisin-nuolella.

   > ![Podin historia -näyttö ja suodatinpainikkeet](../images/omnipod/Pod_History_3.png)

   > ![Pod_History_4](../images/omnipod/Pod_History_4.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Toinen kuvakaappaus on **AAPS**:n aiemmasta versiosta, ja se voi näyttää erilaiselta **AAPS** 4:ssä.
   > ```

### RileyLinkin asetusten ja historian tarkastelu

**RileyLink-tilastot** -näyttö näyttää RileyLinkisi ja aktiivisen podin asetukset sekä molempien viestintähistorian. Siinä on kaksi välilehteä: **Asetukset** ja **Historia**.

**RileyLink-tilastot** -painike on oletuksena piilotettu. Jos haluat sen näkyviin Omnipod-pumppunäkymään, ota käyttöön **Näytä RileyLink-tilastot-painike Podin hallinta -valikossa** [Omnipodin asetusten](#OmnipodEros-omnipod-settings) kohdassa **Muut**.

#### Podin viestintälaitteen Bluetooth-yhteyden palauttaminen käsin

Jos podin viestintälaitteesi on ollut jonkin aikaa puhelimesi Bluetooth-kantaman ulkopuolella, Omnipod-pumppunäkymän **RileyLinkin tila** -kentässä voi lukea **RileyLinkiin ei saada yhteyttä**. **AAPS** yhdistää yleensä uudelleen itsestään, kun laite on taas kantaman sisällä. Jos näin ei käy:

1. Varmista, että RileyLink on päällä, ladattu ja lähellä puhelintasi.

2. Paina Omnipod-pumppunäkymässä **Nollaa RileyLink**. Viesti **RileyLinkin asetukset nollattu** vahvistaa toiminnon. Katso alempana [Nollaa RileyLink -huomautukset](#OmnipodEros-reset-rileylink-config-notes).

3. Jos **Bluetooth-yhteys** ei palaudu, kokeile kytkeä puhelimesi Bluetooth-toiminto käsin **pois** ja takaisin **päälle**.

4. Jos yhteys ei vieläkään palaa, paina **Yhdistä RileyLink pariksi** ja valitse RileyLinkisi uudelleen.

5. Kun yhteys on palautunut, **RileyLinkin tila** -kentässä lukee **Yhdistetty**. Voit tarkistaa myös **Yhteyden tila** -kentän **RileyLink-tilastot** -näytön **Asetukset**-välilehdeltä. Onnittelut, olet nyt yhdistänyt määrittämäsi podin viestintälaitteen uudelleen AAPS:ään!

![RileyLink_Bluetooth_Reset_1](../images/omnipod/RileyLink_Bluetooth_Reset_1.png) ![RileyLink_Bluetooth_Reset_2](../images/omnipod/RileyLink_Bluetooth_Reset_2.png)

![RileyLink_Bluetooth_Reset_3](../images/omnipod/RileyLink_Bluetooth_Reset_3.png)

![RileyLink_Bluetooth_Reset_4](../images/omnipod/RileyLink_Bluetooth_Reset_4.png)

![RileyLink_Bluetooth_Reset_5](../images/omnipod/RileyLink_Bluetooth_Reset_5.png)

```{admonition} Older screenshot
:class: note
Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä yhteys palautetaan Omnipod-pumppunäkymän painikkeilla **Nollaa RileyLink** tai **Yhdistä RileyLink pariksi** eikä RileyLink Settings -näytön päivityspainikkeella.
```

#### Podin viestintälaitteen ja aktiivisen podin asetukset

Tämä näkymä näyttää tiedot ja tilan sekä tällä hetkellä pariksi yhdistetystä podin viestintälaitteesta että tällä hetkellä aktiivisesta Omnipod Eros -podista. Tiedot päivittyvät automaattisesti.

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **RileyLink-tilastot**. **Asetukset**-välilehdellä näkyvät tällä hetkellä yhdistetty **RileyLink** ja aktiivinen podi (**Laite**).

   > ![RileyLink_Statistics_Settings_1](../images/omnipod/RileyLink_Statistics_Settings_1.png) ![RileyLink_Statistics_Settings_2](../images/omnipod/RileyLink_Statistics_Settings_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **RileyLink-tilastot** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
   > ```

   > ![RileyLink_Statistics_Settings_3](../images/omnipod/RileyLink_Statistics_Settings_3.png)

##### RileyLinkin kentät

> - **Osoite:** Yhdistetyn podin viestintälaitteen MAC-osoite.
> - **Nimi:** Yhdistetyn podin viestintälaitteen Bluetooth-nimi.
> - **Akun varaus:** Yhdistetyn podin viestintälaitteen akun nykyinen varaustaso. Näkyy vain, kun **Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus** on käytössä.
> - **Yhteyden tila**: Podin viestintälaitteen ja AAPS-puhelimen välisen Bluetooth-yhteyden nykyinen tila.
> - **Yhteysvirhe:** Jos podin viestintälaitteen Bluetooth-yhteydessä on virhe, sen tiedot näkyvät tässä.
> - **Laiteohjelmiston versio:** Tällä hetkellä yhdistetyn podin viestintälaitteen laiteohjelmistoversio.

##### Laitteen kentät – kun podi on aktiivinen

> - **Laitteen tyyppi:** Podin viestintälaitteen kanssa viestivän laitteen tyyppi (Omnipod (Eros)).
> - **Asetettu laitemalli:** Sen laitteen malli, joka on määritetty viestimään podin viestintälaitteen kanssa.
> - **Yhdistetty laitemalli:** Sen laitteen malli, joka viestii tällä hetkellä podin viestintälaitteen kanssa.
> - **Pumpun sarjanumero:** Tällä hetkellä aktivoidun podin sarjanumero.
> - **Pumpun taajuus:** Radiotaajuus, jolla podin kanssa viestitään.
> - **Viimeksi käytetty taajuus:** Viimeisin tunnettu radiotaajuus, jolla podi viesti podin viestintälaitteen kanssa.
> - **Viimeisin yhteys laitteeseen:** Päivämäärä ja kellonaika, jolloin podi oli viimeksi yhteydessä podin viestintälaitteeseen.

(omnipod-eros-rileylink-and-active-pod-history)=
#### RileyLinkin ja aktiivisen podin historia

Tällä välilehdellä luetellaan uusimmasta alkaen RileyLinkin tai tällä hetkellä yhdistetyn podin jokainen tila tai toiminto. Historia on käytettävissä vain tällä hetkellä aktiiviselle podille. Podin vaihdon jälkeen tämä historia poistetaan, ja vain uuden aktivoidun podin tapahtumat tallennetaan ja näytetään.

1. Avaa Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**), paina **RileyLink-tilastot** ja napauta sitten **Historia**-välilehteä.

   > ![RileyLink_Statistics_History_1](../images/omnipod/RileyLink_Statistics_History_1.png) ![RileyLink_Statistics_History_2](../images/omnipod/RileyLink_Statistics_History_2.png) 
   > 
   > ```{admonition} Older screenshot
   >    :class: note
   >    Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **RileyLink-tilastot** on painike Omnipod-pumppunäkymässä eikä **POD MGMT** -valikossa.
   > ```

   > ![RileyLink_Statistics_History_3](../images/omnipod/RileyLink_Statistics_History_3.png)

##### Kentät

Jokaisessa merkinnässä näkyy:

> - **Laite:** Laite, jota toiminto tai tila koskee.
> - **Aika:** Tapahtuman kellonaika.
> - **Tila tai toiminto:** Laitteen tila tai sen suorittama toiminto.

(OmnipodEros-omnipod-pod-tab)=

## Omnipod-pumppunäkymä

Alla selitetään **Omnipod-pumppunäkymän** tilakentät ja painikkeet (**Hallinta** > **Pumppu** tai **Kokoonpano** > **Pumppu** > **Avaa lisäosa**).

Oikean yläkulman rataskuvake avaa [Omnipodin asetukset](#OmnipodEros-omnipod-settings).

*HUOMAUTUS: Jos jossakin tilakentässä lukee (epävarma), päivitä podin tila ja poista merkintä painamalla **Päivitä**.*

![Omnipod-pumppunäkymä](../images/v4/Pumps/omnipod_pump_screen.png)

![Omnipod_Tab](../images/omnipod/Omnipod_Tab.png)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta, jossa tämä näkymä oli **Omnipod (POD)** -välilehti. **AAPS** 4:ssä se on Omnipod-pumppunäkymä, ja osa kenttien nimistä ja painikkeista on erilaisia.
```

### Kentät

- **RileyLinkin tila:** Näyttää RileyLinkin nykyisen yhteystilan. Virheet näytetään punaisella.

- *Ei käynnistetty* – RileyLinkiä ei ole vielä yhdistetty tai yhteys ei ole alkanut.
- *RileyLinkiin ei saada yhteyttä* – podin viestintälaite ei ole puhelimen Bluetooth-kantaman sisällä, se on sammutettu tai siinä on vika, joka estää Bluetooth-viestinnän.
- *RileyLink valmis* – podin viestintälaite on päällä ja muodostaa parhaillaan Bluetooth-yhteyttä.
- *Yhdistetty* – podin viestintälaite on päällä, yhdistetty ja pystyy viestimään Bluetoothin kautta.

- **Yksilöllinen tunnus:** Näyttää aktiivisen podin osoitteen.

- **Eränumero (LOT):** Näyttää aktiivisen podin eränumeron (LOT).

- **Järjestysnumero:** Näyttää podin sarjanumeron (TID).

- **Laiteohjelmiston versio:** Näyttää aktiivisen podin laiteohjelmistoversion.

- **Podin aika:** Näyttää aktiivisen podin nykyisen kellonajan. Se korostetaan, kun se poikkeaa puhelimen kellonajasta yli 5 minuuttia.

- **Podi vanhenee:** Näyttää päivämäärän ja kellonajan, jolloin aktiivinen podi vanhenee. Teksti muuttuu keltaiseksi viimeisten 4 tunnin aikana ennen tätä hetkeä. Se ei koskaan muutu punaiseksi, koska podi jatkaa insuliinin annostelua tämän jälkeenkin.

- **Podin ehdoton päättymisaika:** Näyttää podin lisäajan päättymisen (8 tuntia **Podi vanhenee** -ajan jälkeen, jolloin podin enimmäiskäyttöikä on 80 tuntia). Teksti muuttuu keltaiseksi, kun lisäaika alkaa (**Podi vanhenee** -hetkellä), ja punaiseksi viimeisten 4 tunnin aikana ennen lopullista päättymistä. Lisäajan aikana kentässä näkyy myös jäljellä oleva aika, esimerkiksi *(17 min jäljellä)*. Podi lopettaa insuliinin annostelun lopullisessa päättymishetkessä, ja se on vaihdettava.

- **Podin tila:** Näyttää aktiivisen podin tilan (esimerkiksi **Ei aktiivista podia**, **Käynnissä** tai **Keskeytetty**).

- **Viimeisin yhteys:** Näyttää, milloin aktiiviseen podiin saatiin viimeksi yhteys. Teksti muuttuu punaiseksi, kun [pumpun yhteyskatkon raja](#OmnipodEros-troubleshooting) ylittyy.

- *Hetki sitten* – alle 20 sekuntia sitten.
- *Alle minuutti sitten* – yli 20 mutta alle 60 sekuntia sitten.
- *1 minuutti sitten* – yli 60 mutta alle 120 sekuntia (2 min) sitten
- *XX minuuttia sitten* – yli 2 minuuttia sitten; XX on minuuttien määrä

- **Viimeisin bolus:** Näyttää aktiiviselle podille lähetetyn viimeisimmän boluksen annoksen ja suluissa, kuinka kauan sitten se annettiin.

- **Perusbasaalitaso:** Näyttää basaalitasoprofiilin nykyiselle kellonajalle ohjelmoidun basaalitason.

- **Tilapäinen basaalitaso:** Näkyy vain, kun tilapäinen basaali on käynnissä. Näyttää sen seuraavassa muodossa:

- Yksikköä / tunti @ TBR:n antamisen kellonaika (kulunut aika minuutteina / TBR:n kokonaiskesto minuutteina)
- *Esimerkki:* 0.00U/h @18:25 ( 90/120 minutes)

- **Säiliö:** Näyttää **Yli 50 U jäljellä**, kun säiliössä on yli 50 yksikköä jäljellä. Tätä pienemmillä arvoilla näytetään yksiköiden likimääräinen määrä. Teksti muuttuu punaiseksi, kun määrä laskee alle [Hälytykset-asetuksissa](#OmnipodEros-omnipod-settings) määritetyn säiliön alarajan.

- **Annosteltu yhteensä:** Näyttää säiliöstä annostellun insuliinin kokonaismäärän yksikköinä. *Huomaa, että tämä on likiarvo, koska podin esitäyttö ja täyttö eivät ole tarkkoja toimenpiteitä.*

- **Podin aktiiviset hälytykset:** Varattu aktiivisen podin parhaillaan käynnissä oleville hälytyksille. Käytetään yleensä, kun podin vanheneminen on ylittänyt 72 tuntia ja podin omat piippaushälytykset ovat käynnissä.

- **Virheet:** Näyttää viimeisimmän virheen (punaisella). Tarkista [podin historia](#OmnipodEros-view-pod-history), [RileyLinkin historia](#omnipod-eros-rileylink-and-active-pod-history) ja lokitiedostot aiempien virheiden ja tarkempien tietojen löytämiseksi.

### Painikkeet

Pumppunäkymän alareunan painikkeet vaihtuvat tilanteen mukaan. Painikkeet, joita ei voi juuri nyt käyttää, näkyvät harmaina, esimerkiksi silloin, kun RileyLink ei ole yhdistettynä.

**Podin tilapainikkeet** (näkyvät, kun podi on aktiivinen):

- **Päivitä:** Lähettää aktiiviselle podille päivityskomennon, joka päivittää podin tilan. Käytä sitä podin tilan päivittämiseen ja niiden tilakenttien tyhjentämiseen, joissa lukee (epävarma). Katso lisätietoja alempana olevasta [vianmääritysosiosta](#OmnipodEros-troubleshooting).

  ![refresh_pod_status](../images/omnipod/ICONS/omnipod_overview_refresh_pod_status.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä tämä on Omnipod-pumppunäkymän tekstipainike **Päivitä**.
  ```

- **Hiljennä hälytykset:** Vaientaa podin vanhenemisen ja säiliön lähes tyhjän tilan piippaukset ja ilmoitukset. Näkyy vain, kun podilla on aktiivinen hälytys ja **Hiljennä podin hälytykset automaattisesti** ei ole käytössä. Kun hälytykset on vaiennettu, painike katoaa.

  ![ack_alerts](../images/omnipod/ICONS/omnipod_overview_ack_alerts.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä tämän painikkeen nimi on **Hiljennä hälytykset**.
  ```

- **Aseta aika:** Päivittää podin kellonajan puhelimesi nykyiseen kellonaikaan. Näkyy vain, kun podin kellonaika poikkeaa puhelimen kellonajasta yli 5 minuuttia.

  ![set_time](../images/omnipod/ICONS/omnipod_overview_set_time.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä tämä on Omnipod-pumppunäkymän tekstipainike **Aseta aika**.
  ```

- **Keskeytä:** Keskeyttää insuliinin annostelun aktiivisessa podissa. Näkyy vain, jos se on otettu käyttöön asetuksissa (**Näytä Keskeytä annostelu -painike pumppunäkymässä**).

  ![suspend](../images/omnipod/ICONS/omnipod_overview_suspend.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä tämä on Omnipod-pumppunäkymän tekstipainike **Keskeytä**.
  ```

- **Jatka annostelua:** Jatkaa insuliinin annostelua tällä hetkellä keskeytetyssä aktiivisessa podissa. Näkyy vain, kun podi on keskeytetty.

  ![resume](../images/omnipod/ICONS/omnipod_overview_resume.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä tämä on Omnipod-pumppunäkymän tekstipainike **Jatka annostelua**.
  ```

**Podin ja RileyLinkin hallintapainikkeet:**

![Omnipod_Tab_Pod_Management](../images/omnipod/Omnipod_Tab_Pod_Management.png)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä ei ole Pod Management -valikkoa: nämä toiminnot ovat painikkeita suoraan Omnipod-pumppunäkymässä.
```

- **Aktivoi podi:** Täyttää ja aktivoi uuden podin. Näkyy, kun yksikään podi ei ole aktiivinen. Se on käytettävissä vain, kun RileyLink on yhdistetty.

  ![activate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_activate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Aktivoi podi** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Deaktivoi podi:** Deaktivoi tällä hetkellä aktiivisen podin. Näkyy heti, kun podi on yhdistetty pariksi, myös silloin, kun aktivointi pysähtyi kesken (esimerkiksi koska podi vikaantui aktivoinnin aikana). Se on käytettävissä vain, kun RileyLink on yhdistetty. **AAPS** pyytää sinua vahvistamaan ennen kuin se deaktivoi podin.

- Tällä komennolla deaktivoit hälyttävän (”screaming”) podin (virhe 49).
- Jos deaktivointi epäonnistuu, ohjattu deaktivointi tarjoaa **Hävitä podi** -vaihtoehdon.

  ![deactivate_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_deactivate_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Deaktivoi podi** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Soita testiääni:** Soittaa painettaessa podista yhden testipiippauksen. Näkyy, kun podi on yhdistetty pariksi.

  ![play_test_beep](../images/omnipod/ICONS/omnipod_overview_pod_management_play_test_beep.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Soita testiääni** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Podin historia:** Näyttää aktiivisen podin toimintahistorian. Katso [Podin historian tarkastelu](#OmnipodEros-view-pod-history).

  ![pod_history](../images/omnipod/ICONS/omnipod_overview_pod_management_pod_history.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Podin historia** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Yhdistä RileyLink pariksi:** Etsii podin viestintälaitteesi ja yhdistää sen. Katso [RileyLinkin käyttöönotto](#OmnipodEros-rileylink-setup).

- **RileyLink-tilastot:** Avaa RileyLink-tilastot -näytön, jossa on kaksi välilehteä. Näkyy vain, jos se on otettu käyttöön asetuksissa (**Näytä RileyLink-tilastot-painike Podin hallinta -valikossa**).

- **Asetukset** – näyttää RileyLinkin ja aktiivisen podin asetustiedot
- **Historia** – näyttää RileyLinkin ja podin viestintähistorian

  ![rileylink_stats](../images/omnipod/ICONS/omnipod_overview_pod_management_rileylink_stats.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **RileyLink-tilastot** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

- **Nollaa RileyLink:** Nollaa tällä hetkellä yhdistetyn podin viestintälaitteen määritykset. Kun viestintä aloitetaan, RileyLinkiin lähetetään ja asetetaan tiettyjä tietoja:

- Muistirekisterit asetetaan
- Viestintäprotokollat asetetaan
- Viritetty radiotaajuus asetetaan
  > 
  > Katso alempana [lisähuomautukset](#OmnipodEros-reset-rileylink-config-notes).

  ![reset_rileylink_config](../images/omnipod/ICONS/omnipod_overview_pod_management_reset_rileylink_config.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä tämän painikkeen nimi on **Nollaa RileyLink**, ja se on Omnipod-pumppunäkymässä.
  ```

- **Hävitä podi:** Hävittää vahvistuksen jälkeen vastaamattoman podin tilatiedot. Näkyy vain, kun podi on käynnistetty mutta sitä ei ole yhdistetty pariksi kokonaan, jolloin asianmukainen deaktivointi ei ole enää mahdollista:

- **Podia ei ole yhdistetty pariksi kokonaan**, joten se ei reagoi deaktivointikomentoihin.
- **Podi on jumissa** pariksi yhdistämisen aikana vaiheiden välissä.
- **Podi ei yhdisty pariksi lainkaan.**
  > 
  > Kun olet hävittänyt podin, **AAPS** ei voi enää viestiä sen kanssa. Irrota podi kehostasi.

  ![discard_pod](../images/omnipod/ICONS/omnipod_overview_pod_management_discard_pod.png)

  ```{admonition} Older screenshot
  :class: note
  Yllä oleva kuvakaappaus on **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä **Hävitä podi** on painike Omnipod-pumppunäkymässä eikä Pod Management -valikossa.
  ```

(OmnipodEros-reset-rileylink-config-notes)=

#### *Nollaa RileyLink -huomautukset*

- Tätä toimintoa käytetään pääasiassa silloin, kun aktiivinen podin viestintälaite ei vastaa ja viestintä on jumissa.
- Jos podin viestintälaite sammutetaan ja käynnistetään uudelleen, paina **Nollaa RileyLink**, jotta nämä viestintäparametrit asetetaan uudelleen podin viestintälaitteeseen.
- Jos tätä EI tehdä, AAPS on käynnistettävä uudelleen, kun podin viestintälaite on sammutettu ja käynnistetty uudelleen.
- Tätä painiketta **EI TARVITSE** painaa, kun vaihdat podin viestintälaitteesta toiseen.

(OmnipodEros-omnipod-settings)=

## Omnipodin asetukset

Avaa Omnipod-ajurin asetukset jommallakummalla tavalla:

- paina Omnipod-pumppunäkymän (**Hallinta** > **Pumppu**) oikean yläkulman rataskuvaketta, tai
- avaa vasemman yläkulman **valikko** (☰) > **Kokoonpano** > **Pumppu** ja paina **Omnipod Eros** -kortin **Asetukset**-painiketta.

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png)

```{admonition} Older screenshot
:class: note
Yllä oleva kuvakaappaus on aiemmasta **AAPS**-versiosta. **AAPS** 4:ssä asetukset avataan **Omnipod Eros** -kortin **Asetukset**-painikkeella tai Omnipod-pumppunäkymän rataskuvakkeella eikä **Kokoonpano**-näkymän asetusrattaalla tai kolmen pisteen valikosta.
```

Asetukset on ryhmitelty alla luetellulla tavalla. Laajenna ryhmä napauttamalla sitä. Useimmat kohdat ovat kytkimiä, jotka voit ottaa käyttöön tai poistaa käytöstä:

![Omnipod-ajurin asetukset](../images/v4/Pumps/omnipod_settings.png)

*HUOMAUTUS: Tähti (\*) tarkoittaa, että asetus on oletuksena käytössä.*

### RileyLink

Podin viestintälaitteen asetukset. Itse laite yhdistetään pumppunäkymän **Yhdistä RileyLink pariksi** -painikkeella (katso [RileyLinkin käyttöönotto](#OmnipodEros-rileylink-setup)).

- **Käytä hakua:** Etsii laitteita ennen yhdistämistä OrangeLinkiin. Tämä voi parantaa yhteyksiä. Sitä voi tarvittaessa käyttää myös muiden RileyLink-kloonien kanssa.

- **Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus:** Ilmoittaa OrangeLinkin/EmaLinkin/DiaLinkin todellisen akun varaustason. Kaikkien OrangeLinkin/EmaLinkin/DiaLinkin käyttäjien on **erittäin suositeltavaa** ottaa tämä asetus käyttöön.

- EI toimi alkuperäisen RileyLinkin kanssa.
- Ei välttämättä toimi RileyLinkin vaihtoehtojen kanssa.
- Käytössä – ilmoittaa tuettujen podin viestintälaitteiden nykyisen akun varaustason.
- Ei käytössä – ilmoittaa arvon n/a.

- **Ota pariston vaihdon kirjaus käyttöön Toiminnoissa:** Käytettävissä vain, kun yllä oleva akun varaustason ilmoitusasetus on käytössä. Joissakin podin viestintälaitteissa voi käyttää tavallisia vaihdettavia paristoja. Kun tämä asetus on käytössä, voit tallentaa [Careportal-merkinnän](#aaps-screens-careportal) **Pumpun pariston vaihto**, joka kirjaa vaihdon ja nollaa pariston iän.

### Vahvistusäänimerkit

Antaa podista vahvistuspiippaukset bolusten, basaalin, SMB:n ja TBR:n annostelusta ja muutoksista.

- **\*Bolusäänimerkit käytössä:** Ota käyttöön tai poista käytöstä vahvistuspiippaukset, kun bolus annostellaan.
- **Basaaliäänimerkit käytössä:** Ota käyttöön tai poista käytöstä vahvistuspiippaukset, kun uusi basaalitaso asetetaan, aktiivinen basaalitaso perutaan tai nykyistä basaalitasoa muutetaan.
- **\*SMB-äänimerkit käytössä:** Ota käyttöön tai poista käytöstä vahvistuspiippaukset, kun SMB annostellaan.
- **TBR-äänimerkit käytössä:** Ota käyttöön tai poista käytöstä vahvistuspiippaukset, kun TBR asetetaan tai perutaan.

### Hälytykset

Antaa AAPS-hälytykset ja Nightscout-ilmoitukset (announcements) podin vanhenemisesta, sammumisesta ja säiliön lähes tyhjästä tilasta määritetyn yksikkörajan perusteella.

*Huomaa, että AAPS antaa AINA ilmoituksen mistä tahansa hälytyksestä, kun podiin on saatu yhteys ensimmäisen kerran hälytyksen laukeamisen jälkeen. Ilmoituksen ohittaminen EI vaienna hälytystä, PAITSI jos **Hiljennä podin hälytykset automaattisesti** on käytössä. Jos haluat vaientaa hälytyksen KÄSIN, avaa Omnipod-pumppunäkymä ja paina **Hiljennä hälytykset**.*

- **\*Vanhenemismuistutus käytössä:** Kun tämä on käytössä, podi piippaa, kun alla asetettu aika saavutetaan.
- **Hälytys tuntia ennen sammumista (80 tuntia):** Kuinka monta tuntia ennen podin sammumista (80 tuntia aktivoinnin jälkeen) vanhenemismuistutus laukeaa (1–8 tuntia, oletus 8).
- **\*Säiliö vähissä -hälytys käytössä:** Ota käyttöön tai poista käytöstä hälytys, kun podin jäljellä olevien yksiköiden määrä laskee Yksiköiden määrä -kentässä määritettyyn säiliön alarajaan.
- **Yksiköiden määrä:** Yksikkömäärä, jolla podin säiliö lähes tyhjä -hälytys laukeaa (5–50, oletus 20).
- **Hiljennä podin hälytykset automaattisesti:** Kun tämä on käytössä, ilmoitus annetaan edelleen, mutta hälytys vaiennetaan automaattisesti, kun podiin saadaan seuraavan kerran yhteys hälytyksen alkamisen jälkeen.

### Ilmoitukset

Antaa AAPS-ilmoitukset ja puhelimen äänihälytykset, kun on epävarmaa, onnistuiko TBR, SMB tai bolus.

*HUOMAUTUS: Nämä ovat vain ilmoituksia, piippaushälytyksiä ei anneta.*

- **\*Ääni epävarmoille TBR-ilmoituksille käytössä:** Ota tämä asetus käyttöön tai poista se käytöstä. Se antaa äänihälytyksen ja näkyvän ilmoituksen, kun AAPS ei ole varma, asetettiinko TBR onnistuneesti.
- **\*Ääni epävarmoille SMB-ilmoituksille käytössä:** Ota tämä asetus käyttöön tai poista se käytöstä. Se antaa äänihälytyksen ja näkyvän ilmoituksen, kun AAPS ei ole varma, annosteltiinko SMB onnistuneesti.
- **\*Ääni epävarmoille bolusilmoituksille käytössä:** Ota tämä asetus käyttöön tai poista se käytöstä. Se antaa äänihälytyksen ja näkyvän ilmoituksen, kun AAPS ei ole varma, annosteltiinko bolus onnistuneesti.

### Muut

Sisältää lisäasetuksia vianetsinnän tueksi.

- **Näytä Keskeytä annostelu -painike pumppunäkymässä:** Piilottaa tai näyttää **Keskeytä**-painikkeen Omnipod-pumppunäkymässä.
- **Näytä Pulssiloki-painike Podin hallinta -valikossa:** Tämä asetus on yhä luettelossa, mutta pumppunäkymän nykyisessä versiossa ei ole **Pulssiloki** -painiketta.

- **Näytä RileyLink-tilastot-painike Podin hallinta -valikossa:** Piilottaa tai näyttää **RileyLink-tilastot** -painikkeen Omnipod-pumppunäkymässä.
- **\*Kesäajan/aikavyöhykkeen tunnistus käytössä:** Mahdollistaa aikavyöhykkeen muutosten automaattisen tunnistamisen, jos puhelinta käytetään alueella, jossa on käytössä kesäaika (DST).

### Aktiivisen podin viestintälaitteen (RileyLink) vaihtaminen tai poistaminen

Koska alkuperäiselle RileyLinkille on saatavilla monia vaihtoehtoisia malleja (kuten OrangeLink tai EmaLink) tai koska saatat tarvita useita tai varalla olevia kappaleita samasta podin viestintälaitteesta, voit joutua vaihtamaan toiseen laitteeseen.

Vaihda laite avaamalla Omnipod-pumppunäkymä (**Hallinta** > **Pumppu**), painamalla **Yhdistä RileyLink pariksi** ja valitsemalla uusi laite osion [RileyLinkin käyttöönotto](#OmnipodEros-rileylink-setup) ohjeiden mukaisesti. Uusi laite korvaa aiemmin pariksi yhdistetyn laitteen.

![Omnipod_Settings_2](../images/omnipod/Omnipod_Settings_2.png) ![RileyLink_Setup_2](../images/omnipod/RileyLink_Setup_2.png)

![RileyLink_Setup_Add_1](../images/omnipod/RileyLink_Setup_Add_1.png)

![RileyLink_Setup_Add_2](../images/omnipod/RileyLink_Setup_Add_2.png)

![RileyLink_Setup_Add_3](../images/omnipod/RileyLink_Setup_Add_3.png) ![RileyLink_Setup_Add_4](../images/omnipod/RileyLink_Setup_Add_4.png)

```{admonition} Older screenshot
:class: note
Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä laite lisätään Omnipod-pumppunäkymän **Yhdistä RileyLink pariksi** -painikkeella eikä Omnipodin asetusten kohdassa **RileyLink Configuration**, ja laitteiden etsintä alkaa automaattisesti.
```

Pariksi yhdistetyn laitteen poistamiseen ei ole erillistä painiketta. Jos lopetat RileyLinkin käytön, yhdistä vain uusi laite pariksi, kun tarvitset sitä.

![RileyLink_Setup_Remove_1](../images/omnipod/RileyLink_Setup_Remove_1.png)

![RileyLink_Setup_Remove_2](../images/omnipod/RileyLink_Setup_Remove_2.png)

![RileyLink_Setup_Remove_3](../images/omnipod/RileyLink_Setup_Remove_3.png)

![RileyLink_Setup_Remove_4](../images/omnipod/RileyLink_Setup_Remove_4.png)

```{admonition} Older screenshot
:class: note
Yllä olevat kuvakaappaukset ovat **AAPS**:n aiemmasta versiosta. **AAPS** 4:ssä ei ole **Poista**-painiketta: uuden RileyLinkin yhdistäminen korvaa aiemman.
```

## Tilarivi ja Careportal

Muutama asia on erityinen sille, miten Omnipod-podi eroaa letkupumpuista, erityisesti uuden podin kiinnittämisen jälkeen.

Päänäkymän [tilarivillä](#screens-sensor-level-battery) näkyvät **insuliinin** ja **kanyylin** iät **nollautuvat** 0 päivään ja 0 tuntiin **jokaisen podin vaihdon jälkeen**. Tämä johtuu siitä, miten Omnipod-pumppu on rakennettu ja miten se toimii. **Pumpun paristo** ja **insuliinisäiliö** ovat jokaisen podin sisällä. Koska podi asettaa kanyylin suoraan ihoon podin kiinnityskohdassa, Omnipod-pumpuissa ei käytetä perinteistä letkua. *Siksi näiden arvojen ikä nollautuu automaattisesti podin vaihdon jälkeen.* **Pumpun pariston ikää** ei ilmoiteta, koska podin paristo kestää aina pidempään kuin podi (enintään 80 tuntia).

![Patch-pumpun laajennettu tilapaneeli: kanyylin ja insuliinin iät 0 h podin vaihdon jälkeen, ei pumpun pariston riviä](../images/omnipod/Actions_Tab.png)

### Tasot

**Insuliinin määrä**

Omnipod Eros -podissa olevan insuliinin määrän ilmoittaminen ei ole tarkkaa. Tämä johtuu siitä, että ei tiedetä tarkasti, kuinka paljon insuliinia podiin laitettiin, vaan ainoastaan, että kun podin täytön aikana kuuluu 2 piippausta, podiin on täytetty vähintään 80 yksikköä. Podiin mahtuu enintään 200 yksikköä. Myös täyttö (priming) voi aiheuttaa vaihtelua, koska se ei ole tarkka prosessi. Näiden molempien tekijöiden vuoksi Omnipod-ajuri on kirjoitettu antamaan paras mahdollinen arvio säiliössä jäljellä olevasta insuliinista.

> - **Yli 50 yksikköä** – ilmoittaa arvon 50+U, kun säiliössä on tällä hetkellä yli 50 yksikköä.
> - **Alle 50 yksikköä** – ilmoittaa lasketun likiarvon säiliössä jäljellä olevasta insuliinista.
> - **SMS** – palauttaa SMS-vastauksissa arvon tai 50+U
> - **Nightscout** – lähettää Nightscoutiin arvon 50, kun yksiköitä on yli 50 (versio 14.07 ja vanhemmat).  Uudemmat versiot ilmoittavat arvon 50+, kun yksiköitä on yli 50.

**Akun varaustaso**

Akun varaustason ilmoittaminen on asetus, jonka voit ottaa käyttöön, jotta podin viestintälaitteet, kuten OrangeLink, EmaLink tai DiaLink, ilmoittavat akkunsa nykyisen varaustason.  RileyLink-laitteisto ei pysty ilmoittamaan akkunsa varaustasoa.  Akun varaustaso ilmoitetaan jokaisen podin kanssa tapahtuneen viestinnän jälkeen, joten latauksen aikana tason tasaista nousua ei välttämättä näy.  Käsin tehty päivitys päivittää akun nykyisen varaustason.  Kun tuettu podin viestintälaite ei ole yhdistettynä, ilmoitetaan arvo 0 %.

> - **RileyLink-laitteisto EI pysty ilmoittamaan akun varaustasoa**
> - **Omnipodin asetuksissa on OLTAVA käytössä asetus ”Näytä OrangeLinkin/EmaLinkin/DiaLinkin ilmoittama akun varaus”, jotta akun varaustason arvot ilmoitetaan**
> - **Akun varaustason ilmoittaminen toimii VAIN OrangeLink-, EmaLink- ja DiaLink-laitteilla**
> - **Akun varaustason ilmoittaminen SAATTAA toimia muilla laitteilla (paitsi RileyLinkillä)**
> - **SMS** – palauttaa vastauksena akun nykyisen varaustason, kun todellinen taso on tiedossa; arvoa n/a ei palauteta
> - **Nightscout** – akun varaustaso ilmoitetaan, kun todellinen taso on tiedossa; arvoa n/a ei ilmoiteta

(OmnipodEros-troubleshooting)=

## Vianmääritys

### Podin viat

Podit vikaantuvat toisinaan monista eri syistä, myös itse podin laitteistovikojen vuoksi. Näistä vioista ei kannata ilmoittaa Insuletille, koska AAPS ei ole hyväksytty käyttötapa. Luettelo vikakoodeista löytyy [täältä](https://github.com/openaps/openomni/wiki/Fault-event-codes), ja se auttaa selvittämään syyn.

### Virheen 49 aiheuttamien podivikojen ehkäiseminen

Tämä vika liittyy podin virheelliseen tilaan komentoa varten tai virheeseen insuliinin annostelukomennon aikana. Suosittelemme, että asetat Nightscout-synkronoinnin tilaan *vain lähetys*: pidä kaikki ”Vastaanota ... NS:stä” -asetukset pois käytöstä Nightscout-asiakkaan synkronointiasetuksissa (katso [Nightscout](../SettingUpAaps/Nightscout.md)), jotta mahdolliset viat vältetään.

### Pumppu ei ole tavoitettavissa -hälytykset

Suosittelemme asettamaan pumpun yhteyskatkon hälytysrajaksi **120 minuuttia**. Paina päänäkymän oikean yläkulman **Asetukset**-kuvaketta (ratas), valitse **Paikalliset hälytykset** > **Pumpun yhteyskatkon raja** ja aseta arvoksi **120**.

(OmnipodEros-import-settings-from-previous-aaps)=
### Asetusten tuonti aiemmasta AAPS:stä

```{admonition} Importing settings can end your active Pod
:class: warning
Puhelimessa, joka jo ohjaa podia, jätä **Korvaa myös pumpun asetukset** valitsematta: podin käyttöjakso säilyy, ja vain muut asetukset tuodaan. Rastita se vain, jos tiedosto on viety sen podin aikana, jota käytät nyt. Katso [Letkuttomat pumput](#ExportImportSettings-tubeless-pumps).
```

Turvallisin tapa asentaa **AAPS** uudelleen on kahden podin välissä:

1. Deaktivoi podisi käyttöjakso. Varmista, ettei sinulla ole aktiivista podin käyttöjaksoa.
2. Vie asetuksesi ja säilytä kopio turvallisessa paikassa.
3. Poista AAPS:n aiempi versio ja käynnistä puhelin uudelleen.
4. Asenna AAPS:n uusi versio ja varmista, ettei sinulla ole aktiivista podin käyttöjaksoa.
5. Tuo asetuksesi ja aktivoi uusi podi.

### Omnipod-ajurin hälytykset

Huomaa, että Omnipod-ajuri näyttää **päänäkymässä** useita omia hälytyksiään. Useimmat niistä ovat tiedottavia ja ne voi ohittaa, kun taas osa kertoo käyttäjälle, mitä tämän on tehtävä hälytyksen syyn poistamiseksi. Alla on yhteenveto tärkeimmistä hälytyksistä, joita saatat kohdata:

#### Ei aktiivista podia

No active Pod session detected. (aktiivista podin käyttöjaksoa ei havaittu) Voit ohittaa tämän hälytyksen tilapäisesti painamalla **Torkuta** (SNOOZE), mutta se laukeaa uudelleen niin kauan kuin uutta podia ei ole aktivoitu. Kun podi on aktivoitu, hälytys vaiennetaan automaattisesti.

#### Podi keskeytetty

Tiedottava hälytys siitä, että podi on keskeytetty.

#### Basaaliprofiilin asettaminen epäonnistui. Annostelu voi olla keskeytetty! Päivitä podin tila käsin pumppunäkymässä ja jatka annostelua tarvittaessa.

Tiedottava hälytys siitä, että podin basaaliprofiilin asettaminen epäonnistui. Avaa Omnipod-pumppunäkymä ja paina **Päivitä** ja tarvittaessa sitten **Jatka annostelua**.

#### SMB-boluksen onnistumista ei voitu varmistaa. Jos olet varma, että bolus ei onnistunut, poista SMB-merkintä itse Hoidoista.

Hälytys siitä, että SMB-boluksen onnistumista ei voitu varmistaa. Tarkista Omnipod-pumppunäkymän **Viimeisin bolus** -kentästä, onnistuiko SMB. Jos se ei onnistunut, poista merkintä hoidoista.

#### Uncertain if "task bolus/TBR/SMB" completed, please manually verify if it was successful. (on epävarmaa, onnistuiko bolus/TBR/SMB; tarkista käsin, onnistuiko se)

RileyLinkin ja Omnipodin välisen viestintätavan vuoksi voi syntyä tilanteita, joissa on *epävarmaa*, käsiteltiinkö komento onnistuneesti. Käyttäjälle oli tarpeen ilmoittaa tästä epävarmuudesta.

Alla on muutama esimerkki tilanteista, joissa epävarmuusilmoitus voi tulla.

- **Bolukset** – epävarmoja boluksia ei voi varmistaa automaattisesti. Ilmoitus pysyy näkyvissä seuraavaan bolukseen asti, mutta podin tilan päivittäminen käsin poistaa viestin. *Tämän ilmoitustyypin piippaushälytykset ovat oletuksena käytössä, koska käyttäjän on varmistettava nämä tapahtumat käsin.*
- **TBR:t, podin tilat, profiilin vaihdot, kellonajan muutokset** – podin tilan päivittäminen käsin poistaa viestin.
- **Pod Time Deviation -** Kun podin ja puhelimen kellonajat eroavat liikaa, AAPS:n loopin on vaikea toimia ja tehdä tarkkoja ennusteita ja annossuosituksia. Jos podin ja puhelimen välinen aikaero on yli 5 minuuttia, Omnipod-pumppunäkymään tulee **Aseta aika** -painike. Synkronoi podin kellonaika puhelimen kellonaikaan painamalla **Aseta aika**. Jos **Podin tila** -kentässä lukee sen jälkeen **Keskeytetty**, jatka podin normaalia toimintaa painamalla **Jatka annostelua**.

## Hyvät käytännöt

(OmnipodEros-optimal-omnipod-and-rileylink-positioning)=

### Omnipodin ja RileyLinkin paras sijoittelu

RileyLinkissä Omnipod-podin kanssa viestimiseen käytetty antenni on 433 MHz:n kierukka-antenni. Rakenteensa vuoksi se säteilee signaalia kaikkiin suuntiin kuin kolmiulotteinen donitsi, jonka z-akseli kuvaa pystyssä seisovaa antennia. Tämä tarkoittaa, että RileyLinkille on parhaita sijainteja erityisesti podin aktivoinnin ja deaktivoinnin aikana.

![Toroid_w_CS](../images/omnipod/Toroid_w_CS.png)

> *(Kuva 1. Kaavio kierukka-antennin kaikkiin suuntiin säteilevästä kuviosta*)

Sekä turvallisuus- että tietoturvasyistä podin *aktivointi* on tehtävä *lähempänä (noin 30 cm tai lähempänä)* kuin muut toiminnot, kuten boluksen antaminen, TBR:n asettaminen tai pelkkä podin tilan päivittäminen. RileyLinkin antennin signaalin lähetystavan vuoksi podia EI suositella sijoitettavaksi suoraan RileyLinkin päälle tai aivan sen viereen.

Alla oleva kuva näyttää parhaan tavan sijoittaa RileyLink podin aktivoinnin ja deaktivoinnin aikana. Podi voi aktivoitua myös muissa asennoissa, mutta onnistut todennäköisimmin alla olevan kuvan mukaisella asennolla.

*Huom.: Jos yhteys RileyLinkiin ei toimi, vaikka podi on parhaassa mahdollisessa asennossa, syynä voi olla heikko akku, joka lyhentää RileyLinkin antennin kantamaa. Välttääksesi tämän ongelman varmista, että RileyLink on kunnolla ladattu tai kytketty suoraan latauskaapeliin tämän toimenpiteen aikana.*

![Omnipod_pod_and_RileyLink_Position](../images/omnipod/Omnipod_pod_and_RileyLink_Position.png)

## Mistä saat apua

Kaiken Omnipod-ajurin kehitystyön tekee yhteisö vapaaehtoisesti. Pyydämme sinua olemaan huomaavainen ja noudattamaan seuraavia ohjeita, kun pyydät apua:

- **Taso 0:** Lue tämän dokumentaation asiaa koskeva osio, jotta ymmärrät, miten ongelmia aiheuttavan toiminnon pitäisi toimia.
- **Taso 1:** Jos sinulla on edelleen ongelmia, joita et pysty ratkaisemaan tämän dokumentin avulla, siirry **Discordin** kanavalle *#androidaps* [tämän kutsulinkin](https://discord.gg/4fQUWHZ4Mw) kautta.
- **Taso 2:** Etsi olemassa olevista issueista (ongelmailmoituksista), onko ongelmastasi jo ilmoitettu. Jos ei, luo uusi [issue](https://github.com/nightscout/AndroidAPS/issues) ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).
- **Ole kärsivällinen – useimmat yhteisömme jäsenet ovat hyväntahtoisia vapaaehtoisia, ja ongelmien ratkaiseminen vaatii usein aikaa ja kärsivällisyyttä sekä käyttäjiltä että kehittäjiltä.**
