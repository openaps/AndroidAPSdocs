# Erillinen Google-tili AAPS:lle (valinnainen)

Jotkut **AAPS**:n käyttäjät käyttävät mieluummin pääsähköpostitiliään myös **AAPS**:lle. Toiset **AAPS**:n käyttäjät (tai heidän omaisensa) luovat erillisen **AAPS**-sähköpostitilin - tämä on valinnaista, ja alla on esimerkki siitä, miten se tehdään.

Jos et halua luoda erillistä **AAPS**-Gmail-tiliä, voit siirtyä suoraan seuraavaan osioon, [AAPS:n rakentaminen](../SettingUpAaps/BuildingAaps.md).

```{admonition} Advantages of a dedicated Google account for AAPS
:class: dropdown

- Erillinen Google Drive -tila tarkoittaa, ettei henkilökohtainen Google Drive -tallennustilasi uhkaa täyttyä **Vie asetukset** -tiedostoista.
- Jokainen **AAPS**-versio (ja tukisovellukset, kuten xDrip, BYODA jne.) tallennetaan yhteen paikkaan, joka ei riipu tietokoneesi laitteistosta. Jos tietokoneesi tai puhelimesi varastetaan, katoaa tai hajoaa, pääset silti tietoihin käsiksi.
- Kun asetukset ovat yhtenäiset, verkossa annettava tuki on helpompaa käyttäjien kesken, joilla on samanlainen kansiorakenne.
- Asetuksista riippuen (katso alla) sinulla on erillinen identiteetti aliaksena, jolla voit viestiä yhteisössä ja suojata yksityisyyttäsi. 
- Tyypin 1 diabetesta sairastavat lapset voivat alaikäisinä säilyttää oman ”arkisen” sähköpostitilinsä ja käyttää silti **AAPS**:ää ja siihen liittyviä ominaisuuksia, jotka vaativat aikuisen tilin.
- Gmailissa voit rekisteröidä enintään 4 tiliä samalla puhelinnumerolla.
```

## Erillisen Google-tilin luominen AAPS:lle

(⌛Noin 10 minuuttia)

![](../images/Building-the-App/building_0001.png)

Vaatimukset:

* Sinulla on Windows-tietokone (Windows 10 tai uudempi) ja Android-puhelin (Android 12 tai uudempi), johon **AAPS**-sovellus asennetaan. Molemmissa on oltava uusimmat tietoturvapäivitykset, internetyhteys ja järjestelmänvalvojan oikeudet, koska joissakin vaiheissa ladataan ja asennetaan ohjelmia.
* Android-puhelimessa on jo käytössä henkilökohtainen ”arkinen” sähköpostiosoitteesi, esimerkiksi Gmail-tili.

```{admonition} Things to consider when setting up your new account
:class: dropdown
- Yksityisyyden vuoksi voit käyttää muuta kuin omaa nimeäsi, kunhan se liittyy tiliin (esimerkiksi t1dsuperstar). Voit sitten käyttää sitä **AAPS**:n julkisilla keskustelupalstoilla ja pitää oman henkilöllisyytesi yksityisenä. Koska Google vaatii palautussähköpostin ja puhelinnumeron, tili on silti jäljitettävissä.
- Uusi **AAPS**-tili käyttää vahvistukseen samaa puhelinnumeroa kuin ”_arkinen_” tilisi. Se käyttää vahvistukseen ”arkista” sähköpostiosoitettasi;
- Määritämme sähköpostin edelleenlähetyksen niin, että kaikki uudelle erilliselle AAPS-tilille lähetetyt viestit välitetään päätilille (joten sinun ei tarvitse tarkistaa kahta eri postilaatikkoa);
- Käytä eri salasanoja _arkiselle_ Gmail-tilillesi ja AAPS:lle erilliselle Gmail-tilille
- Jos käytät Googlen ”2-step verification” (kaksivaiheinen vahvistus, monivaiheinen todennus) -todennusta yhdellä Gmail-tilillä, kannattaa käyttää sitä molemmilla Gmail-tileillä.
- Jos aiot käyttää Googlen ”Passkeys”-toimintoa, rekisteröi useita laitteita. Näin et lukitse itseäsi ulos. Tee se vain laitteilla, joihin kukaan muu ei pääse (_eli_ ei tietokoneella, jossa on jaettu tili, jonka muut voivat avata).
```


```{admonition} Video Walkthrough!
:class: note
Katso [täältä](<https://drive.google.com/file/d/1dMZTIolO-kd2eB0soP7boEVtHeCDEQBF/view?usp=drive_link>) video siitä, miten erillinen Google-tili luodaan.
```

 Videossa näytetyt vaiheet ovat:

Tässä esimerkissä: 
- Nykyinen ”_arkinen_” Google-tilisi on <donald.muck42@gmail.com>; ![](../images/Building-the-App/building_0002.png)
- Uusi ”_AAPS_”-Gmail-tilisi on: <donald.muck42.aaps@gmail.com>; ![](../images/Building-the-App/building_0003.png)


### Siirry osoitteeseen <https://myaccount.google.com> 

 Jos olet jo kirjautunut Googleen, sinut ohjataan ”arkisen” tilisi **My Account** -sivulle. (1) Napsauta sivun oikeassa yläkulmassa profiilikuvaasi (tässä tapauksessa yksinkertainen ![](../images/Building-the-App/building_0002.png)) (2) valitse ”_add another account_”.

![](../images/Building-the-App/building_0005.png)


