# Sovelluksen ja dokumentaation kääntäminen

* Sovelluksen merkkijonoja varten mene osoitteeseen <https://crowdin.com/project/androidaps> ja kirjaudu sisään GitHub-tililläsi
* Dokumentaation käännöksiä varten mene osoitteeseen <https://crowdin.com/project/androidapsdocs> ja kirjaudu sisään GitHub-tililläsi

* Lähetä liittymispyyntö dokumentaatiotiimille. Napsauta halutun kielen lippua ja sitten seuraavan sivun oikeassa yläkulmassa olevaa ”Join”-painiketta. Kerro kieli, kerro hieman itsestäsi ja AAPS-kokemuksestasi ja haluatko kääntäjäksi vai oikolukijaksi (vain kokeneet kääntäjät ja edistyneet AAPS:n käyttäjät).

```{admonition} Hyväksymiseen kuluva aika :class: note

Hyväksyntä tehdään käsin. Olemme voittoa tavoittelematon organisaatio, joten emme lupaa palvelutasoa (SLA), mutta yleensä hyväksyntä tehdään alle 1 päivässä. Jos näin ei käy, ota yhteyttä dokumentaatiotiimiin Facebookissa tai Discordissa.

    <br />* Kun olemme hyväksyneet sinut, napsauta lippua
       ![Kun olemme hyväksyneet sinut, napsauta lippua](../images/translation_flags.png)
    
    ## Sovelluksen kääntäminen
    
    (translations-translate-strings-for-AAPS-app)=
    ### AAPS-sovelluksen merkkijonojen kääntäminen
    
    * Jos sinulla ei ole toivetta käännettävistä merkkijonoista, aloita valitsemalla ”Translate All” -painike. Se näyttää merkkijonot, jotka on vielä käännettävä.
    
       ![Napsauta Translate All](../images/translations-click-translate-all.png)
    
    * Jos haluat kääntää yksittäisen tiedoston, etsi tiedosto hakuikkunasta tai puurakenteesta ja aloita kyseisen tiedoston merkkijonojen kääntäminen napsauttamalla tiedoston nimeä.
    
       ![Napsauta strings.xml](../images/translations-click-strings.png)
    
    * Käännä vasemmalla puolella olevat lauseet kirjoittamalla uusi käännös tai käytä ehdotusta ja muokkaa sitä
    
       ![Sovelluksen kääntäminen](../images/translations-translate.png)
    
    
    ### AAPS-sovelluksen merkkijonojen oikoluku
    
    * Oikolukijat aloittavat valitsemalla kielen aloitusnäytössä ”Proofread”.
    
       ![Sovelluksen oikolukutila](../images/translations-proofreading-mode.png)
    
    
      ja hyväksyvät käännetyt tekstit
    
       ![tekstin hyväksyminen](../images/translations-proofreading.png)
    
    Kun oikolukija hyväksyy käännöksen, se tulee mukaan AAPS:n seuraavaan versioon.
    
    (translations-translation-of-the-documentation)=
    ## Dokumentaation kääntäminen
    
    * Napsauta sen dokumentaatiosivun nimeä, jonka haluat kääntää
    
    ![Napsauta dokumentaatiosivua](../images/translation_WikiPage.png)
    
    
    * Käännä lause kerrallaan
    
        1. Keltainen teksti on teksti, jonka parissa työskentelet juuri nyt.
    
        1. Vihreä teksti on jo käännetty. Sitä ei tarvitse kääntää uudelleen.
    
        1. Punainen teksti on jäljellä oleva teksti, joka on vielä käännettävä.
    
        1. Tämä on lähdeteksti, jonka parissa työskentelet juuri nyt
    
        1. Tämä on käännös, jota olet tekemässä. Voit kopioida tekstin yläpuolelta tai valita jonkin alla olevista ehdotuksista.
    
        1. Nämä ovat käännösehdotuksia. Näet erityisesti, kuinka hyvin Crowdin arvioi ehdotuksen sopivan, tai onko teksti käännetty jo aiemmin ja palannut vain siksi, että sitä siirrettiin eikä muutettu.
        1. Tallenna käännösehdotus painamalla ”Save”-painiketta. Sen jälkeen käännös siirtyy oikolukijalle lopullista tarkistusta varten.
    
    ![Dokumentaation kääntäminen](../images/translation_WikiTranslate.png)
    
    * Käännetty sivu julkaistaan dokumentaatiossa vasta, kun
    
        1. käännös on oikoluettu
    
        1. Crowdinin ja GitHubin välinen synkronointi (kerran tunnissa) on valmis ja on luonut PR:n GitHubiin.
    
        1. GitHubin PR on hyväksytty.
    
    Yleensä tähän kuluu 1–3 päivää, mutta lomien aikana se voi kestää hieman kauemmin.
    
    ### Linkkien kääntäminen
    
    ```{admonition} Linkkejä ei enää käännetä
    :class: note
    
    Linkkejä ei enää käännetä. Aiemmin tässä oli oma aiheensa, mutta sitä ei enää tarvita: siirryttäessä Markdowniin ja myst_parseriin luomme englanninkieliseen tekstiin nimenomaiset tunnisteet (labels), ja ne siirtyvät automaattisesti muihin kieliin.
    
    

Käännät tekstiä, joka esittää linkkiä. Varo **poistamasta** linkkiä, jota merkitään tagiparilla `<0></0>` (tai muilla numeroilla, jos kappaleessa on useampia linkkejä).

Oikolukijoiden tehtävä on tarkistaa tämä erityisen huolellisesti!

### Oikoluku

* Oikolukijoiden on vaihdettava oikolukutilaan (Proofreading)
    
    ![Dokumentaation oikolukutila](../images/translation_WikiProofreadingmode.png)
    
    ja hyväksyttävä käännetyt tekstit
    
    ![tekstin hyväksyminen](../images/translations-proofreading.png)

* Kun oikolukija hyväksyy käännöksen, se tulee mukaan seuraavaan dokumentaation rakentamiseen. Dokumentaatiota ei rakenneta kiinteän aikataulun mukaan vaan tarpeen mukaan, yleensä noin kerran viikossa lomia lukuun ottamatta. Voit nopeuttaa prosessia kertomalla dokumentaatiotiimille uusista käännöksistä.