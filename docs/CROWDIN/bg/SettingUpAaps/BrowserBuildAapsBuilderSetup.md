(aaps-builder-setup)=

# Страница за настройка на AAPS Builder

Компилирайте собствено приложение **AAPS** в GitHub. Без програми за инсталиране, без терминал. Първия път отнема около 10 мин, след това сами стартирате всяка компилация.

Всяка стъпка е обяснена по-подробно, с екранни снимки, в [Компилиране в браузъра с AAPS Builder](#aaps-builder). Дръжте тази страница отворена в друг раздел.

Бутоните по-долу отварят GitHub в нов раздел на Chrome. За да се върнете към тази страница, докоснете бутона за раздели до адресната лента на Chrome (квадратът с число) и изберете тази страница.

(aaps-builder-setup-step1)=

## Стъпка 1 – Създайте своето частно хранилище за компилиране

Това създава ваше собствено частно копие на AAPS Builder във вашия профил в GitHub: хранилище, в което вече има работния процес за компилиране. Само вие можете да виждате него и приложенията, които то компилира. **Не** е нужно да правите fork на AndroidAPS: изходният код на AAPS се изтегля от официалното хранилище на AndroidAPS при всяка компилация.

<label class="aapsb-label" for="aapsb-user">Your GitHub username</label>
<input class="aapsb-input" type="text" id="aapsb-user" autocomplete="username" spellcheck="false" placeholder="my-github-name" />
<span class="aapsb-msg" id="aapsb-userMsg"></span>

Първо влезте в github.com в този браузър (нямате профил? създайте си безплатно). След това се върнете тук. Използвайте потребителското си име (показано във вашия профил в GitHub), а не имейла си: страницата пита GitHub дали това потребителско име съществува.

<label class="aapsb-label" for="aapsb-repo">Name of your repository</label>
<input class="aapsb-input" type="text" id="aapsb-repo" spellcheck="false" placeholder="my-aaps" />

Оставете предложението. Вече сте създали хранилището си с друго име? Въведете тук точно това име.

```{note}
**Вече имате хранилище на AAPS Builder** (създадено с по-стара версия на тази страница)? Не създавайте ново: въведете тук точното му име, пропуснете бутона по-долу и актуализирайте веднъж работния му процес: вижте **Updating your copy** (актуализиране на вашето копие) в края на тази стъпка. Вашите секрети остават както са.

Ако все пак искате ново хранилище, изберете име, което още нямате, например `my-aaps-2`, и използвайте същото хранилище за ключове в стъпка 2.

Не въвеждайте името на вашия fork на AndroidAPS: един fork е публичен и вече се компилира със собствения си работен процес **AAPS CI**.
```

Your repository:<code class="aapsb-repoUrl"></code>

Проверете това име, преди да използвате бутоните по-долу: страницата запомня името от последното ви посещение.

<a class="aapsb-btn" id="aapsb-createRepo" target="_blank" rel="noopener">Create my private repository</a>

На страницата на GitHub, която се отваря, всичко вече е попълнено: шаблонът `nightscout/aaps-builder`, вашият профил като собственик, името на вашето хранилище и **Private**. Не променяйте нищо и оставете **Include all branches** без отметка.

1. Натиснете зеления бутон **Create repository**.
2. GitHub показва вашето ново хранилище с папка `.github` и файл `README.md`: работният процес за компилиране е в него. Върнете се на тази страница за стъпка 2.

```{admonition} Your new repository is empty (no files)?
:class: warning

То не е създадено от шаблона. Изтрийте го (**Settings** → най-долу на страницата → **Delete this repository**), след това докоснете отново **Create my private repository**.
```

```{admonition} GitHub says "my-aaps already exists in this account"?
:class: tip

Вече имате своето хранилище: затворете раздела с GitHub и продължете с тази страница. Ако ключът ви вече е в него, продължете със [стъпка 4](#aaps-builder-setup-step4). Вижте [отстраняване на неизправности](#aaps-builder-ts-repo-exists).
```

<div class="admonition dropdown">
<p class="admonition-title">Актуализиране на вашето копие (съществуващо хранилище на AAPS Builder)</p>

Стъпките за компилиране се актуализират вместо вас: при всяка компилация вашето хранилище изпълнява версията, издадена от разработчиците на AAPS в nightscout/aaps-builder, и нищо във вашето хранилище не се променя. Заменяте файла с работния процес само когато [Актуализации и промени в документацията](../Maintenance/DocumentationUpdate.md) обяви това (например за нов вариант на компилацията), или веднъж, ако хранилището ви е създадено с по-ранна версия на тази страница или от стария шаблон (template). Вашият секрет `KEYSTORE_SET` остава както е.

1. <a class="aapsb-btn aapsb-secondary" href="https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml" target="_blank" rel="noopener">Open the newest workflow</a>

   На компютър натиснете **иконата за копиране** („Copy raw file“) горе вдясно на файла. На телефон вместо това отворете <a href="https://raw.githubusercontent.com/nightscout/aaps-builder/main/.github/workflows/build.yml" target="_blank" rel="noopener">обикновената текстова версия</a>, задръжте пръст върху текста → **Избиране на всички** (Select all) → **Копиране** (Copy).
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openWorkflowFile" target="_blank" rel="noopener">Open my workflow file</a>

   Отваря `.github/workflows/build.yml` в <code class="aapsb-repoUrl"></code>. Докоснете менюто **⋯** горе вдясно на файла, след това **Edit file… In place** (на компютър натиснете молива).
3. Заменете целия текст с копирания работен процес (на телефон: продължително натискане → **Избиране на всички** (Select all) → **Поставяне** (Paste)), след това натиснете **Commit changes…** два пъти. Първият ред на файла показва неговата версия.

</div>

(aaps-builder-setup-step2)=

## Стъпка 2 – Вашият ключ за подписване

Приложението трябва да бъде подписано с ваш собствен ключ. Винаги използвайте същия ключ, иначе за актуализиране ще трябва да деинсталирате AAPS (и да загубите настройките му). Изберете един от двата раздела.

`````{tab-set}

````{tab-item} I already have a keystore
Например от Android Studio (.jks).

<label class="aapsb-label" for="aapsb-ksFile">Keystore file</label>
<input type="file" id="aapsb-ksFile" accept=".jks,.keystore,.p12,.pfx,application/octet-stream">

<label class="aapsb-label" for="aapsb-ksPass">Keystore password</label>
<input class="aapsb-input" type="password" id="aapsb-ksPass" autocomplete="off">

<label class="aapsb-label" for="aapsb-ksAlias">Key alias</label>
<select class="aapsb-input" id="aapsb-ksAliasSel" hidden></select>
<input class="aapsb-input" type="text" id="aapsb-ksAlias" autocomplete="off" spellcheck="false" placeholder="key0">

<label class="aapsb-check"><input type="checkbox" id="aapsb-samePass" checked> Key password is the same as the keystore password</label>

<div id="aapsb-keyPassWrap" hidden>

<label class="aapsb-label" for="aapsb-keyPass">Key password</label>
<input class="aapsb-input" type="password" id="aapsb-keyPass" autocomplete="off">

</div>

<button class="aapsb-btn" type="button" id="aapsb-haveGo">Check and continue</button> <span class="aapsb-msg" id="aapsb-haveMsg"></span>
````

````{tab-item} Create a new key
Компилирате AAPS за първи път? Тук във вашия браузър се създава нов ключ. Нищо не се изпраща никъде.

<label class="aapsb-label" for="aapsb-newPass">Choose a password (at least 8 characters, no accented letters)</label>
<input class="aapsb-input" type="password" id="aapsb-newPass" autocomplete="new-password">

<label class="aapsb-label" for="aapsb-newPass2">Repeat the password</label>
<input class="aapsb-input" type="password" id="aapsb-newPass2" autocomplete="new-password">

<button class="aapsb-btn" type="button" id="aapsb-newGo">Create key</button> <span class="aapsb-msg" id="aapsb-newMsg"></span>

<div class="aapsb-box" id="aapsb-backupBox" hidden>

**Запазете резервно копие на ключа си!**

Изтеглете файла. Пазете тези три неща заедно, на сигурно място извън телефона (например във вашето собствено облачно пространство):

- файла `aaps-keystore.jks`
- вашата парола
- псевдонима (alias) на ключа: **`key0`**

И трите ще ви трябват, ако някога компилирате AAPS по друг начин, например с Android Studio.

<button class="aapsb-btn" type="button" id="aapsb-downloadKs">Download backup (aaps-keystore.jks)</button>

</div>
````

`````
(aaps-builder-setup-step3)=
## Стъпка 3 – Дайте ключа на вашето хранилище
<span id="aapsb-s3wait">Finish step 2 first.</span>

1. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets" target="_blank" rel="noopener">Open the secrets page</a>

   Opens: <code class="aapsb-repoUrl"></code>

   Getting "Page not found" (404)? Първо проверете дали сте влезли в github.com в този браузър: GitHub показва 404 за частни хранилища, когато не сте влезли. В противен случай потребителското име или името на хранилището в стъпка 1 не съвпада с вашето хранилище: проверете ги в github.com и ги въведете в стъпка 1.
2. Tap "Copy name", then paste it into the small "Name" field: `KEYSTORE_SET`

<button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="name">Copy name</button>
3. Tap "Copy secret", then paste the long code into the big "Secret" box: <code id="aapsb-secretPreview"></code>

<button class="aapsb-btn" type="button" data-aapsb-copy="secret">Copy secret</button>
<span class="aapsb-msg" id="aapsb-copyMsg"></span>
The secret is a very long code (thousands of characters), NOT the word KEYSTORE_SET. Първо копирайте и поставете името, след това дългия код. 4. Докоснете „Add secret“. Готово – никога повече не е нужно да правите това.
(aaps-builder-setup-step4)=
## Стъпка 4 – Компилирайте приложението

1. <a class="aapsb-btn" id="aapsb-openActions" target="_blank" rel="noopener">Open the build page</a>

   Отваря: <code class="aapsb-repoUrl"></code>

   Получавате „Page not found“ (404)? Първо проверете дали сте влезли в github.com в този браузър: GitHub показва 404 за частни хранилища, когато не сте влезли. В противен случай потребителското име или името на хранилището в стъпка 1 не съвпада с вашето хранилище: проверете ги в github.com и ги въведете в стъпка 1. Вместо това се отвори приложението GitHub? Докоснете „RUN WORKFLOW“, проверете версията и варианта и докоснете отново „RUN WORKFLOW“. Ако приложението все още показва „Nothing to see here“, дръпнете списъка надолу, за да видите компилацията си.
2. Ако бъдете попитани, натиснете зеления бутон, за да разрешите работните процеси (workflows).
Списъкът с работни процеси показва два елемента: използвайте „Build AAPS“. Игнорирайте „AAPS Builder“: той съдържа стъпките за компилиране и няма бутон „Run workflow“.
3. Натиснете „Run workflow“, след това зеления бутон „Run workflow“. „latest“ компилира най-новата версия на AAPS. ***съвет:*** *можете да компилирате друга версия, като въведете името на нейния [таг](https://github.com/nightscout/AndroidAPS/tags) вместо „latest“*
4. Изчакайте около 15–30 мин. Зелена отметка означава, че компилацията е готова.
Искате имейл, когато компилацията е готова? GitHub ви изпраща имейл само когато компилацията е неуспешна. За да получавате имейл и при успех: в github.com отворете профилната си снимка → Settings → Notifications → System → Actions и махнете отметката от „Only notify for failed workflows“.

```{admonition} No "Build AAPS" / "Run workflow" button?
:class: warning

1. Отворете хранилището си и проверете дали в него има папка `.github` с файла `workflows/build.yml`. Ако хранилището е празно, то не е създадено от шаблона: изтрийте го (**Settings** → най-долу на страницата → **Delete this repository**) и направете отново [стъпка 1](#aaps-builder-setup-step1) с бутона.
2. Файлът е там, но GitHub показва „This workflow does not exist“: вижте [отстраняване на неизправности](#aaps-builder-ts-workflow-not-found).
3. Отворете раздела Actions. Ако пише, че работните процеси са изключени, натиснете зеления бутон, за да ги разрешите. След това натиснете „Build AAPS“ в списъка.
```

(aaps-builder-setup-step5)=

## Стъпка 5 – Инсталиране на телефона

```{admonition} Before every update: back up your settings!
:class: warning

1. В AAPS: Поддръжка → Експорт настройки. (Правете това редовно във всеки случай, например след промяна на профила или веднъж месечно.)
2. Копирайте експортирания файл ИЗВЪН телефона, например в Google Drive или Dropbox. Резервно копие, което е само на телефона, се губи заедно с телефона.
3. Пазете там и APK файловете, и няколко по-стари експорта. Тогава винаги можете да се върнете назад.

[Как се експортират настройките](#ExportImportSettings-Settings-Export) · [Често задавани въпроси за AAPS: как да организирате резервните копия](#FAQ-organize-backups)
```

1. Отворете тази страница на телефона си, в уеб браузъра (Chrome). Влезте в github.com, ако бъдете помолени.
2. <a class="aapsb-btn aapsb-secondary" id="aapsb-openRuns" target="_blank" rel="noopener">Open my builds</a>

   Вместо това се отвори приложението GitHub? То не може да изтегля компилации. В приложението отворете най-новата компилация и докоснете „Artifacts ↗“ или докоснете иконата за споделяне и изберете Chrome (или „Copy link“, след това поставете връзката в адресната лента на Chrome). Продължете в Chrome.

   Получавате „Page not found“ (404)? Първо проверете дали сте влезли в github.com в този браузър: GitHub показва 404 за частни хранилища, когато не сте влезли. В противен случай потребителското име или името на хранилището в стъпка 1 не съвпада с вашето хранилище: проверете ги в github.com и ги въведете в стъпка 1.

   За да спрете отварянето на връзки към GitHub в приложението: Android Настройки (Settings) → Приложения (Apps) → GitHub → Отваряне по подразбиране (Open by default) → изключете „Отваряне на поддържаните връзки“ (Open supported links).
3. Докоснете най-новата компилация със зелена отметка ✅.
4. Превъртете надолу до обобщението на компилацията и докоснете голямата връзка „📱 Download AAPS …“ (или превъртете по-надолу до „Artifacts“ и докоснете aaps-….apk). Превъртайте с пръст върху текста, а не върху диаграмата със стъпките на компилацията.
5. Когато изтеглянето приключи, докоснете файла и изберете Инсталиране (Install). Ако бъдете попитани, разрешете инсталирането на приложения от този източник.
6. aaps-wear-….apk е за смарт часовник. Пропуснете го, ако не използвате смарт часовник.

APK файлът не се показва под „Code“ във вашето хранилище, а само на страницата на компилацията. Той се пази 14 дни.

Нова версия на AAPS? Направете резервно копие на настройките си, след това я компилирайте със [стъпка 4](#aaps-builder-setup-step4). Вашето хранилище никога не компилира нищо само.

(aaps-builder-setup-step6)=

## Стъпка 6 – По избор: получаване на приложението в Google Drive

Искате APK файлът да се появява във вашия Google Drive (където се пази завинаги)? Добавете още един секрет – GDRIVE_OAUTH2. Тази страница го получава от Google вместо вас. Тогава AAPS може да вижда и променя само файловете, които сам създава във вашия Google Drive, и нищо друго.

1. <a class="aapsb-btn" id="aapsb-googleAuth" target="_blank" rel="noopener">Connect Google Drive</a>

   Google се отваря в нов раздел. Изберете своя профил в Google и разрешете на AAPS да вижда и променя собствените си файлове. Ако Google каже, че приложението не е потвърдено, докоснете „Advanced“ (разширени), след това „Go to …“ (към …).
2. След това новият раздел показва грешка, например **„This site can't be reached“** или **„127.0.0.1 refused to connect“**. **Това е очаквано.** Отговорът на Google е в адреса на този раздел.

   Докоснете адресната лента на този раздел, след това иконата за копиране до адреса (на компютър: изберете целия адрес и го копирайте). Той започва с `http://127.0.0.1:47913/`. Върнете се на тази страница до няколко минути: отговорът е валиден само за кратко време.
3. <label class="aapsb-label" for="aapsb-googleUrl">Paste the copied address here</label> <input class="aapsb-input" type="url" id="aapsb-googleUrl" autocomplete="off" spellcheck="false" placeholder="http://127.0.0.1:47913/aaps-builder?…" /> <button class="aapsb-btn" type="button" id="aapsb-googleGo">Get GDRIVE_OAUTH2</button> <span class="aapsb-msg" id="aapsb-googleMsg"></span>

<div id="aapsb-gdriveReady" hidden>

4. <a class="aapsb-btn aapsb-secondary" id="aapsb-openSecrets2" target="_blank" rel="noopener">Open the secrets page</a>

   Отваря: <code class="aapsb-repoUrl"></code>

   Получавате „Page not found“ (404)? Първо проверете дали сте влезли в github.com в този браузър: GitHub показва 404 за частни хранилища, когато не сте влезли. В противен случай потребителското име или името на хранилището в стъпка 1 не съвпада с вашето хранилище: проверете ги в github.com и ги въведете в стъпка 1.
5. Докоснете „Copy name“, след това поставете името в малкото поле „Name“: `GDRIVE_OAUTH2` <button class="aapsb-btn aapsb-secondary" type="button" data-aapsb-copy="gdrive">Copy name</button>
6. Докоснете „Copy secret“, след това поставете кода в голямото поле „Secret“: <code id="aapsb-gdrivePreview"></code> <button class="aapsb-btn" type="button" data-aapsb-copy="gdriveValue">Copy secret</button> <span class="aapsb-msg" id="aapsb-gdriveCopyMsg"></span>
7. Докоснете „Add secret“.

</div>

```{admonition} Already have a GDRIVE_OAUTH2 value?
:class: dropdown

Стойност от подготвителната страница на AAPS за другия метод за компилиране в браузъра също работи: отворете страницата със секретите, добавете името `GDRIVE_OAUTH2` и поставете вашата стойност. Вижте [Запазване на компилациите в Google Drive](#aaps-builder-google-drive).
```

От следващата компилация APK файловете се запазват и в Google Drive, в папката AAPS/&lt;version&gt;.

Ако не компилирате 6 месеца или смените паролата си за Google, Google спира достъпа. Тогава компилацията ще ви каже това: направете тази стъпка отново.

----

Всичко на тази страница работи във вашия браузър. Вашият ключ и паролите никога не се изпращат никъде, освен там, където сами ги поставите. Към GitHub се изпраща само вашето потребителско име в GitHub, за да се провери дали съществува. В стъпка 6 отговорът на Google се изпраща само към Google, за да се получи GDRIVE_OAUTH2. Работният процес за компилиране се поддържа от разработчиците на AAPS в [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) и се основава на AAPS Builder (AGPL-3.0).

<div id="aapsb-msgs" hidden>

- <span data-aapsb-msg="copied">Дългият код е копиран: поставете го в голямото поле „Secret“, след това докоснете „Add secret“.</span>
- <span data-aapsb-msg="copiedName">Името е копирано: поставете го в малкото поле „Name“.</span>
- <span data-aapsb-msg="userOk">✓ Потребителят в GitHub е намерен.</span>
- <span data-aapsb-msg="userBad">✗ Няма потребител в GitHub с това име. Използвайте потребителското си име (показано във вашия профил в GitHub), а не имейла си.</span>
- <span data-aapsb-msg="copiedShort">Копирано ✓</span>
- <span data-aapsb-msg="needUser">Първо въведете потребителското си име в GitHub в стъпка 1.</span>
- <span data-aapsb-msg="errPipe">Паролите и псевдонимът не могат да съдържат знака |</span>
- <span data-aapsb-msg="errNoFile">Изберете файла на хранилището за ключове.</span>
- <span data-aapsb-msg="errEmpty">Попълнете паролата и псевдонима.</span>
- <span data-aapsb-msg="errPass">Грешна парола за хранилището за ключове.</span>
- <span data-aapsb-msg="errKeyPass">Грешна парола за ключа.</span>
- <span data-aapsb-msg="errAlias">Псевдонимът не е намерен в хранилището за ключове. Налични: {aliases}</span>
- <span data-aapsb-msg="errFormat">Това не прилича на файл на хранилище за ключове.</span>
- <span data-aapsb-msg="okHave">Хранилището за ключове е наред! Продължете със стъпка 3.</span>
- <span data-aapsb-msg="okHaveUnchecked">Хранилището за ключове е прочетено. Паролата ще бъде проверена, когато компилирате. Продължете със стъпка 3.</span>
- <span data-aapsb-msg="errShort">Паролата трябва да е поне 8 знака.</span>
- <span data-aapsb-msg="errAscii">Използвайте само a–z, A–Z, 0–9 и символи като ! ? # – без интервали, без букви с ударения и без |</span>
- <span data-aapsb-msg="errMatch">Паролите не съвпадат.</span>
- <span data-aapsb-msg="working">Създаване на ключ…</span>
- <span data-aapsb-msg="okNew">Ключът е създаден. Изтеглете резервното копие по-долу, след това продължете със стъпка 3.</span>
- <span data-aapsb-msg="gNoUrl">Първо поставете целия адрес от раздела на Google.</span>
- <span data-aapsb-msg="gNoCode">В този адрес няма отговор от Google. Копирайте целия адрес на раздела, който показва грешката (адресът започва с http://127.0.0.1:47913/)</span>
- <span data-aapsb-msg="gDenied">Достъпът до Google не беше разрешен. Докоснете отново „Connect Google Drive“ и разрешете достъпа.</span>
- <span data-aapsb-msg="gOldUrl">Този адрес е от по-стар опит. Докоснете отново „Connect Google Drive“ и използвайте новия адрес.</span>
- <span data-aapsb-msg="gWorking">Изпращане на заявка към Google…</span>
- <span data-aapsb-msg="gFailed">Google не го прие ({error}). Отговорът е валиден само няколко минути и само веднъж: докоснете отново „Connect Google Drive“.</span>
- <span data-aapsb-msg="gNoRefresh">Google не изпрати дълготраен достъп. Докоснете отново „Connect Google Drive“.</span>
- <span data-aapsb-msg="gOk">GDRIVE_OAUTH2 е готов. Добавете го като секрет по-долу.</span>
- <span data-aapsb-msg="gCopied">Кодът е копиран: поставете го в голямото поле „Secret“, след това докоснете „Add secret“.</span>

</div>

<style>
  .rst-content .aapsb-label { display: block; font-weight: 700; margin: 14px 0 4px; }
  .rst-content .aapsb-input { display: block; width: 100%; max-width: 480px; padding: 8px 10px; font: inherit; border: 1px solid #ccc; border-radius: 4px; }
  .rst-content .aapsb-check { display: flex; gap: 8px; align-items: center; margin-top: 10px; }
  .rst-content .aapsb-btn, .rst-content a.aapsb-btn:visited {
    display: inline-block; margin: 4px 0; padding: 8px 16px; border-radius: 4px; border: 1px solid #2980b9; cursor: pointer;
    background: #2980b9; color: #fff; font: inherit; font-weight: 700; text-decoration: none;
  }
  .rst-content .aapsb-btn:hover { background: #1f6391; color: #fff; }
  .rst-content .aapsb-btn.aapsb-secondary, .rst-content a.aapsb-btn.aapsb-secondary:visited { background: transparent; color: #2980b9; }
  .rst-content .aapsb-btn.aapsb-secondary:hover { background: #e7f2fa; }
  .rst-content .aapsb-btn:disabled { opacity: .45; cursor: not-allowed; }
  .rst-content .aapsb-msg { display: inline-block; margin-left: 6px; }
  .rst-content .aapsb-msg.ok { color: #1a7f37; } .rst-content .aapsb-msg.err { color: #cf222e; } .rst-content .aapsb-msg.warn { color: #9a6700; }
  .rst-content .aapsb-box { background: #e7f2fa; border-radius: 4px; padding: 12px 14px; margin: 12px 0; }
  .rst-content section.aapsb-done > h2::after { content: " ✓"; color: #1a7f37; }
  .rst-content [hidden] { display: none !important; }
</style>

<script src="../_static/aaps-builder/aaps-builder.forge.min.js"></script>
<script>
// AAPS Builder setup page logic. Walks the user through creating a private copy of the
// github.com/nightscout/aaps-builder template (the build workflow is in it) and creating the
// KEYSTORE_SET secret. The repository then builds AAPS from the official source,
// github.com/nightscout/AndroidAPS, with GitHub Actions.
//
// The keystore and passwords never leave this browser. The only requests are asking GitHub's
// public API whether the typed username exists (only the name is sent) and, in the optional
// Google Drive step, sending Google's one-time answer to Google's token endpoint. The page's
// Content-Security-Policy (set in docs/shared.conf.py) allows only the AAPS documentation site
// itself, https://api.github.com and https://oauth2.googleapis.com/token.
//
// Based on AAPS Builder by the AAPS Builder authors (github.com/dio99/aaps-builder), GNU Affero
// General Public License v3.0 (AGPL-3.0). Modified for the AAPS documentation: texts in the page
// so they can be translated, workflow maintained in github.com/nightscout/aaps-builder.
// Vendor library: _static/aaps-builder/aaps-builder.forge.min.js = node-forge 1.3.1
// (BSD-3-Clause or GPL-2.0), https://github.com/digitalbazaar/forge, the unmodified
// dist/forge.min.js of the npm package node-forge@1.3.1.
(() => {
  const TEMPLATE = { owner: 'nightscout', name: 'aaps-builder' };
  const REPO_NAME = 'my-aaps';
  const WORKFLOW_PATH = '.github/workflows/build.yml';       // where the template puts it

  const $ = id => document.getElementById('aapsb-' + id);
  // The texts are in the page (hidden list above), so they are translated with it.
  const M = {};
  document.querySelectorAll('[data-aapsb-msg]').forEach(el => { M[el.dataset.aapsbMsg] = el.textContent.trim(); });
  const t = (key, vars = {}) => M[key].replace(/\{(\w+)\}/g, (all, k) => k in vars ? vars[k] : all);
  const store = {
    get: k => { try { return localStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { localStorage.setItem(k, v); } catch {} }
  };
  const done = step => { const el = document.getElementById('aaps-builder-setup-step' + step); if (el) el.closest('section').classList.add('aapsb-done'); };

  // ---------- step 1: links ----------
  const userInput = $('user');
  userInput.value = store.get('ghUser') || '';
  const user = () => userInput.value.trim().replace(/^@/, '');
  const repoInput = $('repo');
  repoInput.value = store.get('ghRepo') || REPO_NAME;
  const repo = () => repoInput.value.trim() || REPO_NAME;

  const LINKS = [
    ['openWorkflowFile', '/blob/HEAD/' + WORKFLOW_PATH],
    ['openSecrets', '/settings/secrets/actions/new'],
    ['openSecrets2', '/settings/secrets/actions/new'],
    ['openActions', '/actions/workflows/build.yml'],
    ['openRuns', '/actions/workflows/build.yml']
  ];

  function updateLinks() {
    const u = user();
    store.set('ghUser', u);
    store.set('ghRepo', repo());
    // GitHub's own "Use this template" page, with its documented prefill parameters: the copy is
    // private and contains the build workflow. owner=@me is the signed-in user.
    const p = new URLSearchParams({ template_owner: TEMPLATE.owner, template_name: TEMPLATE.name,
                                    owner: '@me', name: repo(), visibility: 'private' });
    $('createRepo').href = 'https://github.com/new?' + p;
    document.querySelectorAll('.aapsb-repoUrl').forEach(el => { el.textContent = `github.com/${u || '…'}/${repo()}`; });
    const base = `https://github.com/${encodeURIComponent(u)}/${encodeURIComponent(repo())}`;
    for (const [id, path] of LINKS) $(id).href = u ? base + path : '#aaps-builder-setup-step1';
  }
  userInput.addEventListener('input', updateLinks);
  // Check that the username exists (GitHub's public API, sends only the name)
  let userTimer;
  async function checkUser() {
    const u = user();
    if (!u) { $('userMsg').textContent = ''; return; }
    try {
      const r = await fetch(`https://api.github.com/users/${encodeURIComponent(u)}`);
      if (u !== user()) return;
      if (r.status === 200) msg('userMsg', t('userOk'), 'ok');
      else if (r.status === 404) msg('userMsg', t('userBad'), 'err');
      else $('userMsg').textContent = '';
    } catch { $('userMsg').textContent = ''; }
  }
  userInput.addEventListener('input', () => { clearTimeout(userTimer); userTimer = setTimeout(checkUser, 600); });
  repoInput.addEventListener('input', updateLinks);
  for (const [id] of LINKS) {
    $(id).addEventListener('click', e => { if (!user()) { e.preventDefault(); userInput.focus(); alert(t('needUser')); } });
  }
  $('createRepo').addEventListener('click', () => done(1));

  // ---------- helpers ----------
  const utf8 = s => new TextEncoder().encode(s);
  function bytesToB64(bytes) {
    let s = '';
    for (let i = 0; i < bytes.length; i += 0x8000) s += String.fromCharCode.apply(null, bytes.subarray(i, i + 0x8000));
    return btoa(s);
  }
  const binStrToBytes = s => Uint8Array.from(s, c => c.charCodeAt(0));
  const sha1 = async (...parts) => {
    const all = new Uint8Array(parts.reduce((n, p) => n + p.length, 0));
    let o = 0; for (const p of parts) { all.set(p, o); o += p.length; }
    return new Uint8Array(await crypto.subtle.digest('SHA-1', all));
  };
  const eq = (a, b) => a.length === b.length && a.every((v, i) => v === b[i]);
  // JKS uses the password as UTF-16BE bytes
  const utf16be = s => { const b = new Uint8Array(s.length * 2); for (let i = 0; i < s.length; i++) { b[2*i] = s.charCodeAt(i) >> 8; b[2*i+1] = s.charCodeAt(i) & 255; } return b; };

  async function copyText(text) {
    try { await navigator.clipboard.writeText(text); }
    catch {
      const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta);
      ta.select(); document.execCommand('copy'); ta.remove();
    }
  }
  function msg(id, text, cls) { const el = $(id); el.className = 'aapsb-msg ' + cls; el.textContent = text; }

  // Step 3 stays hidden until the key is ready. It is a plain list, not a <div>: Crowdin breaks a list
  // in a <div> that stands directly after a heading.
  const step3List = $('openSecrets').closest('ol');
  if (step3List) step3List.hidden = true;

  let secretValue = null;
  function setSecret(ksBytes, storePass, alias, keyPass) {
    const raw = [bytesToB64(ksBytes), storePass, alias, keyPass].join('|');
    secretValue = bytesToB64(utf8(raw));
    $('secretPreview').textContent = secretValue.slice(0, 16) + '…';
    done(2);
    $('s3wait').hidden = true;
    if (step3List) step3List.hidden = false;
  }

  // ---------- step 2a: existing keystore ----------
  function parseJks(bytes) {
    const v = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength);
    if (v.getUint32(0) !== 0xFEEDFEED) return null;
    let o = 12; const n = v.getUint32(8); const entries = [];
    const readUtf = () => { const len = v.getUint16(o); o += 2; const s = new TextDecoder().decode(bytes.subarray(o, o + len)); o += len; return s; };
    const skipCert = () => { if (v.getUint32(4) === 2) readUtf(); const len = v.getUint32(o); o += 4 + len; };
    for (let i = 0; i < n; i++) {
      const tag = v.getUint32(o); o += 4;
      const alias = readUtf(); o += 8;
      if (tag === 1) {
        const len = v.getUint32(o); o += 4;
        const key = bytes.subarray(o, o + len); o += len;
        const chain = v.getUint32(o); o += 4;
        for (let c = 0; c < chain; c++) skipCert();
        entries.push({ alias, key });
      } else { skipCert(); }
    }
    return { entries, body: bytes.subarray(0, o), digest: bytes.subarray(o, o + 20) };
  }

  // Sun JKS KeyProtector: verify key password without fully decrypting
  async function jksKeyPassOk(encKeyInfo, pass) {
    // EncryptedPrivateKeyInfo: SEQ { AlgId, OCTET STRING data }
    const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, encKeyInfo)));
    const data = binStrToBytes(asn.value[1].value);
    const salt = data.subarray(0, 20), enc = data.subarray(20, data.length - 20), check = data.subarray(data.length - 20);
    const pw = utf16be(pass);
    const plain = new Uint8Array(enc.length);
    let d = salt;
    for (let off = 0; off < enc.length; off += 20) {
      d = await sha1(pw, d);
      for (let j = 0; j < 20 && off + j < enc.length; j++) plain[off + j] = enc[off + j] ^ d[j];
    }
    return eq(await sha1(pw, plain), check);
  }

  let haveBytes = null, haveKind = null, haveJks = null;
  $('ksFile').addEventListener('change', async () => {
    const f = $('ksFile').files[0]; $('haveMsg').textContent = '';
    if (!f) return;
    haveBytes = new Uint8Array(await f.arrayBuffer());
    haveJks = null; haveKind = null;
    try { haveJks = parseJks(haveBytes); } catch { haveJks = null; }
    if (haveJks) {
      haveKind = 'jks';
      const sel = $('ksAliasSel');
      sel.innerHTML = '';
      haveJks.entries.forEach(e => sel.add(new Option(e.alias, e.alias)));
      if (haveJks.entries.length > 0) {
        sel.hidden = false; $('ksAlias').hidden = true; $('ksAlias').value = haveJks.entries[0].alias;
        sel.onchange = () => { $('ksAlias').value = sel.value; };
      }
    } else if (haveBytes[0] === 0x30) {
      haveKind = 'p12';
      $('ksAliasSel').hidden = true; $('ksAlias').hidden = false;
    } else {
      msg('haveMsg', t('errFormat'), 'err');
    }
  });
  $('samePass').addEventListener('change', () => { $('keyPassWrap').hidden = $('samePass').checked; });

  $('haveGo').addEventListener('click', async () => {
    const pass = $('ksPass').value, alias = $('ksAlias').value.trim();
    const keyPass = $('samePass').checked ? pass : $('keyPass').value;
    if (!haveBytes) return msg('haveMsg', t('errNoFile'), 'err');
    if (!haveKind) return msg('haveMsg', t('errFormat'), 'err');
    if (!pass || !alias || !keyPass) return msg('haveMsg', t('errEmpty'), 'err');
    if ([pass, alias, keyPass].some(s => s.includes('|'))) return msg('haveMsg', t('errPipe'), 'err');

    try {
      if (haveKind === 'jks') {
        const d = await sha1(utf16be(pass), utf8('Mighty Aphrodite'), haveJks.body);
        if (!eq(d, haveJks.digest)) return msg('haveMsg', t('errPass'), 'err');
        const entry = haveJks.entries.find(e => e.alias.toLowerCase() === alias.toLowerCase());
        if (!entry) return msg('haveMsg', t('errAlias', { aliases: haveJks.entries.map(e => e.alias).join(', ') }), 'err');
        if (!(await jksKeyPassOk(entry.key, keyPass))) return msg('haveMsg', t('errKeyPass'), 'err');
        setSecret(haveBytes, pass, entry.alias, keyPass);
        return msg('haveMsg', t('okHave'), 'ok');
      }
      // PKCS12
      let p12;
      try {
        const asn = forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, haveBytes)));
        p12 = forge.pkcs12.pkcs12FromAsn1(asn, pass);
      } catch (e) {
        if (/password|MAC/i.test(String(e && e.message))) return msg('haveMsg', t('errPass'), 'err');
        // Could not parse locally; let the build validate it
        setSecret(haveBytes, pass, alias, keyPass);
        return msg('haveMsg', t('okHaveUnchecked'), 'warn');
      }
      const names = [...new Set(p12.safeContents.flatMap(sc => sc.safeBags.flatMap(b => (b.attributes.friendlyName || []))))];
      if (names.length && !names.some(n => n.toLowerCase() === alias.toLowerCase())) {
        return msg('haveMsg', t('errAlias', { aliases: names.join(', ') }), 'err');
      }
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHave'), 'ok');
    } catch (e) {
      console.error(e);
      setSecret(haveBytes, pass, alias, keyPass);
      msg('haveMsg', t('okHaveUnchecked'), 'warn');
    }
  });

  // ---------- step 2b: new keystore ----------
  // Use the browser's cryptographic RNG for everything forge needs (salts, IVs, serial)
  forge.random.getBytesSync = n => String.fromCharCode.apply(null, crypto.getRandomValues(new Uint8Array(n)));
  forge.random.getBytes = (n, cb) => cb ? cb(null, forge.random.getBytesSync(n)) : forge.random.getBytesSync(n);
  let newKsBytes = null;
  $('newGo').addEventListener('click', async () => {
    const p1 = $('newPass').value, p2 = $('newPass2').value;
    if (p1.length < 8) return msg('newMsg', t('errShort'), 'err');
    if (p1 !== p2) return msg('newMsg', t('errMatch'), 'err');
    if (!/^[\x21-\x7e]+$/.test(p1) || p1.includes('|')) return msg('newMsg', t('errAscii'), 'err');
    $('newGo').disabled = true;
    msg('newMsg', t('working'), '');
    try {
      const kp = await crypto.subtle.generateKey(
        { name: 'RSASSA-PKCS1-v1_5', modulusLength: 2048, publicExponent: new Uint8Array([1, 0, 1]), hash: 'SHA-256' },
        true, ['sign', 'verify']);
      const pkcs8 = new Uint8Array(await crypto.subtle.exportKey('pkcs8', kp.privateKey));
      const key = forge.pki.privateKeyFromAsn1(forge.asn1.fromDer(forge.util.createBuffer(String.fromCharCode.apply(null, pkcs8))));
      const cert = forge.pki.createCertificate();
      cert.publicKey = forge.pki.setRsaPublicKey(key.n, key.e);
      cert.serialNumber = '01' + forge.util.bytesToHex(forge.random.getBytesSync(8));
      cert.validity.notBefore = new Date();
      cert.validity.notAfter = new Date(); cert.validity.notAfter.setFullYear(cert.validity.notBefore.getFullYear() + 50);
      const subject = [{ name: 'commonName', value: 'AAPS' }];
      cert.setSubject(subject); cert.setIssuer(subject);
      cert.sign(key, forge.md.sha256.create());
      const asn = forge.pkcs12.toPkcs12Asn1(key, [cert], p1, { algorithm: '3des', friendlyName: 'key0', generateLocalKeyId: true });
      newKsBytes = binStrToBytes(forge.asn1.toDer(asn).getBytes());
      setSecret(newKsBytes, p1, 'key0', p1);
      $('backupBox').hidden = false;
      msg('newMsg', t('okNew'), 'ok');
    } catch (e) {
      console.error(e);
      msg('newMsg', String(e), 'err');
      $('newGo').disabled = false;
    }
  });
  $('downloadKs').addEventListener('click', () => {
    const a = document.createElement('a');
    a.href = URL.createObjectURL(new Blob([newKsBytes], { type: 'application/octet-stream' }));
    a.download = 'aaps-keystore.jks';
    a.click();
    setTimeout(() => URL.revokeObjectURL(a.href), 1000);
  });

  // ---------- step 6: Google Drive access (GDRIVE_OAUTH2) ----------
  // The same Google OAuth client, scope and PKCE flow as the AAPS preparation page
  // (github.com/nightscout/aaps-ci-preparation), so the build workflow reads the value the same
  // way: base64(client_id|refresh_token). Google sends the browser to a loopback address where
  // nothing listens: the tab shows an error, but its address holds the answer. The user copies that
  // address here, and this page sends the code to Google's token endpoint, and nowhere else.
  // The PKCE verifier stays in this tab, so the code is useless to anything else that sees it.
  const GOOGLE_CLIENT_ID = '705061051276-5ssikkg2ag39l7hj9t63saq549n3s2n5.apps.googleusercontent.com';
  const GOOGLE_REDIRECT = 'http://127.0.0.1:47913/aaps-builder';
  const session = {
    get: k => { try { return sessionStorage.getItem(k); } catch { return null; } },
    set: (k, v) => { try { sessionStorage.setItem(k, v); } catch {} }
  };
  const randomHex = n => [...crypto.getRandomValues(new Uint8Array(n))].map(b => b.toString(16).padStart(2, '0')).join('');
  const b64url = bytes => bytesToB64(bytes).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

  // The link is ready before the tap, so the browser opens it as a normal link and does not
  // block it as a pop-up.
  async function setGoogleLink(verifier, state) {
    const challenge = b64url(new Uint8Array(await crypto.subtle.digest('SHA-256', utf8(verifier))));
    const p = new URLSearchParams({
      client_id: GOOGLE_CLIENT_ID, redirect_uri: GOOGLE_REDIRECT, response_type: 'code',
      scope: 'https://www.googleapis.com/auth/drive.file', access_type: 'offline',
      // consent: Google sends a refresh token only when the user is asked, also after an earlier grant
      prompt: 'consent', code_challenge_method: 'S256', code_challenge: challenge, state
    });
    $('googleAuth').href = 'https://accounts.google.com/o/oauth2/v2/auth?' + p;
  }
  // A new attempt: new verifier and state
  function newGoogleAttempt() {
    const verifier = randomHex(32), state = randomHex(16);
    session.set('gVerifier', verifier);
    session.set('gState', state);
    return setGoogleLink(verifier, state);
  }
  // Keep the attempt of this tab if the page is reloaded while the user is in the Google tab
  if (session.get('gVerifier') && session.get('gState')) setGoogleLink(session.get('gVerifier'), session.get('gState'));
  else newGoogleAttempt();

  let gdriveValue = null;
  $('googleGo').addEventListener('click', async () => {
    const text = $('googleUrl').value.trim();
    if (!text) return msg('googleMsg', t('gNoUrl'), 'err');
    let params;
    try { params = new URL(text).searchParams; } catch { return msg('googleMsg', t('gNoCode'), 'err'); }
    if (params.get('error')) return msg('googleMsg', t('gDenied'), 'err');
    const code = params.get('code');
    if (!code) return msg('googleMsg', t('gNoCode'), 'err');
    if (params.get('state') !== session.get('gState')) return msg('googleMsg', t('gOldUrl'), 'err');
    $('googleGo').disabled = true;
    msg('googleMsg', t('gWorking'), '');
    try {
      const r = await fetch('https://oauth2.googleapis.com/token', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams({
          client_id: GOOGLE_CLIENT_ID, code, code_verifier: session.get('gVerifier'),
          grant_type: 'authorization_code', redirect_uri: GOOGLE_REDIRECT
        })
      });
      const data = await r.json().catch(() => ({}));
      if (!r.ok) {
        msg('googleMsg', t('gFailed', { error: data.error || r.status }), 'err');
        await newGoogleAttempt();
        return;
      }
      if (!data.refresh_token) { msg('googleMsg', t('gNoRefresh'), 'err'); await newGoogleAttempt(); return; }
      gdriveValue = bytesToB64(utf8(GOOGLE_CLIENT_ID + '|' + data.refresh_token));
      $('gdrivePreview').textContent = gdriveValue.slice(0, 16) + '…';
      $('gdriveReady').hidden = false;
      $('googleUrl').value = '';
      msg('googleMsg', t('gOk'), 'ok');
      done(6);
      await newGoogleAttempt();      // the code is used up; a new tap starts a new attempt
    } catch (e) {
      console.error(e);
      msg('googleMsg', t('gFailed', { error: String(e) }), 'err');
    } finally {
      $('googleGo').disabled = false;
    }
  });

  // ---------- step 3 / 6: copy secret names and values ----------
  document.querySelectorAll('[data-aapsb-copy]').forEach(b => b.addEventListener('click', async () => {
    const kind = b.dataset.aapsbCopy;
    const values = { name: 'KEYSTORE_SET', gdrive: 'GDRIVE_OAUTH2', secret: secretValue, gdriveValue };
    await copyText(values[kind]);
    if (kind === 'secret') msg('copyMsg', t('copied'), 'ok');
    if (kind === 'name') msg('copyMsg', t('copiedName'), 'ok');
    if (kind === 'gdriveValue') msg('gdriveCopyMsg', t('gCopied'), 'ok');
    const label = b.textContent;
    b.textContent = t('copiedShort');
    setTimeout(() => { b.textContent = label; }, 2000);
  }));

  updateLinks();
  checkUser();
})();
</script>
