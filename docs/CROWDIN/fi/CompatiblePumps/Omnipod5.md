(omnipod5)=
# Omnipod 5

Nämä ohjeet koskevat **Omnipod 5** -podien käyttöä **AAPS**:n kanssa.

```{admonition} In development
:class: warning
Omnipod 5 -ajuri on vielä kehitysvaiheessa. Se ei ole vielä mukana julkaistussa **AAPS**-versiossa, ja se toimii vain testiversioissa. Tämän sivun näkymät ja vaiheet voivat vielä muuttua ennen julkaisua.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Miten AAPS käyttää Omnipod 5:tä

Omnipod 5 -ajuri toimii lähes samalla tavalla kuin [Omnipod DASH -ajuri](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** yhdistää podiin puhelimen Bluetoothin kautta. RileyLinkiä tai muuta välilaitetta ei tarvita.
- **AAPS** muodostaa yhteyden vain lähettääkseen komennon (esimerkiksi boluksen tai **TBR**:n) tai lukeakseen podin tilan, ja katkaisee yhteyden heti sen jälkeen.
- **AAPS** ohjaa podia tavallisena pumppuna: se asettaa basaalitasot, **TBR**:t, bolukset ja **SMB**:t. Podin omaa automaattista tilaa ei käytetä koskaan.
- Annokset ja rajat ovat samat kuin DASHissa: bolukset 0,05 U:n askelin, basaalitasot 0,05 U/h:n askelin (vähintään 0,05 U/h), **TBR**:t enintään 30 U/h ja enintään 12 tunnin ajan.
- Jatkettuja boluksia ei tueta.

Suurin ero DASHiin on **henkilökohtainen varmenne**. **AAPS** tarvitsee sen, jotta se voi yhdistää Omnipod 5 -podin pariksi. Saat sen kerran, ennen kuin aktivoit ensimmäisen podisi, kirjautumalla sisään GitHub-tililläsi (katso [Omnipod 5 -varmenteen hankkiminen](#omnipod5-certificate)).

(omnipod5-requirements)=
## Requirements

- Omnipod 5 -podit.
- Yhteensopiva Android-puhelin, jossa on Bluetooth Low Energy (katso [Yhteensopivat puhelimet](../Getting-Started/Phones.md)).
- **AAPS**-versio, jossa on Omnipod 5 -ajuri.
- [GitHub-tili](#omnipod5-github-account), jossa on vahvistettu sähköpostiosoite ja joka on vähintään 7 päivää vanha.
- Internetyhteys puhelimessa, kun aktivoit podin ensimmäisen kerran.
- Tuettu [jatkuva glukoosimittari (CGM)](../Getting-Started/CompatiblesCgms.md), joka on yhdistetty **AAPS**:ään tavalliseen tapaan.

### Turvallisuus ensin

Älä yhdistä **AAPS**:ää podiin ensimmäistä kertaa ilman näitä:

1. Varapodeja (3 tai enemmän).
2. Varainsuliinia ja välineet pistoksia varten.
3. Toimiva Omnipod 5 -ohjain tai -sovellus siltä varalta, että **AAPS** ei toimi.

### Podi on yhteydessä vain AAPS:ään

Podin aktivoinut laite on ainoa laite, joka voi ohjata sitä. Kun **AAPS** on aktivoinut podin, et voi käyttää Omnipod 5 -ohjainta tai -sovellusta sen podin kanssa. Pidä ohjain tai sovellus silti tallessa varalla seuraavaa podia varten.

### Podi jatkaa insuliinin annostelua ilman AAPS:ää

Aktivoinnin yhteydessä **AAPS** ohjelmoi podiin aktiivisen [**profiilisi**](../SettingUpAaps/YourAapsProfile.md) basaalitasot. **AAPS**:n asettamat **TBR**:t ovat voimassa rajoitetun ajan. Jos puhelin menettää yhteyden podiin, podi palaa näihin basaalitasoihin, kun **TBR** päättyy.

### Profiilin rajoitukset

Samat rajoitukset kuin DASHissa ovat voimassa:

- **AAPS**-profiilit tukevat vain basaalitasoja, jotka alkavat tasatunnilta. Klo 09.30 alkava taso on siirrettävä klo 09.00:aan tai 10.00:aan.
- Basaalitasoja 0 U/h ei tueta **profiilissa**. Käytä sen sijaan nolla-**TBR**:ää, toimintoa **Irrota pumppu** tai **Keskeytä loop**.

(omnipod5-select)=
## Omnipod 5:n valitseminen AAPS:ssä

1. Avaa päänäkymän vasemmasta yläkulmasta **valikko** (☰) ja valitse **Kokoonpano**.
2. Napauta **Pumppu** ja valitse **Omnipod 5** (*"Pump integration for Omnipod 5."*, eli pumppuintegraatio Omnipod 5:lle).
3. **Omnipod 5** -kortissa näkyy nyt kaksi painiketta:
   - **Asetukset** avaa [Omnipod 5 -asetukset](#omnipod5-settings).
   - **Avaa lisäosa** avaa [Omnipod 5 -pumppunäkymän](#omnipod5-pump-screen).

![Omnipod 5 -lisäosa valittuna kohdassa Kokoonpano > Pumppu](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Omnipod 5 -pumppunäkymä

Avaa se valitsemalla **Hallinta** > **Pumppu** tai napauttamalla **Avaa lisäosa** **Omnipod 5** -kortissa. Täällä aktivoit ja deaktivoit podit, päivität podin tilan ja tarkastelet podin historiaa.

Kun aktiivista podia ei ole, **Podin tila** -kentässä lukee **Ei aktiivista podia** ja näkyvissä on **Aktivoi podi** -painike:

![Omnipod 5 -pumppunäkymä ilman aktiivista podia](../images/v4/Pumps/omnipod5_pump_screen.png)

Kun podi on aktiivinen, näkymässä on podin tiedot ja **Deaktivoi podi** -painike:

![Omnipod 5 -pumppunäkymä, kun podi on aktiivinen](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Kentät ja painikkeet ovat samat kuin DASHin pumppunäkymässä: katso [Kentät](#omnipod-dash-tab) ja sen alla oleva painikeluettelo. Muutama huomio:

- **Annostelun tila** näkyy vain engineering mode -versioissa.
- **Säiliö**-kentässä lukee *Over 50.00 U left* (yli 50,00 U jäljellä), kunnes podissa on alle 50 yksikköä jäljellä. Sen jälkeen siinä näkyy tarkka määrä.
- Podin vian jälkeen **PDM-ilmoitus**-kenttä näyttää vian samalla tavalla kuin Omnipod 5 -sovellus olisi sen näyttänyt, esimerkiksi *Blockage detected* (tukos havaittu), *Pod Out of Insulin* (podista loppui insuliini), *Pod Expired* (podi vanhentunut), *Pod Shut-Off* (podi sammunut) tai *Pod Error* (podin virhe).
- Podin keskeyttämiseen ei ole painiketta. Jos haluat pysäyttää insuliinin annostelun hetkeksi, aseta nolla-**TBR**.

Oikean yläkulman **Asetukset**-kuvake (ratas) avaa [Omnipod 5 -asetukset](#omnipod5-settings).

(omnipod5-certificate)=
## Omnipod 5 -varmenteen hankkiminen

**AAPS** tarvitsee henkilökohtaisen varmenteen, jotta se voi yhdistää Omnipod 5 -podit pariksi. Saat sen kerran kirjautumalla sisään GitHubilla. Sen jälkeen voit aktivoida uusia podeja ilman internetyhteyttä.

Sinun ei tarvitse aloittaa tätä vaihetta itse: kun painat **Aktivoi podi** eikä varmennetta ole vielä asennettu, **AAPS** avaa ensin **Import certificate** (tuo varmenne) -näkymän.

(omnipod5-github-account)=
### GitHub-tilisi

Käytä samaa GitHub-tiliä, jolla rakennat **AAPS**:n. Tilin on täytettävä nämä ehdot:

- sillä on **vahvistettu sähköpostiosoite**: olet napsauttanut vahvistuslinkkiä, jonka GitHub lähetti sinulle,
- se on vähintään **7 päivää vanha**.

Jos sinulla ei vielä ole GitHub-tiliä, katso [AAPS:n rakentaminen](../SettingUpAaps/BuildingAaps.md). Luo tili vähintään viikkoa ennen kuin aiot aloittaa Omnipod 5:n käytön.

### Steps

1. Varmista, että puhelimessa on internetyhteys. Avaa Omnipod 5 -pumppunäkymä ja paina **Aktivoi podi**.

   Jos internetyhteyttä ei ole, **AAPS** näyttää viestin *Unable to connect. An internet connection is needed to retrieve your Omnipod 5 certificate.* (yhteyttä ei voi muodostaa; Omnipod 5 -varmenteen hakemiseen tarvitaan internetyhteys). Yhdistä puhelin internetiin ja paina **Try again** (yritä uudelleen).

   ![Import certificate -näkymä ilman internetyhteyttä](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. **Import certificate** -näkymä avautuu ja lataa sivun **Connect O5 to AAPS** (yhdistä O5 AAPS:ään). Lue se ja paina **Sign in with GitHub** (kirjaudu sisään GitHubilla).

   GitHub-kirjautumistasi käytetään vain tässä vaiheessa. **AAPS** ei tallenna sitä.

   ![Connect O5 to AAPS -sivu](../images/v4/Pumps/omnipod5_certificate_github.png)

3. GitHubin kirjautumissivu avautuu: *Sign in to GitHub to continue to OSAID Keymanager* (kirjaudu GitHubiin jatkaaksesi OSAID Keymanageriin). OSAID Keymanager on palvelu, joka myöntää varmenteesi. Syötä GitHub-käyttäjänimesi tai sähköpostiosoitteesi ja salasanasi ja paina **Sign in**.

   ![GitHubin kirjautumissivu](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Jos käytät GitHubissa kaksivaiheista tunnistautumista, vahvista kirjautuminen tavalliseen tapaan. Avaa esimerkiksi GitHub Mobile -sovellus ja syötä puhelimessa näkyvät numerot.

   ![GitHubin kaksivaiheisen tunnistautumisen sivu](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Hetken ajan näkyy teksti *You are being redirected to the authorized application* (sinut ohjataan valtuutettuun sovellukseen). Odota: linkkiä ei tarvitse napauttaa.

   ![Uudelleenohjaussivu](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** näyttää viestin *Omnipod 5 certificate imported* (Omnipod 5 -varmenne tuotu), ja ohjattu aktivointi avautuu vaiheeseen **Täytä podi**. Jatka kohdasta [Podin aktivointi](#omnipod5-activate-pod), vaihe 2.

GitHub lähettää sinulle sähköpostin, jossa kerrotaan, että kolmannen osapuolen sovellukselle (*OSAID Keymanager*) on myönnetty tilillesi *user:email*-oikeus. Tämä on odotettua: palvelu lukee vain sähköpostiosoitteesi tilisi tarkistamista varten.

![GitHubin sähköposti kirjautumisen jälkeen](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Varmenne tallennetaan puhelimeen salattuna. Se ei sisälly vietyihin asetuksiin. Kun olet asentanut **AAPS**:n uudelleen tai käytät uutta puhelinta, **AAPS** pyytää sinua kirjautumaan uudelleen GitHubilla, kun painat seuraavan kerran **Aktivoi podi**. Varmista, että puhelimessa on silloin internetyhteys.
```

