(aaps-builder)=

# Compilation dans le navigateur avec AAPS Builder

```{note}
C'est la méthode conseillée pour compiler AAPS depuis un **téléphone Android**. Elle fonctionne aussi depuis le navigateur de n'importe quel ordinateur. Pour les autres façons de compiler depuis un ordinateur ou un iPhone, voir la présentation [Compilation dans le navigateur](BrowserBuild.md).
```

```{contents} In this page
:backlinks: entry
:depth: 2
```

**AAPS Builder** compile l'application AAPS pour vous dans GitHub, le site web gratuit d'hébergement de code. Il n'y a rien à installer sur votre téléphone, et aucun fichier de préparation à ouvrir.

Une page de configuration vous guide pas à pas. La première fois, cela prend environ 10 minutes :

1. Créez votre propre **copie privée** d'AAPS Builder dans votre compte GitHub : la page de configuration ouvre GitHub avec tout déjà rempli, vous n'avez qu'à confirmer. Le workflow de compilation, c'est-à-dire le fichier qui indique à GitHub comment compiler AAPS, s'y trouve déjà.
2. Créez ou envoyez votre **clé de signature** (le keystore).
3. Donnez la clé à votre dépôt sous forme de **secret** GitHub.
4. **Compilez** l'application. Une compilation prend 15 à 30 minutes.
5. **Téléchargez et installez** l'application sur votre téléphone.

Vous n'avez **pas** besoin de faire un fork d'AndroidAPS : le code source d'AAPS est téléchargé depuis le dépôt officiel AndroidAPS à chaque compilation. Vous n'avez **pas** besoin non plus de Google Drive : vous téléchargez l'application directement depuis GitHub.

```{admonition} Where the code comes from
:class: note

Le workflow de compilation est maintenu par les développeurs d'AAPS dans le dépôt [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder), et votre dépôt en est une copie. Le [workflow](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/build.yml) de votre copie est court : il exécute les [étapes de compilation](https://github.com/nightscout/aaps-builder/blob/main/.github/workflows/aaps-builder.yml) conservées dans ce dépôt, si bien que les améliorations vous arrivent sans aucune modification de votre dépôt. Vous pouvez lire les deux fichiers. Pendant la compilation, le workflow télécharge seulement le code source officiel d'AAPS et les outils de compilation de GitHub. Votre keystore ne quitte jamais votre navigateur et votre dépôt privé.
```

(aaps-builder-before-you-start)=

## Avant de commencer

Vous aurez besoin de :

