(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Riešenie problémov s NSClient

NSClient potrebuje stabilnú komunikáciu s Nightscoutom. Nestabilné pripojenie vedie k chybám synchronizácie a vysokej spotrebe dát.

Ak vás na Nightscoute nikto nesleduje, môžete NSClient pozastaviť, aby ste šetrili batériu, alebo môžete NSClient nastaviť tak, aby sa pripájal iba cez Wi-Fi a/alebo počas nabíjania.

* Ako zistiť nestabilné pripojenie?

Otvorte obrazovku NSClient (**Konfigurácia** > **Komunikácia** > **NSClientV3** > **Otvoriť plugin**) a sledujte **Stav** a log. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Ak vidíte veľa opätovných pripojení, je niekde problém.

* Reštart

Najprv reštartujte Nightscout a potom telefón, aby ste zistili, či problém pretrváva.

Ak je váš Nightscout hostovaný na Heroku, môžete ho reštartovať takto: prihláste sa do Heroku, kliknite na názov svojej aplikácie nightscout, kliknite na ponuku 'More' a potom na 'Restart all dynos'.

Pri iných hostingoch postupujte podľa dokumentácie vášho poskytovateľa.

* Problémy s telefónom

Android môže prepnúť telefón do režimu spánku. Skontrolujte, či má AAPS v nastaveniach napájania telefónu výnimku, aby mohol stále bežať na pozadí.

Skontrolujte NSClient znova na mieste so silným signálom siete.

Vyskúšajte iný telefón.

* Nightscout

Ak je vaša stránka hostovaná na Azure, mnohí ľudia zistili, že problémy s pripojením sa zlepšili po presune na Heroku.

Ako náhradné riešenie problémov s pripojením na Azure nastavte v Application settings HTTP protocol na 2.0 a Websockets na ON

    {admonition} Vzdialené ovládanie potrebuje websockety
    :class: important
    Websockety sú **povinné** pre vzdialené ovládanie z **AAPSClient**, na oboch telefónoch. The main phone uses one only while **Allow client control** is on. Ak sa spojenie cez websockety stále prerušuje, vzdialené ovládanie nefunguje. Synchronizácia dát stále funguje, ale pomalšie. Váš hosting Nightscoutu musí podporovať websockety.

* Žiadna glykémia z Nightscoutu

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Ak máte stále problém...

Skontrolujte veľkosť svojej databázy v MongoDB (alebo cez plugin database size v Nightscoute). Ak používate bezplatnú verziu (free tier) MongoDB, 496 MB znamená, že je plná a treba ju vyčistiť. [Podľa tohto návodu Nightscoutu skontrolujte veľkosť svojej databázy a vymažte dáta](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Skôr než vymažete dáta z databázy, a ak ste to ešte nenastavili, zvážte darovanie svojich dát AAPS projektu Open Humans (na výskum). Pokyny nájdete na [stránke nastavenia OpenHumans](../SupportingAaps/OpenHumans.md).