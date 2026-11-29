(aaps-ci-preparation)=

# Selainrakennus – vaihe 2: Luo allekirjoitus-keystore

```{note}
Tämä on [selainrakennuksen](BrowserBuild.md) **vaihe 2**. Tee ensin [vaihe 1 – Luo GitHub-fork](BrowserBuildFork.md).
```

AAPS on allekirjoitettava yksityisillä avaimilla, jotka on tallennettu **Java KeyStoreen (JKS)**. Tämä on koko prosessin tärkein päätös, koska se ratkaisee, voitko myöhemmin **päivittää** AAPS:n ilman uudelleenasennusta.

```{note}
Seuraavissa vaiheissa tallennat yksityisiä tietoja (keystoren ja myöhemmin Google Driven käyttöoikeuden) GitHubiin **secreteinä**. Secret on yksinkertaisesti salattu arvo, jonka vain oma build-ajosi voi lukea – kukaan muu, ei edes forkkiasi katsova, näe sitä. Näin build pysyy omanasi.
```

## Valitse keystore-tapa

Lue molemmat vaihtoehdot ja valitse tilanteeseesi sopiva.

### Vaihtoehto 1 – Luo uusi keystore (uudet käyttäjät)

Valitse tämä, jos **jokin** näistä pitää paikkansa:

- Rakennat AAPS:n **ensimmäistä kertaa**.
- Sinulla ei ole keystorea aiemmasta Android Studio -rakennuksesta (tietokoneella).
- Olet unohtanut keystoren salasanan tai aliaksen.

```{warning}
**Vaihtoehto 1** luo AAPS:ää rakennettaessa täysin uuden keystoren, joten **sillä ei voi päivittää nykyistä AAPS-asennustasi** paikallaan. Siirtyäksesi tähän uuteen versioon sinun on vietävä asetukset, poistettava vanha AAPS, asennettava uusi ja tuotava asetukset takaisin. Noudata ohjeita sivulla [AAPS:n uudelleenasennus (uusi keystore)](#reinstall-aaps).
```

**→ [Jatka vaihtoehtoon 1 – Luo uusi keystore](BrowserBuildO1.md)**

### Vaihtoehto 2 – Lataa nykyinen keystoresi (nykyiset / aiemmat käyttäjät)

Valitse tämä, jos sinulla **on jo** `.jks`-keystore, jota käytit aiemmassa AAPS:n rakentamisessa tietokoneella Android Studiolla, **ja** tiedät sen salasanan ja aliaksen (yleensä `key0`).

Näin nykyistä AAPS-asennustasi voi edelleen päivittää: tulevat päivitykset käyttävät samaa keystorea.

**→ [Jatka vaihtoehtoon 2 – Lataa nykyinen keystoresi](BrowserBuildO2.md)**

----

```{note}
Seuraavalla sivulla valitset laitteesi (tietokone tai iPhone). Kunkin laitteen sivu opastaa sitten lataamaan ja avaamaan valmistelutiedoston oikealla tavalla kyseisellä laitteella sekä luomaan keystoren. Rakennettu AAPS-sovellus tallennetaan Google Driveesi.
```

**Seuraavaksi: valitse yllä [vaihtoehto 1](BrowserBuildO1.md) tai [vaihtoehto 2](BrowserBuildO2.md) ja noudata sitten laitteesi sivua.**

----

(ci-keystore-export)=

## Keystoren vieminen (valinnainen)

Jos haluat viedä tallennetun keystoresi, käytä tätä tapaa.

Tämä skripti vie aiemmin määrittämäsi keystore-tiedot (vaihtoehdosta 1 tai 2) salasanalla suojattuna ZIP-tiedostona Google Drivesi kansioon `/AAPS/KeyStore`.

```{warning}
Varmista ennen tämän vientitavan käyttöä, että keystoren ja Google Driven asetukset on tehty.
```

### Vaiheet:

1. **Lisää ZIP-salasanan secret:**
   - Siirry repositoriosi kohtaan **Settings** → **Secrets and variables** → **Actions**
   - Napsauta **New repository secret**
   - Kirjoita **Name**-kenttään: `ZIP_PASSWORD`
   - Kirjoita **Secret**-kenttään oma ZIP-salauksen salasanasi
   - Käytä salasanassa vain englannin kirjaimia ja numeroita (ei erikoismerkkejä)
   - Napsauta **Add secret**

   ![aaps_ci_zip_password.png](../images/Building-the-App/CI/aaps_ci_zip_password.png)

2. **Suorita vientityönkulku:**
   - Siirry repositoriosi **Actions**-välilehdelle
   - Valitse **CI Keystore Export**
   - Napsauta **Run workflow**
   - Viety keystoren ZIP-tiedosto tallennetaan Google Driveesi

   ![aaps_ci_keystore_export.png](../images/Building-the-App/CI/aaps_ci_keystore_export.png)

   ![aaps_ci_keystore_export_run.png](../images/Building-the-App/CI/aaps_ci_keystore_export_run.png)

```{toctree}
:hidden:

Vaihtoehto 1 – Luo uusi keystore <BrowserBuildO1.md>
Vaihtoehto 2 – Lataa nykyinen keystoresi <BrowserBuildO2.md>
```