- Un **compte GitHub** (gratuit). Si vous n'en avez pas, créez-le d'abord sur [github.com](https://github.com/signup).
- Un **navigateur web** : Chrome sur votre téléphone, ou n'importe quel navigateur sur un ordinateur. Connectez-vous à github.com dans ce navigateur avant de commencer.
- **Vous avez l'application GitHub sur votre téléphone ?** Vous pouvez la garder. Certains boutons de la page de configuration ouvrent alors l'application au lieu de Chrome. La compilation fonctionne dans l'application, mais l'application **ne peut pas télécharger** l'AAPS terminé : l'[étape 5](#aaps-builder-step5) montre comment passer à Chrome pour le téléchargement.
- Votre **keystore existant** (fichier `.jks`), son mot de passe et son alias, si vous avez déjà compilé AAPS et voulez le mettre à jour sans le réinstaller.

```{warning}
**Votre dépôt de compilation doit rester privé.** Tout ce qu'une compilation produit est visible par toute personne qui peut voir le dépôt. La page de configuration crée un dépôt privé pour vous. Ne le rendez jamais public, et ne faites pas plutôt un **fork** d'AAPS Builder : un fork est toujours public.

Un dépôt privé reçoit 2000 minutes GitHub Actions gratuites par mois, ce qui suffit pour plusieurs compilations.
```

```{warning}
**Nouvelle clé ou clé existante : ce choix décide si vous pouvez mettre à jour AAPS.**

- **Vous avez déjà AAPS sur votre téléphone, compilé avec un keystore que vous avez toujours** : choisissez **I already have a keystore** (j'ai déjà un keystore) sur la page de configuration et envoyez-le. Votre prochaine compilation mettra à jour AAPS sur place. Vous avez compilé AAPS avec l'ancienne compilation dans le navigateur (votre propre fork) ? Votre keystore est dans votre fork : [récupérez-en d'abord une copie](#aaps-builder-from-fork).
- **Vous compilez AAPS pour la première fois, ou vous avez perdu votre keystore ou son mot de passe** : choisissez **Create a new key** (créer une nouvelle clé). Une application signée avec une nouvelle clé **ne peut pas mettre à jour** un AAPS signé avec une autre clé. Vous devez exporter vos paramètres, copier le fichier hors de votre téléphone, désinstaller l'ancien AAPS, installer le nouveau, puis importer vos paramètres : voir [Réinstaller AAPS avec un nouveau keystore](#reinstall-aaps).

Utilisez ensuite toujours la même clé. Quand vous créez une nouvelle clé, téléchargez la sauvegarde proposée par la page et gardez-la avec son mot de passe et son alias (`key0`) dans un endroit sûr, hors de votre téléphone.
```

(aaps-builder-from-fork)=

## Si vous venez de l'ancienne compilation dans le navigateur (fork)

Ignorez cette section si vous n'avez jamais compilé AAPS avec l'ancienne méthode de compilation dans le navigateur (votre propre copie, ou fork, d'AndroidAPS dans GitHub, avec le fichier de préparation et Google Drive).

Votre keystore est enregistré sous forme de secrets dans votre fork. GitHub n'affiche jamais un secret une deuxième fois, vous ne pouvez donc pas le copier dans votre nouveau dépôt. Récupérez d'abord une copie de votre keystore, puis utilisez-la à l'[étape 2](#aaps-builder-step2) avec **I already have a keystore**.

```{warning}
Ne choisissez pas **Create a new key**. Un AAPS compilé avec une nouvelle clé ne peut pas mettre à jour l'AAPS de votre téléphone.
```

Quel est votre cas ?

- **Vous avez utilisé l'Option 2** (vous avez envoyé votre propre keystore créé avec Android Studio), et vous avez toujours le fichier `.jks`, ses mots de passe et son alias : rien à faire ici. Utilisez ce fichier à l'étape 2.
- **Vous avez utilisé l'Option 1** (le fichier de préparation a créé votre clé), ou vous n'avez plus votre fichier keystore : exportez-le depuis votre fork comme ci-dessous.

Pour exporter votre keystore depuis votre fork :

1. Dans votre fork, ouvrez **Settings** → **Secrets and variables** → **Actions** et ajoutez un secret nommé `ZIP_PASSWORD`. Choisissez un mot de passe avec uniquement des lettres anglaises (sans accents) et des chiffres. Il protège le fichier que vous allez créer.
2. Ouvrez l'onglet **Actions** de votre fork, appuyez sur **CI Keystore Export**, puis sur **Run workflow**. Plus de détails : [Exporter votre keystore](#ci-keystore-export).
3. Quand l'exécution a une coche verte, ouvrez votre Google Drive : le fichier `keystore.zip` est dans le dossier **AAPS** → **KeyStore**. Si l'exécution échoue à l'étape Google Drive, l'accès Google Drive de votre fork a expiré : voir [Jeton d'actualisation Google expiré](#aaps-ci-google-token-expired).
4. Téléchargez `keystore.zip` et ouvrez-le avec votre `ZIP_PASSWORD` : sur un ordinateur, ou sur votre téléphone avec une application de gestion de fichiers qui sait ouvrir les fichiers ZIP protégés par mot de passe. Il contient :
   - `keystore.jks` : votre keystore,
   - `keyStoreInfo.txt` : votre `KEYSTORE_PASSWORD`, votre `KEY_PASSWORD` et votre `ALIAS` (en général `key0`).
5. Copiez `keystore.jks` sur votre téléphone (ou dans Google Drive, pour pouvoir le choisir depuis là).

À l'[étape 2](#aaps-builder-step2) de la page de configuration :

1. Appuyez sur **I already have a keystore**.
2. Dans **Keystore file**, choisissez `keystore.jks`.
3. Dans **Keystore password**, tapez le `KEYSTORE_PASSWORD` de `keyStoreInfo.txt`.
4. Dans **Key alias**, choisissez ou tapez l'`ALIAS` de `keyStoreInfo.txt`.
5. Si `KEY_PASSWORD` est différent de `KEYSTORE_PASSWORD`, décochez **Key password is the same as the keystore password** et tapez le `KEY_PASSWORD`.

Gardez `keystore.zip` et son `ZIP_PASSWORD` dans un endroit sûr, hors de votre téléphone : c'est la sauvegarde de votre clé.

Pour enregistrer aussi les compilations d'AAPS Builder dans Google Drive, faites l'[étape 6](#aaps-builder-google-drive) : la page de configuration obtient pour vous un nouveau `GDRIVE_OAUTH2`. Vous pouvez garder votre fork jusqu'à ce que l'AAPS compilé avec AAPS Builder soit installé sur votre téléphone.

## Ouvrir la page de configuration

**→ [Ouvrir la page de configuration AAPS Builder](#aaps-builder-setup)**

La page de configuration fait partie de cette documentation, dans votre langue. Gardez aussi cette page ouverte dans un autre onglet : les sections ci-dessous expliquent plus en détail chaque étape de la page de configuration, avec des captures d'écran.

La page de configuration ouvre chaque page GitHub dans un nouvel onglet Chrome. Pour revenir à la page de configuration, appuyez sur le bouton des onglets à côté de la barre d'adresse de Chrome (le carré avec un nombre) et choisissez la page de configuration AAPS Builder.

![Sélecteur d'onglets](../images/Building-the-App/CI/AapsBuilder36_TabSwitcher.png)

La page de configuration fonctionne entièrement dans votre navigateur : votre clé et vos mots de passe ne sont jamais envoyés nulle part, sauf dans le secret GitHub où vous les collez vous-même. Seul votre nom d'utilisateur GitHub est envoyé à GitHub, pour vérifier qu'il existe. Elle retient votre nom d'utilisateur GitHub et le nom de votre dépôt, vous pouvez donc y revenir à tout moment pour rouvrir votre page des secrets ou vos compilations.

![La page de configuration AAPS Builder](../images/Building-the-App/CI/AapsBuilder30_Step1.png)

(aaps-builder-step1)=

## Étape 1 – Créer votre dépôt de compilation privé

Cette étape crée votre propre copie privée d'AAPS Builder dans votre compte GitHub, avec le workflow de compilation déjà dedans. Vous seul pouvez le voir, ainsi que les applications qu'il compile.

1. Vérifiez que vous êtes connecté à github.com dans ce navigateur.

2. Dans **Your GitHub username**, tapez votre nom d'utilisateur GitHub, pas votre adresse e-mail. La page le vérifie auprès de GitHub : **✓ GitHub user found** signifie qu'il est correct.

3. Dans **Name of your repository**, gardez la suggestion `my-aaps`. Si vous avez déjà créé votre dépôt avec un autre nom, tapez exactement ce nom.

   ```{note}
   **Vous avez déjà un dépôt AAPS Builder** (créé avec une version plus ancienne de la page de configuration) ? N'en créez pas un nouveau : tapez son nom exact, n'utilisez pas **Create my private repository**, et mettez à jour son workflow une fois comme expliqué dans [Mise à jour d'AAPS](#aaps-builder-updates). Vos secrets restent tels quels. Si vous voulez quand même un nouveau dépôt, choisissez un nom que vous n'avez pas encore, par exemple `my-aaps-2`, et utilisez le même keystore à l'étape 2.

   Ne tapez pas le nom de votre fork d'AndroidAPS : un fork est public, et il compile déjà avec son propre workflow **AAPS CI**.
   ```

   ![Étape 1 de la page de configuration remplie](../images/Building-the-App/CI/AapsBuilder31_Step1Filled.png)

4. Vérifiez la ligne **Your repository:** elle affiche `github.com/<your username>/my-aaps`. La page de configuration retient le nom de votre dernière visite : vérifiez-le à chaque fois avant d'utiliser ses boutons.

5. Appuyez sur **Create my private repository**.

   ![La ligne du dépôt et le bouton Create my private repository](../images/Building-the-App/CI/AapsBuilder33_Step1Button.png)

6. GitHub ouvre **Create a new repository** dans un nouvel onglet. Tout est déjà rempli : sous **Start with a template**, le modèle `nightscout/aaps-builder` avec **Include all branches** désactivé, et sous **General**, votre compte comme **Owner** (propriétaire) et le nom que vous avez choisi.

   ![Page GitHub Create a new repository](../images/Building-the-App/CI/AapsBuilder32_GitHubNewRepo.png)

   Ne changez rien.

7. Faites défiler vers le bas : sous **Configuration**, **Choose visibility** est déjà sur **Private**. Appuyez sur le bouton vert **Create repository**.

   ![Visibilité Private et le bouton Create repository](../images/Building-the-App/CI/AapsBuilder34_GitHubCreate.png)

   GitHub affiche votre nouveau dépôt : il contient un dossier `.github` (avec le workflow de compilation) et un fichier `README.md`. **Revenez à l'onglet de la page de configuration** pour l'étape 2 : appuyez sur le bouton des onglets à côté de la barre d'adresse de Chrome et choisissez la page de configuration.

   ![Nouveau dépôt](../images/Building-the-App/CI/AapsBuilder35_RepoCreated.png)

```{warning}
**Votre nouveau dépôt est vide**, sans aucun fichier ? Il n'a pas été créé à partir du modèle, et il ne peut pas compiler. Supprimez-le (**Settings** → bas de la page → **Delete this repository**), puis appuyez de nouveau sur **Create my private repository** sur la page de configuration.
```

```{tip}
GitHub indique **my-aaps already exists in this account** (my-aaps existe déjà dans ce compte) ? Vous avez déjà votre dépôt : fermez l'onglet GitHub et continuez avec la page de configuration. Si votre clé y est déjà, continuez avec l'[étape 4](#aaps-builder-step4). Voir le [dépannage](#aaps-builder-ts-repo-exists).
```

(aaps-builder-step2)=

## Étape 2 – Votre clé de signature

L'application doit être signée avec votre propre clé. Choisissez l'un des deux onglets. Lisez d'abord l'[avertissement nouvelle clé ou clé existante](#aaps-builder-before-you-start).

![Étape 2 de la page de configuration : les deux options de clé](../images/Building-the-App/CI/AapsBuilder40_Step3.png)

### I already have a keystore

1. Appuyez sur **I already have a keystore**.
2. Dans **Keystore file**, choisissez votre fichier `.jks` (ou `.keystore`, `.p12`, `.pfx`). Sur un téléphone, copiez d'abord le fichier sur votre téléphone ou dans Google Drive.
3. Dans **Keystore password**, tapez le mot de passe du keystore.
4. Dans **Key alias**, choisissez votre alias dans la liste, ou tapez-le s'il n'y a pas de liste. Pour les keystores créés avec Android Studio, c'est en général `key0`.
5. Si le mot de passe de votre clé est différent du mot de passe du keystore, décochez **Key password is the same as the keystore password** et tapez le mot de passe de la clé.
6. Appuyez sur **Check and continue**.

La page vérifie le mot de passe et l'alias sur votre appareil. **Keystore OK! Continuez avec l'étape 3.** signifie que tout est correct. Si la page indique que le mot de passe sera vérifié lors de la compilation, continuez quand même : la compilation vous dira si quelque chose ne va pas.

### Create a new key

1. Appuyez sur **Create a new key**.

2. Choisissez un mot de passe et tapez-le deux fois. Règles : au moins 8 caractères, uniquement les lettres a–z et A–Z, les chiffres 0–9 et des symboles comme `! ? #`. Pas d'espaces, pas de lettres accentuées, et pas le caractère `|`.

3. Appuyez sur **Create key**. Il faut quelques secondes avant que **Key created** apparaisse.

   ![Formulaire de nouvelle clé avec le mot de passe tapé deux fois](../images/Building-the-App/CI/AapsBuilder41_NewKey.png)

4. Appuyez sur **Download backup (aaps-keystore.jks)**. Si Chrome demande **Download file again?** (télécharger à nouveau le fichier ?), une ancienne sauvegarde avec le même nom est déjà sur votre téléphone : appuyez sur **Download again** (télécharger à nouveau). Chrome enregistre alors la nouvelle clé sous le nom `aaps-keystore (1).jks` : c'est le fichier qui va avec cette clé, gardez-le et ne le confondez pas avec l'ancien.

   Gardez ces trois éléments ensemble, dans un endroit sûr hors de votre téléphone (par exemple votre propre stockage en ligne) :

   - le fichier `aaps-keystore.jks`,
   - votre mot de passe,
   - l'alias de la clé : **`key0`**.

   Vous avez besoin des trois si vous compilez un jour AAPS d'une autre façon, par exemple avec Android Studio. Les clés créées avec une version plus ancienne de la page de configuration ont l'alias `aaps`.

   ![Clé créée et la zone de sauvegarde](../images/Building-the-App/CI/AapsBuilder42_KeyCreated.png)

(aaps-builder-step3)=

## Étape 3 – Donner la clé à votre dépôt

L'étape 3 se débloque quand l'étape 2 est terminée. Votre clé, ses mots de passe et son alias sont regroupés en une seule valeur, le secret `KEYSTORE_SET`.

1. Appuyez sur **Open the secrets page**.

![Étape 3 de la page de configuration](../images/Building-the-App/CI/AapsBuilder43_Step4.png)

2. GitHub ouvre la page **New secret** de votre dépôt. Sur un téléphone, elle est sous le menu des paramètres : faites défiler vers le bas.

![Formulaire GitHub New secret](../images/Building-the-App/CI/AapsBuilder11_NewSecret.png)

3. Passez à l'onglet de la page de configuration et appuyez sur **Copy name**. Revenez à l'onglet GitHub et collez-le dans le petit champ **Name**. Le nom est `KEYSTORE_SET`.

4. Passez à l'onglet de la page de configuration et appuyez sur **Copy secret**. Revenez à l'onglet GitHub et collez-le dans la grande zone **Secret** (appui long sur un téléphone). Le secret est un code très long, de plusieurs milliers de caractères : la page de configuration affiche ses premiers caractères à côté du bouton. N'y collez pas le mot `KEYSTORE_SET`.

5. Appuyez sur **Add secret**. `KEYSTORE_SET` apparaît maintenant sous **Repository secrets**.

![Liste Repository secrets avec KEYSTORE_SET](../images/Building-the-App/CI/AapsBuilder13_SecretList.png)

Vous ne devez le faire qu'une seule fois.

```{tip}
GitHub affiche **Page not found** (404) ? Vérifiez d'abord que vous êtes connecté à github.com dans ce navigateur : GitHub affiche 404 pour les dépôts privés quand vous n'êtes pas connecté. Sinon, le nom d'utilisateur ou le nom du dépôt de l'étape 1 ne correspond pas à votre dépôt. Vérifiez le nom sur github.com, corrigez-le à l'étape 1, puis appuyez de nouveau sur le bouton.
```

(aaps-builder-step4)=

## Étape 4 – Compiler l'application

1. Sur la page de configuration, appuyez sur **Open the build page**. GitHub ouvre la page **Build AAPS** de votre dépôt.

   ![Page GitHub Build AAPS avec le bouton Run workflow](../images/Building-the-App/CI/AapsBuilder15_BuildPage.png)

   Si c'est l'**application GitHub** qui s'ouvre : appuyez sur **RUN WORKFLOW**, vérifiez la version et la variante, puis appuyez de nouveau sur **RUN WORKFLOW**. L'application peut encore afficher **Nothing to see here** : tirez la liste vers le bas pour l'actualiser et voir votre compilation. Continuez ensuite avec l'étape 4 ci-dessous.

2. Si GitHub le demande, appuyez sur le bouton vert pour activer les workflows.

   La liste des workflows affiche deux entrées : utilisez **Build AAPS**. Ignorez **AAPS Builder** : il contient les étapes de compilation et n'a pas de bouton **Run workflow**.

3. Appuyez sur **Run workflow**. Un petit formulaire s'ouvre :
   - **Version** : gardez `latest` pour compiler la version la plus récente d'AAPS, ou tapez un numéro de version comme `4.0.0`.
   - **Variant** : gardez `fullRelease` pour une utilisation normale avec une pompe. Les autres variantes sont expliquées dans [variantes de compilation](#browserbuild-variant). `aapsclient3Release` compile **AAPSClient3**, disponible à partir de la version 4.0 d'**AAPS** (voir [À propos d'AAPSClient, AAPSClient2 et AAPSClient3](#remotecontrol-aapsclient-versions)).
   - Appuyez sur le bouton vert **Run workflow**.

   ![Formulaire Run workflow avec latest et fullRelease](../images/Building-the-App/CI/AapsBuilder16_RunWorkflow.png)

4. La compilation démarre et affiche **In progress** (en cours), en deux parties : **AAPS / Check**, puis **AAPS / Build AAPS**.

   ![Compilation en cours](../images/Building-the-App/CI/AapsBuilder45_BuildRunning.png)

5. Attendez 15 à 30 minutes. Une coche verte signifie que la compilation est terminée. Une croix rouge signifie qu'elle a échoué : ouvrez la compilation pour lire le message, puis consultez le [dépannage](#aaps-builder-troubleshooting).

   ![Compilation terminée avec une coche verte](../images/Building-the-App/CI/AapsBuilder22_BuildDone.png)

   ```{tip}
   **E-mail quand une compilation est terminée :** GitHub ne vous envoie un e-mail que quand une compilation échoue. Pour recevoir aussi un e-mail quand elle réussit : sur github.com, ouvrez votre photo de profil → **Settings** → **Notifications** → **System** → **Actions**, et décochez **Only notify for failed workflows**.
   ```

S'il n'y a pas de bouton **Build AAPS** ou **Run workflow** :

- Ouvrez votre dépôt et vérifiez qu'il contient un dossier `.github` avec le fichier `workflows/build.yml`. Si le dépôt est vide, il n'a pas été créé à partir du modèle : supprimez-le (**Settings** → bas de la page → **Delete this repository**) et refaites l'[étape 1](#aaps-builder-step1) avec le bouton.
- Le fichier est bien là, mais GitHub affiche **This workflow does not exist** : voir le [dépannage](#aaps-builder-ts-workflow-not-found).
- Ouvrez l'onglet **Actions**. S'il indique que les workflows sont désactivés, appuyez sur le bouton vert pour les activer, puis appuyez sur **Build AAPS** dans la liste.

(aaps-builder-step5)=

## Étape 5 – Installer l'application sur votre téléphone

```{warning}
**Avant chaque mise à jour**, [exportez vos paramètres](#ExportImportSettings-Automating-Settings-Export) dans AAPS et copiez le fichier **hors du téléphone** (Google Drive, Dropbox…). Gardez-y aussi plusieurs exports plus anciens et les fichiers APK, pour pouvoir toujours revenir en arrière.
```

1. Sur votre téléphone, ouvrez la page de configuration dans **Chrome**. Connectez-vous à github.com si c'est demandé.
2. Appuyez sur **Open my builds**, puis sur la compilation la plus récente avec une coche verte.

   ```{admonition} The GitHub app opened instead of Chrome?
   :class: note

   L'application GitHub ne peut pas télécharger les compilations. Dans l'application, ouvrez la compilation la plus récente, puis appuyez sur **Artifacts ↗**, ou appuyez sur l'icône de partage en haut et choisissez **Chrome** (ou **Copy link**, puis collez le lien dans la barre d'adresse de Chrome). La compilation s'ouvre dans Chrome : continuez là-bas avec l'étape suivante.

   Pour que les liens GitHub ne s'ouvrent plus dans l'application : **Paramètres** Android (Settings) → **Applications** (Apps) → **GitHub** → **Ouvrir par défaut** (Open by default) → désactivez **Ouvrir les liens compatibles** (Open supported links).
   ```

   ![Compilation terminée : statut Success et 2 artifacts](../images/Building-the-App/CI/AapsBuilder50_RunSummary.png)

3. Faites défiler vers le bas jusqu'au résumé de la compilation et appuyez sur le lien **Download AAPS**.

   ![Résumé de la compilation avec le lien Download AAPS](../images/Building-the-App/CI/AapsBuilder51_DownloadLink.png)

   ```{tip}
   Faites défiler avec le doigt sur le texte, pas sur le schéma des étapes de compilation : c'est le schéma qui bouge au lieu de la page.
   ```

   Vous pouvez aussi faire défiler plus bas jusqu'à **Artifacts** et appuyer sur l'icône de téléchargement à côté de `aaps-….apk`.

   ![Artifacts avec les applications pour le téléphone et la montre](../images/Building-the-App/CI/AapsBuilder52_Artifacts.png)

4. Quand le téléchargement est terminé, ouvrez le menu de Chrome **⋮** → **Téléchargements** (Downloads), appuyez sur `aaps-….apk` et choisissez **Installer** (Install). Si c'est demandé, autorisez l'installation d'applications depuis cette source.

   ![Téléchargements de Chrome avec l'APK AAPS](../images/Building-the-App/CI/AapsBuilder29_Downloads.png)

`aaps-wear-….apk` est l'application pour la montre connectée. Ignorez-la si vous n'en utilisez pas.

L'application reste sur la page de compilation pendant **14 jours**. Elle n'apparaît pas sous **Code** dans votre dépôt. Copiez-la dans un endroit sûr, hors de votre téléphone, avec vos exports de paramètres.

Pour d'autres façons d'installer l'application, voir [Transfert et installation de AAPS sur votre smartphone](TransferringAndInstallingAaps.md).

```{note}
À partir de septembre 2026, la [vérification des développeurs Android](#android-developer-verification) de Google peut bloquer l'installation de l'APK en appuyant sur le fichier, selon votre pays. Des solutions gratuites sont expliquées sur cette page.
```

(aaps-builder-google-drive)=

## Étape 6 (facultatif) – Enregistrer aussi l'application dans Google Drive

Vous pouvez aussi faire enregistrer chaque compilation dans votre Google Drive, dans le dossier `AAPS/<version>`. C'est facultatif : l'application est toujours disponible sur la page de compilation.

Il faut pour cela un secret de plus, `GDRIVE_OAUTH2`. L'étape 6 de la page de configuration l'obtient de Google pour vous, sur un téléphone ou un ordinateur. **AAPS** peut alors seulement voir et modifier les fichiers qu'il crée dans votre Google Drive, rien d'autre.

1. Sur la page de configuration, appuyez sur **Connect Google Drive**. Google s'ouvre dans un nouvel onglet.

2. Choisissez votre compte Google et autorisez l'accès. Si Google indique que l'application n'est pas validée, appuyez sur **Paramètres avancés**, puis sur **Accéder à …**.

   ![Choisir un compte](../images/Building-the-App/CI/AapsBuilder61_GoogleChoose.png)

   ![Continuer](../images/Building-the-App/CI/AapsBuilder63_GoogleContinue.png)

3. Le nouvel onglet affiche alors une erreur comme **Ce site est inaccessible** ou **127.0.0.1 n'autorise pas la connexion**. **C'est normal :** la réponse de Google se trouve dans l'adresse de cet onglet. Appuyez sur la barre d'adresse, puis sur l'icône de copie à côté de l'adresse (sur un ordinateur : sélectionnez toute l'adresse et copiez-la). Elle commence par `http://127.0.0.1:47913/`.

   ![Ce site est inaccessible](../images/Building-the-App/CI/AapsBuilder64_GoogleAnswer.png)

   ![Icône de copie](../images/Building-the-App/CI/AapsBuilder65_CopyAddress.png)

4. Revenez à l'onglet de la page de configuration dans les minutes qui suivent : la réponse de Google n'est valable que peu de temps, et une seule fois. Collez l'adresse dans **Paste the copied address here** et appuyez sur **Get GDRIVE_OAUTH2**. La page affiche **GDRIVE_OAUTH2 est prêt**.

   ![Adresse collée](../images/Building-the-App/CI/AapsBuilder67_Pasted.png)

   ![GDRIVE_OAUTH2 est prêt](../images/Building-the-App/CI/AapsBuilder68_Ready.png)

5. Appuyez sur **Open the secrets page**. Appuyez sur **Copy name**, puis collez-le dans le petit champ **Name** (le nom est `GDRIVE_OAUTH2`). Appuyez sur **Copy secret**, collez-le dans la grande zone **Secret** et appuyez sur **Add secret**.

   ![Ajouter le secret](../images/Building-the-App/CI/AapsBuilder69_AddSecret.png)

À partir de la compilation suivante, les APK sont aussi enregistrés dans Google Drive.

Vous avez déjà une valeur `GDRIVE_OAUTH2` obtenue avec le fichier de préparation des autres méthodes de compilation dans le navigateur ? Elle fonctionne aussi : ajoutez-la comme secret `GDRIVE_OAUTH2`.

Google arrête l'accès si vous ne compilez pas pendant 6 mois, ou si vous changez votre mot de passe Google. La compilation vous le signale alors : refaites ces étapes. Voir [Jeton d'actualisation Google expiré](#aaps-ci-google-token-expired).

(aaps-builder-updates)=

## Mise à jour d'AAPS

Votre dépôt ne compile jamais rien tout seul : c'est vous qui décidez quand compiler, quelle version et quelle variante. Quand une nouvelle version d'AAPS est publiée :

1. [Sauvegardez vos paramètres](#aaps-builder-step5) comme expliqué à l'étape 5.
2. Compilez la nouvelle version comme à l'[étape 4](#aaps-builder-step4). Gardez `latest`, ou tapez le numéro de version.
3. Téléchargez-la et installez-la comme à l'[étape 5](#aaps-builder-step5).

Les **mises à jour des étapes de compilation** vous arrivent toutes seules : à chaque compilation, votre dépôt exécute les étapes de compilation publiées par les développeurs d'AAPS dans nightscout/aaps-builder. Rien ne change dans votre dépôt, et il n'y a pas de compilation automatique.

Les **mises à jour de votre fichier de workflow** sont rares : seulement quand le formulaire **Run workflow** change, par exemple pour une nouvelle variante de compilation, ou une fois si votre dépôt a été créé avec une version plus ancienne de la page de configuration (un dépôt vide avec un fichier de workflow court) ou à partir de l'ancien modèle. La page [Mises à jour et modifications de la documentation](../Maintenance/DocumentationUpdate.md) l'indique. Votre secret `KEYSTORE_SET` reste tel quel. Sur la page de configuration, ouvrez **Updating your copy** (mise à jour de votre copie) à la fin de l'étape 1 :

1. Appuyez sur **Open the newest workflow**. Sur un ordinateur, cliquez sur l'**icône de copie** (« Copy raw file ») en haut à droite du fichier. Sur un téléphone, ouvrez plutôt la **version texte brut**, faites un appui long sur le texte, puis **Tout sélectionner** et **Copier**.
2. Appuyez sur **Open my workflow file**, puis sur le menu **⋯** en haut à droite du fichier et sur **Edit file… In place** (sur un ordinateur, cliquez sur le crayon).
3. Remplacez tout le texte par le workflow copié (appui long sur un téléphone : **Tout sélectionner**, puis **Coller**).
4. Appuyez sur **Commit changes…**, puis sur **Commit changes**.

La première ligne du fichier indique sa version.

## Dépannage

Un problème est survenu? Voir le [dépannage d'AAPS Builder](#aaps-builder-troubleshooting).

```{toctree}
:hidden:

Page de configuration AAPS Builder <BrowserBuildAapsBuilderSetup.md>
```
