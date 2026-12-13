(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClientin vianmääritys

NSClient tarvitsee vakaan yhteyden Nightscoutiin. Epävakaa yhteys aiheuttaa synkronointivirheitä ja suurta datankulutusta.

Jos kukaan ei seuraa sinua Nightscoutissa, voit keskeyttää NSClientin akun säästämiseksi tai määrittää NSClientin muodostamaan yhteyden vain Wi-Fi-verkossa ja/tai latauksen aikana.

* Miten tunnistat epävakaan yhteyden?

Avaa NSClient-näkymä (**Kokoonpano** > **Viestintä** > **NSClientV3** > **Avaa lisäosa**) ja seuraa kohtaa **Tila** ja lokia. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Jos näet paljon uudelleenyhdistämisiä, jokin on vialla.

* Uudelleenkäynnistys

Käynnistä ensin Nightscout ja sitten puhelimesi uudelleen nähdäksesi, onko ongelma pysyvä.

Jos Nightscoutisi on Herokussa, voit käynnistää Nightscoutin uudelleen näin: kirjaudu Herokuun, napsauta Nightscout-sovelluksesi nimeä, napsauta valikkoa ”More” ja sitten ”Restart all dynos”.

Muiden palveluntarjoajien kohdalla noudata palveluntarjoajasi ohjeita.

* Puhelimeen liittyvät ongelmat

Android voi asettaa puhelimesi lepotilaan. Tarkista, onko puhelimesi virta-asetuksissa AAPS:lle poikkeus, joka sallii sen toimia taustalla koko ajan.

Tarkista NSClient uudelleen paikassa, jossa verkon signaali on vahva.

Kokeile toista puhelinta.

* Nightscout

Jos sivustosi on Azuressa, monet ovat huomanneet yhteysongelmien vähentyneen siirryttyään Herokuun.

Azuren yhteysongelmia voi kiertää asettamalla kohdassa Application settings HTTP-protokollaksi 2.0 ja Websockets-asetukseksi ON

    {admonition} Etäohjaus vaatii websocketit
    :class: important
    Websocketit ovat **pakollisia** **AAPSClientin** etäohjauksessa, molemmissa puhelimissa. The main phone uses one only while **Allow client control** is on. Jos websocket-yhteys katkeilee jatkuvasti, etäohjaus ei toimi. Tietojen synkronointi toimii silti, mutta hitaammin. Nightscout-palveluntarjoajasi on tuettava websocketeja.

* Nightscoutista ei tule verensokerilukemia

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Jos saat edelleen virheen...

Tarkista tietokantasi koko MongoDB:ssä (tai Nightscoutin database size -lisäosalla). Jos käytät MongoDB:n ilmaista tasoa (free tier), 496 Mt tarkoittaa, että tietokanta on täynnä ja se on siivottava. [Noudata näitä Nightscoutin ohjeita tietokannan koon tarkistamiseen ja tietojen poistamiseen](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Ennen kuin poistat tietoja tietokannastasi, harkitse AAPS-tietojesi lahjoittamista Open Humans -projektille (tutkimuskäyttöön), jos et ole jo ottanut sitä käyttöön. Ohjeet ovat [Open Humansin määrityssivulla](../SupportingAaps/OpenHumans.md).