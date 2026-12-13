(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Řešení problémů s NSClientem

NSClient je závislý na stabilní komunikaci s Nightscoutem. Nestabilní připojení vede k chybám synchronizace a velké spotřebě dat.

Pokud vás v Nightscoutu nikdo nesleduje, můžete NSClient pozastavit a šetřit tak baterii telefonu. Můžete také nastavit, aby se NSClient připojoval pouze při připojení k Wi-Fi a/nebo během nabíjení.

* Jak zjistit, že je spojení nestabilní?

Otevřete obrazovku NSClient (**Konfigurace** > **Komunikace** > **NSClientV3** > **Otevřít plugin**) a sledujte **Stav** a log. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Pokud vidíte hodně opětovných připojení, je se spojením problém.

* Restart

Jako první krok restartujte Nightscout a potom telefon, abyste zjistili, jestli problém trvá.

Pokud máte Nightscout hostovaný na Heroku, můžete ho restartovat takto: Přihlašte se do Heroku, klikněte na jméno své nightscoutí aplikace, klikněte na nabídku 'More' a pak na 'Restart all dynos'.

Pokud máte Nightscout hostovaný jinde, postupujte dle dokumentace k vašemu hostingu.

* Problémy s telefonem

Android může váš telefon přepínat do režimu spánku. Zkontrolujte, zda má AAPS ve vašem telefonu v nastavení napájení výjimku, aby mohla stále běžet na pozadí.

Odzkoušejte NSClient znovu na místě, kde budete mít silný signál.

Zkuste jiný telefon.

* Nightscout

Pokud máte Nightscout hostovaný na Azure, tak spoustě lidí pomohl při problémech s připojením jeho přesun na Heroku.

Problémy s připojením do Azure lze také vyřešit nastavením HTTP protokolu na verzi 2.0 a zapnutím Websockets v Aplikačním nastavení

    {admonition} Vzdálené ovládání potřebuje websockety
    :class: important
    Websockety jsou pro vzdálené ovládání z **AAPSClient** **povinné**, a to na obou telefonech. The main phone uses one only while **Allow client control** is on. Pokud se spojení přes websockety stále přerušuje, vzdálené ovládání nefunguje. Synchronizace dat funguje dál, ale pomaleji. Váš hosting Nightscoutu musí websockety podporovat.

* Žádné hodnoty glykémie z Nightscoutu

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Pokud se vám stále zobrazuje chyba...

Zkontrolujte velikost své databáze v MongoDB (nebo pomocí pluginu pro velikost databáze v Nightscoutu). Pokud v MongoDB používáte bezplatnou úroveň (free tier), 496 MB znamená, že je databáze plná a je potřeba ji vyčistit. [Podle tohoto návodu Nightscoutu zkontrolujte velikost své databáze a smažte z ní data](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Než data z databáze smažete, zvažte, zda (pokud jste to ještě neudělali) nedarovat svá data z AAPS projektu Open Humans (pro výzkum). Návod najdete na stránce [Open Humans Uploader](../SupportingAaps/OpenHumans.md).