(scenes)=
# Сцени (шаблони для ситуацій)

**Сцена** — це шаблон з назвою, який застосовує **набір дій одночасно**. Наприклад, шаблон *Сон*, *Тренування* або *День хвороби* одним дотиком перемикає ваш профіль, задає тимчасову ціль, вмикає чи вимикає SMB і додає запис Careportal, за бажанням на заданий час.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Що таке сцена

Замість того щоб щоразу змінювати кілька речей вручну, коли повторюється та сама ситуація, ви один раз налаштовуєте їх як сцену й активуєте її одним дотиком. Сцена може поєднувати будь-які з цих дій:

- **Перемикання профілю** — перемкнути профіль і/або змінити його на відсоток (наприклад, 70 %).
- **Тимчасова ціль** — задати тимчасову ціль (наприклад, *Активність*, *Очікуваний прийом їжі* або власне значення).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Режим петлі** — змінити робочий режим (наприклад, на більш обережний).
- **Запис Careportal** — записати подію (наприклад, *Тренування*, *Хвороба*), щоб її було видно на графіку та в Nightscout.

Сцена також має **тривалість** — фіксований час (хвилини/години/дні) або *Без обмеження (завершення вручну)* — і **дію в кінці**, яка виконується, коли сцена закінчується: або **сповіщення**, або **перехід** до іншої сцени (наприклад, *День хвороби → Тренування*).

---

## Керування сценами

Відкрийте **Керувати → Сцени**, щоб переглядати, створювати, змінювати, вмикати/вимикати сцени та змінювати їх порядок.

![Екран керування сценами](../images/v4/Scenes/scenes_list.png)

Кожна картка сцени показує:

- **прапорець**, щоб увімкнути/вимкнути сцену,
- **значок** і **назву**,
- короткий опис — *«Дій: N, тривалість»* — і **→ наступну сцену**, якщо після цієї сцени запускається інша,
- і три кнопки: **▶ активувати**, **✏️ змінити**, **🗑️ видалити**.

Натисніть кнопку **+**, щоб створити нову сцену.

---

## Створення або зміна сцени

### Почніть із шаблону

Щоб **створити** сцену, натисніть кнопку **+** на екрані «Сцени». Перший крок — **Почати з шаблону**: виберіть готову сцену для частої ситуації — *Тренування*, *День хвороби*, *День хвороби — блювання*, *Сон*, *Ніч після тренування*, *Перед їжею*, *Алкоголь*, *Водіння*, *Купання*, *Лютеїнова фаза*, *Спека*, *Медична процедура* — або почніть із *Порожньої* сцени. Кожен шаблон **заздалегідь заповнює рекомендовані дії**, і ви можете змінити все на наступних кроках. Наприклад, шаблон *Сон* триває 8 годин і задає тимчасову ціль: він вибирає ваш шаблон тимчасової цілі *Користувацька*, якщо він у вас є, інакше ви вибираєте шаблон на кроці *Тимчасова ціль*.

![«Почати з шаблону» — виберіть основу](../images/v4/Scenes/templates_picker.png)

Після вибору шаблону показано його призначення — *коли* і *навіщо* його використовувати — перш ніж ви продовжите:

![Пояснення шаблону](../images/v4/Scenes/template_explanation.png)

### Пройдіть кроки дій

Решта редактора — це короткий **покроковий** майстер. Кожен крок — це один тип дії з перемикачем *«Додати … до сцени»*. Увімкніть його лише для дій, які має виконувати ця сцена, а решту залиште вимкненими.

![Редактор сцени — крок «Перемикання профілю»](../images/v4/Scenes/scene_editor.png)

