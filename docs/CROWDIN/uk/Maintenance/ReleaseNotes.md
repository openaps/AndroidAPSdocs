
# Примітки до випуску

```{toctree}
:hidden:

Update2_7.md
Update3_0.md
UpdateAaps3204.md
```

Щоб оновитися до нової версії, виконайте інструкції з [посібника з оновлення](UpdateToNewVersion.md). Розділ усунення проблем на сторінці посібника з оновлення також описує найчастіші труднощі під час оновлення **AAPS**.

```{admonition} Upgrading from AAPS v3?
:class: tip
Дивіться [Що змінилося в AAPS v4](V4Changes.md), щоб дізнатися про помітні зміни в поведінці — функції, які перемістили, перейменували або видалили.
```

Коли буде доступне нове оновлення, ви отримаєте ось таке сповіщення:

![Інформація про оновлення](../images/AAPS_LoopDisable90days.png)

Якщо ви не оновите до дати закінчення терміну дії, **AAPS** перейде у відкриту петлю.

Дати закінчення підтримки версій AAPS дивіться на сторінці [Кінець підтримки](EndOfLife.md).

**Не ігноруйте сповіщення.** Нові версії **AAPS** містять важливі виправлення безпеки. Тому кожен користувач **AAPS** має якнайшвидше оновитися до останньої версії. Це спроба покращити безпеку для кожного користувача **AAPS** і для спільноти DIY. Дякуємо за розуміння.

(maintenance-android-version-aaps-version)=

## Версія Android і версія AAPS

Якщо ваш смартфон має версію Android, старішу за Android 12, ви не зможете використовувати AAPS v3.4 і новіші, бо вони потребують щонайменше Android 12.

Щоб користувачі зі старішими версіями Android могли користуватися старішими версіями AAPS, були випущені нові версії, які змінюють лише перевірку версії. Інших покращень у них немає.

Знайдіть свою версію Android у таблиці нижче і використовуйте відповідну версію **AAPS**. Код завантажується з <https://github.com/nightscout/AndroidAPS> з указаної гілки.

