# Екрани AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## Головний екран

![Головний екран](../images/main/Home_Homescreen.png)

Це перший екран, який ви побачите, коли відкриєте **AAPS**. На ньому є більшість інформації, потрібної вам щодня.

### Розділ A — Верхня панель

* **Меню** (☰) зліва відкриває бічну панель навігації з пунктами **Історія терапії**, **Перегляд історії**, **Статистика**, **Помічник профілю**, **Обслуговування**, **Майстер налаштування**, **Конфігурація** та іншими.
* **Рядок пошуку** знаходить налаштування, діалоги і документацію — просто почніть вводити текст (дивіться [Глобальний пошук](../DailyLifeWithAaps/GlobalSearch.md)).
* Значок **Налаштування** (шестерня) справа відкриває всі [налаштування](../SettingUpAaps/Preferences.md).

The top bar shows when **AAPS** starts, then hides to leave more room for your BG and the graphs:

* **Потягніть вниз** угорі екрана, щоб знову показати її, **проведіть угору**, щоб сховати. Вона залишається, поки відкритий пошук.
* While it is hidden, a small **menu** button (☰) stays on the left of the profile pill, and a small **settings** button (gear) on its right. Tap the menu button to open the menu: the top bar comes back behind the menu, so search is there when you close it.
* Меню відкривається лише кнопкою меню. Рух пальцем від лівого краю екрана не відкриває його, тож ви можете гортати графік назад у часі й випадково не відкрити меню.

