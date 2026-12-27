# Jelly

## Jelly Star Mini

**Ominaisuudet**

* Android 13
* 8 Gt RAM-muistia

**Edut**

* Se on todella pieni.
* Vaikka kertoisit siitä muille, he eivät ehkä pidä sitä tavallisena älypuhelimena ja hyväksyvät sen helpommin poikkeuksena tilanteissa, joissa puhelimet eivät yleensä ole sallittuja.

**Haitat**

* Suositellaan vain kokeneille loopin käyttäjille. Joitakin asetuksia ei ole helppo tunnistaa: sinun on tiedettävä kokemuksesta tavallisen kokoisen Android-AAPS-puhelimen kanssa, miten ja missä asiat sijaitsevat. Jotkin AAPS:n painikkeet ovat pieniä ja vaikeita napauttaa: tarvitset tarkan kosketuksen, paksut sormet eivät sovi.
* Sopii käytettäväksi vain loop-puhelimena (LooperPhone). Taskussa on parempi olla tavallinen älypuhelin. 

### Akunkeston optimointi

Jellyssä on tehokkaita optimointitoimintoja, jotka **on** poistettava käytöstä AAPS:ltä (ja muilta DIY-sovelluksilta, kuten BYODA, xDrip, OOP2, Juggluco jne.).

![](../images/Jelly_Settings1.png)

Voit jättää Intelligent assistance -toiminnon käyttöön, mutta se **on poistettava käytöstä DIY-sovelluksilta**.

![](../images/Jelly_Settings2.png)

Voit ottaa NFC:n käyttöön Libre-sensoreita varten.

![](../images/Jelly_Settings3.png)

### Akunkeston optimointi

Jotta Jelly Star ei häiritse **AAPS**:ää, sen ”battery usage” -asetus on poistettava käytöstä valitsemalla ”unrestricted” **AAPS**:lle (ja muille **DIY-sovelluksille**, kuten BYODA, xDrip, OOP2, Juggluco jne.).

![Jelly_BatterY_1ACA756A-2EC4-4623-B8C4-2CEB9D230A93](../images/JellyStarMini1.jpg)

### Google Play Protect ja sovellusten esto (App blocker)

Muista poistaa käytöstä sekä Googlen ”Play Protect” (yleensä Google Play -profiilisi alla) että asetuksissa oleva sovellusten esto (”app blocker”).

Nämä ominaisuudet voivat häiritä sekä **AAPS**:n että **CGM**-sovellusten (APK) toimintaa.

### Remote Connection Wear-apk:lle

Joidenkin älykellojen, kuten Samsung Galaxyn, kanssa Galaxy Wearable -sovelluksen Advanced features -kohdan 'Remote connection' on kytkettävä **päälle**, jotta Jellyä, **Wear.apk**:ta & **AAPS**:ää voi käyttää etänä Wi-Fin kautta.

![Galaxy Wearable, lisäominaisuudet (Advanced features), etäyhteys (Remote connection) päällä](../images/wearos/galaxy_wearable_remote_connection.png)