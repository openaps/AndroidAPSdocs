# Nightscout

(Nightscout-security-considerations)=

## Питання безпеки

Nightscout – це сервер звітів і моніторингу для **AAPS**: **AAPS** вивантажує туди ваші дані, а ви або ваші доглядачі переглядаєте їх на сайті Nightscout або в застосунках для стеження. Там зберігаються ваші медичні дані, профілі та записи терапії, тому варто подумати про захист вашого сайту Nightscout.

В **AAPS** 4 віддалене керування не проходить через сайт Nightscout. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). Натомість віддалені команди надходять зі спареного **AAPSClient** — див. [Керування «основний телефон ↔ клієнт»](#client-master-control).

Будьте дуже обережні, якщо використовуєте Nightscout як джерело даних ГК для AAPS.

### Налаштування Nightscout

Ви можете заборонити публічний доступ до свого сайту Nightscout за допомогою [ролей автентифікації](https://nightscout.github.io/nightscout/security): діліться своєю URL-адресою лише з токеном `readable`, ніколи з токеном `admin`.

`API_SECRET` Nightscout – це головний пароль вашого сайту: не публікуйте його.

(Nightscout-aaps-settings)=

### Налаштування AAPS

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Інші налаштування безпеки

Оновлюйте свій телефон, як описано в [розділі про безпеку](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Ручне налаштування Nightscout

Тут вважається, що у вас уже є сайт Nightscout. Якщо ні, відкрийте сторінку [Nightscout](http://nightscout.github.io/nightscout/new_user/) з повними інструкціями з налаштування. Нижче наведено налаштування, які вам також потрібно додати на ваш сайт Nightscout. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Змініть свої змінні](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Додайте або змініть змінні так:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Можна налаштувати різні сповіщення для [моніторингу помпи](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring), особливо радимо сповіщення про заряд батареї у %: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Збережіть зміни. Тепер ваш сайт Nightscout має показувати «таблетки» (pills). Щоб вони показувалися за замовчуванням, додайте їх у `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Таблетки (pills) Nightscout](../images/nightscout1.png)

## Nightscout як платна послуга SaaS (програмне забезпечення як послуга)

Задайте змінні у вебінтерфейсі постачальника. За потреби зверніться до служби підтримки постачальника.