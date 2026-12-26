(aapsclient-app)=
# AAPSClient-sovellus

**AAPSClient** on **AAPS**:n apusovellus: rinnakkaissovellus toiseen puhelimeen – tyypillisesti omaisen puhelimeen – jolla **seurataan** **AAPS**:ää käyttävää henkilöä. **AAPS**-versiosta 4 alkaen omainen voi myös **ohjata** looppia etänä allekirjoitetuilla komennoilla. Molemmat puhelimet viestivät **Nightscout**-sivustosi kautta; puhelinten välillä ei tarvita suoraa yhteyttä.

```{admonition} Wording used on this page
:class: note
- **Client** = puhelin, jossa on **AAPSClient**.
- **Master** = **AAPS**-pääpuhelin, joka ohjaa pumppua ja jossa loop toimii.
```

```{admonition} Which devices can run AAPSClient?
:class: note
**AAPS**-versiosta 4 alkaen **AAPSClient** toimii Android-puhelimissa ja -tableteissa, Wear OS -kelloissa ja tietokoneissa (Windows, Mac ja Linux). iPhonelle ei ole valmista ladattavaa sovellusta: rakennat sovelluksen itse. Katso [taulukko latauksista laitteittain](#aapsclient-platforms).
```

```{contents} Table of contents
:depth: 2
:local: true
```

## Mitä AAPSClient on (ja mitä se ei ole)

**AAPSClient** näyttää ja tuntuu samalta kuin **AAPS**, mutta siinä **ei ole omaa looppia**:

- Siinä **ei ole APS-algoritmia**, ei **Tehtävät**-välilehteä eikä **pumppuajureita** – se ei koskaan annostele itse.
- Myöskään lisäosia, joita käyttää vain pääsovellus (**SMS-viestintä**, **Tidepool**, **Open Humans**), ei ole mukana.
- Mitä siinä *on*: **NSClientV3**-synkronointi, verensokerilähteiden lisäosat, **xDrip+**-lähetys sekä **Wear OS**- ja **Garmin**-liitännät – kaikki, mitä tarvitaan seurantaan ja komentojen välittämiseen. Clientiin yhdistetty **Garmin**-kello voi näyttää tiedot, mutta sen lähettämiä hiilihydraatteja ei kirjata, eikä se voi kytkeä pumppua irti tai takaisin: client näyttää viestin, ja syötät ne sen sijaan **AAPS**:ssä.

Kaikki, minkä käynnistät **AAPSClient**ista, tarkistetaan, rajataan, vahvistetaan ja **suoritetaan masterissa** (puhelimessa, joka ohjaa pumppua). Erillisellä sivulla [Master ↔ Client -ohjaus](ClientMasterControl.md) kerrotaan, miten tämä toimii: miten kaksi puhelinta yhdistetään pariksi, miten master kirjoittaa näkemäsi vahvistustekstin, miten clientissa aloitettu bolus annostellaan ja mitä tapahtuu, kun master ei ole yhteydessä.

## Versiot: AAPSClient, AAPSClient2 ja AAPSClient3

