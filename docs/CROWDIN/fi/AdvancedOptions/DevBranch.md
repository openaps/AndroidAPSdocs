# Dev-haara

```{warning}
Dev-haara on tarkoitettu vain AAPS:n jatkokehitykseen. Sitä tulee käyttää testaukseen erillisellä puhelimella, <font color="#FF0000">**ei varsinaiseen loopin käyttöön!**</font>
```

AAPS:n vakain versio on [master-haarassa](https://github.com/nightscout/AndroidAPS/tree/master). Varsinaiseen loopin käyttöön on suositeltavaa pysyä master-haarassa.

AAPS:n dev-versio on tarkoitettu vain kehittäjille ja testaajille, jotka osaavat käsitellä stacktraceja, tutkia lokitiedostoja ja tarvittaessa käynnistää debuggerin tehdäkseen kehittäjille hyödyllisiä virheraportteja (lyhyesti: ihmisille, jotka tietävät mitä tekevät ilman apua!). Siksi monet keskeneräiset ominaisuudet on poistettu käytöstä. Ota nämä ominaisuudet käyttöön siirtymällä **Engineering-tilaan**: luo tiedosto nimeltä `engineering_mode` hakemistoon /AAPS/extra. Engineering-tilan käyttöönotto voi rikkoa loopin kokonaan.

Dev-haara on kuitenkin hyvä paikka nähdä, mitä ominaisuuksia testataan, auttaa korjaamaan virheitä ja antaa palautetta siitä, miten uudet ominaisuudet toimivat käytännössä. Usein dev-haaraa testataan vanhalla puhelimella ja pumpulla, kunnes ollaan varmoja, että se on vakaa – kaikki käyttö on omalla vastuullasi. Kun testaat uusia ominaisuuksia, muista, että olet itse valinnut testata vielä kehitteillä olevaa ominaisuutta. Tee se omalla vastuullasi ja huolellisesti, jotta pysyt turvassa.

Jos löydät virheen tai epäilet, että jokin meni pieleen dev-haaraa käyttäessäsi, tarkista [issues-välilehdeltä](https://github.com/nightscout/AndroidAPS/issues), onko joku muu jo löytänyt sen, ja jos ei, lisää se itse. Mitä enemmän tietoa voit jakaa, sen parempi (muista, että sinun on ehkä jaettava myös [lokitiedostosi](../GettingHelp/AccessingLogFiles.md)). Uusista ominaisuuksista voi keskustella myös [Discordissa](https://discord.gg/4fQUWHZ4Mw).

Dev-versiolla on viimeinen käyttöpäivä. Tämä tuntuu hankalalta, jos versio toimii hyvin, mutta sillä on tarkoituksensa. Kun liikkeellä on vain yksi dev-versio, ihmisten raportoimia virheitä on helpompi seurata. Kehittäjät eivät halua tilannetta, jossa käytössä on kolme dev-versiota, joista virheet on korjattu joistakin mutta ei kaikista, ja ihmiset raportoivat yhä jo korjattuja virheitä.

(branch-ci-test)=

## Tietyn haaran testaaminen (branch-ci)

Testihaaran rakentamiseksi valitse branch-ci, jolla voit valita tietyn haaran APK:n luomista varten. Voit käyttää tätä tapaa, kun haluat testata dev-haaraa.

![aaps_ci_branch_ci1](../images/Building-the-App/CI/aaps_ci_branch_ci1.png)

![aaps_ci_branch_ci2](../images/Building-the-App/CI/aaps_ci_branch_ci2.png)

(github-pr-test)=

## Pull requestin muutosten testaaminen (GitHub CI actions deploy)

Saatavilla versiosta 3.3.2.1.dev alkaen

- Sopii testaajille tai testauksessa auttaville.

```{eval-rst}
.. raw:: html

    <!--crowdin: exclude-->
    <div align="center" style="max-width: 360px; margin: auto; margin-bottom: 2em;">
      <div style="position: relative; width: 100%; aspect-ratio: 9/16;">
        <iframe
          src="https://geo.dailymotion.com/player/x9rdx1q.html?video=x9rdx1q&loop=true&mute=true"
          loading="lazy"
          style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"
          frameborder="0"
          allowfullscreen>
        </iframe>
      </div>
    </div>
```

![aaps_ci_pr_ci](../images/Building-the-App/CI/aaps_ci_pr_ci.png)

- Target repository: repositorio, jossa PR on, muodossa owner/repo. Jätä oletusarvoksi **nightscout/AndroidAPS**, ellei sinua ole neuvottu käyttämään toista repositoriota (vain kehittäjien pitäisi tehdä näin).

- PR number: Kirjoita sen pull requestin (PR) numero, jota haluat testata.

- PR reference types: Vaihtoehtoja on kaksi:
    
    - head:
    - Hakee varsinaisen sisällön PR:n tekijän haarasta (eli alkuperäisen commit-historian ilman yhdistämistoimintoja).
    - Tämä vastaa PR-haaran alkuperäistä tilaa, ikään kuin se haettaisiin suoraan forkista tai feature-haarasta.
    
    - merge:
    
    - Hakee tuloksen GitHubin valmiiksi simuloimasta PR:n yhdistämisestä (merge) kohdehaaraan (esim. dev).
    - Tämä on GitHubin automaattisesti luoma virtuaalinen merge-commit.
    - Tämä commit on olemassa vain, jos PR:ssä ei ole ristiriitoja ja sen voi yhdistää.
    
    - variant:
    
    - Katso [variantti](#browserbuild-variant)