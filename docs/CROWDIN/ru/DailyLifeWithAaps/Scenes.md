(scenes)=
# Сценарии (предустановки для разных ситуаций)

**Сценарий** – это именованная предустановка, которая применяет **набор действий сразу**. Например, предустановка *Сон*, *Нагрузка* или *День болезни*, которая одним нажатием переключает ваш профиль, устанавливает временную цель, включает или отключает SMB и добавляет запись в портал терапии, при желании на заданное время.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Что такое сценарий

Вместо того чтобы каждый раз менять вручную несколько вещей, когда повторяется знакомая ситуация, вы один раз настраиваете их как сценарий и активируете его одним нажатием. Сценарий может объединять любые из этих действий:

- **Смена профиля** – переключить профиль и/или изменить его в процентах (например, 70%).
- **Временная цель** – установить временную цель (например, *Нагрузка*, *Ожидаемый прием пищи* или собственное значение).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Режим работы** – изменить режим работы цикла (например, на более осторожный режим).
- **Запись в портале терапии** – записать событие (например, *Нагрузка*, *Болезнь*), чтобы оно было видно на графике и в Nightscout.

У сценария также есть **продолжительность** – фиксированное время (минуты/часы/дни) или *Бессрочно (завершение вручную)* – и **действие при завершении**, которое выполняется, когда он заканчивается: либо **уведомление**, либо **переход** к другому сценарию (например, *День болезни → Нагрузка*).

---

## Управление сценариями

Откройте **Управление → Сценарии**, чтобы просматривать, создавать, редактировать, включать/отключать сценарии и менять их порядок.

![Экран управления сценариями](../images/v4/Scenes/scenes_list.png)

На каждой карточке сценария есть:

- **флажок**, чтобы включить/отключить сценарий,
- **значок** и **название**,
- краткое описание – *«Действий: N, продолжительность»* и **→ следующий сценарий**, если после этого сценария запускается другой,
- и три кнопки: **▶ активировать**, **✏️ редактировать**, **🗑️ удалить**.

Нажмите кнопку **+**, чтобы создать новый сценарий.

---

## Создание и редактирование сценария

### Начните с шаблона

Чтобы **создать** сценарий, нажмите кнопку **+** на экране «Сценарии». Первый шаг – **Начать с шаблона**: выберите готовый сценарий для частой ситуации – *Нагрузка*, *День болезни*, *День болезни — рвота*, *Сон*, *Ночь после нагрузки*, *Перед едой*, *Алкоголь*, *Вождение*, *Купание*, *Лютеиновая фаза*, *Жаркая погода*, *Медицинская процедура* – или начните с *Пустого* сценария. Каждый шаблон **заранее заполняет рекомендуемые действия**, и на следующих шагах вы можете изменить все. Например, шаблон *Сон* длится 8 часов и устанавливает временную цель: он выбирает вашу предустановку временной цели *Пользовательский*, если она у вас есть, иначе вы выбираете предустановку на шаге *Временная цель*.

![«Начать с шаблона» – выберите отправную точку](../images/v4/Scenes/templates_picker.png)

Когда вы выбрали шаблон, перед продолжением объясняется его назначение – *когда* и *зачем* его использовать:

![Объяснение шаблона](../images/v4/Scenes/template_explanation.png)

### Пройдите по действиям

Остальная часть редактора – это короткий **пошаговый** мастер. Каждый шаг – это один тип действия с переключателем *«Добавить в сценарий: …»*. Включайте его только для тех действий, которые должен выполнять этот сценарий, а остальные оставьте выключенными.

![Редактор сценария – шаг «Смена профиля»](../images/v4/Scenes/scene_editor.png)