Проходьте кроки кнопками **Далі**/**Назад**: *Перемикання профілю*, *Тимчасова ціль*, *SMB*, *Режим петлі*, *Запис Careportal*, потім **тривалість**, **дія в кінці** (сповіщення або перехід до іншої сцени) і нарешті **назва та значок** сцени. Коли закінчите, збережіть. (Щоб **змінити** наявну сцену, натисніть її кнопку **✏️** — ви одразу перейдете до цих кроків.)

Кожен крок починається з короткого пояснення, що робить ця дія. Кроки виглядають так, тут із шаблоном *Тренування*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Крок «Тимчасова ціль»](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — увімкнути або вимкнути SMB, поки сцена активна:

![Крок «SMB»](../images/v4/Scenes/scene_editor_step4.png)

**Робочий режим** — за бажанням змінити режим петлі:

![Крок «Робочий режим»](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — тип події та примітка, які буде записано:

![Крок «Careportal»](../images/v4/Scenes/scene_editor_step6.png)

**Тривалість** — як довго сцена залишається активною; 0 означає, доки ви не завершите її самі:

![Крок «Тривалість»](../images/v4/Scenes/scene_editor_step7.png)

**Наступна сцена** — за бажанням сцена, яка запускається, коли ця закінчується:

![Крок «Наступна сцена»](../images/v4/Scenes/scene_editor_followup.png)

**Сцена** — назва та значок. Натисніть **Завершити**, щоб зберегти:

![Крок «Назва та значок»](../images/v4/Scenes/scene_editor_step9.png)

---

## Активація сцени

Активуйте сцену зі списку **Сцени** (кнопка **▶**) або з пункту **Сцени** на нижній панелі навігації. На панелі **Сцени** нижньої навігації кожна сцена показує той самий короткий опис, що й у списку сцен, а **олівець** угорі панелі відкриває **Керувати → Сцени**, щоб створювати або змінювати сцени.

![Панель «Сцени» нижньої навігації](../images/v4/Scenes/scenes_sheet.png)

Якщо ввімкнено [Захист болюсу](#Preferences-protection), **AAPS** запитує його перед тим, як сцена почнеться або закінчиться. Щоб змінити сцену, натомість потрібен [Захист налаштувань](#Preferences-settings-protection).

Перш ніж щось буде застосовано, ви отримаєте **підтвердження** з точним списком того, що зробить сцена, щоб ви могли це перевірити:

![Підтвердження активації сцени зі списком дій](../images/v4/Scenes/scene_confirmation.png)

Якщо після сцени запускається інша, підтвердження закінчується знаком **→** і назвою наступної сцени — так само, як у списку сцен.

Коли ви запускаєте сцену з пункту **Сцени** нижньої навігації, підтвердження — це простіший діалог з тим самим списком дій. Натисніть **OK**, щоб активувати:

![Підтвердження сцени під час запуску з нижньої навігації](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Після підтвердження дії застосовуються, а **активна сцена** показана вгорі екрана «Огляд» з кнопкою **Завершити сцену**. Якщо після сцени запускається інша, банер також показує назву наступної сцени:

![Банер активної сцени на екрані «Огляд» з кнопкою «Завершити сцену»](../images/v4/Scenes/scene_active_banner.png)

Дії сцени діють, доки:

- не закінчиться її **тривалість** (виконується **дія в кінці** — сповіщення або перехід до наступної сцени), або
- ви не натиснете **Завершити сцену**, щоб завершити її вручну. Якщо після сцени запускається інша, у вас є два варіанти: **Перейти до** наступної сцени (активна сцена закінчується, а наступна починається зараз) або **Завершити сцену** (активна сцена закінчується, а наступна не починається).

Сцена без наступної сцени лише просить вас підтвердити:

![Діалог «Завершити сцену»](../images/v4/Scenes/scene_end_dialog.png)

Завершення сцени **скасовує** зміни, які вона зробила (наприклад, перемикання профілю та тимчасову ціль, які вона запустила). Діалог **Завершити сцену** показує, що буде скасовано, наприклад *Скасувати тимчасову ціль*, *Скасувати зміну профілю*, *Знову увімкнути SMB* або *Скасувати зміну робочого режиму*. Записи Careportal, створені сценою, залишаються: тоді діалог показує *Записи CarePortal не буде скасовано*. Підтвердження питає *Завершити сцену «...» і скасувати зміни?* і показує, що буде скасовано, по одному рядку на кожну зміну: наприклад, *Скасувати тимчасову ціль*, *Скасувати зміну профілю*, *Знову увімкнути SMB* або *Скасувати зміну робочого режиму*. Записи Careportal залишаються: тоді список закінчується рядком *Записи CarePortal не буде скасовано*. Ви бачите те саме підтвердження, завершуєте ви сцену з банера на головному екрані чи з екрана «Сцени».

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Панель «Сцени», коли сцена активна](../images/v4/Scenes/scenes_sheet_active.png)

Коли тривалість закінчується сама, зміни одразу скасовуються, а банер змінюється на **Сцену завершено** з кнопкою **Закрити**. Закриття лише прибирає банер з екрана — сама сцена вже закінчилася, тому правила автоматизації та наступна сцена працюють далі й не чекають на це.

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

## Запуск сцен з автоматизації

Сцену не обов'язково запускати вручну — **Автоматизація** може запустити її за вас. Коли ви додаєте дію до правила автоматизації (**Керувати → Автоматизація**), у виборі дій є категорія **Сцени**:

- **Запустити сцену** — активувати сцену, коли спрацьовують тригери правила (наприклад, у заданий час, коли ви приходите кудись або коли глюкоза перетинає поріг).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Увімкнути сцену** / **Вимкнути сцену** — зробити сцену доступною (або недоступною), не активуючи її.

![Дії «Сцени» у виборі дій автоматизації](../images/v4/Scenes/automation_scene_action.png)

Автоматизація також може **реагувати на** сцену: у списку тригерів є тригер **Сцена**, тож правило може працювати лише тоді, коли активна певна сцена. Разом із **дією в кінці** сцени (скасування змін, сповіщення або перехід до іншої сцени) це дозволяє сценам автоматично починатися, переходити одна в одну й завершуватися.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Сцени з основним телефоном/клієнтом і годинником

**Поточна активна сцена синхронізується** на всіх ваших спарених пристроях — активуйте її на одному телефоні, і інші теж її покажуть.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Як це працює, див. [Керування «основний телефон ↔ клієнт»](../RemoteFeatures/ClientMasterControl.md).

(scenes-from-watch)=
### З годинника з Wear OS

Сцени доступні на **годиннику з Wear OS** як **плитка «Сцена»**. Перейдіть до плитки **Сцена** гортанням плиток на годиннику (якщо її там ще немає, спочатку додайте її зі списку плиток) і натисніть сцену, яку хочете запустити:

![Плитка «Сцена» на годиннику з Wear OS](../images/v4/Scenes/scene_watch_tile.png)

Плитка має чотири місця. Типово кожне місце **автоматично** заповнюється наступною з ваших увімкнених сцен у тому порядку, який вони мають на телефоні. Щоб вибрати самостійно, **натисніть і утримуйте плитку** та відкрийте її налаштування: для кожного з чотирьох місць ви можете залишити **Автоматично**, закріпити **певну сцену** або вибрати **Немає**, щоб залишити місце порожнім. Місце, закріплене за сценою, яку потім видалили або вимкнули, показує **Недоступно** — виберіть для нього іншу сцену.

Потім годинник показує підтвердження — натисніть **✓**, щоб активувати, або проведіть назад, щоб скасувати:

![Підтвердження сцени на годиннику](../images/v4/Scenes/scene_watch_confirm.png)

Так само, як на клієнті, **основний телефон створює підтвердження та запускає сцену**; годинник лише передає запит (через клієнтський телефон, якщо годинник спарено з клієнтом).

Поки сцена працює — або її банер **Сцену завершено** ще видно на телефоні — плитка показує кнопку **Завершити** з назвою сцени під нею. Натисніть її, щоб завершити активну сцену або прибрати залишений банер — прямо з зап'ястя.

Якщо після поточної сцени запускається інша, плитка також показує кнопку **Пропустити** з назвою наступної сцени під нею. Це ті самі два варіанти, що й на телефоні:

- **Завершити** — активна сцена закінчується. Підтвердження повідомляє, що наступна сцена не почнеться.
- **Пропустити** — активна сцена закінчується, а наступна сцена починається зараз. Підтвердження називає обидві сцени.

[Екран «Статус петлі»](#WearOsSmartwatch-loop-status) на годиннику також показує активну сцену, скільки часу їй залишилося і наступну сцену.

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
