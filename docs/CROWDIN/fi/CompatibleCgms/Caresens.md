# CareSens

CareSens-tietoja voi käyttää **AAPS**:n kanssa eri tavoilla:

- xDrip
- Juggluco

**Huomautus:** Et tarvitse Sens365-seurantasovellusta yhteyteen AAPS:n kanssa.

## 1. xDrip

1. Asenna ja määritä virallinen CareSens-sovellus.
2. Siirry CareSens-sovelluksessa kohtaan settings -> Manage Data and Connections -> ota xDrip-kytkin käyttöön. Voit halutessasi poistaa käytöstä tietoyhteydet CareLevoon, DIA:CONNiin, CloudLoopiin jne. kohdassa ”others”.

![CareSens-sovelluksen Data Connections](../images/eversenseapp-dataconnections.png)


2. Asenna xDrip: [xDrip](https://github.com/NightscoutFoundation/xDrip).
3. Siirry xDripissä kohtaan settings -> hardware data source ja valitse tietolähteeksi `Companion App`.
4. Valitse **AAPS**:ssä xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).


## 2. Juggluco

1. Asenna Juggluco-sovellus.
2. Avaa Jugglucossa vasen valikko ja valitse `Photo`
3. Skannaa sensorin pakkauksessa oleva QR-koodi.
4. Varmista kohdassa vasen valikko -> settings -> exchange data, että xDrip broadcast on käytössä.
5. Valitse **AAPS**:ssä xDrip kohdassa [**Kokoonpano → Verensokerilähde**](#Config-Builder-bg-source).
