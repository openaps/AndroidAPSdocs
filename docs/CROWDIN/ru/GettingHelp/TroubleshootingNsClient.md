(Устранение неполадок - NSClient-устранение неполадок - nsclient)=

# Устранение неполадок NSClient

Для правильной работы AAPSClient требуется стабильное соединение с сайтом Nightscout. Нестабильная связь приводит к ошибкам синхронизации и высокой интенсивности использования данных.

Если никто не следит за вами на Nightscout - вы можете приостановить AAPSClient для экономии заряда аккумулятора или вы можете настроить NSClient таким образом, чтобы он подключался только по Wi-Fi и/или во время зарядки.

* Как обнаружить нестабильную связь?

Откройте экран NSClient (**Конфигурация** > **Связь** > **NSClientV3** > **Открыть модуль**) и следите за полем **Статус** и журналом. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Если вы видите много повторных попыток соединения, то это свидетельство проблем со связью.

* Перезапуск

Сначала перезапустите Nightscout, а затем телефон, чтобы понять, остается ли проблема.

Если Nightscout размещен на Heroku, вы можете перезапустить Nightscout так: зайдите в Heroku, нажмите на имя приложения, нажмите в меню «More», затем «Restart all dynos».

На других хостингах следуйте документации хостинга.

* Проблемы с телефоном

Android может перевести телефон в спящий режим. Убедитесь, что AAPS в опциях питания имеет разрешение на постоянную работу в фоновом режиме.

Проверьте Клиент NS заново, находясь в зоне с хорошим уровнем сигнала.

Попробуйте другой телефон.

* Nightscout

Если ваш сайт размещен на Azure: Многие люди обнаружили, что проблемы подключения уменьшились после перехода на Heroku.

Для решения проблем подключения в Azure необходимо ВКЛЮЧИТЬ в настройках приложения HTTP протокол 2.0 и Websockets

    {admonition} Для удаленного управления нужны websockets
    :class: important
    Websockets **обязательны** для удаленного управления из **AAPSClient**, на обоих телефонах. The main phone uses one only while **Allow client control** is on. Если соединение websocket постоянно обрывается, удаленное управление не работает. Синхронизация данных при этом работает, но медленнее. Ваш хостинг Nightscout должен поддерживать websockets.

* Нет данных ГК из Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Если все еще приходят сообщения об ошибке...

Проверьте размер вашей базы данных в MongoDB (или через плагин размера базы данных в NS). Если вы используете бесплатный платежный план в MongoDB, то 496MB означает, что база заполнена и ее следует очистить. [Следуйте этим инструкциям Nightscout, чтобы проверить размер базы данных и удалить лишние данные](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Перед очисткой базы данных, если вы еще этого не сделали, подумайте о передаче своих данных AAPS в проект Open Humans (для исследований). Инструкции находятся на странице конфигурации [OpenHumans](../SupportingAaps/OpenHumans.md).