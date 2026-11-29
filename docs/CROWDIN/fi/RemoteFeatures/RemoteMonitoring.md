# Etäseuranta

![Lasten seuranta](../images/remote_control_and_following/KidsMonitoring.png)

__AAPS__ tarjoaa useita toimintoja tyypin 1 diabetesta sairastavien lasten etäseurantaan, ja sillä voi myös lähettää etäkomentoja, jotka antavat ohjeita __AAPS__:lle etänä. Samalla tavalla __AAPSClient__-sovellusta voi käyttää myös etäseurantaan, kun haluat seurata kumppanisi tai ystäväsi __AAPS__:ää.

## Toiminnot

- Lapsen pumppua ohjaa lapsen puhelin __AAPS__:n avulla.
- Omaiset voivat seurata etänä kaikkia tärkeitä tietoja, kuten glukoosiarvoja, aktiivisia hiilihydraatteja ja aktiivista insuliinia, Android-puhelimensa **AAPSClient apk** -sovelluksella (**AAPSClient**-sovelluksen iPhone-versio on kehitteillä, katso [AAPSClient](AapsClient.md)). __AAPS__:ssä muutetut asetukset synkronoituvat __AAPSClient__-sovellukseen ja päinvastoin.
- Omaiset voivat saada hälytyksiä Android-puhelimeensa **xDrip-sovelluksella seuraajatilassa (follower mode)**, jos xDripin companion-tila on otettu käyttöön.
- __AAPS__:n etäohjaus [SMS-komennoilla](../RemoteFeatures/SMSCommands.md) on suojattu kaksivaiheisella tunnistautumisella.
- Etäohjaus __AAPSClient__-sovelluksella käyttää **AAPS** 4:ssä esiteltyä allekirjoitettua komentokanavaa: client on ensin **yhdistettävä pariksi** masterin kanssa (QR-koodilla tai PIN-koodilla), ja master vahvistaa ja suorittaa jokaisen komennon. Jokainen omaisen puhelin voi saada oman [roolinsa](#client-master-control-roles) pelkästä lukuoikeudesta täyteen ohjaukseen – katso [Master ↔ Client -ohjaus](#client-master-control).

## Työkalut ja sovellukset etäseurantaan

- [Nightscout](https://nightscout.github.io/) verkkoselaimessa (lähinnä tietojen näyttämiseen).
- [__AAPSClient__](AapsClient.md) on riisuttu versio __AAPS__:stä. Sillä voi seurata master-__AAPS__:ää ja, kun se on **yhdistetty pariksi**, lähettää etäkomentoja: hiilihydraatit, __tilapäiset tavoitteet__, __profiilin vaihdot__ ja jopa bolukset (katso [Master ↔ Client -ohjaus](#client-master-control)). Sovelluksia on 3: [AAPSClient, AAPSClient2 & AAPSClient3 ladattavaksi](https://github.com/nightscout/AndroidAPS/releases/), joten omainen voi seurata samalla puhelimella jopa kolmea eri henkilöä (esim. kahta tyypin 1 diabetesta sairastavaa lasta, joilla kummallakin on oma Nightscout-tili ja oma master-__AAPS__).
- Dexcom Follow, jos käytät alkuperäistä Dexcom-sovellusta (vain verensokeriarvot).
- [xDrip](../CompatibleCgms/xDrip.md) seuraajatilassa (follower mode) (lähinnä verensokeriarvot ja **hälytykset**).
- [Sugarmate](https://sugarmate.io/) tai [Spike](https://spike-app.com/) iOS:llä (lähinnä verensokeriarvot ja **hälytykset**).
- Jotkut käyttäjät pitävät täyttä etäkäyttötyökalua, kuten [TeamVieweria](https://www.teamviewer.com/), hyödyllisenä vaativammassa etävianmäärityksessä.

## Älykellovaihtoehdot

Älykello voi olla erittäin hyödyllinen apuväline, kun hoidat tyypin 1 diabetesta sairastavan lapsen diabetesta __AAPS__:llä. Vaihtoehtoja on muutama:

- Vaihtoehto 1 – Jos __AAPSClient__ on asennettu omaisen puhelimeen, [AAPSClient WearOS -sovelluksen](https://github.com/nightscout/AndroidAPS/releases/) voi asentaa yhteensopivaan älykelloon, joka on yhdistetty omaisen puhelimeen. Kellossa näkyvät nykyinen __verensokeri__, loopin tila ja bolushistoria, ja sillä voi syöttää hiilihydraatteja sekä muuttaa __tilapäisiä tavoitteita__ ja __profiilia__. Jos client on **yhdistetty pariksi** masterin kanssa, kellolla voi myös aloittaa **boluksen**: komento välitetään clientin kautta masterille, joka vahvistaa ja annostelee sen (katso [Master ↔ Client -ohjaus](#client-master-control)).
- Vaihtoehto 2 – Myös [AAPS WearOS -sovelluksen](../WearOS/WearOsSmartwatch.md) voi rakentaa ja asentaa yhteensopivaan älykelloon, joka on yhdistetty lapsen puhelimeen mutta jota omainen pitää ranteessaan. Tähän kuuluvat kaikki yllä luetellut toiminnot sekä mahdollisuus antaa insuliinibolus suoraan ilman, että lapsen puhelinta tarvitsee ottaa lapselta pois.
- Vaihtoehto 3 – vain näyttö: kello, jota **AAPS** ei tue suoraan (Xiaomi, Amazfit tai komplikaatiota näyttävä Wear OS -kello), voi näyttää glukoosin, IOB:n, COB:n ja loopin tilan kumppanisovelluksen, kuten WatchDrip+:n tai GlucoDataHandlerin, kautta. Tiedot sille lähettää sen **AAPS**- tai **AAPSClient**-puhelimen lisäosa **Ulkoiset kumppanisovellukset**, johon kello on yhdistetty. Katso [Ulkoiset kumppanisovellukset](#watches-external-companion-apps).

## Huomioitavaa

- Ota huomioon masterin ja seuraajan välinen viive, joka johtuu tietojen lähettämiseen ja lataamiseen kuluvasta ajasta sekä siitä, että master-__AAPS__-puhelin lähettää tiedot vasta loopin ajon jälkeen.
- Mikä on varasuunnitelmasi, jos etäohjaus ei toimi (_esim._ verkko-ongelmat tai katkennut Bluetooth-yhteys)? Mieti aina, mitä **AAPS**:lle tapahtuu, jos et yhtäkkiä pysty lähettämään uutta komentoa. **AAPS** korvaa pumpun basaalin, ISF:n ja ICR:n nykyisen profiilin arvoilla. Jos vaihdat vahvempaan insuliiniprofiiliin, käytä vain tilapäisiä profiilin vaihtoja (_eli_ vaihtoja, joilla on asetettu kesto) siltä varalta, että etäyhteys katkeaa. Silloin pumppu palaa alkuperäiseen profiiliin, kun aika päättyy.
