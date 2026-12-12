(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Отстраняване на неизправности с NSClient

NSClient разчита на стабилна комуникация с Nightscout. Нестабилната връзка води до грешки при синхронизацията и до голям пренос на данни.

Ако никой не ви следи в Nightscout, можете да поставите NSClient на пауза, за да пестите батерията, или да настроите NSClient да се свързва само при Wi-Fi и/или по време на зареждане.

* Как да разпознаете нестабилна връзка?

Отворете екрана на NSClient (**Конфигурация** > **Комуникация** > **NSClientV3** > **Отвори плъгин**) и следете **Статус** и дневника (log). While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Ако виждате много повторни свързвания, значи има проблем.

* Рестарт

Като първа стъпка рестартирайте Nightscout, а след това телефона, за да видите дали проблемът остава.

Ако вашият Nightscout се хоства в Heroku, можете да рестартирате Nightscout така: влезте в Heroku, натиснете името на приложението си за Nightscout, натиснете менюто „More“, а след това „Restart all dynos“.

При други доставчици на хостинг, моля, следвайте тяхната документация.

* Проблеми с телефона

Android може да постави телефона ви в режим на заспиване. Проверете дали в опциите за захранване на телефона има изключение за AAPS, което му позволява да работи постоянно във фонов режим.

Проверете NSClient отново на място със силен сигнал на мрежата.

Опитайте с друг телефон.

* Nightscout

Ако сайтът ви се хоства в Azure, много хора забелязват, че проблемите с връзката намаляват след преминаване към Heroku.

Начин да заобиколите проблемите с връзката в Azure е в Application settings да зададете HTTP protocol на 2.0 и Websockets на ON

    {admonition} Отдалеченият контрол изисква websockets
    :class: important
    Websockets са **задължителни** за отдалечен контрол от **AAPSClient** и на двата телефона. The main phone uses one only while **Allow client control** is on. Ако връзката през websocket постоянно прекъсва, отдалеченият контрол не работи. Синхронизацията на данните продължава да работи, но по-бавно. Хостингът на вашия Nightscout трябва да поддържа websockets.

* Няма стойности на КЗ от Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Ако все още получавате грешка...

Проверете размера на базата данни в MongoDB (или чрез плъгина за размер на базата данни в Nightscout). Ако използвате безплатния план на MongoDB, 496 MB означава, че базата е пълна и трябва да се изчисти. [Следвайте тези указания на Nightscout, за да проверите размера на базата данни и да изчистите данни](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Преди да изчистите данни от базата и ако още не сте го направили, обмислете да дарите данните си от AAPS на проекта Open Humans (за научни изследвания). Указанията са на [страницата за настройка на OpenHumans](../SupportingAaps/OpenHumans.md).