# Nightscout

(Nightscout-security-considerations)=

## Съображения за сигурност

Nightscout е сървърът за отчети и наблюдение на **AAPS**: **AAPS** качва данните ви в него, а вие или вашите болногледачи ги разглеждате на уебсайта на Nightscout или в приложения за последователи. В него се пазят вашите медицински данни, профили и лечения, затова си струва да помислите как да защитите уебсайта си на Nightscout.

В **AAPS** 4 дистанционното управление не минава през уебсайта на Nightscout. Лечения или цели, въведени директно в Nightscout, **не се прилагат** от **AAPS** (вижте [Какво взема главният телефон от Nightscout](#client-master-control-hardened-mode)). Вместо това дистанционните команди идват от сдвоено приложение **AAPSClient** – вижте [Контрол Master ↔ Client](#client-master-control).

Бъдете изключително внимателни, ако използвате Nightscout като източник на данни за КЗ в AAPS.

### Настройки на Nightscout

Можете да забраните публичния достъп до вашия сайт на Nightscout чрез [роли за удостоверяване](https://nightscout.github.io/nightscout/security): споделяйте адреса (URL) си само с токен `readable` (само за четене), никога с токен `admin`.

`API_SECRET` на Nightscout е главната парола на вашия сайт: не я споделяйте публично.

(Nightscout-aaps-settings)=

### Настройки на AAPS

От **AAPS** 4.0.2 няма настройки за това какво **AAPS** изпраща към Nightscout или взема от него:

* **AAPS** качва всичките си данни в Nightscout, включително КЗ. Ако Nightscout е вашият източник на КЗ, КЗ не се качва отново.
* **AAPS** взема от Nightscout само КЗ (когато Nightscout е вашият източник на КЗ), списъка с храни и данните от **Пълна синхронизация** (само това, което главен телефон с **AAPS** е записал). Промени на профила, лечения и временни цели, въведени в Nightscout, не се използват.

Вижте [Какво взема главният телефон от Nightscout](#client-master-control-hardened-mode) за подробностите.

### Допълнителни настройки за сигурност

Поддържайте телефона си актуален, както е описано в [раздела за безопасност](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Ръчна настройка на Nightscout

Предполага се, че вече имате сайт на Nightscout. Ако нямате, посетете страницата на [Nightscout](http://nightscout.github.io/nightscout/new_user/) за пълни инструкции за настройка. Инструкциите по-долу са настройки, които също трябва да добавите във вашия сайт на Nightscout. Вашият сайт на Nightscout трябва да е поне версия 15.0.9 (за **AAPS** 4.0.2 и по-нови версии), затова проверете дали използвате [най-новата версия](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), иначе ще получите съобщение за грешка в приложението AAPS.

* [Редактирайте променливите си](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Добавете или редактирайте променливите така:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Можете да зададете различни аларми за [наблюдение на помпата](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring). Особено се препоръчва аларма за % на батерията: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Запишете промените. Сега вашият сайт на Nightscout трябва да може да показва „хапчетата“ (pills). Можете да ги направите видими по подразбиране, като ги добавите в `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![„Хапчета“ (pills) в Nightscout](../images/nightscout1.png)

## Nightscout като платена услуга SaaS (Software as a Service – софтуер като услуга)

Задайте променливите чрез уеб интерфейса на доставчика. При нужда се свържете с отдела за поддръжка на доставчика.