Samaan seuraajan puhelimeen voi asentaa rinnakkain enintään kolme client-sovellusta, joista kukin seuraa **eri** henkilöä: **AAPSClient** (keltainen pöllökuvake), **AAPSClient2** (sininen pöllö) ja – uutena **AAPS**-versiossa 4 – **AAPSClient3** (vihreä pöllö). Ne toimivat täsmälleen samalla tavalla. Vain nimi ja väri eroavat (sovelluskuvake, widgetin tausta ja aloitusnäytön tilaosio), jotta erotat ne toisistaan. Jokainen sovellus yhdistetään pariksi oman masterinsa kanssa. Lisätietoja on kohdassa [Tietoa AAPSClient-, AAPSClient2- ja AAPSClient3-sovelluksista](#remotecontrol-aapsclient-versions).

(aapsclient-platforms)=
## Sovelluksen hankkiminen

Kaikki valmiit tiedostot ovat [GitHubin](https://github.com/nightscout/AndroidAPS/releases/) uusimman julkaisun *Assets*-luettelossa (laajenna se napsauttamalla julkaisun alareunassa *Assets*). Taulukossa *x.y.z* tarkoittaa versionumeroa. Valitse laitteeseesi sopiva tiedosto:

| Laite                         | Ladattava tiedosto                  | Huomautukset                                                                                                                                                                                                    |
| ----------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android-puhelin tai -tabletti | `app-aapsclient-release_x.y.z.apk`  | Asenna se kuten pääsovellus: katso [AAPSClientin lataaminen ja asentaminen](#RemoteControl_aapsclient) ja [AAPS:n siirtäminen ja asentaminen älypuhelimeen](../SettingUpAaps/TransferringAndInstallingAaps.md). |
| Wear OS -kello                | `wear-aapsclient-release_x.y.z.apk` | Käytetään yhdessä puhelimen AAPSClient-sovelluksen kanssa. Katso [AAPS:n määrittäminen Wear OS -kelloon](../WearOS/WearOsSmartwatch.md).                                                                        |
| Windows-tietokone             | `AAPSClient-x.y.z.msi`              | Asenna avaamalla tiedosto.                                                                                                                                                                                      |
| Mac                           | `AAPSClient-x.y.z.dmg`              | Katso taulukon alla oleva huomautus macOS:stä.                                                                                                                                                                  |
| Linux (Debian, Ubuntu)        | `aapsclient_x.y.z_amd64.deb`        | Asenna se paketinhallinnalla.                                                                                                                                                                                   |
| iPhone                        | ei mitään                           | App Store -versiota tai ladattavaa tiedostoa ei ole. Rakennat sovelluksen itse, katso [AAPSClient iPhonessa](#aapsclient-iphone).                                                                               |

**Seuraatko kahta henkilöä?** Jokaisesta yllä olevasta tiedostosta on myös versio *aapsclient2* / *AAPSClient2*. Se on toinen client-sovellus, joka asentuu ensimmäisen rinnalle, joten yhdellä laitteella voi seurata kahta henkilöä (katso [Tietoa AAPSClient-, AAPSClient2- ja AAPSClient3-sovelluksista](#remotecontrol-aapsclient-versions)). **AAPSClient3** ei ole julkaisun tiedostoissa: rakenna se itse ([build-variantit](#browserbuild-variant)).

**Ohitettavat tiedostot:** *pumpcontrol*-tiedostot (`app-pumpcontrol-release_…`, `wear-pumpcontrol-release_…`) eivät ole client-sovelluksia. Jätä ne pois.

**Mac: ensimmäinen käynnistys.** Apple ei ole notarisoinut sovellusta, joten macOS estää sen, kun avaat sen ensimmäisen kerran. Napsauta *Done*, avaa sitten *System Settings → Privacy & Security*, vieritä alas ja napsauta *Open Anyway*.

**Tietokone: näin yhdistät.** Tietokoneessa ei ole kameraa, joten QR-koodia ei voi skannata. Määritä clientiin **Nightscout**, lisää sitten masterissa client **PIN-koodilla** ja kirjoita 8-numeroinen PIN-koodi clientiin (**Yhdistä pariksi masterin kanssa**). Katso [Pariksi yhdistäminen masterin kanssa](#aapsclient-pairing-with-the-master).

**Sama versio kaikkialla.** Masterissa ja kaikissa sen clienteissa on oltava sama **AAPS**-versio. Kun päivität masterin, päivitä myös clientit.

(aapsclient-iphone)=
### AAPSClient iPhonessa

App Storessa ei ole **AAPSClient**ia eikä valmista ladattavaa tiedostoa, joten rakennat sovelluksen itse:

- Tarvitset Macin, jossa on **Xcode**, ja Applen kehittäjätilin.
- Projekti on [GitHubin AndroidAPS-repositorion](https://github.com/nightscout/AndroidAPS/tree/master/ios) kansio `ios`.
- Oikeaan iPhoneen tehty build allekirjoitetaan omalla Apple-kehittäjätiimilläsi. iPhone-simulaattoriin tehty build ei tarvitse sitä.
- Vaiheittaista ohjetta ei vielä ole. Tämä sivu päivitetään, kun sellainen on.

iPhone-versio yhdistetään pariksi masterin kanssa kuten muutkin. Toisin kuin tietokoneversiot, iPhone voi skannata masterin QR-koodin kamerallaan.

## Ensimmäinen käynnistys: lyhyempi ohjattu käyttöönotto

Ensimmäisellä käynnistyskerralla **AAPSClient** suorittaa saman **Ohjattu käyttöönotto** -toiminnon, jonka tunnet **AAPS**:stä, mutta paljon vähemmillä vaiheilla – seuraajassa ei määritetä profiilia, insuliinia, pumppua, APS:ää eikä tehtäviä:

1. **Tervetuloa**, **käyttöoikeussopimus**, **käyttöoikeudet** ja **pääsalasana** – samat kuin pääsovelluksessa, katso [AAPS:n ohjattu käyttöönotto](../SettingUpAaps/SetupWizard.md).
2. Client **ei** kysy **yksiköitä** eikä **ala- ja ylärajaa**: se hakee ne pääpuhelimesta heti, kun se on yhdistetty Nightscoutiin. Näet ne myöhemmin kohdassa **Asetukset**, jossa pieni **puhelinkuvake** näyttää, että ne on [synkronoitu pääpuhelimen kanssa](#client-master-config-prefs). Niitä voi muokata vain, kun master on tavoitettavissa.
3. **Määritä masterista** – avaa masterissa **Hallinta → Valtuutetut clientit**, kytke päälle **Salli client-ohjaus**, lisää tämä puhelin **QR-koodilla** ja napauta tässä **Skannaa QR-koodi**. Yksi skannaus määrittää Nightscoutin tämän puhelimen omalla käyttötunnisteella ja, jos koodi sisältää pariksi yhdistämisen, yhdistää myös puhelimen pariksi. Puhelin ottaa myös instanssinimekseen nimen, jolla se lisättiin masterissa (aksentilliset kirjaimet muuttuvat tavallisiksi kirjaimiksi, ”Miloš” muuttuu muotoon ”Milos”). **Skannauksen jälkeen käyttöönotto on valmis**: ohjattu toiminto sulkeutuu, koska seuraavat vaiheet näyttäisivät vain sen, mitä koodi jo teki. Jos sinulla ei ole QR-koodia, ohita tämä vaihe. (Ei tietokoneella: siinä ei ole kameraa, katso [Sovelluksen hankkiminen](#aapsclient-platforms).)

   ![Määritä masterista -vaihe ja Skannaa QR-koodi -painike](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

4. **Viestintä** – lisäosaluettelossa on vain se, mitä seuraaja tarvitsee (NSClientV3, xDrip+, Wear, External Companion Apps, Garmin). Jos et skannannut QR-koodia, ota käyttöön **NSClientV3** ja syötä **sama Nightscout URL** kuin pääpuhelimessa sekä käyttötunniste (access token) – täsmälleen kuten kohdassa [Synkronointi](#RemoteControl_aapsclient) kuvataan. **AAPSClient** käyttää aina websocketia, jota etäohjaus tarvitsee.

   ![Viestintä-vaihe clientissa](../images/v4/AapsClient/aapsclient_wizard_communication.png)

5. **Yhdistä pariksi masterin kanssa** – tämä vaihe on **vain** clientissa. Se yhdistää tämän laitteen masteriin suojatun komentokanavan kautta PIN-koodilla ja ottaa nimen, jolla puhelin lisättiin masterissa, kuten QR-koodikin. **Pariksi yhdistämisen jälkeen käyttöönotto on valmis.** Voit myös ohittaa vaiheen ja yhdistää pariksi milloin tahansa myöhemmin kohdasta **Hallinta → Yhdistä pariksi masterin kanssa**.

   ![Yhdistä pariksi masterin kanssa -vaihe clientin ohjatussa toiminnossa](../images/v4/AapsClient/aapsclient_wizard_pair_step.png)

6. **Kuka käyttää tätä puhelinta?** – vain, jos et yhdistänyt pariksi ohjatussa toiminnossa: tätä puhelinta käyttävän henkilön nimi. Sen avulla tämä instanssi erotetaan muista raporteissa ja synkronoinnissa.

(aapsclient-pairing-with-the-master)=

## Pariksi yhdistäminen masterin kanssa

Avaa **masterissa** **Hallinta → Valtuutetut clientit**, kytke päälle **Salli client-ohjaus** (se on oletuksena pois) ja lisää client. Pariksi voi yhdistää kahdella tavalla:

- **QR-koodilla** (nopein, jos puhelimessa on kamera): skannaa koodi ohjatun toiminnon vaiheessa ”**Määritä masterista**” tai kohdasta **Hallinta → Yhdistä pariksi masterin kanssa → Skannaa QR-koodi** ja vahvista valitsemalla ”**Käytä**”. Se määrittää myös Nightscoutin.
- **PIN-koodilla**: avaa **clientissa** yllä mainittu ohjatun toiminnon vaihe (tai **Hallinta → Yhdistä pariksi masterin kanssa**), kirjoita masterissa näkyvä kertakäyttöinen PIN-koodi ja paina ”**Yhdistä pariksi**”. Client näyttää sitten, keneen se on luottamassa – vahvista valitsemalla ”**Yhdistä pariksi**”:

![Vahvistus clientissa ennen pariksi yhdistämisen viimeistelyä](../images/v4/AapsClient/aapsclient_pair_confirm.png)

Kun pariksi yhdistäminen onnistuu ohjatussa toiminnossa, käyttöönotto päättyy ja aloitusnäyttö avautuu. Masterissa client näkyy tilassa **Aktiivinen** [Valtuutetut clientit](#client_master_master_setup) -luettelossa. Sen jälkeen **Hallinta → Yhdistä pariksi masterin kanssa** näyttää tekstin ”*Jo yhdistetty pariksi*” ja puhelimen roolin:

![Hallinta → Yhdistä pariksi masterin kanssa pariksi yhdistetyssä clientissa: Jo yhdistetty pariksi, Rooli: Omainen](../images/v4/ClientMaster/pair_with_master_client.png) Koko pariksi yhdistämisen menettely, tietoturvatiedot ja vianmääritys ovat sivulla [Master ↔ Client -ohjaus](#client_master_client_setup).

Pariksi yhdistämisen jälkeen client saa masterilta oman Nightscout-käyttötunnisteen (jos masterissa on admin-käyttötunniste), jossa on vain clientin tarvitsemat oikeudet, ja lopettaa mahdollisesti syöttämäsi käyttötunnisteen käytön. **AAPSClient** ei koskaan itse kirjoita hoitoja tai verensokeriarvoja Nightscoutiin: kaikki, mitä se tekee, lähetetään masterille, joka kirjoittaa ne. Katso [Clientin oma Nightscout-käyttötunniste](#client-master-control-own-token).

Master päättää **[roolin](#client-master-control-roles)** avulla, mitä tämä puhelin saa tehdä (Vain luku, Ateriat, Omainen tai Ylläpitäjä). **Hallinta → Yhdistä pariksi masterin kanssa** näyttää puhelimen roolin.

## Aloitusnäyttö

Clientin aloitusnäyttö näyttää seurattavan loopin tiedot:

![AAPSClientin aloitusnäyttö](../images/v4/AapsClient/aapsclient_home.png)

- **Verensokeri, kuvaajat, IOB/COB ja profiili** tulevat Nightscoutista sellaisina kuin master ne lähetti.
- Näytetty **loopin tila** on **masterin** (clientilla ei ole omaa looppia). Until the client has received the master's running mode from Nightscout, the profile pill shows a **question mark** (unknown) in place of the running mode.
- **Tilakortti** näyttää **seurattavan pumpun** säiliön ja pariston sekä lähettävän puhelimen (uploader) akun Nightscoutin laitetilasta – clientilla ei ole pumppua, joten sovelluksessa ei ole paikallista pumpun tilaa eikä pumpun hallintaa missään.
- Alapalkissa on **Hoidot**, **Tilanteet** ja **Hallinta**, kun client on yhdistetty pariksi (ennen pariksi yhdistämistä vain **Hallinta**) – pumppu- tai Tehtävät-välilehtiä ei ole.

## Hoidot ja toiminnot

Kaikki **Hallinta**-kohdan toiminnot toimivat kuten pääsovelluksessa yhtä tärkeää eroa lukuun ottamatta: clientissa hoitoa muuttavat toiminnot (bolus, hiilihydraatit, tilapäiset tavoitteet, tilanteet…) ovat **piilossa, kunnes laite on yhdistetty pariksi**, ja pariksi yhdistämisen jälkeen ne **välitetään masterille** vahvistettaviksi ja suoritettaviksi – katso [Etäohjauksen käyttö](#client-master-control).

Poikkeus on **Profiili**-kohta: se näkyy myös clientissa, jota **ei ole yhdistetty pariksi**, mutta avautuu **vain katseltavaksi** – client näyttää Nightscoutin kautta saamansa profiilit (se tarvitsee niitä omiin laskelmiinsa) ilman muokkaus- tai aktivointipainikkeita. Kun client on **yhdistetty pariksi**, profiililuettelo synkronoidaan masterin kanssa, ja voit muokata ja aktivoida profiileja clientista kuten mitä tahansa muuta etätoimintoa.

Clientissa, jota **ei ole yhdistetty pariksi**, **Hallinta** tarjoaa vain kohdat **Profiili** ja **Yhdistä pariksi masterin kanssa**:

![Hallinta-näkymä clientissa, jota ei ole yhdistetty pariksi: vain Profiili ja Yhdistä pariksi masterin kanssa](../images/v4/AapsClient/aapsclient_manage_unpaired.png)

Punainen ilmoituspalkki ”*Masteriin ei saada yhteyttä. Muokkaus ei ole käytössä, kunnes yhteys palaa.*” näkyy myös clientissa, jota ei ole yhdistetty pariksi. Tämä on odotettua: tavoitettavaa masteria ei vielä ole. Ilmoituspalkki katoaa, kun client on yhdistetty pariksi ja master on yhteydessä.

Kun client on yhdistetty pariksi, hoitotoiminnot tulevat näkyviin:

![Hallinta-näkymä pariksi yhdistetyssä clientissa, mukana Yhdistä pariksi masterin kanssa -kohta](../images/v4/AapsClient/aapsclient_manage.png)

**Pumppu-kohtaa ei ole** – clientilla ei ole pumppua.

Jos master ei ole tavoitettavissa, sama ilmoituspalkki näkyy pariksi yhdistetyssä clientissa: hoitotoiminnot näkyvät harmaina, ja kaikki yrityksesi estetään ennen lähettämistä. Client huomaa masterin olevan poissa yhteydestä, kun yrität jotain toimintoa, ja ottaa toiminnot uudelleen käyttöön, kun master on taas yhteydessä.

![Hallinta-näkymä pariksi yhdistetyssä clientissa, kun master ei ole yhteydessä: toiminnot harmaina ilmoituspalkin alla](../images/v4/AapsClient/aapsclient_manage_master_offline.png)

## Masterin kanssa synkronoidut asetukset

Aktiivisten lisäosien **kokoonpano** ja monet **asetukset** pidetään synkronoituina masterin ja sen pariksi yhdistettyjen clientien välillä; synkronoidut kohdat on merkitty pienellä **puhelinkuvakkeella**, ja ne ovat pois käytöstä (ja näkyvissä on ilmoituspalkki ”*Masteriin ei saada yhteyttä*”), kun masteria ei tavoiteta. Tästä kerrotaan kohdassa [Kokoonpanon ja asetusten muuttaminen](#client-master-config-prefs).

## AAPSClient älykellossa

Wear OS -kellon voi yhdistää pariksi **client**-puhelimen kanssa; kellon toiminnot välitetään clientin kautta masterille. Katso [Wear OS](../WearOS/WearOsSmartwatch.md) ja [Etäohjaus-sivun älykellovaihtoehdot](#RemoteControl_smartwatches).
