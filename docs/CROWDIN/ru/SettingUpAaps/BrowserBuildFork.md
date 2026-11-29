(github-fork)=

# Сборка через браузер – Шаг 1: Создайте свой fork на GitHub

```{note}
Это **Шаг 1** раздела [Сборка через браузер](BrowserBuild.md).
```

Вам нужно будет сохранить в GitHub ваш личный ключ Android Java и данные Google Диска как секреты (как это сделать, мы объясним позже).

Это нельзя сделать в публичном репозитории AndroidAPS, поэтому вам нужно создать свою личную копию исходного кода (она называется fork).

## Учетная запись GitHub

Если у вас еще нет учетной записи GitHub, [создайте ее](https://github.com/signup).  
Зарегистрироваться можно с помощью электронной почты или с помощью Google. Следуйте подсказкам при регистрации и верификации.

После того, как вы создадите учетную запись, [авторизуйтесь в GitHub](https://github.com/login).

## Создайте fork AndroidAPS

Откройте официальный репозиторий AndroidAPS с помощью [этой ссылки](https://github.com/nightscout/AndroidAPS).

Нажмите на значок fork. Это создаст копию репозитория в вашем аккаунте.

![fork_aaps](../images/Building-the-App/CI/ForkAAPS.png)

Прокрутите следующий экран вниз и нажмите **Create Fork**.

![fork_aaps_confirm](../images/Building-the-App/CI/ForkAAPS2.png)

*Примечание: **снимите** флажок «Copy the master branch only», если вы хотите собирать версии для разработчиков или собственные изменения.*

![fork_aaps_main](../images/Building-the-App/CI/ForkAAPS3.png)

```{note}
Не получается создать fork и вы видите это?<br/><br/>
**`No available destinations to fork this repository.`**<br/><br/>
![Already forked](../images/Building-the-App/CI/ForkAAPS3b.png)<br/><br/>
Это значит, что у вас уже есть fork AndroidAPS.<br/>
Убедитесь, что он обновлен, и переходите к подготовительным шагам.
```

```{warning}
**Никогда не удаляйте свой fork, не сделав резервную копию ваших секретов!**
```

Теперь GitHub отображает вашу персональную копию AndroidAPS. Не закрывайте эту вкладку браузера.

![forked_aaps](../images/Building-the-App/CI/ForkAAPS4.png)

----

**Далее: [Шаг 2 – Создайте хранилище ключей для подписи](BrowserBuildKeystore.md) →**
