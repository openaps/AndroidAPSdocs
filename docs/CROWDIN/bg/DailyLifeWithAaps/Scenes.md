(scenes)=
# Сценарии (готови настройки за ситуации)

**Сценарият** е готова настройка с име, която прилага **няколко действия наведнъж** – например сценарий *Сън*, *Физ. активност* или *Болест*, който с едно докосване сменя профила ви, задава временна цел, включва или изключва SMB и добавя бележка в портала за лечения, по желание за определено време.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Какво е сценарий

Вместо да променяте ръчно няколко неща всеки път, когато се повтори една и съща ситуация, вие ги настройвате веднъж като сценарий и го активирате с едно докосване. Един сценарий може да съдържа всяко от тези действия:

- **Смяна на профил** – сменя профила и/или го мащабира с процент (напр. 70 %).
- **Временна цел** – задава временна цел (напр. *Физ. активност*, *Преди хранене* или собствена стойност).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Текущ режим** – сменя режима на кръга (напр. на по-предпазлив режим).
- **Бележка в портала за лечения** – записва събитие (напр. *Физ. активност*, *Болест*), което се вижда на графиката и в Nightscout.

Сценарият има и **продължителност** – фиксирано време (минути/часове/дни) или *Безкрайно (ръчно спиране)* – и **действие при край**, което се изпълнява, когато сценарият приключи: или **известие**, или **преминаване** към друг сценарий (например *Болест → Физ. активност*).

---

## Управление на сценарии

Отворете **Управление → Сценарии**, за да виждате, създавате, редактирате, включвате/изключвате и подреждате сценариите си.

![Екранът за управление на сценарии](../images/v4/Scenes/scenes_list.png)

Всяка карта на сценарий показва:

- **поле за отметка** за включване/изключване на сценария,
- **икона** и **име**,
- обобщение – *„N действия, продължителност“*, и **→ следващия сценарий**, ако след този сценарий следва друг,
- и три бутона: **▶ активиране**, **✏️ редактиране**, **🗑️ изтриване**.

Докоснете бутона **+**, за да създадете нов сценарий.

---

## Създаване или редактиране на сценарий

### Започнете от темплейт

За да **създадете** сценарий, докоснете бутона **+** на екрана „Сценарии“. Първата стъпка е **Стартирай от темплейт**: изберете готов сценарий за честа ситуация – *Физ. активност*, *Болест*, *Болест с повръщане*, *Сън*, *Вечер след физ. активност*, *Преди хранене*, *Алкохол*, *Шофиране*, *Душ*, *Лутеална фаза*, *Горещо време*, *Медицинска процедура* – или започнете от *Празен* сценарий. Всеки темплейт **попълва предварително препоръчаните действия** и можете да промените всичко в следващите стъпки. Например темплейтът *Сън* продължава 8 часа и задава временна цел: той избира вашия шаблон за временна цел *По избор*, ако имате такъв, иначе избирате шаблон в стъпката *Временна цел*.

![„Стартирай от темплейт“ – изберете начална точка](../images/v4/Scenes/templates_picker.png)

След като изберете темплейт, се показва за какво служи – *кога* и *защо* да го използвате – преди да продължите:

![Обяснение на темплейт](../images/v4/Scenes/template_explanation.png)

### Преминете през действията стъпка по стъпка

Останалата част от редактора е кратък съветник **стъпка по стъпка**. Всяка стъпка е един вид действие с превключвател *„Добави … в сценария“* – включете го само за действията, които искате този сценарий да изпълни, а другите оставете изключени.

![Редакторът на сценарии – стъпката „Смяна на профил“](../images/v4/Scenes/scene_editor.png)

