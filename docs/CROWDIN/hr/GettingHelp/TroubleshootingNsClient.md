(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Rješavanje problema s NSClientom

NSClient ovisi o stabilnoj komunikaciji s Nightscoutom. Nestabilna veza dovodi do pogrešaka sinkronizacije i velike potrošnje podataka.

Ako vas nitko ne prati na Nightscoutu, možete pauzirati NSClient da biste uštedjeli bateriju ili možete postaviti NSClient tako da se povezuje samo preko Wi-Fi mreže i/ili tijekom punjenja.

* Kako prepoznati nestabilnu vezu?

Otvorite zaslon NSClienta (**Konfiguracija** > **Komunikacija** > **NSClientV3** > **Otvori dodatak**) i pratite **Status** i dnevnik. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Ako vidite mnogo ponovnih povezivanja, postoji problem.

* Ponovno pokretanje

Kao prvi korak ponovno pokrenite Nightscout, a zatim svoj telefon, da vidite je li problem trajan.

Ako je vaš Nightscout smješten na Herokuu, Nightscout možete ponovno pokrenuti ovako: prijavite se na Heroku, kliknite naziv svoje aplikacije Nightscout, kliknite izbornik 'More', zatim 'Restart all dynos'.

Za druge pružatelje usluge slijedite dokumentaciju svog pružatelja.

* Problemi s telefonom

Android može staviti vaš telefon u stanje mirovanja. Provjerite imate li u postavkama napajanja telefona iznimku za AAPS, tako da AAPS može stalno raditi u pozadini.

Ponovno provjerite NSClient na mjestu s jakim signalom mreže.

Pokušajte s drugim telefonom.

* Nightscout

Ako je vaša stranica smještena na Azureu, mnogi su primijetili da su se problemi s vezom smanjili nakon prelaska na Heroku.

Zaobilazno rješenje za probleme s vezom na Azureu je da u Application settings postavite HTTP protocol na 2.0 i Websockets na ON

    {admonition} Daljinsko upravljanje treba WebSockets
    :class: important
    WebSockets su **obavezni** za daljinsko upravljanje iz **AAPSClienta**, na oba telefona. The main phone uses one only while **Allow client control** is on. Ako se WebSocket veza stalno prekida, daljinsko upravljanje ne radi. Sinkronizacija podataka i dalje radi, ali sporije. Vaš Nightscout poslužitelj mora podržavati WebSockets.

* Nema očitanja GUK-a iz Nightscouta

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Ako i dalje dobivate pogrešku...

Provjerite veličinu svoje baze podataka u MongoDB-u (ili putem dodatka za veličinu baze podataka u Nightscoutu). Ako koristite besplatnu razinu (free tier) MongoDB-a, 496 MB znači da je baza puna i da je treba očistiti. [Slijedite ove upute Nightscouta za provjeru veličine baze podataka i brisanje podataka](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Prije brisanja podataka iz baze podataka, ako to još niste postavili, razmislite o doniranju svojih podataka AAPS-a projektu Open Humans (za istraživanje). Upute su na [stranici za konfiguraciju OpenHumansa](../SupportingAaps/OpenHumans.md).