(github-cherry-pick)=

# Selainrakennus: commitin poiminta (cherry-pick)

```{note}
Tämä on valinnainen, edistyneille käyttäjille tarkoitettu toiminto. Se toimii vain, jos rakennat **forkilla** ([selainrakennuksen vaiheet 1–4](../SettingUpAaps/BrowserBuild.md)). **AAPS Builder** -repositorioissa tätä työnkulkua ei ole.
```

Käytä tätä vain, kun kehittäjä pyytää sinua testaamaan tietyn muutoksen (hän antaa sinulle yhden tai useamman commit-tiivisteen eli hashin) ennen kuin se on julkaistussa versiossa.

## Ennen kuin aloitat

- [Synkronoi forkkisi](#Update-to-new-version-update-your-repo): tämä työnkulku rakentaa haarasi nykyisen tilan, ei listasta valitsemaasi versiota.
- Google Driven on oltava valtuutettu ([vaihe 3](../SettingUpAaps/BrowserBuildGoogleDrive.md)): rakennettu sovellus tallennetaan sinne, kuten tavallisessa build-ajossa.

## Työnkulun suorittaminen

1. Avaa AndroidAPS:n GitHub-forkissasi **Actions**.
2. Laajenna **All workflows** ja valitse **Cherry Pick CI (Pre-release Feature Backport)**.
3. Napauta **Run workflow** ja täytä:

   ![aaps_cherry-pick_ci](../images/Building-the-App/CI/aaps_cherry_pick_ci.png)

   - **Use workflow from**: haara, johon commitit lisätään, yleensä `master`.
   - **Upstream repository**: repositorio, josta commitit tulevat. Pidä `nightscout/AndroidAPS`, ellei kehittäjä ole neuvonut toisin.
   - **Commit hash(es) to cherry-pick**: saamasi hashit välilyönnein erotettuina.
   - **Select Build Variant**: katso [variantit](#browserbuild-variant) (yleensä `fullRelease`).
4. Napauta **Run workflow**. Kun työnkulku on valmis, sovellus on Google Drivessasi, kuten [tavallisen build-ajon](../SettingUpAaps/BrowserBuildAPK.md) jälkeen.
