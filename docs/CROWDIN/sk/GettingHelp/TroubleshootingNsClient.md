(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Riešenie problémov s NSClient

NSClient potrebuje stabilnú komunikáciu s Nightscoutom. Nestabilné pripojenie vedie k chybám synchronizácie a vysokej spotrebe dát.

Ak vás na Nightscoute nikto nesleduje, môžete NSClient pozastaviť, aby ste šetrili batériu, alebo môžete NSClient nastaviť tak, aby sa pripájal iba cez Wi-Fi a/alebo počas nabíjania.

* Ako zistiť nestabilné pripojenie?

Otvorte obrazovku NSClient (**Konfigurácia** > **Komunikácia** > **NSClientV3** > **Otvoriť plugin**) a sledujte **Stav** a log. Kým sa používa websocket (v **AAPSClient** vždy; v hlavnom telefóne, keď je zapnuté **Povoliť ovládanie klientom** alebo je zdrojom glykémie Nightscout), stav by mal zostať „Pripojené“ a v logu by nemali byť takmer žiadne správy o opätovnom pripojení. Bez websocketu kontroluje hlavný telefón Nightscout každých 5 minút. Ak vidíte veľa opätovných pripojení, je niekde problém.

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
    Websockety sú **povinné** pre vzdialené ovládanie z **AAPSClient**, na oboch telefónoch. Hlavný telefón ho používa, iba keď je zapnuté **Povoliť ovládanie klientom**. Ak sa spojenie cez websockety stále prerušuje, vzdialené ovládanie nefunguje. Synchronizácia dát stále funguje, ale pomalšie. Váš hosting Nightscoutu musí podporovať websockety.

* Žiadna glykémia z Nightscoutu

Ak sa **AAPS** pripája k Nightscoutu správne, ale glykémia sa zobrazuje ako N/A: skontrolujte, či je v **Konfigurácia** → **Zdroj glykémie** vybraná **Glykémia z NS**. Iba vtedy preberá **AAPS** glykémiu z Nightscoutu.

(troubleshooting-nsclient-full-sync-nothing)=

* Úplná synchronizácia nenačíta nič, alebo iba jedlo

**Úplná synchronizácia** preberá iba dáta, ktoré do Nightscoutu zapísalo hlavné zariadenie **AAPS** (pozrite [Čo hlavné zariadenie preberá z Nightscoutu](#client-master-control-hardened-mode)). Ak žiadne také dáta nenájde, v logu NSClient je „*No records of an AAPS master found, only food is taken*“ (nenašli sa žiadne záznamy hlavného zariadenia AAPS, preberá sa iba jedlo). Stane sa to, keď vaše dáta zapísali iné aplikácie alebo boli zapísané cez staré API v1 Nightscoutu. Ak chcete prevziať všetko, čo je v Nightscoute, vložte prázdny súbor s názvom `full_sync_all` (bez prípony) do podpriečinka `extra` vo vašom AAPS priečinku (zvyčajne `AAPS/extra`) a spustite **Úplnú synchronizáciu** znova. **AAPS** súbor použije pre túto jednu úplnú synchronizáciu a potom ho vymaže.

* Ak máte stále problém...

Skontrolujte veľkosť svojej databázy v MongoDB (alebo cez plugin database size v Nightscoute). Ak používate bezplatnú verziu (free tier) MongoDB, 496 MB znamená, že je plná a treba ju vyčistiť. [Podľa tohto návodu Nightscoutu skontrolujte veľkosť svojej databázy a vymažte dáta](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Skôr než vymažete dáta z databázy, a ak ste to ešte nenastavili, zvážte darovanie svojich dát AAPS projektu Open Humans (na výskum). Pokyny nájdete na [stránke nastavenia OpenHumans](../SupportingAaps/OpenHumans.md).