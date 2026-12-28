# Dokumentaation muokkaaminen

**Tämä kuvaus koskee vain englanninkielisen dokumentaation muokkaamista. Kaikki uudet tiedot on lisättävä ensin englanniksi. Jos haluat kääntää muille kielille (kiitos!), käytä [Crowdinia](https://crowdin.com/project/androidapsdocs).**

Vinkkejä tekstin muotoiluun (otsikot, lihavointi...) ja linkkien lisäämiseen löydät tämän sivun [”Koodin syntaksi”](#edit-the-docs-code-syntax) -osiosta.

## Yleistä

Jos sinulla on kysyttävää, palautetta tai uusia ideoita, voit ottaa yhteyttä dokumentaatiotiimiin [Discordissa](https://discord.gg/4fQUWHZ4Mw).

Jossain vaiheessa sinua pyydetään ehkä tekemään pull request (PR). Sillä dokumentaatioon tekemäsi muutokset päätyvät AAPS:n verkkosivuille, jotka on tallennettu GitHubiin. PR:n tekeminen ei ole kovin vaikeaa, ja se on erinomainen tapa osallistua. Luet tätä dokumentaatiota juuri nyt, koska kaltaisesi ihmiset ovat tehneet PR:iä. Älä pelkää tekeväsi virhettä tai muokkaavasi vääriä dokumentteja. Muutoksesi tarkistetaan, ennen kuin ne yhdistetään AAPS:n ”viralliseen” dokumentaatiorepositorioon. Et voi vahingossa sotkea alkuperäisiä tiedostoja. Yleinen prosessi on seuraava:

- Tee muokkauksia ja parannuksia koodiin tai dokumentaatioon muokkaamalla olemassa olevaa sisältöä.
- Tarkista vielä, että muokkauksesi näyttävät hyviltä.
- Kirjoita muutamalla sanalla, mitä muutit, jotta muut ymmärtävät muokkaukset.
- Luo pull request, jolla pyydät ylläpitäjiä ottamaan muutoksesi käyttöön.
- He tarkistavat muutokset ja joko (1) yhdistävät (merge) muutoksesi, (2) kommentoivat muutoksiasi sinulle tai (3) aloittavat muutoksistasi uuden dokumentin.

(Sivuhuomautus: jos opit parhaiten katsomalla, [tässä](https://youtu.be/4b6tsL0_kzg) on YouTube-video, joka näyttää PR-työnkulun.)

Esimerkissämme muokkaamme AndroidAPSdocs-repositoriota. Tämän voi tehdä millä tahansa Windows-tietokoneella, Macilla jne. (millä tahansa tietokoneella, jossa on internetyhteys).

1. Mene osoitteeseen <https://github.com/openaps/AndroidAPSdocs> ja napsauta oikeassa yläkulmassa Fork, jolloin saat oman kopion repositoriosta.

![Repositorion forkkaaminen](../images/docs_pr_fork_repository.png)

2. Siirry millä tahansa sivulla siihen sivuun, jota haluat muokata. Voit napsauttaa oikeassa yläkulmassa olevaa ”Edit in GitHub” -linkkiä. Tämä on mahdollista vain englanninkielisillä sivuilla. 

![Sivun muokkaaminen](../images/docs_pr_edit_on_github.png)

Tai napsauta kynäkuvaketta, joka näkyy muokattavan sivun sisällön yläpalkissa. Sinun on oltava jo kirjautuneena GitHub-tilillesi (jos sinulla ei ole tiliä, sen luominen on helppoa).

![RTD io](../images/docs_pr_pencil_icon.png)

3. Kumpi tahansa vaiheen 2 vaihtoehdoista luo SINUN repositorioosi uuden haaran, johon muokkauksesi tallentuvat. Tee muokkaukset tiedostoon.

Käytämme dokumentaation sivuilla Markdownia. Tiedostojen pääte on ”.md”. Markdown-määrittely ei ole vakiintunut, ja käytämme tällä hetkellä Markdown-tiedostoillemme myst_parseria. Käytä oikeaa syntaksia [alla kuvatulla tavalla](#edit-the-docs-code-syntax).

![Muokkaushaara](../images/docs_pr_edit_file.png)

4. Olet työskennellyt ”<>Edit file” -välilehdellä. Valitse ”Preview changes” -välilehti ja tarkista, että kaikki muutoksesi näyttävät siltä kuin tarkoitit (tarkista kirjoitusvirheet). Jos huomaat jotain parannettavaa, palaa muokkausvälilehdelle ja tee lisää parannuksia. 

![esikatselutila](../images/docs_pr_preview_changes.png)

5. Kun olet valmis, vieritä sivun alalaitaan. Kirjoita kommenttisi alalaidan ruudussa olevaan tekstikenttään, jossa lukee ”Add an optional extended description...”. Oletusotsikossa on tiedoston nimi. Kirjoita mukaan lause, joka kertoo muutoksen **syyn**. Kun kerrot syyn, tarkistajat ymmärtävät, mitä yrität PR:llä saavuttaa.

![commit-kommentit](../images/docs_pr_commit_description.png)

6. Napsauta vihreää ”Propose file changes” tai ”Commit changes” -painiketta. Napsauta avautuvalla sivulla ”Create Pull Request” ja napsauta seuraavalla sivulla uudelleen ”Create Pull Request”.

![pull requestin luominen](../images/docs_pr_create_pull_request.png)

7. Pull request (PR) on nyt avattu. GitHub antaa PR:lle numeron, joka näkyy otsikon jälkeen risuaidan (#) perässä. Palaa tälle sivulle katsomaan palautetta (tai jos saat GitHubin ilmoitukset sähköpostiin, saat sähköpostin kaikesta PR:ään liittyvästä toiminnasta). Muokkaus on nyt PR-listalla. Tiimi tarkistaa sen ja antaa ehkä palautetta, ennen kuin se lisätään AAPS:n pääasialliseen dokumentaatioon! Jos haluat seurata PR:n etenemistä, voit napsauttaa GitHub-tilisi oikeassa yläkulmassa olevaa kellokuvaketta ja nähdä kaikki PR:si.

![PR:n seuranta](../images/docs_pr_tracking.png)

PS: Forkkisi ja haarasi jäävät edelleen omalle GitHub-tilillesi. Kun saat ilmoituksen, että PR:si on yhdistetty (merged), voit poistaa haarasi, jos et enää tarvitse sitä (vaiheen 7 ilmoitusalueella on linkki haaran poistamiseen, kun se on suljettu tai yhdistetty). Kun teet tulevia muokkauksia tällä tavalla, ne alkavat aina AndroidAPSdocs-repositorioiden ajantasaisesta versiosta. Jos aloitat PR:n jollakin muulla tavalla (esim. muokkaat forkatun repositoriosi master-haarasta lähtien), sinun on ensin varmistettava, että repositoriosi on ajan tasalla: tee ”compare” ja yhdistä kaikki päivitykset, jotka on tehty forkkisi edellisen päivityksen jälkeen. Ihmiset unohtavat usein päivittää repositorionsa, joten suosittelemme yllä kuvattua PR-tapaa, kunnes ”compare”-toiminto on sinulle tuttu.

(edit-the-docs-code-syntax)=

## Koodin syntaksi

Käytämme dokumentaation sivuilla Markdownia. Tiedostojen pääte on ”.md”.

Markdown on hyvin yksinkertainen tekstin muotoilukieli, joka erottaa tekstin sisällön sen muotoilusta.

Kirjoittaja esimerkiksi vain merkitsee otsikon tason 1 otsikoksi, ja Markdown-käsittelijä tuottaa käsittelyn aikana tarvittavan HTML-koodin otsikon näyttämiseksi HTML-muodossa.

Ajatuksena on, että

- kirjoittaja voi keskittyä ensin tekstiin eikä muotoiluun,
- Markdown-teksti on siirrettävissä eri Markdown-työkalujen välillä, toisin kuin esim. suljettujen työkalujen, kuten Microsoft Wordin, teksti, ja
- yhdestä Markdown-tiedostosta voi tuottaa useita tulostemuotoja.

Markdown ei ole täysin vakiintunut standardi, ja pyrimme pysymään mahdollisimman lähellä standardia, jotta

- pysymme joustavina ja voimme vaihtaa Markdown-työkaluja tarpeen mukaan tai kun Markdown-työkalujen ja Markdown-SaaS-palveluiden kehitys sitä vaatii ja
- voimme käyttää käännöspalveluita englanninkielisen tekstin kääntämiseen kohdekielelle, kuten ranskaksi tai saksaksi. Ne osaavat käsitellä Markdownia mutta eivät monimutkaisia muotoilukoodeja, koska ne eivät pysty erottamaan sisältöä ulkoasusta, mikä voi olla kohtalokasta.

### Otsikot

- Otsikko 1: `# headline`
- Otsikko 2: `## headline`
- Otsikko 3: `### headline`
- Otsikko 4: `#### headline`

Vältämme tätä syvempiä otsikkotasoja.

### Tekstin muotoilu

- **lihavointi**: `**text**`
- *kursiivi*: `*text*`
- ***lihavoitu kursiivi***: `***text***`

### Numeroitu lista

    1. ensimmäinen
    1. toinen
    1. kolmas
    

1. ensimmäinen
2. toinen
3. kolmas

### Numeroimaton lista

    - yksi kohta
    - toinen kohta
    - ja vielä yksi kohta
    

- yksi kohta
- toinen kohta
- ja vielä yksi kohta

### Monitasoinen lista

Voit lisätä listoja listojen sisään sisentämällä seuraavan tason 4 välilyöntiä edellistä tasoa enemmän oikealle.

    1. ensimmäinen
    1. toinen
    1. kolmas
      1. yksi kohta
      1. toinen kohta
      1. ja vielä yksi kohta
    1. neljäs
    1. viides
    1. kuudes
    

1. ensimmäinen
2. toinen
3. kolmas 
    1. yksi kohta
    2. toinen kohta
    3. ja vielä yksi kohta
4. neljäs
5. viides
6. kuudes

### Kuvat

Kuvat lisätään tällä Markdown-syntaksilla.

- kuvat: `![alt text](../images/file.png)`

Kuvan tyypin on oltava PNG tai JPEG.

Kuvien nimien on noudatettava yhtä seuraavista nimeämissäännöistä. Esimerkissä käytän päätettä png. Jos käytät JPEG-muotoa, käytä päätteenä jpeg.

- `filename-image-xx.png`, jossa xx on yksilöllinen kaksinumeroinen numero tämän tiedoston kuville.
- `filename-image-xx.png`, jossa xx on md-tiedoston kirjoittajan valitsema kuvaava nimi.

Kuvat ovat englanninkielisen version images-kansiossa, ja Crowdin siirtää ne automaattisesti muihin kieliin. Sinun ei tarvitse tehdä tälle mitään!

Emme käännä kuvia tällä hetkellä: kuvissa on oltava **mahdollisimman vähän tekstiä**, jotta ne ovat saavutettavia myös muille kuin englanninkielisille lukijoille.

(make-a-PR-image-size)=

Käytä kohtuullista kuvakokoa: kuvien on oltava luettavia tietokoneella, tabletilla ja puhelimella.

- Verkkosivuista otettujen kuvakaappausten leveys saa olla enintään **1050 pikseliä**.
- Prosessikaavioiden leveys saa olla enintään **1050 pikseliä**.
- Sovelluksesta otettujen kuvakaappausten leveys saa olla enintään **500 pikseliä**. Älä sijoita niitä vierekkäin, jos se ei ole tarpeen.
- Kellosta (**Wear OS**) otettujen kuvakaappausten leveys saa olla enintään **360 pikseliä**. Älä koskaan suurenna pienempää kuvakaappausta.

### Linkit

#### Ulkoiset linkit

Ulkoiset linkit ovat linkkejä ulkopuolisille verkkosivustoille.

- ulkoinen linkki: `[alt text](www.url.tld)`

#### Sisäiset linkit md-tiedoston alkuun

Sisäiset linkit sivuille ovat linkkejä omalla palvelimellamme olevan md-tiedoston alkuun.

- sisäinen linkki .md-sivulle: `[alt text](../folder/file.md)`

#### Sisäiset linkit nimettyihin viittauksiin

Sisäiset linkit nimettyihin viittauksiin ovat linkkejä mihin tahansa kohtaan omalla palvelimellamme olevassa md-tiedostossa, johon on asetettu viittaus.

Lisää nimetty viittaus siihen kohtaan kohde-md-tiedostossa, johon haluat siirtyä.

`(name-of-my-md-file-this-is-my-fancy-named-reference)=`

Nimetyn viittauksen on oltava yksilöllinen kaikissa AndroidAPSDocsin md-tiedostoissa, ei vain siinä md-tiedostossa, jossa se on!

Siksi on hyvä aloittaa tiedoston nimellä ja lisätä sen perään valitsemasi viittauksen nimi.

Käytä vain pieniä kirjaimia ja erottele sanat yhdysmerkillä.

Jätä nimetyn viittauksen jälkeen tyhjä rivi. Ilman sitä Crowdin voi yhdistää viittauksen seuraavaan riviin, eikä linkki silloin toimi käännetyillä sivuilla. Jos tarvitset samaan kohtaan kaksi viittausta, jätä myös niiden väliin tyhjä rivi.

Linkitä sitten tähän viittaukseen kirjoittamassasi tekstissä seuraavanlaisella linkillä.

- Sisäiset linkit nimettyihin viittauksiin: `[alt text](name-of-my-md-file-this-is-my-fancy-named-reference)`

### Huomautukset, varoitukset ja kutistettavat huomautukset

Voit lisätä dokumentaatioon huomautus- ja varoitusruutuja.

Lisäksi voit lisätä kutistettavia huomautuksia yksityiskohtaisia tietoja varten, jotta yksityiskohdista kiinnostumattomat käyttäjät eivät lannistu tekstin lukemisesta. Käytä niitä harkiten, sillä dokumentaation on oltava mahdollisimman helppolukuinen.

#### Huomautukset

Kirjoita huomautus näin:

    ```{note}
    **Huomautuksen otsikko**
    
    Tämä on huomautus.
    ```
    

Se näyttää tältä:

```{note}
**Huomautuksen otsikko**

Tämä on huomautus.
```

#### Varoitukset

Kirjoita varoitus näin:

    ```{warning}
    **Varoituksen otsikko**
    
    Tämä on varoitus.
    ```
    

Se näyttää tältä:

```{warning}
**Varoituksen otsikko**

Tämä on varoitus.
```

Voit käyttää myös merkintöjä `{tip}`, `{important}` ja `{danger}`.

Kirjoita otsikko lihavoituna ruudun sisälle ensimmäiselle riville, ei sille riville, jolla gravis-merkit (backticks) ovat. Joillakin vanhemmilla sivuilla Crowdin rikkoo ruudun, jonka otsikko on gravis-merkkien (backticks) vieressä, ja käännetyn sivun asettelu menee silloin rikki.

#### Kutistettavat huomautukset

Kirjoita kutistettava huomautus näin:

    ```{admonition} lisätietoa kiinnostuneille lukijoille
    :class: dropdown
    
    Tämä huomautus on kutistettu,
    eli voit lisätä tähän pidempää sisältöä
    ilman, että se vie liikaa tilaa sivulla.
    ```
    

Älä käytä kutistettavaa huomautusta vanhemmalla sivulla tarkistamatta käännettyä sivua jälkikäteen.

## Taulukot

Vältä taulukoita, joissa on pitkiä tekstejä: niiden sisältöä on vaikea muotoilla Markdownissa, ne eivät yleensä mahdu puhelimen näytön leveyteen, ja ne eivät todennäköisesti näy samalla tavalla käännöksen jälkeen.

## Tyyliopas

### Sisältö

1. Vinkkejä englanninkieliseen kirjoittamiseen

2. AAPS-kohtaisia kirjoitusohjeita

3. Hyödyllisiä lähteitä

### ![Kuva](../images/styleguide01.png) 1\. Vinkkejä englanninkieliseen kirjoittamiseen

#### Käytä lukijalle sopivaa kieltä

Käytä mahdollisimman selkeää englantia (plain English). Se auttaa lukijoita, joiden äidinkieli ei ole englanti, ja helpottaa myös AAPS-dokumenttien kääntämistä muille kielille. Kirjoita keskustelevasti, ikään kuin istuisit pöydän toisella puolella sitä ihmistä vastapäätä, jolle kirjoitat. Muista: useimmilla AAPS:n käyttäjillä ei ole ohjelmointitaustaa. Diabetekseen liittyy myös paljon ammattikieltä ja lyhenteitä. Muista, että jotkut ovat ehkä saaneet diagnoosin vasta äskettäin, heillä ei ehkä ole yhtä paljon kokemusta diabeteksesta kuin sinulla tai he ovat saaneet erilaisen diabetesopetuksen. Jos käytät lyhennettä, kirjoita se ensimmäisellä kerralla kokonaan ja lisää lyhenne heti perään sulkuihin, esimerkiksi ”super micro bolus (SMB)”. Lisää myös linkki sanastoon. Myös lukijalle mahdollisesti vieraat tekniset termit voi lisätä sulkuihin.

Sen sijaan, että kirjoitat: *“What causes high postprandial BG peaks in closed loop?”*

Kirjoita: *“What causes a high BG peak **after lunch** (postprandial) in closed loop?”*

##### Käytä selkeitä sanoja, jotka kaikki ymmärtävät

Täältä löydät aakkosellisen luettelon vaihtoehtoisista sanoista, joilla tekstistäsi tulee helpommin ymmärrettävää:

<https://www.plainenglish.co.uk/the-a-z-of-alternative-words.html>

#### Yksityisyys ja lisenssit:

Varsinkin kun tallennat videoita tai kuvakaappauksia, varmista, ettet paljasta yksityisiä tietojasi (API-avain, salasanat). Varmista, ettei YouTube-sisältö ole julkisesti listattu ja että sen katsomiseen tarvitaan linkki dokumentaatiosta. Älä kiinnitä huomiota tekijänoikeuksia loukkaaviin materiaaleihin (BYODA jne.).

#### Pidä virkkeet lyhyinä, mene suoraan asiaan

- Selkeässä tekstissä virkkeiden keskipituus on 15–20 sanaa.

- Tämä ei tarkoita, että jokaisen virkkeen pitäisi olla yhtä pitkä. Kirjoita napakasti. Vaihtele tekstiäsi yhdistelemällä lyhyitä virkkeitä (kuten edellinen) pidempiin (kuten tämä).

- Pysy virkkeessä yhdessä pääajatuksessa ja ehkä yhdessä siihen liittyvässä asiassa.

- Saatat silti kirjoittaa joskus pitkän virkkeen, varsinkin kun yrität selittää monimutkaista asiaa. Useimmat pitkät virkkeet voi kuitenkin jakaa jollakin tavalla.

- Poista heikot sanat: ”you can”, ”there is/are/were”, ”in order to”.

- Sijoita avainsanat otsikoiden, virkkeiden ja kappaleiden alkuun.

- Havainnollista! Lisää aina kun mahdollista lyhyt kaavio, kuvakaappaus tai video.

#### Älä pelkää antaa ohjeita

Käskymuoto on nopein tapa antaa ohjeita, mutta kirjoittajat pelkäävät joskus käskeä ja kirjoittavat ”sinun pitäisi tehdä tämä” pelkän ”tee tämä” sijaan. Ehkä pelätään, että käskyt kuulostavat liian tylyiltä. Tämän voi usein ratkaista lisäämällä alkuun sanan ”please”. Jos jokin on kuitenkin pakko tehdä, ”please”-sanaa ei kannata käyttää, koska se antaa lukijalle mahdollisuuden kieltäytyä.

Sen sijaan, että kirjoitat: *“You should just think of it as a complete statement.”*

Kirjoita: *“Think of it as a complete statement.”*

#### Käytä useimmiten aktiivia passiivin sijaan

Esimerkki **aktiivista**:

- *“The pump (subject) delivers (verb) the insulin (object).”*

”delivers” on tässä aktiivimuoto. Virke kertoo ensin, mikä annostelee, ja vasta sitten, mitä annostellaan.

Esimerkki **passiivista**:

- *“The insulin (subject) is delivered (verb) by the pump (object).”*

*”delivered”* on tässä passiivimuoto. Subjekti ja objekti ovat vaihtaneet paikkaa aktiivivirkkeeseen verrattuna. Virkettä on täytynyt pidentää lisäämällä sanat ”is” ja ”by the”. Harkitse myös virkkeen aloittamista aktiiviverbillä.

Sen sijaan, että kirjoitat: *“You can connect your pump with the phone through the AAPS pump menu, and there are a number of pumps available for you to connect with.”*

Kirjoita: *“Connect your desired pump to the phone through the AAPS pump menu.”*

Passiivi voi aiheuttaa ongelmia:

- Se voi olla hämmentävä.

- Se tekee tekstistä usein pitkäveteisempää.

- Se tekee tekstistä vähemmän eloisaa.

##### Passiivin hyvät käyttötavat

Joskus passiivin käyttö voi olla perusteltua.

- Kun haluat kuulostaa vähemmän tylyltä – 'this bill has not been paid' (passiivi) on pehmeämpi kuin 'you have not paid this bill' (aktiivi).

- Kun et halua syyttää ketään – 'a mistake was made' (passiivi) mieluummin kuin 'You made a mistake' (aktiivi).

- Kun et tiedä, kuka tai mikä tekijä on – 'the England team has been picked'.

- Kun se yksinkertaisesti kuulostaa paremmalta.

#### Vältä nominalisaatioita

Nominalisaatio on jonkin muun kuin fyysisen esineen nimi, esimerkiksi prosessin, tekniikan tai tunteen. Nominalisaatiot muodostetaan verbeistä.

Esimerkiksi:

| Verbi     | Nominalisaatio |
| --------- | -------------- |
| complete  | completion     |
| introduce | introduction   |
| provide   | provision      |
| fail      | failure        |

Niitä käytetään usein **niiden verbien sijaan**, joista ne on muodostettu, mutta ne voivat saada tekstin kuulostamaan siltä, ettei mitään oikeastaan tapahdu. Liian monta nominalisaatiota tekee tekstistä hyvin tylsää ja raskaslukuista.

Sen sijaan, että kirjoitat: *“The implementation of the method has been done by a team.”*

Kirjoita: *“A team has implemented the method.”*

#### Käytä listoja, kun se sopii

Listat sopivat erinomaisesti tiedon jäsentämiseen. Listoja on kahta päätyyppiä:

- Yhtenäinen virke, jonka alussa, keskellä tai lopussa on poimittu useita lueteltuja kohtia.

- Erilliset luettelomerkein merkityt kohdat, joita edeltää johdantolause.

Yllä olevassa luettelossa jokainen kohta on kokonainen virke, joten jokainen alkaa isolla kirjaimella ja päättyy pisteeseen. Käytä luettelomerkkejä numeroiden tai kirjainten sijaan, koska ne kiinnittävät huomion jokaiseen kohtaan antamatta ylimääräistä omaksuttavaa tietoa.

#### Myyttien murtaminen

- Voit aloittaa virkkeen sanoilla **and, but, because, so tai however**.

- Voit jakaa infinitiivin (split infinitive). Voit siis sanoa **”to boldly go”**.

- Voit lopettaa virkkeen prepositioon. Itse asiassa se on jotain, mitä meidän pitäisi puolustaa: **we should stand up for**.

- Ja **sinä** voit käyttää samaa **sanaa** kahdesti virkkeessä, jos **sinä** et löydä parempaa **sanaa**.

#### Kirjoitustyylin valitseminen tarkoituksen mukaan

Jotta dokumentaatio pysyy selkeänä ja lyhyenä, kirjoitamme sen eri osiot eri tyyleillä.

Johdanto-, tausta- ja tiedon syventämisosioissa käytetään ”selittävää” tyyliä.

AAPS:n rakentamista ja määrittämistä käsittelevissä osioissa sekä joissakin vianmääritysosioissa käytetään ”how-to-ohjeen” tyyliä (mahdollisimman vähän selityksiä).

Opetusohjelma (tutorial) auttaa oppijaa saavuttamaan perustaidot. Käyttäjä **oppii tekemällä**.

![Kuva](../images/styleguide02.png)

##### ![Kuva](../images/styleguide03.png) Opetusohjelmat (esim. lapsen opettaminen vatkaamaan munanvalkuaisia)

- kertoja puhuu suoraan lukijalle: Tässä opetusohjelmassa **sinä** (me)-muotoa voi joissakin harvoissa tapauksissa käyttää välittämään ”olemme tässä yhdessä” -ajattelutapaa

- Futuuri -> näyttää lopullisen tavoitteen

- Käskymuoto -> tehtävien tekemiseen -> Konkreettiset vaiheet – vältä abstrakteja käsitteitä

- Mennyt aikamuoto -> näyttää suoritetut tehtävät -> Nopeat ja heti näkyvät tulokset

- Mahdollisimman vähän selityksiä -> vain se, mikä on välttämätöntä tehtävän suorittamiseksi – **mitä ja miksi**

- Jätä vaihtoehdot pois…. Ei epäselvyyksiä

- Siirtymät vaiheiden välillä: päätä vaihe virkkeeseen, joka johtaa loogisesti seuraavaan vaiheeseen. Esimerkki: *Olet nyt asentanut Let’s Encrypt -asiakasohjelman, mutta ennen varmenteiden hankkimista sinun on varmistettava, että kaikki tarvittavat portit ovat auki. Tätä varten päivität palomuuriasetuksesi seuraavassa vaiheessa.*

- **Opetusohjelman** otsikko (tason 1 otsikko)

- Johdanto (ei otsikkoa)

- Edellytykset (tason 2 otsikko)

- Vaiheet:

- Vaihe 1 — Ensimmäisen asian tekeminen (tason 2 otsikko)

- Vaihe 2 — Seuraavan asian tekeminen (tason 2 otsikko)

- Vaihe n — Viimeisen asian tekeminen (tason 2 otsikko)

- Yhteenveto (tason 2 otsikko)
    
    - **Opetusohjelmien kieli**
        
        *Tässä opetusohjelmassa sinä…*
        
        Kuvaa, mitä oppija saa aikaan (huom. – ei: ”opit…”).
        
        *Tee ensin x. Tee nyt y. Nyt kun olet tehnyt y:n, tee z.*
        
        Ei tilaa epäselvyydelle tai epäilylle.
        
        *x on aina tehtävä ennen y:tä, koska… (katso lisätietoja selityksestä).*
        
        Selitä toiminnot mahdollisimman lyhyesti ja mahdollisimman yksinkertaisella kielellä. Linkitä tarkempaan selitykseen.
        
        *Tulosteen pitäisi näyttää suunnilleen tältä…*
        
        Kerro oppijalle selvästi, mitä odottaa.
        
        *Huomaa, että… Muista, että…*
        
        Anna oppijalle runsaasti vihjeitä, joiden avulla hän voi varmistaa olevansa oikealla tiellä ja suunnistaa.
        
        *Olet rakentanut turvallisen, kolmikerroksisen hylomorfisen staasimoottorin…*
        
        Kuvaa (ja ihaile maltillisesti), mitä oppija on saanut aikaan (huom. – ei: ”olet oppinut…”)

##### ![Kuva](../images/styleguide05.png) How-to-ohjeet (esim. resepti)

How-to-ohjeen tarkoitus on auttaa jo osaavaa käyttäjää tekemään tietty tehtävä oikein.

- MITEN

- kertoja puhuu suoraan lukijalle: Tässä ohjeessa **sinä**

- Futuuri -> näyttää lopullisen tavoitteen

- Ehdollinen käskymuoto -> saadaksesi X:n tee y -> Konkreettiset vaiheet – vältä abstrakteja käsitteitä

- Mahdollisimman vähän selityksiä -> vain se, mikä on välttämätöntä tehtävän suorittamiseksi -> **mitä ja miksi**

- Jätä vaihtoehdot pois…. Ei epäselvyyksiä, mutta voit linkittää viite- tai selitysosioon

- **How-to**: otsikko (tason 1 otsikko)

- Johdantokappale

- Valinnaiset edellytykset (kappale tai tason 2 otsikko, jos niitä on enemmän kuin 1)

- Vaiheet:

- Vaihe 1 — Ensimmäisen asian tekeminen (tason 2 otsikko)

- Vaihe 2 — Seuraavan asian tekeminen (tason 2 otsikko)

- Vaihe n — Viimeisen asian tekeminen (tason 2 otsikko)

- Yhteenvetokappale
    
    - **How-to-ohjeiden kieli**
        
        *Tämä ohje näyttää, miten…*
        
        Kuvaa selvästi ongelma tai tehtävä, jonka ratkaisemisen ohje näyttää käyttäjälle.
        
        *Jos haluat x:n, tee y. Saavuttaaksesi w:n tee z.*
        
        Käytä ehdollisia käskyjä.
        
        *Katso kaikki vaihtoehdot x-viiteoppaasta.*
        
        Älä täytä käytännön how-to-ohjettasi kaikella, mitä käyttäjä voisi x:n kanssa tehdä.

##### ![Kuva](../images/styleguide07.png) Selitys (esim. tiede sen takana, miksi munanvalkuaiset jäykistyvät vatkattaessa)

Selitys selventää, syventää ja laajentaa lukijan ymmärrystä aiheesta.

- MIKSI

- Aloita sanalla **About**

- Anna taustatietoa ja linkitä KAIKKI asiaan liittyvät lähteet

- Käsittele vaihtoehtoja

- Älä anna ohjeita tai viitetietoja (linkitä niihin)

- Kerro, mitä ei tiedetä tai mikä on vielä muuttumassa jne…

- **About**-otsikko (tason 1 otsikko)

- Johdanto (ei otsikkoa)

- Valinnaiset edellytykset (tason 2 otsikko)

- Alaotsikko 1 (tason 2 otsikko)

- Yhteenveto (tason 2 otsikko)
    
    - **Selityksen kieli**
    
    *x johtuu siitä, että historiallisesti y…*
    
    Selitä.
    
    *W on parempi kuin z, koska…*
    
    Esitä arvioita ja jopa mielipiteitä, kun se sopii.
    
    *Järjestelmän y x vastaa järjestelmän z w:tä. Kuitenkin…*
    
    Anna lukijaa auttavaa taustatietoa.
    
    *Jotkut käyttäjät suosivat w:tä (koska z). Tämä voi olla hyvä tapa, mutta…*
    
    Punnitse vaihtoehtoja.
    
    *x toimii y:n kanssa näin:…*
    
    Paljasta koneiston sisäiset salaisuudet, jotta lukija ymmärtää, miksi jokin toimii niin kuin toimii.

### 2\. AAPS-kohtaisia kirjoitus- ja päivitysohjeita

#### Kirjoittaja ja editori

Ajattele AAPS-dokumentaation kirjoittamista tai päivittämistä kaksivaiheisena prosessina. Vaiheet voi tehdä sama ihminen eri aikoina tai useampi ihminen.

**Kirjoittaja (esim. sinä!)** kirjoittaa tai muokkaa dokumentaation osion tiiviillä ja keskustelevalla otteella ja antaa sen sitten editorille.

**Editori (esim. toinen AAPS:n käyttäjä tai pull requestin vastaanottaja)** tarkistaa, että tyyliopasta on noudatettu, ja muokkaa osiota selkeämmäksi ja saavutettavammaksi poistamalla mahdollisimman paljon sanoja (varsinkin opetusohjelma- ja how-to-osioista). Tekstin lukeminen ääneen voi auttaa.

#### Yleisiä AAPS-asioita

- Ilmoita glukoosiarvot joka kerta sekä mg/dL- että mmol/L-yksikköinä (huomioi tämä mahdollisuuksien mukaan myös kuvakaappauksissa).

- Käytä johdonmukaisesti nimeä ”AAPS” eikä ”Android APS”.

- Kerro selvästi, mille Android Studion tai AAPS:n versiolle kirjoitat tai mistä versiosta kuvakaappaukset on otettu.

### 3\. Hyödyllisiä lähteitä

<https://dev.readthedocs.io/en/latest/style-guide.html>

[Diátaxis (diataxis.fr)](https://diataxis.fr/)

[Technical Writer Style Guide Examples | Technical Writer HQ](https://technicalwriterhq.com/writing/technical-writing/technical-writer-style-guide/)

[DigitalOcean's Technical Writing Guidelines | DigitalOcean](https://www.digitalocean.com/community/tutorials/digitalocean-s-technical-writing-guidelines)

[Top 10 tips for Microsoft style and voice - Microsoft Style Guide | Microsoft Learn](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice?source=recommendations)

<https://www.plainenglish.co.uk/how-to-write-in-plain-english.html>

<https://developers.google.com/style>

<https://www.mongodb.com/docs/meta/style-guide/screenshots/screenshot-guidelines/>