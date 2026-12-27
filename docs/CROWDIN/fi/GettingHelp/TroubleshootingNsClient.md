(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClientin vianmääritys

NSClient tarvitsee vakaan yhteyden Nightscoutiin. Epävakaa yhteys aiheuttaa synkronointivirheitä ja suurta datankulutusta.

Jos kukaan ei seuraa sinua Nightscoutissa, voit keskeyttää NSClientin akun säästämiseksi tai määrittää NSClientin muodostamaan yhteyden vain Wi-Fi-verkossa ja/tai latauksen aikana.

* Miten tunnistat epävakaan yhteyden?

Avaa NSClient-näkymä (**Kokoonpano** > **Viestintä** > **NSClientV3** > **Avaa lisäosa**) ja seuraa kohtaa **Tila** ja lokia. Kun websocket on käytössä (aina **AAPSClientissa**; pääpuhelimessa, kun **Salli client-ohjaus** on päällä tai verensokerilähde on Nightscout), tilan pitäisi pysyä yhdistettynä (”connected”), eikä lokissa pitäisi olla juuri lainkaan viestejä uudelleenyhdistämisestä. Ilman websocketia pääpuhelin tarkistaa Nightscoutin 5 minuutin välein. Jos näet paljon uudelleenyhdistämisiä, jokin on vialla.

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
    Websocketit ovat **pakollisia** **AAPSClientin** etäohjauksessa, molemmissa puhelimissa. Pääpuhelin käyttää sitä vain, kun **Salli client-ohjaus** on päällä. Jos websocket-yhteys katkeilee jatkuvasti, etäohjaus ei toimi. Tietojen synkronointi toimii silti, mutta hitaammin. Nightscout-palveluntarjoajasi on tuettava websocketeja.

* Nightscoutista ei tule verensokerilukemia

Jos **AAPS** muodostaa yhteyden Nightscoutiin oikein, mutta verensokerin kohdalla näkyy N/A: tarkista, että kohdassa **Kokoonpano** → **Verensokerilähde** on valittuna **NSClient BG**. **AAPS** ottaa verensokerin Nightscoutista vain silloin.

(troubleshooting-nsclient-full-sync-nothing)=

* Täysi synkronointi ei lataa mitään tai lataa vain ruoan

**Täysi synkronointi** ottaa vain tiedot, jotka **AAPS**-master on kirjoittanut Nightscoutiin (katso [Mitä master ottaa Nightscoutista](#client-master-control-hardened-mode)). Jos se ei löydä tällaisia tietoja, NSClientin lokissa lukee ”*No records of an AAPS master found, only food is taken*” (AAPS-masterin tietoja ei löytynyt, vain ruoka otetaan). Näin käy, kun tietosi on kirjoitettu muilla sovelluksilla tai vanhan Nightscout API v1:n kautta. Jos haluat ottaa kaiken, mitä Nightscoutissa on, laita tyhjä tiedosto nimeltä `full_sync_all` (ei tiedostopäätettä) AAPS-kansiosi alikansioon `extra` (yleensä `AAPS/extra`) ja käynnistä **Täysi synkronointi** uudelleen. **AAPS** käyttää tiedostoa tähän yhteen täyteen synkronointiin ja poistaa sen sitten.

* Jos saat edelleen virheen...

Tarkista tietokantasi koko MongoDB:ssä (tai Nightscoutin database size -lisäosalla). Jos käytät MongoDB:n ilmaista tasoa (free tier), 496 Mt tarkoittaa, että tietokanta on täynnä ja se on siivottava. [Noudata näitä Nightscoutin ohjeita tietokannan koon tarkistamiseen ja tietojen poistamiseen](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Ennen kuin poistat tietoja tietokannastasi, harkitse AAPS-tietojesi lahjoittamista Open Humans -projektille (tutkimuskäyttöön), jos et ole jo ottanut sitä käyttöön. Ohjeet ovat [Open Humansin määrityssivulla](../SupportingAaps/OpenHumans.md).