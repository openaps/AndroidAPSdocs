# Sanasto

**AAPS** = AndroidAPS on Android-sovelluksen nimi.

**AAPSClient** = seurantasovellus omaisille. Seuraajan puhelimessa se seuraa käyttäjän **AAPS**:ää käyttäjän **Nightscout**-sivuston kautta ja ohjaa sitä etänä, kun se on yhdistetty pariksi **AAPS**-puhelimen kanssa. Ei pidä sekoittaa **NSClient**-lisäosaan. Lisätietoja → [Wiki – ”AAPSClient-sovellus”](../RemoteFeatures/AapsClient.md) ja [Master ↔ Client -ohjaus](#client-master-control).

**Activity** = insuliinin aktiivisuus, joka kuvaa IOB:n vähenemisnopeutta. Katso [Wiki – ”DIA”](#Config-Builder-insulin-dia) ja siihen liittyvä **BGI**.

**AID** = automatisoitu insuliinin annostelu (Automated Insulin Delivery). Kliinisessä työssä ja tutkimuksessa yleisesti käytetty termi järjestelmälle, joka säätää insuliinin annostelua automaattisesti **CGM**-tietojen perusteella. **APS** ja **closed loop** tarkoittavat samaa → katso myös **OS-AID**.

**APS** = keinohaimajärjestelmä (Artificial Pancreas System) → katso myös **AID**.

**AMA** = Advanced Meal Assist. Algoritmi, jonka avulla **AAPS** voi nostaa käyttäjän basaalia voimakkaammin ateriaboluksen jälkeen. Lisätietoja → [Wiki – ”Advanced Meal Assist (AMA)”](#Open-APS-features-advanced-meal-assist-ama).

**Adjustment Factor** = **DynamicISF**:ssä käytetty arvo, joka asetetaan käyttäjän **Asetukset**-asetuksissa välille 1–300 %. Tämä toimii **TDD**-arvon kertoimena. Katso [Wiki – DynamicISF-säätökerroin](#dyn-isf-adjustment-factor)

**Android Auto** = järjestelmä, joka näyttää tiettyjä Android-älypuhelimen toimintoja, myös **AAPS**:n, auton näytöllä. Lisätietoja → [Wiki – ”Android Auto”](../RemoteFeatures/AndroidAuto.md).

**APK** = Android application Package. Ohjelmiston asennustiedosto. Lisätietoja → [Wiki – ”AAPS:n rakentaminen”](../SettingUpAaps/BuildingAaps.md).

**Autosens** = insuliiniherkkyyden laskenta 24 tunnin ja 8 tunnin aikaikkunassa ym. Lisätietoja → [DIABETTECH – **Autosens**](https://www.diabettech.com/what-conclusions-can-we-draw-when-investigating-insulin-sensitivity-using-the-autosens-function-within-openaps-an-n1-study/).

**Azure** = pilvipalvelu **Nightscout**-verkkosovelluksen ylläpitämiseen → katso myös **Nightscout**.

**BAT** = pumpun paristo vähissä -merkkivalo, joka näkyy **AAPS:n** päänäkymän tilarivillä → katso myös **CAN** / **RES** / **SEN**.

**BG** = verensokeri (blood glucose).

**BGI** = blood glucose impact (vaikutus verensokeriin). Kuinka paljon **verensokerin** ”pitäisi” nousta tai laskea pelkän insuliinin aktiivisuuden perusteella.

**Verensokerilähde** = AAPS:n asetus, jolla määritetään verensokeritietojen lähde. Katso [Wiki – Verensokerilähde](#Config-Builder-bg-source)

**Bridge** = silta, lisälaite, joka muuttaa **FGM**-järjestelmän **CGM**-järjestelmäksi.

**BR** = basaalitaso (Basal Rate). Insuliinimäärä tietyllä aikavälillä, jolla **verensokeri** pidetään vakaana. → katso myös **IC** / **ISF**.

**BYODA** = Build Your Own Dexcom App. Tapa luoda käyttäjän oma Dexcom-sovellus Dexcom G6 -sensorin tietojen lukemiseen.

**CAGE** = kanyylin ikä (Cannula AGE). Näytetään **AAPS**:n päänäkymässä ja Nightscoutissa käyttäjän **Esitäyttö/täyttö**-careportal-merkintöjen perusteella → katso myös **Nightscout**.

**CAN** = tilavalo, joka ilmaisee myöhässä olevan kanyylin vaihdon ja näkyy **AAPS**:n päänäkymän tilarivillä → katso myös **BAT** / **RES** / **SEN**.

**CGM** = jatkuva glukoosinseuranta (Continuous Glucose Monitor) → katso myös **FGM**.

**Closed Loop** = closed loop -järjestelmä, joka säätää käyttäjän basaalin annostelua automaattisesti **AAPS**:n algoritmin ja käyttäjän **profiilin** asetusten perusteella ilman käyttäjän hyväksyntää. Lisätietoja → [Wiki – ”closed loop”](#KeyAapsFeatures-ClosedLoop) ja katso myös **HCL** / **FCL**.

**COB** = aktiiviset hiilihydraatit (Carbs On Board). Hiilihydraattien määrä, joka on parhaillaan imeytymässä käyttäjän elimistöön → katso myös IOB.

**CSF** = hiilihydraattiherkkyyskerroin (Carbs Sensitivity Factor). eli kuinka paljon käyttäjän **verensokeri** nousee 1 g:aa imeytynyttä hiilihydraattia kohden.

**DIA** = insuliinin vaikutusaika (Duration of Insulin Action). Lisätietoja → [Wiki – ”DIA”](#Config-Builder-insulin-dia) ja katso myös → [DIABETTECH – ”DIA”](https://www.diabettech.com/why-we-are-regularly-wrong-in-the-duration-of-insulin-action-dia-times-we-use-and-why-it-matters/).

**DST** = kesäaika (Daylight Saving Time). Katso [Wiki – Aikavyöhykkeet matkoilla ja kesäaika](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md).

**Dynamic ISF (tai DynISF)** = **AAPS**:n toiminto, joka mukauttaa insuliiniherkkyyttä (**ISF**) dynaamisesti käyttäjän **TDD**:n ja **verensokerin** perusteella.

**eCarbs** = jatketut hiilihydraatit (extended Carbs). Useiden tuntien ajalle jaetut hiilihydraatit (esim. rasvan/proteiinin kattamiseksi), joiden avulla **AAPS** voi jakaa insuliinin jatketun boluksen tapaan. Lisätietoja → [Wiki – ”Jatketut hiilihydraatit (eCarbs)”](../DailyLifeWithAaps/ExtendedCarbs.md)

**FCL** = Full Closed Loop. Loop, joka ei tarvitse käyttäjältä mitään ateriatietoja: ei hiilihydraattien laskemista eikä ateriabolusta. Lisätietoja → [Wiki – ”Full Closed Loop”](../AdvancedOptions/FullClosedLoop.md) ja katso myös **HCL**.

**FGM** = Flash Glucose Monitor, esimerkiksi Abbott Freestyle Libre. Lisätietoja → [Wiki – ”Verensokerilähde”](#Config-Builder-bg-source) ja katso myös ”CGM”.

**git** = työkalu, jolla **AAPS**:n lähdekoodia säilytetään ja ladataan.

**GitHub** = verkkopalvelu, joka säilyttää **AAPS**:n lähdekoodin ja sen versionhallinnan (tiedostojen muutosten seuranta ja niiden parissa tehtävän työn koordinointi, erityisesti tiimeissä) ja voi myös rakentaa sovelluksen. Sitä tarvitaan myös **APK**-päivityksiin. Lisätietoja → [Wiki – ”AAPS:n päivittäminen uuteen versioon”](../Maintenance/UpdateToNewVersion.md).

**Glimp** = sovellus, joka kerää arvoja Freestyle Libre -sensorista.

**HCL (tai Hybrid Closed Loop)** = loop, joka automatisoi insuliinin annostelun aterioiden välillä, mutta vaatii käyttäjää edelleen antamaan ateriabolukset. Lähes kaikki arkikäytössä olevat järjestelmät, myös **AAPS**, ovat hybridi closed loop -järjestelmiä → katso myös **FCL** / **Closed Loop**.

**IC (I:C, ICR, CR, carb ratio)** = hiilihydraattisuhde (Insulin to Carb ratio). Huomaa, että yksikkö on tavallisesti g/U, vaikka lyhenne viittaa päinvastaiseen.

**IOB** = aktiivinen insuliini (Insulin On Board). Käyttäjän elimistössä vaikuttava insuliini. Katso [Wiki – Aktiivinen insuliini (IOB)](#aaps-screens-iob)

**ISF** = insuliiniherkkyys (Insulin Sensitivity Factor). Verensokerin odotettu lasku yhden insuliiniyksikön seurauksena. Yksikkö on joko mg/dL/U tai mmol/L/U. Nämä eivät ole samanarvoisia ilman muuntamista!

**Keystore (tai JKS)** = Java Key Store, salattu tiedosto, johon tallennetaan henkilökohtaiset kehittäjävarmenteesi ja avaimesi. Sitä tarvitaan **AAPS**:n rakentamiseen (ja uudelleenrakentamiseen).

**LGS** = Low Glucose Suspend (matalan verensokerin keskeytys). Katso [Wiki – Low Glucose Suspend](#KeyAapsFeatures-LGS)

**LineageOS** = ilmainen avoimen lähdekoodin käyttöjärjestelmä älypuhelimille ym. Jos käytät Accu-Chek Combo -pumppua, katso [Wiki – Combo-pumppu](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md).

**Lokitiedostot** = **AAPS**:n tallenteet käyttäjän toiminnoista (hyödyllisiä vianmäärityksessä ja virheiden etsimisessä). Lisätietoja → [Wiki – ”Lokitiedostojen hakeminen”](../GettingHelp/AccessingLogFiles.md).

**maxIOB** = suurin sallittu kokonais-IOB. Tämä on turvaominaisuus, joka estää **AAPS**:ää antamasta insuliinia yli käyttäjän asetusten. Lisätietoja → [Wiki – ”Maximum total IOB OpenAPS can’t go over”](#Open-APS-features-maximum-total-iob-openaps-cant-go-over).

**min_5m_carbimpact** = turvaominaisuus: oletusarvoinen hiilihydraattien imeytymisnopeus, jota käytetään, kun imeytymistä ei voida päätellä käyttäjän verensokerin reaktioista. Lisätietoja → [Wiki – ”min_5m_carbimpact”](#Preferences-min_5m_carbimpact).

**Nightscout** = avoimen lähdekoodin projekti **CGM**-tietojen tarkasteluun ja raportointiin. Käyttäjän **AAPS**-tietojen keskeinen tietokeskus, joka voi luoda raportteja käyttäjän aiemmista **Nightscout**-tiedoista, kuten arvioidusta HbA1c:stä ja ajasta tavoitealueella, tai etsiä tiedoista toistuvia kuvioita esimerkiksi persentiilikaavion avulla.

**Nightscout** → katso myös **Nightscout Reporter**. Tämä on erityisen hyödyllinen vanhemmille, jotka seuraavat lapsensa diabeteksen hoitoa.

**Nightscout Reporter Tool** = työkalu, joka luo PDF-raportteja Nightscout-verkkosovelluksen tiedoista. Katso ”Nightscout Reporter”, ”NS Reporter” Facebookissa.

**NSClient** (**NSClientV3**) = **AAPS**:n lisäosa, joka synkronoi tiedot **Nightscoutin** kanssa (**Kokoonpano** → **Viestintä**). Se ei ole sama kuin seurantasovellus **AAPSClient**. Lisätietoja → [Wiki – ”NSClient”](#Preferences-nsclient).

**OpenAPS** = Open Artificial Pancreas System, edeltäjäprojekti ja AAPS:n perusta.

**Open Loop -järjestelmä** = **AAPS**:n toiminto, joka suosittelee muutoksia, jotka käyttäjän on tehtävä itse **AAPS**:ssä. Lisätietoja → [Wiki – ”Open Loop”](#KeyAapsFeatures-OpenLoop).

**Oref0 / Oref1** = herkkyyden tunnistus ja ”reference design implementation version 0/1”. Se on OpenAPS:n keskeinen algoritmi. Lisätietoja → [Wiki – ”Herkkyyden tunnistus”](../DailyLifeWithAaps/SensitivityDetectionAndCob.md).

**OS-AID** = avoimen lähdekoodin automatisoitu insuliinin annostelu (Open-Source Automated Insulin Delivery). Avoimen lähdekoodin ohjelmistosta rakennettu **AID**-järjestelmä, kuten **AAPS**, **OpenAPS**, Loop tai Trio. Terveysviranomaiset (FDA, NHS jne.) eivät ole virallisesti hyväksyneet näitä järjestelmiä → katso myös **AID**.

**Huippuaika** = aika, jolloin annetun insuliinin vaikutus on voimakkaimmillaan. Lisätietoja → [Wiki – ”Insuliinin vaikutusaika (DIA) ja huippu”](#Config-Builder-insulin-dia).

**PH** = pumpun historia (Pump History). Tämän näet **AAPS**:n hoitohistoriassa: avaa päänäkymän vasemmasta yläkulmasta **valikko** (☰) ja valitse **Hoidot**.

**Ennusteet** = eri laskelmiin perustuvat ennusteet tulevasta **verensokerista**. Lisätietoja → [Wiki – ”ennusteviivat”](#aaps-screens-prediction-lines).

**Profiili** = käyttäjän perushoitoasetukset (basaalitaso, **DIA**, **IC**, **ISF**, **verensokerin** tavoite). **AAPS** käyttää vain **AAPS**:ssä luotuja profiileja (**Hallinta** → **Profiili**), mutta **Nightscoutin** **profiileja** voi kopioida (synkronoida) **AAPS**:ään. Lisätietoja → [Wiki – ”AAPS-profiilisi”](../SettingUpAaps/YourAapsProfile.md).

**Profiilin vaihto** = käyttäjän **profiilin** (tilapäinen) vaihtaminen toiseen **AAPS**:ään tallennettuun **profiiliin**.

**Profiilin prosenttiosuus** = (tilapäinen) prosentuaalinen lisäys tai vähennys, jota sovelletaan käyttäjän **profiiliin** valitun ajan.

**RES** = tilavalo, joka ilmaisee myöhässä olevan säiliön vaihdon ja näkyy **AAPS**:n päänäkymän tilarivillä → katso myös **BAT** / **CAN** / **SEN**.

**RileyLink** = avoimen lähdekoodin laite, joka välittää langattoman yhteyden Bluetooth Low Energyn (BLE) ja 916 MHz:n (vanhat Medtronic-pumput) tai 433 MHz:n (Omnipod Eros -pumput) radioliikenteen välillä.

**SAGE** = sensorin ikä (sensor age). Tämä näytetään **AAPS**:n päänäkymässä ja **Nightscoutissa** käyttäjän **Sensorin asetus**-careportal-merkintöjen perusteella → katso myös **Nightscout**.

**SEN** = tilavalo, joka ilmaisee myöhässä olevan sensorin vaihdon ja näkyy **AAPS**:n päänäkymän tilarivillä → katso myös **BAT** / **CAN** / **RES**.

**Herkkyyden tunnistus** = insuliiniherkkyyden laskenta liikunnan, hormonien ym. vaikutuksesta. katso myös → [DIABETTECH – ”Autosens”](https://www.diabettech.com/what-conclusions-can-we-draw-when-investigating-insulin-sensitivity-using-the-autosens-function-within-openaps-an-n1-study/).

**Sensorin kohina** = termi, jolla kuvataan **CGM**:n epävakaita lukemia, jotka johtavat ”hyppiviin” **verensokeri**arvoihin. Lisätietoja → [Wiki – ”Verensokeritietojen tasoitus”](../CompatibleCgms/SmoothingBloodGlucoseData.md).

**SMB** = Super Micro Bolus. **AAPS**:n toiminto, joka antaa insuliinia nopeammin **verensokerin** korjaamiseksi. Lisätietoja → [Wiki – ”**SMB**”](#Open-APS-features-super-micro-bolus-smb) ja katso myös **UAM**.

**Superbolus** = basaali-insuliinin siirtäminen bolukseksi, jotta **verensokeri** korjautuu nopeammin.

**TBB** = perusbasaalin kokonaismäärä (total base basal, basaalitasojen summa 24 tunnin aikana) → katso myös **TBR** / **TDD**.

**TBR** = tilapäinen basaali (temporary basal rate) → katso myös **TBB** / **TDD**.

**TDD** = päivän kokonaisinsuliiniannos (total daily dose, bolus + basaali päivässä) → katso myös **TBB** / **TBR**.

**TT** = tilapäinen tavoite (temporary target): käyttäjän **verensokerin** tavoitteen (tai tavoitealueen) tilapäinen nosto tai lasku esim. syömisen tai liikunnan vuoksi. Lisätietoja → [Wiki – ”Tilapäiset tavoitteet”](../DailyLifeWithAaps/TempTargets.md).

**UAM** = ilmoittamattomat ateriat (unannounced meals). Aterioista, adrenaliinista tai muista tekijöistä johtuvan merkittävän **verensokerin** nousun tunnistaminen ja yritys korjata se. Lisätietoja → [Wiki – ”UAM”](#enable-uam) ja katso myös **SMB**.

**Virtuaalipumppu** = **AAPS**:n toiminto, jolla käyttäjä voi kokeilla **AAPS**:n toimintoja tai jonka avulla diabeetikot, joiden pumppumallille ei ole **AAPS**-ajuria, voivat käyttää **AAPS**:ää open loop -tilassa → katso myös **Open Loop**.

**Taustakuva** = **AAPS**-taustakuva, katso puhelinsivu.

**xDrip** = avoimen lähdekoodin ohjelmisto **CGM**-järjestelmien lukemiseen.

**Zero-temp** = nollabasaali, tilapäinen basaalitaso 0 % (basaali-insuliinia ei anneta).

→ katso myös [OpenAPS-dokumentaatio](https://openaps.readthedocs.io/en/latest/docs/Resources/glossary.html)