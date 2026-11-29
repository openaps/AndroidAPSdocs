# Yleisiä CGM-suosituksia

## CGM-hygienia

Käytitpä mitä tahansa CGM-järjestelmää, jos aiot kalibroida verinäytteellä, noudata muutamaa hyvin selvää sääntöä, käytätpä itse tehtyä (DIY) CGM-ohjelmistoa tai virallisia sovelluksia.

-   Varmista, että kätesi ja välineesi ovat puhtaat.
-   Yritä kalibroida, kun sinulla on sarja pisteitä ja vaakasuora trendinuoli (15–30 minuuttia riittää yleensä)
-   Vältä kalibrointia, kun glukoosiarvot nousevat tai laskevat.
-   Tee ”riittävästi” kalibrointeja – virallinen sovellus pyytää tarkistusta kerran tai kaksi päivässä. Itse tehdyt (DIY) järjestelmät eivät välttämättä pyydä sitä, joten ole varovainen, jos jatkat ilman kalibrointeja.
-   Jos sensoria ei tarvitse tai ei voi kalibroida, tarkista oikea verensokeri vähintään kerran päivässä. AAPS on vain niin turvallinen kuin sensorilukemasi ovat luotettavia.
-   Jos mahdollista, kalibroi osalla lukemistasi matalammalla alueella (4–5 mmol/L tai 72–90 mg/dL) ja osalla hieman korkeammalla tasolla (7–9 mmol/L tai 126–160 mg/dL), koska tämä antaa paremman alueen pisteen ja kulmakertoimen (point/slope) kalibroinnille.

## Sensorin asettaminen (G6)

Kun asetat sensoria, asetinta ei kannata painaa liian lujaa, jotta vältät verenvuodon. Sensorin kontaktit eivät saa joutua kosketuksiin veren kanssa.

Kun sensori on asetettu, lähettimen voi napsauttaa sensorin pidikkeeseen. Huomio! Napsauta ensin neliön muotoinen puoli paikalleen ja paina sitten pyöreä puoli alas.

(general-cgm-troubleshooting)=
## Vianmääritys

### Yhteysongelmat

Lähellä olevat muut Bluetooth-laitteet, kuten verensokerimittarit, kuulokkeet, tabletit tai keittiölaitteet (esimerkiksi mikroaaltouunit tai keraamiset keittotasot), voivat häiritä Bluetooth-yhteyttä. Tällöin xDrip ei näytä verensokeriarvoja. Kun Bluetooth-yhteys palautuu, puuttuvat tiedot täydennetään jälkikäteen (backfill).

### Sensorivirheet

Jos sensorivirheitä toistuu, kokeile asettaa sensori eri kohtaan kehoa. Sensorin kontaktit eivät saa joutua kosketuksiin veren kanssa.

”Sensor Error” -virheen voi usein korjata juomalla heti ja hieromalla sensorin ympäristöä!

### Hyppivät arvot

Voit kokeilla muuttaa xDripin kohinan estoasetuksia (Settings - Inter-App Settings - Noise Blocking), esimerkiksi ”Block Very High noise and worse”. Katso myös [Verensokeritietojen tasoitus](../CompatibleCgms/SmoothingBloodGlucoseData.md).

### Negatiivinen sensorin ikä

![Sensorin ikä laajennetun tilapaneelin Sensori-rivillä](../images/main/main_status_row_expanded.png)

Sensorin ikä näkyy päänäkymän tilapaneelin **Sensori**-rivillä (laajenna paneeli napauttamalla nuolta). Negatiivinen ikä syntyy, jos [Careportal-merkintöjä](#aaps-screens-careportal) ”Sensorin asetus” on kaksi tai jos sensorin asetusmerkinnän päivämäärä on väärä. Avaa **Hoitohistoria** (valikko ☰), valitse **Careportal**-välilehti ja poista virheellinen merkintä.
