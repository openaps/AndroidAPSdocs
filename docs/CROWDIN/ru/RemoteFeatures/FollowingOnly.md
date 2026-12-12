(following-aaps-no-interaction-with-the-aaps-system)=
# Following only (no remote control)

Кроме многих возможностей удаленного управления _и_ слежения за **AAPS**, описанных в разделе [Удаленное управление AAPS](../RemoteFeatures/RemoteControl.md), сообщество создало несколько дополнительных приложений и устройств, чтобы просто следить за числами (уровнем глюкозы и другой информацией) без взаимодействия с **AAPS**.

Хороший обзор многочисленных вариантов слежения за **AAPS** есть на веб-странице [Nightscout follower](https://nightscout.github.io/nightscout/downloaders/#).

```{contents} Table of contents
:depth: 1
:local: true
```

Наиболее распространенные сценарии сочетания работы **AAPS** с наблюдением приведены ниже.

## Smartphone apps

```{contents} These are some of the main “follower” apps used by **AAPS** users. All of these apps are “free”: 
:depth: 1
:local: true
```

### Dexcom Follow ([Android](https://play.google.com/store/apps/details?id=com.dexcom.follow.region2.mgdl) и [iOS](https://apps.apple.com/fr/app/dexcom-follow-mg-dl-dxcm2/id1032203080))

![изображение](../images/remote_control_and_following/following_dexcom_follow.png)

* Dexcom Follow работает на очень многих телефонах (и Android, и iPhone). Dexcom Follow можно использовать, даже если вы не используете официальное приложение Dexcom для получения данных.

* Многие опекуны знают Dexcom Follow и предпочитают его понятный интерфейс чему-то более сложному.

* Dexcom Follow очень хорошо подходит для учителей, бабушек и дедушек и людей, которые очень мало знают о диабете и уровне сахара. В нем есть настраиваемые оповещения (уровень ГК, какой звук воспроизводить и т. д.). Оповещения могут быть полностью выключены, что очень полезно, если сенсор еще прирабатывается и передает много заниженных значений.

#### Setting up Dexcom Follow: how-to-guide

Если для получения данных сенсора вы используете неофициальное приложение Dexcom BYODA, возможно, вы сможете отправлять приглашения фолловерам прямо из BYODA.

Из сторонних приложений больше нельзя отправлять фолловерам Dexcom приглашения по электронной почте. В xDrip запрос на приглашение просто выдаст сообщение «invite not sent» (приглашение не отправлено).

Нужно установить официальное приложение Dexcom, отправить приглашение, а затем удалить официальное приложение.

Для этого выполните следующие шаги:

1) Установите официальное приложение «Dexcom» на _любой_ смартфон (Android/iPhone); если так удобнее, это может быть телефон фолловера. 2) Войдите c именем пользователя и паролем Dexcom, это те же данные, что и для Dexcom Clarity, если вы уже клиент Dexcom/Clarity. Если у вас нет учетной записи Dexcom, можно создать новый логин.   
3) Пролистайте вводные меню. 4) В разделе код сенсора (sensor code) введите "no code". 5) В разделе «Transmitter SN» (номер трансмиттера) выберите «enter manually» (ввести вручную) и введите любой допустимый код трансмиттера (если знаете, используйте код одного из ваших старых трансмиттеров с истекшим сроком, чтобы он не мешал работе текущего трансмиттера; коды имеют определенный формат из цифр и букв: «NLNNNL», и допустимы только некоторые комбинации, поэтому проще всего взять код, о котором вы точно знаете, что он действителен). 6) Когда приложение начнет искать трансмиттер и сенсор, вы сможете пригласить фолловеров: нажмите три маленькие точки в левом верхнем углу приложения и добавьте нового фолловера. Это можно сделать и тогда, когда один из ваших фолловеров сменил телефон и ему нужно новое приглашение: здесь вы можете удалить его из списка фолловеров и снова отправить приглашение по электронной почте для нового телефона. 7) На телефоне фолловера установите Dexcom Follow, скачав его из App Store (iPhone) или Google Play (Android). Настройте приложение Dexcom Follow и вам будет предложено открыть электронную почту, найти приглашение и стать подписчиком.    
8) Теперь можно удалить официальное приложение Dexcom G6.

Для Dexcom Follow данные сенсора затем экспортируются с телефона с **AAPS** напрямую из BYODA или из xDrip, в зависимости от того, каким приложением вы пользуетесь.


### [Nightguard](https://apps.apple.com/fr/app/nightguard/id1116430352) (iOS)

![изображение](../images/remote_control_and_following/following_nightguard.png)

Достоинства (как указывают пользователи):