Преминете през стъпките с **Напред**/**Назад**: *Смяна на профил*, *Временна цел*, *SMB*, *Текущ режим*, *Портал за лечения*, след това **продължителността**, **действието при край** (известие или преминаване към друг сценарий) и накрая **името и иконата** на сценария. Запишете, когато сте готови. (За да **редактирате** съществуващ сценарий, докоснете неговия бутон **✏️** – отивате направо в тези стъпки.)

Всяка стъпка започва с кратко обяснение какво прави действието. Стъпките изглеждат така, тук с темплейта *Физ. активност*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![Стъпката „Временна цел“](../images/v4/Scenes/scene_editor_step3.png)

**SMB** – включете или изключете SMB, докато сценарият е активен:

![Стъпката „SMB“](../images/v4/Scenes/scene_editor_step4.png)

**Текущ режим** – по желание сменете режима на кръга:

![Стъпката „Текущ режим“](../images/v4/Scenes/scene_editor_step5.png)

**Портал за лечения** – видът на събитието и бележката за запис:

![Стъпката „Портал за лечения“](../images/v4/Scenes/scene_editor_step6.png)

**Продължителност** – колко дълго сценарият остава активен; 0 означава, докато не го прекратите сами:

![Стъпката „Продължителност“](../images/v4/Scenes/scene_editor_step7.png)

**Следващ сценарий** – по желание сценарият, който започва, когато този приключи:

![Стъпката „Следващ сценарий“](../images/v4/Scenes/scene_editor_followup.png)

**Сценарий** – името и иконата. Натиснете **Край**, за да запишете:

![Стъпката за име и икона](../images/v4/Scenes/scene_editor_step9.png)

---

## Активиране на сценарий

Активирайте сценарий от списъка **Сценарии** (бутона **▶**) или от елемента **Сценарии** в долната навигация. В листа **Сценарии** на долната навигация всеки сценарий показва същото обобщение като в списъка със сценарии, а **моливът** в горната част на листа отваря **Управление → Сценарии**, за да създавате или редактирате сценариите си.

![Листът „Сценарии“ в долната навигация](../images/v4/Scenes/scenes_sheet.png)

Ако [защитата при болус](#Preferences-protection) е включена, **AAPS** я изисква, преди да започне или да завърши сценарий. За промяна на сценарий вместо това е нужна [защитата на настройките](#Preferences-settings-protection).

Преди да се приложи каквото и да е, получавате **потвърждение**, което показва точно какво ще направи сценарият, за да можете да го прегледате:

![Потвърждение за активиране на сценарий със списък на действията в него](../images/v4/Scenes/scene_confirmation.png)

Ако след сценария следва друг, потвърждението завършва с **→** и името на следващия сценарий, по същия начин, както е показано в списъка със сценарии.

Когато стартирате сценария от елемента **Сценарии** в долната навигация, потвърждението е по-прост диалог със същия списък с действия. Натиснете **ОК**, за да активирате:

![Потвърждение за сценарий, стартиран от долната навигация](../images/v4/Scenes/scene_confirmation_from_sheet.png)

След като потвърдите, действията се прилагат и **активният сценарий** се показва в горната част на главния екран с бутон **Край на сценарий**. Ако след сценария следва друг, лентата показва и името на следващия сценарий:

![Лентата с активния сценарий на главния екран с бутона „Край на сценарий“](../images/v4/Scenes/scene_active_banner.png)

Действията на сценария остават в сила, докато:

- неговата **продължителност** изтече (изпълнява се **действието при край** – известие или преминаване към следващия сценарий), или
- не докоснете **Край на сценарий**, за да го прекратите ръчно. Ако след сценария следва друг, имате два избора: **Прескочи до** следващия сценарий (активният сценарий приключва и следващият започва веднага) или **Край на сценарий** (активният сценарий приключва и следващият не започва).

Сценарий без следващ сценарий иска само потвърждение:

![Диалог „Край на сценарий“](../images/v4/Scenes/scene_end_dialog.png)

Прекратяването на сценарий **връща** промените, които той е направил (например смяната на профил и временната цел, които е стартирал). Диалогът **Край на сценарий** показва какво ще бъде отменено, например *Изключи временна цел*, *Върни промяната на профил*, *Пусни SMB* или *Изключи смяната на режима*. Записите в портала за лечения, направени от сценария, остават: тогава диалогът показва *Careportal данните няма да се отменят*. Потвърждението пита *Спри сценарий "..." и върни промененото?* и изброява какво ще бъде отменено, по един ред за всяка промяна: например *Изключи временна цел*, *Върни промяната на профил*, *Пусни SMB* или *Изключи смяната на режима*. Бележките от портала за лечения остават: тогава списъкът завършва с *Careportal данните няма да се отменят*. Получавате същото потвърждение, независимо дали прекратявате сценария от лентата на главния екран или от екрана „Сценарии“.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Листът „Сценарии“, докато има активен сценарий](../images/v4/Scenes/scenes_sheet_active.png)

Когато продължителността изтече сама, промените се връщат веднага и лентата се сменя на **Сценарият приключи** с бутон **Откажи**. Затварянето на лентата само я маха от екрана – самият сценарий вече е приключил, затова правилата за автоматизация и следващият сценарий продължават, без да чакат.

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

## Стартиране на сценарии от автоматизация

Сценарият не е задължително да се стартира ръчно – **автоматизацията** може да го стартира вместо вас. Когато добавяте действие към правило за автоматизация (**Управление → Автоматизация**), в списъка с действия има категория **Сценарии**:

- **Стартирай сценарий** – активира сценарий, когато тригерите на правилото се задействат (например в определен час, когато пристигнете някъде или когато глюкозата премине определен праг).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Разреши сценарий** / **Забрани сценарий** – прави сценарий достъпен (или недостъпен), без да го активира.

![Действията „Сценарии“ в списъка с действия на автоматизацията](../images/v4/Scenes/automation_scene_action.png)

Автоматизацията може и да **реагира на** сценарий: в списъка с тригери има тригер **Сценарий**, така че едно правило може да се изпълнява само докато е активен определен сценарий. В комбинация с **действието при край** на сценария (връщане, известие или преминаване към друг сценарий) това позволява сценариите да започват, да продължават един след друг и да приключват автоматично.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Сценарии с главен телефон/клиент и часовник

**Текущият активен сценарий се синхронизира** между всички ваши свързани устройства – активирайте го на един телефон и другите също ще го показват.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Вижте [Контрол главен ↔ клиент](../RemoteFeatures/ClientMasterControl.md), за да разберете как работи това.

(scenes-from-watch)=
### От часовник с Wear OS

Сценариите са достъпни на **часовник с Wear OS** като **плочка „Сценарий“**. Плъзнете до плочката **Сценарий** във въртележката с плочки на часовника (ако я няма, първо я добавете от списъка с плочки) и докоснете сценария, който искате да стартирате:

![Плочката „Сценарий“ на часовник с Wear OS](../images/v4/Scenes/scene_watch_tile.png)

Плочката има четири места. По подразбиране всяко място се попълва **автоматично** със следващия от включените ви сценарии, в реда, в който са на телефона. За да изберете сами, **натиснете продължително плочката** и отворете настройките ѝ: за всяко от четирите места можете да оставите **Автоматично**, да закачите **определен сценарий** или да изберете **Без**, за да оставите мястото празно. Място, закачено за сценарий, който междувременно е изтрит или изключен, показва **Неналично** – изберете друг сценарий за него.

След това часовникът показва потвърждение – докоснете **✓**, за да активирате, или плъзнете назад, за да откажете:

![Потвърждаване на сценарий на часовника](../images/v4/Scenes/scene_watch_confirm.png)

Както при клиента, **главният телефон създава потвърждението и изпълнява сценария**; часовникът само предава заявката (през клиентския телефон, ако часовникът е свързан с клиент).

Докато сценарият работи – или лентата му **Сценарият приключи** все още се показва на телефона – плочката показва бутон **Край** с името на сценария под него. Докоснете го, за да прекратите активния сценарий или да махнете останалата лента – направо от китката си.

Ако след работещия сценарий следва друг, плочката показва и бутон **Пропусни** с името на следващия сценарий под него. Това са същите два избора като на телефона:

- **Край** – активният сценарий приключва. Потвърждението ви казва, че следващият сценарий няма да започне.
- **Пропусни** – активният сценарий приключва и следващият сценарий започва веднага. Потвърждението показва имената на двата сценария.

[Екранът „Статус на кръга“](#WearOsSmartwatch-loop-status) на часовника също показва активния сценарий, оставащото време и следващия сценарий.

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
