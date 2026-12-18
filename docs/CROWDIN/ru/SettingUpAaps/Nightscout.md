# Nightscout

(Nightscout-security-considerations)=

## Вопросы безопасности

Nightscout – это сервер отчетности и мониторинга для **AAPS**: **AAPS** загружает туда ваши данные, а вы или ваши опекуны смотрите их на сайте Nightscout или в приложениях для фолловеров. На нем хранятся ваши медицинские данные, профили и терапия, поэтому стоит подумать о защите вашего сайта Nightscout.

В **AAPS** 4 удаленное управление не идет через сайт Nightscout. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). Вместо этого удаленные команды приходят из сопряженного **AAPSClient** – смотрите [Управление «основной телефон ↔ клиент»](#client-master-control).

Будьте предельно осторожны, если используете Nightscout как источник данных ГК для AAPS.

### Nightscout settings

Доступ посторонних к сайту Nightscout может быть запрещен при помощи [ролей верификации](https://nightscout.github.io/nightscout/security): делитесь своим URL-адресом с token (маркером) `для чтения`, но не `для администрирования`.

`API_SECRET `для Nightscout является главным паролем вашего сайта: не делитесь им публично.

(Nightscout-aaps-settings)=

### Настройки AAPS

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Дополнительные параметры защиты

Поддерживайте ПО телефона в актуальном состоянии как это описано в разделе [безопасность на первом месте](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Установка Nightscout вручную

Предполагается, что у вас уже есть сайт Nightscout. Если нет, полные инструкции по настройке смотрите на странице [Nightscout](http://nightscout.github.io/nightscout/new_user/). Ниже приведены настройки, которые вам также нужно добавить на ваш сайт Nightscout. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Редактирование переменных](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Добавьте или измените переменные следующим образом:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * ` DEVICESTATUS_ADVANCED ` = ` true `
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Для [ мониторинга помпы ](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring) можно задать различные оповещения, в частности, рекомендуется % заряда батареи: 
    * ` PUMP_WARN_BATT_P ` = ` 51 `
    * ` PUMP_URGENT_BATT_P ` = ` 26 ` 

* Сохраните изменения. Ваш сайт Nightscout теперь должен разрешитьотображение таблеток. Можно принудительно отобразить их по умолчанию, добавив их в `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Таблетки Nightscout](../images/nightscout1.png)

## Nightscout как оплачиваемый SaaS (Software в качестве услуги)

Используйте веб-интерфейс поставщика сервиса для внесения переменных. При необходимости свяжитесь со службой поддержки поставщика.