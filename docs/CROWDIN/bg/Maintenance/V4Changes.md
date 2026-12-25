(v4-changes)=
# Какво се промени в AAPS v4

Тази страница събира важните **промени в поведението** между **AAPS** v3 и v4 – неща, които работят различно, преместени са или са премахнати – за да знаят съществуващите потребители какво да очакват при актуализиране. Вижте също [Бележки към версиите](ReleaseNotes.md) и [ръководството за актуализиране](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## NSClient v1 е премахнат

**AAPS** v3 включваше **два** плъгина за синхронизация с Nightscout:

- **NSClient** – старият клиент (старият Nightscout REST / socket.io API, наричан още *„v1“*), и
- **NSClientV3** – клиентът за по-новия Nightscout **API v3**.

В **AAPS** v4 старият плъгин **NSClient (v1)** е **премахнат**. За синхронизация с Nightscout остава само **NSClientV3**.

```{admonition} What you need to do
:class: important
Ако вие (или вашият последовател с **AAPSClient**) все още синхронизирате със стария плъгин **NSClient (v1)**, преминете към **NSClientV3** преди или след актуализацията:

- Отворете **[Конфигурация](../SettingUpAaps/ConfigBuilder.md) → Комуникация → NSClientV3**.
- Въведете своя **Nightscout адрес** и **токен за достъп** (NSClientV3 използва токен за достъп, *а не* стария API secret – вижте [създаване на токен](https://nightscout.github.io/nightscout/security/#create-a-token)).
- Вашият сайт Nightscout трябва да поддържа **API v3** (Nightscout 15 или по-нов). От **AAPS** 4.0.2 трябва да е Nightscout **15.0.9** или по-нова версия, вижте [Храните се споделят чрез Nightscout](#v4changes-food-sync).
- Websockets са **задължителни** за отдалечен контрол от **AAPSClient** и на двата телефона. From **AAPS** 4.0.2 there is no setting for them, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Data that **NSClient (v1)** wrote to Nightscout is not taken by **Full sync**, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
```

Това засяга само начина, по който приложението комуникира с Nightscout; данните ви в Nightscout не се променят.

---

## Долната навигация: Лечения, Сценарии и Управление

В **AAPS** v3 се придвижвахте в приложението чрез ред с **раздели** (Общ преглед, Действия, Лечения, …), а няколко функции бяха **плъгини**, които включвахте в Config Builder (**Действия**, **Автоматизация**, **Храна**, …).

В **AAPS** v4 разделите вече ги няма, както и отметката с око в Config Builder, която показваше плъгина като раздел. Главният екран е **Общ преглед**, а **долната навигация** ви дава три листа. **Действия, Автоматизация и Храна вече не са плъгини** – в [Конфигурация](../SettingUpAaps/ConfigBuilder.md) (преименуваният Config Builder) няма какво да включвате; функциите им вече са в тези листове.

(v4changes-treatments)=
### Лечения – въвеждане и подаване

Листът **Лечения** е мястото, където записвате или подавате лечение: **Болус калкулатор**, **Инсулин** (ръчен болус), **Въглехидрати**, **Лечение** (инсулин + въглехидрати заедно), **Калибрация**, **CGM** (отваря приложението за CGM, ако е настроено) и вашите **[Бързи действия](../DailyLifeWithAaps/QuickWizards.md)**.

![Долният лист „Лечения“](../images/v4/BehavioralChanges/treatments_sheet.png)

На **часовник с Wear OS** същите лечения се въвеждат от **менюто на AAPS** на часовника (Болус калкулатор / Калкулатор, уд. въгл., Лечение, …):

![Действията за лечение в менюто на AAPS на часовника](../images/v4/BehavioralChanges/treatments_watch.png)

### Сценарии

Вашите готови настройки за различни ситуации – вижте [Сценарии](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Управление – управление и активиране

Листът **Управление** е мястото, където управлявате и активирате всичко останало: **[Профил](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Настройки на инсулина** (вашите конфигурации на инсулина), **[Временна цел](../DailyLifeWithAaps/TempTargets.md)**, готови настройки за **[Бързи действия](../DailyLifeWithAaps/QuickWizards.md)**, **[Сценарии](../DailyLifeWithAaps/Scenes.md)**, **Автоматизация**, **Храна**, **Смяна на мястото**, **Помпа**, **[Оторизирани клиенти](../RemoteFeatures/ClientMasterControl.md)** – плюс действията с помпата, които преди бяха в раздела *Действия* (**Удължен болус**, **Откажи временен базал**, **Смяна/Пълнене**, **Поставяне на сензор**, **Смяна на батерия на помпата**).

![Долният лист „Управление“](../images/v4/BehavioralChanges/manage_sheet.png)

Всички ваши съществуващи правила за автоматизация и записи за храни се запазват; променя се само начинът, по който стигате до тези функции.

(screens-action-tab)=
#### Къде отиде разделът „Действия“?

**AAPS** 3.x имаше раздел „Действия“. В **AAPS** 4 функциите му са на други места:

* **Смяна на профил** и **Процент на профила**: докоснете [името на профила](#aaps-screens-profile--target) на главния екран или **Управление → Профил**. Вижте [Промяна на процента на профила](#ProfileSwitch-change-percentage).
* **Временна цел**: натиснете [целта](#aaps-screens-profile--target) на главния екран или **Управление → Временна цел**.
* **Смяна/Пълнене**, **Поставяне на сензор**, **Проверка на КЗ** и другите записи на портала за лечения: в разгънатия [панел за статус](#aaps-screens-careportal), в **Управление** или като бутони в [QuickLaunch](../DailyLifeWithAaps/QuickLaunch.md).
* **История**, **Статистика** (TDD): в **менюто** (☰).

```{admonition} Profile switch and profile percentage
:class: note
В **AAPS** v3 продължителното натискане на името на профила отваряше диалога за смяна на профил (процент, продължителност, временна цел за физическа активност). В **AAPS** v4 **докоснете** името на профила (или **Управление → Профил**), след това докоснете кръглия бутон **▶** долу вдясно, за да отворите същите настройки. Вижте [Промяна на процента на профила](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## Защитата на настройките вече заключва и екраните за управление

В **AAPS** v3 [Защита на настройките](#Preferences-settings-protection) искаше паролата ви само когато отваряхте настройките. Без нея все още можехте да добавяте или редактирате профили в раздела **Профил** (Local Profile).

В **AAPS** v4 защитата на настройките обхваща и редактирането в екраните за управление: **Профил**, **Настройки на инсулина**, **Временна цел** и **Бързи действия**. Ако настройките ви са заключени, тези екрани се отварят **само за четене**:

- Можете да разглеждате записите и да ги активирате (**▶ Активиране**) или използвате.
- Бутоните **Добави / Редактирай / Клонирай / Изтрий** са **скрити**. Само **✏️ моливът** в горната лента показва, че можете да отключите редактирането.

![Екранът „Профил“ само за четене – долу е само „Активиране“, моливът е в горната лента](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
За да добавите, редактирате, клонирате или изтриете запис, докоснете **✏️ молива** в горната лента и въведете паролата за настройките (или използвайте биометрия). Бутоните се появяват.

Ако не е нужно да защитавате настройките си, можете да изключите защитата на настройките в **Настройки → Защита**.
```

---

(v4changes-active-insulin)=
## Използваният инсулин не може да се редактира

В **AAPS** v3 можехте по всяко време да промените DIA на инсулина, който използвате.

В **AAPS** v4 инсулинът, отбелязан като **АКТИВЕН** в **Управление → Настройки на инсулина**, е посивен: не можете да го редактирате или изтриете.

При надграждане **AAPS** запазва инсулина и DIA, които смените на профил от v3 вече са записали. Ако намери по-стари записи, при които инсулинът е известен, но DIA не е, той използва за тях стандартна стойност за DIA и показва еднократно съобщение, например *По-старите записи нямаха продължителност на действие на инсулина, затова за Lyumjev беше използвано 9,0 часа. Проверете настройките на инсулина – вече мигрираните записи не се обновяват след това.* Проверете настройките на инсулина, когато видите това съобщение.

When you [import settings](#ExportImportSettings-import-from-aaps-3) exported from **AAPS** 3.x, the insulin of that backup is not imported. After the import, check the insulin marked **ACTIVE** in **Manage → Insulin settings**.

```{admonition} What you need to do
:class: important
За да промените DIA или пика, добавете нов инсулин с **+**, настройте го, запазете го и го активирайте (**▶ Активиране**). Вижте [Смяна на използвания инсулин](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## Дистанционното управление с AAPSClient изисква свързване (pairing)

В **AAPS** v3 **AAPSClient** управляваше **AAPS**, като записваше лечения от портала за лечения в Nightscout, и не можеше да подава болус.

В **AAPS** v4 клиентът и главният телефон се **свързват** веднъж и всяка команда е подписана. Главният телефон проверява и потвърждава всяка команда, а клиентът вече може и да подава болус.

- Всеки клиент има **[роля](#client-master-control-roles)**, която ограничава какво може да прави.
- Treatments and changes typed directly into Nightscout (the website, other apps) are no longer applied, see [The main phone only uploads to Nightscout](#v4changes-nightscout-upload-only).
- Всеки клиент получава **[собствен токен за Nightscout](#client-master-control-own-token)** само с правата, които са му нужни.

```{admonition} What you need to do
:class: important
On the main phone, turn on **Allow client control** (it is off by default). Pair each **AAPSClient** with the main phone: see [Master ↔ Client control](#client-master-control). Ако на главния телефон има токен с администраторски права, той показва QR код, който настройва и свързва клиента с едно сканиране. Ако досега сте въвеждали лечения в уебсайта на Nightscout, въвеждайте ги вместо това на свързан клиент.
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
## Храните се споделят чрез Nightscout

{bdg-info}`AAPS 4.0.2+`

До **AAPS** 4.0.1 включително списъкът с храни идваше от Nightscout само с **Пълна синхронизация**, а промяна на храна, направена в **AAPS**, не отиваше в Nightscout.

From **AAPS** 4.0.2:

- Храна, която е добавена или променена в Nightscout, идва в **AAPS** без **Пълна синхронизация**.
- Главният телефон качва своите промени в храните в Nightscout. Това е единственият телефон, който записва храни в Nightscout.
- Свързан **AAPSClient** с роля **Болногледач** или по-висока променя храните чрез главния телефон, както променя и другите записи. Когато клиентът не е свързан, не може да достигне главния телефон или има по-ниска роля, списъкът му с храни е само за четене.
- Храна, която е изтрита в Nightscout (а не в **AAPS**), може да остане на главния телефон. Изтривайте храните в **AAPS**.
- **AAPS** изисква Nightscout **15.0.9** или по-нова версия. При по-стар Nightscout промяна от **AAPS** може да е неуспешна за храна, създадена в редактора на храни на Nightscout, а редакторът на храни продължава да показва храни, които **AAPS** е изтрил. Тогава **AAPS** показва известието *„Nightscout … не се поддържа“*. Синхронизацията продължава.

```{admonition} What you need to do
:class: important
Обновете вашия Nightscout сайт до версия 15.0.9 или по-нова, преди да обновите **AAPS**, вижте [обновяване на вашия сайт](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Дублираните данни за КЗ вече превключват кръга в режим „Спиране на базал при ниска КЗ“

Когато **AAPS** получи една и съща стойност на КЗ два пъти (червен предупредителен знак върху прекия път към източника на КЗ в долната лента), не може надеждно да изчисли тенденцията ви и затова спира да подава корекционен инсулин.

В **AAPS** v3 това ставаше незабележимо във фонов режим: кръгът ви продължаваше да се показва като **Затворен кръг**, въпреки че вече не можеше да коригира.

В **AAPS** v4 промяната е видима. Затвореният кръг се превключва в режим **Спиране на базал при ниска КЗ**, а диалогът на кръга ви казва защо: *„LGS режим поради дублирани данни за КЗ“*. **AAPS** все още може да намалява или спира базала ви, за да ви пази от ниски стойности.

```{admonition} What you need to do
:class: important
Намерете и изтрийте дублираните стойности – вижте [Предупредителен знак за КЗ](#aaps-screens-bg-warning-sign).

След като бъдат изтрити, **AAPS** остава в **Спиране на базал при ниска КЗ**. Той не се връща сам в **Затворен кръг**: натиснете и задръжте иконата на кръга и изберете отново **Затворен кръг**.
```

---

(v4changes-tidepool)=
## Tidepool: данните вече се показват под името на устройство AAPS

В **AAPS** v3 данните, качени в [Tidepool](../SettingUpAaps/Tidepool.md), се показваха в Tidepool под друго име на устройство.

В **AAPS** v4 данните се показват под името на устройство **AAPS**. След актуализацията **AAPS** започва нов набор от данни в Tidepool. По-старите ви данни остават в Tidepool под старото име на устройство.

```{admonition} What you need to do
:class: important
Обикновено не е нужно да правите нищо: новите данни просто се появяват под **AAPS**.

**Не** стартирайте „**Пълна синхронизация**“, докато старите данни все още са в Tidepool: тогава същите данни ще бъдат там два пъти. Ако искате всички данни да са под новото име, първо използвайте бутона „**Изтрий всички данни**“ в [екрана на Tidepool](#tidepool-menu) (той изтрива и старите данни, качени от **AAPS**), след това стартирайте „**Пълна синхронизация**“. Само данните, които все още се пазят в **AAPS** на телефона ви, могат да бъдат качени отново.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