(omnipod5-activate-pod)=
## Activate Pod

1. Avaa Omnipod 5 -pumppunäkymä (**Hallinta** > **Pumppu**) ja paina **Aktivoi podi**.

   Ensimmäisellä kerralla **AAPS** pyytää sinua ensin [hankkimaan varmenteen](#omnipod5-certificate).

   Jos et ole koskaan aiemmin aktivoinut **profiilia** **AAPS**:ssä, ohjattu toiminto näyttää ensin **Profiili vaaditaan** -vaiheen: valitse profiili, joka otetaan käyttöön aktivoinnissa, ja jatka.

2. **Täytä podi** -vaiheessa täytä uuteen podiin riittävästi insuliinia 3 päiväksi, **vähintään 80 yksikköä**. Kuuntele, kun podi piippaa kaksi kertaa: se tarkoittaa, että vähimmäismäärä 80 yksikköä on täytetty. Tyhjennä täyttöruisku kokonaan, myös kahden piippauksen jälkeen. Do not remove the pod's needle cap yet.

   ***HUOM.:** Podin esitäyttö käyttää noin 3–10 yksikköä. Ota tämä huomioon, kun lasket 3 päivän insuliinitarpeesi.*

   Pidä uusi podi lähellä puhelinta ja paina **Seuraava**.

   ![Täytä podi -vaihe](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Jos käytät **AAPS**:ssä useampaa kuin yhtä insuliinia, näkyviin tulee **Valitse insuliini** -vaihe. **Otetaan käyttöön** näyttää insuliinin, jota **AAPS** käyttää. Jos täytit podin eri insuliinilla, paina **Vaihda** ja valitse se. **AAPS** tekee tällä insuliinilla **Profiilin vaihto** -toiminnon, kun aktivointi on valmis. Paina **Seuraava**.

   ![Valitse insuliini -vaihe](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. **Alusta podi** -vaiheessa **AAPS** yhdistää uuden podin pariksi ja täyttää sen. Kuulet naksahduksen ja sitten sarjan tikityksiä, kun podi esitäyttää itsensä. Kun tämä on valmis, **Seuraava**-painike tulee näkyviin. Paina **Seuraava**.

   ![Alusta podi -vaihe pariksi yhdistämisen aikana](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![Alusta podi -vaihe valmiina](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Jos näkyviin tulee virhe, kuten *Haku epäonnistui* tai *Löytyi liian monta podia*, paina **Yritä uudelleen**. Jos virhe on *Löytyi liian monta podia*, siirry ensin kauemmas muista podeista, jotka odottavat aktivointia.

5. Jos hallitset pumpun pistokohtien kiertoa **AAPS**:ssä (**Hallitse pumpun pistokohtien kiertoa** [Site Rotation](#Aapsscreens-site-rotation) -asetuksissa), näkyviin tulee **Pistokohdan sijainti** -vaihe. Napauta kehon kuvasta kohtaa, johon kiinnität podin, ja paina **Seuraava**, tai paina **Ohita**.

   ![Pistokohdan sijainti -vaihe](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Valmistele pistokohta: pese kätesi, puhdista iho saippualla ja vedellä tai alkoholipyyhkeellä ja anna sen kuivua kokonaan.

   Poista **Kiinnitä podi** -vaiheessa podin neulansuojus. Jos kanyyli tai jokin muu osa työntyy ulos podista, **PYSÄHDY**: paina **Peruuta** ja aloita alusta uudella podilla. Jos kaikki näyttää normaalilta, poista liimapinnan suojakalvo ja kiinnitä podi valittuun kohtaan. Paina **Seuraava**.

   ![Kiinnitä podi -vaihe](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Valintaikkuna pyytää vahvistusta: *When you press OK, the cannula will be inserted.* (kun painat OK, kanyyli asetetaan). **Paina OK vasta, kun podi on kiinnitetty kehoosi.**

   ![Vahvistus ennen kanyylin asettamista](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. **Aseta kanyyli** -vaiheessa **AAPS** asettaa basaaliaikataulusi ja podi asettaa kanyylin. Tämä voi kestää 1–2 minuuttia. Kun kanyyli on asetettu, **Seuraava**-painike tulee näkyviin. Paina **Seuraava**.

   ***HUOM.:** Jos nipistät ihoa podin vierestä ennen kanyylin asettamista, kanyyli menee sisään helpommin.*

   ![Aseta kanyyli -vaihe käynnissä](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![Aseta kanyyli -vaihe valmiina](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Näkyviin tulee **Podi aktivoitu** -vaihe. Tarkista, että kanyyli on asettunut oikein. Vaihda podi, jos epäilet, ettei se ole. Paina **Valmis**.

   ![Podi aktivoitu -vaihe](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Pumppunäkymässä näkyy nyt aktiivinen podisi, ja **Podin tila** on *Käynnissä*. **Aktivoi podi** korvautuu painikkeella **Deaktivoi podi**: aktiivinen podi on deaktivoitava, ennen kuin voit aktivoida uuden.

    ***HUOM.:** Vie asetuksesi jokaisen podin aktivoinnin jälkeen ja kopioi tiedosto turvalliseen paikkaan puhelimen ulkopuolelle (katso [Vie asetukset](../Maintenance/ExportImportSettings.md)).*

Jos aktivointi keskeytyi podin esitäytön jälkeen, **Aktivoi podi** -painike jatkaa vaiheesta **Kiinnitä podi**.

(omnipod5-daily-use)=
## Deaktivointi, hälytykset ja podin historia

Nämä toimivat samalla tavalla kuin DASHissa:

- [Podin deaktivointi](#omnipod-dash-deactivate-pod) ja [Podin hävittäminen](#omnipod-dash-discard-pod), kun podi ei enää vastaa.
- [Insuliinin annostelun jatkaminen](#omnipod-dash-resuming-insulin-delivery), kun annostelu jäi keskeytetyksi **profiilin vaihdon** jälkeen.
- [Podin hälytysten vaientaminen](#omnipod-dash-silencing-pod-alerts) vanhenemis- ja säiliö vähissä -hälytyksiä varten.
- [Podin historiatietojen tarkastelu](#omnipod-dash-view-pod-history), mukaan lukien pienet *Basaalikorjaus*-bolukset, jotka ajuri lähettää itse.

Podi vanhenee 72 tuntia aktivoinnin jälkeen (**Podi vanhenee**). Se jatkaa insuliinin annostelua 8 tunnin lisäajan ja pysähtyy kohdassa **Podin ehdoton päättymisaika**, 80 tuntia aktivoinnin jälkeen.

(omnipod5-settings)=
## Omnipod 5 -asetukset

Avaa ne Omnipod 5 -pumppunäkymän **Asetukset**-kuvakkeella (ratas) tai **Asetukset**-painikkeella **Omnipod 5** -kortissa kohdassa **Kokoonpano** > **Pumppu**.

Asetukset ovat samat kuin DASHin asetukset, kolmessa osiossa:

- [Vahvistusäänimerkit](#omnipod-dash-settings): podin piippaukset bolukselle, basaalille, **SMB**:lle ja **TBR**:lle.
- **Hälytykset**: vanhenemismuistutus, vanhenemishälytys ja säiliö vähissä -hälytys. Jos muutat niitä, kun podi on aktiivinen, **AAPS** lähettää uudet hälytysasetukset podiin.
- **Ilmoitukset**: soittaako **AAPS** äänen, kun se ei ole varma, annosteltiinko **TBR**, **SMB** tai bolus, ja kun annostelu on keskeytetty.

**Lisäasetukset**-osiota ei ole: Bluetooth-sidonta ei ole käytettävissä Omnipod 5:ssä.

(omnipod5-troubleshooting)=
## Troubleshooting

Useimmat ongelmat ovat samat kuin DASHissa: katso [Vianmääritys](#omnipod-dash-troubleshooting) ja [Bluetoothiin liittyvät ongelmat](../GettingHelp/BluetoothTroubleshooting.md). Seuraavat koskevat vain Omnipod 5:tä.

### Varmenteen ongelmat

- *Unable to connect. An internet connection is needed to retrieve your Omnipod 5 certificate.* (yhteyttä ei voi muodostaa; Omnipod 5 -varmenteen hakemiseen tarvitaan internetyhteys): yhdistä puhelin internetiin ja paina **Try again** (yritä uudelleen).
- GitHub-kirjautuminen hylätään: tarkista, että GitHub-tilisi sähköpostiosoite on vahvistettu ja että tili on vähintään 7 päivää vanha.
- *Error importing certificate* (virhe varmenteen tuonnissa) tai *Could not import the certificate. Please try again.* (varmennetta ei voitu tuoda, yritä uudelleen): palaa pumppunäkymään ja paina uudelleen **Aktivoi podi**.
- *This device's WebView does not support the certificate bridge.* (tämän laitteen WebView ei tue varmennesiltaa): päivitä **Android System WebView** Google Play Kaupasta ja yritä uudelleen.

### Epävarmat komennot

Jos puhelin menettää yhteyden podiin komennon lähettämisen aikana, **AAPS** ei ehkä tiedä, suoritettiinko komento. Silloin se näyttää ilmoituksen, esimerkiksi *Unable to verify whether the SMB bolus (0.55 U) succeeded. Refresh pod status to confirm or deny this command.* (SMB-boluksen (0,55 U) onnistumista ei voitu varmistaa; päivitä podin tila, jotta komento vahvistetaan tai hylätään.)

Paina Omnipod 5 -pumppunäkymässä **Päivitä**, kun podi on kantaman sisällä. Ennen kuin epävarma komento on vahvistettu tai hylätty, **AAPS** ei lähetä uusia boluksia tai **TBR**:iä (*An earlier dose could not be confirmed with the pod, so a new one was not sent.*, eli aiempaa annosta ei voitu vahvistaa podilta, joten uutta ei lähetetty).

### Podin viat

Kun podiin tulee vika, se lopettaa insuliinin annostelun ja piippaa. **AAPS** näyttää ilmoituksen, jossa on vikakoodi. Pumppunäkymän **PDM-ilmoitus**-kenttä kertoo, mitä tapahtui, samalla tavalla kuin Omnipod 5 -sovellus, esimerkiksi *Blockage detected. Insuliinin annostelu pysähtyi. Vaihda podi nyt. Check your BG.* (tukos havaittu; tarkista verensokerisi).

Check your blood glucose, then [deactivate the pod](#omnipod-dash-deactivate-pod) and activate a new one. A failed pod cannot be used again.

(omnipod5-help)=
## Where to get help

Omnipod 5 -ajurin ovat tehneet vapaaehtoiset. Lue ensin tämä sivu ja [Omnipod DASH -sivu](../CompatiblePumps/OmnipodDASH.md). Kysy sitten **Discordin** *#AAPS*-kanavalla ([kutsulinkki](https://discord.gg/4fQUWHZ4Mw)) tai katso [Mistä saan apua](../GettingHelp/WhereCanIGetHelp.md). Ilmoita virheistä [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) -sivulla ja liitä mukaan [lokitiedostosi](../GettingHelp/AccessingLogFiles.md).
