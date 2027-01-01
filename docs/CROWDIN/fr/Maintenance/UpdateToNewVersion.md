# Mise à jour vers une nouvelle version ou une branche

## Compiler vous-même au lieu de télécharger

**AAPS** n'est pas disponible au téléchargement, à cause des règles sur les dispositifs médicaux. Il est légal de compiler l'application pour votre usage personnel, mais vous ne devez en aucun cas en donner une copie à d'autres personnes ! Consultez la [Foire Aux Questions (FAQ)](../UsefulLinks/FAQ.md) pour plus de détails.

## Remarques importantes

- Mettez à jour vers la nouvelle version d'**AAPS** le plus tôt possible après sa publication.
- Quand une nouvelle version est disponible, vous recevez dans l'application **AAPS** un bandeau d'information sur la nouvelle version.
- La nouvelle version est aussi annoncée sur Facebook au moment de sa publication.
- Après la publication, lisez attentivement les [notes de version](ReleaseNotes.md) et posez vos questions à la communauté sur Facebook ou Discord avant de faire la mise à jour.
- Vous mettez à jour depuis **AAPS** 3.x ? Lisez d'abord [Ce qui a changé dans AAPS v4](V4Changes.md) : cette page liste les fonctions qui ont été déplacées, renommées ou supprimées.
- N'oubliez pas d'[exporter vos paramètres](ExportImportSettings.md). Si vous devez les importer de nouveau après la mise à jour (par exemple après une réinstallation avec un nouveau keystore), vous choisissez si les paramètres de la pompe sont aussi remplacés.

## Mettre à jour AAPS avec la compilation dans le navigateur

Vous avez déjà compilé votre application AAPS avec un navigateur ? Suivez les instructions de la méthode que vous avez utilisée :

- **AAPS Builder** : vous compilez depuis la page **Build AAPS** de votre dépôt privé (en général nommé `my-aaps`) et vous téléchargez l'application depuis GitHub. Suivez [Mise à jour d'AAPS avec AAPS Builder](#aaps-builder-updates). Il n'y a pas de fork à synchroniser.
- **Fork et fichier de préparation** : vous lancez le workflow **AAPS-CI** dans votre propre copie (fork) d'AndroidAPS, un dépôt nommé `AndroidAPS` dans votre compte GitHub, et l'application arrive dans votre Google Drive. Suivez [Mise à jour avec un navigateur (fork)](./UpdateBrowserBuild.md).

## Mettre à jour AAPS avec Android Studio

Suivez [ces instructions](./UpdateComputerBuild.md).

## Mettre à jour AAPS en ligne de commande

Utilisez les [mêmes instructions](../SettingUpAaps/CLIBuild.md) que pour la compilation précédente d'AAPS, mais récupérez les nouvelles modifications avec git.

(Update-to-new-version-check-aaps-version-on-phone)=

## Après la mise à jour

Ces étapes sont les mêmes pour toutes les méthodes de compilation. Regardez dans les [notes de version](../Maintenance/ReleaseNotes.md) s'il y a des instructions particulières après la mise à jour.

Après avoir installé le nouvel apk :

- vous pouvez vérifier la version d'**AAPS** sur votre téléphone en ouvrant le **menu** (☰) en haut à gauche, puis **À propos** (comme sur la capture d'écran ci-dessous). La version actuelle d'**AAPS** s'affiche ;
- si vous avez dû d'abord désinstaller **AAPS**, vérifiez que vous avez importé vos paramètres ; et
- vérifiez vos paramètres d'**AAPS** dans **Paramètres** et assurez-vous qu'ils sont toujours corrects.

![Fenêtre À propos avec la version d'AAPS installée](../images/update/about_dialog_version.png)