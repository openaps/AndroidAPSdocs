# Что мы видим на экранах AAPS

```{contents}
:backlinks: entry
:depth: 2
```

(the-homescreen)= (AapsScreens-the-homescreen)=

## Главный экран

![Главный экран](../images/main/Home_Homescreen.png)

Это первый экран, который виден при открытии приложения **AAPS**. Он отображает почти всю информацию, требующуюся повседневно.

### Раздел A - Верхняя панель

* **Меню** (☰) слева открывает боковую панель навигации с пунктами **История терапии**, **Просмотр журнала**, **Статистика**, **Помощник профиля**, **Обслуживание**, **Мастер установки**, **Конфигурация** и другими.
* **Строка поиска** находит настройки, диалоги и документацию — просто начните вводить текст (см. [Глобальный поиск](../DailyLifeWithAaps/GlobalSearch.md)).
* Значок **Настройки** (шестеренка) справа открывает все [настройки](../SettingUpAaps/Preferences.md).

The top bar shows when **AAPS** starts, then hides to leave more room for your BG and the graphs:

* **Потяните вниз** в верхней части экрана, чтобы снова показать ее, и **сдвиньте вверх**, чтобы скрыть. Она остается на экране, пока открыт поиск.
* While it is hidden, a small **menu** button (☰) stays on the left of the profile pill, and a small **settings** button (gear) on its right. Tap the menu button to open the menu: the top bar comes back behind the menu, so search is there when you close it.
* Меню открывается только кнопкой меню. Смахивание от левого края экрана его не открывает, поэтому можно сдвигать график назад во времени и не открыть меню по ошибке.