* Доступен в [App Store](https://apps.apple.com/us/app/nightguard/id1116430352), простой и удобный интерфейс.

* Чтобы отложить сигналы тревоги на разные периоды от 5 мин до 24 часов, проведите по кнопке или встряхните телефон

* Настраиваемые сигналы тревоги (оповещения о высокой и низкой ГК, о пропущенных значениях, если данных нет 15–45 минут).

* Быстрый рост или падение за 2–5 значений подряд (выбираете вы). Можно также выбрать значения дельты между двумя данными

* Умное откладывание: нет оповещения, если уровень меняется в нужном направлении

* Есть вкладка «Care», которая, похоже, позволяет задать новую временную цель на определенное время, удалить временную цель или ввести углеводы. **AAPS** does not take these changes from Nightscout, so they do not change what **AAPS** does.

Недостатки (по сообщениям пользователей)

* Доступен только для iOS

* Временная цель показывается как 5 ммоль, какой бы уровень временной цели ни был задан

* Никогда не показывает скорость временного базала, хотя показывает TB

### [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) (Android)

![изображение](../images/remote_control_and_following/following_nightwatch.png)


* Nightwatch позиционирует себя как клиент Nightscout и показывает уровень глюкозы пользователя из Nightscout на телефоне или планшете Android.

* Приложение можно скачать из [Google Play](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch), оно показывает данные ГК в реальном времени.

* Пользователь может получать громкие настраиваемые сигналы тревоги о низкой и высокой ГК.

* Данные ГК можно смотреть в ммоль/л или в мг/дл.

* Нужен Android 5.0 или новее.

* У него темный интерфейс, крупные значения и кнопки, он создан для использования ночью.

### xDrip (Android)

xDrip можно использовать как фолловер.

#### С Nightscout

Настройте xDrip как фолловер Nightscout (Nightscout Follower). Вы будете получать ГК и терапию, но не базал.

![изображение](../images/remote_control_and_following/xDrip+_Nightscout_Follower.png)

#### Без Nightscout – xDrip как источник данных ГК

Если источник данных в **AAPS** — xDrip (или если xDrip может также получать ГК из другого приложения, например BYODA, Juggluco, ...), вы можете использовать его на основном телефоне, чтобы передавать данные фолловерам xDrip: ГК, терапию и базальные скорости.

![изображение](../images/remote_control_and_following/xDrip+_Master_Sync.png)

#### Без Nightscout – xDrip с источником данных Companion App

Если источник данных в **AAPS** не xDrip, но xDrip может показывать данные ГК из источника данных Companion App, вы можете использовать его на основном телефоне, чтобы передавать данные фолловерам xDrip: ГК, терапию и базальные скорости.

![изображение](../images/remote_control_and_following/xDrip+_Companion_Sync.png)

### xDrip4iOS (iOS)

![изображение](../images/remote_control_and_following/xdrip4ios.jpg)

xDripSwift появился при переносе исходного приложения xDrip на iOS и развился в «xDrip for iOS», которое пишется как **xDrip4iOS**.

```{admonition} Further detail about how to attempt to obtain the original **xDrip4iOS** app
:class: dropdown
[Группа xDrip4iOS в Facebook](https://www.facebook.com/groups/853994615056838/announcements) — основное место поддержки сообщества для xDrip4iOS и Shuggah. **xDrip4iOS** может подключаться ко многим разным системам CGM и трансмиттерам, показывать значения глюкозы крови, графики и статистику, а также подавать сигналы тревоги. Он также может загружать данные в Nightscout или работать как [приложение-фолловер для Nightscout](https://xdrip4ios.readthedocs.io/en/latest/connect/follower/). 

«Как установить **xDrip4iOS** на iPhone?»
Есть два варианта:

1. Если у вас есть Mac и учетная запись Apple Developer (99 EUR/USD в год), вы можете собрать свой xDrip4iOS, [следуя инструкции](https://xdrip4ios.readthedocs.io/en/latest/install/build/).

Если хотите, вы можете затем стать «релизером» и [поделиться личной сборкой xDrip4iOS в Testflight](https://xdrip4ios.readthedocs.io/en/latest/install/personal_testflight/) с другими людьми (до 100 человек), чтобы помочь им.

2. Вступите в [группу xDrip4iOS в Facebook](https://www.facebook.com/groups/853994615056838/announcements) и прочитайте закрепленные сообщения о текущих способах получить приложение. **Не просите приглашение в приложение** (прочитайте правила группы).
```



![изображение](../images/remote_control_and_following/following_xdrip4ios.png)

«Что такое **Shuggah**?» Группа украинских разработчиков скопировала код проекта xDrip4iOS (он открыт на GitHub) и выпустила его в App Store под бизнес-аккаунтом. Разработчики xDrip4iOS никак не управляют выпуском Shuggah.

[Группа xDrip4iOS в Facebook](https://www.facebook.com/groups/853994615056838/announcements) поддерживает xDrip4iOS и соответствующие приложения для Apple Watch.

### [Sugarmate](https://apps.apple.com/fr/app/sugarmate/id1111093108) (iOS)

![изображение](../images/remote_control_and_following/following_sugarmate.png)

![изображение](../images/remote_control_and_following/following_sugarmate_graph.png)


[Sugarmate](https://sugarmate.io/) можно закачать из App Store. Sugarmate совместим с:
* Apple iPhone (нужна версия ПО 13.0 или новее)
* Apple iPad (нужна версия ПО 13.0 или новее)
* Google Android (сохраните веб-приложение на главный экран)

Пользователи Sugarmate сообщают что приложение совместимо с Apple CarPlay в США для отображения данных гликемии во время вождения. Пока еще не установлено, возможно ли это в странах за пределами США. Если вы знаете об этом больше, добавьте подробности в документацию через [pull request](../SupportingAaps/HowToEditTheDocs.md) — это быстро и просто.


### [Spike](https://spike-app.com/) (iOS)

![изображение](../images/remote_control_and_following/following_spike.png)

Spike can be used as a primary receiver or as a follower app, providing BG, alarms and IOB and more.

Сайт и приложение больше не развиваются. Поддержку можно найти в [Facebook](https://www.facebook.com/groups/1973791946274873) и [Gitter](https://gitter.im/SpikeiOS/Lobby).

## Смарт-часы для **мониторинга AAPS** (все данные профиля или только глюкоза), когда **AAPS** работает на телефоне.

See [here](../Getting-Started/Watches.md).


## Devices for following AAPS

```{contents} Devices include:
:depth: 1
:local: true
```

### M5Stack

![изображение](../images/remote_control_and_following/following_m5stack.png)

M5Stack — это небольшая коробка, которую можно запрограммировать для многих задач. Проект Мартина [M5Stack NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon/wiki) показывает значения глюкозы с сенсора и тренды, IOB и COB. Он находится в пластиковой коробке, оснащен цветным дисплеем, слотом для карт Micro SD, 3 кнопками, динамиком и внутренним аккумулятором. Это отличный монитор уровня сахара, и его довольно легко настроить, если у вас есть учетная запись Nightscout. Обычно его используют через домашний Wi-Fi, но некоторые пользователи сообщают, что используют его как дисплей при езде на мотоцикле, подключив его к точке доступа Wi-Fi телефона.

### SugarPixel

SugarPixel — это устройство для системы вторичного оповещения об уровне глюкозы для приложений Dexcom или Nightscout на смартфоне пользователя. Устройство отображает показания уровня сахара в крови в режиме реального времени. У этого аппаратного монитора CGM есть звуковые оповещения со случайными тонами (очень громкие), вибрация для людей с нарушением слуха, настраиваемые варианты отображения и встроенная поддержка нескольких фолловеров.

![изображение](../images/remote_control_and_following/following_sugarpixel.png)

![изображение](../images/remote_control_and_following/following_sugarpixel_led_display.png)

* SugarPixel имеет несколько вариантов отображения в мг/дл и ммоль/л с цветовой кодировкой значений глюкозы, чтобы подойти под нужды пользователя.
* Стандартный экран показывает ГК, стрелку тренда и дельту. Дельта - это изменение + или - от последнего показания.
* SugarPixel можно настроить для использования при низкой яркости с экраном «BG and Time» (ГК и время), чтобы видеть ГК и текущее время на прикроватной тумбочке.
* Цветной экран SugarPixel использует весь дисплей, чтобы показать один цвет, который соответствует значению ГК. Это позволяет пользователю видеть значения ГК на расстоянии через окно, находясь в бассейне, во дворе или на веранде.
* Экран Big BG (крупная ГК) удобен для тех, кто смотрит на него с прикроватной тумбочки и носит очки или контактные линзы.

### Nightscout Clock на Ulanzi TC001

**Nightscout Clock** — это программа с открытым исходным кодом, которая работает на устройстве **Ulanzi TC001**. Она подключается к серверам Dexcom или к Nightscout и показывает значения сахара крови в реальном времени.

![Слежение с Nightscout Clock](../images/remote_control_and_following/FollowingNightscoutClock.png)

* Часы поддерживают единицы ммоль/л и мг/дл и имеют звуковые сигналы тревоги.
* Доступно несколько вариантов экрана, обзор см. на [Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file#more-information-for-people-who-needs-it).
* Установка и настройка устройства — это всего несколько простых шагов. После настройки для работы нужны только питание и Wi-Fi.
* Устройство Ulanzi TC001 стоит значительно дешевле, чем SugarPixel.
* Программу и инструкции по установке можно найти на [Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file).
* Ее разрабатывает и поддерживает Artiom Kenibasov, поддержка — в [группе AAPS Users в Facebook](https://www.facebook.com/groups/cgminthecloud/posts/8776932509094594/).

### ПК (TeamViewer)
Некоторые пользователи считают, что полнофункциональный инструмент удаленного доступа, такой как [TeamViewer](https://www.teamviewer.com/), может оказаться полезным для удаленного устранения неполадок.
