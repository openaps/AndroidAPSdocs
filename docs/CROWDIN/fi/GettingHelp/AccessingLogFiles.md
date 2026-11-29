(Accessing-logfiles-accessing-logfiles)=

# Lokitiedostojen hakeminen

* Yhdistä puhelin tietokoneeseen tiedostonsiirtotilassa
* Etsi lokitiedostot AAPS:n datakansiosta: `Android\data\info.nightscout.androidaps\files`.  
    Tallennustilan juurikansion nimi voi vaihdella hieman puhelimen mukaan.
* [AAPSClient](#RemoteControl_aapsclient)-sovelluksessa sijainti on `Android\data\info.nightscout.aapsclient\files`.
* Huomautus: lokien sijainti muuttui **AAPS 3.3**:ssa. Katso tarvittaessa aiempien versioiden dokumentaatiota.

![lokit](../images/aapslog.png)

* Nykyinen loki on .log-tiedosto, jota voi tarkastella monella tavalla, esimerkiksi Android Studion [LogCatilla](https://developer.android.com/studio/debug/am-logcat.html), millä tahansa Androidin lokinkatselusovelluksella tai yksinkertaisesti tavallisena tekstinä. 
* Aiemmat lokitiedostot pakataan zip-tiedostoiksi ja tallennetaan kansioihin päivämäärän ja kellonajan mukaan. 
* Jos jaat lokitiedostosi [Discordissa](https://discord.gg/4fQUWHZ4Mw) mahdollisen virheen selvittämiseksi, pura pakkaus ja lähetä tiedosto, joka on päivätty ennen virheen ilmenemistä.