On a phone held upright, your BG, the values beside it, the [AAPSClient](../RemoteFeatures/AapsClient.md) status card and the [status lights](#aaps-screens-status-lights) stay at the top of the screen. Под ними прокручиваются только графики.

In landscape or in a small window (split screen), the top bar also hides by itself after a while. Pull down at the top of a column to show it again.

(aaps-screens-profile--target)=

### Раздел B - Блок состояния

The status block is the top of the main screen:

* The **profile pill** at the top shows the [running mode](#AapsScreens-loop-status) and your [current profile](#aaps-screens-current-profile).
* The **BG circle** shows your latest BG, with the running mode drawn around its left side.
* Beside BG, **IOB** and **COB** are shown as big numbers.
* Under them, smaller chips show what the loop does with [insulin now](#aaps-screens-iob-cob-basal-sens), the [target](#aaps-screens-target) and the [sensitivity](#aaps-screens-iob-cob-basal-sens).

On a narrow screen or with a large system font, IOB, COB and the chips move under the BG circle. The chips always keep their whole text: when they do not fit beside BG, they go to the row under it.

#### Текущий уровень глюкозы крови

Последнее значение ГК с вашего CGM показано в большом круге слева, вместе с разницей с предыдущим значением (дельта) и возрастом этого значения. When the reading is too old, the BG value is struck through.

The ring around the value shows the trend: it rises to a point in the direction BG is moving. A fast rise or fall (double or triple arrow) is drawn as two lines.

Когда приходит новое показание, тонкое серое кольцо внутри кольца ГК растет по часовой стрелке от верхней точки, пока **AAPS** выполняет расчет. Когда оно замкнулось, IOB, COB и прогнозы рассчитаны с учетом этого показания.

Цвет значения ГК показывает его положение относительно заданного [диапазона](#Preferences-range-for-visualization).

* зеленый = в заданном диапазоне
* красный = ниже заданного диапазона
* желтый = выше заданного диапазона

![Круг ГК в диапазоне, зеленый](../images/main/Home_Delta.png) ![Круг ГК выше диапазона, желтый](../images/main/Home_Delta_high.png) ![Круг ГК ниже диапазона, красный](../images/main/Home_Delta_low.png)

(loop-status)= (AapsScreens-loop-status)=

#### Статус контура

![Статус контура](../images/main/main_loop_status.png)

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

Tap the **BG circle**, or the running mode at the start of the pill, to open the Loop dialog. Содержимое окна зависит от текущего состояния:

* Пока цикл **работает** (замкнутый, открытый или LGS), вы можете сменить режим работы (Замкнутый цикл, Приостановка помпы на низкой ГК, Открытый цикл или Деактивировать цикл), **приостановить** цикл или **отключить** помпу на выбранное время.
* Пока цикл **деактивирован**, вы можете снова включить его, выбрав режим работы, или отключить помпу.
* Пока цикл **приостановлен**, вы можете **возобновить** его, отключить помпу или выбрать новое время в разделе **Приостановить цикл**, чтобы продлить приостановку.
* Пока помпа **отключена**, вы можете **подключить** помпу снова или выбрать новое время в разделе **Отключить помпу**, чтобы продлить отключение.

Когда вы продлеваете приостановку или отключение, новое время **отсчитывается с текущего момента**: оно заменяет оставшееся время, а не добавляется к нему. Сначала возобновлять цикл или подключать помпу не нужно.

Окно, когда цикл работает в режиме замкнутого цикла:

![Окно цикла в режиме замкнутого цикла](../images/loop/loop_dialog_closed_loop.png)

Окно, когда цикл приостановлен, с кнопкой **Возобновить** и вариантами времени для продления приостановки:

![Окно цикла, когда цикл приостановлен](../images/loop/loop_dialog_suspended.png)

Окно, когда помпа отключена, с кнопкой **Возобновить соединение с помпой** и вариантами времени для продления отключения:

![Окно цикла, когда помпа отключена](../images/loop/loop_dialog_disconnected.png)

Окно в режимах приостановки на низкой ГК, открытого цикла и при деактивированном цикле отличается только предлагаемыми режимами работы:

![Окно цикла в режиме приостановки на низкой ГК](../images/loop/loop_dialog_lgs.png)

![Окно цикла в режиме открытого цикла](../images/loop/loop_dialog_open_loop.png)

![Окно цикла, когда цикл деактивирован](../images/loop/loop_dialog_disabled.png)

Так выглядит главный экран в каждом режиме. Цветная полоса вверху графика меняется в момент переключения.

Приостановка помпы на низкой ГК:

![Главный экран в режиме приостановки на низкой ГК](../images/main/main_screen_loop_lgs.png)

Открытый цикл:

![Главный экран в режиме открытого цикла](../images/main/main_screen_loop_open.png)

Цикл выключен:

![Главный экран, когда цикл деактивирован](../images/main/main_screen_loop_disabled.png)

Loop suspended — the remaining time is shown in the pill:

![Главный экран, когда цикл приостановлен](../images/main/main_screen_loop_suspended.png)

Pump disconnected — the remaining time is shown in the pill. Кнопки терапии остаются на панели быстрого запуска, поэтому вы по-прежнему можете записать инсулин, введенный шприц-ручкой, или углеводы:

![Главный экран, когда помпа отключена](../images/main/main_screen_pump_disconnected.png)

После каждого выбора нужно подтверждение.

```{admonition} Тревога: помпа не приняла нулевой временный базал :class: warning Пока помпа отключена, **AAPS** поддерживает на помпе нулевой временный базал и снова устанавливает его, если он отсутствует. Если через 10 минут это все еще не удается, **AAPS** подает срочный сигнал тревоги: *«Помпа не приняла нулевой временный базал. Она может продолжать подавать базальный инсулин. Проверьте помпу.»* Сигнал повторяется каждые 15 минут, пока нулевой временный базал не будет установлен или пока не закончится отключение. Если вы видите этот сигнал, проверьте помпу: она может подавать базальный инсулин, хотя **AAPS** показывает ее как отключенную.

    <br />Примечание: доступные режимы зависят от вашего прогресса в [Целях](../SettingUpAaps/CompletingTheObjectives.md) — замкнутый цикл и LGS становятся доступны только по мере их прохождения.
    
    (aaps-screens-bg-warning-sign)=
    #### Предупреждающий знак ГК
    
    Если **AAPS** обнаруживает проблему с полученными значениями ГК, в нижней панели главного экрана появляется ярлык вашего источника ГК (с его названием, например **xDrip+ BG**) с красным значком предупреждения. Нажмите на него, чтобы открыть [экран источника ГК](#aaps-screens-bg-source).
    
    ##### Дублированные данные ГК
    
    Красный предупреждающий знак требует от вас немедленных действий: вы получаете **дублированные данные ГК**, из-за которых цикл не может работать правильно. **AAPS** не может надежно рассчитать тренд ГК по дублированным значениям, поэтому прекращает коррекцию.
    
    If your loop was closed, **AAPS** switches it to [Low Glucose Suspend (LGS)](#KeyAapsFeatures-LGS) mode: the arrow around the BG circle turns purple and the pill shows **LGS**.
    
      ![Duplicate BG data: LGS loop icon and the BG source shortcut with a red warning badge](../images/bg_warn_red.png)
    
    Tap the BG circle: the **Constraints** card at the top tells you why: "BgQualityCheck: LGS mode due to doubled values in BG source".
    
      ![Окно режима работы: LGS из-за повторяющихся значений](../images/main/bg_doubled_constraint.png)
    
    ```{admonition} Ваш цикл работает в режиме приостановки на низкой ГК
    :class: note
    Цикл продолжает работать, но только для защиты от гипогликемии: **AAPS** может снижать или останавливать базал, но не даст инсулин на коррекцию, пока вы не решите эту проблему!
    

Следует выяснить, почему дублируются данные ГК:

* Активирован ли мост Dexcom на сайте NS? Отключите мост, перейдя в панель управления сайта NS, отредактируйте переменную «enable» и удалите оттуда "bridge". (Для Heroku [подробности можно найти здесь](https://nightscout.github.io/troubleshoot/troubleshoot/#heroku).)
* Данные о ГК поступают в Nightscout (NS) из нескольких источников? **AAPS** всегда загружает вашу ГК, поэтому не включайте загрузку в xDrip или в других приложениях.
* Есть ли у вас фолловеры, которые получают ваши данные ГК, но также снова загружают их на ваш сайт Nightscout?

Чтобы сразу убрать предупреждение и снова включить коррекцию цикла, удалите дубликаты на экране источника ГК: нажмите на ярлык в нижней панели. Дублированное значение выделено красным. Долго нажмите на значение, чтобы начать выбор, отметьте дубликаты и нажмите значок корзины вверху справа.

![Экран источника ГК: дубликаты выбраны для удаления](../images/main/bg_source_delete_duplicates.png)

Однако если задублированных данных много, проще сделать следующее

* [сохраните настройки](../Maintenance/ExportImportSettings.md),
* сбросьте базу данных в меню обслуживания и
* [импортируйте настройки](../Maintenance/ExportImportSettings.md) заново

    {admonition} Вернитесь в замкнутый цикл сами
    :class: important
    **AAPS** не возвращается в режим **Замкнутый цикл** сам, когда дубликаты удалены. Tap the BG circle on the main screen and select **Closed Loop** again.

##### Неизменные данные ГК

С некоторыми источниками ГК (Libre 1, AiDEX, Glutec, Medtronic и источники, которые не сообщают тип сенсора) **AAPS** также проверяет значения, которые не меняются: если ваша ГК изменилась меньше чем на 2 мг/дл (0,1 ммоль/л) за 45 минут, данные считаются неверными. Тогда на ярлыке источника ГК появляется красный значок ровного тренда, а цикл останавливает любой высокий временный базал и не дает инсулин на коррекцию, пока значения снова не начнут меняться. Проверьте сенсор и приложение, которое отправляет значения.

##### Нерегулярные данные ГК

Когда значения приходят через неравные промежутки или некоторые из них пропущены, **AAPS** заново рассчитывает 5-минутные значения из тех, что есть. Это бывает, например, после замены сенсора или с сенсорами Libre, у которых время сдвигается на минуту-две каждые несколько часов. Цикл продолжает работать, и вам ничего не нужно делать. **AAPS** 4 больше не показывает для этого желтый предупреждающий знак.

(aaps-screens-current-profile)=

#### Текущий профиль

The current profile is displayed in the pill at the top, next to the star icon.

Нажмите на название профиля, чтобы открыть [экран профиля](#aaps-screens-profile), где можно посмотреть данные профиля и [переключаться между профилями](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md). While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's profile percentage (see [Changing the running scene](#scenes-change-running)).

Чтобы **изменить процент профиля** (и его длительность), нажмите на название профиля, затем нажмите круглую кнопку **▶** (Активировать) внизу справа на экране профиля. В **AAPS** 3.x этот экран открывался долгим нажатием на название профиля; в **AAPS** 4 долгое нажатие ничего не делает. Пошагово: [Изменить процент профиля](#ProfileSwitch-change-percentage).

![Профиль с активным переключением профиля](../images/main/main_profile_switch.png)

1. Обычный вид с активацией стандартного профиля.
2. Profile switch with a specific percentage of 90% and a remaining duration of 9 minutes — the star and the profile name turn yellow while a temporary profile switch is running, and a darker shade grows over the pill as its time passes.
3. Переключение профиля со сдвигом по времени на 1 час и оставшимся временем 9 минут.

(aaps-screens-target)=

#### Целевое значение ГК (Цель)

![Оставшаяся продолжительность временной цели](../images/main/main_temp_target.png)

The current target blood glucose level is shown in the target chip, under IOB and COB.

Tap the target chip to open the **[Temporary Target](../DailyLifeWithAaps/TempTargets.md)** screen. While a [scene](../DailyLifeWithAaps/Scenes.md) runs, the tap opens the **Scenes** sheet instead, where you change the scene's target (see [Changing the running scene](#scenes-change-running)).

1. Обычный вид: целевой диапазон, заданный в вашем профиле.
2. Если задана временная цель, чип показывает значок использованной предустановки в ее цвете и оставшееся время в минутах в скобках.

The chips have no colored background. The temp target chip gets a faint track while a temp target runs, and a darker shade grows over it as time passes, like a progress bar.

(AapsScreens-visualization-of-dynamic-target-adjustment)=

#### Визуализация динамического изменения цели

При использовании алгоритма [микроболюсов SMB](#Config-Builder-aps) и [Autosens](#Open-APS-features-autosens) **AAPS** может динамически настроить цель на основе чувствительности.

Включите один или оба следующих параметра в [настройках OpenAPS SMB](#Preferences-openaps-smb-settings):

* "Чувствительность повышает цель" и/или
* "Резистентность понижает цель"

Если **AAPS** обнаруживает резистентность или чувствительность, цель будет отличаться от заданной в профиле, а показанная цель меняет цвет, чтобы показать это изменение.

(aaps-screens-iob-cob-basal-sens)=

#### IOB, COB, базал и чувствительность

![IOB, COB, базал и чувствительность](../images/main/main_iob_cob_basal_sensitivity.png)

1. **IOB**: insulin on board - amount of active insulin inside your body, shown as a big number beside BG  
    The insulin on board figure would be zero if just your standard basal was running and there was no insulin remaining from previous boluses. 
    * IOB может быть отрицательным если был период с пониженным относительно текущего профиля базалом.
    * Tap IOB to see the split of bolus and basal insulin (first dialog in the picture — here with a negative IOB after a period of reduced basal)
2. **COB**: [carbs on board](../DailyLifeWithAaps/CobCalculation.md) - yet unabsorbed carbs you have eaten before, shown as a big number next to IOB 
    * Carbs you entered for a later time are not counted in COB yet. They are shown in the place of the COB name, for example **50 g later**.
    * **slow absorption** under the COB value means that your carbs were absorbed more slowly than **AAPS** expects during more than a quarter of the last hour, so COB may be too high. It is the same rule as the [warning of the bolus calculator](#AapsScreens-wrong-cob-detection).
3. The **insulin now** chip shows what the loop does with insulin now: a small icon, the temporary basal as a percentage of your profile basal (**100%** when the profile basal is running), and the SMB given by the last loop run, for example **0% +0.4 U**. The icon is a small IOB area with an arrow next to it. When the loop adds insulin (more basal, or an SMB), the area rises and the arrow points **up**. When the loop removes insulin (less basal), the area falls and the arrow points **down**. With no change the area is flat and faint, and an equals sign replaces the arrow.
4. The **sensitivity** chip shows the result of [Autosens](#Open-APS-features-autosens) in words: **Resistant +5%** when insulin works weaker than your profile expects (the loop uses more), **Sensitive −10%** when it works stronger (the loop uses less), **Normal** when it is less than 5% away from your profile, and **Off** when Autosens is off or has no result yet. Tap it for the details (second dialog in the picture): the dialog starts with a plain sentence, for example *Insulin works about 5% weaker than your profile expects. The loop uses about 5% more.*, then shows the Autosens value and the profile and effective ISF. With [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) it reminds you that the ISF in use also changes with your BG. Если цикл работает с другим значением, чем последний результат Autosens (например, потому что временная цель меняет вашу чувствительность), окно также показывает это значение как **Autosens в алгоритме**.

The IOB dialog, opened by tapping IOB:

![Окно IOB с болюсным IOB и базальным IOB](../images/main/main_chip_iob.png)

Tap the insulin now chip to see the temporary basal rate that is running, when it started and how long it has been running:

![Окно временного базала](../images/main/main_chip_temp_basal.png)

(aaps-screens-carbs-required)=

#### Требуются углеводы

![Carbs required shown above the COB value](../images/main/main_screen_carbs_required.png)

Требование углеводов появляется, когда расчеты определяют их недостаток. The amount, for example **45 g required**, takes the place of the COB name above the COB value. If you also entered carbs for a later time, the required carbs are shown, because they are what to do now.

Это происходит, когда алгоритм Oref решает, что не сможет помочь простым отключением подачи инсулина и во избежание гипогликемии необходимы углеводы.

Уведомления об углеводах значительно сложнее, чем уведомления калькулятора болюса. Вы можете увидеть предложение углеводов, даже если калькулятор болюса не показывает недостающих углеводов.

При желании уведомления о нужных углеводах можно отправлять в Nightscout. В этом случае будет показано и разослано оповещение.

(aaps-screens-status-lights)=

### Раздел C - Строка состояния

![Строка состояния](../images/main/main_status_row.png)

Строка состояния показывает визуальное предупреждение для

* сколько времени прошло с момента установки канюли
* Возраст инсулина (сколько дней используется резервуар) и уровень в резервуаре (единицы)
* сколько времени отработал сенсор
* Возраст и уровень заряда батареи помпы (%)

Если превышено пороговое значение, данные показываются желтым цветом.

Если превышено критическое пороговое значение, значения будут показаны красным цветом.

Возраст всегда показывается в краткой форме, независимо от размера экрана: *4ч* в первый день, *3д4ч* позже.

Пороги можно изменить с помощью маленького значка **Настройки**, который виден, когда строка состояния **развернута** (шеврон справа) — см. [Индикаторы состояния](#Preferences-status-lights).

В развернутой панели состояния в конце некоторых строк также есть кнопка для записи замены, которая сбрасывает соответствующий возраст: **Добавить** в строке **Сенсор** записывает установку сенсора. Если ваша помпа это поддерживает, **Прайм/заполнение** появляется в строках **Катетер помпы** (или **Патч-помпа**) и **Инсулин**, а **Добавить** — в строке **Батарея помпы**.

![Развернутая панель состояния: Прайм/заполнение в строках «Катетер помпы» и «Инсулин», Добавить в строках «Сенсор» и «Батарея помпы»](../images/main/main_status_row_expanded.png)

В зависимости от помпы у вас могут отсутствовать некоторые пиктограммы.

(screens-sensor-level-battery)=

#### Уровень заряда сенсора (батарея)

Работает в мониторинге с дополнительным передатчиком, например MiaoMiao 2. (Технически сенсор должен передавать в xDrip информацию об уровне заряда батареи.)

Пороги можно задать в разделе [Индикаторы состояния](#Preferences-status-lights).

(aaps-screens-main-graph)=

### Раздел D - Главный график

![Главный график](../images/main/main_graph.png)

График показывает уровень глюкозы в крови (ГК) считываемый с мониторинга глюкозы (CGM).

Прокручивайте график и меняйте масштаб двумя пальцами, чтобы изменить видимый период времени.

The green area shows your [range for visualization](#Preferences-range-for-visualization), between the LOW and the HIGH marks. Сетка нарисована бледными точками. A BG value drawn as a ring, not as a filled dot, is an estimate that **AAPS** added to fill a gap between two readings; its color still shows low, in range or high.

На этом графике также отображается:

* Basal: drawn at the bottom of the graph, under the LOW mark (see [Basals](#aaps-screens-basals) below)
* Ручные болюсы: синий треугольник прямо над кривой ГК, направленный вниз на значение в этот момент, с количеством инсулина
* Записи углеводов: оранжевый треугольник прямо под кривой ГК, направленный вверх на значение, с количеством углеводов. Прием пищи, введенный вместе с болюсом, выглядит как один маркер, разделенный значением ГК.
* Треугольники бывают трех размеров (маленький, средний, большой) в зависимости от количества по сравнению с самым большим за день. Если в это время нет значения ГК (пропуск сенсора), треугольник рисуется внизу графика.
* The amount of a bolus is written above its triangle, and the amount of carbs below its triangle. When markers are too close together, an amount may be left out: press and hold the graph to see it.
* [SMB](#Open-APS-features-super-micro-bolus-smb): маленькие бледно-синие треугольники, которые стоят на нижнем крае графика и направлены вверх
* Проверки ГК и калибровки: рисуются на уровне своего измеренного значения, со значением и пунктирной линией до кривой сенсора, чтобы их можно было сравнить
* Цель, заданная в профиле или измененная временной целью: мягкая серая полоса
* Переключения профиля: значки звезды вверху графика

Тонкая полоска над графиком ГК показывает:

* Статус цикла: светлый цвет, когда [режим работы](#AapsScreens-loop-status) — любой, кроме замкнутого цикла: синий = открытый цикл, фиолетовый = LGS, красный = цикл выключен, желтый = цикл приостановлен, серый = помпа отключена, оранжевый = суперболюс. История этих изменений показана в разделе [Режим работы](#AapsScreens-running-mode)
* События, например оповещения, нагрузку или заметки, в виде серых значков. Значки, которые наложились бы друг на друга, становятся одним значком с числом событий. Нажмите значок или цвет, чтобы увидеть, что это.

The dots that show where **AAPS** had to guess the carb absorption (COB failover, see [COB calculation](../DailyLifeWithAaps/CobCalculation.md)) are on the COB line of the COB graph.

Нажмите на **Проверку ГК** на графике, чтобы увидеть ее значение и примечание, если вы его написали.

(aaps-screens-graph-press-and-hold)=

#### Значения в выбранный момент

**Нажмите и удерживайте** график ГК, чтобы увидеть значения в одной точке. Точка отмечает ближайшее значение, пунктирная линия проходит в это время через все графики, а всплывающее окно вверху графика показывает:

* время и значение ГК
* IOB, COB (только если больше 0 г) и базальную скорость в это время — значок базала показывает, работала ли временная базальная скорость, как на главном экране
* болюсы, SMB или углеводы в это время, с теми же треугольниками, что и на графиках

Не отпуская палец, ведите его влево или вправо, чтобы переходить от одного значения к другому. На каждом значении вы чувствуете легкую вибрацию, и график при этом не прокручивается. Всплывающее окно остается на экране 2 секунды после того, как вы уберете палец.

Так же это работает на [дополнительных графиках](#aaps-screens-additional-graphs) под графиком ГК (IOB, COB...): нажмите и удерживайте любой из них.

![Нажатие и удержание графика ГК: всплывающее окно показывает время, ГК, IOB и базал](../images/main/graph_press_and_hold.png)

(aaps-screens-graph-clock-change)=

#### Перевод часов

Когда часы телефона переводятся, при переходе на летнее/зимнее время или в новом часовом поясе, этот момент на графике ГК отмечается вертикальной пунктирной линией с маленьким значком часов внизу. Та же пунктирная линия проходит через [дополнительные графики](#aaps-screens-additional-graphs) ниже.

![Метка перевода часов: пунктирная линия со значком часов рядом с линией «сейчас»](../images/main/graph_clock_change.png)

(AapsScreens-activate-optional-information)=

#### Активация дополнительной информации

Нажмите значок **карандаша** в правом верхнем углу графика, чтобы открыть настройки графика:

![Настройка главного графика](../images/main/main_graph_settings.png)

* **Высота графика** задает высоту, с которой рисуется график.
* **АКТ** накладывает кривую активности инсулина: сплошная желто-зеленая линия <span style="background:#141218;color:#D3F166;padding:0 0.3em;border:1px solid #141218;border-radius:4px">━━━━</span> (не путать с пунктирной желтой линией прогноза UAM)
* **ПРОГН** накладывает [линии прогнозирования](#aaps-screens-prediction-lines) (см. ниже)

(aaps-screens-prediction-lines)=

#### Линии прогнозирования

Когда **ПРОГН** включен, AAPS рисует свои прогнозы **пунктирными линиями** справа от линии «сейчас». У каждого прогноза свой цвет. В темной теме используются более светлые оттенки тех же цветов, а линия внутри зеленого целевого диапазона может выглядеть немного более зеленой.

| Линия                       | Светлая тема                                                                                                                      | Тёмная тема                                                                                                                        | Что прогнозирует                             |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| **IOB** (синий)             | <span style="background:#FFFFFF;color:#1E88E5;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#64B5F6;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | только инсулин                               |
| **COB** (оранжевый)         | <span style="background:#FFFFFF;color:#FB8C00;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#FFB74D;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | активные углеводы                            |
| **UAM** (желтый)            | <span style="background:#FFFFFF;color:#C9BD60;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#E6D39A;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | непредвиденный прием пищи                    |
| **ZT** (голубой)            | <span style="background:#FFFFFF;color:#00D2D2;padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span>             | <span style="background:#141218;color:#4DD4D4;padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span>              | нулевой временный базал (инсулин остановлен) |
| **aCOB** (бледно-оранжевый) | <span style="background:#FFFFFF;color:rgba(251,140,0,0.5);padding:0 0.3em;border:1px solid #CCCCCC;border-radius:4px">●●●●</span> | <span style="background:#141218;color:rgba(255,183,77,0.5);padding:0 0.3em;border:1px solid #141218;border-radius:4px">●●●●</span> | только старый алгоритм AMA                   |

Когда два прогноза дают одинаковые значения, их точки накладываются, и вы видите только один из цветов (например, UAM поверх IOB, когда ГК стабильна).

* Линия **COB** (оранжевая): [активные углеводы](CobCalculation.md) (оранжевый цвет используется во всем AAPS для COB и углеводов)
    
    Эта линия прогнозирования показывает, где будет ГК (а не сами активные углеводы COB) на основе текущих настроек **Профиля** с учетом того, что отклонения из-за усвоения углеводов останутся постоянными. Эта линия появляется только при известном наличии активных углеводов COB.

* Линия **IOB** (синяя): активный инсулин (синий цвет используется во всем AAPS для IOB и инсулина)
    
    Эта линия прогнозирования показывает, что будет происходить только под воздействием инсулина. Например, если ввести инсулин, а потом не есть никаких углеводов.

* Линия **ZT** (голубая): нулевой временный базал (прогноз ГК, если бы была установлена временная базальная скорость 0%)
    
    Эта линия прогнозирования показывает, как изменится траектория ГК, если помпа прекратит введение инсулина (0% временной базальной скорости TBR). Линия заканчивается, как только поднимается выше вашей цели.
    
    *Эта линия появляется только при использовании алгоритма [SMB](#Config-Builder-aps).*

* Линия **UAM** (желтая): [непредвиденный прием пищи](#SensitivityDetectionAndCob-sensitivity-oref1)
    
    Незапланированный прием пищи - обнаружение значительного повышения уровня глюкозы, как следствие приема пищи, выброса адреналина или других факторов. Линия прогнозирования аналогична **оранжевой линии активных углеводов COB**, но предполагает, что отклонения будут понижаться с постоянной скоростью (за счет продления текущей скорости понижения).
    
    *Эта линия появляется, только если используется алгоритм [SMB](#Config-Builder-aps), в настройках OpenAPS SMB включен параметр **Включить UAM** и ГК растет сильнее, чем можно объяснить одним инсулином.*

* Линия **aCOB** (бледная, полупрозрачная оранжевая): ускоренное усвоение углеводов
    
    Похожа на COB, но предполагает постоянную скорость усвоения углеводов 10 мг/дл за 5 мин (0,555 ммоль/л за 5 мин). Устарело и имеет ограниченную полезность.
    
    *Эта линия появляется только при использовании более старого алгоритма [AMA](#Config-Builder-aps).*

Обычно реальная кривая глюкозы находится где-то между этих линий, или близка к той, которая ближе всего описывает вашу текущую ситуацию.

(aaps-screens-how-predictions-become-a-dosing-decision)=

#### Как AAPS превращает прогнозы в решение о дозе

AAPS не дозирует инсулин только по текущей ГК — в каждом цикле (примерно каждые 5 минут) он смотрит на все линии прогнозирования выше вместе и выбирает самый безопасный вариант действий.

Главное правило — **безопасность прежде всего**: если *любая* линия прогнозирования в любой момент опускается ниже вашего нижнего порога безопасности, AAPS устанавливает нулевой временный базал (временная базальная скорость 0%) и больше не дает инсулин, даже если ваша текущая ГК высокая. Только когда каждая линия прогнозирования остается выше этого порога, AAPS рассматривает подачу дополнительного инсулина.

Когда дополнительный инсулин давать безопасно, AAPS смотрит, где в итоге окажется ГК по объединенным прогнозам (**итоговая ГК**), и рассчитывает, сколько коррекции нужно, чтобы вернуть эту итоговую ГК к цели — в виде повышенной временной базальной скорости или (если включен алгоритм oref1/[SMB](#Open-APS-features-super-micro-bolus-smb)) в виде небольшого немедленного болюса. Если ГК сейчас высокая, но уже сама достаточно снижается, AAPS подождет или даже может снизить базальную скорость, а не добавит инсулин, который только сделал бы будущую гипогликемию еще глубже.

Примеры такой логики решений с настоящими снимками экрана см. в разделе [сценарии дозирования в руководстве для врачей](#clinicianguide-dosing-scenarios) — он написан для врачей, но подходит любому пользователю AAPS.

*Полное техническое описание того, как рассчитываются эти прогнозы и решение о дозе, см. в [документации OpenAPS по determine-basal](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/Understand-determine-basal.html).*

(aaps-screens-basals)=

#### Базал

The basal is drawn at the bottom of the BG graph, in a paler blue, so that it stays under the LOW mark: the highest basal in view reaches a little more than half of the LOW mark.

**Сплошная синяя** линия показывает базальную скорость помпы и отражает фактическую подачу инсулина с течением времени. Область под ним слегка закрашена.

**Пунктирная синяя** линия показывает, какой была бы базальная скорость без временных изменений базала (TBR).

#### Нагрузка

**Тонкая желтая** линия отображает активность инсулина.

Она основана на ожидаемом падении ГК из-за действия инсулина в системе, если не присутствуют другие факторы (например, углеводы).

(AapsScreens-section-g-additional-graphs)= (aaps-screens-additional-graphs)=

### Раздел E - Дополнительные графики

Под главным графиком можно включить дополнительные графики. В [Простом режиме](#preferences-simple-mode) дополнительные графики заданы заранее и не могут быть изменены. Выключите **Простой режим**, если хотите установить собственную конфигурацию дополнительных графиков.

Дополнительные графики следуют за главным графиком: когда вы прокручиваете или масштабируете график ГК, они двигаются вместе с ним. Движение пальцем вбок по дополнительному графику тоже прокручивает все графики. У них нет своих меток времени — смотрите время на графике ГК.

Чтобы настроить дополнительный график, нажмите значок **карандаша** в его правом верхнем углу:

![Дополнительные параметры графика](../images/main/main_additional_graph_settings.png)

Выберите плашки с данными, которые вы хотите видеть на этом графике; кнопка **Удалить** удаляет график.

Новая установка **AAPS** начинается без графика под графиком ГК, потому что график ГК уже показывает базал, болюсы, SMB и углеводы. Если вы уже пользовались **AAPS**, ваши графики сохраняются: IOB (с активностью инсулина) и COB по-прежнему показываются под графиком ГК после обновления.

Чтобы создать еще один график, нажмите **Добавить график** под последним графиком и выберите его плашки так же:

![Добавить график](../images/main/graph_add.png)

Новый график добавляется под остальными — здесь второй дополнительный график с **ЧУВСТ%** и **DEV**:

![Главный экран со вторым дополнительным графиком](../images/main/main_screen_additional_graph.png)

Большинство пользователей считают достаточной следующую конфигурацию дополнительных графиков:

* График 1 с IOB, БАЗА
* График 2 с COB, изменением чувствительности
* График 3 с отклонениями и BGI.

#### Абсолютный инсулин (АБС)

Активный инсулин, включая болюсный **и базальный**.

(aaps-screens-iob)=

#### Активный инсулин (IOB)

Показывает инсулин, который вы имеете "на борту" (= активный инсулин в вашем теле). Он включает инсулин болюсов и временного базала (**но исключает базальную скорость, установленную в вашем профиле**).

Если бы не было болюсов, микроболюсов [SMB](#Open-APS-features-super-micro-bolus-smb), временных базалов TBR во время действия инсулина DIA, он равнялся бы нулю.

SMB показываются на [графике ГК](#aaps-screens-main-graph) маленькими синими треугольниками у его нижнего края, трех размеров в зависимости от величины по сравнению с самым большим SMB за день.

IOB может быть отрицательным, если у вас не осталось болюсного инсулина, а нулевой или низкий временный базал работал долгое время.

Усвоение зависит от ваших [настроек DIA и типа инсулина](#Config-Builder-insulin-dia).

#### Активные углеводы (COB)

Показывает активные углеводы в организме (= еще не усвоенные углеводы).

Усвоение углеводов зависит от [отклонений, которые обнаруживает алгоритм](../DailyLifeWithAaps/CobCalculation.md).

Если обнаружится более быстрое усвоение углеводов, чем ожидалось, будет подан инсулин, и это увеличит количество активного инсулина IOB (с учетом настроек безопасности).

#### Изменение чувствительности (ЧУВСТ%)

Показывает чувствительность, обнаруженную алгоритмом [Autosens](#Open-APS-features-autosens).

Чувствительность - это расчет чувствительности к инсулину в результате нагрузки, гормонов и т.д.

Обратите внимание: чтобы определение чувствительности/[Autosens](#Open-APS-features-autosens) могло автоматически менять количество подаваемого инсулина, вы должны быть на [Цели 8](#objectives-objective8). До достижения этой цели линия Autosens на диаграмме отображается только для информации.

### Переменная чувствительность (VSENS)

Показывает чувствительность, рассчитанную при помощи [DynamicISF](../DailyLifeWithAaps/DynamicISF.md). Заполняется только если используется эта функция.

(screen-heart-rate-steps)=

#### Пульс (HR) и шаги

Эти данные доступны при использовании [смарт-часов на Wear](../WearOS/WearOsSmartwatch.md). Включите их в приложении **AAPS** Wear и предоставьте доступ к данным о здоровье.

Шаги рисуются столбцами, а пульс — кривой линией, которая прерывается там, где часы не передавали данные.

#### Отклонения (DEV)

* **Серые** столбцы показывают отклонения, вызванные углеводами.
* **Зеленые** столбцы показывают, что ГК превышает уровень, ожидаемый алгоритмом. Зеленые столбцы используются для увеличения сопротивляемости в [Autosens](#Open-APS-features-autosens).
* **Красные** столбцы показывают, что ГК ниже величины, ожидаемой алгоритмом. Красные столбцы используются для увеличения чувствительности в [Autosens](#Open-APS-features-autosens).
* **Желтые** столбцы показывают отклонение, вызванное непредвиденным приемом пищи UAM.
* **Черные** столбцы показывают небольшие отклонения, не принятые во внимание при расчете чувствительности

#### Влияние на ГК (-BGI)

Эта линия показывает, в какой степени ГК "должна" подниматься или падать, только на основании активности инсулина.

![Отклонения и BGI](../images/main/graph_dev_bgi.png)

Эту линию стоит вывести вместе со столбцами отклонения. У них одна шкала, но она отличается от шкалы других дополнительных данных, поэтому лучше показывать их на отдельном графике, как показано выше. Сравнение линии влияния ГК и шкалы отклонений -еще один способ понять флуктуации **ГК**. Здесь в момент, отмеченный **1**, столбцы отклонений намного выше линии BGI: ГК растет сильнее, чем объясняет одна активность инсулина (например, после углеводов). В момент, отмеченный **2**, столбцы отклонений ниже нуля (красные): ГК ниже, чем ожидал алгоритм.

### Раздел F - Панель быстрого запуска

![Панель быстрого запуска](../images/main/main_quicklaunch_toolbar.png)

Плавающая панель внизу экрана содержит ваши действия **[Быстрого запуска](../DailyLifeWithAaps/QuickLaunch.md)**. Маленькая **шестеренка** открывает настройку быстрого запуска, где вы выбираете, какие кнопки показывать (терапия, записи портала терапии, действия CGM, экраны панели **Управление**, кнопки [Мастера быстрых настроек](../DailyLifeWithAaps/QuickWizards.md), [Сценарии](../DailyLifeWithAaps/Scenes.md) и другое).

Типичная настройка показана выше: **Инсулин**, **Углеводы** и **Мастер Болюса**.

Пока помпа **отключена**, кнопки терапии остаются на панели, например чтобы записать инсулин, введенный шприц-ручкой (см. [Инсулин](#aaps-screens-buttons-insulin) ниже). Те же действия есть и на панели [Терапия](#aaps-screens-treatments-sheet) в нижней навигации.

(aaps-screens-buttons-insulin)=

#### Инсулин

![Окно инсулина](../images/v4/Screens/insulin_dialog.png)

Чтобы ввести нужное количество инсулина без использования [калькулятора болюса](#aaps-screens-bolus-wizard).

Если включить **Включить ВЦ Ожидаемый прием пищи**, можно автоматически запустить [временную цель «Ожидаемый прием пищи»](#TempTargets-eating-soon-temp-target).

Если вы не хотите давать болюс через помпу, а хотите записать количество инсулина (например, введенного шприц-ручкой), включите «**Болюс будет только записан (без подачи помпой)**». Дополнительная строка **Время** со значением **Сейчас** позволяет записать инъекцию инсулина, сделанную в прошлом: используйте **-** / **+**, чтобы изменить время, или нажмите на шеврон, чтобы ввести минуты или выбрать дату и время.

![Строка «Время», свернута](../images/v4/Screens/insulin_dialog_record_only_time.png) ![Строка «Время», открыта шевроном](../images/v4/Screens/insulin_dialog_time_open.png)

Кнопки **+0.5 / +1.0 / +2.0** позволяют быстро увеличить количество инсулина. Шаги увеличения можно изменить в [настройках Мастера болюса](#Preferences-deliver-this-part-of-bolus-wizard-result).

Окно инсулина можно использовать и когда помпа приостановлена или отключена, например чтобы записать инсулин, введенный шприц-ручкой. В этом случае «**Болюс будет только записан (без подачи помпой)**» включен принудительно (показан красным), и появляются дополнительные поля для выбора типа инсулина и сдвига **Время** для инъекции, сделанной в прошлом:

![Окно инсулина при отключенной помпе](../images/main/insulin_dialog_pump_disconnected.png)

#### Углеводы

![Окно углеводов](../images/v4/Screens/carbs_dialog.png)

Для записи углеводов без подачи болюса.

Некоторые [заданные временные цели](#TempTargets-hypo-temp-target) (Гипо, Ожидаемый прием пищи, Нагрузка) можно запустить прямо переключателями вверху.

**Время приема углеводов**: когда вы будете есть или ели углеводы.

**Продолжительность**: используется для [«растянутых углеводов»](ExtendedCarbs.md). Эта строка свернута, чтобы вы по ошибке не ввели в нее граммы: используйте **-** / **+**, чтобы изменить значение, или нажмите на шеврон, чтобы открыть строку и ввести значение.

Кнопки **+5 / +10 / +20** позволяют быстро увеличить количество углеводов.

#### Мастер быстрых настроек

Легко вводите количество углеводов и задавайте основу расчета одной заранее настроенной кнопкой.

Подробности настраиваются в [Мастере быстрых настроек](../DailyLifeWithAaps/QuickWizards.md).

(aaps-screens-treatments-sheet)=

### Раздел G - Нижняя навигация

Нижняя панель навигации дает доступ к:

* **Терапия** — панель быстрых действий с вашими действиями терапии:
    
    ![Панель «Терапия»](../images/v4/Screens/treatments_sheet.png)

* **Scenes** — opens a sheet with the running scene or the [Ongoing scene](#scenes-ongoing) at the top, then your [scenes](../DailyLifeWithAaps/Scenes.md) and the **Automation** rules marked as **User action**. You start them from here; items that cannot start right now are dimmed, with the reason. **Карандаш** вверху панели открывает **Управление → Сценарии**.

* **Управление** — центр для всего, чем вы управляете в **AAPS**: Профиль, Настройки инсулина, Временная цель, Мастер быстрых настроек, Сценарии, Автоматизация, Еда, Места установки, Помпа и Авторизованные клиенты. Под ними находятся действия с устройствами и базалом, например Установка сенсора и Временный базал. Некоторые пункты появляются, только если они подходят к вашей системе — например, Прайм/заполнение и замена батареи зависят от помпы, а Временный базал, Пролонгированный болюс и записи Портала терапии скрыты в [Простом режиме](#preferences-simple-mode):
    
    ![Панель «Управление»](../images/v4/Screens/manage_sheet.png)

* **Цели** — ваш прогресс в [Целях](../SettingUpAaps/CompletingTheObjectives.md); значок с числом показывает, сколько из них выполнено. Этот пункт исчезает, когда все цели выполнены, и его нет в **AAPSClient**.

(aaps-screens-notifications)=

#### Уведомления

Над нижней панелью справа может появиться **пузырь уведомлений**. Он собирает активные уведомления **AAPS**; маленькое число показывает, сколько их. Его цвет соответствует самому важному уведомлению: красный для срочного сообщения, зеленый для простой информации.

![Главный экран с пузырем уведомлений](../images/main/main_screen_notification_bubble.png)

Нажмите на пузырь, чтобы открыть панель **Уведомление**. У каждого сообщения показано время, когда оно появилось. Нажмите **Закрыть** под сообщением, чтобы убрать его; у некоторых сообщений вместо этого есть другая кнопка, которая открывает настройку, требующую вашего внимания.

![Панель уведомлений с одним сообщением и кнопкой «Закрыть»](../images/main/main_notification_panel.png)

(bolus-wizard)= (aaps-screens-bolus-wizard)=

## Мастер Болюса

![Мастер Болюса](../images/v4/Screens/bolus_wizard.png)

Чаще всего болюс на еду вводят отсюда.

### Раздел I

Заголовок **Расчет** показывает рассчитанный болюс. Если количество активного инсулина превышает рассчитанный болюс, то оно просто покажет количество углеводов, которые еще требуются.

Калькулятором болюса можно пользоваться при любой текущей **ГК**, в том числе когда она слишком высокая или слишком низкая. Если **ГК** выше цели, к болюсу на еду добавляется коррекция. Если **ГК** ниже цели, болюс уменьшается, а если активного инсулина уже больше, чем нужно, калькулятор вместо инсулина показывает, сколько углеводов еще требуется.

Строка значков под заголовком показывает, какие данные входят в расчет (ГК, тренд, IOB, временная цель, COB). Нажатие на значок включает / исключает эти данные из расчета; значок **(i)** показывает подробные числа, на которых основан расчет.

#### Комбинации активных углеводов COB и активного инсулина IOB и что они означают

* Из соображений безопасности IOB нельзя отключить, когда включены COB, иначе есть риск получить слишком много инсулина, так как **AAPS** не будет учитывать уже введенный инсулин.
* Если включить COB и IOB, будут учтены неусвоенные углеводы, еще не покрытые инсулином, и весь инсулин, поданный как временный базал или SMB.
* Если включить IOB без COB, **AAPS** учитывает уже введенный инсулин, но не сопоставляет его с углеводами, которые еще будут усваиваться. Это приводит к уведомлению о "недостатке углеводов".
* Если вы даете болюс на **дополнительную еду** вскоре после болюса на еду (например, на десерт), бывает полезно **отключить все данные**. Таким образом, добавляются только новые углеводы а поскольку основная еда не еще не усвоена, то IOB не будет точно соответствовать углеводам COB вскоре после болюса на еду.
* Из соображений безопасности **временная цель** учитывается в расчете, только если вы включите эти данные вручную.

(AapsScreens-section-j)=

### Раздел J - Поля ввода

В поле **Углеводы** вы вводите оценку количества углеводов **в граммах**, на которое хотите дать болюс; кнопки **+** под ним быстро добавляют углеводы. **AAPS** работает только с граммами: если вы считаете в хлебных единицах (ХЕ) или единицах обмена (*например*, DAFNE «CHO»), переведите их в граммы перед вводом. См. [примечание о хлебных единицах](#your-aaps-profile-insulin-to-carbs-ratio) на странице профиля.

#### Тип углеводов: хлеб, торт или пицца

Под полем **Углеводы** кнопки **Хлеб**, **Торт** и **Пицца** сообщают **AAPS**, как быстро усваивается еда. С **Тортом** и **Пиццей** болюс сейчас покрывает только часть углеводов, а остальное добавляется позже как eCarbs. Проценты и время см. в разделе [Тип углеводов: хлеб, торт или пицца](#AapsScreens-carbs-type) на странице «Растянутые углеводы (eCarbs)».

Строка **Коррекция** нужна, если вы хотите по какой-то причине изменить итоговую дозу.

Всегда открыто только поле **Углеводы**. Остальные строки (**Коррекция**, **Время приема углеводов**, **ГК** и **Использовать процент**) свернуты: они показывают свое значение с кнопками **-** / **+**, чтобы его можно было менять небольшими шагами. Нажмите на шеврон, чтобы открыть строку и ввести значение, и нажмите на него снова, чтобы закрыть строку. Так вы не введете граммы в поле **Коррекция** по ошибке.

![Свернутые строки в Мастере болюса](../images/v4/Screens/bolus_wizard_bottom.png)

Нажмите в любом месте строки **Профиль**, чтобы открыть список ваших профилей, затем нажмите на название, чтобы использовать этот профиль для этого расчета.

![Список профилей в Мастере болюса](../images/v4/Screens/bolus_wizard_profile_list.png)

Поле **Время приема углеводов** предназначено для преболюса, чтобы сообщить системе о задержке в появлении углеводов. Вы можете добавить отрицательное число в это поле, если даете болюс на прошлые углеводы.

**Установить сигнал** (напоминание о еде): когда введено время приема углеводов в будущем, появляется переключатель «**Установить сигнал**», чтобы в указанное время вам напомнили съесть углеводы, которые вы ввели в **AAPS**:

![Установить сигнал для будущих углеводов](../images/v4/Screens/bolus_wizard_set_alarm.png)

Напоминание начинается, когда болюс подан. Пока оно работает, на главном экране идет обратный отсчет на полосе **Пора есть** с кнопками **Стоп** и **+5 мин**. **+5 мин** сдвигает конец ожидания на пять минут позже, а полоса показывает общее время ожидания. Когда время пришло, напоминание звучит своим звуком — тихим кухонным таймером. Кроме **Выключить звук** (экран остается открытым) и **Выключить звук и закрыть**, на экране сигнала есть кнопка **+5 мин**, которая запускает новое ожидание на пять минут. После сигнала на полосе написано *Время вышло* с кнопками **+5 мин** и **Закрыть**; **Выключить звук и закрыть** тоже убирает полосу. Пока напоминание работает, уведомление на телефоне показывает, когда оно сработает, например *Сработает в 19:25*, а в заголовке — оставшееся время; часы не показывают это уведомление повторно. Полоса и сигнал также показываются в **AAPSClient** и на [часах](#WearOsSmartwatch-wizard-carb-time). Напоминание не создает таймер в приложении «Часы» на телефоне. Если Android не разрешает **AAPS** устанавливать будильники, мастер просит вас разрешить *Будильники и напоминания* для **AAPS** в настройках Android. Колокольчик не предлагается, если время приема углеводов в прошлом.

![Полоса «Пора есть» на главном экране с кнопками +5 мин и Стоп](../images/main/main_eat_reminder_bar.png)

![Экран сигнала «Пора есть»: +5 мин, Выключить звук, Выключить звук и закрыть](../images/main/eat_reminder_alarm.png)

Поле **ГК** обычно уже заполнено последним значением с вашего CGM. Если мониторинг ГК не работает, то поле будет пустым. Когда значение свежее, строка **ГК** остается свернутой. Поле следует за новыми значениями, пока мастер открыт, до тех пор, пока вы не измените его сами.

Кнопка результата внизу показывает предлагаемый болюс; при нажатии на нее запрашивается подтверждение, прежде чем будет подан инсулин. Пока подтверждение ожидает, цикл не дает SMB, поэтому болюс, который вы подтверждаете, остается правильным. Если в этот момент подается SMB, **OK** ждет, пока подача закончится.

Полезно знать:

* Если рассчитанный болюс больше вашего **[Максимального болюса](#Preferences-maximum-bolus)**, он уменьшается до максимального болюса, а в подтверждении показывается предупреждение «Применено ограничение болюса». [Мастер быстрых настроек](../DailyLifeWithAaps/QuickWizards.md) в этом случае отклоняется.
* Когда болюс только записывается (например, пока помпа отключена), предупреждение «**Болюс будет только записан (без подачи помпой)**» остается вверху окна, даже когда вы прокручиваете его.
* Болюс, который вы даете вручную, имеет приоритет над [SMB](#Open-APS-features-super-micro-bolus-smb), который ждет подачи: SMB отменяется, и цикл выполняет расчет заново. Если SMB подается прямо сейчас, ваш болюс отклоняется с сообщением «Сейчас подается SMB. Повторите попытку, когда подача закончится.» Инсулин не подается, и углеводы, введенные с этим болюсом, не сохраняются: подождите немного и введите их снова.

(AapsScreens-wrong-cob-detection)=

#### Неверное обнаружение активных углеводов COB

![Медленное усвоение углеводов](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Если после применения мастера болюса появляется вышеприведенное сообщение, то **AAPS** обнаружил, что расчет активных углеводов может быть неправильным. Так что, если вы хотите повторно ввести болюс после предшествуещей еды с активными углеводами, учитывайте возможность передозировки!

Подробнее см. в подсказках на странице расчета активных углеводов [COB](#CobCalculation-detection-of-wrong-cob-values).

Ищете вкладку **Действия** из **AAPS** 3.x? Ее функции перенесены на главный экран, в панель **Управление** и на панель быстрого запуска: см. [Куда делась вкладка «Действия»?](#screens-action-tab).

(aaps-screens-careportal)=

## Записи портала терапии

Возраст и уровни, показанные в [строке состояния](#screens-sensor-level-battery) (сенсор, инсулин, катетер, батарея помпы), основаны на записях портала терапии: **Прайм/заполнение** (записывает смену места катетера и замену картриджа с инсулином), **Установка сенсора** и **Замена батареи помпы**.

Их можно записать из развернутой панели состояния на главном экране, из панели **Управление** или кнопками [Быстрого запуска](../DailyLifeWithAaps/QuickLaunch.md).

**Прайм/заполнение** записывает смену места катетера и/или замену картриджа с инсулином и может подать количество инсулина для заполнения:

![Окно «Прайм/заполнение»](../images/dialogs/prime_fill.png)

**Установка сенсора** и **Замена батареи помпы** запрашивают только время события:

![Окно «Установка сенсора»](../images/dialogs/sensor_insert.png)

![Окно «Замена батареи помпы»](../images/dialogs/pump_battery_change.png) Записи нагрузки, оповещения, вопроса и примечания соответствуют порталу терапии Nightscout и являются особыми видами примечаний.

В панели **Управление** прокрутите вниз и нажмите **Портал терапии**, чтобы показать эти записи: **Проверка ГК**, **Примечание**, **Нагрузка**, **Вопрос** и **Оповещение**.

![Раздел «Портал терапии» в панели «Управление»](../images/v4/Screens/manage_sheet_careportal.png)

**Проверка ГК**, **Вопрос** и **Оповещение** позволяют ввести значение глюкозы (с глюкометра, сенсора или из другого источника), примечание и время события. В записях **Вопрос** и **Оповещение** строка глюкозы свернута и показывает тип измерения рядом со значением: если вы меняете значение, тип меняется с **Сенсор** на **Глюкометр**.

![Вопрос со свернутой строкой глюкозы](../images/dialogs/careportal_question.png)

![Окно «Проверка ГК»](../images/dialogs/careportal_bg_check.png)

**Примечание** и **Нагрузка** позволяют ввести продолжительность (свернутая строка: используйте **-** / **+** или нажмите на шеврон, чтобы ввести ее), примечание и время события:

![Окно «Нагрузка»](../images/dialogs/careportal_exercise.png)

Во всех этих окнах (**Прайм/заполнение**, **Установка сенсора**, **Замена батареи помпы** и записи портала терапии) для времени события используется та же строка **Время**, что и в [окне инсулина](#aaps-screens-buttons-insulin) и Мастере болюса: используйте **-** / **+**, чтобы сдвигать время шагами по 5 минут (до одной недели назад и на 12 часов вперед), или нажмите на шеврон, чтобы выбрать любую дату и время.

## Смена мест установки

**Управление → Места установки** записывает на схеме тела, где был установлен каждый катетер и сенсор, чтобы вы могли чередовать места: см. [Места установки](#Aapsscreens-site-rotation) на странице «Помпы и катетеры».

**TDD** (суммарная суточная доза) и простое правило соотношения базал/болюс объясняются на [вкладке «Инсулин» в Статистике](#reviewing-tdd).

(AapsScreens-insulin-profile)=

## Инсулин

![Экран инсулина](../images/manage/insulin_profile.png)

**Управление → Настройки инсулина** показывает ваши настройки инсулина и позволяет управлять ими. Каждая настройка показана на карточке с **временем пика** и **[DIA](#Config-Builder-insulin-dia)**; используемая отмечена как **АКТИВНЫЙ**. Под карточкой видна кривая активности. Вы можете изменить название, пик и DIA любой настройки, кроме активной: чтобы сменить используемый инсулин, [добавьте новую настройку и активируйте ее](#Config-Builder-insulin-change-active).

Подробнее о том, что это такое и как это задать, см. [Продолжительность действия инсулина](#Config-Builder-insulin-dia).

## Статус помпы

![Экран состояния виртуальной помпы](../images/v4/Pumps/virtual_pump_screen.png)

**Управление → Помпа** (или **Конфигурация → Помпа → Открыть модуль**) показывает состояние вашей помпы: последнее подключение, базовую базальную скорость, батарею, резервуар...

* Отображаемая информация зависит от модели помпы.
* Подробнее см страницу [помпы](../Getting-Started/CompatiblePumps.md).

## Замкнутый цикл, помощник болюса AMA / микроболюсы SMB

**Конфигурация → Замкнутый цикл → Открыть модуль** (и **Конфигурация → APS → Открыть модуль**) показывают подробности расчетов алгоритма и почему **AAPS** действует именно так: последний запуск, итоговый запрос и ограничения. Экран **Замкнутый цикл** показывает только ограничения, которые действительно ограничили поданную временную базальную скорость или SMB (и почему замкнутый цикл не разрешен, если это так); экран **APS** показывает все ограничения, которые вошли в расчет.

Расчеты производятся каждый раз, когда система получает свежие данные мониторинга CGM.

Подробнее см. [раздел APS на странице «Конфигурация»](#Config-Builder-aps).

(aaps-screens-profile)=

## Профиль

![Профиль](../images/screens/Screenshots_Profile.png)

**Управление → Профиль** (или нажатие на название профиля на главном экране) открывает экран профиля: ваши профили в виде карусели карточек, которые можно листать, с кнопками, чтобы добавить, изменить, клонировать, удалить и **активировать** профиль.

Профиль содержит информацию о ваших индивидуальных параметрах диабета, дополнительную информацию см на стр **[профиль](../SettingUpAaps/YourAapsProfile.md)**.

## Автоматизация

![Автоматизация](../images/v4/Screens/automation_overview.png)

**Управление → Автоматизация** показывает список ваших правил автоматизации. Смотрите специальную страницу, посвященную этому вопросу [здесь](../DailyLifeWithAaps/Automations.md).

## клиент NS

![клиент NS](../images/screens/Screenshots_NSClient.png)

**Конфигурация → Связь → NSClientV3 → Открыть модуль** показывает состояние соединения с вашим сайтом Nightscout: URL, состояние websocket, очередь и журнал синхронизации.

Настройки можно изменить в [настройках клиента NS](#Preferences-nsclient).

Для устранения неполадок см [эту страницу ](../GettingHelp/TroubleshootingNsClient.md).

(aaps-screens-bg-source)=

## Источник ГК - xDrip, BYODA...

![Экран источника ГК](../images/screens/Screenshots_BGSource.png)

**Конфигурация → Источник ГК → Открыть модуль** показывает историю значений CGM и позволяет удалить значения при сбое (например, ложно низкие значения при сдавливании сенсора) или дублированные значения.

## История терапии

Откройте **меню** (☰) и выберите **История терапии**, чтобы просмотреть, проверить и исправить все, что записал **AAPS**: углеводы и болюсы, временные базалы, временные цели, переключения профиля, записи портала терапии, смены режима цикла и действия пользователя. См. [История терапии](#aaps-screens-treatments) на странице «Анализ ваших данных».

## Просмотр истории

![Просмотр журнала](../images/v4/Screens/history_browser.png)

Откройте **меню** (☰) и выберите **Просмотр журнала**.

Позволяет перемещаться по журналу **AAPS**. См. отдельную страницу [Анализ ваших данных > Просмотр журнала](../Maintenance/Reviewing.md).

(aaps-screens-statistics)=

## Статистика

![Статистика](../images/v4/Screens/statistics.png)

Откройте **меню** (☰) и выберите **Статистика**.

Показывает статистику по суммарной суточной дозе, времени в диапазоне, вашему профилю глюкозы в течение дня (AGP) и картине циклов инсулина, на четырех вкладках. См. отдельную страницу [Анализ ваших данных > Статистика](#reviewing-statistics).

(aaps-screens-profile-helper)=

## Помощник профиля

Откройте **меню** (☰) и выберите **Помощник профиля**.

![Помощник профиля](../images/screens/profile_helper.png)

Помощник профиля позволяет сравнивать профили и создавать начальные профили для детей. См. [Ваш профиль AAPS](../SettingUpAaps/YourAapsProfile.md) — разделы [Создание профиля для ребенка с нуля](#your-aaps-profile-profile-from-scratch-for-a-kid) и [Сравнение двух профилей](#your-aaps-profile-compare-profiles).

(aaps-screens-widgets)=

## Виджеты на главном экране

**AAPS** предлагает пять виджетов, которые можно добавить на главный экран телефона, чтобы видеть данные, не открывая приложение. См. отдельную страницу [Виджеты на главном экране телефона](../DailyLifeWithAaps/Widgets.md).

![Виджеты AAPS на главном экране](../images/widgets/home_widgets_full_circle_small.png)