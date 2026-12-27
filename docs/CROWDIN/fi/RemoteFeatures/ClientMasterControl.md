(client-master-control)=

(master-client-control-signed-remote-control)=
# Master ↔ Client -ohjaus

**AAPS**-versiosta 4 alkaen **AAPSClient**-sovellusta käyttävä seuraajan puhelin voi tehdä paljon muutakin kuin *ilmoittaa* hoitoja Nightscoutin kautta: kun se on **yhdistetty pariksi** pääpuhelimen kanssa, se voi lähettää **allekirjoitettuja komentoja**, jotka pääpuhelin (**master**) tarkistaa, vahvistaa ja suorittaa – myös **insuliiniboluksen** antamisen masterin pumpulla.

Tällä sivulla kerrotaan, miten tämä toimii ja miten otat sen käyttöön ja käytät sitä.

```{contents} Table of contents
:depth: 2
:local: true
```

```{admonition} Wording used on this page
:class: note
- **Master** = pää-**AAPS**-puhelin, jolla pumppu on ja joka ajaa looppia (`full`-sovellus).
- **Client** = **AAPSClient**-puhelin ilman pumppua. Se seuraa masteria ja nyt myös *ohjaa* sitä.
- Molempien puhelinten on oltava yhteydessä **samaan Nightscout**-sivustoon. Kaikki viestintä kulkee edelleen Nightscoutin kautta – puhelinten välillä ei tarvita suoraa yhteyttä.
```

---

## Miten se toimii

```{admonition} Coming from AAPS v3?
:class: note
**AAPS** v3:ssa **AAPSClient** pystyi vain kirjoittamaan allekirjoittamattomia careportal-hoitoja Nightscoutiin, eikä se voinut antaa bolusta. Etäohjaus vaatii nyt kertaluonteisen [yhdistämisen pariksi](#client_master_master_setup). Katso myös [Mitä AAPS v4:ssä muuttui](#v4changes-remote-control).
```

**AAPS** v4 käyttää omaa **Client-Control**-kanavaa. Se kulkee edelleen Nightscout-sivustosi kautta (`settings`-kokoelmassa), mutta jokainen viesti on **kryptografisesti allekirjoitettu** salaisuudella, jonka vain nämä kaksi puhelinta tietävät. Salaisuus luovutetaan kerran, **pariksi yhdistämisen** aikana, ja se korvataan heti sen jälkeen uudella, joten se ei koskaan kulje selväkielisenä.

Perusperiaate on, että **master päättää**:

1. Client lähettää *aikeen* (”bolus 2 U”, ”käynnistä Exercise-tilanne”, ”aseta tämä tilapäinen tavoite”…).
2. **Master** laskee toiminnon uudelleen ja **rajoittaa** sen **omien** ajantasaisten tietojensa perusteella (profiili, IOB, COB, nykyinen tilapäinen tavoite, pumppu) ja **laatii täsmälleen sen vahvistuksen**, jonka käyttäjä näkee.
3. Client (tai kello) näyttää **masterin** vahvistustekstin – se ei koskaan laadi omaansa.
4. Vahvistuksen jälkeen master **suorittaa toiminnon kerran** ja ilmoittaa tuloksen takaisin clientille.

Mitä tämä tarkoittaa sinulle:

