# Nightscout

(Nightscout-security-considerations)=

## Bezpečnostné hľadiská

Nightscout je reportovací a monitorovací server **AAPS**: **AAPS** doň nahráva vaše údaje a vy alebo vaši opatrovatelia si ich pozeráte na webovej stránke Nightscoutu alebo v aplikáciách pre sledujúcich. Obsahuje vaše zdravotné údaje, profily a ošetrenia, preto sa oplatí premyslieť zabezpečenie vašej stránky Nightscout.

V **AAPS** 4 vzdialené ovládanie neprebieha cez webovú stránku Nightscoutu. Ošetrenia alebo ciele zapísané priamo do Nightscoutu **AAPS** **nepoužije** (pozrite [Čo hlavné zariadenie preberá z Nightscoutu](#client-master-control-hardened-mode)). Vzdialené príkazy namiesto toho prichádzajú zo spárovaného **AAPSClient** – pozrite [Ovládanie Master ↔ Client](#client-master-control).

Ak používate Nightscout ako zdroj glykémie pre AAPS, buďte maximálne opatrní.

### Nastavenia Nightscout

Verejný prístup k vášmu Nightscoutu môžete zakázať pomocou [autentizačných rolí](https://nightscout.github.io/nightscout/security): svoju URL zdieľajte iba s tokenom `readable`, nikdy nie s tokenom `admin`.

`API_SECRET` v Nightscoute je hlavné heslo vašej stránky: nezdieľajte ho verejne.

(Nightscout-aaps-settings)=

### Nastavenia AAPS

Od **AAPS** 4.0.2 nie sú žiadne nastavenia pre to, čo **AAPS** do Nightscoutu posiela alebo čo z neho preberá:

* **AAPS** nahráva do Nightscoutu všetky svoje dáta vrátane glykémií. Ak je vaším zdrojom glykémie Nightscout, glykémia sa znova nenahráva.
* **AAPS** preberá z Nightscoutu iba glykémiu (keď je vaším zdrojom glykémie Nightscout), zoznam jedál a dáta **Úplnej synchronizácie** (iba to, čo zapísalo hlavné zariadenie **AAPS**). Zmeny profilu, ošetrenia a dočasné ciele zadané v Nightscoute sa nepoužívajú.

Podrobnosti nájdete v časti [Čo hlavné zariadenie preberá z Nightscoutu](#client-master-control-hardened-mode).

### Ďalšie nastavenia zabezpečenia

Telefón udržujte aktualizovaný, ako je opísané v časti [Bezpečnosť na prvom mieste](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Manuálne nastavenie Nightscoutu

Predpokladáme, že stránku Nightscout už máte. Ak nie, úplný návod na nastavenie nájdete na stránke [Nightscout](http://nightscout.github.io/nightscout/new_user/). Nasledujúce pokyny sú nastavenia, ktoré budete musieť pridať aj na svoju stránku Nightscout. Vaša stránka Nightscout musí mať aspoň verziu 15.0.9 (pre **AAPS** 4.0.2 a novšie), preto skontrolujte, že používate [najnovšiu verziu](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), inak sa v aplikácii AAPS zobrazí chybové hlásenie.

* [Upravte svoje premenné](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Pridajte alebo upravte premenné takto:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Na [sledovanie pumpy](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring) môžete nastaviť rôzne alarmy, odporúčame najmä alarm na percento batérie: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Uložte úpravy. Váš Nightscout by teraz mal zobrazovať rámčeky s údajmi. Ak chcete, aby sa zobrazovali vždy, pridajte ich do `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Rámčeky s údajmi v Nightscoute](../images/nightscout1.png)

## Nightscout ako platený SaaS (softvér ako služba)

Na nastavenie premenných použite webové rozhranie dodávateľa. V prípade potreby kontaktujte podporu dodávateľa.