# Kokoonpano (Config Builder)

```{admonition} Coming from AAPS v3?
:class: note
**Config Builder** on nyt nimeltään **Kokoonpano**, ja se löytyy **valikosta** (☰). Katso [Mitä AAPS v4:ssä muuttui](#v4-changes).
```

**Kokoonpano**-näkymässä valitset, mitkä lisäosat (plugins) ovat käytössä (CGM, pumppu, APS-algoritmi, herkkyys, synkronointi, …) ja avaat kunkin lisäosan ja sen asetukset. [Vaiheittainen opastus](#configuration-v4) on alla; sivun loppuosa kuvaa jokaisen osion yksityiskohtaisesti.

(configuration-v4)=
## Kokoonpano-näkymä AAPS v4:ssä

Napauta **AAPS** v4:ssä päänäkymän **vasemmassa yläkulmassa** olevaa **valikkoa** (☰) ja valitse **Kokoonpano** (_“Määritä kokoonpanosi (CGM, pumppu, …) ja ota ominaisuuksia käyttöön”_).

![Vasemman yläkulman valikko ja sen Kokoonpano-kohta](../images/v4/Configuration/configuration_menu.png)

Lisäosat on ryhmitelty **luokkiin** — esimerkiksi _Tasoitus_, _Kalibrointi_, _Herkkyyden tunnistus_, _APS_, _Viestintä_ ja _Yleiset_. Each category is a card. The category name is a small label at the top of the card, and each **enabled** plugin has its own line in large text under it (e.g. _APS → OpenAPS SMB_). When more than three plugins are enabled, a **+N** line shows how many more there are. A category without an enabled plugin shows _None_.

- Tap a **plugin's line** to open that plugin directly: its own screen, or its settings if it has no screen.
- Tap the **swap button** of the card to open the category, where you switch plugins on or off.

The **Configuration** screen and the plugins open without your settings password. If your settings are [protected](#Preferences-settings-protection), the password is asked when you tap the swap button, because that is where plugins are switched.

![Kokoonpano-näkymä, jossa näkyvät lisäosien luokat](../images/v4/Configuration/configuration_plugins.png)

Luokan sisällä näet siihen saatavilla olevat lisäosat. Yhden valinnan luokissa valitset käytössä olevan lisäosan; joissakin luokissa voi valita useita (_“Valitse kaikki sopivat”_). Jokaisessa lisäosassa on kaksi toimintoa:

- **Avaa lisäosa** — avaa lisäosan oman näkymän.
- **Asetukset** — avaa lisäosan asetukset (asetukset voivat olla ryhmitelty laajennettaviin osioihin).

![Luokka ja sen lisäosat, joissa kussakin on ”Avaa lisäosa” ja ”Asetukset”](../images/v4/Configuration/configuration_open_plugin.png)

(configuration_sync_icon)=
### Puhelinkuvake — ”synkronoitu master-puhelimesta”

Pieni **mobiililaitteen (puhelimen) kuvake** luokan tai asetuksen vieressä tarkoittaa, että kohde **synkronoidaan master-puhelimesta** — sen arvo tai valinta toimitetaan tähän laitteeseen NSClientV3 (Nightscout) -kanavan kautta.

**Client-laitteessa** (**AAPSClient**) nämä kohteet **pidetään synkronoituina master-puhelimen kanssa**. Kuvake näkyy vain client-laitteessa, joten se ei näy yllä olevassa kuvakaappauksessa, joka on otettu **AAPS**-pääsovelluksesta. Client-laitteessa se näkyy yleensä kohdissa _Tasoitus_, _Kalibrointi_, _Herkkyyden tunnistus_ ja _APS_. Se, miten master ja client-laitteet pysyvät yhdenmukaisina — ja mitä asetuksia voit muuttaa kummastakin laitteesta — kuvataan kohdassa [Master ↔ Client -ohjaus](#client-master-config-prefs).

Sama kuvake näkyy myös **asetusten sisällä**, yksittäisten synkronoitujen asetusten vieressä. Alla olevassa esimerkissä kuvake on asetuksessa _Imeytymisen katkaisu_; asetukset, joissa kuvaketta ei ole, määritetään laitekohtaisesti:

![Lisäosan asetukset — puhelinkuvake merkitsee synkronoidut asetukset](../images/v4/ClientMaster/preferences_synced_icon.png)

Kohteet, joissa **ei** ole kuvaketta, määritetään **laitekohtaisesti**. Tärkein esimerkki on itse **NSClientV3 (Viestintä)** -yhteys — **Nightscout URL** ja **käyttötunniste** (access token) asetetaan jokaisessa puhelimessa erikseen, joten niissä **ei** näy puhelinkuvaketta.

---

(Config-Builder-tab-or-hamburger-menu)=
## Lisäosan näkymän avaaminen

Kunkin lisäosan näkymän voi avata jollakin seuraavista tavoista (**AAPS** v3:n välilehdet ja silmä-valintaruutu on poistettu, katso [Mitä AAPS v4:ssä muuttui](#v4-changes)):

- **Configuration** → tap the plugin's line in the card of its category, or open the category with the swap button and tap **Open plugin**,
- alanavigoinnin **Hallinta**-paneeli useimmin käyttämillesi näkymille (Profiili, Insuliiniasetukset, Pumppu, Automaatio, Ruoka...),
- itse lisäämäsi [pikatoimintopalkin](../DailyLifeWithAaps/QuickLaunch.md) painike,
- päänäkymän **hakupalkki**.

```{contents}
:backlinks: entry
:depth: 2
```

(ConfigBuilder_Profile)=

## Profiili

Tätä moduulia ei voi poistaa käytöstä, koska se on **AAPS**:n keskeinen osa.

Katso sivulta [AAPS-profiilisi](../SettingUpAaps/YourAapsProfile.md) perustiedot siitä, mitä **profiiliisi** kuuluu.

(insulin)=
(Config-Builder-insulin)=
## Insuliini

![Insuliiniasetukset](../images/manage/insulin_settings.png)

**AAPS** 4:ssä insuliini ei ole enää **Kokoonpano**-näkymässä valittava lisäosa. Avaa **Hallinta → Insuliiniasetukset** ja määritä käyttämäsi insuliini.

Insuliinieditorissa voit:

- anna insuliinille **Insuliinin lempinimi**, jotta se on helppo tunnistaa,
- aseta **Huippu** (aika insuliinin suurimpaan vaikutukseen minuutteina) ja **DIA** (insuliinin vaikutusaika tunteina) joko kirjoittamalla arvo tai **–** / **+** -painikkeilla,
- napauta jotakin **Lataa huippuaika lähteestä** -esiasetuspainiketta — **Novorapid** (75 min), **Fiasp** (55 min) tai **Lyumjev** (45 min) — niin kyseisen insuliinin tavallinen huippuaika täytetään yhdellä kertaa.

Sallitut arvoalueet ovat samat insuliinista riippumatta:

- **DIA**: 5–9 tuntia (5–10 tuntia, jos potilastyypiksi on asetettu **Raskaus**). Katso arvon valintaan kohta [Insuliinin vaikutusaika (DIA) ja huippu](#Config-Builder-insulin-dia).
- **Huippu**: 35–120 minuuttia.

Editorin alareunassa näkyvät **IOB**- (aktiivinen insuliini) ja **Aktiivisuus**-käyrät päivittyvät, kun muutat arvoja, joten näet heti, miten asetuksesi muovaavat insuliinin vaikutusta.

Lisätietoa **AAPS**:n näyttämän insuliiniprofiilin ymmärtämiseen löydät [täältä](#AapsScreens-insulin-profile).

(Config-Builder-insulin-change-active)=
### Käytössä olevan insuliinin vaihtaminen (DIA tai huippu)

Insuliini, jossa on merkintä **AKTIIVINEN**, on se, jota käytössä oleva profiilisi käyttää. Sen kentät ovat harmaina: et voi muokata tai poistaa sitä. Näin käytössä olevassa profiilissasi näkyvä insuliinin nimi vastaa aina todellisuudessa käytössä olevia asetuksia.

Käyttämäsi DIA:n tai huippuajan vaihtaminen:

1. Avaa **Hallinta → Insuliiniasetukset**. Jos näkymä avautuu vain luku -tilassa (yläpalkissa on **✏️ kynä**), napauta kynää ja avaa asetustesi lukitus.
2. Napauta **+** (_Lisää uusi insuliini_). **AAPS** luo kopion näytöllä näkyvästä insuliinista.
3. Aseta uusi **Huippu** ja/tai **DIA** ja napauta sitten tallennuskuvaketta (oikeassa yläkulmassa).
4. Napauta **▶** (_Aktivoi insuliini_) ja vahvista. Uusi insuliini saa merkinnän **AKTIIVINEN**.

```{admonition} The name includes peak and DIA
:class: note
**AAPS** lisää huippuajan, DIA:n ja pitoisuuden insuliinin nimeen automaattisesti (esimerkiksi _Fiasp 55m 8h U100_), joten erotat määrityksesi toisistaan yhdellä silmäyksellä.
```

Voit poistaa vanhan insuliinin, kun se ei ole enää aktiivinen.

### ”Lataa huippuaika lähteestä” -esiasetukset

**AAPS** 4:ssä ei ole insuliinityyppien luetteloa, josta valita. Kaikki insuliinit käyttävät samaa eksponentiaalista aktiivisuuskäyrää; vain niiden **Huippu** ja **DIA** eroavat. Insuliinieditorin **Lataa huippuaika lähteestä** -esiasetukset täyttävät yleisimpien insuliinien suositellun huippuajan yhdellä napautuksella (pieni ⓘ **Lataa huippuaika lähteestä** -kohdan vieressä luettelee ne huippuarvoineen). Voit silti säätää **Huippu**- ja **DIA**-arvoja jälkikäteen.

Muuta huippuaikaa suositellusta arvosta vain, jos ymmärrät, mitä siitä seuraa. [Insuliinikäyrän kuvaaja](#AapsScreens-insulin-profile) auttaa sinua ymmärtämään käyriä.

#### Novorapid

![Insuliinikäyrä Novorapidin huippuajalla](../images/Profile/ConfBuild_Insulin_RAO.png)

- suositellaan Humalogille, Novologille ja Novorapidille (**AAPS** v3:ssa nimeltään _Rapid-Acting Oref_)
- Huippu = 75 minuuttia pistoksen jälkeen

#### Fiasp

![Insuliinikäyrä Fiaspin huippuajalla](../images/Profile/ConfBuild_Insulin_URO.png)

- suositellaan Fiaspille (**AAPS** v3:ssa nimeltään _Ultra-Rapid Oref_)
- Huippu = 55 minuuttia pistoksen jälkeen

(Config-Builder-lyumjev)=
#### Lyumjev

![Insuliinikäyrä Lyumjevin huippuajalla](../images/Profile/ConfBuild_Insulin_L.png)

- suositellaan Lyumjeville
- Huippu = 45 minuuttia pistoksen jälkeen

#### Mukautettu huippuaika

- **AAPS** 4:ssä ei ole erillistä ”Free-Peak Oref” -insuliinityyppiä: syötä mikä tahansa **Huippu** (35–120 minuuttia) suoraan [insuliinieditorissa](#Config-Builder-insulin) ilman esiasetusta.
- Mukautettu huippuaika on hyödyllinen, jos käytät insuliinia, jota ei ole luettelossa, tai eri insuliinien sekoitusta.

(Config-Builder-insulin-dia)=
### Insuliinin vaikutusaika (DIA) ja huippu

```{warning}
Loopissa DIA:n tai huippuajan lyhentäminen lisää aina annosteltavan insuliinin määrää. DIA toimii AAPS:ssä eri tavalla kuin kaupallisissa AID-järjestelmissä, ja huolimattomat muutokset näihin asetuksiin voivat muuttaa insuliinin annostelua paljon odotettua enemmän tai vähemmän.
```

AAPS mallintaa insuliinin vaikutuksen aikajanaa matemaattisella kaavalla, joka määritetään **DIA**-asetuksella ja siihen läheisesti liittyvällä **Huippu**-asetuksella (huippuaika). DIA on teoreettinen aika, jonka kuluttua IOB on nolla, ja huippu on ajankohta, jolloin insuliinin vaikutus on voimakkain. Näin saadaan IOB-käyrä ja aktiivisuuskäyrä, joka on yksinkertaisesti IOB:n vähenemisen **nopeus**.

Huomaa, että kun AAPS looppaa, on normaalia, että välillä tilapäinen basaali on asetettu nollaan ([zero-temping](#Open-APS-features-super-micro-bolus-smb)). Tämä puuttuva basaali-insuliini vähennetään kokonaan IOB:stä, mikä selittää, miksi IOB on käytännössä nollassa monta tuntia aiemmin kuin asetettu DIA antaisi olettaa. Voit tarkastella [bolus-IOB:tä ja basaali-IOB:tä](#aaps-screens-iob-cob-basal-sens) erikseen päänäkymästä.

Määritä DIA ja huippuaika napauttamalla päänäkymässä **Hallinta** ja sitten **Insuliiniasetukset**. AAPS näyttää aktiivisen insuliinin määrityksen näin:

![Esimerkki insuliinin määrityksestä](../images/manage/insulin_profile.png)

Tässä esimerkissä huippuaika on 55 minuuttia, DIA on 8 tuntia ja [insuliinin pitoisuus](#Insulin-Concentration) on tavallinen 100 IU/mL.

Edellä selitetyn zero-temping-ilmiön ja AAPS:n IOB:n vähenemiseen käyttämän kaavan vuoksi useimmat käyttäjät asettavat selvästi pidemmän DIA:n kuin kaupallisissa järjestelmissä. Yleisesti monet ovat todenneet, että 9 tunnin **DIA** toimii heille hyvin. Kun sinulla on enemmän kokemusta AAPS:stä ja hyvin säädetty profiili, voit yrittää löytää henkilökohtaiset DIA- ja huippuaika-asetukset alla olevien tietojen avulla.

````{admonition} Details on the impact of DIA and peak configuration
:class: dropdown

Koska basaalitaso vaikuttaa AAPS:ssä epäsuorasti IOB:n vähenemiseen, liian suuret basaalitasot voivat peittää liian pitkän DIA:n ja päinvastoin. Basaalitasot kannattaa ensin säätää huolellisesti ennen DIA:n ja huippuajan säätämistä. Huomaa lisäksi, että DIA- ja huippuaika-asetukset vaikuttavat toisiinsa: DIA:n vaikutus riippuu huippuajasta ja päinvastoin.

Nämä kaaviot näyttävät DIA:n ja huippuajan tarkan vaikutuksen IOB-käyriin koko sallitulla arvoalueella.

DIA:n säätäminen:

```{image} ../images/Profile/iob_remaining_static_peak.png
:width: 400px
```

Huippuajan säätäminen:

```{image} ../images/Profile/iob_remaining_static_dia.png
:width: 400px
```

Lopuksi vertailu, jossa DIA:ta ja huippuaikaa säädetään samanaikaisesti. Ajatuksena on, että molempia arvoja säädetään samassa suhteessa, niin että `49/35 ~ 7/5`. Tai vastaavasti `120/93 ~ 9/7`. Välit pysyvät samoina perustason DIA:sta tai huippuajasta riippumatta, kunhan suhteellinen muutos on molemmille sama.

```{image} ../images/Profile/iob_remaining_uniform.png
:width: 400px
```

Huomaa, että kun DIA:ta ja huippuaikaa säädetään tällä tavalla, käyrän jokainen piste siirtyy saman suhteellisen määrän.

````

#### Lisälukemista DIA:n ja huippuajan määrittämisestä

- [Tekniset tiedot ja historiallista taustaa AAPS:n edeltäjältä OpenAPS:ltä](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/understanding-insulin-on-board-calculations.html#understanding-the-new-iob-curves-based-on-exponential-activity-curves).
- [Why we are regularly wrong in the duration of insulin action (DIA) times we use, and why it matters…](https://www.diabettech.com/insulin/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/) Diabettech-sivustolla.
- [Exponential Insulin Curves + Fiasp](https://web.archive.org/web/20220630154425/http://seemycgm.com/2017/10/21/exponential-insulin-curves-fiasp/) See My CGM -sivustolla (arkisto).
- [Revised Humalog model in a closed loop](https://bionicwookiee.com/2022/04/13/revised-humalog-model-in-a-closed-loop/) ja muita Bionic Wookie -sivuston artikkeleita, joissa suositellaan 9 tunnin DIA:ta Lyumjeville, Fiaspille, NovoRapidille ja Humalogille.

(Config-Builder-bg-source)=
## Verensokerilähde
Valitse käyttämäsi verensokerilähde. Katso lisää käyttöönotto-ohjeita sivulta [Yhteensopivat CGM-järjestelmät](../Getting-Started/CompatiblesCgms.md).

![Kokoonpano > Verensokerilähde](../images/v4/Configuration/configuration_bg_source.png)

Vieritä alas nähdäksesi muut lähteet:

![Kokoonpano > Verensokerilähde, jatkoa](../images/v4/Configuration/configuration_bg_source_2.png)

![Kokoonpano > Verensokerilähde, luettelon loppu](../images/v4/Configuration/configuration_bg_source_3.png)

- [xDrip+ BG](../CompatibleCgms/xDrip.md) - myös yhteensopiville sovelluksille, kuten [Juggluco](../CompatibleCgms/Juggluco.md)
- [NSClient BG](../CompatibleCgms/CgmNightscoutUpload.md) - vain jos tiedät, mitä teet, katso [Yhteensopivat CGM-järjestelmät](../Getting-Started/CompatiblesCgms.md).
- [MM640g](../CompatibleCgms/MM640g.md)
- Glimp - vain versio 4.15.57 ja uudemmat ovat tuettuja
- [BYODA (Build Your Own Dexcom App)](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app).
- MicroTech CGM -sovellus - Aidex / LinX CGM -järjestelmälle
- [Poctech](../CompatibleCgms/PocTech.md)
- Tomato (MiaoMiao) - Tomato-sovellus MiaoMiao-laitteelle
- [Glunovo](https://infinovo.com/) - Glunovo-sovellus Glunovo CGM -järjestelmälle
- Intelligo - Intelligo-sovellus
- Syai/Ottai - Syai- ja Ottai-sovelluksille (katso [Syai Tag](../CompatibleCgms/SyaiTagX1.md) ja [Ottai](../CompatibleCgms/OttaiM8.md))
- SI App - muokattu (patched) SI App tai Sibionics App Sibionics CGM -järjestelmälle
- Sino App - muokattu (patched) sovellus Sinocare CGM -järjestelmälle
- Ilmoitusten lukija - lukee glukoosiarvot virallisten CGM-sovellusten (Dexcom, Medtronic, Eversense jne.) näyttämistä ilmoituksista
- Instara - Instara-sovellus
- Satunnainen verensokeri - tuottaa satunnaisia verensokeritietoja testausta varten. Sen voi ottaa käyttöön vain engineering-versiossa (kehittäjäversio) **Virtuaalipumppu**-lisäosan kanssa, joten tavallisessa **AAPS**-asennuksessa sitä ei voi käyttää.

## Tasoitus

![Kokoonpano > Tasoitus](../images/v4/Configuration/configuration_smoothing.png)

Katso [Verensokeritietojen tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Kalibrointi

Valitse, miten **AAPS** käsittelee sensorilta saamiaan arvoja:

- **Ei kalibrointia**: sensoriarvoja käytetään sellaisenaan. Käytä tätä, kun sensori on jo tehdaskalibroitu ja tarkka. Tämä on oletusasetus.
- **Lineaarinen kalibrointi**: **AAPS** korjaa sensoriarvoja kulmakertoimella (slope) ja siirtymällä (offset), jotka se laskee sormenpäämittaustesi merkinnöistä.

**Lineaarinen kalibrointi** -asetuksen käyttö:

1. Valitse **Kalibrointi**-luokasta **Lineaarinen kalibrointi**.
2. Kun otat uuden sensorin käyttöön, kirjaa sensorin vaihto: käytä kalibrointinäkymän **Kirjaa sensorin vaihto** -toimintoa tai tee Careportalissa CGM sensor insert -merkintä. Näin **AAPS** tietää, milloin sensorin käyttöjakso alkoi. Jos **AAPS** huomaa lukemissa yli 30 minuutin aukon, se voi pyytää sinua merkitsemään sensorin vaihdon; tämä kehote näkyy vain master-puhelimessa, ei client-laitteessa.
3. Avaa lisäosa ja napauta **Lisää kalibrointi**. Syötä sormenpäämittauksesi arvo. **AAPS** muodostaa siitä parin viimeisten 10 minuutin aikaisen sensoriarvon kanssa.

Kalibrointi hyväksytään vain, kun:

- sensorin vaihto on kirjattu ja siitä on kulunut vähintään **2 tuntia** (lämpenemisvaihe),
- glukoosiarvosi on vakaa. Jos se muuttuu liian nopeasti, ikkuna kertoo sen ja näyttää rajan,
- viimeisten 10 minuutin ajalta on CGM-lukema,
- se koskee nykyhetkeä. Vanhempia sormenpäämittausten arvoja ei voi syöttää.

Miten korjaus toimii:

- **AAPS** piirtää suoran nykyisen sensorin mittausparien kautta: `corrected value = slope × sensor value + offset`.
- Uudemmat parit painavat enemmän kuin vanhemmat: 2 päivää vanhan parin paino on noin 37 % ja 4 päivää vanhan noin 14 %. Suora seuraa siksi sensorisi arvojen vähittäistä siirtymistä (drift).
- Tarvitaan vähintään **2 paria**.
- Jos parit ovat lähellä toisiaan (alle 54 mg/dL / 3 mmol/L:n päässä toisistaan), arvoja vain siirretään (siirtymä, ei kulmakerrointa).
- Kulmakerroin pidetään välillä 0,55–1,6. Tämän välin ulkopuolinen kulmakerroin rajoitetaan lähimpään sallittuun arvoon.
- Turvaraja: jos korjaus 100 mg/dL:n (5,5 mmol/L) kohdalla olisi yli ±30 mg/dL (1,7 mmol/L), korjausta ei tehdä. Tämä suojaa sinua virheelliseltä merkinnältä.

Mitä se muuttaa:

- Korjattua arvoa käytetään kaikkialla: päänäkymän verensokeriarvossa, kuvaajassa ja loopissa. Itse sensorilukemia ei muuteta. Korjaus lisätään niiden päälle, myös nykyisen sensorin aiempiin lukemiin.
- Uusi sensorin vaihto aloittaa alusta. Aiempien sensorien parit eivät enää vaikuta.
- Kuvaajassa kalibrointi näkyy merkkinä sormenpäämittauksen arvon kohdalla.
- Kalibroinnit synkronoidaan Nightscoutin kautta, joten client-laitteesi näyttävät samat korjatut arvot.

Merkintöjen tarkistaminen ja poistaminen:

- **Avaa lisäosa** näyttää tilan (esimerkiksi _Slope 0.85, mid-range correction -0.4_), kaavion pareistasi ja niiden suorasta sekä merkintöjen luettelon.
- Jos merkintä on virheellinen (esimerkiksi sormessasi oli sokeria), napauta sen vieressä olevaa roskakorikuvaketta. Suora lasketaan heti uudelleen.

```{admonition} Using xDrip+ as BG source?
:class: note
xDrip+:ssa on oma kalibrointinsa. Kalibroi vain yhdessä paikassa, jotta sensoriarvoja ei korjata kahteen kertaan.
```

```{admonition} Calibrate with care
:class: warning
Väärä sormenpäämittauksen arvo johtaa vääriin glukoosiarvoihin ja siten väärään insuliinin annosteluun. Pese kätesi ennen mittausta äläkä kalibroi, kun glukoosiarvosi muuttuu nopeasti.
```

![Kokoonpano > Kalibrointi](../images/v4/Configuration/configuration_calibration.png)

(Config-Builder-pump)=
## Pumppu
Valitse käyttämäsi pumppu. Katso lisää käyttöönotto-ohjeita sivulta [Yhteensopivat pumput](../Getting-Started/CompatiblePumps.md).

![Kokoonpano > Pumppu](../images/v4/Configuration/configuration_pump_list_1.png)

Vieritä alas nähdäksesi kaikki pumppuajurit:

![Kokoonpano > Pumppu, jatkoa](../images/v4/Configuration/configuration_pump_list_2.png)

![Kokoonpano > Pumppu, jatkoa](../images/v4/Configuration/configuration_pump_list_3.png)

![Kokoonpano > Pumppu, luettelon loppu](../images/v4/Configuration/configuration_pump_list_4.png)

Kun valitset toisen pumpun, **AAPS** pyytää sinua vahvistamaan muutoksen:

![Lisäosan vaihdon vahvistus](../images/v4/Pumps/switch_plugin_dialog.png)

- [Dana R](../CompatiblePumps/DanaR-Insulin-Pump.md)
- Dana R Korean (Korean kotimarkkinoiden DanaR-pumpulle)
- Dana Rv2 (DanaR-pumppu, jossa on epävirallinen laiteohjelmistopäivitys)
- [Dana-i/RS](../CompatiblePumps/DanaRS-Insulin-Pump.md)
- [Accu Chek Insight](../CompatiblePumps/Accu-Chek-Insight-Pump.md)
- [Accu Chek Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
- Omnipod ([Omnipod Eros](../CompatiblePumps/OmnipodEros.md))
- Dash ([Omnipod DASH](../CompatiblePumps/OmnipodDASH.md))
- [Medtronic](../CompatiblePumps/MedtronicPump.md)
- [Diaconn G8](../CompatiblePumps/DiaconnG8.md)
- [EOPatch2](../CompatiblePumps/EOPatch2.md)
- [Medtrum](../CompatiblePumps/MedtrumNano.md)
- [Equil 5.3](../CompatiblePumps/Equil5.3.md)
- [Carelevo](../CompatiblePumps/CareLevo.md)
- [AP550](../CompatiblePumps/AP550-Insulin-Pump.md)
- Virtuaalipumppu: open loop - vain **AAPS**:n ehdotuksia
  - kun otat ensimmäisiä askeleitasi **AAPS**:n kanssa, ensimmäisten [tehtävien](../SettingUpAaps/CompletingTheObjectives.md) aikana
  - pumpulle, jolle ei vielä ole ajuria

(config-builder-wrong-pump-data)=
### Ilmoitus: ”Tiedot tulevat eri pumpusta”

**AAPS** muistaa pumpun, johon se on yhdistetty (pumpun tyyppi ja sarjanumero). Jos se vastaanottaa tietoja toisesta pumpusta, esimerkiksi kun pumppusi on vaihdettu uuteen samanmalliseen, se näyttää tämän ilmoituksen ja ohittaa kyseisen pumpun tiedot:

![Tiedot tulevat eri pumpusta](../images/Screen_DifferentPump.png)

Jos haluat käyttää uutta pumppua, vaihda pumppuajuri: valitse **Virtuaalipumppu**, vahvista ja valitse sitten oma pumppusi uudelleen. **AAPS** rekisteröi sen jälkeen pumpun, johon se on nyt yhdistetty.

(Config-Builder-sensitivity-detection)=

## Herkkyyden tunnistus

![Kokoonpano > Herkkyyden tunnistus](../images/v4/Configuration/configuration_sensitivity_detection.png)

Valitse herkkyyden tunnistuksen tyyppi. Lisätietoja eri malleista saat [lukemalla täältä](../DailyLifeWithAaps/SensitivityDetectionAndCob.md). Se analysoi historiatietoja jatkuvasti ja tekee säätöjä, jos se havaitsee, että reagoit insuliiniin tavallista herkemmin (tai päinvastoin resistentimmin). Lisätietoja siitä, miten itse herkkyyssuhde lasketaan, löydät kohdasta [AAPS:n tärkeimmät ominaisuudet > Autosens](#Open-APS-features-autosens).

Voit tarkastella herkkyyttäsi päänäkymän [lisäkuvaajassa](#AapsScreens-section-g-additional-graphs) valitsemalla SENS% ja seuraamalla valkoista viivaa. Huomaa, että sinun on oltava [tehtävässä 8](#objectives-objective8), jotta herkkyyden tunnistus/[Autosens](#Open-APS-features-autosens) voi säätää annosteltavan insuliinin määrää automaattisesti. Ennen kuin olet saavuttanut tämän tehtävän, Autosens-prosentti / kuvaajasi viiva näytetään vain tiedoksi.

### Imeytymisasetukset
**AAPS** has two settings for the minimum carb impact, each with its own default: **SMB min 5m carbs impact** (default 8) is used with **Sensitivity Oref1**, and **AMA min 5m carbs impact** (default 3) with the other sensitivity plugins. You do not need to change anything by hand when you change the sensitivity plugin or the algorithm. See [min_5m_carbimpact](#Preferences-min_5m_carbimpact). Arvoa käytetään vain silloin, kun **CGM**-lukemissa on aukkoja tai kun liikunta ”kuluttaa” koko verensokerin nousun, joka muuten saisi **AAPS**:n vähentämään COB-arvoa. Silloin, kun [hiilihydraattien imeytymistä](../DailyLifeWithAaps/CobCalculation.md) ei voida laskea dynaamisesti verensokerisi reaktioiden perusteella, se käyttää hiilihydraateillesi oletusarvoista vähenemisnopeutta. Pohjimmiltaan se on siis varmistus (failsafe).

(Config-Builder-aps)=
## APS

![Kokoonpano > APS](../images/v4/Configuration/configuration_aps.png)

Valitse haluamasi APS-algoritmi hoidon säätöjä varten. Voit tarkastella valitun algoritmin aktiivisia tietoja **Avaa lisäosa** -toiminnolla.
- OpenAPS AMA
  - Advanced Meal Assist: vanhempi algoritmi, jota ei enää suositella.
  - Yksinkertaisesti sanottuna etuna on, että kun annat itsellesi ateriabolusen, järjestelmä voi asettaa korkean tilapäisen basaalin nopeammin, JOS syötät hiilihydraatit luotettavasti.
- [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb)
  - Super Micro Bolus: uusin algoritmi, jota suositellaan kaikille käyttäjille.
  - Toisin kuin AMA, SMB ei säädä glukoositasoa tilapäisillä basaaleilla vaan pääasiassa pienillä **Super Micro Bolus** -annoksilla.
  - Huomaa: Tätä algoritmia suositellaan käytettäväksi alusta asti, vaikka SMB-annoksia ei todellisuudessa annostella ennen [tehtävää 9](#objectives-objective9).
- [Auto ISF](#Open-APS-features-auto-isf)
  - Kokeellinen algoritmi kokeneille käyttäjille. Se näkyy luettelossa vasta, kun tehtävät on suoritettu.

If switching from AMA to SMB algorithm, you do not need to change _min_5m_carbimpact_ by hand: the SMB setting is a separate one, with its own default of **8**. You find it in [Settings → Absorption settings](#Preferences-min_5m_carbimpact).

## Loop

Tätä moduulia ei voi poistaa käytöstä, koska se on **AAPS**:n keskeinen osa.

![Kokoonpano > Loop](../images/v4/Configuration/configuration_loop.png)

## Rajoitukset

![Kokoonpano > Rajoitukset](../images/v4/Configuration/configuration_constraints.png)

### Tehtävät

**AAPS**:ssä on oppimisohjelma (sarja tehtäviä), joka sinun on suoritettava vaihe vaiheelta. Sen pitäisi ohjata sinut turvallisesti closed loop -järjestelmän käyttöönoton läpi.

Katso lisätietoja sivulta [Tehtävien suorittaminen](../SettingUpAaps/CompletingTheObjectives.md).

## Viestintä

Tässä luokassa (**AAPS** v3:ssa nimeltään **Synkronointi**) valitset, lähettääkö **AAPS** tietojasi ja minne.

![Kokoonpano > Viestintä](../images/v4/Configuration/configuration_communication.png)

Vieritä alas nähdäksesi luettelon loppuosan:

![Kokoonpano > Viestintä, jatkoa](../images/v4/Configuration/configuration_communication_2.png)

### NSClientV3

Voidaan käyttää [raportointipalvelimena](../SettingUpAaps/SettingUpTheReportingServer.md) ja/tai [etäseurantaan](../RemoteFeatures/RemoteMonitoring.md) ja [etäohjaukseen](../RemoteFeatures/RemoteControl.md).

Katso NSClientV3-synkronoinnin määrittäminen kohdasta [Synkronointi raportointipalvelimen kanssa](#SetupWizard-synchronization-with-the-reporting-server-and-more).

### Tidepool

Voidaan käyttää [raportointipalvelimena](../SettingUpAaps/SettingUpTheReportingServer.md).

Katso [Tidepool](../SettingUpAaps/Tidepool.md).

### xDrip

Käytetään tietojen, kuten glukoosiarvojen ja hoitotapahtumien, **lähettämiseen** samassa puhelimessa olevaan xDrip+-sovellukseen. Sen asetuksissa on myös **Lähetä tila xDrip+:aan**: tilarivi, jossa näkyvät IOB ja COB ja jonka xDrip+ ja jotkin kellojen kumppanisovellukset näyttävät.

### Open Humans

Katso [Open Humans](../SupportingAaps/OpenHumans.md).

(Config-Builder-wear)=
### Wear
Seuraa ja ohjaa **AAPS**:ää Wear OS -kellosta. Kellon käyttöönotto kuvataan sivulla [AAPS:n määrittäminen Wear OS -kelloon](../WearOS/WearOsSmartwatch.md). Kun olet ottanut lisäosan käyttöön, valitse sen asetukset kohdassa [Asetukset > Wear](#preferences-wear). Kellon käyttö kuvataan sivulla [AAPS:n käyttö Wear OS -älykellolla](../RemoteFeatures/RemoteControlWearOS.md).

(external-companion-apps)=
### Ulkoiset kumppanisovellukset

Lähettää (broadcast) **AAPS**:n tilatiedot puhelimessa, jotta muut siihen asennetut sovellukset voivat näyttää ne — esimerkiksi kellojen tai widgettien kumppanisovellukset. Lähetys sisältää glukoosiarvon ja trendin, IOB:n, COB:n, basaalin ja tilapäisen basaalin, profiilin nimen, loopin tilan, puhelimen akun ja pumpun pariston tason, säiliön täyttötason ja boluksen etenemisen. Ota se käyttöön vain, jos käyttämäsi kumppanisovellus pyytää näitä tietoja.

Sovelluksia, joiden tiedetään lukevan tätä lähetystä, ovat [WatchDrip+](https://bigdigital.home.blog/) (Xiaomi- ja Amazfit-kellot), [GlucoDataHandler](https://github.com/pachi81/GlucoDataHandler) (Wear OS -komplikaatiot ja widgetit sekä Android Auto GlucoDataAuto-sovelluksen kautta) ja G-Watch-sovellus. Niiden käyttöönotto kuvataan sivulla [Yhteensopivat älykellot](#watches-external-companion-apps). Osa niistä käyttää myös yllä olevan **xDrip**-lisäosan **Lähetä tila xDrip+:aan** -asetusta tilariviin, jossa näkyvät IOB ja COB.

Aiemmissa versioissa tämän lisäosan nimi oli **Samsung Tizen**, koska se tehtiin alun perin [Samsung Tizen -kellojen G-Watch-sovellusta](#Watchfaces-tizen) varten.

### Garmin

Yhteys Garmin-laitteeseen (Fenix, Edge...)
## Hoidot
Avaa **valikko** (☰) ja valitse [Hoitohistoria](#aaps-screens-treatments) nähdäksesi kirjatut hoitotapahtumat. Jos haluat muokata tai poistaa merkinnän (esim. söit vähemmän hiilihydraatteja kuin odotit), valitse 'Poista' ja syötä uusi arvo (muuta aikaa tarvittaessa) alanavigoinnin kohdassa **Hoidot → Hiilihydraatit** (katso [Hiilihydraatit](#screens-bolus-carbs)).

## Yleistä

**AAPS** 4:ssä **Kokoonpano**-näkymän **Yleiset**-luokassa on vain **Autotune**. Muut alla kuvatut ominaisuudet ovat aina käytettävissä, eikä niitä tarvitse enää ottaa käyttöön täällä; kussakin kappaleessa kerrotaan, mistä ne löytyvät.

![Kokoonpano > Yleiset](../images/v4/Configuration/configuration_general.png)

### Yleisnäkymä

**AAPS**:n [päänäkymä](#AapsScreens-the-homescreen) ei ole enää lisäosa, eikä sillä ole omia asetuksia **Kokoonpano**-näkymässä. Täällä aiemmin olleet asetukset ovat nyt kohdassa **Asetukset** (rataskuvake): [Näytä muistiinpanot valintaikkunoissa](#Preferences-show-notes-field-in-treatments-dialogs), [Tilavalot](#Preferences-status-lights) ja boluslaskurin käyttämä [Boluksen prosenttiosuus](#Preferences-deliver-this-part-of-bolus-wizard-result). **AAPS** 3.x:n Superbolus-toiminto [ei ole käytettävissä asetuksena](#Preferences-advanced-settings-overview) **AAPS** 4:ssä.

(Config-Builder-actions)=
### Toiminnot

**AAPS** 3.x:n Actions-välilehteä ei ole enää. Sen painikkeet ovat nyt **Hallinta**-paneelissa — katso [Minne Actions-välilehti katosi?](#screens-action-tab).

### Automaatio

**Hallinta → Automaatio** -kohdassa voit hallita [automaatioitasi](../DailyLifeWithAaps/Automations.md) [tehtävästä 10](#objectives-objective10) alkaen.

(Config-Builder-sms-communicator)=
### SMS-viestintä
Antaa omaisten ohjata joitakin **AAPS**:n toimintoja etänä tekstiviestein, katso lisää käyttöönotto-ohjeita sivulta [SMS-komennot](../RemoteFeatures/SMSCommands.md).

### Ruoka
**Hallinta → Ruoka** näyttää Nightscoutin ruokatietokantaan määritetyt ruokien esiasetukset, katso lisää käyttöönotto-ohjeita [Nightscoutin Readme-tiedostosta](https://github.com/nightscout/cgm-remote-monitor#food-custom-foods).

Huomaa: Merkintöjä ei voi käyttää **AAPS**:n laskurissa. (vain katselu)

(Config-Builder-autotune)=
### Autotune

Voit ottaa Autotunen käyttöön, katso [täältä](../AdvancedOptions/Autotune.md).

### Ylläpito

Avaa **valikko** (☰) ja valitse **Ylläpito**, kun haluat viedä tai tuoda asetuksia ja hallita lokitiedostoja.

![Ylläpito-näkymä, lokitiedostot](../images/screens/maintenance.png)

![Ylläpito-näkymä, tiedostojen hallinta](../images/screens/maintenance_2.png)

![Ylläpito-näkymä, tietokannan hallinta](../images/screens/maintenance_3.png)

### Kokoonpano

Nykyään nimeltään **Kokoonpano**: tämä sivu.