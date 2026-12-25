
# Примечания к изменениям в версиях

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Чтобы обновиться до новой версии, следуйте инструкциям в [руководстве по обновлению](UpdateToNewVersion.md). Раздел устранения неполадок на странице руководства по обновлению также описывает самые частые трудности при обновлении **AAPS**.

```{admonition} Upgrading from AAPS v3?
:class: tip
Важные изменения в поведении — функции, которые были перемещены, переименованы или удалены, — см. на странице [Что изменилось в AAPS v4](V4Changes.md).
```

Когда доступно новое обновление, вы получите такое уведомление:

![Update info](../images/AAPS_LoopDisable90days.png)

Если вы не обновитесь до даты окончания срока действия, **AAPS** перейдет в режим открытого цикла.

Даты окончания поддержки версий AAPS см. на странице [Окончание поддержки](EndOfLife.md).

**Не игнорируйте это уведомление.** Новые версии **AAPS** содержат важные исправления безопасности. Поэтому каждый пользователь **AAPS** должен как можно скорее обновиться до последней версии. Это попытка повысить безопасность каждого пользователя **AAPS** и всего сообщества DIY. Спасибо за понимание.

(maintenance-android-version-aaps-version)=

## Версия Android и версия AAPS

Если на вашем смартфоне версия Android старше Android 12, вы не сможете использовать AAPS v3.4 и новее, так как нужен как минимум Android 12.

Чтобы пользователи более старой версии Android могли применять старые версии AAPS для них была изменена только проверка версий. Никаких других улучшений не включено.

Найдите свою версию Android в таблице ниже и используйте подходящую версию **AAPS**. Код скачивается с <https://github.com/nightscout/AndroidAPS> из указанной ветки.

| Ваша версия Android | Какую версию AAPS использовать | Ветка для скачивания                                              |
| ------------------- | ------------------------------ | ----------------------------------------------------------------- |
| Android 12 and up   | Последняя версия               | [master](https://github.com/nightscout/AndroidAPS) (по умолчанию) |
| Android 11          | **3.3.2.1**                    | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1)  |
| Android 9, 10       | **3.2.0.4**                    | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4)  |
| Android 8           | **2.8.2.1**                    | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1)  |
| Android 7           | **2.6.2**                      | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)      |

## Версия WearOS

- Для AAPS нужна WearOS 3.0, 3.2 или 3.5 (Android 11, API level 30) или новее. Часы с WearOS 2 не поддерживаются.

```{tip}
WearOS 5, API level 34 (Android 14) имеет [ограничения](#BuildingAapsWearOs-WearOS5).
```

Версии с заголовком — последний выпуск для каждой версии Android (см. таблицу выше). Остальные выпуски идут между ними, с их описанием или ссылкой на него на GitHub.

(latestrelease)=

(version402)=

## Версия 4.0.2

Release date: XX-12-2026

4.0.2 changes how the main phone uses Nightscout. Please read [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only) before you update.

