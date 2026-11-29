(aaps-ci-option2)=

# Vaihtoehto 2 – Lataa nykyinen keystoresi

```{note}
Tämä on osa [selainrakennuksen](BrowserBuild.md) [vaihetta 2 – Luo allekirjoitus-keystore](BrowserBuildKeystore.md). Varmista, että olet lukenut [valinnan vaihtoehdon 1 ja vaihtoehdon 2 välillä](#aaps-ci-preparation).
```

Vaihtoehto 2 käyttää uudelleen JKS-tiedostoa, jonka loit jo aiemmassa AAPS:n rakentamisessa tietokoneella Android Studiolla. Se sopii käyttäjille, joilla on jo JKS-tiedosto ja jotka tietävät sen salasanan ja aliaksen.

Kirjoita GitHubiin kohtiin `KEYSTORE_PASSWORD`, `KEY_ALIAS` ja `KEY_PASSWORD` todellinen salasanasi ja aliaksesi – ne, joita käytit Android Studiossa (katso alta, missä käytit niitä).

```{warning}
**Salasanat, joissa on erikoismerkkejä.** Kirjoita salasanat täsmälleen sellaisinaan. Älä lisää kenoviivaa tai muuta escape-merkkiä: build-työnkulku säilyttää jokaisen merkin sellaisenaan, ja lisätystä kenoviivasta tulee osa salasanaa.

Jos build-ajo epäonnistuu silti allekirjoitusvaiheessa ja salasanassasi on `$`, takahipsu (backtick), `"` tai `\`, forkkisi työnkulkutiedosto on vanhentunut. [Synkronoi forkkisi](#Update-to-new-version-update-your-repo) uusimpaan dev-haaraan ja aja build uudelleen. Katso [Selainrakennuksen vianmääritys](#aaps-ci-password-special-characters).
```

```{admonition} KEY + PASSWORDS
:class: dropdown

![Remember passwords](../images/Building-the-App/044_RememberPwd.png)
```

## Valitse laitteesi

```{tip}
Rakennatko **Android-puhelimella**? Käytä sen sijaan [AAPS Builderia](BrowserBuildAapsBuilder.md): se ei tarvitse valmistelutiedostoa.
```

Noudata sen laitteen sivua, jolla rakennat:

- **[Tietokone](BrowserBuildO2Computer.md)** – Windows, Mac tai Linux.

```{tip}
Voit vaihtaa laitetta milloin tahansa – avaa vain vastaava sivu.
```

```{toctree}
:hidden:

Tietokone <BrowserBuildO2Computer.md>
```
