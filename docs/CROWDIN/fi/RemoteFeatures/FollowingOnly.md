(following-aaps-no-interaction-with-the-aaps-system)=
# Following only (no remote control)

[Etäohjaus](../RemoteFeatures/RemoteControl.md)-sivulla kuvattujen **AAPS**:n etäohjaus- _ja_ seurantamahdollisuuksien lisäksi yhteisö on kehittänyt useita sovelluksia ja laitteita, joilla voi pelkästään seurata lukuja (glukoosiarvoja ja muita tietoja) ilman vuorovaikutusta **AAPS**:n kanssa.

Hyvä yleiskatsaus **AAPS**:n monipuolisiin seurantavaihtoehtoihin löytyy [Nightscout follower](https://nightscout.github.io/nightscout/downloaders/#) -verkkosivulta.

```{contents} Table of contents
:depth: 1
:local: true
```

Yleisimmät **AAPS**:n kanssa käytetyt tavat kuvataan tarkemmin alla.

## Älypuhelinsovellukset

```{contents} These are some of the main “follower” apps used by **AAPS** users. All of these apps are “free”: 
:depth: 1
:local: true
```

### Dexcom Follow ([Android](https://play.google.com/store/apps/details?id=com.dexcom.follow.region2.mgdl) ja [iOS](https://apps.apple.com/fr/app/dexcom-follow-mg-dl-dxcm2/id1032203080))

![kuva](../images/remote_control_and_following/following_dexcom_follow.png)

* Dexcom Follow toimii monenlaisissa puhelimissa (sekä Android että iPhone). Dexcom Follow -sovellusta voi käyttää, vaikka et käyttäisi virallista Dexcom-sovellusta sensoritietojen vastaanottamiseen.

* Monet omaiset tuntevat Dexcom Follow -sovelluksen ja pitävät sen selkeää käyttöliittymää parempana kuin monimutkaisempia vaihtoehtoja.

* Dexcom Follow sopii hyvin opettajille, isovanhemmille ja muille, jotka tietävät diabeteksesta ja verensokeriarvoista hyvin vähän. Siinä on mukautettavat hälytykset (verensokeritaso, toistettava ääni jne.). Hälytykset voi tarvittaessa kytkeä kokonaan pois. Tästä on paljon hyötyä, jos sensori vielä asettuu ja antaa useita vääriä matalia arvoja.

#### Dexcom Follow -sovelluksen käyttöönotto: ohje

Jos käytät sensoritietojen vastaanottamiseen epävirallista Dexcom-sovellusta BYODA, voit ehkä lähettää kutsuja seuraajille suoraan BYODA-sovelluksesta.

Kolmannen osapuolen sovelluksista ei voi enää lähettää kutsusähköposteja Dexcom-seuraajille. xDripissä kutsupyyntö johtaa vain viestiin ”invite not sent”.

Sinun on asennettava virallinen Dexcom-sovellus, lähetettävä kutsu ja sen jälkeen poistettava virallinen sovellus.

Toimi näin:

1)  Asenna virallinen ”Dexcom”-sovellus _mihin tahansa_ älypuhelimeen (Android/iPhone). Se voi olla myös seuraajan puhelin, jos se on kätevämpää. 2)  Kirjaudu sisään Dexcom-käyttäjätunnuksellasi ja salasanallasi. Jos olet jo Dexcomin/Clarityn asiakas, nämä ovat samat tunnukset, joilla kirjaudut Dexcom Clarityyn. Jos sinulla ei ole Dexcom-tunnuksia, voit luoda uudet tunnukset tässä vaiheessa.   
3)  Pyyhkäise esittelynäyttöjen läpi. 4)  Syötä sensorin koodiksi ”no code” (ei koodia). 5)  Valitse kohdassa Transmitter SN (lähettimen sarjanumero) ”enter manually” (syötä käsin) ja syötä mikä tahansa kelvollinen lähettimen koodi. Käytä jotain vanhentuneen lähettimesi koodia, jos tiedät sellaisen, jotta se ei häiritse nykyisen lähettimesi toimintaa. Koodit noudattavat tiettyä numeroiden ja kirjainten muotoa ”NLNNNL”, ja vain tietyt yhdistelmät käyvät, joten helpointa on käyttää koodia, jonka tiedät jo kelvolliseksi. 6)  Kun sovellus yrittää löytää lähetintä ja sensoria, voit kutsua seuraajia: valitse sovelluksen vasemmasta yläkulmasta kolme pientä pistettä ja lisää uusi seuraaja. Voit käyttää tätä myös, jos joku seuraajistasi on vaihtanut puhelinta ja tarvitsee uuden kutsun: poista hänet seuraajaluettelosta ja lähetä uusi kutsusähköposti, jota hän voi käyttää uudessa puhelimessaan. 7)  Asenna seuraajan puhelimeen Dexcom Follow -sovellus App Storesta (iPhone) tai Playsta (Android). Ota Dexcom Follow -sovellus käyttöön. Sovellus pyytää sinua avaamaan sähköpostisi, josta löydät kutsun seuraajaksi.    
8)  Voit nyt poistaa virallisen Dexcom G6 -sovelluksen.