- **Allekirjoitetut komennot**: vain pariksi yhdistämäsi clientit voivat lähettää komentoja (jokaisella clientillä oma yhdistämissalaisuus ja allekirjoitus). Vanhat tai uudelleen lähetetyt komennot hylätään.
- **Jokaiselle clientille rooli**: päätät, mitä kukin client saa tehdä, *Vain luku* -roolista *Ylläpitäjä*-rooliin – katso [Clientien roolit](#client-master-control-roles).
- **Insuliinibolus clientistä**: master antaa sen pumpullaan, ja client näyttää annostelun edistymisen.
- **Master päättää**: se rajoittaa jokaisen toiminnon omien rajoitustensa mukaan ja kirjoittaa clientissä näytettävän vahvistuksen.
- **Vain pariksi yhdistetyt clientit muuttavat hoitoa**: master ei ota vastaan hoitoja tai muutoksia, jotka on kirjoitettu suoraan Nightscoutiin – katso [Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode).
- **Jokainen client saa oman Nightscout-käyttötunnisteen**, jossa on vain clientin tarvitsemat oikeudet – katso [Clientin oma Nightscout-käyttötunniste](#client-master-control-own-token).
- **Master offline-tilassa**: toiminnot estetään, ja näet selkeän viestin.
- **Clientin oikeuksien peruminen** vaatii yhden napautuksen (clientiä kohden), tai voit pysäyttää kaikki clientit masterin kytkimellä.

Clientistä voi käynnistää nämä toiminnot: **bolus**, **hiilihydraatit / eCarbs**, **tilapäinen tavoite** (asetus ja peruminen), **profiilin vaihto**, **loopin / käyttötilan** muutos, **tilapäinen basaali** (asetus ja peruminen), **jatkettu bolus** (asetus ja peruminen), **insuliinin valinta** ja **[tilanteet](../DailyLifeWithAaps/Scenes.md)**. Osa kaksisuuntaisista **asetuksista** pidetään myös synkronoituina masterin ja clientien välillä.

---

## Roolit ja edellytykset

```{admonition} Before you start
:class: important
- **Masterissa** on tavallinen `full`-**AAPS**-versio, ja se on yhdistetty pumppuusi.
- **Master** käyttää **NSClientV3**:a Nightscoutisi kanssa ja näyttää tilan *Yhdistetty*. Anna sille Nightscoutisi **admin-käyttötunniste** (admin token): sen avulla master voi luoda jokaiselle clientille oman käyttötunnisteen ja näyttää sen clientille QR-koodina.
- **Clientissä** on **[AAPSClient](AapsClient.md)** (tai **AAPSClient2** / **AAPSClient3** muille potilaille – katso [Tietoa AAPSClient-, AAPSClient2- ja AAPSClient3-sovelluksista](#remotecontrol-aapsclient-versions)). Sen on käytettävä **samaa** Nightscoutia. Jos otat sen käyttöön masterin QR-koodilla, client saa Nightscout-osoitteensa ja käyttötunnisteensa masterilta; muuten määritä siihen ensin itse **NSClientV3**.
- Websocketit ovat **pakollisia** etäohjauksessa **AAPSClient**ista, molemmissa puhelimissa. Komento on voimassa vain muutaman sekunnin: ilman websocketeja se epäonnistuu sen sijaan, että se saapuisi perille myöhässä. Client käyttää aina websocketia. Master käyttää sitä, kun **Salli client-ohjaus** on päällä. Nightscout-palveluntarjoajasi on tuettava websocketeja.
```

Pariksi yhdistäminen ja synkronointi ovat kaksi eri asiaa:

- **Synkronointi** (tiedot: verensokeri, hoidot, profiili) määritetään kuten ennenkin – katso [Synkronointi](#RemoteControl_aapsclient). Masterin QR-koodi voi tehdä sen puolestasi clientissä.
- **Pariksi yhdistäminen** (ohjaus: tässä kuvattu allekirjoitettu komentokanava) on alla kuvattu uusi vaihe.

---

## Käyttöönotto

(client_master_master_setup)=
### 1. Masterissa – ota ohjaus käyttöön ja lisää client

Avaa masterissa **Hallinta**-näkymä ja valitse **Valtuutetut clientit**.

Kytke päälle **Salli client-ohjaus** (se on oletuksena **pois**, myös [yksinkertaisessa tilassa](#preferences-simple-mode)). Tämä on masterin pääkatkaisin: kun se on pois, mikään client ei voi lähettää komentoja, mutta pariksi yhdistetyt clientisi säilyvät, joten voit kytkeä sen myöhemmin takaisin päälle. Sama kytkin on myös NSClient-asetusten kohdassa **Etäohjaus**. **+**-painike näkyy vain, kun kytkin on päällä.

![Valtuutetut clientit -näkymä masterissa](../images/v4/ClientMaster/authorized_clients_master.png)

Lisää client napauttamalla **+**-painiketta (oikeassa alakulmassa). **Uusi client** -valintaikkunassa:

1. Anna **laitteen nimi**, jotta tunnistat laitteen luettelosta.
2. Valitse, **miten puhelin otetaan käyttöön** (katso alla oleva taulukko).
3. Valitse sen **[rooli](#client-master-control-roles)**. Mitään ei valita valmiiksi puolestasi: oikea rooli riippuu siitä, kuka puhelinta käyttää.

![Uusi client -valintaikkuna masterissa: laitteen nimi, puhelimen käyttöönottotapa ja rooli](../images/v4/ClientMaster/new_client_master.png)

| Tapa                                             | Mitä uusi puhelin saa                                                                                | Käytä, kun                                                                                                              |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **QR-koodi: Nightscout ja pariksi yhdistäminen** | Nightscout-osoitteen, oman Nightscout-käyttötunnisteen ja pariksi yhdistämisen yhdellä skannauksella | uudessa puhelimessa on kamera: nopein tapa, mitään ei tarvitse kirjoittaa                                               |
| **QR-koodi: vain Nightscout**                    | Nightscout-osoitteen ja oman Nightscout-käyttötunnisteen, ei pariksi yhdistämistä                    | puhelimen on tarkoitus vain **näyttää** tietoja eikä koskaan lähettää komentoja                                         |
| **PIN**                                          | vain pariksi yhdistämisen; sen nykyiset Nightscout-asetukset säilyvät                                | puhelimessa ei ole kameraa (tai master ei voi luoda käyttötunnisteita); puhelimen on oltava jo yhteydessä Nightscoutiin |

Kumpikin QR-koodivaihtoehto vaatii **admin-käyttötunnisteen** masterin **NSClientV3**-asetuksiin, koska master luo clientin käyttötunnisteen Nightscoutiin. Ilman sitä QR-koodivaihtoehdot näytetään, mutta niitä ei voi valita, ja valintaikkuna kertoo syyn; **PIN** toimii aina.

#### QR-koodilla

Napauta **OK**: master luo clientin Nightscout-käyttötunnisteen ja näyttää **QR-koodin**. Koodi, joka myös yhdistää pariksi, on voimassa noin **kaksi minuuttia**; näyttö laskee aikaa alaspäin ja sulkeutuu itsestään, kun client on yhdistetty pariksi. Skannaa se uudella puhelimella kohdan [Clientissä](#client_master_client_setup) ohjeiden mukaan.

```{admonition} The QR code is a secret
:class: warning
Kuka tahansa QR-koodin näkevä voi lukea Nightscoutiasi, ja pariksi yhdistävä koodi sisältää myös pariksi yhdistämisen. Näytä se vain uudelle puhelimelle. **AAPS** estää kuvakaappaukset, kun koodi on näytöllä.
```

![Masterin QR-koodinäyttö ja sen ajastin (koodi sumennettu)](../images/v4/ClientMaster/qr_code_master.png)

#### PIN-koodilla

Napauta **OK**: master näyttää 8-numeroisen **pariksi yhdistämisen PIN-koodin** kahtena neljän numeron ryhmänä (esimerkiksi `1234 5678`). Tämä PIN-koodi on **kertakäyttöinen** ja **vanhenee noin kahdessa minuutissa**. Kuten QR-koodin kohdalla, master hylkää clientin nimen, joka on jo sen luettelossa: jokainen client saa oman Nightscout-käyttötunnisteen nimensä alle.

![Masterin yhdistämisnäyttö ja kertakäyttöinen PIN-koodi (tässä näkyvä PIN-koodi on vanhentunut)](../images/v4/ClientMaster/pairing_pin_master.png)

```{admonition} The pairing PIN is a secret
:class: warning
PIN-koodi suojaa yhdistämissalaisuutta, joka vaihdetaan Nightscoutin kautta. Jaa se vain laitteelle, jota olet yhdistämässä pariksi, älä julkaise sitä julkisesti, ja anna sen vanhentua, jos et käytä sitä. Uuden PIN-koodin voi aina luoda napauttamalla uudelleen **+**.
```

(client_master_client_setup)=
### 2. Clientissä – yhdistä pariksi masterin kanssa

#### QR-koodin skannaaminen

Voit skannata masterin QR-koodin kahdessa paikassa:

- clientin **Ohjattu käyttöönotto** -toiminnossa vaiheessa ”**Määritä masterista**”, joka tulee ennen Nightscout-vaihetta. Yksi skannaus määrittää silloin Nightscoutin ja pariksi yhdistävällä koodilla myös pariksi yhdistämisen, joten käyttöönotto on valmis: ohjattu käyttöönotto sulkeutuu ja päänäkymä avautuu;
- milloin tahansa myöhemmin kohdasta **Hallinta → Yhdistä pariksi masterin kanssa → Skannaa QR-koodi**.

Ensimmäisellä kerralla **AAPSClient** pyytää **kameran** käyttölupaa. Jos kieltäydyt, näyttö kertoo, että kamera tarvitaan. Voit sallia sen painamalla **Yritä uudelleen** tai yhdistää pariksi PIN-koodilla.

Osoita kameralla koodia. Client näyttää, mitä koodi tekee – Nightscout-osoitteen ja pariksi yhdistävän koodin kohdalla myös masterin, johon se yhdistää – ja kysyy ”**Käytetäänkö tätä koodia?**”. Napauta **Käytä**: client kytkee päälle **NSClientV3**:n ja korvaa Nightscout-osoitteensa ja käyttötunnisteensa koodin tiedoilla. Pariksi yhdistävä koodi myös yhdistää puhelimen pariksi; puhelin tervehtii masteria heti, kun se on yhdistänyt Nightscoutiin.

![Clientin ohjatun toiminnon vaihe Määritä masterista](../images/v4/AapsClient/aapsclient_wizard_from_master.png)

```{admonition} Scanning is available on Android
:class: note
Tietokone ilman kameraa: käytä siinä PIN-koodia.
```

#### PIN-koodin syöttäminen

Avaa clientissä **Hallinta → Yhdistä pariksi masterin kanssa** (tai ohjatun toiminnon vaihe **Yhdistä pariksi masterin kanssa** Nightscout-vaiheen jälkeen), **syötä masterissa näkyvä 8-numeroinen PIN-koodi** ja napauta **Yhdistä pariksi**. Client hakee PIN-koodin avulla turvallisesti yhdistämistarjouksen Nightscoutin kautta, kysyy sitten ”**Yhdistetäänkö pariksi tämän masterin kanssa?**” ja näyttää masterin tunnisteen. Vahvista napauttamalla **Yhdistä pariksi** (kuvakaappaus kohdassa [Yhdistäminen pariksi masterin kanssa](#aapsclient-pairing-with-the-master)).

![Clientin Yhdistä pariksi masterin kanssa -näkymä ennen pariksi yhdistämistä – syötä PIN-koodi tähän](../images/v4/ClientMaster/pair_with_master_unpaired.png)

#### Pariksi yhdistämisen jälkeen

Kun client on yhdistetty pariksi, se lähettää masterille **Hello**-viestin ja näkyy masterin **Valtuutetut clientit** -luettelossa tilassa **Aktiivinen** sekä *”Nähty viimeksi”* -ajan kanssa. Client tietää [roolinsa](#client-master-control-roles) pariksi yhdistämisen perusteella, joten se näyttää heti oikeat painikkeet. Ohjattu käyttöönotto -toiminnossa tehty pariksi yhdistäminen päättää ohjatun toiminnon. Samassa vaiheessa puhelimet korvaavat yhdistämissalaisuuden uudella, joka ei ole koskaan kulkenut verkon yli (katso [Tietoturvahuomautukset](#client-master-control-security)), ja PIN-koodilla käyttöön otettu client saa oman Nightscout-käyttötunnisteensa (katso [Clientin oma Nightscout-käyttötunniste](#client-master-control-own-token)). Client voi olla yhdistettynä pariksi vain **yhden** masterin kanssa kerrallaan; jos haluat yhdistää sen toiseen masteriin, valitse ensin **Pura pariliitos**.

![Clientin Yhdistä pariksi masterin kanssa -näkymä (jo pariksi yhdistetty)](../images/v4/ClientMaster/pair_with_master_client.png)

### 3. Clientien hallinta

Masterin **Valtuutetut clientit** -näkymässä voit milloin tahansa:

- **Vaihda clientin rooli** sen nimen alla olevalla neljän painikkeen rivillä. Uusi rooli tulee voimaan heti, eikä pariksi yhdistämistä tarvitse tehdä uudelleen.
- **Nähdä, millä Nightscout-käyttötunnisteella** client kirjoittaa: ”*Oma Nightscout-käyttötunniste*” on se, mitä haluat. Punainen rivi ”*Käyttää Nightscout-käyttötunnistetta …, jolla on enemmän oikeuksia kuin client tarvitsee*” tarkoittaa, että client käyttää yhä käyttötunnistetta, jossa on enemmän oikeuksia, yleensä admin-käyttötunnistettasi – katso [Clientin oma Nightscout-käyttötunniste](#client-master-control-own-token).
- **Peru** yksittäisen clientin oikeudet – napauta sen vieressä olevaa **roskakori**-kuvaketta. Client ei voi enää lähettää komentoja, ennen kuin se yhdistetään uudelleen pariksi. Myös sen oma Nightscout-käyttötunniste poistetaan, joten se ei voi enää myöskään lukea Nightscoutiasi.
- **Pysäyttää kaiken ohjauksen** menettämättä pariksi yhdistämisiä – kytke **Salli client-ohjaus** pois.

Puhelimet, jotka on otettu käyttöön vaihtoehdolla **QR-koodi: vain Nightscout**, näkyvät clientien alla otsikon ”**Vain Nightscoutin luku**” alla. Kunkin kohdalla voit näyttää QR-koodin uudelleen (saman puhelimen käyttöönottamiseksi uudelleen) tai poistaa sen käyttötunnisteen, jolloin sen pääsy Nightscoutiisi päättyy.

![Valtuutetut clientit, jossa on pariksi yhdistetty client (roolipainikkeet, oma Nightscout-käyttötunniste) ja puhelin kohdassa Vain Nightscoutin luku](../images/v4/ClientMaster/authorized_clients_roles.png)

---

(client-master-control-roles)=
## Clientien roolit

Jokaisella pariksi yhdistetyllä clientillä on **rooli**. Master tarkistaa sen jokaisen komennon kohdalla, ja client näyttää vain sen, mitä sen rooli sallii. Uusi rooli tulee voimaan heti, eikä pariksi yhdistämistä tarvitse tehdä uudelleen. Roolit rakentuvat toistensa päälle: kukin rooli voi tehdä kaiken, mitä edellinen voi.

| Rooli          | Client saa                                                                                                                                                                                                                                                                                      |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Vain luku**  | vain näyttää tietoja. Se pysyy yhdistettynä pariksi, joten se on valmis, kun annat sille korkeamman roolin.                                                                                                                                                                                     |
| **Ateriat**    | antaa boluksen, käyttää boluslaskuria ja pikalaskuria, syöttää hiilihydraatteja ja pysäyttää käynnissä olevan boluksen. Tässä syötetyt hiilihydraatit voivat saada loopin antamaan enemmän insuliinia.                                                                                          |
| **Omainen**    | tehdä kaiken, mitä käyttäjä tekee **AAPS**:ssä: tilapäiset tavoitteet, profiilin ja insuliinin vaihdot, loop-tila, tilapäinen basaali, jatkettu bolus, tilanteet, careportal-tapahtumat, kalibroinnit, ruokaluettelo ja merkintöjen poistaminen. Se ei voi muuttaa asetuksia eikä esiasetuksia. |
| **Ylläpitäjä** | tehdä kaiken, myös asetukset ja esiasetukset (pikalaskuri, tilapäisten tavoitteiden esiasetukset, tilanteet, profiilit, automaatio, insuliini).                                                                                                                                                 |

**Valtuutetut clientit** -näkymän yläosan **(i)** näyttää saman selityksen. Clientissä **Hallinta → Yhdistä pariksi masterin kanssa** näyttää puhelimen oman roolin.

---

(client-master-control-hardened-mode)=
## Mitä master ottaa Nightscoutista

Master ottaa vastaan muutoksia vain pariksi yhdistetyiltä clienteilta. Se **ei** ota vastaan hoitoja, tilapäisiä tavoitteita, profiilimuutoksia, käyttötilan muutoksia tai poistoja, jotka tehdään suoraan Nightscoutissa, esimerkiksi Nightscout-verkkosivustolla tai muissa sovelluksissa. **AAPS** 4.0.1:een asti tätä kutsuttiin **kovennetuksi tilaksi**, ja se oli päällä vain, kun **Salli client-ohjaus** oli päällä. **AAPS** 4.0.2:sta alkaen master toimii vain tällä tavalla, joten sille ei ole asetuksia.

- Master **lähettää** aina kaikki tietonsa Nightscoutiin, myös verensokerin.
- Jos master saa **verensokerin Nightscoutista** (verensokerilähde **NSClient**), se ottaa verensokerin sieltä, mutta ei kalibrointeja.
- Se ottaa **ruoka**luettelon Nightscoutista ja lähettää omat ruokamuutoksensa. Se on ainoa puhelin, joka kirjoittaa ruokia Nightscoutiin: pariksi yhdistetty client muuttaa ruokia masterin kautta. Suoraan Nightscoutissa poistettu ruoka voi jäädä masteriin, joten poista ruoat **AAPS**:ssä. Katso [Ruoka jaetaan Nightscoutin kautta](#v4changes-food-sync).
- Jos haluat ladata historian **uuteen** masteriin, käytä **NSClientV3**:n toimintoa **Täysi synkronointi**. Se ottaa vain tiedot, jotka **AAPS**-master on kirjoittanut: verensokerin, hoidot ja profiilit. Nightscout tietää, millä käyttötunnisteella kukin tieto on kirjoitettu, ja master etsii käyttötunnisteet, joilla on kirjoitettu pumpun tietoja. Muiden sovellusten tietoja ei oteta, eikä myöskään tietoja, jotka on tallennettu vanhan Nightscout API v1:n kautta (esimerkiksi Nightscoutin profiilieditorissa tallennettua profiilia).
- Jos tarvitset kaiken, mitä Nightscoutissa on, laita tyhjä tiedosto nimeltä `full_sync_all` (ei tiedostopäätettä) AAPS-kansiosi alikansioon `extra` (yleensä `AAPS/extra`) ja käynnistä sitten **Täysi synkronointi**. Tämä yksi täysi synkronointi ottaa kaiken, ja **AAPS** poistaa tiedoston. Sinun ei tarvitse käynnistää **AAPS**:ää uudelleen.
- Master pitää **websocketin** auki vain, kun **Salli client-ohjaus** on päällä tai kun se saa verensokerin Nightscoutista. Muuten se tarkistaa Nightscoutin 5 minuutin välein, eikä Nightscoutin hälytyksiä ja tiedotteita näytetä **AAPS**:ssä.
- [SMS-komennot](SMSCommands.md) eivät muutu.

Client ottaa kaiken Nightscoutista, kuten ennenkin. Client, jota ei ole yhdistetty pariksi, vain näyttää tiedot. Pariksi yhdistetty client muuttaa asioita masterissa vain allekirjoitetuilla komennoilla.

```{admonition} Why
:class: note
Kaikki, mitä pariksi yhdistetty client lähettää, on allekirjoitettu, ja master tarkistaa ja vahvistaa sen. Nightscout-verkkosivustolle kirjoitettu hoito ei ole allekirjoitettu: kuka tahansa, jolla on kirjoitusoikeus Nightscoutiisi, voisi lisätä sen. Näin vain allekirjoitetut komennot voivat muuttaa sitä, mitä master tekee.
```

---

(client-master-control-own-token)=
## Clientin oma Nightscout-käyttötunniste

Client ei tarvitse admin-käyttötunnistetta. Se vain lukee Nightscoutiasi ja lähettää komentonsa masterille sen kautta; se ei itse lähetä mitään tietoja. Siksi master antaa jokaiselle clientille oman Nightscout-käyttötunnisteen, jossa on vain nämä oikeudet:

- kaiken lukeminen,
- kirjoittaminen `settings`-kokoelmaan, joka on kanava masterille,
- Nightscout-hälytysten torkuttaminen.

Käyttötunniste kuuluu Nightscout-rooliin nimeltä **`aaps-client`**, jonka master luo ensimmäisellä kerralla, kun se tarvitsee sitä. Näet roolin ja käyttötunnisteet (nimeltään `aaps-` ja clientin nimi) Nightscout-sivustosi kohdassa **Admin tools**. Jos roolia muutetaan siellä, master palauttaa sen, kun se seuraavan kerran luo käyttötunnisteen tai kun avaat **Valtuutetut clientit** -näkymän.

Näin client saa käyttötunnisteensa:

- **Käyttöönotto QR-koodilla**: käyttötunniste on koodissa.
- **Pariksi yhdistäminen PIN-koodilla** (tai pariksi yhdistetty ennen tämän toiminnon tuloa): pariksi yhdistämisen jälkeen master lähettää clientille sen oman käyttötunnisteen salattuna pariksi yhdistetyn kanavan kautta. Client tarkistaa ensin, että kirjautuminen sillä toimii, ja käyttää sitä sitten aiemman käyttötunnisteensa sijaan. Tämä vaatii masteriin admin-käyttötunnisteen; ilman sitä client säilyttää käyttötunnisteensa, ja sen kortissa masterissa näkyy punainen rivi.

**Client pitää oman käyttötunnisteensa.** Kun master on nähnyt clientin kirjoittavan omalla käyttötunnisteellaan, se ottaa kyseisen clientin komennot vastaan vain sillä käyttötunnisteella. Toisella käyttötunnisteella kirjoitettu komento (esimerkiksi myöhemmin clientiin syötetty admin-käyttötunniste tai toisen clientin käyttötunniste) hylätään, vaikka client on yhdistetty pariksi, ja client näyttää viestin ”*Master hylkäsi sen: tämä puhelin kirjoittaa Nightscoutiin muulla kuin omalla käyttötunnisteellaan*”. Sen kortti masterissa kertoo tästä punaisella. Client näkyy edelleen online-tilassa, joten näet, mikä on vialla. Korjaa tämä poistamalla client masterista ja lisäämällä se uudelleen.

Master ei koskaan poista tai muuta Nightscout-käyttötunnistetta, jota se ei ole itse luonut (sellaista, jolla on muita rooleja kuin `aaps-client`): ne ovat sinun. Se poistaa clientin oman käyttötunnisteen, kun poistat clientin.

---

## Etäohjauksen käyttö

### Toiminnon käynnistäminen clientistä

Käytä clientiä täsmälleen kuten itse puhelinta: avaa **Hiilihydraatit**, **Insuliini**, **Tilapäinen tavoite**, **Profiili**, **Tilanteet**, **Hallinta**-paneeli jne. ja täytä arvot.

Kun vahvistat, client näyttää hetken tekstiä **”Yhdistetään masteriin…”**, **master** laskee ja rajoittaa toiminnon, ja client näyttää sitten **masterin oman vahvistuksen** – täsmälleen ne rivit, arvot ja värit, jotka master näyttäisi omalla näytöllään. Tarkista ne ja jatka napauttamalla **OK**.

![Masterin laatima tilanteen vahvistus clientissä näytettynä](../images/v4/ClientMaster/confirmation_master_authored.png)

Sama koskee pelkkää hiilihydraattien syöttämistä – vahvistettavaksi näytetty määrä on masterin laskema:

![Masterin laatima hiilihydraattien vahvistus](../images/v4/ClientMaster/carbs_confirmation_client.png)

Kun vahvistat, master suorittaa toiminnon kerran, ja tulos näkyy clientissä.

### Insuliinibolus clientistä

Tämä on v4:n tärkein uusi ominaisuus. Clientissä käynnistetyn boluksen **antaa master omalla pumpullaan**; master rajoittaa sen omien rajoitustensa mukaan, ja client näyttää **annostelun edistymisen reaaliajassa** boluksen aikana (ja hälytyksen, jos pumppu ilmoittaa virheestä).

```{admonition} Boluses are always confirmed and capped on the master
:class: note
Client ei koskaan päätä annosteltavaa määrää itse. Master laskee sen uudelleen ja rajoittaa sen, sinä vahvistat masterin laatiman määrän, ja vasta sitten se annostellaan.
```

(clientmastercontrol-when-the-master-is-offline)=
### Kun master on offline-tilassa

Jos masteriin ei saada yhteyttä (sen puhelin on pois päältä tai lepotilassa, se ei ole yhteydessä Nightscoutiin tai websocketit eivät toimi), clientin ohjaustoiminnot **estetään ennen kuin mitään lähetetään**, ja saat selkeän viestin. Mitään ei jää puoliksi tehdyksi.

![Clientin viesti, kun master on offline-tilassa](../images/v4/ClientMaster/master_offline_error.png)

Client tarkistaa yhteyden automaattisesti uudelleen ja ottaa ohjauksen taas käyttöön, kun master on jälleen online-tilassa.

(clientmastercontrol-wear-os-on-a-client)=

### Wear OS (kello) clientissä

**Client**-puhelimeen yhdistetty kello välittää toimintonsa clientin kautta masterille (kello → client → master). Kello näyttää **masterin** vahvistusrivit ja todellisen tuloksen, aivan kuten puhelin. Kellon käyttöönotto ei ole muuttunut – katso [Wear OS](../WearOS/WearOsSmartwatch.md).


<!-- 📷 SCREENSHOT NEEDED (optional): watch confirmation screen relayed from the master,
     and/or the "Contacting master" state on the watch. Requires a paired Wear OS device. -->

---

(client-master-config-prefs)=
## Kokoonpanon ja asetusten muuttaminen

Pariksi yhdistäminen tekee muutakin kuin välittää yksittäisiä toimintoja – se pitää myös **kokoonpanon** ja monet **asetukset** yhtenäisinä masterin ja sen clientien välillä.

### Kokoonpano (mitkä lisäosat ovat käytössä)

Käytössä olevat **lisäosat** (APS-algoritmi, herkkyys, tasoitus, …) valitaan **masterissa**, ja ne **peilataan** jokaiseen pariksi yhdistettyyn clientiin. Clientissä nämä valinnat on merkitty pienellä **puhelinkuvakkeella** [Kokoonpano](#configuration_sync_icon)-näkymässä – muuta niitä masterissa, niin clientit seuraavat automaattisesti, ja päinvastoin.

Clientissä puhelinkuvake näkyy kohdissa *Tasoitus*, *Kalibrointi*, *Herkkyyden tunnistus* ja *APS* (synkronoidaan masterista), mutta ei kohdassa *Viestintä*:

![Clientin Kokoonpano-luettelo – puhelinkuvake merkitsee masterin kanssa synkronoidut luokat](../images/v4/ClientMaster/configuration_client.png)

Laitekohtaisia yhteystietoja – tärkeimpänä **NSClientin Nightscout-URL / käyttötunniste (access token)** – *ei* synkronoida. Jokaisella puhelimella on omansa; clientissä ne tulevat masterin QR-koodista, tai määrität ne itse.

### Profiilit

Myös **profiililuettelosi** pidetään synkronoituna masterin ja sen pariksi yhdistettyjen clientien välillä. Pariksi yhdistetyssä clientissä **Hallinta → Profiili** näyttää samat profiilit kuin master; voit **muokata** profiilia tai **aktivoida** profiilin, ja – kuten kaikki muutkin komennot – muutos lähetetään **masterille**, toteutetaan siellä ja synkronoidaan takaisin.

Kun aktivoit profiilin ensimmäisen kerran juuri asennetussa clientissä, client voi näyttää viestin ”*Mikään insuliini ei ole vielä käytössä*” ja pyytää sinua **valitsemaan insuliinin**. Valitse insuliini, joka on käytössä masterissa (masterin **Hallinta → Insuliiniasetukset** näyttää sen).

Clientissä, jota **ei ole yhdistetty pariksi**, Profiili-näkymä on edelleen käytettävissä, mutta **vain luku -tilassa**: client näyttää Nightscoutin kautta saamansa profiilit (se tarvitsee niitä omiin laskelmiinsa), mutta muokkaus- tai aktivointipainiketta ei ole – ei ole masteria, jolle muutos lähetettäisiin.

### Asetukset

Osa **asetuksista** on **kaksisuuntaisia**: voit muuttaa niitä **masterissa tai pariksi yhdistetyssä clientissä**, ja muutos synkronoidaan toiselle puolelle. Kun muutat tällaista asetusta clientissä, se lähetetään masterille allekirjoitetun kanavan kautta ja toteutetaan siellä, ja masterin vahvistama arvo lähetetään takaisin – joten clientissä näkyy aina se, minkä master on tallentanut. Jos samaa asetusta muutetaan kahdessa laitteessa lähes samaan aikaan, **viimeisin muutos voittaa**. Liukusäätimellä säädettävässä asetuksessa uusi arvo lähetetään, kun nostat sormesi.

Asetuksissa sama pieni **puhelinkuvake** merkitsee yksittäiset synkronoidut asetukset. Alla olevassa esimerkissä *Imeytymisen katkaisu* synkronoidaan (puhelinkuvake), kun taas asetukset ilman kuvaketta ovat laitekohtaisia:

![Lisäosan asetukset – puhelinkuvake merkitsee synkronoidut asetukset](../images/v4/ClientMaster/preferences_synced_icon.png)

```{admonition} The master must be online to change synced settings from a client
:class: note
Koska master määrää tallennetun arvon, masterin hallitseman kokoonpanokohdan tai kaksisuuntaisen asetuksen muokkaaminen clientistä vaatii, että masteriin **saadaan yhteys**. Kun master on offline-tilassa, nämä ohjaimet eivät ole käytössä clientissä (katso [Kun master on offline-tilassa](#clientmastercontrol-when-the-master-is-offline)).
```

---

(client-master-control-security)=
## Tietoturvahuomautukset

```{admonition} How the channel is protected
:class: tip
- **Yhdistämissalaisuus**: master luovuttaa sen clientille kerran – suojattuna PIN-koodilla Nightscout-dokumentissa tai QR-koodin sisällä – ja molemmat tallentavat sen salattuna.
- **Uusi salaisuus heti pariksi yhdistämisen jälkeen**: clientin ensimmäinen viesti pariksi yhdistämisen jälkeen käynnistää avaintenvaihdon, ja siitä lähtien molemmat puhelimet käyttävät salaisuutta, joka ei ole koskaan kulkenut verkon yli. Salaisuudesta, jonka joku on ehkä nähnyt (valokuvattu QR-koodi, Nightscoutista luettu PIN-tarjous), ei ole sen jälkeen mitään hyötyä. Ennen tämän toiminnon tuloa pariksi yhdistetyt puhelimet tekevät saman kerran päivityksen jälkeen.
- **Jokainen komento allekirjoitetaan** (HMAC). Master hylkää kaiken, jonka allekirjoitus ei vastaa pariksi yhdistettyä clientiä.
- **Uudelleenlähetys estetään** clientikohtaisella, aina kasvavalla laskurilla, ja jokainen komento **vanhenee** lyhyen voimassaoloajan jälkeen.
- **Vähimmät oikeudet Nightscoutissa**: jokaisella clientillä on [oma Nightscout-käyttötunniste](#client-master-control-own-token), jolla voi vain lukea ja kirjoittaa client-control-kanavaan. Kun client on käyttänyt sitä, master ottaa sen komennot vastaan vain sillä käyttötunnisteella. Clientin poistaminen poistaa sen.
- **Vain allekirjoitetut muutokset**: master ei huomioi suoraan Nightscoutiin kirjoitettuja hoitomuutoksia (katso [Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode)).
- **Master allekirjoittaa jakamansa tiedot**: asetuksissa, clientluettelossa ja ”master is alive” -merkissä, jotka master tallentaa Nightscoutiin clientejaan varten, on masterin allekirjoitus. Client ottaa ne vastaan vain, jos allekirjoitus on masterin, joten toisen clientin käyttötunnisteella niitä ei voi muuttaa. Client saa masterin avaimen pariksi yhdistämisen yhteydessä tai QR-koodista, jos puhelin vain lukee Nightscoutia. Hylätty dokumentti näkyy NSClient-lokissa muodossa ”*✕ SETTINGS … refused*”.
- **Sinä pysyt ohjaksissa**: anna kullekin clientille sen tarvitsema [rooli](#client-master-control-roles), peru clientin oikeudet yhdellä napautuksella tai poista kaikki käytöstä kytkimellä **Salli client-ohjaus**.
```

```{admonition} After restoring a backup
:class: warning
Jos client palautetaan varmuuskopiosta, joka siirtää sen komentolaskuria taaksepäin, master hylkää sen seuraavat komennot uudelleenlähetyksinä. Korjaa tämä yksinkertaisesti **purkamalla pariliitos ja yhdistämällä uudelleen pariksi**.
```

---

(client-master-control-troubleshooting)=

## Vianmääritys

Nightscout- ja synkronointiongelmissa katso ensin [NSClientin vianmääritys](../GettingHelp/TroubleshootingNsClient.md).

### Pariksi yhdistäminen

**QR-koodivaihtoehtoja ei voi valita Uusi client -valintaikkunassa**

Valintaikkuna kertoo syyn:

- *Ei admin-käyttötunniste*: anna masterille Nightscoutisi admin-käyttötunniste tai lisää client **PIN**-koodilla.
- *Ei yhdistetty*: odota, kunnes master näyttää **NSClientV3**:ssa tilan *connected*.

**”Nightscoutissa on jo tämänniminen käyttötunniste, jolla on eri oikeudet”**

Yksi omista Nightscout-käyttötunnisteistasi on nimeltään `aaps-` ja tämä nimi. Valitse clientille toinen nimi.

**”Tämänniminen client on jo luettelossa”**

Valitse toinen nimi tai poista ensin kyseinen client.

**Client näyttää viestin ”Tämä koodi on toisesta AAPS-versiosta”**

Masterissa ja clientissä on oltava **sama** **AAPS**-versio. Päivitä vanhempi.

**Client näyttää viestin ”Tämä koodi on vanhentunut”**

Pariksi yhdistävä koodi on voimassa noin kaksi minuuttia. Saat uuden koodin lisäämällä clientin masterissa uudelleen.

**Client näyttää viestin ”Tämä puhelin on jo yhdistetty pariksi”**

Pura ensin yhdistäminen (**Hallinta → Yhdistä pariksi masterin kanssa → Pura pariliitos**) ja skannaa sitten uudelleen. **QR-koodi: vain Nightscout** -tavalla luotu koodi toimii myös pariksi yhdistetyssä puhelimessa.

**Pariksi yhdistäminen peruuntuu viestillä ”Pariksi yhdistämisen salaista avainta ei voitu tallentaa”**

Mitään ei muutettu. Aloita pariksi yhdistäminen uudelleen. Jos se epäonnistuu edelleen, käynnistä **AAPSClient** uudelleen ja yritä vielä kerran.

**Client ilmoittaa, ettei sitä ole yhdistetty pariksi**

Yhdistä uudelleen pariksi kohdasta **Hallinta → Yhdistä pariksi masterin kanssa**. Tarkista, että client on tilassa **Aktiivinen** masterin **Valtuutetut clientit** -luettelossa.

**Pariksi yhdistämisen jälkeen mitään ei tapahdu**

Varmista, että **Salli client-ohjaus** on masterissa päällä (ON) ja että master on yhteydessä Nightscoutiin.

### Komennot

**Client ilmoittaa, että master on offline-tilassa, tai komennot epäonnistuvat**

Tarkista, että:

- master-puhelin on hereillä ja **AAPS** on käynnissä,
- molemmat puhelimet ovat yhteydessä **NSClientV3**:ssa samaan Nightscout-sivustoon,
- **Salli client-ohjaus** on päällä masterissa: vain silloin master pitää websocketin auki.

Websocketit ovat **pakollisia** **AAPSClientin** etäohjauksessa. Jos websocket-yhteys katkeilee jatkuvasti, etäohjaus ei toimi. Katso [NSClientin vianmääritys](../GettingHelp/TroubleshootingNsClient.md).

**Master hylkää komennon**

Master tarkistaa jokaisen komennon uudelleen nykyistä tilaansa vasten: esimerkiksi valittua profiilia ei enää ole tai pumpun tyyppi ei täsmää. Tarkista masterista.

**Nightscout-verkkosivustolla syötettyjä hoitoja ei oteta käyttöön**

Tämä on odotettua: master ei ota muutoksia Nightscoutista (katso [Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode)). Syötä ne sen sijaan pariksi yhdistetyssä clientissä.

### Nightscout-käyttötunnisteet ja -asetukset

**Client näyttää viestin ”Master hylkäsi sen: tämä puhelin kirjoittaa Nightscoutiin muulla kuin omalla käyttötunnisteellaan”**

Client käytti aiemmin omaa Nightscout-käyttötunnistettaan ja kirjoittaa nyt toisella, esimerkiksi sen jälkeen, kun sen Nightscout-asetuksiin on syötetty käyttötunniste. Poista client masterista ja lisää se uudelleen (katso [Clientin oma Nightscout-käyttötunniste](#client-master-control-own-token)).

**Clientin kortissa näkyy punaisella ”Käyttää Nightscout-käyttötunnistetta …”**

Client kirjoittaa edelleen käyttötunnisteella, jossa on enemmän oikeuksia kuin se tarvitsee. Master lähettää clientille sen oman käyttötunnisteen pariksi yhdistämisen jälkeen, mutta vain jos masterilla on admin-käyttötunniste. Tarkista masterin käyttötunniste tai ota client uudelleen käyttöön QR-koodilla.

**Clientin NSClient-loki näyttää ”✕ SETTINGS … refused”, eivätkä sen asetukset enää seuraa masteria**

Joku muu on kirjoittanut masterin asetusdokumentin, tai masterilla on uusi avain (esimerkiksi sen tietojen tyhjentämisen jälkeen). Pariksi yhdistetty client ottaa uuden avaimen itsestään käyttöön, kun se seuraavan kerran yhdistää Nightscoutiin. Puhelin, joka vain lukee Nightscoutia, tarvitsee masterin QR-koodin uudelleen (**Vain Nightscoutin luku → Näytä QR-koodi**).

**Client ei voi enää lukea Nightscoutia**

Sen käyttötunniste on poistettu, esimerkiksi koska client poistettiin masterista. Lisää se uudelleen.

---


<!-- =====================================================================
     SCREENSHOTS STILL TO ADD:
       1. (optional) Wear OS confirmation relayed from the master
     Already included:
       - authorized_clients_master.png       (master: Allow client control, client card, + button)
       - authorized_clients_roles.png        (master: client card with roles, Read Nightscout only section)
       - new_client_master.png               (master: New client dialog, three ways and role row)
       - qr_code_master.png                  (master: pairing QR code with countdown, code blurred; console screenshot)
       - aapsclient_wizard_from_master.png   (client: Set up from the master wizard step)
       - pair_with_master_unpaired.png       (client: pairing screen, unpaired PIN entry)
       - pairing_pin_master.png              (master: one-time pairing PIN — expired demo PIN)
       - pair_with_master_client.png         (client: pairing screen, paired state)
       - confirmation_master_authored.png    (client: master-authored scene confirmation)
       - carbs_confirmation_client.png       (client: master-authored carbs confirmation)
       - master_offline_error.png            (client: master-offline message)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
