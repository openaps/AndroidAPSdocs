(Troubleshooting-NSClient-troubleshooting-nsclient)=

# Усунення проблем з NSClient

NSClient потребує стабільного зв’язку з Nightscout. Нестабільне з’єднання призводить до помилок синхронізації та великого використання мобільних даних.

Якщо ніхто не стежить за вами в Nightscout, ви можете призупинити NSClient, щоб заощадити заряд батареї, або налаштувати NSClient так, щоб він підключався лише через Wi-Fi та/або під час заряджання.

* Як виявити нестабільне з’єднання?

Відкрийте екран NSClient (**Конфігурація** > **Звʼязок** > **NSClientV3** > **Відкрити плагін**) і стежте за полем **Статус** та журналом. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. Якщо ви бачите багато повторних підключень, значить, є проблема.

* Перезапуск

Спочатку перезапустіть Nightscout, а потім телефон, щоб перевірити, чи проблема залишається.

Якщо ваш Nightscout розміщено на Heroku, ви можете перезапустити Nightscout так: увійдіть у Heroku, натисніть на назву вашого застосунку nightscout, відкрийте меню «More», потім виберіть «Restart all dynos».

Для інших хостингів дотримуйтеся документації вашого хостингу.

* Проблеми з телефоном

Android може перевести ваш телефон у режим сну. Перевірте, чи є в налаштуваннях живлення телефону виняток для AAPS, щоб він міг постійно працювати у фоновому режимі.

Перевірте NSClient ще раз у місці з сильним сигналом мережі.

Спробуйте інший телефон.

* Nightscout

Якщо ваш сайт розміщено на Azure: багато людей помітили, що проблеми зі з’єднанням зменшилися після переходу на Heroku.

Обхідний шлях для проблем зі з’єднанням в Azure: в Application settings встановіть HTTP protocol на 2.0, а Websockets на ON

    {admonition} Віддалене керування потребує websockets
    :class: important
    Websockets **обовʼязкові** для віддаленого керування з **AAPSClient**, на обох телефонах. The main phone uses one only while **Allow client control** is on. Якщо з'єднання websocket постійно розривається, віддалене керування не працює. Синхронізація даних і далі працює, але повільніше. Ваш хостинг Nightscout має підтримувати websockets.

* Немає даних ГК з Nightscout

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* Якщо помилка все ще є...

Перевірте розмір вашої бази даних у MongoDB (або за допомогою плагіна розміру бази даних у Nightscout). Якщо ви використовуєте безкоштовний тариф MongoDB, 496 МБ означає, що база даних заповнена і її треба очистити. [Дотримуйтеся цих інструкцій Nightscout, щоб перевірити розмір бази даних і видалити з неї дані](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

Перш ніж видаляти дані з бази даних, подумайте про те, щоб передати ваші дані AAPS у проєкт Open Humans (для досліджень), якщо ви ще цього не налаштували. Інструкції є на [сторінці налаштування OpenHumans](../SupportingAaps/OpenHumans.md).