Dexcom Follow -sovellusta varten sensoritiedot viedään sitten **AAPS**-puhelimesta joko suoraan BYODA-sovelluksesta tai xDripistä sen mukaan, kumpaa sovellusta käytät.


### [Nightguard](https://apps.apple.com/fr/app/nightguard/id1116430352) (iOS)

![kuva](../images/remote_control_and_following/following_nightguard.png)

Hyödyt (käyttäjien kokemusten mukaan):

* Saatavilla [App Storesta](https://apps.apple.com/us/app/nightguard/id1116430352), yksinkertainen ja helppokäyttöinen käyttöliittymä.

* Pyyhkäise painiketta tai ravista puhelinta, niin voit torkuttaa hälytyksiä eri pituisiksi ajoiksi 5 minuutista 24 tuntiin

* Mukautettavat hälytykset (korkea, matala, puuttuvat lukemat, kun tietoja ei ole tullut 15–45 minuuttiin).

* Nopea nousu/lasku 2–5 peräkkäisen lukeman aikana (valitset itse). Voi myös valita kahden yksittäisen lukeman välisen muutoksen (delta)

* Smart snooze: ei hälytä, jos arvot ovat menossa oikeaan suuntaan

* Sovelluksessa on Care-välilehti, jolla näyttää voivan asettaa uuden tilapäisen tavoitteen tietyksi ajaksi, poistaa tilapäisen tavoitteen tai syöttää hiilihydraatteja. **AAPS** does not take these changes from Nightscout, so they do not change what **AAPS** does.

Haitat (käyttäjien kokemusten mukaan)

* Saatavilla vain iOS:lle

* Tilapäinen tavoite (TT) näkyy aina 5 mmol:na riippumatta siitä, mikä TT-taso on asetettu

* Ei koskaan näytä tilapäisen basaalin tasoa, vaikka näyttää TB:n

### [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) (Android)

![kuva](../images/remote_control_and_following/following_nightwatch.png)


* Nightwatch on Nightscout-asiakassovellus, joka seuraa käyttäjän Nightscoutin glukoosiarvoja Android-puhelimella tai -tabletilla.

* Sovelluksen voi ladata [Google Playsta](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch), ja se näyttää verensokeritiedot reaaliajassa.

* Käyttäjälle voi asettaa mukautetut, kovaääniset matalan ja korkean arvon hälytykset.

* Verensokeritiedot voi näyttää joko yksikössä mmol/L tai mg/dL.

* Se vaatii Android 5.0:n tai uudemman.

* Siinä on tumma käyttöliittymä sekä suuret lukemat ja painikkeet, ja se on suunniteltu yökäyttöön.

### xDrip (Android)

Voit käyttää xDripiä seurantaan.

#### Nightscoutin kanssa

Aseta xDrip Nightscout Follower -tilaan. Saat verensokeriarvot ja hoidot, mutta et basaalia.

![kuva](../images/remote_control_and_following/xDrip+_Nightscout_Follower.png)

#### Ilman Nightscoutia – xDrip verensokerilähteenä

Jos **AAPS**:n tietolähde on xDrip (tai jos xDrip voi vastaanottaa verensokeriarvoja myös toisesta sovelluksesta, kuten BYODA, Juggluco, ...), voit jakaa sen avulla tietoja pääpuhelimesta (master) xDrip-seuraajille. Ne näyttävät verensokerin, hoidot ja basaalitasot.

![kuva](../images/remote_control_and_following/xDrip+_Master_Sync.png)

#### Ilman Nightscoutia – xDrip ja Companion App -verensokerilähde

Jos **AAPS**:n tietolähde ei ole xDrip, mutta voit näyttää verensokeritiedot Companion App -tietolähteestä, voit jakaa sen avulla tietoja pääpuhelimesta (master) xDrip-seuraajille. Ne näyttävät verensokerin, hoidot ja basaalitasot.

![kuva](../images/remote_control_and_following/xDrip+_Companion_Sync.png)

### xDrip4iOS (iOS)

![kuva](../images/remote_control_and_following/xdrip4ios.jpg)

xDripSwift syntyi, kun alkuperäinen xDrip-sovellus siirrettiin iOS:lle, ja siitä kehittyi ”xDrip for iOS”, joka kirjoitetaan **xDrip4iOS**.

```{admonition} Further detail about how to attempt to obtain the original **xDrip4iOS** app
:class: dropdown
[xDrip4iOS-Facebook-ryhmä](https://www.facebook.com/groups/853994615056838/announcements) on xDrip4iOS- ja Shuggah-sovellusten tärkein yhteisötuki. **xDrip4iOS** voi yhdistää moniin eri CGM-järjestelmiin ja lähettimiin ja näyttää verensokeriarvot, kuvaajat ja tilastot sekä antaa hälytyksiä. Se voi myös lähettää tietoja Nightscoutiin tai toimia [Nightscoutin seurantasovelluksena](https://xdrip4ios.readthedocs.io/en/latest/connect/follower/). 

”Miten saan **xDrip4iOS**:n iPhoneeni?”
Vaihtoehtoja on kaksi:

1. Jos sinulla on Mac ja Apple Developer -tili (99 EUR/USD vuodessa), voit rakentaa oman xDrip4iOS:n [ohjeiden mukaan](https://xdrip4ios.readthedocs.io/en/latest/install/build/).

Halutessasi voit sen jälkeen ryhtyä ”julkaisijaksi” (releaser) ja [jakaa oman Personal Testflight xDrip4iOS -version](https://xdrip4ios.readthedocs.io/en/latest/install/personal_testflight/) jopa 100 muulle ihmiselle heidän avukseen.

2. Liity [xDrip4iOS-Facebook-ryhmään](https://www.facebook.com/groups/853994615056838/announcements) ja lue kiinnitetyistä julkaisuista ajantasaiset tavat saada sovellus. **Älä pyydä kutsua sovellukseen** (lue ryhmän säännöt).
```



![kuva](../images/remote_control_and_following/following_xdrip4ios.png)

”Mikä on **Shuggah**?” Ryhmä ukrainalaisia kehittäjiä kopioi xDrip4iOS:n projektikoodin (joka on julkisesti jaettu GitHubissa) ja julkaisi sen App Storessa yritystilin kautta. xDrip4iOS:n kehittäjät eivät millään tavalla hallinnoi Shuggah-julkaisua.

[xDrip4iOS-Facebook-ryhmä](https://www.facebook.com/groups/853994615056838/announcements) tukee xDrip4iOS:ää ja siihen kuuluvia Apple Watch -sovelluksia.

### [Sugarmate](https://apps.apple.com/fr/app/sugarmate/id1111093108) (iOS)

![kuva](../images/remote_control_and_following/following_sugarmate.png)

![kuva](../images/remote_control_and_following/following_sugarmate_graph.png)


[Sugarmate](https://sugarmate.io/) on ladattavissa iPhoneen App Storesta. Sugarmate toimii seuraavissa:
* Apple iPhone (vaatii ohjelmistoversion 13.0 tai uudemman)
* Apple iPad (vaatii ohjelmistoversion 13.0 tai uudemman)
* Google Android (tallenna verkkosovellus aloitusnäytöllesi)

Sugarmaten käyttäjien mukaan sitä voi käyttää Yhdysvalloissa Apple CarPlayn kanssa glukoosilukemien näyttämiseen ajon aikana. Vielä ei tiedetä, onnistuuko tämä Yhdysvaltojen ulkopuolella. Jos tiedät tästä enemmän, lisää tiedot dokumentaatioon tekemällä [pull request](../SupportingAaps/HowToEditTheDocs.md). Se on nopeaa ja helppoa.


### [Spike](https://spike-app.com/) (iOS)

![kuva](../images/remote_control_and_following/following_spike.png)

Spikea voi käyttää ensisijaisena vastaanottimena tai seurantasovelluksena. Se näyttää verensokerin, hälytykset, IOB:n ja muuta.

Verkkosivustoa ja sovellusta ei enää kehitetä. Tukea saa [Facebookista](https://www.facebook.com/groups/1973791946274873) ja [Gitteristä](https://gitter.im/SpikeiOS/Lobby).

## Älykellot **AAPS:n seurantaan** (kaikki profiilitiedot tai pelkät glukoosiarvot), kun **AAPS** on käynnissä puhelimessa.

Katso [täältä](../Getting-Started/Watches.md).


## Laitteet AAPS:n seurantaan

```{contents} Devices include:
:depth: 1
:local: true
```

### M5Stack

![kuva](../images/remote_control_and_following/following_m5stack.png)

M5Stack on pieni laite, jonka voi ohjelmoida moniin käyttötarkoituksiin. Martinin projekti [M5Stack NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon/wiki) näyttää sensorin glukoosiarvot ja trendit, IOB:n ja COB:n. Se on muovikotelossa, ja siinä on värinäyttö, micro SD -korttipaikka, 3 painiketta, kaiutin ja sisäinen akku. Se on erinomainen verensokerinäyttö, ja se on melko helppo ottaa käyttöön, jos sinulla on Nightscout-tili. Käyttäjät yleensä käyttävät sitä kodin Wi-Fi-verkossa, mutta jotkut kertovat käyttävänsä sitä näyttönä moottoripyöräillessään puhelimen Wi-Fi-yhteyspisteen kautta.

### SugarPixel

SugarPixel on jatkuvan glukoosinseurannan toissijainen glukoosinäyttö- ja hälytyslaite, joka on yhteydessä käyttäjän älypuhelimen Dexcom-sovellukseen tai Nightscout-sovellukseen. Laite näyttää verensokerilukemat reaaliajassa. Tässä CGM-näyttölaitteessa on satunnaisesti vaihtuvilla äänillä toimivat äänihälytykset (jotka ovat erittäin kovia), värinähälytykset kuulovammaisille, mukautettavat näyttövaihtoehdot ja sisäänrakennettu usean käyttäjän seuranta.

![kuva](../images/remote_control_and_following/following_sugarpixel.png)

![kuva](../images/remote_control_and_following/following_sugarpixel_led_display.png)

* SugarPixelissa on useita näyttövaihtoehtoja yksiköissä mg/dL ja mmol/L käyttäjän tarpeiden mukaan, ja glukoosiarvot on värikoodattu.
* Vakionäkymä näyttää verensokerin, trendinuolen ja deltan. Delta on muutos (+ tai -) edellisestä lukemasta.
* SugarPixelin voi säätää himmeään valaistukseen BG and Time -näkymällä, jolloin käyttäjän verensokerilukema ja kellonaika näkyvät yöpöydällä.
* SugarPixelin värinäkymä käyttää koko näyttöä yhden verensokeriarvoa kuvaavan värin näyttämiseen. Näin käyttäjä näkee verensokerilukemat kauempaa ikkunan läpi esimerkiksi leikkiessään ulkona pihalla, terassilla tai uima-altaalla.
* Big BG -näkymä on hyödyllinen yöpöydällä, jos käytät silmälaseja tai piilolinssejä.

### Nightscout Clock Ulanzi TC001 -laitteella

**Nightscout Clock** on avoimen lähdekoodin ohjelmisto, joka toimii **Ulanzi TC001** -laitteella. Se on yhteydessä Dexcomin palvelimiin tai Nightscoutiin ja näyttää verensokerilukemat reaaliajassa.

![Seuranta Nightscout Clockilla](../images/remote_control_and_following/FollowingNightscoutClock.png)

* Kello tukee sekä mmol/L- että mg/dL-yksiköitä, ja siinä on äänihälytykset.
* Saatavilla on useita näkymiä, katso yleiskatsaus sivulta [Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file#more-information-for-people-who-needs-it).
* Laitteen käyttöönotto ja asetukset vaativat vain muutaman helpon vaiheen. Käyttöönoton jälkeen se tarvitsee toimiakseen vain virtaa ja Wi-Fi-yhteyden.
* Ulanzi TC001 -laite on huomattavasti halvempi ostaa kuin SugarPixel.
* Ohjelmisto ja asennusohjeet löytyvät osoitteesta [Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file).
* Sitä kehittää ja ylläpitää Artiom Kenibasov, joka tarjoaa tukea [Facebookin AAPS Users -ryhmässä](https://www.facebook.com/groups/cgminthecloud/posts/8776932509094594/).

### PC (TeamViewer)
Jotkut käyttäjät pitävät täyttä etäkäyttötyökalua, kuten [TeamVieweria](https://www.teamviewer.com/), hyödyllisenä vaativammassa etävianmäärityksessä.