Для версии 4.0.2 нужен **Nightscout 15.0.9** или новее. Сначала обновите Nightscout, см. [Продукты синхронизируются через Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
The main phone no longer takes treatments, temp targets, profile changes or running mode changes that were entered on the Nightscout website or in other apps. To make changes from another phone, use a paired [AAPSClient](../RemoteFeatures/ClientMasterControl.md) and turn on **Allow client control** on the main phone.
```

**Изменено**

- Nightscout @MilosKozak:
  - The main phone always uploads all its data, BG included. The settings for upload, for receiving data from Nightscout and for websockets are removed ([Preferences](#Preferences-nsclient-synchronization))
  - The main phone takes from Nightscout only BG (when Nightscout is the BG source), the food list and the data of a Full sync. What was called hardened mode is now always on ([What the master takes from Nightscout](#client-master-control-hardened-mode))
  - **Allow client control** is off by default, also in Simple Mode. It is in **Manage → Authorized clients** and in the NSClient settings. A main phone with paired clients keeps it on
  - The main phone keeps a websocket open only while client control is on or Nightscout is the BG source; otherwise it checks Nightscout every 5 minutes
  - Full sync takes only the data that an AAPS master wrote. The file `full_sync_all` in `AAPS/extra` makes one Full sync take everything ([Troubleshooting NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - A notification explains the change once after the update, on the main phone and on AAPSClient
  - Необходим Nightscout 15.0.9 или новее. При более старой версии Nightscout AAPS показывает уведомление ([Продукты синхронизируются через Nightscout](#v4changes-food-sync))
- Продукты @MilosKozak:
  - Продукт, добавленный или измененный в Nightscout, попадает в AAPS без полной синхронизации (#5675)
  - Основной телефон загружает свои изменения продуктов в Nightscout. Сопряженный AAPSClient с ролью «Опекун» изменяет продукты через основной телефон ([Продукты синхронизируются через Nightscout](#v4changes-food-sync))
- [Scenes](../DailyLifeWithAaps/Scenes.md): the profile percentage of a running scene moves in steps of 5 @MilosKozak

**Участники**

@MilosKozak

Полный список изменений: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Версия 4.0.1

Дата выпуска: 30-11-2026

4.0.1 is mostly a fix release for 4.0.0. Please update.

**New**

- [Main screen](#the-homescreen): a calmer design. BG stays at the top, basal, SMBs and treatments are drawn on the BG graph, quieter lines and a dotted grid @MilosKozak
- [Global search](../DailyLifeWithAaps/GlobalSearch.md): recent searches, each can be deleted @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (outside the US) through the Notification Reader @BernhardRo
- xDrip: the Libre 3 source is recognized as Libre 3 @ahaarrestad
- [Statistics](../Maintenance/Reviewing.md): eA1c and GMI also in mmol/mol; PGR uses the formula of the paper @MilosKozak
- Pumps: a pump that does not answer any more can be removed @MilosKozak
- DanaR: low reservoir option @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Prime/Fill is back @MilosKozak
- [Scenes](../DailyLifeWithAaps/Scenes.md): temp target in the Sleep template @MilosKozak
- Language: Hebrew added @MilosKozak

**Fixes**

- Pumps @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: a bolus, temp basal or extended bolus whose answer was lost is checked on the pump, and a stopped bolus counts only what was given
  - Dana RS/i: pairing no longer fails on an old bond or a second pump check answer
  - Omnipod DASH: a bolus of 16.15 U is no longer refused
  - Profile write: a write the pump did not do is not reported as done
  - [Insulin change](../AdvancedOptions/InsulinConcentration.md): alarm, and no doses, until the pump has the new concentration
  - Combo: every pump error lockout ends after its timeout
- [Carelevo](../CompatiblePumps/CareLevo.md): the insulin fill guide uses 1 mL, as in the official app @Kisu-Choi
- Loop and calculation @MilosKozak:
  - [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md): a TDD of 0 no longer stops the loop
  - An error in a graph step or in the AMA log no longer skips the loop run
  - AutoISF: the SMB delivery ratio BG range is shown in the profile unit
  - Autotune: fixes for extended boluses, days with no glucose, and ISF points with no insulin acting
- Nightscout and clients @MilosKozak:
  - One bad treatment no longer stops the sync, and "no end" durations stay
  - A space in the Nightscout address no longer crashes the app
  - An upgraded AAPSClient keeps the DIA of its records
  - A client that stopped uploading no longer shows its last battery level
  - The reservoir can be "unknown", instead of 0, on Nightscout, the watch and in automation
- Protection and settings @MilosKozak:
  - One prompt for all requests, the master password always works, fingerprint is asked again when the system stopped it
  - Settings store: safer writes and Keystore handling
  - Switching a plugin asks for the settings password, also from search (see [Configuration](../SettingUpAaps/ConfigBuilder.md))
  - SMS Communicator stays enabled after an upgrade from 3.x
  - Import: the insulin of a 3.x backup is added to the insulin list
- Notifications: the sound stops when an urgent alarm without actions is swiped away @jbr7rr
- Automation: a new glucose condition starts at the lowest value, and a pick in the trigger editor is shown at once @sashasochka @olorinmaia
- Graphs: the graphs below BG follow the BG zoom also with little history @olorinmaia; the newest reading is no longer missing @MilosKozak
- Site picker: the location names are translated @olorinmaia
- Main screen: status level colours, input buttons with scrolling, Samsung Now bar text @premnirmal
- No white flash between screens @mcnelson
- NS food: a decimal value no longer loses the whole food list @Philoul
- Right-to-left languages: graphs stay left to right, the delta keeps its sign in front @MilosKozak
- BG values are rounded, not truncated @MilosKozak
- Many smaller fixes on the screens: short windows, long names, landscape, light theme @MilosKozak
- Translations: thanks to all translators on Crowdin

**Участники**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Полный список изменений: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Версия 4.0.0**

Дата выпуска: 31-10-2026

**Новые функции**

- Новый интерфейс: приложение для телефона переписано на Jetpack Compose @MilosKozak
- [Глобальный поиск](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Переход на Kotlin Multiplatform, клиент для Windows, Mac, Linux (компьютер) и iOS @MilosKozak
- [Сценарии](../DailyLifeWithAaps/Scenes.md): сохраните набор действий и запускайте их вместе @MilosKozak
- [Управление «основной телефон ↔ клиент»](../RemoteFeatures/ClientMasterControl.md): отправка команд с телефона-клиента на основной телефон @MilosKozak
  - [Роли клиентов](#client-master-control-roles): Только чтение, Питание, Опекун или Администратор для каждого клиента @MilosKozak
  - [Защищенный режим](#client-master-control-hardened-mode): при включенном управлении с клиентов основной телефон принимает изменения только от сопряженных клиентов @MilosKozak
  - Сопряжение с помощью QR-кода, который также настраивает Nightscout на клиенте, или с помощью PIN-кода; секрет сопряжения заменяется сразу после сопряжения @MilosKozak
  - [Собственный токен Nightscout](#client-master-control-own-token) для каждого клиента, только с теми правами, которые нужны клиенту @MilosKozak
- Поддержка [концентрации инсулина](../AdvancedOptions/InsulinConcentration.md) (U200, U500) в помпах, мастере болюса и профилях @Philoul @MilosKozak
- Управление инсулинами: каталог инсулинов, короткие имена, выбор в профиле и мастере болюса @Philoul
- Модуль калибровки @MilosKozak
- [Сглаживание](../CompatibleCgms/SmoothingBloodGlucoseData.md): Unscented Kalman Filter (UKF) @piecycle
- Новые [действия автоматизации](#automations-automation-action): **Изменить сглаживание** @olorinmaia, а также **Запустить**, **Включить** или **Отключить сценарий** @MilosKozak
- [Места установки](#Aapsscreens-site-rotation): учет и чередование мест установки @Philoul @MilosKozak
- Переработка [Autotune](../AdvancedOptions/Autotune.md) @Philoul
- Новые [виджеты](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- Специальные возможности: приложение для телефона работает с программой чтения с экрана — названия элементов управления, озвучивание статуса, описания графиков и заголовки для быстрого просмотра @MilosKozak
- [Импорт настроек](../Maintenance/ExportImportSettings.md): можно сохранить настройки помпы @MilosKozak
- Постоянное уведомление использует живые обновления Android (Live Updates), с поддержкой Samsung Now bar и показом дельты @premnirmal
- График ГК: [нажмите и удерживайте](#aaps-screens-graph-press-and-hold), чтобы увидеть значения в момент измерения, на каждом графике главного экрана @t1dude @olorinmaia
- Улучшена производительность @MilosKozak
- Автоматические растянутые углеводы (eCarbs) в мастере болюса @MilosKozak

**Новые устройства**

- **CareLevo**: новый [драйвер помпы](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**: поддержка @MilosKozak
- **Instara**: новый источник CGM @leohunt

**Улучшения драйверов помп**

- Переработаны экраны помпы для Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn и Equil @MilosKozak
- **Omnipod DASH**: коды Ref как на PDM и понятные описания ошибок, компенсация дрейфа всегда включена, более точная информация о типе болюса @nl-ruud
- **Omnipod**: жесткая дата окончания для Dash & Eros @mcnelson
- **DanaR, RS**: эмулятор помпы для тестирования @MilosKozak
- **Equil**: эмулятор помпы для тестирования @MilosKozak
- Много исправлений для помп и цикла @MilosKozak и другие

**Wear OS**

- [Приложение для часов](../WearOS/WearOsSmartwatch.md) переписано на Compose, новые карточки и дополнения, автоматическая установка циферблата (Watch Face Push) на Wear OS 6+ @olorinmaia @Philoul
- CustomWatchface доступен для WearOS 6.0 (GW7, GW8, GW9...) с отдельным циферблатом WFF @Philoul @olorinmaia
- CustomWatchface теперь может содержать 5 настраиваемых слотов дополнений (новая функция только для старых часов) @Philoul
- Новый [циферблат WFF на основе дополнений AAPS](#wearos-complications-watchface-setup) @olorinmaia
- Исправления в результатах мастера болюса и мастера быстрых настроек @olorinmaia
- Новые экраны графика ГК и режима работы в главном меню @olorinmaia
- Мастер болюса: страница [типа приема пищи](#WearOsSmartwatch-wizard-meal-type), которая делит углеводы как мастер на телефоне, и [время приема углеводов](#WearOsSmartwatch-wizard-carb-time) с напоминанием *время есть* на часах @olorinmaia
- [Сигналы тревоги телефона на часах](#WearOsSmartwatch-phone-alarms): часы показывают сигнал и предлагают «Без звука» и «Без звука 5 мин» @olorinmaia

**Сборка**

- Процессы CI для сборок по тегу/ветке, сопоставление версий JDK @Angus-repo

**Участники**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Полный список изменений: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Версия 3.4.2.6

- Equil: улучшена стабильность @MilosKozak

---

(version3425)=

**Версия 3.4.2.5**

- Equil: исправлено состояние гонки @MilosKozak

---

(version3424)=

**Версия 3.4.2.4**

- Исправления Equil @MilosKozak
- Исправлена синхронизация профиля с NS @MilosKozak

---

(version3423)=

**Версия 3.4.2.3**

- Dash: устранение дрейфа @nl-ruud
- NSClientV3: исправлен пропуск данных после переподключения @MilosKozak
- Автоматизация: исправлена десериализация @MilosKozak
- Equil: исправлен отчет о батарее @MilosKozak
- Очистка workflow @vanelsberg
- Equil: улучшено восстановление после ошибок @MilosKozak
- DanaRS: исправлена связь с помпами для внутреннего рынка (domestic) @MilosKozak
- Insight: исправлена синхронизация временного базала (TBR) @MilosKozak
- Dash: исправлена ошибка активации @nl-ruud

---

(version3422)=

**Версия 3.4.2.2**

- Исправлены проблемы с Equil и Medtronic
- Повышена безопасность Medtrum

---

(version3421)=

**Версия 3.4.2.1**

- Equil: исправлены сопряжение и диалог прогресса @MilosKozak

---

(version3420)=

**Версия 3.4.2.0**

Дата выпуска: 02-04-2026

- Equil: исправлено сопротивление для разных моделей @hhfcvmars
- Tidepool: исправлена сессия @MilosKozak
- Medtrum: исправлен порядок активации, двойное заполнение больше невозможно @MilosKozak
- COB: исправлен расчет COB (закрывает опасный пограничный случай) @MilosKozak

---

(version3410)=

**Версия 3.4.1.0**

Дата выпуска: 08-03-2026

**Ядро**

- Исправлена обработка перехода на летнее время @MilosKozak
- Улучшено и унифицировано определение обычной цели (мг/дл > 99, ммоль/л > 5,5) @MilosKozak
- SMS: команда RESTART защищена PIN-кодом @MilosKozak
- Обслуживание: предупреждение, если выбрана неверная папка @MilosKozak

**Улучшения драйверов помп**

- **Omnipod DASH**: код BLE-драйвера перенесен в модуль omnipod/common @jwoglom
- **Omnipod DASH**: попытка исправить состояние соединения @MilosKozak
- **Omnipod**: проверка профиля перед активацией Pod, чтобы не тратить Pod зря (#4534) @brianV
- **Medtronic**: исправлено отображение одного и того же типа кодирования в диалоге настроек @mifi100
- **Medtronic**: подготовка общих классов помп (подготовка к Tandem) @andy-rozman
- **RileyLink**: исправление кодирования (#4519) @mifi100
- **Equil**: расширена совместимость с помпами по префиксу серийного номера (#4510) @hhfcvmars
- **Equil**: добавлено журналирование @MilosKozak
- **Diaconn G8**: исправлена ошибка синхронизации журнала и добавлена поддержка прошивки 3.58+ @miyeongkim
- **Diaconn**: исправлен пересчет единиц длительности временного базала (TBR) @miyeongkim
- **Diaconn**: для синхронизации истории используется commandQueue.loadEvents() @miyeongkim
- Разрешена подача инсулина, когда цикл приостановлен, но помпа доступна @cschuijt

**Облако / резервное копирование**

- Добавлено резервное копирование на Google Диск @Angus-repo
- Интерфейс получает уведомление при изменении состояния ошибки облачного хранилища @Angus-repo
- Можно одновременно использовать локальное и облачное хранилище @Angus-repo

**Tidepool**

- Улучшен переход Tidepool на OAuth2 @MilosKozak
- Исправлено бесконечное состояние Tidepool BLOCKED, исправлено отклонение пустых SSID @michaeln-synapse

**клиент NS**

- NSCv3: улучшено переподключение @MilosKozak

**Wear OS**

- Показ нового IOB в результате мастера болюса, если IOB используется в расчетах @olorinmaia
- Исправлен BolusProgress на часах с общим количеством @Philoul

**Интерфейс**

- Улучшен значок ic_none для мест установки @Philoul
- Исправлено: настройка помпы для мест установки не использовалась @samfundev

**Участники**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Версия 3.4.0.0**

Дата выпуска: 31-12-2025

**Перед обновлением:**

* Для этой версии нужен Google Android 12.0 или новее. Перед обновлением проверьте версию Android на телефоне.
* Обновите Android Studio до последней версии или, лучше, используйте сборку через браузер.

**Новые функции**

* Режим работы @MilosKozak
  * Показ [истории статуса цикла](#AapsScreens-running-mode) на вкладках терапии
  * Показ и изменение [статуса цикла из AAPSClient](#RemoteControl_aapsclient).<br>Важно: нужна настройка [NSClient > Синхронизация > Получать события режима работы](#Preferences-nsclient-synchronization)
* [Новые CGM](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* Поддержка [мест установки](#Aapsscreens-site-rotation) @Philoul
* Новое [действие автоматизации](#automations-automation-action): включить или отключить SMB @MilosKozak
* CGM Syai — [надежный источник](#GettingStarted-TrustedBGSource), поддерживает расширенную фильтрацию @MilosKozak

**Улучшения Wear OS**

* значительно снижен расход батареи @MilosKozak
* Улучшения и исправления интерфейса @olorinmaia
* код почти полностью переписан под текущие версии библиотек (раньше WearOS 2) @MilosKozak
* 2 новых дополнения для расширенных данных @Philoul
* Переход на современный поставщик дополнений с DataStore @MilosKozak

**Исправления утечек памяти**

* Исправлены утечки памяти в коде @MilosKozak
* Добавлены отчеты LeakCanary об утечках памяти в Firebase Crashlytics @MilosKozak

**Улучшения драйверов помп**

* **DanaI**: исправлены проблемы с отключением @MilosKozak
* **RileyLink**: связь ускорена за счет уменьшения задержек @mifi100
* **Medtrum**: добавлен показ времени активации и возраста патча @vanelsberg, исправлен пароль в верхнем регистре @MilosKozak
* **Combo**: исправлены состояния гонки в тестах @MilosKozak @dv1
* **Equil**: оптимизировано соединение, снижен расход батареи @MilosKozak

**Синхронизация с Nightscout**

* Улучшено удаление дубликатов при сбое NS @MilosKozak

**Улучшения интерфейса и удобства**

* различные улучшения @MilosKozak @Philoul @olorinmaia

**Автоматизация**

* Новое действие управления SMB — включение/отключение SMB через автоматизацию @MilosKozak

**Тестирование**

* Добавлены подробные модульные тесты для помп Equil, Eopatch, Dana и Medtronic @MilosKozak
* Повышены стабильность и покрытие тестов в нескольких модулях @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (поддержка новой аутентификации Tidepool) @MilosKozak

---

(version3321)=

## Version 3.3.2.1

Release date: 13-08-2025

- Исправлено соединение Omnipod по Bluetooth на Android 16
- Процесс CI (сборка через браузер)
- Исправлен пересчет ммоль/л – мг/дл
- Исправлен неверный выбор времени в диалогах в некоторых часовых поясах
- Исправлено чтение ключей в простом режиме
- Исправлены пропущенные прогнозы на часах
- Улучшен Конфигуратор
- Улучшена полная синхронизация NSCv3

---

(version3300)=

**Version 3.3.2.0**

Release date: 27-03-2025

**Как обновиться**

* Для сборки этой версии нужна [версия Android Studio «Meerkat»](#Building-APK-recommended-specification-of-computer-for-building-apk-file) или новее. Если вы уже собирали версию 3.3.x, вам нужно снова обновить Android Studio.

(version-enforcement)=

**Начиная с этой версии, уведомления и обязательное обновление версии упрощены и смягчены и работают так:**

*  Срок действия не истекает, если устройство офлайн (нет подключения к интернету). Это значит, что льготных периодов 60 и 90 дней больше нет.
*  После окончания срока действия включается режим LGS (приостановка на низкой ГК)
*  Предупреждения и уведомления будут приходить реже:
   - Осталось 28 дней и больше: каждые 7 дней
   - Осталось 27–14 дней: каждые 3 дня
   - затем раз в день
   - Уведомление появляется после полудня, чтобы не беспокоить вас ночью
* Есть только 2 вида уведомлений
   - Доступна новая версия (не влияет на работу AAPS)
   - Срок действия приложения истекает в определенный день в будущем (еще не влияет на работу AAPS) / истек (AAPS переходит в режим LGS)

**Новое**

* SMS-команда RESTART @MilosKozak
* Параметры переключения профиля на часах @olorinmaia
* Темный режим циферблата AAPS V2 @olorinmaia
* Улучшен обмен данными G7 @olorinmaia
* Настройка виджета @MilosKozak
* Улучшен интерфейс переключателей (Radiobuttons) @olorinmaia
* Автоматизация: выбор места на карте @MilosKozak
* Версия видна на главных экранах @MilosKozak
* Обязательна сборка с существующей системой git (без скачивания zip)
* Показ версии на главном экране @MilosKozak
* Улучшена загрузка в Tidepool @ConstantinMatheis

**Исправления ошибок**

* Исправлен разрыв связи (unbonding) Dash @Andreas
* Исправления Garmin @robertbuessow @suside
* Исправлен показ IOB в диалогах @olorinmaia
* Улучшены орфография и проверка в целях @MilosKozak
* Исправлено отображение эмулированных временных базалов @MilosKozak
* Исправлен обход защиты @tdrkDev

---

**Версия 3.3.1.3**

Дата выпуска: 21-01-2025

**Исправления ошибок**

* Dash: привязка (bonding) необязательна (по умолчанию выключена) @MilosKozak
* Equil: исправлен болюс 10+ ед, улучшены сигналы @EquilHack
* Garmin: улучшения для часов @swissalpine
* Улучшения для часов @olorinmaia
* Управление статусом цикла с часов @tdrkDev
* Улучшения стабильности

*  **Может понадобиться заново [настроить Authenticator](#sms-commands-authenticator-setup).**

---

**Версия 3.3.1.2**

Дата выпуска: 15-01-2025

**Как обновиться**

* Для сборки этой версии нужна [версия Android Studio «Ladybug Feature Drop»](#Building-APK-recommended-specification-of-computer-for-building-apk-file) или новее. **Это не то же самое, что просто «Ladybug».** Если вы уже собирали версию 3.3.x, вам нужно снова обновить Android Studio.

**Исправления ошибок**

* Dash: используется привязка (bonding) на Android 15+
* Возвращена кнопка Dexcom на главном экране
* Equil: можно удалить неработающую помпу
* Предупреждение, если коэффициент коррекции DynISF равен нулю
* NSCv3: исправлена связь через websocket на телефонах с немного отличающимся временем
* SMS-команды: исправлен OneTimePassword. **Может понадобиться заново [настроить Authenticator](#sms-commands-authenticator-setup).**
* Исправлена проблема, когда некоторые настройки больше нельзя было изменить.
* Исправлен сброс главного пароля с виртуальной помпой.
* Исправлен импорт больших файлов резервной копии настроек.

---

**Версия 3.3.1.0**

Дата выпуска: 06-01-2025

**Изменения интерфейса**

* [Добавлены цвета, чтобы различать AAPSClient и AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Улучшены макет и значки действий пользователя

**Другие функции**

* Новый триггер автоматизации: [число шагов](#screen-heart-rate-steps) @Roman Rihter
* Можно получать все данные при полной синхронизации NSCv3 (включая данные, которые раньше не синхронизировались, например временный базал) @MilosKozak
* NSClient v3: работают оповещения (_т. е._ из AAPSClient в AAPS) @MilosKozak

**Технические изменения и исправления ошибок**

* Исправлен сбой Insight @philoul
* Исправлено создание слишком большого числа записей deviceStatus в Nightscout @MilosKozak
* Исправлено усвоение углеводов @MilosKozak
* Исправлен цвет переключателей (RadioButtons) и флажков (CheckBoxes) @MilosKozak
* Исправлена ошибка при переносе процента DynISF @MilosKozak
* Исправлено неправильное место уведомления DynISF @MilosKozak
* Исправлена ошибка в циферблатах @philoul

---

**Версия 3.3.0.0**

Дата выпуска: 29-12-2024

**Основные функции**

* Функция **[Динамический ISF](../DailyLifeWithAaps/DynamicISF.md)** больше не отдельный модуль, теперь это опция модуля [OpenAPS SMB](#Config-Builder-aps), и ее поведение немного изменилось:
  * **Переключение профиля** и **процент профиля** теперь учитываются в **Динамическом ISF** для силы динамической чувствительности
  * Рассчитывается средний **ISF** за последние 24 ч, и это значение используется для мастера болюса и расчета **COB**. Значение **ISF из профиля** не используется совсем (кроме запасного варианта, когда нет данных истории)
  * Страница документации о динамическом ISF переписана. Прочитайте важный раздел [Что учесть при включении динамического ISF](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [Включить «SMB всегда» и «SMB после углеводов»](#Open-APS-features-enable-smb-always) для пользователей FreeStyle Libre 2 и Libre 3
  * Примечание: нужна последняя версия xDrip+ или Juggluco.
* Новые триггеры **Автоматизации**
* Автоматический экспорт настроек

**Как обновиться**

* Перед обновлением:
  * **<span style="color:red">Для этой версии нужен Google Android 11.0 или новее</span>**. Перед обновлением проверьте версию Android на телефоне.
  * Если вы используете «старый» драйвер Combo с устройством ruffy, перед обновлением перейдите на [нативный драйвер Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md)
  * При обновлении вы потеряете [дополнительные графики](#AapsScreens-section-g-additional-graphs) на главном экране: при необходимости запишите их текущую настройку, чтобы потом создать их заново.
  * [Проблемы с Bluetooth на Android 15](../Getting-Started/Phones.md), которые бывают у некоторых пользователей, этим выпуском **НЕ** решены (это проблема Android, а не **AAPS**). Исправление есть в 3.3.1.2.
  * Кнопка BYODA на главном экране больше недоступна из-за ограничений Android. Это исправлено в 3.3.1.2.
* Инструкции по обновлению: следуйте руководству [Обновление до новой версии или ветки](../Maintenance/UpdateToNewVersion.md).
  * Для сборки этой версии нужна [версия Android Studio «Ladybug»](#Building-APK-recommended-specification-of-computer-for-building-apk-file) или новее. Если у вас уже установлена более старая версия Android Studio, может понадобиться <span style="color:red">установить версию JVM 21</span>. См. [Устранение неполадок Android Studio > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Совет: если вы не хотите потерять историю **AAPS**, ВСЕГДА выполняйте ОБНОВЛЕНИЕ, а НЕ УДАЛЕНИЕ/УСТАНОВКУ. На всякий случай сохраните резервную копию текущих настроек **AAPS** и старый APK, чтобы вернуться к старой версии, если что-то пойдет не так.
* После обновления:
  * Задайте новую [настройку «Папка AAPS»](#preferences-maintenance-logdirectory) на вкладке «Обслуживание».

**Подробные изменения**

**CGM и помпы**

* [Включить «SMB всегда» и «SMB после углеводов»](#Open-APS-features-enable-smb-always) для пользователей FreeStyle Libre 2 и Libre 3 @MilosKozak
* Улучшения [драйвера Medtrum](../CompatiblePumps/MedtrumNano.md) @jbr77rr
  * Улучшена связь, включая новую настройку для обхода проблем на некоторых смартфонах
  * Показ уровня резервуара в начале активации
  * Исправлена ошибка, при которой активация возвращалась к началу и пользователь не мог ее завершить
  * Обратная связь о статусе синхронизации и другие пояснения
* Новая поддерживаемая помпа: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* Новые поддерживаемые CGM: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer и [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Драйвер Insight переписан на kotlin @Philoul
* Удален старый драйвер Combo, зависящий от ruffy

**Изменения интерфейса**

* [Простой режим](#preferences-simple-mode) включен по умолчанию при новой установке @MilosKozak
* Новые опции [мастера быстрых настроек](#Preferences-quick-wizard) @radicalb
  * Мастер быстрых настроек теперь использует ту же логику расчета и показа болюса, что и калькулятор. Теперь можно использовать поле «время приема углеводов» в мастере быстрых настроек для предварительного болюса.
* Новое [меню масштаба графика](#aaps-screens-main-graph); улучшения интерфейса [меню дополнительных графиков](#AapsScreens-activate-optional-information) @Philoul
* [Улучшен макет Конфигуратора](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * Разделы теперь по умолчанию свернуты. Чтобы развернуть, нажмите на стрелку.
* Переменная чувствительность видна в AAPSClient
* Улучшения интерфейса мастера болюса @kenzo44
* Исправлен показ текста на вкладках помп при светлой теме @jbr77rr

**Другие функции**

* [Автоматический экспорт настроек](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* Новый [триггер автоматизации](#automations-automation-triggers) @vanelsberg
  * Активация Pod (только для патч-помп)
* Новые [триггеры автоматизации](#automations-automation-triggers) @jbr77rr
  * Возраст катетера, возраст инсулина, возраст батареи, возраст сенсора, уровень резервуара, уровень заряда батареи помпы
* Разрешен ввод отрицательных углеводов @MilosKozak
* Новый параметр [«Папка AAPS»](#preferences-maintenance-settings) для выбора папки хранения, отличной от папки по умолчанию.
* Разрешены [записи инсулина, когда помпа приостановлена](#aaps-screens-buttons-insulin) @jbr77rr
* Обновлена [Цель 2](#objectives-objective2) @MilosKozak
  * Проверка, что главный пароль задан и известен
* Случайные углеводы в тестовом режиме @MilosKozak
* Исправлена ошибка в расчете TDD @MilosKozak
* SMS-команды: можно [**не** отправлять SMS о смене профиля](#sms-commands-too-many-messages), пришедшей из NS @MilosKozak

**Смарт-часы**

* улучшения часов и циферблатов @Philoul @MilosKozak @olorinmaia
* Карточки на часах из действий автоматизации @Philoul
* Объединенные циферблаты из AAPS, AAPSClient и AAPSClient2 для наблюдения за несколькими пациентами @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Технические изменения**

* [изменено расположение файлов журналов](#Accessing-logfiles-accessing-logfiles)
* новая внутренняя структура модулей @MilosKozak
* слой хранения данных отделен от основного кода @MilosKozak
* файлы сборки переписаны на kts @MilosKozak
* алгоритмы переписаны на kotlin для лучшей производительности @MilosKozak
* очень много новых модульных тестов @MilosKozak и другие
* больше кода переведено на kotlin @MilosKozak
* новое управление настройками, xml \-\> kotlin @MilosKozak
* новая конфигурация CI, CI работает на собственных серверах @MilosKozak
* библиотеки обновлены до последних версий, toml @MilosKozak
* переход на kotlin 2.0, java 21 @MilosKozak

---

(version3204)=

## [Version 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Release date: 27-02-2024

Это последняя версия с поддержкой Android 10. Если вы не можете обновиться до Android 11, [обновите AAPS до 3.2.0.4](#update-aaps-3204).

**Изменения**

- Поддержка G7 через xDrip
- Исправления Medtrum
- Исправлен значок автоматизации
- Исправлено прохождение цели 1

---

(version3200)=

**Версия 3.2.0.0, посвященная @Philoul**

Дата выпуска: 23-10-2023

**Важные подсказки**

- Требуется NS 15
- При использовании веб-сокетов в модуле NS v3 терапия, введенная через интерфейс NS (кнопка «плюс») и другими приложениями, использующими API v1, не отправляется в AAPS. Это будет исправлено в будущем релизе NS. Всегда используйте один и тот же клиент (v1 или v3) в AAPS и AAPSClient, пока NS полностью не перейдет на v3 внутри. То же самое верно и для самого AAPS и AAPSClient.
- Веб-сокеты в модуле v3 работают так же, как в модуле v1. Без веб-сокетов AAPS по графику загружает данные из NS, что снижает энергопотребление т. к. NS не подключен постоянно. С другой стороны, это означает задержки при обмене данными. Перед использованием обязательно прочитайте [здесь](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) важные комментарии команды разработчиков!
- Если вы используете xdrip в качестве источника ГК, из-за внутренних изменений после обновления следует выбрать его снова
- Для прохождения первой цели в качестве замены Nightscout может использоваться Tidepool
- Если вы отправляете на xDrip+ необходимо настроить модуль синхронизации xDrip. Для получения показаний ГК от AAPS в xDrip, необходимо выбрать "xDrip+ Sync Follower" в качестве источника
- Если вы хотите переключиться на ComboV2, следует деинсталлировать Ruffy и заново подключить помпу к AAPS
- Для использования модуля DynISF необходимо запустить Цель 11 (все предыдущие должны быть завершены, чтобы разрешить запуск 11)

**Изменения**

- EOPatch2 / GlucomenDay - драйверы помп @jungsomyeonggithub @MilosKozak
- Драйвер помпы ComboV2 (нет необходимости в Ruffy) @dv1
- Драйвер Medtrum Nano @jbr7rr
- Поддержка корейской Dana-i @MilosKozak
- Поддержка мониторинга Glunovo @christinadamianou
- Поддержка G7 @MilosKozak @rICTx-T1D @khskekec
- Модуль NSClient v3 @MilosKozak
- Поддержка Tidepool @MilosKozak
- Модуль для сглаживания @MilosKozak, @justmara, экспоненциальное сглаживание @nichi (Tsunami), Среднее сглаживание @jbr7rr
- Модуль DynamicISF @Chris Wilson, @tim2000s
- Циферблат для Garmin & Поддержка сердцебиения @buessow
- Новый логотип @thiagomsoares
- Новый циферблат @Philoul
- исправлено очень много ошибок версии 3.1
- больше мест для добавления заметок @Sergey Zorchenko
- Коррекция интерфейса @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- новые SMS команды LOOP LGS/CLOSED @pzadroga
- переводы для wear @Andries-Smit
- связь с xdrip перенесена в отдельный модуль @MilosKozak
- внутренние изменения: обновленные версии библиотек, перенос rx3, новая структура модулей @MilosKozak
- Исправления в драйвере Diaconn @miyeongkim
- больше вариантов обслуживания базы данных @MilosKozak
- AAPSClient показывает, подключен ли основной телефон к зарядке @MilosKozak
- Изменение в мастере болюса. Если ГК не доступна, процент игнорируется (используется 100%)
- миграция на систему сборки Kts @MilosKozak
- улучшена интеграция в CI @MilosKozak @buessow
- очистка тестов @ryanhaining @MilosKozak
- новые 110k+ строк кода, изменены 240k строк, 6884 измененных файлов

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)= **Важные комментарии об использовании API v3 и v1 для Nightscout с AAPS**

v1 - это старый протокол обмена данными между сайтом NS и сервером NS. Он имеет много ограничений
- v1 отправляет данные только за 2 дня
- v1 при каждом переподключении отправляет все данные за 2 дня
- использование веб-сокетов обязательно = постоянное соединение, больше расход батареи
- во время частых отключений соединение с NS приостанавливается на 15 минут для предотвращения большого расходования данных

v3 - новый протокол. Более безопасный и эффективный
- при использовании токенов можно лучше определить права доступа
- протокол эффективней с обеих сторон (AAPS & NS)
- Он может читать до 3 месяцев данных NS
- можно выбрать, использовать или не использовать веб-сокеты на каждом устройстве (использование — более быстрые обновления, без них — меньше расход энергии, но обновления медленнее, т. е. раз в несколько минут)
- NSClient не приостанавливается при отключении

ОГРАНИЧЕНИЯ
- с AAPS 3.2 должен использоваться NS 15
- v3 не видит обновления, созданные протоколом v1 (вероятно, это будет исправлено в будущих версиях NS)
- в обратном направлении, из-за старого неэффективного способа отслеживания изменений, v1 видит изменения, сделанные через v3
- помните, что NS пока внутри еще использует v1, поэтому при использовании v3 нельзя вводить данные через веб-интерфейс NS. Чтобы вводить данные удаленно, используйте AAPSClient или SMS

РЕКОМЕНДУЕМЫЕ НАСТРОЙКИ
- ввиду вышеизложенного следует выбрать только один метод и использовать его на всех устройствах (все действующие загрузчики в момент написания используют v1). Если вы решите перейти на v3, выберите v3 в AAPS и на всех AAPSClient
- v3 предпочтительнее, так как эффективнее
- использование или неиспользование веб-сокетов с v3 зависит от ваших предпочтений
- НАСТОЯТЕЛЬНО рекомендуется, чтобы AAPS собирал все данные и затем загружал их в NS как единственный загрузчик. Все остальные устройства/приложения должны читать только из NS. Тем самым вы предотвратите конфликты и ошибки синхронизации. Это также касается и передачи данных ГК в NS с помощью Dexcom Share и т. д

---

(version3100)=

**Версия 3.1.0**

Дата выпуска: 19-07-2022

[Примечания к изменениям в версиях](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Версия 3.0.0**

Дата выпуска: 31-01-2022

[Примечания к изменениям в версиях](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Версия 2.8.2.1

Дата выпуска: 05-10-2021

Это последняя версия с поддержкой Android 8. [Примечания к выпуску](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Версия 2.8.2**

Дата выпуска: 23-01-2021

[Примечания к изменениям в версиях](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)= (important-hints-2-8-1-1)=

**Версия 2.8.1.1**

Дата выпуска: 12-01-2021

[Примечания к изменениям в версиях](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Версия 2.8.0**

Дата выпуска: 01-01-2021

[Примечания к изменениям в версиях](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Версия 2.7.0**

Дата выпуска: 24-09-2020

[Примечания к изменениям в версиях](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Версия 2.6.1.4**

Дата выпуска: 04-05-2020

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Версия 2.6.1.3**

Дата выпуска: 03-05-2020

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Версия 2.6.1.2**

Дата выпуска: 19-04-2020

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Версия 2.6.1.1**

Дата выпуска: 06-04-2020

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Версия 2.6.1**

Дата выпуска: 21-03-2020

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Версия 2.6.0**

Дата выпуска: 29-02-2020

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Версия 2.5.1**

Дата выпуска: 31-10-2019

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Версия 2.5.0**

Дата выпуска: 26-10-2019

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Версия 2.3**

Дата выпуска: 25-04-2019

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Версия 2.2.2**

Дата выпуска: 07-04-2019

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Версия 2.2**

Дата выпуска: 29-03-2019

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Версия 2.1**

Дата выпуска: 03-03-2019

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Версия 2.0**

Дата выпуска: 03-11-2018

[Примечания к изменениям в версиях](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Version 1.0**

```{admonition} First version of **AAPS**
:class: note

Первая тестовая версия появилась в 2015 году, первый выпуск — в 2016 году.

Точной хронологии этих выпусков сейчас нет, но этот вопрос задавали несколько раз, поэтому мы записываем его здесь.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
