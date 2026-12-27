(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Řešení problémů s NSClientem

NSClient je závislý na stabilní komunikaci s Nightscoutem. Nestabilní připojení vede k chybám synchronizace a velké spotřebě dat.

Pokud vás v Nightscoutu nikdo nesleduje, můžete NSClient pozastavit a šetřit tak baterii telefonu. Můžete také nastavit, aby se NSClient připojoval pouze při připojení k Wi-Fi a/nebo během nabíjení.

* Jak zjistit, že je spojení nestabilní?

Otevřete obrazovku NSClient (**Konfigurace** > **Komunikace** > **NSClientV3** > **Otevřít plugin**) a sledujte **Stav** a log. Dokud se používá websocket (na **AAPSClient** vždy; na hlavním telefonu, když je zapnuté **Povolit ovládání z klienta** nebo je zdrojem glykémie Nightscout), měl by stav zůstat „connected“ (připojeno) a v záznamu by neměly být skoro žádné zprávy o opětovném připojení. Bez websocketu kontroluje hlavní telefon Nightscout každých 5 minut. Pokud vidíte hodně opětovných připojení, je se spojením problém.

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
    Websockety jsou pro vzdálené ovládání z **AAPSClient** **povinné**, a to na obou telefonech. Hlavní telefon ho používá, jen když je zapnuté **Povolit ovládání z klienta**. Pokud se spojení přes websockety stále přerušuje, vzdálené ovládání nefunguje. Synchronizace dat funguje dál, ale pomaleji. Váš hosting Nightscoutu musí websockety podporovat.

* Žádné hodnoty glykémie z Nightscoutu

Pokud se **AAPS** připojuje k Nightscoutu správně, ale glykémie se zobrazuje jako N/A: zkontrolujte, že je v **Konfigurace** → **Zdroj glykémie** vybraná **Glykémie z NS**. Jen tehdy přebírá **AAPS** glykémii z Nightscoutu.

(troubleshooting-nsclient-full-sync-nothing)=

* Plná synchronizace nenačte nic, nebo jen potraviny

**Plná synchronizace** přebírá jen data, která do Nightscoutu zapsalo hlavní zařízení **AAPS** (viz [Co hlavní zařízení přebírá z Nightscoutu](#client-master-control-hardened-mode)). Pokud žádná taková data nenajde, je v záznamu NSClient „*No records of an AAPS master found, only food is taken*“ (nenalezeny žádné záznamy hlavního zařízení AAPS, přebírají se jen potraviny). To se stane, když vaše data zapsaly jiné aplikace nebo byla zapsána přes staré API v1 Nightscoutu. Chcete-li převzít vše, co je v Nightscoutu, vložte prázdný soubor s názvem `full_sync_all` (bez přípony) do podsložky `extra` ve vašem adresáři AAPS (obvykle `AAPS/extra`) a spusťte **Plnou synchronizaci** znovu. **AAPS** soubor použije pro tuto jednu plnou synchronizaci a pak ho smaže.

* Pokud se vám stále zobrazuje chyba...

Zkontrolujte velikost své databáze v MongoDB (nebo pomocí pluginu pro velikost databáze v Nightscoutu). Pokud v MongoDB používáte bezplatnou úroveň (free tier), 496 MB znamená, že je databáze plná a je potřeba ji vyčistit. [Podle tohoto návodu Nightscoutu zkontrolujte velikost své databáze a smažte z ní data](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Než data z databáze smažete, zvažte, zda (pokud jste to ještě neudělali) nedarovat svá data z AAPS projektu Open Humans (pro výzkum). Návod najdete na stránce [Open Humans Uploader](../SupportingAaps/OpenHumans.md).