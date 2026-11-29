# Jugglucon asetukset

Jos et ole vielä ottanut sitä käyttöön, lataa [Juggluco](https://www.juggluco.nl/Juggluco/download.html).

Yhdistä sensorisi näiden [ohjeiden](https://www.juggluco.nl/Jugglucohelp/introhelp.html) mukaan.

## Perusasetukset kaikille CGM-järjestelmille

### Poista Nightscout-lähetys käytöstä

Älä anna minkään muun sovelluksen lähettää tietoja (verensokeriarvoja ja hoitotapahtumia) Nightscoutiin.

Poista Jugglucossa käytöstä kaikki aktiiviset lähetykset Nightscoutiin.

![Poista Nightscout Upload käytöstä](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Jugglucosta AAPS:ään

Juggluco voi lähettää verensokeriarvot suoraan AAPS:ään, jolloin SMB:t voidaan sallia aina, jos käytät [luotettua sensoria](#GettingStarted-TrustedBGSource).

Libre 2/2+/3/3+ -sensoria käytettäessä AAPS:ään lähetetään lukemat minuutin välein, mutta ne eivät käynnistä AAPS:ssä laskentaa joka minuutti.

Ota Jugglucossa käyttöön xDrip broadcast (älä ota käyttöön Patched Libre -asetusta), vahvista ja tallenna AAPS:n pakettitiedot. Valitse AAPS:ssä verensokerilähteeksi xDrip.

Käytä AAPS:ssä riittävää [tasoitusta](./SmoothingBloodGlucoseData.md).

![Jugglucosta AAPS:ään](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Jugglucosta xDripiin

Juggluco voi lähettää verensokeriarvot xDripille, joka lähettää ne edelleen AAPS:ään.

Ota Jugglucossa käyttöön Patched Libre (älä ota käyttöön xDrip broadcast -asetusta), vahvista ja tallenna dexdrip-pakettitiedot. Valitse AAPS:ssä verensokerilähteeksi xDrip.

Käytä AAPS:ssä tarvittaessa riittävää [tasoitusta](./SmoothingBloodGlucoseData.md). Libre 2/2+/3/3+ -sensoria käytettäessä xDrip laskee minuutin välein tulevista lukemista 5 minuutin keskiarvot ja [myös tasoittaa](#libre2-value-smoothing-raw-values) ne.

![Jugglucosta xDripiin](../images/juggluco/Juggluco-xDrip+.png)