### Syötä UUDEN erillisen tilisi tiedot: 

- Syötä uuden tilin tiedot: 
- Create Account (Luo tili)
- for my personal use (omaan käyttööni). 


### Syötä henkilötietosi:
 - Syötä etunimi
 - sukunimi
 - syntymäaika (sinun on oltava täysi-ikäinen)

### Valitse UUSI sähköpostiosoite ja salasana

Tässä esimerkissä Donald Muckin nykyiseen nimeen lisätään ”.AAPS”…\
Aseta salasana

### Syötä puhelinnumero, johon voi vastaanottaa vahvistus-SMS:n

Gmail lähettää nyt yksilöllisen koodin, joka syötetään vahvistusta varten.

### Syötä palautussähköpostiosoite

Tässä tapauksessa se lähetetään nykyiseen ”_arkiseen_” sähköpostiisi…

### Viimeistele tilin luominen

Gmail näyttää tilin nimen. Sinua pyydetään hyväksymään Gmailin käyttöehdot ja vahvistamaan personointiasetuksesi.

### Mukauta uuden profiilin näkymä

Nyt sinun pitäisi olla Gmailin MyAccount-sivulla, jossa näkyy uusi **AAPS**:lle erillinen sähköpostitilisi. Profiilikuvaksi asetetaan oletuksena nimesi ensimmäinen kirjain. Vaihda se joksikin yksilölliseksi sekaannusten välttämiseksi… tässä esimerkissä Donald.Muck.AAPS on korvannut kuvan ![](../images/Building-the-App/building_0002.png) kuvalla ![](../images/Building-the-App/building_0003.png).

![](../images/Building-the-App/building_0007.png)\
![](../images/Building-the-App/building_0008.png)

### Avaa Gmail-sivusto molempiin ikkunoihin uuden tilin määrittämistä varten

Jotta sinun ei tarvitse seurata erillistä sähköpostitiliä, välitä kaikki uuden **AAPS**-tilin viestit arkiselle tilillesi\
Tämä vaihe voi olla hieman sekava, koska joudut vaihtamaan tilien välillä edestakaisin. Helpottaaksesi tätä avaa 2 erillistä selainikkunaa päällekkäin:

1. Siirrä nykyinen selainikkunasi näytön yläosaan ja muuta sen kokoa niin, että se vie vain noin puolet näytöstä ylhäältä…
2. Napsauta hiiren oikealla painikkeella selaimesi kuvaketta tehtäväpalkissa
3. Valitse valikosta ”New Window”... ja säädä se niin, että se vie vain näytön alaosan.

Avaa <https://gmail.com> kumpaankin selainikkunaan. Varmista, että henkilökohtainen tilisi on ylhäällä ja uusi erillinen **AAPS**-tili alhaalla ja että sen tunnistaa helposti oikean yläkulman profiilikuvasta. Voit tarvittaessa aina vaihtaa tiliä napsauttamalla profiilikuvaa ja valitsemalla oikean tilin.

![](../images/Building-the-App/building_0009.png)

Gmailin aloitussivujen pitäisi näyttää tältä:\
![](../images/Building-the-App/building_0010.png)

 ### Avaa uudella Gmail-tilillä (alempi ikkuna) Gmailin asetukset…

- Napsauta profiilikuvan vasemmalla puolella olevaa rataskuvaketta
- ja valitse sitten ”**See all Settings**”

![](../images/Building-the-App/building_0011.png)

### Määritä edelleenlähetys…

- Napsauta asetusvälilehteä ”Forwarding and POP/IMAP”
- Napsauta ”add a forwarding address”
- Lisää ”arkinen” sähköpostiosoitteesi
- Gmail lähettää vahvistuskoodin ”arkiseen” sähköpostiosoitteeseesi.
- Vaihda takaisin arkiseen profiiliisi ja napsauta linkkiä vahvistaaksesi, että hyväksyt edelleenlähetyksen (tai hae koodi Gmailin vahvistusviestistä ”arkisessa” Gmail-ikkunassasi ja leikkaa ja liitä se ”uuteen AAPS-tilin” Gmail-ikkunaan).

Ikkunoiden välillä joutuu siirtymään melko paljon edestakaisin, mutta näin varmistat, että kun tarkistat ”arkisen” tilisi sähköpostit, näet myös AAPS-tililtä edelleenlähetetyt viestit, kuten Gmailin ilmoitukset.

![](../images/Building-the-App/building_0012.png)

### Vahvista edelleenlähetysosoite

- ”Arkisessa” Gmailissa (ylempi ikkuna) saat sähköpostiviestin ”Gmail forwarding Confirmation”.
- Avaa se ja ”click the link to confirm the request” (napsauta linkkiä vahvistaaksesi pyynnön)

### Arkistoi edelleenlähetetyt viestit uudella erillisellä Gmail-tilillä (alempi ikkuna)

<!---->

1. Päivitä alempi ikkuna
2. Valitse ”forward incoming email”
3. Ja arkistoi Gmailin kopio (jotta uusi erillinen postilaatikkosi pysyy siistinä)
4. Vieritä aivan alas ja tallenna muutokset\
   ![](../images/Building-the-App/building_0013.png)

![](../images/Building-the-App/building_0014.png)

Onnittelut! Nyt olet luonut AAPS:lle erillisen Google-tilin. Seuraava vaihe on [AAPS-sovelluksen rakentaminen](../SettingUpAaps/BuildingAaps.md).