On a phone held upright, your BG, the values beside it, the [AAPSClient](../RemoteFeatures/AapsClient.md) status card and the [status lights](#aaps-screens-status-lights) stay at the top of the screen. Під ними прокручуються лише графіки.

In landscape or in a small window (split screen), the top bar also hides by itself after a while. Pull down at the top of a column to show it again.

(aaps-screens-profile--target)=

### Розділ B — Блок статусу

The status block is the top of the main screen:

* The **profile pill** at the top shows the [running mode](#AapsScreens-loop-status) and your [current profile](#aaps-screens-current-profile).
* The **BG circle** shows your latest BG, with the running mode drawn around its left side.
* Beside BG, **IOB** and **COB** are shown as big numbers.
* Under them, smaller chips show what the loop does with [insulin now](#aaps-screens-iob-cob-basal-sens), the [target](#aaps-screens-target) and the [sensitivity](#aaps-screens-iob-cob-basal-sens).

On a narrow screen or with a large system font, IOB, COB and the chips move under the BG circle. The chips always keep their whole text: when they do not fit beside BG, they go to the row under it.

#### Поточна глюкоза крові

Останнє значення глюкози крові з вашого CGM показано у великому колі зліва, разом з різницею від попереднього значення (дельта) і віком значення. When the reading is too old, the BG value is struck through.

The ring around the value shows the trend: it rises to a point in the direction BG is moving. A fast rise or fall (double or triple arrow) is drawn as two lines.

Коли надходить нове значення, тонке сіре кільце всередині кільця ГК росте за годинниковою стрілкою згори, поки **AAPS** виконує розрахунок. Коли кільце повне, IOB, COB і прогнози оновлено за цим значенням.

Колір значення ГК показує його стан відносно заданого [діапазону](#Preferences-range-for-visualization).

* зелений = у діапазоні
* червоний = нижче діапазону
* жовтий = вище діапазону

![Коло ГК у діапазоні, зелене](../images/main/Home_Delta.png) ![Коло ГК вище діапазону, жовте](../images/main/Home_Delta_high.png) ![Коло ГК нижче діапазону, червоне](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### Статус петлі

![Статус петлі](../images/main/main_loop_status.png)

The running mode of the loop is shown in two places:

* **Around the BG circle**: an arrow of dashes runs up the left side of the circle, in the color of the mode. When the loop does not run (suspended, disconnected or disabled), a pause mark replaces the head of the arrow. While **AAPS** calculates after a new reading, a light moves along the arrow.
* **At the start of the profile pill**: in [closed loop](#KeyAapsFeatures-ClosedLoop) the pill shows nothing more than your profile, because the BG circle already shows the loop. In any other mode you see the name of the mode, its remaining time if it has one, and a [scene](../DailyLifeWithAaps/Scenes.md) badge if a scene started it. A suspended loop or a disconnected pump is shown on a colored background.

The colors of the running modes:

1. Green = [closed loop](#KeyAapsFeatures-ClosedLoop), loop running
2. Purple = [low glucose suspend (LGS)](#KeyAapsFeatures-LGS)
3. Blue = [open loop](#KeyAapsFeatures-OpenLoop)
4. Red = loop disabled (not working permanently)
5. Red, with a pause mark = loop suspended (temporarily paused but basal insulin will be given) - remaining time is shown in the pill
6. Grey, with a pause mark = pump disconnected (temporarily no insulin dosage at all) - remaining time is shown in the pill

In closed loop, a small triangle at the lower end of the arrow around the BG circle shows the state of [SMB](#Open-APS-features-super-micro-bolus-smb). It is the same triangle as the SMBs in the graph:

* **filled** triangle: SMB is on and can be given now
* **outlined** triangle: SMB is on in your settings, but something does not allow it now (for example an objective not reached yet, or a pump that cannot give SMBs)
* **no** triangle: SMB is off

Tap the **BG circle**, or the running mode at the start of the pill, to open the Loop dialog. Вміст діалогу залежить від поточного стану:

* Поки петля **працює** (закрита, відкрита або LGS), ви можете змінити робочий режим (Закрита петля, Зупинка базалу при низькому ГК, Відкрита петля або Вимкнути петлю), **призупинити** петлю або **від’єднати** помпу на вибрану тривалість.
* Поки петля **вимкнена**, ви можете знову увімкнути її, вибравши робочий режим, або від’єднати помпу.
* Поки петля **призупинена**, ви можете її **відновити**, від’єднати помпу або вибрати нову тривалість у пункті **Призупинити петлю**, щоб продовжити призупинення.
* Поки помпа **від’єднана**, ви можете **знову під’єднати** помпу або вибрати нову тривалість у пункті **Від’єднати помпу**, щоб продовжити від’єднання.

Коли ви продовжуєте призупинення або від’єднання, нова тривалість **рахується від цього моменту**: вона замінює залишок часу, а не додається до нього. Спочатку відновлювати петлю або під’єднувати помпу не потрібно.

Діалог, коли петля працює в режимі закритої петлі:

![Діалог петлі в режимі закритої петлі](../images/loop/loop_dialog_closed_loop.png)

Діалог, коли петлю призупинено, з кнопкою **Відновити** і тривалостями для продовження призупинення:

![Діалог петлі, коли петлю призупинено](../images/loop/loop_dialog_suspended.png)

Діалог, коли помпу від’єднано, з кнопкою **Знову під’єднати помпу** і тривалостями для продовження від’єднання:

![Діалог петлі, коли помпу від’єднано](../images/loop/loop_dialog_disconnected.png)

Діалог у режимі зупинки базалу при низькому ГК, у відкритій петлі і коли петлю вимкнено відрізняється лише робочими режимами, які він пропонує:

![Діалог петлі в режимі зупинки базалу при низькому ГК](../images/loop/loop_dialog_lgs.png)

![Діалог петлі у відкритій петлі](../images/loop/loop_dialog_open_loop.png)

![Діалог петлі, коли петлю вимкнено](../images/loop/loop_dialog_disabled.png)

Так виглядає головний екран у кожному режимі. Кольорова смуга вгорі графіка змінюється в момент перемикання.

Зупинка базалу при низькому ГК:

![Головний екран у режимі зупинки базалу при низькому ГК](../images/main/main_screen_loop_lgs.png)

Відкрита петля:

![Головний екран у відкритій петлі](../images/main/main_screen_loop_open.png)

Петлю вимкнено:

![Головний екран, коли петлю вимкнено](../images/main/main_screen_loop_disabled.png)

Loop suspended — the remaining time is shown in the pill:

![Головний екран, коли петлю призупинено](../images/main/main_screen_loop_suspended.png)

Pump disconnected — the remaining time is shown in the pill. Кнопки терапії залишаються на панелі швидкого запуску, тож ви все ще можете записати інсулін, введений шприц-ручкою, або вуглеводи:

![Головний екран, коли помпу від’єднано](../images/main/main_screen_pump_disconnected.png)

Після кожного вибору потрібне підтвердження.

```{admonition} Тривога: помпа не прийняла нульовий тимчасовий базал :class: warning Поки помпа від’єднана, **AAPS** тримає на помпі нульовий тимчасовий базал і встановлює його знову, якщо його немає. Якщо це не вдається і через 10 хвилин, **AAPS** подає термінову тривогу: *«Помпа не прийняла нульовий тимчасовий базал. Вона може й далі вводити базальний інсулін. Перевірте помпу.»* Тривога повторюється кожні 15 хвилин, поки нульовий тимчасовий базал не буде встановлено або поки не закінчиться від’єднання. Якщо ви її бачите, перевірте помпу: вона може вводити базальний інсулін, хоча **AAPS** показує її як від’єднану.

    <br />Примітка: доступні режими залежать від вашого прогресу в [Завданнях](../SettingUpAaps/CompletingTheObjectives.md) — Закрита петля і LGS стають доступними, лише коли ви їх виконаєте.
    
    (aaps-screens-bg-warning-sign)=
    #### Попереджувальний знак ГК
    
    Якщо **AAPS** виявляє проблему зі значеннями ГК, які отримує, на нижній панелі головного екрана з’являється ярлик вашого джерела ГК (з його назвою, наприклад **xDrip+ ГК**) з червоним значком попередження. Торкніться його, щоб відкрити [екран джерела ГК](#aaps-screens-bg-source).
    
    ##### Дубльовані дані ГК
    
    Червоний знак попередження означає, що вам потрібно діяти негайно: ви отримуєте **дубльовані дані ГК**, і через це петля не може правильно працювати. **AAPS** не може надійно розрахувати тренд ГК з дубльованих значень, тому припиняє корекції.
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the arrow around the BG circle turns purple and the pill shows **LGS**.
    
      ![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)
    
    Tap the BG circle: the **Constraints** card at the top tells you why: "BgQualityCheck: LGS mode due to doubled values in BG source".
    
      ![Діалог робочого режиму: LGS через подвоєні значення](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} Ваша петля працює в режимі зупинки базалу при низькому ГК
    :class: note
    Петля продовжує працювати, але лише для захисту від гіпо: **AAPS** все ще може знижувати або зупиняти ваш базал, але не дасть жодного коригувального інсуліну, поки ви не розв’яжете цю проблему!
    

Вам потрібно з’ясувати, чому ви отримуєте дубльовані значення ГК:

* Чи увімкнено Dexcom bridge на вашому сайті Nightscout? Вимкніть bridge: відкрийте панель адміністрування вашого Nightscout, змініть змінну "enable" і видаліть з неї частину "bridge". (Для Heroku [подробиці можна знайти тут](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Чи кілька джерел вивантажують ваші значення ГК у Nightscout? **AAPS** завжди вивантажує вашу ГК, тому не вмикайте вивантаження в xDrip або в інших застосунках.
* Чи є у вас послідовники, які отримують ваші значення ГК, але також знову вивантажують їх на ваш сайт Nightscout?

Щоб одразу прибрати попередження і знову дозволити петлі робити корекції, видаліть дубльовані записи на екрані джерела ГК: торкніться ярлика на нижній панелі. Дубльоване значення виділено червоним. Довго натисніть на значення, щоб почати вибір, позначте дублікати і торкніться значка кошика вгорі справа.

![Екран джерела ГК: дублікати вибрано для видалення](../images/main/bg_source_delete_duplicates.png)

Але якщо дублікатів багато, може бути простіше

* [зробити резервну копію налаштувань](../Maintenance/ExportImportSettings.md),
* скинути базу даних у меню обслуговування і
* знову [імпортувати налаштування](../Maintenance/ExportImportSettings.md)

    {admonition} Самі поверніться до закритої петлі
    :class: important
    **AAPS** не повертається до режиму **Закрита петля** сам, коли дублікати видалено. Tap the BG circle on the main screen and select **Closed Loop** again.

##### Пласкі дані ГК

З деякими джерелами ГК (Libre 1, AiDEX, Glutec, Medtronic і джерела, які не повідомляють тип свого сенсора) **AAPS** також перевіряє значення, що не змінюються: якщо ваша ГК змінилася менше ніж на 2 мг/дл (0,1 ммоль/л) за 45 хвилин, дані вважаються неправильними. Тоді ярлик джерела ГК показує червоний значок пласкої лінії, а петля зупиняє будь-який високий тимчасовий базал і не дає коригувального інсуліну, поки значення знову не почнуть змінюватися. Перевірте ваш сенсор і застосунок, який надсилає значення.

##### Нерегулярні дані ГК

Коли значення надходять з нерегулярними інтервалами або деяких бракує, **AAPS** перераховує 5-хвилинні значення з тих, які має. Так буває, наприклад, після заміни сенсора або з сенсорами Libre, час яких зсувається на хвилину-дві кожні кілька годин. Петля продовжує працювати, і вам нічого не потрібно робити. **AAPS** 4 більше не показує для цього жовтий знак попередження.

(aaps-screens-current-profile)=

#### Поточний профіль

The current profile is displayed in the pill at the top, next to the star icon.

Торкніться назви профілю, щоб відкрити [екран профілю](#aaps-screens-profile). Там ви можете переглянути деталі профілю і [перемикатися між різними профілями](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's profile percentage (see [Changing the running scene](#scenes-change-running)).

Щоб **змінити відсоток профілю** (і його тривалість), торкніться назви профілю, а потім торкніться круглої кнопки **▶** (Активувати) внизу справа на екрані профілю. В **AAPS** 3.x цей екран відкривався довгим натисканням на назву профілю; в **AAPS** 4 довге натискання нічого не робить. Крок за кроком: [Зміна відсотка профілю](#ProfileSwitch-change-percentage).

![Профіль з активним перемиканням профілю](../images/main/main_profile_switch.png)

1. Звичайний вигляд при стандартній активації профілю.
2. Profile switch with a specific percentage of 90% and a remaining duration of 9 minutes — the star and the profile name turn yellow while a temporary profile switch is running, and a darker shade grows over the pill as its time passes.
3. Перемикання профілю зі зсувом часу на 1 годину і залишком тривалості 9 хвилин.

(aaps-screens-target)=

#### Ціль

![Залишок тривалості тимчасової цілі](../images/main/main_temp_target.png)

The current target blood glucose level is shown in the target chip, under IOB and COB.

Tap the target chip to open the **[Temporary Target](../DailyLifeWithAaps/TempTargets.md)** screen. While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's target (see [Changing the running scene](#scenes-change-running)).

1. Звичайний вигляд: цільовий діапазон, заданий у вашому профілі.
2. Якщо встановлено тимчасову ціль, чип показує значок використаного шаблону в його кольорі та залишок часу в хвилинах у дужках.

The chips have no colored background. The temp target chip gets a faint track while a temp target runs, and a darker shade grows over it as time passes, like a progress bar.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Показ динамічної зміни цілі

Якщо ви використовуєте [алгоритм SMB](#Config-Builder-aps) і функцію [Autosens](#Open-APS-features-autosens), **AAPS** може динамічно змінювати вашу ціль залежно від чутливості.

Увімкніть один або обидва з цих параметрів у [налаштуваннях OpenAPS SMB](#Preferences-openaps-smb-settings):

* «Чутливість підвищує ціль» і/або
* «Резистентність знижує ціль»

Якщо **AAPS** виявляє резистентність або чутливість, ціль змінюється порівняно з профілем, а показана ціль змінює колір, щоб показати цю зміну.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, базал і чутливість

![IOB, COB, базал і чутливість](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulin on board - amount of active insulin inside your body, shown as a big number beside BG  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * IOB може бути від’ємним, якщо нещодавно були періоди зниженого базалу.
    * Tap IOB to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **COB**: [carbs on board](../DailyLifeWithAaps/CobCalculation.md) - yet unabsorbed carbs you have eaten before, shown as a big number next to IOB 
    * Carbs you entered for a later time are not counted in COB yet. They are shown in the place of the COB name, for example **50 g later**.
    * **slow absorption** under the COB value means that your carbs were absorbed more slowly than **AAPS** expects during more than a quarter of the last hour, so COB may be too high. It is the same rule as the [warning of the bolus calculator](#AapsScreens-wrong-cob-detection).
3. The **insulin now** chip shows what the loop does with insulin now: a small icon, the temporary basal as a percentage of your profile basal (**100%** when the profile basal is running), and the SMB given by the last loop run, for example **0% +0.4 U**. The icon is a small IOB area with an arrow next to it. When the loop adds insulin (more basal, or an SMB), the area rises and the arrow points **up**. When the loop removes insulin (less basal), the area falls and the arrow points **down**. With no change the area is flat and faint, and an equals sign replaces the arrow.
4. The **sensitivity** chip shows the result of [Autosens](#Open-APS-features-autosens) in words: **Resistant +5%** when insulin works weaker than your profile expects (the loop uses more), **Sensitive −10%** when it works stronger (the loop uses less), **Normal** when it is less than 5% away from your profile, and **Off** when Autosens is off or has no result yet. Tap it for the details (second dialog in the picture): the dialog starts with a plain sentence, for example *Insulin works about 5% weaker than your profile expects. The loop uses about 5% more.*, then shows the Autosens value and the profile and effective ISF. With [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) it reminds you that the ISF in use also changes with your BG. Якщо петля працює з іншим значенням, ніж останній результат Autosens (наприклад, тому що тимчасова ціль змінює вашу чутливість), діалог також показує це значення як **Autosens в алгоритмі**.

The IOB dialog, opened by tapping IOB:

![Діалог IOB з болюсним IOB і базальним IOB](../images/main/main_chip_iob.png)

Tap the insulin now chip to see the temporary basal rate that is running, when it started and how long it has been running:

![Діалог тимчасового базалу](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Потрібні вуглеводи

![Carbs required shown above the COB value](../images/main/main_screen_carbs_required.png)

Пропозиції вуглеводів з’являються, коли еталонний алгоритм виявляє, що потрібні вуглеводи. The amount, for example **45 g required**, takes the place of the COB name above the COB value. If you also entered carbs for a later time, the required carbs are shown, because they are what to do now.

Це той випадок, коли алгоритм oref вважає, що не зможе врятувати вас нульовим тимчасовим базалом, і для виправлення вам потрібні вуглеводи.

Сповіщення про вуглеводи значно складніші, ніж сповіщення калькулятора болюса. Ви можете побачити пропозицію вуглеводів, навіть коли калькулятор болюса не показує відсутніх вуглеводів.

Сповіщення про потрібні вуглеводи за бажанням можна надсилати в Nightscout. Тоді буде показано й розіслано оголошення.

(aaps-screens-status-lights)=

### Розділ C — Рядок статусу

![Рядок статусу](../images/main/main_status_row.png)

Рядок статусу дає візуальне попередження про

* Вік канюлі
* Вік інсуліну (скільки днів використовується резервуар) і рівень у резервуарі (одиниці)
* Вік сенсора
* Вік і рівень батареї помпи (%)

Якщо перевищено поріг попередження, значення показуються жовтим.

Якщо перевищено критичний поріг, значення показуються червоним.

Вік завжди показується в короткій формі, незалежно від розміру екрана: *4год* у перший день, *3д4год* пізніше.

Пороги можна змінити через маленький значок **Налаштування**, який видно, коли рядок статусу **розгорнуто** (шеврон справа) — дивіться [Покажчики статусу](#Preferences-status-lights).

У розгорнутій панелі статусу в кінці деяких рядків також є кнопка, щоб записати заміну, яка скидає відповідний вік: **Додати** в рядку **Сенсор** записує встановлення сенсора. Якщо ваша помпа це підтримує, **Підготовка/Заповнення** з’являється в рядках **Канюля** (або **Патч-помпа**) та **Інсулін**, а **Додати** — в рядку **Батарея помпи**.

![Розгорнута панель статусу з кнопкою Підготовка/Заповнення в рядках Канюля та Інсулін і кнопкою Додати в рядках Сенсор та Батарея помпи](../images/main/main_status_row_expanded.png)

Залежно від вашої помпи, у вас можуть бути не всі ці значки.

(screens-sensor-level-battery)=

#### Рівень сенсора (батарея)

Працює для CGM з додатковим передавачем, наприклад MiaoMiao 2. (Технічно сенсор має надсилати інформацію про рівень батареї в xDrip.)

Пороги можна задати в [Покажчиках статусу](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Розділ D — Головний графік

![Головний графік](../images/main/main_graph.png)

Графік показує вашу глюкозу крові (ГК), отриману з вашого монітора глюкози (CGM).

Використовуйте прокручування і масштабування двома пальцями на графіку, щоб змінити видимий проміжок часу.

The green area shows your [range for visualization](#Preferences-range-for-visualization), between the LOW and the HIGH marks. Сітку намальовано блідими точками. A BG value drawn as a ring, not as a filled dot, is an estimate that **AAPS** added to fill a gap between two readings; its color still shows low, in range or high.

Ця інформація також показана на цьому графіку:

* Basal: drawn at the bottom of the graph, under the LOW mark (see [Basals](#aaps-screens-basals) below)
* Ручні болюси: синій трикутник трохи вище кривої ГК, що вказує вниз на значення в цей момент, з кількістю інсуліну
* Записи вуглеводів: помаранчевий трикутник трохи нижче кривої ГК, що вказує вгору на значення, з кількістю вуглеводів. Прийом їжі, введений разом з болюсом, виглядає як одна позначка, розділена значенням ГК.
* Трикутники бувають трьох розмірів (малий, середній, великий) залежно від кількості порівняно з найбільшою за день. Якщо в цей час немає значення ГК (пропуск сенсора), трикутник малюється внизу графіка.
* The amount of a bolus is written above its triangle, and the amount of carbs below its triangle. When markers are too close together, an amount may be left out: press and hold the graph to see it.
* [SMB](#Open-APS-features-super-micro-bolus-smb): маленькі, блідіші сині трикутники, які стоять на нижньому краї графіка вершиною вгору
* Перевірки ГК і калібрування: намальовані на рівні власного виміряного значення, зі значенням і пунктирною лінією до кривої сенсора, тож ви можете їх порівняти
* Ціль, задана в профілі або змінена тимчасовою ціллю: м’яка сіра смуга
* Перемикання профілю: значки зірок угорі графіка

Тонка смужка над графіком ГК показує:

* Статус петлі: світлий колір, коли [робочий режим](#AapsScreens-loop-status) відрізняється від закритої петлі: синій = відкрита петля, фіолетовий = LGS, червоний = петлю вимкнено, жовтий = петлю призупинено, сірий = помпу від’єднано, помаранчевий = суперболюс. Історія цих змін наведена в розділі [Робочий режим](#AapsScreens-running-mode)
* Події, як-от оголошення, тренування або нотатки, у вигляді сірих значків. Значки, які перекривалися б, стають одним значком із кількістю подій. Торкніться значка або кольору, щоб дізнатися, що це.

The dots that show where **AAPS** had to guess the carb absorption (COB failover, see [COB calculation](../DailyLifeWithAaps/CobCalculation.md)) are on the COB line of the COB graph.

Торкніться **перевірки ГК** на графіку, щоб побачити її значення і примітку, якщо ви її написали.

(aaps-screens-graph-press-and-hold)=

#### Перегляд значень у певний момент часу

**Натисніть і утримуйте** графік ГК якусь мить, щоб побачити значення для одного вимірювання. Крапка позначає найближче значення, пунктирна лінія малюється в цей момент часу на всіх графіках, а спливне вікно вгорі графіка показує:

* час і значення ГК
* IOB, COB (лише якщо більше 0 г) і базал у цей момент — значок базалу показує, чи діяв тимчасовий базал, як на головному екрані
* будь-який болюс, SMB або вуглеводи в цей момент, з такими самими трикутниками, як на графіках

Тримайте палець на екрані і ведіть ним вліво або вправо, щоб переходити від одного значення до наступного. На кожному значенні ви відчуваєте легку вібрацію, а графік не прокручується, поки ви це робите. Спливне вікно залишається ще 2 секунди після того, як ви приберете палець.

Так само це працює на [додаткових графіках](#aaps-screens-additional-graphs) під графіком ГК (IOB, COB...): натисніть і утримуйте будь-який з них.

![Натискання і утримання графіка ГК: спливне вікно показує час, ГК, IOB і базал](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Зміни часу

Коли годинник телефона переводиться (при переході на літній/зимовий час або в новому часовому поясі), вертикальна пунктирна лінія позначає цей момент на графіку ГК, з маленькою іконкою годинника внизу. Та сама пунктирна лінія проходить через [додаткові графіки](#aaps-screens-additional-graphs) нижче.

![Позначка зміни часу: пунктирна лінія з іконкою годинника поруч із лінією поточного часу](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Увімкнення додаткової інформації

Натисніть значок **олівця** у верхньому правому куті графіка, щоб відкрити налаштування графіка:

![Налаштування головного графіка](../images/main/main_graph_settings.png)

* **Висота графіка** змінює висоту графіка.
* **ACT** накладає криву активності інсуліну: суцільна жовто-зелена лінія <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (не плутайте з пунктирним жовтим прогнозом UAM)
* **ПРОГН** накладає [лінії прогнозу](#aaps-screens-prediction-lines) (дивіться нижче)

(aaps-screens-prediction-lines)=

#### Лінії прогнозу

Коли **ПРОГН** увімкнено, AAPS малює свої прогнози **пунктирними лініями** праворуч від лінії «зараз». Кожен прогноз має свій колір. Темна тема використовує світліші відтінки тих самих кольорів, а лінія всередині зеленого цільового діапазону може виглядати трохи зеленішою.

| Лінія                        | Світла тема                                                                                                                       | Темна тема                                                                                                                         | Що вона прогнозує                            |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| **IOB** (синя)               | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | лише інсулін                                 |
| **COB** (помаранчева)        | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | активні вуглеводи                            |
| **UAM** (жовта)              | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | неоголошений прийом їжі                      |
| **ZT** (блакитна)            | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | нульовий тимчасовий базал (інсулін зупинено) |
| **aCOB** (блідо-помаранчева) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | лише старіший алгоритм AMA                   |

Коли два прогнози дають однакові значення, їхні крапки накладаються, і ви бачите лише один з кольорів (наприклад, UAM поверх IOB, коли ГК стабільна).

* Лінія **COB** (помаранчева): [активні вуглеводи](CobCalculation.md) (помаранчевий колір використовується в усьому AAPS для COB і вуглеводів)
    
    Ця лінія прогнозу показує, куди піде ваша ГК (а не самі COB!) за поточних налаштувань **Профілю**, якщо відхилення через засвоєння вуглеводів залишаться незмінними. Ця лінія з’являється, лише якщо є відомі COB.

* Лінія **IOB** (синя): активний інсулін (синій колір використовується в усьому AAPS для IOB та інсуліну)
    
    Ця лінія прогнозу показує, що буде лише під дією інсуліну. Наприклад, якщо ви ввели інсулін, а потім не з’їли жодних вуглеводів.

* Лінія **ZT** (блакитна): нульовий тимчасовий базал (прогноз ГК, якби було встановлено тимчасовий базал 0 %)
    
    Ця лінія прогнозу показує, як змінилася б траєкторія ГК, якби помпа зупинила все введення інсуліну (TBR 0 %). Лінія закінчується, коли піднімається вище вашої цілі.
    
    *Ця лінія з’являється, лише коли використовується алгоритм [SMB](#Config-Builder-aps).*

* Лінія **UAM** (жовта): [неоголошений прийом їжі](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Неоголошений прийом їжі означає, що виявлено значне підвищення рівня глюкози через їжу, адреналін або інші впливи. Лінія прогнозу схожа на **помаранчеву лінію COB**, але припускає, що відхилення зменшуватимуться з постійною швидкістю (продовжуючи поточну швидкість зменшення).
    
    *Ця лінія з’являється, лише коли використовується алгоритм [SMB](#Config-Builder-aps), у налаштуваннях OpenAPS SMB увімкнено **Увімкнути UAM**, а ГК зростає більше, ніж можна пояснити лише інсуліном.*

* Лінія **aCOB** (бліда, напівпрозора помаранчева): прискорене засвоєння вуглеводів
    
    Подібно до COB, але з постійною швидкістю засвоєння вуглеводів 10 мг/дл/5хв (0,555 ммоль/л/5хв). Застаріле і має обмежену користь.
    
    *Ця лінія з’являється, лише коли використовується старіший алгоритм [AMA](#Config-Builder-aps).*

Зазвичай ваша реальна крива глюкози опиняється посередині між цими лініями або близько до тієї, чиї припущення найкраще відповідають вашій ситуації.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Як AAPS перетворює прогнози на рішення про дозування

AAPS дозує інсулін не лише за вашою поточною ГК — у кожному циклі петлі (приблизно кожні 5 хвилин) він розглядає всі лінії прогнозу вище разом і визначає найбезпечнішу дію.

Головне правило — **безпека понад усе**: якщо *будь-яка* лінія прогнозу в будь-якому проміжку часу опускається нижче вашого нижнього порогу безпеки, AAPS встановлює нульовий тимчасовий базал (тимчасовий базал 0 %) і не дає більше інсуліну, навіть якщо ваша поточна ГК висока. Лише коли всі лінії прогнозу залишаються вище цього порогу, AAPS розглядає можливість дати більше інсуліну.

Коли давати більше інсуліну безпечно, AAPS дивиться, де за об’єднаними прогнозами ГК зрештою опиниться (**кінцева ГК**), і визначає, скільки корекції потрібно, щоб повернути цю кінцеву ГК до цілі — як підвищений тимчасовий базал або (якщо увімкнено алгоритм oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)) як невеликий негайний болюс. Якщо ГК зараз висока, але вже сама достатньо знижується, AAPS почекає або навіть може знизити базал, замість того щоб додати інсулін, який лише зробив би пізніше гіпо ще глибшим.

Приклади цієї логіки рішень з реальними знімками екрана дивіться в [сценаріях дозування в посібнику для лікарів](#clinicianguide-dosing-scenarios) — вони написані для лікарів, але стосуються будь-якого користувача AAPS.

*Повний технічний опис того, як розраховуються ці прогнози і рішення про дозування, дивіться в [документації OpenAPS про determine-basal](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Базали

The basal is drawn at the bottom of the BG graph, in a paler blue, so that it stays under the LOW mark: the highest basal in view reaches a little more than half of the LOW mark.

**Суцільна синя** лінія показує подачу базалу вашою помпою і відображає фактичне введення з часом. Ділянку під ним злегка зафарбовано.

**Штрихова синя** лінія показує, яким був би базал без тимчасових змін базалу (TBR).

#### Активність

**Тонка жовта** лінія показує активність інсуліну.

Вона базується на очікуваному зниженні ГК від інсуліну у вашому організмі, якби не було інших чинників (наприклад, вуглеводів).

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### Розділ E — Додаткові графіки

Під головним графіком можна увімкнути додаткові графіки. У [простому режимі](#preferences-simple-mode) додаткові графіки задані заздалегідь, і їх не можна змінити. Вимкніть **Простий режим**, якщо хочете самі налаштувати додаткові графіки.

Додаткові графіки рухаються разом з головним графіком: коли ви прокручуєте або масштабуєте графік ГК, вони рухаються разом з ним. Перетягування вбік на додатковому графіку також прокручує всі графіки. Вони не мають власних позначок часу — дивіться час на графіку ГК.

Щоб налаштувати додатковий графік, натисніть значок **олівця** у його верхньому правому куті:

![Додаткові налаштування графіків](../images/main/main_additional_graph_settings.png)

Виберіть чипи, які відповідають даним, що ви хочете бачити на цьому графіку; кнопка **Видалити** видаляє графік.

Нова інсталяція **AAPS** починається без додаткових графіків під графіком ГК, бо графік ГК уже показує базал, болюси, SMB і вуглеводи. Якщо ви користувалися **AAPS** раніше, ваші графіки збережено: IOB (з активністю) і COB і далі показано під графіком ГК після оновлення.

Щоб створити ще один графік, натисніть **Додати графік** під останнім графіком і так само виберіть його чипи:

![Додати графік](../images/main/graph_add.png)

Новий графік додається під іншими — тут другий додатковий графік з **SENS%** і **ВІДХ**:

![Головний екран з другим додатковим графіком](../images/main/main_screen_additional_graph.png)

Більшості користувачів підходить така конфігурація додаткових графіків:

* Графік 1 з IOB, BAS
* Графік 2 з COB, зміною чутливості
* Графік 3 з відхиленнями і BGI.

#### Абсолютний інсулін (ABS)

Активний інсулін, включно з болюсами **і базалом**.

(aaps-screens-iob)=

#### Активний інсулін (IOB)

Показує активний інсулін (= інсулін, що ще діє у вашому організмі). Він включає інсулін з болюсів і тимчасового базалу (**але не включає базал, заданий у вашому профілі**).

Якби протягом часу DIA не було [SMB](#Open-APS-features-super-micro-bolus-smb), болюсів і TBR, це значення дорівнювало б нулю.

SMB показано на [графіку ГК](#aaps-screens-main-graph) маленькими синіми трикутниками біля нижнього краю, трьох розмірів залежно від кількості порівняно з найбільшим SMB за день.

IOB може бути від’ємним, якщо у вас немає залишку болюса і довгий час діє нульовий або низький тимчасовий базал.

Зменшення залежить від ваших [налаштувань DIA і типу інсуліну](#Config-Builder-insulin-dia).

#### Активні вуглеводи (COB)

Показує активні вуглеводи (= вуглеводи у вашому організмі, які ще не засвоїлися).

Зменшення залежить від [відхилень, які виявляє алгоритм](../DailyLifeWithAaps/CobCalculation.md).

Якщо алгоритм виявить, що вуглеводи засвоюються швидше, ніж очікувалося, буде введено інсулін, і IOB зросте (більше чи менше, залежно від ваших налаштувань безпеки).

#### Зміна чутливості (SENS%)

Показує чутливість, яку виявив [Autosens](#Open-APS-features-autosens).

Чутливість — це розрахунок чутливості до інсуліну, яка змінюється через фізичні навантаження, гормони тощо.

Зверніть увагу: щоб визначення чутливості/[Autosens](#Open-APS-features-autosens) автоматично змінювало кількість введеного інсуліну, ви маєте бути на [Завданні 8](#objectives-objective8). Поки ви не досягли цього завдання, лінія на графіку показується лише для інформації.

### Змінна чутливість (VSENS)

Показує чутливість, розраховану [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Заповнюється, лише якщо ви використовуєте цю функцію.

(screen-heart-rate-steps)=

#### Пульс (ЧСС) і кроки

Ці дані можуть бути доступні, якщо ви використовуєте [смарт-годинник Wear](../WearOS/WearOsSmartwatch.md). Увімкніть їх у застосунку **AAPS** Wear і надайте дозвіл на дані про здоров’я.

Кроки показано стовпцями, а пульс — кривою лінією, яка переривається там, де годинник не надсилав даних.

#### Відхилення (ВІДХ)

* **Сірі** стовпчики показують відхилення через вуглеводи.
* **Зелені** стовпчики показують, що ГК вища, ніж очікував алгоритм. Зелені стовпчики використовуються для збільшення резистентності в [Autosens](#Open-APS-features-autosens).
* **Червоні** стовпчики показують, що ГК нижча, ніж очікував алгоритм. Червоні стовпчики використовуються для збільшення чутливості в [Autosens](#Open-APS-features-autosens).
* **Жовті** стовпчики показують відхилення через UAM.
* **Чорні** стовпчики показують малі відхилення, які не враховуються для чутливості

#### Вплив на глюкозу крові (-BGI)

Ця лінія показує, наскільки ГК «мала б» зрости або знизитися лише через активність інсуліну.

![Відхилення і BGI](../images/main/graph_dev_bgi.png)

Цю лінію добре показувати разом зі стовпчиками відхилень. Вони мають спільну шкалу, але вона відрізняється від шкали інших додаткових даних, тому їх варто показувати на окремому графіку, як показано вище. Порівняння лінії BGI і стовпчиків відхилень — ще один спосіб зрозуміти, як змінюється **ГК**. Тут у момент, позначений **1**, стовпчики відхилень значно вище лінії BGI: ГК зростає більше, ніж можна пояснити лише активністю інсуліну (наприклад, після вуглеводів). У момент, позначений **2**, стовпчики відхилень нижче нуля (червоні): ГК нижча, ніж очікував алгоритм.

### Розділ F — Панель швидкого запуску

![Панель швидкого запуску](../images/main/main_quicklaunch_toolbar.png)

Плаваюча панель унизу екрана містить ваші дії **[швидкого запуску](../DailyLifeWithAaps/QuickLaunch.md)**. Маленька **шестерня** відкриває налаштування швидкого запуску, де ви вибираєте, які кнопки показувати (терапія, записи Careportal, дії CGM, екрани панелі **Керувати**, кнопки [Швидкого майстра](../DailyLifeWithAaps/QuickWizards.md), [Сцени](../DailyLifeWithAaps/Scenes.md) тощо).

Типова конфігурація показана вище: **Інсулін**, **Вуглеводи** і **Калькулятор болюса**.

Поки помпа **від’єднана**, кнопки терапії залишаються на панелі, наприклад щоб записати інсулін, введений шприц-ручкою (дивіться [Інсулін](#aaps-screens-buttons-insulin) нижче). Ці самі дії також доступні на [панелі «Терапія»](#aaps-screens-treatments-sheet) нижньої навігації.

(aaps-screens-buttons-insulin)=

#### Інсулін

![Діалог інсуліну](../images/v4/Screens/insulin_dialog.png)

Щоб ввести певну кількість інсуліну без [калькулятора болюса](#aaps-screens-bolus-wizard).

Увімкнувши **Запустити ТЦ «Очікуваний прийом їжі»**, ви можете автоматично запустити вашу [тимчасову ціль «Очікуваний прийом їжі»](#TempTargets-eating-soon-temp-target).

Якщо ви не хочете вводити болюс через помпу, а лише записати кількість інсуліну (наприклад, інсулін, введений шприц-ручкою), увімкніть «**Болюс буде лише записаний (не подається помпою)**». Додатковий рядок **Час**, встановлений на **Зараз**, дає змогу записати ін’єкцію інсуліну, зроблену раніше: змінюйте його кнопками **-** / **+** або торкніться шеврона, щоб ввести хвилини чи вибрати дату і час.

![Рядок «Час», згорнутий](../images/v4/Screens/insulin_dialog_record_only_time.png) ![Рядок «Час», відкритий шевроном](../images/v4/Screens/insulin_dialog_time_open.png)

Ви можете використовувати кнопки **+0.5 / +1.0 / +2.0**, щоб швидко збільшити кількість інсуліну. Значення кроків можна змінити в [налаштуваннях калькулятора болюса](#Preferences-deliver-this-part-of-bolus-wizard-result).

Діалог інсуліну можна використовувати й тоді, коли помпу призупинено або від’єднано, наприклад щоб записати інсулін, введений шприц-ручкою. У цьому випадку «**Болюс буде лише записаний (не подається помпою)**» увімкнено примусово (показано червоним), і з'являються додаткові поля для вибору типу інсуліну та зсуву **Час** для ін'єкції, зробленої в минулому:

![Діалог інсуліну, коли помпу від’єднано](../images/main/insulin_dialog_pump_disconnected.png)

#### Вуглеводи

![Діалог вуглеводів](../images/v4/Screens/carbs_dialog.png)

Щоб записати вуглеводи без болюса.

Деякі [заздалегідь задані тимчасові цілі](#TempTargets-hypo-temp-target) (Гіпо, Очікуваний прийом їжі, Активність) можна запустити прямо перемикачами вгорі.

**Час прийому вуглеводів**: коли ви будете їсти / їли вуглеводи.

**Тривалість**: використовується для [«подовжених вуглеводів»](ExtendedCarbs.md). Цей рядок згорнуто, щоб ви помилково не ввели в нього грами: змінюйте значення кнопками **-** / **+** або торкніться шеврона, щоб відкрити рядок і ввести значення.

Ви можете використовувати кнопки **+5 / +10 / +20**, щоб швидко збільшити кількість вуглеводів.

#### Швидкий майстер

Легко вводьте кількість вуглеводів і задавайте основу розрахунку однією заздалегідь налаштованою кнопкою.

Деталі налаштовуються в [Швидкому майстрі](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Розділ G — Нижня навігація

Нижня панель навігації дає доступ до:

* **Терапія** — панель швидких дій з вашими діями терапії:
    
    ![Панель «Терапія»](../images/v4/Screens/treatments_sheet.png)

* **Scenes** — opens a sheet with the running scene or the [Ongoing scene](#scenes-ongoing) at the top, then your [scenes](../DailyLifeWithAaps/Scenes.md) and the **Automation** rules marked as **User action**. You start them from here; items that cannot start right now are dimmed, with the reason. **Олівець** угорі панелі відкриває **Керувати → Сцени**.

* **Керувати** — центр для всього, чим ви керуєте в **AAPS**: Профіль, Налаштування інсуліну, Тимчасова ціль, Швидкий майстер, Сцени, Автоматизація, Їжа, Чергування місць введення, Помпа та Авторизовані клієнти. Під ними є дії з пристроями і базалом, наприклад Встановлення сенсора і Тимчасовий базал. Деякі пункти з’являються, лише якщо вони стосуються вашої системи — наприклад, Підготовка/Заповнення і заміна батареї залежать від вашої помпи, а Тимчасовий базал, Подовжений болюс і записи Careportal приховано в [простому режимі](#preferences-simple-mode):
    
    ![Панель «Керувати»](../images/v4/Screens/manage_sheet.png)

* **Завдання** — ваш прогрес у [Завданнях](../SettingUpAaps/CompletingTheObjectives.md); значок показує, скільки з них виконано. Цей пункт зникає, коли всі завдання виконано, і його немає в **AAPSClient**.

(aaps-screens-notifications)=

#### Сповіщення

Над нижньою панеллю справа може з’явитися **бульбашка сповіщень**. Вона збирає активні сповіщення **AAPS**; маленьке число показує, скільки їх. Її колір відповідає найважливішому з них: червоний для термінового повідомлення, зелений для простої інформації.

![Головний екран з бульбашкою сповіщень](../images/main/main_screen_notification_bubble.png)

Торкніться бульбашки, щоб відкрити панель **Сповіщення**. Кожне повідомлення показує час, коли воно з’явилося. Натисніть **Закрити** під повідомленням, щоб прибрати його; деякі повідомлення мають замість цього іншу кнопку, яка веде до налаштування, що потребує вашої уваги.

![Панель сповіщень з одним повідомленням і кнопкою «Закрити»](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## Калькулятор болюса

![Калькулятор болюса](../images/v4/Screens/bolus_wizard.png)

Коли ви хочете зробити болюс на їжу, зазвичай ви робите його саме тут.

### Розділ I

Заголовок **Розрахунок** показує розрахований болюс. Якщо активного інсуліну вже більше, ніж розрахований болюс, буде показано лише кількість вуглеводів, які ще потрібні.

Калькулятор болюса можна використовувати за будь-якої поточної **ГК**, також коли вона занадто висока або занадто низька. Якщо **ГК** вища за ціль, до болюса на їжу додається корекція. Якщо **ГК** нижча за ціль, болюс зменшується, і якщо активного інсуліну вже більше, ніж потрібно, калькулятор замість інсуліну показує, скільки вуглеводів ще потрібно.

Ряд значків під заголовком показує, які вхідні дані входять у розрахунок (ГК, тренд, IOB, тимчасова ціль, COB). Натискання на значок вмикає / вимикає цей пункт у розрахунку; значок **(i)** показує детальні числа розрахунку.

#### Комбінації COB та IOB і що вони означають

* З міркувань безпеки вхідні дані IOB не можна вимкнути, коли увімкнено COB, бо інакше є ризик забагато інсуліну, адже **AAPS** не враховує вже введений інсулін.
* Якщо ви вмикаєте COB та IOB, будуть враховані незасвоєні вуглеводи, ще не покриті інсуліном, і весь інсулін, введений як TBR або SMB.
* Якщо ви вмикаєте IOB без COB, **AAPS** враховує вже введений інсулін, але не зіставляє його з вуглеводами, які ще мають засвоїтися. Це призводить до повідомлення про «відсутні вуглеводи».
* Якщо ви робите болюс на **додаткову їжу** невдовзі після болюса на їжу (наприклад, додатковий десерт), може бути корисно **вимкнути всі вхідні дані**. Так додаються лише нові вуглеводи, бо основний прийом їжі не обов’язково вже засвоївся, тож одразу після болюса на їжу IOB не буде точно відповідати COB.
* З міркувань безпеки **тимчасова ціль** входить у розрахунок, лише якщо ви вручну увімкнете її вхідні дані.

(AapsScreens-section-j)=

### Розділ J — Поля введення

У полі **Вуглеводи** ви вводите свою оцінку кількості вуглеводів **у грамах**, на яку хочете зробити болюс; кнопки **+** під ним швидко додають вуглеводи. **AAPS** працює лише з грамами: якщо ви рахуєте в хлібних одиницях або обмінах (*наприклад* обміни "CHO" DAFNE), перед введенням переведіть їх у грами. Дивіться [примітку про хлібні одиниці](#your-aaps-profile-insulin-to-carbs-ratio) на сторінці профілю.

#### Тип вуглеводів: хліб, торт або піца

Під полем **Вуглеводи** кнопки **Хліб**, **Торт** і **Піца** повідомляють **AAPS**, як швидко засвоюється їжа. З кнопками **Торт** і **Піца** болюс покриває зараз лише частину вуглеводів, а решта додається пізніше як eCarbs. Відсотки і час дивіться в розділі [Тип вуглеводів: хліб, торт або піца](#AapsScreens-carbs-type) на сторінці «Подовжені вуглеводи».

Рядок **Корекція** потрібен, якщо ви з якоїсь причини хочете змінити кінцеву дозу.

Завжди відкрите лише поле **Вуглеводи**. Інші рядки (**Корекція**, **Час прийому вуглеводів**, **ГК** і **Використати відсоток**) згорнуті: вони показують своє значення з кнопками **-** / **+**, тож ви можете змінювати його малими кроками. Торкніться шеврона, щоб відкрити рядок і ввести значення, і торкніться його знову, щоб закрити рядок. Так ви не введете помилково грами в поле **Корекція**.

![Згорнуті рядки в калькуляторі болюса](../images/v4/Screens/bolus_wizard_bottom.png)

Торкніться будь-де в рядку **Профіль**, щоб відкрити список ваших профілів, а потім торкніться назви, щоб використати цей профіль для цього розрахунку.

![Список профілів у калькуляторі болюса](../images/v4/Screens/bolus_wizard_profile_list.png)

Поле **Час прийому вуглеводів** призначене для попереднього болюса: так ви повідомляєте системі, що вуглеводи надійдуть із затримкою. У це поле можна ввести від’ємне число, якщо ви робите болюс на вуглеводи, з’їдені раніше.

**Встановити нагадування** (нагадування про їжу): коли введено час прийому вуглеводів у майбутньому, з’являється перемикач «**Встановити нагадування**», щоб у вказаний час вам нагадали з’їсти вуглеводи, які ви ввели в **AAPS**:

![Нагадування для майбутніх вуглеводів](../images/v4/Screens/bolus_wizard_set_alarm.png)

Нагадування починається, коли болюс введено. Поки воно працює, панель **Час їсти** на головному екрані показує зворотний відлік, з кнопками **Зупинити** і **+5 хв**. **+5 хв** переносить кінець очікування на п'ять хвилин пізніше, а панель показує загальний час очікування. Коли час настає, нагадування звучить власним звуком — тихим кухонним таймером. Крім **Вимкнути звук** (екран залишається відкритим) і **Вимкнути звук і закрити**, екран сигналу пропонує **+5 хв**, що запускає нове очікування на п'ять хвилин. Після сигналу панель показує *Час минув* з кнопками **+5 хв** і **Закрити**; **Вимкнути звук і закрити** також прибирає панель. Поки нагадування працює, сповіщення на телефоні показує, коли воно задзвонить, наприклад *Задзвонить о 19:25*, а в заголовку показує, скільки часу залишилося; годинник не показує це сповіщення вдруге. Панель і сигнал також показуються в **AAPSClient** і на [годиннику](#WearOsSmartwatch-wizard-carb-time). Нагадування не створює таймер у застосунку «Годинник» вашого телефона. Якщо Android не дозволяє **AAPS** встановлювати будильники, калькулятор попросить вас дозволити *Будильники й нагадування* для **AAPS** у налаштуваннях Android. Дзвіночок не пропонується для часу вуглеводів у минулому.

![Панель «Час їсти» на головному екрані з кнопками +5 хв і Зупинити](../images/main/main_eat_reminder_bar.png)

![Екран сигналу «Час їсти»: +5 хв, Вимкнути звук, Вимкнути звук і закрити](../images/main/eat_reminder_alarm.png)

Поле **ГК** зазвичай уже заповнене останнім значенням з вашого CGM. Якщо у вас немає працюючого CGM, поле буде порожнім. Коли значення свіже, рядок **ГК** залишається згорнутим. Поле оновлюється з новими значеннями, поки калькулятор відкритий, доки ви самі його не зміните.

Кнопка результату внизу показує запропонований болюс; після її натискання потрібне підтвердження, перш ніж буде введено будь-який інсулін. Поки підтвердження очікує, петля не дає SMB, тож болюс, який ви підтверджуєте, залишається правильним. Якщо в цей момент вводиться SMB, **OK** чекає, доки він завершиться.

Корисно знати:

* Якщо розрахований болюс більший за ваш **[Максимальний болюс](#Preferences-maximum-bolus)**, його зменшують до максимального болюса, а в підтвердженні показується попередження «Застосовано обмеження болюса». [Швидкий майстер](../DailyLifeWithAaps/QuickWizards.md) натомість відхиляється.
* Коли болюс лише записується (наприклад, поки помпа відʼєднана), попередження «**Болюс буде лише записаний (не подається помпою)**» залишається вгорі діалогу, також коли ви прокручуєте.
* Болюс, який ви вводите вручну, має пріоритет над [SMB](#Open-APS-features-super-micro-bolus-smb), який чекає на введення: SMB скасовується, і петля розраховує знову. Якщо SMB вводиться саме зараз, ваш болюс відхиляється з повідомленням «Зараз вводиться SMB. Спробуйте ще раз, коли введення завершиться.» Інсулін не вводиться, а вуглеводи, введені з цим болюсом, не зберігаються: зачекайте трохи і введіть їх знову.

(AapsScreens-wrong-cob-detection)=

#### Неправильне визначення COB

![Повільне засвоєння вуглеводів](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Якщо ви бачите попередження вище після використання калькулятора болюса, **AAPS** виявив, що розраховане значення COB може бути неправильним. Тож якщо ви хочете зробити ще один болюс після попереднього прийому їжі з COB, остерігайтеся передозування!

Докладніше дивіться підказки на [сторінці розрахунку COB](#CobCalculation-detection-of-wrong-cob-values).

Шукаєте вкладку **Дії** з **AAPS** 3.x? Її функції перенесено на головний екран, на панель **Керувати** і на панель швидкого запуску: дивіться [Куди поділася вкладка «Дії»?](#screens-action-tab).

(aaps-screens-careportal)=

## Записи Careportal

Вік і рівні, показані в [рядку статусу](#screens-sensor-level-battery) (сенсор, інсулін, канюля, батарея помпи), базуються на записах Careportal: **Підготовка/Заповнення** (записує заміну місця введення і картриджа з інсуліном), **Встановлення сенсора** і **Заміна батареї помпи**.

Ви можете записати їх з розгорнутої панелі статусу на головному екрані, з панелі **Керувати** або кнопками [швидкого запуску](../DailyLifeWithAaps/QuickLaunch.md).

**Підготовка/Заповнення** записує заміну місця введення помпи і/або заміну картриджа з інсуліном і може ввести кількість для заповнення:

![Діалог «Підготовка/Заповнення»](../images/dialogs/prime_fill.png)

**Встановлення сенсора** і **Заміна батареї помпи** запитують лише час події:

![Діалог «Встановлення сенсора»](../images/dialogs/sensor_insert.png)

![Діалог «Заміна батареї помпи»](../images/dialogs/pump_battery_change.png) Записи тренування, оголошення, питання і примітки відповідають Careportal у Nightscout і є особливими видами приміток.

На панелі **Керувати** прокрутіть униз і натисніть **Careportal**, щоб показати ці записи: **Контроль ГК**, **Примітка**, **Тренування**, **Питання** і **Оголошення**.

![Розділ Careportal на панелі «Керувати»](../images/v4/Screens/manage_sheet_careportal.png)

**Контроль ГК**, **Питання** і **Оголошення** дають змогу ввести значення глюкози (з глюкометра, сенсора або іншого джерела), примітку і час події. У діалогах **Питання** та **Оголошення** рядок глюкози згорнуто, і поруч зі значенням показано тип вимірювача: якщо ви змінюєте значення, тип змінюється з **Сенсор** на **Глюкометр**.

![Питання зі згорнутим рядком глюкози](../images/dialogs/careportal_question.png)

![Діалог «Контроль ГК»](../images/dialogs/careportal_bg_check.png)

**Примітка** і **Тренування** дають змогу ввести тривалість (згорнутий рядок: використовуйте **-** / **+** або торкніться шеврона, щоб ввести її), примітку і час події:

![Діалог «Тренування»](../images/dialogs/careportal_exercise.png)

У всіх цих діалогах (**Підготовка/Заповнення**, **Встановлення сенсора**, **Заміна батареї помпи** і записи Careportal) час події задається тим самим рядком **Час**, що й у [діалозі інсуліну](#aaps-screens-buttons-insulin) і калькуляторі болюса: використовуйте **-** / **+**, щоб зсувати час кроками по 5 хвилин (до одного тижня назад і до 12 годин уперед), або торкніться шеврона, щоб вибрати будь-яку дату і час.

## Чергування місць введення

**Керувати → Чергування місць введення** записує на схемі тіла, де було встановлено кожну канюлю і кожен сенсор, щоб ви могли чергувати місця: дивіться [Чергування місць введення](#Aapsscreens-site-rotation) на сторінці «Помпи і канюлі».

**TDD** (загальна добова доза) і практичне правило співвідношення базал/болюс пояснено разом з [вкладкою «Інсулін» у Статистиці](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Інсулін

![Екран інсуліну](../images/manage/insulin_profile.png)

**Керувати → Налаштування інсуліну** показує ваші конфігурації інсуліну і дає змогу керувати ними. Кожна конфігурація показана на картці з її **часом піку** і **[DIA](#Config-Builder-insulin-dia)**; та, що використовується, позначена **АКТИВНИЙ**. Під карткою ви бачите криву активності. Ви можете змінити назву, пік і DIA будь-якої конфігурації, крім активної: щоб змінити інсулін, який ви використовуєте, [додайте нову конфігурацію і активуйте її](#Config-Builder-insulin-change-active).

Дивіться [Тривалість дії інсуліну](#Config-Builder-insulin-dia), щоб дізнатися більше про те, що це таке і як її задати.

## Статус помпи

![Екран статусу віртуальної помпи](../images/v4/Pumps/virtual_pump_screen.png)

**Керувати → Помпа** (або **Конфігурація → Помпа → Відкрити плагін**) показує статус вашої помпи: останнє з’єднання, базову базальну швидкість, батарею, резервуар...

* Показана інформація залежить від моделі вашої помпи.
* Докладніше дивіться на [сторінці помп](../Getting-Started/CompatiblePumps.md).

## Петля, AMA / SMB

**Конфігурація → Петля → Відкрити плагін** (і **Конфігурація → APS → Відкрити плагін**) показують деталі розрахунків алгоритму і чому **AAPS** діє саме так: останній запуск, отриманий запит і обмеження. Екран **Петля** показує лише обмеження, які справді обмежили введений тимчасовий базал або SMB (і чому закрита петля не дозволена, якщо це так); екран **APS** показує всі обмеження, які входили в розрахунок.

Розрахунки виконуються щоразу, коли система отримує нове значення від CGM.

Докладніше дивіться [розділ APS на сторінці Конфігурації](#Config-Builder-aps).

(aaps-screens-profile)=

## Профіль

![Профіль](../images/screens/Screenshots_Profile.png)

**Керувати → Профіль** (або дотик до назви профілю на головному екрані) відкриває екран профілю: ваші профілі як карусель карток, які можна гортати, з кнопками, щоб додати, редагувати, клонувати, видалити і **активувати** профіль.

Профіль містить інформацію про ваші індивідуальні налаштування діабету. Докладніше дивіться на сторінці **[Профіль](../SettingUpAaps/YourAapsProfile.md)**.

## Автоматизація

![Автоматизація](../images/v4/Screens/automation_overview.png)

**Керувати → Автоматизація** показує ваші правила автоматизації. Дивіться окрему сторінку [тут](../DailyLifeWithAaps/Automations.md).

## NSClient

![NSClient](../images/screens/Screenshots_NSClient.png)

**Конфігурація → Звʼязок → NSClientV3 → Відкрити плагін** показує статус з’єднання з вашим сайтом Nightscout: URL, статус websocket, чергу і журнал синхронізації.

Налаштування можна змінити в [налаштуваннях NSClient](#Preferences-nsclient).

Щодо усунення проблем дивіться цю [сторінку](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Джерело ГК — xDrip, BYODA...

![Екран джерела ГК](../images/screens/Screenshots_BGSource.png)

**Конфігурація → Джерело ГК → Відкрити плагін** показує історію значень CGM і дає змогу видалити значення у разі збою (наприклад, компресійне зниження) або дубльованих значень.

## Історія терапії

Відкрийте **меню** (☰) і виберіть **Історія терапії**, щоб переглянути, перевірити і виправити все, що записав **AAPS**: вуглеводи і болюси, тимчасові базали, тимчасові цілі, перемикання профілю, записи Careportal, зміни режиму петлі і дії користувача. Дивіться [Історія терапії](#aaps-screens-treatments) на сторінці «Перегляд ваших даних».

## Перегляд історії

![Перегляд історії](../images/v4/Screens/history_browser.png)

Відкрийте **меню** (☰) і виберіть **Перегляд історії**.

Дає змогу повернутися назад в історії **AAPS**. Дивіться окрему сторінку [Перегляд ваших даних > Перегляд історії](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Статистика

![Статистика](../images/v4/Screens/statistics.png)

Відкрийте **меню** (☰) і виберіть **Статистика**.

Показує статистику про вашу загальну добову дозу, час у діапазоні, ваш профіль глюкози протягом доби (AGP) і ваш циклічний шаблон інсуліну на чотирьох вкладках. Дивіться окрему сторінку [Перегляд ваших даних > Статистика](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Помічник профілю

Відкрийте **меню** (☰) і виберіть **Помічник профілю**.

![Помічник профілю](../images/screens/profile_helper.png)

Помічник профілю дає змогу порівнювати профілі і створювати початкові профілі для дітей. Дивіться [Ваш профіль AAPS](../SettingUpAaps/YourAapsProfile.md) — розділи [Створення профілю з нуля для дитини](#your-aaps-profile-profile-from-scratch-for-a-kid) і [Порівняння двох профілів](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Віджети головного екрана

**AAPS** має п’ять віджетів, які можна додати на головний екран телефона, щоб бачити дані без відкриття застосунку. Дивіться окрему сторінку [Віджети головного екрана](../DailyLifeWithAaps/Widgets.md).

![Віджети AAPS на головному екрані](../images/widgets/home_widgets_full_circle_small.png)