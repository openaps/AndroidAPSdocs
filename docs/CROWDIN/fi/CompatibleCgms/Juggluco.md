# Jugglucon asetukset

Juggluco on vaihtoehto BYODAlle, xDripille ja muille vastaaville sovelluksille. Se lukee **verensokeritiedot** sensoristasi Bluetoothin kautta, ja tiedot lähetetään **AAPS**:ään.

Jugglucoa voi käyttää seuraavien sensorien kanssa:

- FreeStyle Libre: 2, 2+, 3 ja 3+
- Dexcom: G7 ja ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 ja GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, alkuperäinen Dexcom ONE ja Medtronicin sensorit eivät ole Jugglucon yhteensopivien sensorien luettelossa.

Jos et ole vielä ottanut sitä käyttöön, lataa [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Yhdistä sensorisi Jugglucoon näiden [ohjeiden](https://www.juggluco.nl/Jugglucohelp/introhelp.html) mukaan.

Jugglucon voi yhdistää **AAPS**:ään kahdella tavalla

1. Juggluco > **AAPS** – kytke Jugglucossa päälle xDrip broadcast. Nimestään huolimatta tämä asetus lähettää **verensokeritiedot** **AAPS**:ään eikä xDrip+ -sovellukseen
2. Juggluco > xDrip > **AAPS** – kytke päälle ”patched libre” (sitä voi käyttää myös muille sensoreille, kuten G7:lle). Tämän ominaisuuden etu Libre-sensoreilla on, että minuutin välein tulevista lukemista lasketaan keskiarvot ja ne tasoitetaan viiden minuutin lukemiksi.

## Perusasetukset kaikille CGM-järjestelmille

### Poista Nightscout-lähetys käytöstä

VÄLTÄ sitä, että jokin muu sovellus lähettää **verensokeritietoja** (verensokeriarvoja ja hoitoja) Nightscoutiin.

Poista Jugglucossa käytöstä kaikki aktiiviset lähetykset Nightscoutiin, jotta tiedot eivät kahdennu.

![Poista Nightscout Upload käytöstä](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Jugglucosta AAPS:ään

Juggluco voi lähettää **verensokeritiedot** suoraan **AAPS**:ään. Silloin **SMB:t** voidaan sallia **AAPS**:ssä aina, jos käytät [luotettua sensoria](#GettingStarted-TrustedBGSource) ja haluat käyttää closed loopia.

Libre 2/2+/3/3+ -sensoria käytettäessä **AAPS**:ään lähetetään lukemat minuutin välein, mutta ne eivät käynnistä **AAPS**:ssä laskentaa joka minuutti.

Ota Jugglucossa käyttöön xDrip broadcast (älä ota käyttöön Patched Libre -asetusta), vahvista ja tallenna **AAPS**:n pakettitiedot. Valitse **AAPS**:n kohdassa ”Kokoonpano” **verensokerilähteeksi** xDrip.

Käytä **AAPS**:ssä riittävää [tasoitusta](./SmoothingBloodGlucoseData.md). Asetus on **AAPS:n** kohdassa ”Kokoonpano”.

![Jugglucosta AAPS:ään](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Jugglucosta xDripiin

Juggluco voi lähettää **verensokeritiedot** **xDripille**, joka lähettää ne edelleen **AAPS**:ään.

Ota Jugglucossa käyttöön Patched Libre (älä ota käyttöön xDrip broadcast -asetusta), vahvista ja tallenna dexdrip-pakettitiedot. Valitse **AAPS**:ssä verensokerilähteeksi xDrip.

Käytä **AAPS**:ssä tarvittaessa riittävää [tasoitusta](./SmoothingBloodGlucoseData.md). Libre 2/2+/3/3+ -sensoria käytettäessä xDrip laskee minuutin välein tulevista lukemista keskiarvot ja tasoittaa ne 5 minuutin lukemiksi, [katso täältä](#libre2-value-smoothing-raw-values).

![Jugglucosta xDripiin](../images/juggluco/Juggluco-xDrip+.png)