| Ваша версія Android | Яку версію AAPS використовувати | Гілка для завантаження                                                |
| ------------------- | ------------------------------- | --------------------------------------------------------------------- |
| Android 12 і новіші | Остання версія                  | [master](https://github.com/nightscout/AndroidAPS) (за замовчуванням) |
| Android 11          | **3.3.2.1**                     | [3.3.2.1](https://github.com/nightscout/AndroidAPS/tree/3.3.2.1)      |
| Android 9, 10       | **3.2.0.4**                     | [3.2.0.4](https://github.com/nightscout/AndroidAPS/tree/3.2.0.4)      |
| Android 8           | **2.8.2.1**                     | [2.8.2.1](https://github.com/nightscout/AndroidAPS/tree/2.8.2.1)      |
| Android 7           | **2.6.2**                       | [2.6.2](https://github.com/nightscout/AndroidAPS/tree/2.6.2)          |

## Версія для WearOS

- AAPS потребує WearOS 3.0, 3.2 або 3.5 (Android 11, API рівня 30) або новішої. Годинники з WearOS 2 не підтримуються.

```{tip}
WearOS 5, API рівня 34 (Android 14) має [обмеження](#BuildingAapsWearOs-WearOS5).
```

Версії із заголовком — це останні випуски для кожної версії Android (див. таблицю вище). Інші випуски йдуть між ними, з їхніми примітками або посиланням на них на GitHub.

(latestrelease)=

(version402)=

## Версія 4.0.2

Дата випуску: XX-12-2026

4.0.2 змінює те, як основний телефон використовує Nightscout. Будь ласка, прочитайте [Основний телефон лише вивантажує дані в Nightscout](#v4changes-nightscout-upload-only), перш ніж оновлюватися.

Для 4.0.2 потрібен **Nightscout 15.0.9** або новіший. Будь ласка, спочатку оновіть Nightscout, див. [Їжа синхронізується через Nightscout](#v4changes-food-sync).

```{admonition} The main phone only uploads to Nightscout
:class: important
Основний телефон більше не приймає записи терапії, тимчасові цілі, зміни профілю чи зміни робочого режиму, введені на сайті Nightscout або в інших застосунках. Щоб вносити зміни з іншого телефону, використовуйте спарений [AAPSClient](../RemoteFeatures/ClientMasterControl.md) і ввімкніть **Дозволити керування з клієнтів** на основному телефоні.
```

**Нове**

- Wear OS 6 @olorinmaia @t1dude:
  - [Overview watchface](#wearos-overview-watchface): a simple watchface that looks like the overview on the phone
  - The watchfaces are cards with a preview on the **Wear** screen of the phone ([the watchface AAPS installs](#wearos-aaps-v4-watchface))
  - New complication **Reservoir** ([Complications](#Watchfaces-complications))
  - The **Target** complication can be a [side bar](#wearos-overview-watchface-side-bars) of the Overview watchface, with the time left of a temporary target
- Wear OS: a [Temp Target picker](#WearOsSmartwatch-temp-target-picker) with all presets of the phone, also the ones you made yourself. The Temp Target tile can show your own presets @olorinmaia

**Змінено**

- Nightscout @MilosKozak:
  - Основний телефон завжди вивантажує всі свої дані, включно з ГК. Налаштування вивантаження, отримання даних з Nightscout і websockets видалено ([Налаштування](#Preferences-nsclient-synchronization))
  - Основний телефон бере з Nightscout лише ГК (коли Nightscout є джерелом ГК), список їжі та дані повної синхронізації. Те, що називалося захищеним режимом, тепер завжди увімкнено ([Що основний телефон бере з Nightscout](#client-master-control-hardened-mode))
  - **Дозволити керування з клієнтів** за замовчуванням вимкнено, також у простому режимі. Цей параметр є в **Керувати → Авторизовані клієнти** і в налаштуваннях NSClient. На основному телефоні зі спареними клієнтами він залишається ввімкненим
  - Основний телефон тримає websocket відкритим, лише поки ввімкнено керування з клієнтів або Nightscout є джерелом ГК; інакше він перевіряє Nightscout кожні 5 хвилин
  - Повна синхронізація бере лише дані, які записав основний телефон з AAPS. Якщо в `AAPS/extra` є файл `full_sync_all`, одна повна синхронізація бере все ([Усунення проблем з NSClient](#troubleshooting-nsclient-full-sync-nothing))
  - Сповіщення один раз пояснює цю зміну після оновлення, на основному телефоні та на AAPSClient
  - Потрібен Nightscout 15.0.9 або новіший. Зі старішим Nightscout AAPS показує повідомлення ([Їжа синхронізується через Nightscout](#v4changes-food-sync))
- Їжа @MilosKozak:
  - Продукт, доданий або змінений у Nightscout, надходить в AAPS без повної синхронізації (#5675)
  - Основний телефон вивантажує свої зміни їжі в Nightscout. Спарений AAPSClient з роллю «Доглядач» змінює їжу через основний телефон ([Їжа синхронізується через Nightscout](#v4changes-food-sync))
- [Сцени](../DailyLifeWithAaps/Scenes.md) @MilosKozak:
  - Активна сцена керує тимчасовою ціллю і профілем: їх не можна змінити поза сценою, крім тимчасової цілі «Гіпо» ([Що не можна змінити, поки сцена активна](#scenes-locks))
  - Активну сцену можна змінити, поки вона працює; її відсоток профілю змінюється з кроком 5 ([Зміна активної сцени](#scenes-change-running))
  - Картка **Поточна** запускає сцену зі значень, які ви задаєте на деякий час, і не зберігає її у вашому списку сцен ([Поточна сцена](#scenes-ongoing))
  - Сцена зберігає власне цільове значення. **Завантажити ціль з** копіює ціль шаблону тимчасової цілі
- [Автоматизація](../DailyLifeWithAaps/Automations.md): нова дія **Зупинити сцену** @olorinmaia
- Головний екран @MilosKozak:
  - Новий блок статусу: робочий режим намальовано навколо кола ГК, а чипи показують, що петля робить з інсуліном зараз, і чутливість словами ([Блок статусу](#aaps-screens-profile--target))
  - Верхня панель ховається в кожному розташуванні екрана. Кнопка меню і кнопка налаштувань залишаються поруч із плашкою профілю
  - [Віджети](../DailyLifeWithAaps/Widgets.md) **Віджет AAPS** і **Коло глюкози AAPS** виглядають як блок статусу на головному екрані
- [Конфігурація](#configuration-v4): одна картка на категорію. Дотик до плагіна відкриває його, кнопка перемикання змінює його @MilosKozak
- Налаштування: банер повідомляє, коли простий режим приховує налаштування ([Простий режим](#preferences-simple-mode)) @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md) @MilosKozak:
  - AAPS checks the serial number and firmware of the pump at pairing
  - Only the bolus speeds 1.5 U/min and 3 U/min are offered: at a faster speed the pump gives only a part of the bolus. A faster speed that was chosen before is set to 3 U/min (#5869)
  - A reservoir or battery change with the old infusion set has a step to purge the air before the pump goes back on the base plate (#5854)
  - Automations on a low reservoir level no longer run at app start, while the level is not known yet (#5768)
- [Medtrum](../CompatiblePumps/MedtrumNano.md) @Philoul:
  - The hourly and daily maximum insulin are in units of insulin, also with a concentrated insulin. With U200 the patch stopped at twice the value before
  - The patch change wizard switches to the chosen insulin at the insulin step, before the prime
  - A patch that stops insulin delivery by itself during the activation is activated, and the last screen says why it stopped
- Експорт налаштувань через [автоматизацію](../DailyLifeWithAaps/Automations.md): дія чекає на вивантаження в хмару і завершується помилкою, якщо експорт в одне з вибраних місць не вдався @MilosKozak
- Помічник профілю: для віку понад 18 років використовується профіль для віку 18 років (#5689) @MilosKozak

**Учасники**

@MilosKozak @olorinmaia @Philoul @t1dude

Повний список змін: <https://github.com/nightscout/AndroidAPS/compare/4.0.1...4.0.2>

---

(version401)=

## Версія 4.0.1

Дата випуску: 30-11-2026

4.0.1 — це переважно випуск з виправленнями для 4.0.0. Будь ласка, оновіться.

**Нове**

- [Головний екран](#the-homescreen): спокійніший дизайн. ГК залишається вгорі, базал, SMB і терапію намальовано на графіку ГК, менш помітні лінії та сітка з точок @MilosKozak
- [Глобальний пошук](../DailyLifeWithAaps/GlobalSearch.md): нещодавні пошуки, кожен можна видалити @olorinmaia
- [Eversense 365](../CompatibleCgms/Eversense.md) (за межами США) через Читач сповіщень @BernhardRo
- xDrip: джерело Libre 3 розпізнається як Libre 3 @ahaarrestad
- [Статистика](../Maintenance/Reviewing.md): eA1c і GMI також у ммоль/моль; PGR використовує формулу з наукової статті @MilosKozak
- Помпи: помпу, яка більше не відповідає, можна видалити @MilosKozak
- DanaR: параметр низького рівня резервуара @MilosKozak
- [Equil](../CompatiblePumps/Equil5.3.md): Підготовка/Заповнення знову доступна @MilosKozak
- [Сцени](../DailyLifeWithAaps/Scenes.md): тимчасова ціль у шаблоні «Сон» @MilosKozak
- Мова: додано іврит @MilosKozak

**Виправлення**

- Помпи @MilosKozak:
  - Dana, Diaconn, Equil, Carelevo, Medtrum, Combo: якщо відповідь на болюс, тимчасовий базал або подовжений болюс втрачено, результат перевіряється на помпі, а для зупиненого болюсу враховується лише введена кількість
  - Dana RS/i: спарювання більше не зривається через старий зв’язок Bluetooth або другу відповідь на перевірку помпи
  - Omnipod DASH: болюс 16,15 Од більше не відхиляється
  - Запис профілю: запис, який помпа не виконала, більше не показується як виконаний
  - [Заміна інсуліну](../AdvancedOptions/InsulinConcentration.md): тривога і жодних доз, доки помпа не отримає нову концентрацію
  - Combo: кожне блокування через помилку помпи закінчується, коли минає його час
- [Carelevo](../CompatiblePumps/CareLevo.md): інструкція із заповнення інсуліну використовує 1 мл, як в офіційному застосунку @Kisu-Choi
- Петля і розрахунки @MilosKozak:
  - [Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md): TDD, що дорівнює 0, більше не зупиняє петлю
  - Помилка під час побудови графіка або в журналі AMA більше не призводить до пропуску запуску петлі
  - AutoISF: діапазон ГК для коефіцієнта подачі SMB показано в одиницях профілю
  - Autotune: виправлення для подовжених болюсів, днів без глюкози і точок ISF, коли інсулін не діє
- Nightscout і клієнти @MilosKozak:
  - Один помилковий запис терапії більше не зупиняє синхронізацію, а тривалість «без кінця» зберігається
  - Пробіл в адресі Nightscout більше не спричиняє збій застосунку
  - Оновлений AAPSClient зберігає DIA своїх записів
  - Клієнт, який перестав вивантажувати дані, більше не показує свій останній рівень батареї
  - Резервуар може бути «невідомим», а не 0, у Nightscout, на годиннику та в автоматизації
- Захист і налаштування @MilosKozak:
  - Один запит для всіх дій, головний пароль працює завжди, відбиток пальця запитується знову, якщо система зупинила перевірку
  - Сховище налаштувань: безпечніший запис і робота з Keystore
  - Для перемикання плагіна потрібен пароль налаштувань, також із пошуку (див. [Конфігурація](../SettingUpAaps/ConfigBuilder.md))
  - SMS Комунікатор залишається ввімкненим після оновлення з 3.x
  - Імпорт: інсулін з резервної копії 3.x додається до списку інсулінів
- Сповіщення: звук припиняється, коли термінову тривогу без дій змахнули з екрана @jbr7rr
- Автоматизація: нова умова глюкози починається з найнижчого значення, а вибір у редакторі тригерів показується одразу @sashasochka @olorinmaia
- Графіки: графіки під ГК змінюють масштаб разом із графіком ГК, навіть коли історії мало @olorinmaia; найновіше значення більше не зникає @MilosKozak
- Вибір місця введення: назви місць перекладено @olorinmaia
- Головний екран: кольори рівнів статусу, кнопки введення з прокручуванням, текст панелі Samsung Now @premnirmal
- Немає білого спалаху між екранами @mcnelson
- Їжа з NS: десятковий дріб більше не призводить до втрати всього списку їжі @Philoul
- Мови з письмом справа наліво: графіки залишаються зліва направо, дельта зберігає свій знак попереду @MilosKozak
- Значення ГК округлюються, а не обрізаються @MilosKozak
- Багато менших виправлень на екранах: низькі вікна, довгі назви, горизонтальне положення, світла тема @MilosKozak
- Переклади: дякуємо всім перекладачам на Crowdin

**Учасники**

@MilosKozak @olorinmaia @premnirmal @Philoul @Kisu-Choi @BernhardRo @ahaarrestad @jbr7rr @mcnelson @sashasochka @vanelsberg

Повний список змін: <https://github.com/nightscout/AndroidAPS/compare/4.0.0...4.0.1>

---

(version400)=

**Версія 4.0.0**

Дата випуску: 31-10-2026

**Нові функції**

- Новий інтерфейс користувача: застосунок для телефона перебудовано на Jetpack Compose @MilosKozak
- [Глобальний пошук](../DailyLifeWithAaps/GlobalSearch.md) @MilosKozak
- Перехід на Kotlin Multiplatform, клієнт для Windows, Mac, Linux (настільні комп'ютери) та iOS @MilosKozak
- [Сцени](../DailyLifeWithAaps/Scenes.md): збережіть набір дій і запускайте їх разом @MilosKozak
- [Керування «основний телефон ↔ клієнт»](../RemoteFeatures/ClientMasterControl.md): надсилання команд з клієнтського телефона на основний телефон @MilosKozak
  - [Ролі клієнтів](#client-master-control-roles): «Лише читання», «Їжа», «Доглядач» або «Адмін» для кожного клієнта @MilosKozak
  - [Захищений режим](#client-master-control-hardened-mode): коли керування з клієнта увімкнено, основний телефон приймає зміни лише від спарених клієнтів @MilosKozak
  - Спарювання через QR-код, який також налаштовує Nightscout на клієнті, або через PIN-код; секрет спарювання замінюється одразу після спарювання @MilosKozak
  - [Власний токен Nightscout](#client-master-control-own-token) для кожного клієнта, лише з тими правами, які потрібні клієнту @MilosKozak
- Підтримка [концентрації інсуліну](../AdvancedOptions/InsulinConcentration.md) (U200, U500) у помпах, калькуляторі та профілях @Philoul @MilosKozak
- Керування інсуліном: каталог інсулінів, псевдоніми, вибір у профілі та калькуляторі @Philoul
- Плагін калібрування @MilosKozak
- [Згладжування](../CompatibleCgms/SmoothingBloodGlucoseData.md): Unscented Kalman Filter (UKF) @piecycle
- Нові [дії автоматизації](#automations-automation-action): **Змінити згладжування** @olorinmaia, а також **Запустити**, **Увімкнути** або **Вимкнути сцену** @MilosKozak
- [Чергування місць введення](#Aapsscreens-site-rotation): відстеження і чергування місць інфузії @Philoul @MilosKozak
- Перероблено [Autotune](../AdvancedOptions/Autotune.md) @Philoul
- Нові [віджети](../DailyLifeWithAaps/Widgets.md) @MilosKozak @t1dude
- Доступність: застосунок для телефона працює з екранним диктором — підписані елементи керування, озвучений стан, описи графіків і заголовки для швидкого перегляду @MilosKozak
- [Імпорт налаштувань](../Maintenance/ExportImportSettings.md): можна зберегти налаштування помпи @MilosKozak
- Постійне сповіщення використовує живі оновлення Android (live updates), з підтримкою Samsung Now bar і показом дельти @premnirmal
- Графік ГК: [натисніть і утримуйте](#aaps-screens-graph-press-and-hold), щоб побачити значення в момент вимірювання, на кожному графіку екрана «Огляд» @t1dude @olorinmaia
- Покращення продуктивності @MilosKozak
- Автоматичні eCarbs у калькуляторі болюса @MilosKozak

**Нові пристрої**

- **CareLevo**: новий [драйвер помпи](../CompatiblePumps/CareLevo.md) @Kisu-Choi @MilosKozak
- **Dana-i2**: підтримка @MilosKozak
- **Instara**: нове джерело CGM @leohunt

**Покращення драйверів помп**

- Екрани огляду помп перебудовано для Insight, Medtronic, Medtrum, Omnipod, Dana, Diaconn і Equil @MilosKozak
- **Omnipod DASH**: коди Ref як у PDM і зрозумілі описи несправностей, компенсація дрейфу завжди увімкнена, краще відображення типу болюса @nl-ruud
- **Omnipod**: жорстка дата завершення для Dash і Eros @mcnelson
- **DanaR, RS**: емулятор помпи для тестування @MilosKozak
- **Equil**: емулятор помпи для тестування @MilosKozak
- Багато виправлень помп і петлі @MilosKozak та інші

**Wear OS**

- [Застосунок для годинника](../WearOS/WearOsSmartwatch.md) перебудовано на Compose, нові плитки та віджети (complications), автоматичне встановлення циферблата (Watch Face Push) на Wear OS 6+ @olorinmaia @Philoul
- CustomWatchface доступний для WearOS 6.0 (GW7, GW8, GW9...) з окремим циферблатом WFF @Philoul @olorinmaia
- CustomWatchface тепер може містити 5 слотів віджетів (complications), які можна налаштувати (нова функція доступна лише для старіших годинників) @Philoul
- Новий [циферблат WFF на основі віджетів (complications) AAPS](#wearos-complications-watchface-setup) @olorinmaia
- Виправлення в результатах калькулятора болюса і Швидкого майстра @olorinmaia
- Нові дії «Графік ГК» і «Робочий режим» у головному меню @olorinmaia
- Калькулятор болюса: сторінка [тип їжі](#WearOsSmartwatch-wizard-meal-type), яка розподіляє вуглеводи так само, як калькулятор на телефоні, і [час вуглеводів](#WearOsSmartwatch-wizard-carb-time) з нагадуванням *Час їсти* на годиннику @olorinmaia
- [Тривоги телефона на годиннику](#WearOsSmartwatch-phone-alarms): годинник показує тривогу і пропонує «Вимкнути звук» і «Без звуку 5 хв» @olorinmaia

**Збірка**

- Робочі процеси CI для збірок з тегів/гілок, відповідність версій JDK @Angus-repo

**Учасники**

@MilosKozak @Philoul @olorinmaia @Kisu-Choi @leohunt @piecycle @Angus-repo @mcnelson @t1dude @premnirmal @nl-ruud

Повний список змін: <https://github.com/nightscout/AndroidAPS/compare/3.4.2.6...4.0.0>

---

(version3426)=

## Версія 3.4.2.6

- Equil: покращено стабільність @MilosKozak

---

(version3425)=

**Версія 3.4.2.5**

- Equil: виправлено стан гонитви (race condition) @MilosKozak

---

(version3424)=

**Версія 3.4.2.4**

- Виправлення Equil @MilosKozak
- Виправлено синхронізацію профілю NS @MilosKozak

---

(version3423)=

**Версія 3.4.2.3**

- Dash: виправлення дрейфу @nl-ruud
- NSClientV3: виправлено пропуск даних після повторного підключення @MilosKozak
- Автоматизація: виправлено десеріалізацію @MilosKozak
- Equil: виправлено звіт про батарею @MilosKozak
- Очищення робочого процесу (workflow) @vanelsberg
- Equil: покращено відновлення після помилок @MilosKozak
- DanaRS: виправлено звʼязок з помпою для внутрішнього ринку (domestic) @MilosKozak
- Insight: виправлено синхронізацію TBR @MilosKozak
- Dash: виправлено помилку активації @nl-ruud

---

(version3422)=

**Версія 3.4.2.2**

- Виправлено проблеми з Equil і Medtronic
- Покращено безпеку Medtrum

---

(version3421)=

**Версія 3.4.2.1**

- Equil: виправлено спарювання і діалог прогресу @MilosKozak

---

(version3420)=

**Версія 3.4.2.0**

Дата випуску: 02-04-2026

- Equil: виправлено опір для різних моделей @hhfcvmars
- Tidepool: виправлено сесію @MilosKozak
- Medtrum: виправлено процес активації, щоб не було подвійного заповнення @MilosKozak
- COB: виправлено розрахунок COB (стосується небезпечного граничного випадку) @MilosKozak

---

(version3410)=

**Версія 3.4.1.0**

Дата випуску: 08-03-2026

**Ядро**

- Виправлено обробку переходу на літній/зимовий час @MilosKozak
- Покращено й уніфіковано визначення нормальної цілі (мг/дл > 99, ммоль/л > 5,5) @MilosKozak
- SMS: команда RESTART захищена PIN-кодом @MilosKozak
- Обслуговування: попередження, якщо вибрано неправильний каталог @MilosKozak

**Покращення драйверів помп**

- **Omnipod DASH**: код драйвера BLE перенесено в модуль omnipod/common @jwoglom
- **Omnipod DASH**: спроба виправити стан підключення @MilosKozak
- **Omnipod**: перевірка профілю перед активацією Pod, щоб не втрачати Pod (#4534) @brianV
- **Medtronic**: виправлено показ того самого типу кодування в діалозі налаштувань @mifi100
- **Medtronic**: підготовка спільних класів помп (підготовка до Tandem) @andy-rozman
- **RileyLink**: виправлення кодування (#4519) @mifi100
- **Equil**: розширено сумісність інсулінових помп за префіксом серійного номера (#4510) @hhfcvmars
- **Equil**: додано журналювання @MilosKozak
- **Diaconn G8**: виправлено помилку синхронізації журналу і додано підтримку прошивки 3.58+ @miyeongkim
- **Diaconn**: виправлено перетворення одиниць тривалості TBR @miyeongkim
- **Diaconn**: commandQueue.loadEvents() використовується для синхронізації історії @miyeongkim
- Дозволено введення інсуліну, коли петля призупинена, але помпа доступна @cschuijt

**Хмара / резервні копії**

- Додано резервне копіювання в Google Drive @Angus-repo
- Сповіщення в інтерфейсі, коли змінюється стан помилки хмарного сховища @Angus-repo
- Можна одночасно використовувати локальне і хмарне сховище @Angus-repo

**Tidepool**

- Покращено перехід Tidepool на OAuth2 @MilosKozak
- Виправлено безкінечний стан BLOCKED у Tidepool, виправлено відхилення порожніх SSID @michaeln-synapse

**NSClient**

- NSCv3: покращено повторне підключення @MilosKozak

**Wear OS**

- Показ нового IOB у результаті калькулятора, якщо IOB використовується в розрахунках @olorinmaia
- Виправлено BolusProgress на годиннику із загальною кількістю @Philoul

**Інтерфейс**

- Покращено значок ic_none для чергування місць введення @Philoul
- Виправлено: налаштування помпи в керуванні чергуванням місць введення не використовувалося @samfundev

**Учасники**

@MilosKozak @Philoul @olorinmaia @jwoglom @mifi100 @andy-rozman @Angus-repo @brianV @cschuijt @hhfcvmars @miyeongkim @samfundev @michaeln-synapse

---

(version3400)=

**Версія 3.4.0.0**

Дата випуску: 31-12-2025

**Перед оновленням:**

* Ця версія потребує Google Android 12.0 або новішого. Перевірте версію Android на телефоні, перш ніж оновлювати.
* Оновіть Android Studio до останньої версії, або краще використовуйте збірку в браузері.

**Нові функції**

* Робочий режим @MilosKozak
  * Показ [історії стану петлі](#AapsScreens-running-mode) на вкладках терапії
  * Показ і зміна [стану петлі з AAPSClient](#RemoteControl_aapsclient).<br>Увага: потрібне налаштування [NSClient > Синхронізація > Отримувати робочий режим з NS](#Preferences-nsclient-synchronization)
* [Нові CGM](../Getting-Started/CompatiblesCgms.md): Glunovo, Intelligo, Sinocare
* Підтримка [чергування місць введення](#Aapsscreens-site-rotation) @Philoul
* Нова [дія автоматизації](#automations-automation-action): увімкнути або вимкнути SMB @MilosKozak
* CGM Syai — це [довірене джерело](#GettingStarted-TrustedBGSource), і він підтримує розширену фільтрацію @MilosKozak

**Покращення Wear OS**

* значно менше використання батареї @MilosKozak
* покращення і виправлення інтерфейсу @olorinmaia
* код майже повністю переписано під поточний рівень бібліотек (раніше WearOS 2) @MilosKozak
* 2 нові віджети (complications) для розширених даних @Philoul
* Перехід на сучасний постачальник віджетів (complication provider) з DataStore @MilosKozak

**Виправлення витоків памʼяті**

* Виправлено витоки памʼяті в коді @MilosKozak
* Додано звіти LeakCanary про витоки памʼяті в Firebase Crashlytics @MilosKozak

**Покращення драйверів помп**

* **DanaI**: виправлено проблеми з розривом звʼязку @MilosKozak
* **RileyLink**: швидший звʼязок завдяки меншим затримкам @mifi100
* **Medtrum**: додано показ часу активації та віку патча @vanelsberg, виправлено великі літери в паролі @MilosKozak
* **Combo**: виправлено стани гонитви (race conditions) у тестах @MilosKozak @dv1
* **Equil**: оптимізовано підключення, менше використання батареї @MilosKozak

**Синхронізація з Nightscout**

* Покращено усунення дублікатів при збої NS @MilosKozak

**Покращення інтерфейсу та зручності**

* різні покращення @MilosKozak @Philoul @olorinmaia

**Автоматизація**

* Нова дія керування SMB: увімкнути/вимкнути SMB через автоматизацію @MilosKozak

**Тестування**

* Додано повні модульні тести для помп Equil, Eopatch, Dana і Medtronic @MilosKozak
* Покращено стабільність тестів і покриття в багатьох модулях @MilosKozak

**Tidepool**

* Tidepool OAUTH2 (підтримка нової автентифікації Tidepool) @MilosKozak

---

(version3321)=

## Версія 3.3.2.1

Дата випуску: 13-08-2025

- Виправлено Bluetooth-підключення Omnipod на Android 16
- Процес CI (збірка в браузері)
- Виправлено перетворення ммоль/л – мг/дл
- Виправлено неправильний вибір часу в діалогах у деяких часових поясах
- Виправлено читання ключів у простому режимі
- Виправлено відсутні прогнози на годиннику
- Покращено Конфігурацію (ConfigBuilder)
- Покращено повну синхронізацію NSCv3

---

(version3300)=

**Версія 3.3.2.0**

Дата випуску: 27-03-2025

**Як оновити**

* Щоб зібрати цю версію, потрібна [версія Android Studio під назвою "Meerkat"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) або новіша. Якщо ви вже зібрали версію 3.3.x, вам потрібно знову оновити Android Studio.

(version-enforcement)=

**Починаючи з цієї версії, сповіщення та примусове оновлення версії спрощено й пом'якшено, і вони працюють так:**

*  Термін дії не закінчується, коли пристрій офлайн (немає підключення до інтернету). Це означає, що додаткових періодів 60 і 90 днів більше немає.
*  Після закінчення терміну дії примусово вмикається режим LGS
*  Попередження/сповіщення ви будете отримувати рідше:
   - залишилося 28+ днів: кожні 7 днів
   - залишилося 27–14 днів: кожні 3 дні
   - потім раз на день
   - Сповіщення зʼявляється після полудня, щоб не турбувати вас уночі
* Є лише 2 види сповіщень
   - Доступна нова версія (не впливає на AAPS)
   - Термін дії застосунку закінчується в певну дату в майбутньому (ще не впливає на AAPS) / закінчився (AAPS перейде в режим LGS)

**Новини**

* SMS-команда RESTART @MilosKozak
* Параметри перемикання профілю на годиннику @olorinmaia
* Темний режим циферблата AAPS V2 @olorinmaia
* Покращення обміну даними G7 @olorinmaia
* Налаштування віджета @MilosKozak
* Покращення інтерфейсу RadioButtons @olorinmaia
* Автоматизація: вибір місця на карті @MilosKozak
* Версія видна на головних екранах @MilosKozak
* Обовʼязкова компіляція з наявною системою git (без завантаження zip)
* Показ версії на головному екрані @MilosKozak
* Покращення вивантаження в Tidepool @ConstantinMatheis

**Виправлення помилок**

* Виправлення розірвання звʼязування (unbonding) Dash @Andreas
* Виправлення Garmin @robertbuessow @suside
* Виправлено показ IOB у діалогах @olorinmaia
* Покращено правопис і перевірку відповідей у завданнях @MilosKozak
* Виправлено показ емульованих TBR @MilosKozak
* Виправлено обхід захисту @tdrkDev

---

**Версія 3.3.1.3**

Дата випуску: 21-01-2025

**Виправлення помилок**

* Dash: звʼязування (bonding) необовʼязкове (за замовчуванням вимкнено) @MilosKozak
* Equil: виправлено болюс 10+ Од, покращено тривоги @EquilHack
* Garmin: покращення для годинника @swissalpine
* Покращення для годинника @olorinmaia
* Керування станом петлі з годинника @tdrkDev
* Покращення стабільності

*  **Можливо, потрібно буде знову [налаштувати Authenticator](#sms-commands-authenticator-setup).**

---

**Версія 3.3.1.2**

Дата випуску: 15-01-2025

**Як оновити**

* Щоб зібрати цю версію, потрібна [версія Android Studio під назвою "Ladybug Feature Drop"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) або новіша. **Це не те саме, що звичайна "Ladybug".** Якщо ви вже зібрали версію 3.3.x, вам потрібно знову оновити Android Studio.

**Виправлення помилок**

* Dash: звʼязування (bonding) на Android 15+
* Повернуто кнопку Dexcom на екран «Огляд»
* Equil: можна видалити помпу, яка не працює
* Попередження, коли коефіцієнт коригування DynISF дорівнює нулю
* NSCv3: виправлено звʼязок через websocket на телефонах з трохи різним часом
* SMS-команди: виправлено OneTimePassword. **Можливо, потрібно буде знову [налаштувати Authenticator](#sms-commands-authenticator-setup).**
* Виправлено проблему, коли деякі налаштування більше не можна було змінити.
* Виправлено скидання головного пароля з віртуальною помпою.
* Виправлено імпорт великих файлів резервної копії налаштувань.

---

**Версія 3.3.1.0**

Дата випуску: 06-01-2025

**Зміни інтерфейсу**

* [Додано кольори, щоб розрізняти AAPSClient і AAPSClient2](#RemoteControl_aapsclient) @MilosKozak
* Покращено вигляд і значки дій користувача

**Інші функції**

* Новий тригер автоматизації: [кількість кроків](#screen-heart-rate-steps) @Roman Rihter
* Можна отримувати все при повній синхронізації NSCv3 (зокрема дані, які раніше не синхронізувалися, наприклад TBR) @MilosKozak
* NSClient v3: оголошення тепер працюють (_тобто_ з AAPSClient до AAPS) @MilosKozak

**Технічні зміни та виправлення помилок**

* Виправлено збій Insight @philoul
* Виправлено створення надто великої кількості записів deviceStatus у Nightscout @MilosKozak
* Виправлено засвоєння вуглеводів @MilosKozak
* Виправлено колір RadioButtons і CheckBoxes @MilosKozak
* Виправлено помилку в перенесенні відсотка DynISF @MilosKozak
* Виправлено неправильно розміщене сповіщення DynISF @MilosKozak
* Виправлено помилку в циферблатах @philoul

---

**Версія 3.3.0.0**

Дата випуску: 29-12-2024

**Основні функції**

* Функція **[Dynamic ISF](../DailyLifeWithAaps/DynamicISF.md)** більше не окремий плагін. Тепер це параметр плагіна [OpenAPS SMB](#Config-Builder-aps), і її поведінка дещо змінилася:
  * **Перемикання профілю** і **відсоток профілю** тепер враховуються для **Dynamic ISF** щодо сили динамічної чутливості
  * Розраховується середній **ISF** за останні 24 год, і це значення використовується для калькулятора болюса та розрахунку **COB**. Значення **ISF профілю** взагалі не використовується (крім запасного варіанта, коли немає історичних даних)
  * Сторінку документації DynamicISF переписано. Будь ласка, прочитайте важливий розділ [Що врахувати перед увімкненням Dynamic ISF](#dyn-isf-things-to-consider-when-activating-dynamicisf).
* [«Увімкнути SMB завжди» і «Увімкнути SMB після вуглеводів»](#Open-APS-features-enable-smb-always) для користувачів FreeStyle Libre 2 і Libre 3
  * Примітка: потрібна остання версія xDrip+ або Juggluco.
* Нові тригери **автоматизації**
* Фоновий експорт налаштувань

**Як оновити**

* Перед оновленням:
  * **<span style="color:red">Ця версія потребує Google Android 11.0 або новішого</span>**. Перевірте версію Android на телефоні, перш ніж оновлювати.
  * Якщо ви використовуєте «старий» драйвер Combo з пристроєм ruffy, перейдіть на [рідний драйвер Combo](../CompatiblePumps/Accu-Chek-Combo-Pump-v2.md) перед оновленням
  * Під час оновлення ви втратите свої [додаткові графіки](#AapsScreens-section-g-additional-graphs) на головному екрані: якщо потрібно, запишіть вручну поточне налаштування, щоб після оновлення створити їх знову.
  * [Проблеми з підключенням Bluetooth, які деякі люди мають на Android 15](../Getting-Started/Phones.md), цей випуск **НЕ** вирішує (це проблема Android, а не **AAPS**). Виправлення є у версії 3.3.1.2.
  * Кнопки BYODA на головному екрані більше немає через обмеження Android. Це виправлено у версії 3.3.1.2.
* Інструкції з оновлення: виконайте кроки з посібника [Оновлення до нової версії](../Maintenance/UpdateToNewVersion.md).
  * Щоб зібрати цю версію, потрібна [версія Android Studio під назвою "Ladybug"](#Building-APK-recommended-specification-of-computer-for-building-apk-file) або новіша. Якщо у вас уже встановлена старіша версія Android Studio, можливо, вам потрібно буде <span style="color:red">встановити версію JVM 21</span>. Дивіться [Усунення проблем з Android Studio > Incompatible Gradle JVM](#incompatible-gradle-jvm).
  * Порада: якщо ви не хочете втратити історію **AAPS**, ЗАВЖДИ робіть ОНОВЛЕННЯ, а НЕ ВИДАЛЕННЯ/ВСТАНОВЛЕННЯ. Про всяк випадок зробіть резервну копію поточних налаштувань **AAPS** і збережіть старий APK, щоб повернутися до старої версії, якщо щось піде не так.
* Після оновлення:
  * Встановіть нове [налаштування «Каталог AAPS»](#preferences-maintenance-logdirectory) на вкладці «Обслуговування».

**Детальні зміни**

**CGM і помпи**

* [«Увімкнути SMB завжди» і «Увімкнути SMB після вуглеводів»](#Open-APS-features-enable-smb-always) для користувачів FreeStyle Libre 2 і Libre 3 @MilosKozak
* Покращення [драйвера Medtrum](../CompatiblePumps/MedtrumNano.md) @jbr77rr
  * Покращення звʼязку, зокрема нове налаштування, яке обходить проблеми на деяких смартфонах
  * Показ рівня резервуара на початку активації
  * Виправлено помилку, коли активація поверталася на початок і користувач не міг її завершити
  * Зворотний звʼязок про стан синхронізації та інші пояснення
* Нова підтримувана помпа: [Equil 5.3](../CompatiblePumps/Equil5.3.md) @EquilHack
* Нові підтримувані CGM: [Ottai](../CompatibleCgms/OttaiM8.md) @ottai-developer і [Syai Tag](../CompatibleCgms/SyaiTagX1.md) @syai-dev
* Драйвер Insight переписано на kotlin @Philoul
* Видалено старий драйвер Combo, який залежав від ruffy

**Зміни інтерфейсу**

* [Простий режим](#preferences-simple-mode) увімкнено за замовчуванням при новому встановленні @MilosKozak
* Нові параметри [Швидкого майстра](#Preferences-quick-wizard) @radicalb
  * Швидкий майстер тепер використовує ту саму логіку розрахунку і показу болюсу, що й калькулятор. Тепер у Швидкому майстрі можна використовувати поле «Час прийому вуглеводів», щоб ввести болюс заздалегідь.
* Нове [меню масштабу графіка](#aaps-screens-main-graph); покращення інтерфейсу [меню додаткових графіків](#AapsScreens-activate-optional-information) @Philoul
* [Покращено вигляд Конфігурації (ConfigBuilder)](../SettingUpAaps/ConfigBuilder.md) @MilosKozak
  * Тепер розділи за замовчуванням згорнуті. Щоб розгорнути, натисніть стрілку.
* Змінна чутливість видна в AAPSClient
* Покращення інтерфейсу калькулятора болюса @kenzo44
* Виправлено показ тексту на вкладках помп при світлій темі @jbr77rr

**Інші функції**

* [Фоновий експорт налаштувань](#ExportImportSettings-Automating-Settings-Export) @vanelsberg
* Новий [тригер автоматизації](#automations-automation-triggers) @vanelsberg
  * Активація Pod (лише для патч-помп)
* Нові [тригери автоматизації](#automations-automation-triggers) @jbr77rr
  * Вік канюлі, вік інсуліну, вік батареї, вік сенсора, рівень резервуара, рівень батареї помпи
* Дозволено вводити відʼємні вуглеводи @MilosKozak
* Новий параметр [«Каталог AAPS»](#preferences-maintenance-settings), щоб вибрати інший каталог для зберігання, ніж стандартний.
* Дозволено [записи інсуліну, коли помпа призупинена](#aaps-screens-buttons-insulin) @jbr77rr
* Оновлено [Завдання 2](#objectives-objective2) @MilosKozak
  * Перевірка, що головний пароль встановлено і ви його знаєте
* Випадкові вуглеводи в тестовому режимі @MilosKozak
* Виправлено помилку в розрахунку TDD @MilosKozak
* SMS-команди: можна [**не** надсилати SMS про зміну профілю](#sms-commands-too-many-messages), яка прийшла з NS @MilosKozak

**Розумні годинники**

* покращення для годинника і циферблатів @Philoul @MilosKozak @olorinmaia
* Плитки годинника з дій автоматизації @Philoul
* Обʼєднані циферблати з AAPS, AAPSClient і AAPSClient2, щоб стежити за більшою кількістю пацієнтів @Philoul @MilosKozak
* EXTRA: show\_user\_actions\_on\_watch\_only @MilosKozak

**Технічні зміни**

* [змінено розташування файлів журналу](#Accessing-logfiles-accessing-logfiles)
* нова внутрішня структура модулів @MilosKozak
* шар збереження даних відокремлено від основного коду @MilosKozak
* файли збірки переписано на kts @MilosKozak
* алгоритми переписано на kotlin для кращої продуктивності @MilosKozak
* дуже багато нових модульних тестів @MilosKozak та інші
* більше коду переведено на kotlin @MilosKozak
* нове керування налаштуваннями, xml \-\> kotlin @MilosKozak
* нова конфігурація CI, CI працює на власних серверах @MilosKozak
* бібліотеки оновлено до останніх версій, toml @MilosKozak
* перехід на kotlin 2.0, java 21 @MilosKozak

---

(version3204)=

## [Версія 3.2.0.4](https://github.com/nightscout/AndroidAPS/releases/tag/3.2.0.4)

Дата випуску: 27-02-2024

Це остання версія, яка підтримує Android 10. Якщо ви не можете оновитися до Android 11, [оновіть AAPS до 3.2.0.4](#update-aaps-3204).

**Зміни**

- Підтримка G7 через xDrip
- Виправлення Medtrum
- Виправлення значка автоматизації
- Виправлення проходження завдання 1

---

(version3200)=

**Версія 3.2.0.0 присвячена @Philoul**

Дата випуску: 23-10-2023

**Важливі підказки**

- Потрібен NS 15
- Якщо в плагіні NS v3 використовуються websockets, то терапія, введена через інтерфейс NS (кнопка «плюс») та іншими застосунками, які використовують API v1, не надсилається в AAPS. Це буде виправлено в майбутньому випуску NS. Завжди використовуйте той самий клієнт (v1 або v3) в AAPS і AAPSClient, доки NS повністю не перейде всередині на v3. Те саме стосується самих AAPS і AAPSClient.
- Websockets у плагіні v3 працюють подібно до плагіна v1. Без websockets AAPS регулярно планує завантаження з NS. Це має зменшити споживання енергії, бо NS не підключений постійно. З іншого боку, це означає затримки в обміні даними. Будь ласка, прочитайте [тут](#Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS) важливі зауваження від команди розробників, перш ніж використовувати його!
- Якщо ви використовуєте xDrip як джерело CGM, після оновлення вам потрібно вибрати його знову через внутрішні зміни
- Tidepool можна використовувати замість NS, щоб пройти перше завдання
- Якщо ви надсилаєте дані в xDrip+, вам потрібно налаштувати плагін синхронізації xDrip. Щоб отримувати значення ГК з AAPS в xDrip, як джерело потрібно вибрати “xDrip+ Sync Follower”
- Якщо ви хочете перейти на драйвер ComboV2, Ruffy потрібно видалити, а помпу знову спарувати з AAPS
- Щоб використовувати плагін DynISF, вам потрібно почати Завдання 11 (усі попередні завдання мають бути завершені, щоб можна було почати 11)

**Зміни**

- Драйвер помпи EOPatch2 / GlucomenDay @jungsomyeonggithub @MilosKozak
- Драйвер помпи ComboV2 (Ruffy більше не потрібен) @dv1
- Драйвер Medtrum Nano @jbr7rr
- Підтримка корейської DanaI @MilosKozak
- Підтримка CGM Glunovo @christinadamianou
- Підтримка G7 @MilosKozak @rICTx-T1D @khskekec
- Плагін NSClient v3 @MilosKozak
- Підтримка Tidepool @MilosKozak
- Плагін згладжування @MilosKozak, @justmara, експоненційне згладжування @nichi (Tsunami), згладжування за середнім @jbr7rr
- Плагін DynamicISF @Chris Wilson, @tim2000s
- Циферблат Garmin і підтримка частоти серцевих скорочень (HeartRate) @buessow
- Новий логотип @thiagomsoares
- Новий циферблат @Philoul
- виправлено дуже багато проблем з версії 3.1
- нотатки можна додавати в більшій кількості місць @Sergey Zorchenko
- Виправлення інтерфейсу @MilosKozak @osodebailar @Andries-Smit @yodax @Philoul @dv1 @paravoid
- нові SMS-команди LOOP LGS/CLOSED @pzadroga
- переклади для годинника (Wear) @Andries-Smit
- звʼязок з xDrip перенесено в окремий модуль @MilosKozak
- внутрішні зміни: оновлені версії бібліотек, перехід на rx3, нова структура модулів @MilosKozak
- виправлення драйвера Diaconn @miyeongkim
- більше можливостей обслуговування бази даних @MilosKozak
- AAPSClient показує, чи основний телефон підключений до електромережі @MilosKozak
- Зміна в калькуляторі болюса. Якщо CGM недоступний, відсоток ігнорується (тобто використовується 100 %)
- перехід на систему збірки kts @MilosKozak
- покращена інтеграція з CI @MilosKozak @buessow
- очищення тестів @ryanhaining @MilosKozak
- понад 110 тис. нових рядків коду, 240 тис. змінених рядків, 6884 змінені файли

(Important-comments-on-using-v3-versus-v1-API-for-Nightscout-with-AAPS)=

**Важливі зауваження щодо використання API v3 і v1 для Nightscout з AAPS**

v1 — це старий протокол для обміну даними між вебсайтом NS і сервером NS. Він має багато обмежень
- v1 надсилає дані лише за 2 дні
- v1 надсилає всі дані за 2 дні при кожному повторному підключенні
- websockets обовʼязкові = постійне підключення, більше споживання батареї
- при частих розривах звʼязку з NS підключення призупиняється на 15 хвилин, щоб не витрачати багато даних

v3 — це новий протокол. Безпечніший і ефективніший
- з токенами можна точніше визначити права доступу
- протокол ефективніший з обох боків (AAPS і NS)
- Він може читати з NS дані до 3 місяців
- на кожному пристрої можна вибрати, використовувати websockets чи ні (з ними оновлення швидші, без них — менше споживання енергії, але оновлення повільніші, тобто хвилини)
- NSClient не призупиняється при розривах звʼязку

ОБМЕЖЕННЯ
- З AAPS 3.2 потрібно використовувати NS 15
- v3 не бачить змін, зроблених через протокол v1 (імовірно, це буде вирішено в одній із майбутніх версій NS)
- у зворотному напрямку, через старий неефективний спосіб відстеження змін, v1 бачить зміни, зроблені v3
- памʼятайте, що NS поки що всередині використовує v1, тому, якщо ви використовуєте v3, вводити дані через веб-інтерфейс NS неможливо. Якщо ви хочете вводити дані віддалено, вам потрібно використовувати AAPSClient або SMS

РЕКОМЕНДОВАНЕ НАЛАШТУВАННЯ
- через усе сказане вище вам слід вибрати лише один спосіб і використовувати його на всіх пристроях (памʼятайте, що на момент написання всі інші вивантажувачі використовують v1). Якщо ви вирішите перейти на v3, виберіть v3 в AAPS і в усіх AAPSClient
- v3 краще через ефективність
- використовувати websockets з v3 чи ні — залежить від ваших уподобань
- ДУЖЕ рекомендовано, щоб AAPS збирав усі дані, а потім вивантажував їх у NS як єдиний вивантажувач. Усі інші пристрої/застосунки мають лише читати з NS. Так ви уникнете конфліктів і помилок синхронізації. Це стосується і передавання даних ГК в NS через Dexcom Share connector тощо

---

(version3100)=

**Версія 3.1.0**

Дата випуску: 19-07-2022

[Примітки до випуску](https://github.com/nightscout/AndroidAPS/releases/tag/3.1.0)

---

**Версія 3.0.0**

Дата випуску: 31-01-2022

[Примітки до випуску](https://github.com/nightscout/AndroidAPS/releases/tag/3.0.0)

---

(version2821)=

## Версія 2.8.2.1

Дата випуску: 05-10-2021

Це остання версія, яка підтримує Android 8. [Примітки до випуску](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2.1)

---

**Версія 2.8.2**

Дата випуску: 23-01-2021

[Примітки до випуску](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.2)

---

(version-2811)=

(important-hints-2-8-1-1)=

**Версія 2.8.1.1**

Дата випуску: 12-01-2021

[Примітки до випуску](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.1.1)

---

(Releasenotes-version-2-8-0)=

**Версія 2.8.0**

Дата випуску: 01-01-2021

[Примітки до випуску](https://github.com/nightscout/AndroidAPS/releases/tag/2.8.0)

---

(Releasenotes-version-2-7-0)=

**Версія 2.7.0**

Дата випуску: 24-09-2020

[Примітки до випуску](https://github.com/nightscout/AndroidAPS/releases/tag/2.7.0)

---

(Releasenotes-version-2-6-1-4)=

**Версія 2.6.1.4**

Дата випуску: 04-05-2020

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2614)

---

**Версія 2.6.1.3**

Дата випуску: 03-05-2020

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2613)

---

**Версія 2.6.1.2**

Дата випуску: 19-04-2020

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2612)

---

**Версія 2.6.1.1**

Дата випуску: 06-04-2020

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-2611)

---

**Версія 2.6.1**

Дата випуску: 21-03-2020

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-261)

---

(Releasenotes-version-2-6-0)=

**Версія 2.6.0**

Дата випуску: 29-02-2020

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-260)

---

**Версія 2.5.1**

Дата випуску: 31-10-2019

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-251)

---

(Releasenotes-version-2-5-0)=

**Версія 2.5.0**

Дата випуску: 26-10-2019

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-250)

---

**Версія 2.3**

Дата випуску: 25-04-2019

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-23)

---

**Версія 2.2.2**

Дата випуску: 07-04-2019

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-222)

---

**Версія 2.2**

Дата випуску: 29-03-2019

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-22)

---

**Версія 2.1**

Дата випуску: 03-03-2019

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-21)

---

**Версія 2.0**

Дата випуску: 03-11-2018

[Примітки до випуску](https://github.com/openaps/AndroidAPSdocs/blob/e7e2e73cae3dd16af3391ce770fb48b3b3388c1b/docs/EN/Maintenance/ReleaseNotes.md#version-20)

---

**Версія 1.0**

```{admonition} First version of **AAPS**
:class: note

Перша тестова версія зʼявилася у 2015 році, а перший випуск — у 2016 році.

Точна хронологія цих випусків зараз недоступна, але це питання ставили кілька разів, тому ми записуємо це тут.

```
![AAPS 1.0](../images/update/AAPS1.0.png)
