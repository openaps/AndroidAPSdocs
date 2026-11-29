# Eversense

Eversensen lukemiin pääsee käsiksi neljällä eri tavalla:

- ESEL companion mode
- ESEL patched mode
- xDrip companion -sovellus
- Ilmoitusten lukija (sisäänrakennettu **AAPS**:ään)

## ESEL

Hae ja asenna [ESEL-sovellus](https://github.com/BernhardRo/Esel/tree/master/apk) näiden [ohjeiden](https://github.com/BernhardRo/Esel?tab=readme-ov-file#esel) mukaan.

- Avaa ESELissä oikean yläkulman kolmen pisteen valikko (⋮) ja valitse **Settings** (saatavilla myös ☰-valikosta). Asetuksissa:
  - Ota käyttöön ”Send to AAPS and xDrip”
  - **Poista käytöstä** ”Send to Nightscout”
  - Koska Eversensen verensokeritiedoissa voi olla kohinaa, ESELissä kannattaa ottaa käyttöön ”Smooth Data”.

![ESEL Broadcast](../images/ESEL.png)

### Companion Mode

Lukee tiedot Eversense-sovelluksen ilmoituksista (toimii tavallisen Eversense-sovelluksen kanssa, saatavilla ESELin versiosta 3.0.1 alkaen).

1. Käytä virallista Eversense-sovellusta Google Play -kaupasta
   - Valinnainen, mutta tarvitaan puuttuvien tietojen täydentämiseen: kirjaudu Eversense-tilillesi
   - Ota Sync-kohdassa käyttöön Auto synchronization
2. ESELin määritys:
   - Poista käytöstä asetus ”Get data from patched Eversense App”
   - Puuttuvien tietojen täydentämiseen: ota käyttöön ”Fill missing data from eversensedms.com”
   - Anna sähköpostiosoitteeksi ja salasanaksi Eversense-kirjautumistietosi
3. Aseta ”MM640g” verensokerilähteeksi kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).

### Muokattu (patched) Eversense-sovellus

 Vaatii Eversense-sovelluksen muokatun (patched) version (toimii täysin ilman verkkoyhteyttä, myös puuttuvien tietojen täydentäminen).

1. Poista Eversense-sovellus (varoitus: paikalliset historiatietosi (yli 1 viikon vanhat) menetetään!)

2. Asenna [muokattu Eversense-sovellus](https://cr4ck3d3v3r53n53.club) ja käytä sitä toimittajan ohjeiden mukaan

   - Käynnistä Eversense-sovellus, kirjaudu sisään, yhdistä lähettimeesi ja käytä sovellusta aivan kuten tavallista sovellusta.

3. ESELin määritys:

   - Ota käyttöön asetus ”Get data from patched Eversense App”



![ESEL Broadcast](../images/ESELpatch.png)

Jos käytät ESELiä ensimmäistä kertaa uuden Eversense-asennuksen kanssa, voi kestää jopa 15 min, ennen kuin ensimmäiset arvot näkyvät xDripissä!

4. Aseta ”MM640g” verensokerilähteeksi kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).

## xDrip

xDrip voi lukea valmistajan sovelluksen ilmoituksia samaan tapaan kuin ESEL. Puuttuvien lukemien täydennys (backfill) ei ole käytettävissä.

- Lataa ja asenna xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip)
- xDripin tietolähteeksi on valittava ”Companion App”.
- Valitse xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).
- Säädä xDripin asetukset xDrip-asetukset-sivun ohjeiden mukaan: [xDrip-asetukset](../CompatibleCgms/xDrip.md).
- Ota AAPS:ssä käyttöön [Eksponentiaalinen tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md).

## Ilmoitusten lukija

**AAPS** voi lukea glukoosiarvot suoraan virallisen Eversense-sovelluksen ilmoituksista ilman muita sovelluksia välissä. Puuttuvien lukemien täydennys (backfill) ei ole käytettävissä.

Tämä toimii **Eversense 365** -sovelluksen kanssa, sekä US-version että muiden maiden version kanssa.

- Valitse **Ilmoitusten lukija** kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source) ja anna **AAPS**:lle pääsy ilmoituksiin, kun sitä pyydetään.
- Varmista, että Eversense-sovellus näyttää nykyisen glukoosiarvon ilmoituksessaan.

```{warning}
Verensokeriarvojen lukutiheys ei ole aina 5 minuuttia, ja arvoja voi tulla kahteen kertaan.
```