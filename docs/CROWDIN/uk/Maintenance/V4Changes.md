(v4-changes)=
# Що змінилося в AAPS v4

На цій сторінці зібрано важливі **зміни в поведінці** між **AAPS** v3 і v4 — те, що працює інакше, перемістилося або було видалено, — щоб наявні користувачі знали, чого чекати після оновлення. Див. також [Примітки до випуску](ReleaseNotes.md) і [посібник з оновлення](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 видалено

**AAPS** v3 мав **два** плагіни синхронізації з Nightscout:

- **NSClient** — старий клієнт (старий Nightscout REST / socket.io API, його також називають *«v1»*), і
- **NSClientV3** — клієнт для новішого Nightscout **API v3**.

В **AAPS** v4 старий плагін **NSClient (v1)** **видалено**. Для синхронізації з Nightscout залишився лише **NSClientV3**.

```{admonition} What you need to do
:class: important
Якщо ви (або ваш **AAPSClient**-послідовник) досі синхронізували дані через старий плагін **NSClient (v1)**, перейдіть на **NSClientV3** до або після оновлення:

- Відкрийте **[Конфігурація](../SettingUpAaps/ConfigBuilder.md) → Звʼязок → NSClientV3**.
- Введіть **URL Nightscout** і **токен доступу** (NSClientV3 використовує токен доступу, *а не* старий API secret — див. [створення токена](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Ваш сайт Nightscout має підтримувати **API v3** (Nightscout 15 або новіший). From **AAPS** 4.0.2 it must be Nightscout **15.0.9** or newer, see [Food is shared through Nightscout](#v4changes-food-sync).
- Для віддаленого керування з **AAPSClient** websockets **обов’язкові** на обох телефонах. From **AAPS** 4.0.2 there is no setting for them, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Data that **NSClient (v1)** wrote to Nightscout is not taken by **Full sync**, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
```

Це впливає лише на те, як застосунок обмінюється даними з Nightscout; ваші дані в Nightscout не змінюються.

---

## Нижня панель навігації: Терапія, Сцени і Керувати

В **AAPS** v3 ви переходили між частинами застосунку за допомогою рядка **вкладок** (Огляд, Дії, Терапія, …), а кілька функцій були **плагінами**, які ви вмикали в Config Builder (**Дії**, **Автоматизація**, **Їжа**, …).

В **AAPS** v4 вкладок більше немає, як і прапорця з оком у Config Builder, який показував плагін як вкладку. Головний екран — це **Огляд**, а **нижня панель навігації** дає вам три панелі. **Дії, Автоматизація та Їжа більше не є плагінами** — у [Конфігурації](../SettingUpAaps/ConfigBuilder.md) (так тепер називається Config Builder) нічого не треба вмикати; їхні функції тепер знаходяться в цих панелях.

(v4changes-treatments)=
### Терапія — введення і подача

На панелі **Терапія** ви записуєте або подаєте терапію: **Калькулятор болюса**, **Інсулін** (ручний болюс), **Вуглеводи**, **Терапія** (інсулін і вуглеводи разом), **Калібрування**, **CGM** (відкриває ваш застосунок CGM, якщо його налаштовано) і ваші **[Швидкі майстри](../DailyLifeWithAaps/QuickWizards.md)**.

![Нижня панель «Терапія»](../images/v4/BehavioralChanges/treatments_sheet.png)

На **годиннику Wear OS** ту саму терапію вводять з **меню AAPS** на годиннику (Калькулятор болюса / Калькулятор, eCarbs, Терапія, …):

![Дії терапії в меню AAPS на годиннику](../images/v4/BehavioralChanges/treatments_watch.png)

### Сцени

Ваші шаблони для різних ситуацій — див. [Сцени](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Керувати — керування і активація

На панелі **Керувати** ви керуєте всім іншим і активуєте це: **[Профіль](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Налаштування інсуліну** (ваші конфігурації інсуліну), **[Тимчасова ціль](../DailyLifeWithAaps/TempTargets.md)**, шаблони **[Швидкий майстер](../DailyLifeWithAaps/QuickWizards.md)**, **[Сцени](../DailyLifeWithAaps/Scenes.md)**, **Автоматизація**, **Їжа**, **Чергування місць введення**, **Помпа**, **[Авторизовані клієнти](../RemoteFeatures/ClientMasterControl.md)** — а також дії з помпою, які раніше були на вкладці *Дії* (**Подовжений болюс**, **Скасувати тимчасовий базал**, **Підготовка/Заповнення**, **Встановлення сенсора**, **Заміна батареї помпи**).

![Нижня панель «Керувати»](../images/v4/BehavioralChanges/manage_sheet.png)

Усі ваші наявні правила автоматизації і записи їжі зберігаються; змінився лише спосіб, яким ви відкриваєте ці функції.

(screens-action-tab)=
#### Куди поділася вкладка «Дії»?

**AAPS** 3.x мав вкладку «Дії». В **AAPS** 4 її функції знаходяться в інших місцях:

* **Перемикання профілю** і **Відсоток профілю**: торкніться [назви профілю](#aaps-screens-profile--target) на головному екрані або **Керувати → Профіль**. Див. [Змінити відсоток профілю](#ProfileSwitch-change-percentage).
* **Тимчасова ціль**: натисніть на [ціль](#aaps-screens-profile--target) на головному екрані або **Керувати → Тимчасова ціль**.
* **Підготовка/Заповнення**, **Встановлення сенсора**, **Контроль ГК** та інші записи careportal: у розгорнутій [панелі стану](#aaps-screens-careportal), у **Керувати** або як кнопки [швидкого запуску](../DailyLifeWithAaps/QuickLaunch.md).
* **Перегляд історії**, **Статистика** (TDD): у **меню** (☰).

```{admonition} Profile switch and profile percentage
:class: note
В **AAPS** v3 довге натискання на назву профілю відкривало діалог перемикання профілю (відсоток, тривалість, тимчасова ціль для активності). В **AAPS** v4 **торкніться** назви профілю (або **Керувати → Профіль**), потім торкніться круглої кнопки **▶** внизу праворуч, щоб відкрити ті самі налаштування. Див. [Зміна відсотка профілю](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## Захист налаштувань тепер блокує також екрани керування

В **AAPS** v3 [Захист налаштувань](#Preferences-settings-protection) запитував пароль лише тоді, коли ви відкривали налаштування. Без нього ви все одно могли додавати або редагувати профілі на вкладці **Локальний профіль**.

В **AAPS** v4 Захист налаштувань також охоплює редагування на екранах керування: **Профіль**, **Налаштування інсуліну**, **Тимчасова ціль** і **Швидкий майстер**. Якщо ваші налаштування заблоковано, ці екрани відкриваються **лише для читання**:

- Ви можете переглядати записи і **▶ Активувати** їх або використовувати.
- Кнопки **Додати / Редагувати / Клонувати / Видалити** **приховано**. Лише **✏️ олівець** у верхній панелі показує, що редагування можна розблокувати.

![Екран «Профіль» лише для читання — внизу тільки «Активувати», у верхній панелі олівець](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
Щоб додати, редагувати, клонувати або видалити запис, торкніться **✏️ олівця** у верхній панелі і введіть пароль налаштувань (або використайте біометрію). З'являться кнопки.

Якщо вам не потрібно захищати налаштування, ви можете вимкнути Захист налаштувань у **Налаштування → Захист**.
```

---

(v4changes-active-insulin)=
## Інсулін, який використовується, не можна редагувати

В **AAPS** v3 ви могли будь-коли змінити DIA інсуліну, який використовували.

В **AAPS** v4 інсулін, позначений **АКТИВНИЙ** у **Керувати → Налаштування інсуліну**, сірий: ви не можете його редагувати або видалити.

Під час оновлення **AAPS** зберігає інсулін і DIA, які вже записані у ваших перемиканнях профілю з v3. Якщо він знаходить старіші записи, для яких відомий інсулін, але невідома DIA, він використовує для них DIA за замовчуванням і один раз показує повідомлення, наприклад *Старі записи не мали тривалості дії інсуліну, тому для Lyumjev використано 9,0 год. Перевірте налаштування інсуліну — вже перенесені записи потім не оновлюються.* Коли ви побачите це повідомлення, перевірте налаштування інсуліну.

When you [import settings](#ExportImportSettings-import-from-aaps-3) exported from **AAPS** 3.x, the insulin of that backup is not imported. After the import, check the insulin marked **ACTIVE** in **Manage → Insulin settings**.

```{admonition} What you need to do
:class: important
Щоб змінити DIA або пік, додайте новий інсулін кнопкою **+**, налаштуйте його, збережіть і **▶ Активуйте** його. Див. [Зміна інсуліну, який використовується](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## Віддалене керування з AAPSClient потребує спарювання

В **AAPS** v3 **AAPSClient** керував **AAPS**, записуючи терапію careportal у Nightscout, і не міг подати болюс.

В **AAPS** v4 клієнт і основний телефон **спаровуються** один раз, і кожна команда підписується. Основний телефон перевіряє і підтверджує кожну команду, і тепер клієнт також може подати болюс.

- Кожен клієнт має **[роль](#client-master-control-roles)**, яка обмежує, що він може робити.
- Treatments and changes typed directly into Nightscout (the website, other apps) are no longer applied, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Кожен клієнт отримує **[власний токен Nightscout](#client-master-control-own-token)** лише з тими правами, які йому потрібні.

```{admonition} What you need to do
:class: important
On the main phone, turn on **Allow client control** (it is off by default). Pair each **AAPSClient** with the main phone: see [Master ↔ Client control](#client-master-control). Якщо на основному телефоні є токен адміністратора, основний телефон показує QR-код, який налаштовує і спаровує клієнт одним скануванням. Якщо раніше ви вводили терапію на сайті Nightscout, тепер вводьте її на спареному клієнті.
```

---

(v4changes-nightscout-upload-only)=
## The main phone only uploads to Nightscout

{bdg-info}`AAPS 4.0.2+`

Up to **AAPS** 4.0.1 you could choose in the NSClient settings what **AAPS** uploads to Nightscout and what it takes from it. While client control was on, the main phone was in *hardened mode* and took no changes from Nightscout.

From **AAPS** 4.0.2 this is the only way the main phone works:

- The main phone **uploads** all its data to Nightscout, BG included. The settings "**Upload data to NS**", "**Upload BG data to NS**" (in the BG source), all "**Receive ... from NS**" settings and "**Use websockets**" are removed.
- It takes from Nightscout only BG (when **NSClient BG** is its BG source), the food list, and the data of a **Full sync**. Treatments, temp targets, profile changes, running mode changes and deletes made on the Nightscout website or in other apps are not applied.
- **Allow client control** is **off** by default, also in Simple Mode. It is in **Manage → Authorized clients** and in the NSClient settings under **Remote control**. A main phone that already has paired clients keeps it on.
- The main phone keeps a websocket open only while **Allow client control** is on or Nightscout is its BG source. Otherwise it checks Nightscout every 5 minutes, and Nightscout alarms and announcements are not shown.
- **Full sync** takes only the data that an **AAPS** master wrote to Nightscout. Data from other apps, and data written through the old Nightscout API v1 (for example by **NSClient (v1)** or the Nightscout profile editor), is not taken. To take everything once, put an empty file named `full_sync_all` in `AAPS/extra` before you start **Full sync**. See [What the master takes from Nightscout](#client-master-control-hardened-mode).
- **AAPSClient** takes everything from Nightscout, as before.

After the update, **AAPS** and **AAPSClient** show a notification once that explains the change. A new install does not show it.

```{admonition} What you need to do
:class: important
If you used to enter treatments, temp targets or profile changes on the Nightscout website or in other apps, use a paired **AAPSClient** instead: turn on **Allow client control** on the main phone and pair the client, see [Master ↔ Client control](#client-master-control).
```

---

(v4changes-food-sync)=
## Food is shared through Nightscout

{bdg-info}`AAPS 4.0.2+`

Up to **AAPS** 4.0.1 the food list came from Nightscout only with a **Full sync**, and a food change made in **AAPS** did not go to Nightscout.

From **AAPS** 4.0.2:

- A food that is added or changed in Nightscout comes to **AAPS** without a **Full sync**.
- The main phone uploads its food changes to Nightscout. It is the only phone that writes food to Nightscout.
- A paired **AAPSClient** with the role **Caregiver** or higher changes food through the main phone, as it changes the other records. When the client is not paired, cannot reach the main phone or has a lower role, its food list is read-only.
- A food that is deleted in Nightscout (not in **AAPS**) can stay on the main phone. Remove foods in **AAPS**.
- **AAPS** needs Nightscout **15.0.9** or newer. With an older Nightscout, a change from **AAPS** can fail for a food that was made in the Nightscout food editor, and the food editor still shows foods that **AAPS** removed. **AAPS** then shows the notice *"Nightscout … is not supported"*. The synchronization continues.

```{admonition} What you need to do
:class: important
Update your Nightscout site to version 15.0.9 or newer before you update **AAPS**, see [updating your site](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Подвоєні дані ГК тепер перемикають петлю в режим «Зупинка базалу при низькому ГК»

Коли **AAPS** отримує те саме значення ГК двічі (червоний значок попередження на ярлику джерела ГК у нижній панелі), він не може надійно розрахувати тренд, тому перестає подавати коригувальний інсулін.

В **AAPS** v3 це відбувалося непомітно у фоні: ваша петля все ще показувалася як **Закрита петля**, хоча вже не могла коригувати.

В **AAPS** v4 цю зміну видно. Закрита петля перемикається в режим **Зупинка базалу при низькому ГК**, а діалог петлі пояснює причину: *«Режим LGS через подвоєні значення в джерелі ГК»*. **AAPS** все ще може зменшити або зупинити базал, щоб захистити вас від гіпо.

```{admonition} What you need to do
:class: important
Знайдіть і видаліть подвоєні значення — див. [Знак попередження ГК](#aaps-screens-bg-warning-sign).

Коли їх не стане, **AAPS** залишиться в режимі **Зупинка базалу при низькому ГК**. Він не повернеться до **Закрита петля** сам: натисніть і утримуйте значок петлі та знову виберіть **Закрита петля**.
```

---

(v4changes-tidepool)=
## Tidepool: дані тепер показуються під назвою пристрою AAPS

В **AAPS** v3 дані, вивантажені в [Tidepool](../SettingUpAaps/Tidepool.md), показувалися в Tidepool під іншою назвою пристрою.

В **AAPS** v4 дані показуються під назвою пристрою **AAPS**. Після оновлення **AAPS** починає в Tidepool новий набір даних. Ваші старіші дані залишаються в Tidepool під старою назвою пристрою.

```{admonition} What you need to do
:class: important
Зазвичай нічого робити не треба: нові дані просто з'являються під **AAPS**.

**Не** запускайте «**Повна синхронізація**», поки старі дані ще є в Tidepool: тоді ті самі дані будуть там двічі. Якщо ви хочете бачити всі дані під новою назвою, спочатку натисніть кнопку «**Видалити всі дані**» на [екрані Tidepool](#tidepool-menu) (вона також видаляє старі дані, вивантажені **AAPS**), потім запустіть «**Повна синхронізація**». Повторно вивантажити можна лише ті дані, які ще зберігаються в **AAPS** на вашому телефоні.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
