# Huawei-puhelimen määrittäminen

**Mitä puhelimia tämä sivu koskee:** Huawei-puhelimia, joissa on **EMUI 12–EMUI 15**. Ne kaikki perustuvat Android 12:een, joka on **AAPS**:n nykyisen version vähimmäisvaatimus. Puhelimessa, jossa on vanhempi EMUI-versio, voit käyttää vain [vanhempaa AAPS-versiota](#maintenance-android-version-aaps-version).

```{admonition} HarmonyOS NEXT- / HarmonyOS 5 -puhelimet :class: warning

Uusimmissa Kiinassa myytävissä Huawei-puhelimissa on HarmonyOS NEXT (HarmonyOS 5 ja uudemmat). Tämä järjestelmä ei ole enää Android, eikä sillä voi käyttää **AAPS**:ää. ```

Huawei-puhelimet sulkevat taustalla toimivia sovelluksia hyvin herkästi. Tee kaikki alla olevat asetukset sekä **AAPS**:lle että CGM-sovelluksellesi (esimerkiksi xDrip+ tai Juggluco), muuten loop ja glukoosilukemat voivat pysähtyä, kun näyttö on sammuksissa.

Valikkojen nimet voivat vaihdella hieman malleittain. Jos et löydä asetusta, kirjoita sen nimi **Asetukset**-näkymän yläreunan hakukenttään.

Alla olevat kuvakaappaukset ovat vanhemmasta EMUI-versiosta. Asetukset ovat samat EMUI-versioissa 12–15.

## Akun optimoinnin ohitus

1. Avaa **Asetukset > Sovellukset > Sovellukset**.
2. Napauta oikean yläkulman valikkoa **⋮** ja valitse **Special access > Battery optimization**.
3. Napauta luettelon yläreunan nuolta ja valitse **All apps**.
4. Valitse **AAPS** ja sitten **Don't allow**. Huawei ei enää optimoi tämän luettelon sovelluksia.
5. Toista sama CGM-sovelluksellesi.

![Huawei - akun optimoinnin ohitus](../images/Huawei_BatteryOptimization.png)

## App launch: salli toiminta taustalla

1. Avaa **Asetukset > Akku > App launch** (tai **Asetukset > Sovellukset > Sovellukset >** valitse sovellus **> Akku > App launch**).
2. Etsi **AAPS** ja poista käytöstä **Manage automatically**.
3. Ota **Manage manually** -ikkunassa käyttöön kaikki kolme vaihtoehtoa: 
    - **Auto-launch**
    - **Secondary launch** (muut sovellukset voivat käynnistää sovelluksen)
    - **Run in background**
4. Toista sama CGM-sovelluksellesi.

![Huawei - akun asetukset](../images/Huawei_BatteryOptions.png)

## AAPS:n lukitseminen viimeisimpien sovellusten luetteloon

Lukittuja sovelluksia ei suljeta, kun tyhjennät viimeisimpien sovellusten luettelon.

1. Avaa viimeisimpien sovellusten luettelo.
2. Pyyhkäise **AAPS**-korttia alaspäin. Korttiin tulee lukon symboli.
3. Tee sama CGM-sovelluksellesi.

![Huawei - sovelluksen lukitseminen](../images/Huawei_LockApp.png)

## Virransäästötila

Pidä **Power saving mode** ja **Ultra power saving** poissa käytöstä (**Asetukset > Akku**). Ne sulkevat taustasovellukset yllä olevista asetuksista riippumatta.

## Jos AAPS pysähtyy edelleen taustalla

Lisää Huawei-kohtaisia ratkaisuja löydät sivustolta [Don't kill my app](https://dontkillmyapp.com/huawei).

## Honor-puhelimet

Honor on nykyään erillinen tuotemerkki, ja sen puhelimissa on EMUI:n sijaan MagicOS. Taustatoiminnan asetukset ovat hyvin samanlaiset: etsi sovelluksen akkuasetuksista **App launch**, poista käytöstä **Manage automatically** ja salli kaikki kolme vaihtoehtoa, ja poista sitten sovellus akun optimoinnista.