Проходите шаги кнопками **Далее**/**Назад**: *Смена профиля*, *Временная цель*, *SMB*, *Режим работы*, *Запись в портале терапии*, затем **продолжительность**, **действие при завершении** (уведомить или перейти к другому сценарию) и, наконец, **название и значок** сценария. Когда закончите, сохраните. (Чтобы **редактировать** существующий сценарий, нажмите его кнопку **✏️** – вы сразу попадете в эти шаги.)

Каждый шаг начинается с короткого объяснения, что делает это действие. Шаги выглядят так, здесь на примере шаблона *Нагрузка*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Шаг «Временная цель»](../images/v4/Scenes/scene_editor_step3.png)

**SMB** – включить или отключить SMB, пока сценарий активен:

![Шаг «SMB»](../images/v4/Scenes/scene_editor_step4.png)

**Режим работы** – при желании изменить режим работы цикла:

![Шаг «Режим работы»](../images/v4/Scenes/scene_editor_step5.png)

**Портал терапии** – тип события и примечание для записи:

![Шаг «Портал терапии»](../images/v4/Scenes/scene_editor_step6.png)

**Продолжительность** – как долго сценарий остается активным; 0 означает, пока вы сами его не завершите:

![Шаг «Продолжительность»](../images/v4/Scenes/scene_editor_step7.png)

**Следующий сценарий** – при желании сценарий, который начнется, когда закончится этот:

![Шаг «Следующий сценарий»](../images/v4/Scenes/scene_editor_followup.png)

**Сценарий** – название и значок. Нажмите **Готово**, чтобы сохранить:

![Шаг «Название и значок»](../images/v4/Scenes/scene_editor_step9.png)

---

## Активация сценария

Активируйте сценарий из списка **Сценарии** (кнопка **▶**) или из пункта **Сценарии** на нижней панели навигации. На панели **Сценарии** нижней навигации у каждого сценария то же краткое описание, что и в списке сценариев, а **карандаш** вверху панели открывает **Управление → Сценарии**, где можно создать или редактировать сценарии.

![Панель «Сценарии» нижней навигации](../images/v4/Scenes/scenes_sheet.png)

Если включена [защита болюсов](#Preferences-protection), **AAPS** запрашивает ее перед тем, как сценарий начнется или закончится. Для изменения сценария вместо этого нужна [защита настроек](#Preferences-settings-protection).

Перед тем как что-либо применить, вы получите **подтверждение** с точным списком того, что сделает сценарий, чтобы вы могли это проверить:

![Подтверждение активации сценария со списком действий](../images/v4/Scenes/scene_confirmation.png)

Если после этого сценария запускается другой, подтверждение заканчивается знаком **→** и названием следующего сценария, так же, как это показано в списке сценариев.

Если вы запускаете сценарий из пункта **Сценарии** на нижней панели навигации, подтверждение – это более простой диалог с тем же списком действий. Нажмите **OK**, чтобы активировать:

![Подтверждение сценария при запуске с нижней панели навигации](../images/v4/Scenes/scene_confirmation_from_sheet.png)

После подтверждения действия применяются, а **активный сценарий** показывается вверху главного экрана с кнопкой **Завершить сценарий**. Если после сценария запускается другой, в баннере также указано название следующего сценария:

![Баннер активного сценария на главном экране с кнопкой «Завершить сценарий»](../images/v4/Scenes/scene_active_banner.png)

Действия сценария остаются в силе, пока:

- не закончится его **продолжительность** (выполняется **действие при завершении** – уведомление или переход к следующему сценарию), или
- вы не нажмете **Завершить сценарий**, чтобы завершить его вручную. Если после сценария запускается другой, у вас есть два варианта: **Перейти к** следующему сценарию (активный сценарий заканчивается, а следующий начинается сейчас) или **Завершить сценарий** (активный сценарий заканчивается, а следующий не начинается).

Для сценария без следующего нужно только подтверждение:

![Диалог «Завершить сценарий»](../images/v4/Scenes/scene_end_dialog.png)

Завершение сценария **отменяет** изменения, которые он сделал (например, смену профиля и временную цель, которые он запустил). Диалог **Завершить сценарий** перечисляет, что будет отменено, например *Отменить временную цель*, *Отменить смену профиля*, *Снова включить SMB* или *Отменить изменение режима работы*. Записи портала терапии, сделанные сценарием, остаются: тогда в диалоге написано *Записи портала терапии не будут отменены*. Подтверждение спрашивает *Завершить сценарий «...» и отменить изменения?* и перечисляет, что будет отменено, по одной строке на каждое изменение: например *Отменить временную цель*, *Отменить смену профиля*, *Снова включить SMB* или *Отменить изменение режима работы*. Заметки портала терапии остаются: тогда список заканчивается строкой *Записи портала терапии не будут отменены*. Вы получаете одно и то же подтверждение, завершаете ли вы сценарий с баннера на главном экране или с экрана «Сценарии».

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Панель «Сценарии» при активном сценарии](../images/v4/Scenes/scenes_sheet_active.png)

Когда продолжительность заканчивается сама, изменения сразу отменяются, а баннер меняется на **Сценарий завершен** с кнопкой **Закрыть**. Закрытие только убирает баннер с экрана: сам сценарий уже закончился, поэтому правила автоматизации и следующий сценарий продолжают работу, не дожидаясь этого.

(scenes-change-running)=
### Changing the running scene

You do not have to end a scene to adjust it. While a scene runs, a card at the top of the **Scenes** sheet shows what it does now: the **profile percentage**, the **target**, **SMB** and the **end** time. To open the sheet, tap **Scenes** in the bottom navigation or tap the scene banner on the main screen.

- Change a value with **−** and **+**. The profile percentage moves in steps of 5. A changed value is shown in the accent colour.
- Tap **Apply**. As when you start a scene, you get a confirmation that lists the change before anything is applied.
- **End** ends the scene.

A value that the scene does not set shows what applies now. If you change it, it becomes part of the scene and ends with it. A scene without an end shows *Until you end it*: its end cannot be moved. Changing the end does not send anything new to the pump; a follow-up scene moves with the new end.

(scenes-ongoing)=
### The Ongoing scene

When no scene is running, the card at the top of the **Scenes** sheet is called **Ongoing** (*Change the profile percentage, the target or SMB for a while*). Tap it to open it, set the values you want and the end time, then tap **Start**. This starts a scene made of these values only:

- It is not saved in your list of scenes.
- It always has an end. The card proposes one hour from now; move it as you need.
- Once it runs, it behaves like any other scene: you can change it or end it from the same card.

Because of the Ongoing scene, the **Scenes** button of the bottom navigation is there even when you have not created any scene.

(scenes-locks)=
### What you cannot change while a scene runs

A running scene owns the temporary target and the profile, so that its end can undo what it set. While a scene runs:

- A **profile switch** or a **temporary target** on its own is refused, with the message *Scene "…" is running. Change it in the scene or end the scene first.* This is the same from the phone, **AAPSClient**, SMS commands and the watch. Change the value in the scene instead (see above), or end the scene.
- On the main screen, a tap on the profile or on the target opens the **Scenes** sheet instead of the Profile or Temporary Target screen.
- A **Hypo** temporary target is always allowed, and so is ending it. While a Hypo temp target runs, the target on the main screen opens the Temporary Target screen as usual.
- A bolus with an *Eating soon* temp target is still given. Only the temp target is left out, and the confirmation says *Temp target not set: scene "…" is running*.
- [Autotune](../AdvancedOptions/Autotune.md) keeps its tuned profile, but waits with the profile switch until the scene has ended.
- The **running mode** and the **Enable SMB** setting are not locked. Under **Enable SMB**, a note tells you when a scene decides SMB, for example *Scene Sport turns SMB off. This setting applies again when the scene ends.* When a scene turns SMB off, the loop result says *SMB turned off by scene …*. A scene can turn SMB on too, but your objectives, your pump, the running mode and max IOB can still forbid SMB.

---

## Запуск сценариев из автоматизации

Сценарий не обязательно запускать вручную – **Автоматизация** может запустить его за вас. Когда вы добавляете действие в правило автоматизации (**Управление → Автоматизация**), в выборе действий есть категория **Сценарии**:

- **Запустить сценарий** – активировать сценарий, когда срабатывают триггеры правила (например, в заданное время, когда вы куда-то приходите или когда глюкоза пересекает порог).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Включить сценарий** / **Отключить сценарий** – сделать сценарий доступным (или недоступным) без его активации.

![Действия «Сценарии» в выборе действий автоматизации](../images/v4/Scenes/automation_scene_action.png)

Автоматизация также может **реагировать на** сценарий: в списке триггеров есть триггер **Сценарий**, поэтому правило может работать только пока активен определенный сценарий. Вместе с **действием при завершении** сценария (отмена изменений, уведомление или переход к другому сценарию) это позволяет сценариям запускаться, сменять друг друга и завершаться автоматически.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Сценарии с основным телефоном/клиентом и смарт-часами

**Текущий активный сценарий синхронизируется** на всех ваших сопряженных устройствах: активируйте его на одном телефоне, и другие тоже его покажут.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Как это работает, смотрите в разделе [Управление «основной телефон ↔ клиент» (подписанное удаленное управление)](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### Со смарт-часов Wear OS

Сценарии доступны на **смарт-часах Wear OS** в виде **плитки «Сценарий»**. Пролистайте до плитки **Сценарий** в карусели плиток часов (если ее там еще нет, сначала добавьте ее из списка плиток карусели) и нажмите сценарий, который хотите запустить:

![Плитка «Сценарий» на часах Wear OS](../images/v4/Scenes/scene_watch_tile.png)

У плитки четыре ячейки. По умолчанию каждая ячейка заполняется **автоматически** следующим из ваших включенных сценариев, в том порядке, в каком они стоят на телефоне. Чтобы выбрать самостоятельно, **нажмите на плитку и удерживайте** и откройте ее настройки: для каждой из четырех ячеек можно оставить **Автоматически**, закрепить **определенный сценарий** или выбрать **Отсутствует**, чтобы оставить ячейку пустой. Ячейка, закрепленная за сценарием, который потом был удален или отключен, показывает **Недоступно** – выберите для нее другой сценарий.

Затем часы показывают подтверждение: нажмите **✓**, чтобы активировать, или проведите назад, чтобы отменить:

![Подтверждение сценария на часах](../images/v4/Scenes/scene_watch_confirm.png)

Так же, как и с клиентом, **подтверждение формирует и сценарий выполняет основной телефон**; часы только передают запрос (через телефон-клиент, если часы сопряжены с клиентом).

Пока сценарий работает – или на телефоне еще показан его баннер **Сценарий завершен** – плитка показывает кнопку **Завершить** с названием сценария под ней. Нажмите ее, чтобы завершить активный сценарий или убрать оставшийся баннер прямо с запястья.

Если после работающего сценария запускается другой, плитка также показывает кнопку **Пропустить** с названием следующего сценария под ней. Это те же два варианта, что и на телефоне:

- **Завершить** – активный сценарий заканчивается. Подтверждение сообщает, что следующий сценарий не начнется.
- **Пропустить** – активный сценарий заканчивается, а следующий сценарий начинается сейчас. В подтверждении указаны оба сценария.

[Экран «Статус цикла»](#WearOsSmartwatch-loop-status) на часах также показывает активный сценарий, оставшееся время и следующий сценарий.

---


<!-- =====================================================================
     Screenshots captured from a real master device:
       - scenes_list.png        (Manage → Scenes management list)
       - templates_picker.png   (create: "Start from template" picker)
       - template_explanation.png (create: chosen template's explanation)
       - scene_editor.png       (scene editor, Profile switch step)
       - scene_confirmation.png (scene activation confirmation — also used on the Client/Master page)
       - scene_active_banner.png (overview active-scene banner with the End Scene button)
       - automation_scene_action.png (Automation action picker — Scenes category)
       - scene_watch_tile.png    (Wear OS Scene tile)
       - scene_watch_confirm.png (Wear OS scene confirmation)
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
