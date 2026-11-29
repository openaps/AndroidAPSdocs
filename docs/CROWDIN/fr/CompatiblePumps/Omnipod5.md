(omnipod5)=
# Omnipod 5

Ces instructions expliquent comment utiliser les pods **Omnipod 5** avec **AAPS**.

```{admonition} In development
:class: warning
Le pilote Omnipod 5 est en cours de développement. Il ne fait pas encore partie d'une version publiée d'**AAPS** et fonctionne uniquement dans des versions de test. Les écrans et les étapes de cette page peuvent encore changer avant la publication.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Comment AAPS utilise l'Omnipod 5

Le pilote Omnipod 5 fonctionne presque de la même façon que le [pilote Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) :

- **AAPS** se connecte au pod par le Bluetooth du téléphone. Aucun RileyLink ni autre appareil relais n'est nécessaire.
- **AAPS** se connecte seulement pour envoyer une commande (par exemple un bolus ou un **DBT**) ou pour lire l'état du pod, et se déconnecte juste après.
- **AAPS** contrôle le pod comme une pompe normale : il règle les débits de basal, les **DBT**, les bolus et les **SMB**. Le mode automatisé propre au pod n'est jamais utilisé.
- Les doses et les limites sont les mêmes que pour le DASH : bolus par pas de 0,05 U, débits de basal par pas de 0,05 U/h (minimum 0,05 U/h), **DBT** jusqu'à 30 U/h pendant 12 heures au maximum.
- Les bolus étendus ne sont pas pris en charge.

La principale différence avec le DASH est le **certificat personnel**. **AAPS** en a besoin pour s'associer à un pod Omnipod 5. Vous l'obtenez une seule fois, avant d'activer votre premier pod, en vous connectant avec votre compte GitHub (voir [Obtenir votre certificat Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Prérequis

- Des pods Omnipod 5.
- Un téléphone Android compatible avec le Bluetooth Low Energy (voir [Téléphones](../Getting-Started/Phones.md)).
- Une version d'**AAPS** qui contient le pilote Omnipod 5.
- Un [compte GitHub](#omnipod5-github-account) avec une adresse e-mail vérifiée, créé il y a au moins 7 jours.
- Une connexion internet sur le téléphone la première fois que vous activez un pod.
- Un [capteur de glucose en continu (MGC)](../Getting-Started/CompatiblesCgms.md) compatible, connecté à **AAPS** comme d'habitude.

### La sécurité avant tout

Ne connectez pas **AAPS** à un pod pour la première fois sans avoir :

1. Des pods de rechange (3 ou plus).
2. De l'insuline et du matériel de rechange pour les injections.
3. Un contrôleur ou une application Omnipod 5 qui fonctionne, au cas où **AAPS** ne fonctionnerait pas.

### Le pod ne communique qu'avec AAPS

L'appareil qui active un pod est le seul appareil qui peut le contrôler. Une fois qu'**AAPS** a activé un pod, vous ne pouvez pas utiliser votre contrôleur ou votre application Omnipod 5 avec ce pod. Gardez quand même votre contrôleur ou votre application, comme solution de secours pour le pod suivant.

### Le pod continue d'injecter de l'insuline sans AAPS

Lors de l'activation, **AAPS** programme sur le pod les débits de basal de votre [**Profil**](../SettingUpAaps/YourAapsProfile.md) actif. Les **DBT** réglés par **AAPS** durent un temps limité. Si le téléphone perd le contact avec le pod, le pod revient à ces débits de basal quand le **DBT** se termine.

### Limites du profil

Les mêmes limites que pour le DASH s'appliquent :

- Les profils d'**AAPS** acceptent uniquement des débits de basal qui commencent à l'heure pile. Un débit qui commence à 09:30 doit être déplacé à 09:00 ou à 10:00.
- Les débits de basal de 0 U/h ne sont pas pris en charge dans un **Profil**. Utilisez à la place un **DBT** à zéro, **Déconnecter la pompe** ou **Suspendre la boucle**.

(omnipod5-select)=
## Choisir Omnipod 5 dans AAPS

1. Ouvrez le **menu** (☰) en haut à gauche de l'écran principal et choisissez **Configuration**.
2. Appuyez sur **Pompe** et choisissez **Omnipod 5** (*« Intégration de la pompe Omnipod 5. »*).
3. La carte **Omnipod 5** affiche maintenant deux boutons :
   - **Paramètres** ouvre les [paramètres Omnipod 5](#omnipod5-settings).
   - **Ouvrir le plugin** ouvre l'[écran de la pompe Omnipod 5](#omnipod5-pump-screen).

![Le plugin Omnipod 5 choisi dans Configuration > Pompe](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## L'écran de la pompe Omnipod 5

Ouvrez-le avec **Gestion** > **Pompe**, ou avec **Ouvrir le plugin** sur la carte **Omnipod 5**. C'est ici que vous activez et désactivez les pods, que vous actualisez l'état du pod et que vous consultez l'historique du pod.

Sans pod actif, le champ **État du Pod** affiche **Pas de Pod actif** et le bouton **Activer Pod** est affiché :

![L'écran de la pompe Omnipod 5 sans pod actif](../images/v4/Pumps/omnipod5_pump_screen.png)

Avec un pod actif, l'écran affiche les informations du pod et le bouton **Désactiver Pod** :

![L'écran de la pompe Omnipod 5 avec un pod actif](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Les champs et les boutons sont les mêmes que sur l'écran de la pompe DASH : voir [Champs](#omnipod-dash-tab) et la liste des boutons en dessous. Quelques remarques :

- **État de l'injection** est affiché uniquement dans les versions en mode ingénierie (engineering mode).
- **Réservoir** affiche *Plus de 50,00 U restants* jusqu'à ce qu'il reste moins de 50 unités dans le pod. Ensuite, il affiche la quantité exacte.
- Après une panne du pod, le champ **Notification du PDM** affiche la panne comme l'application Omnipod 5 l'aurait affichée, par exemple *Blocage détecté*, *Pod vide d'insuline*, *Pod expiré*, *Pod arrêté* ou *Erreur du Pod*.
- Il n'y a pas de bouton pour suspendre le pod. Pour arrêter l'injection d'insuline pendant un moment, réglez un **DBT** à zéro.

L'icône **Paramètres** (roue dentée) en haut à droite ouvre les [paramètres Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Obtenir votre certificat Omnipod 5

**AAPS** a besoin d'un certificat personnel pour s'associer aux pods Omnipod 5. Vous l'obtenez une seule fois, en vous connectant avec GitHub. Ensuite, vous pouvez activer de nouveaux pods sans connexion internet.

Vous n'avez pas besoin de lancer cette étape vous-même : quand vous appuyez sur **Activer Pod** et qu'aucun certificat n'est encore installé, **AAPS** ouvre d'abord l'écran **Importer le certificat**.

(omnipod5-github-account)=
### Votre compte GitHub

Utilisez le compte GitHub avec lequel vous compilez **AAPS**. Le compte doit :

- avoir une **adresse e-mail vérifiée** : vous devez avoir cliqué sur le lien de confirmation que GitHub vous a envoyé,
- avoir été créé il y a au moins **7 jours**.

Si vous n'avez pas encore de compte GitHub, voir [Compilation d'AAPS](../SettingUpAaps/BuildingAaps.md). Créez-le au moins une semaine avant la date à laquelle vous voulez commencer avec l'Omnipod 5.

### Étapes

1. Vérifiez que le téléphone est connecté à internet. Ouvrez l'écran de la pompe Omnipod 5 et appuyez sur **Activer Pod**.

   S'il n'y a pas de connexion internet, **AAPS** affiche *Connexion impossible. Une connexion internet est nécessaire pour récupérer votre certificat Omnipod 5.* Connectez le téléphone à internet et appuyez sur **Essayer à nouveau**.

   ![L'écran Importer le certificat sans connexion internet](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. L'écran **Importer le certificat** s'ouvre et charge la page **Connect O5 to AAPS** (connecter l'O5 à AAPS). Lisez-la et appuyez sur **Sign in with GitHub** (se connecter avec GitHub).

   Votre identifiant GitHub est utilisé uniquement pour cette étape. Il n'est pas enregistré par **AAPS**.

   ![La page Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. La page de connexion GitHub s'ouvre : *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager est le service qui délivre votre certificat. Saisissez votre nom d'utilisateur GitHub ou votre adresse e-mail et votre mot de passe, puis appuyez sur **Sign in**.

   ![La page de connexion GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Si vous utilisez l'authentification à deux facteurs sur GitHub, confirmez la connexion comme d'habitude. Par exemple, ouvrez l'application GitHub Mobile et saisissez les chiffres affichés sur le téléphone.

   ![La page d'authentification à deux facteurs de GitHub](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Pendant un moment, *You are being redirected to the authorized application* (vous êtes redirigé vers l'application autorisée) est affiché. Attendez : vous n'avez pas besoin d'appuyer sur le lien.

   ![La page de redirection](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** affiche *Certificat Omnipod 5 importé* et l'assistant d'activation s'ouvre à l'étape **Remplir Pod**. Continuez avec [Activer Pod](#omnipod5-activate-pod), étape 2.

GitHub vous envoie un e-mail indiquant qu'une application tierce (*OSAID Keymanager*) avec la portée *user:email* a été autorisée pour votre compte. C'est normal : le service lit seulement votre adresse e-mail pour vérifier votre compte.

![L'e-mail de GitHub après la connexion](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
Le certificat est enregistré de façon chiffrée sur le téléphone. Il ne fait pas partie des paramètres exportés. Après une réinstallation d'**AAPS** ou sur un nouveau téléphone, **AAPS** vous demande de vous connecter à nouveau avec GitHub la prochaine fois que vous appuyez sur **Activer Pod**. Vérifiez que le téléphone a une connexion internet à ce moment-là.
```

(omnipod5-activate-pod)=
## Activer Pod

1. Ouvrez l'écran de la pompe Omnipod 5 (**Gestion** > **Pompe**) et appuyez sur **Activer Pod**.

   La première fois, **AAPS** vous demande d'abord d'[obtenir votre certificat](#omnipod5-certificate).

   Si vous n'avez jamais activé de **Profil** dans **AAPS**, l'assistant affiche d'abord l'étape **Profil nécessaire** : choisissez le profil à appliquer lors de l'activation et continuez.

2. À l'étape **Remplir Pod**, remplissez un nouveau pod avec assez d'insuline pour 3 jours, **au moins 80 unités**. Écoutez les deux bips du pod : ils signifient que le minimum de 80 unités a été rempli. Videz complètement la seringue de remplissage, même après les deux bips. N'enlevez pas encore le capuchon d'aiguille du pod.

   ***REMARQUE :** L'amorçage du pod utilise environ 3 à 10 unités. Pensez-y quand vous calculez l'insuline nécessaire pour 3 jours.*

   Gardez le nouveau pod près du téléphone et appuyez sur **Suivant**.

   ![L'étape Remplir Pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Si vous utilisez plus d'une insuline dans **AAPS**, l'étape **Sélectionner l'insuline** s'affiche. **Sera activée** affiche l'insuline qu'**AAPS** va utiliser. Si vous avez rempli le pod avec une autre insuline, appuyez sur **Changer** et choisissez-la. **AAPS** applique un **Changement de profil** avec cette insuline quand l'activation est terminée. Appuyez sur **Suivant**.

   ![L'étape Sélectionner l'insuline](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. À l'étape **Initialiser Pod**, **AAPS** s'associe au nouveau pod et l'amorce. Vous entendez un clic, puis une série de tic-tac pendant que le pod s'amorce. Quand c'est terminé, le bouton **Suivant** apparaît. Appuyez sur **Suivant**.

   ![L'étape Initialiser Pod pendant l'association](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![L'étape Initialiser Pod une fois terminée](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Si une erreur comme *Scan échoué* ou *Trop de Pods trouvés* est affichée, appuyez sur **Réessayer**. Pour *Trop de Pods trouvés*, éloignez-vous d'abord des autres pods qui attendent d'être activés.

5. Si vous gérez la rotation du site de la pompe dans **AAPS** (**Gérer la rotation du site de la pompe** dans les paramètres [Rotation du site](#Aapsscreens-site-rotation)), l'étape **Localisation du site** s'affiche. Touchez sur le schéma du corps l'endroit où vous allez placer le pod et appuyez sur **Suivant**, ou appuyez sur **Ignorer**.

   ![L'étape Localisation du site](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Préparez le site de perfusion : lavez-vous les mains, nettoyez la peau avec de l'eau et du savon ou une lingette alcoolisée, et laissez-la sécher complètement.

   À l'étape **Collez Pod**, retirez le capuchon de l'aiguille du pod. Si la canule ou autre chose dépasse du pod, **ARRÊTEZ** : appuyez sur **Annuler** et recommencez avec un nouveau pod. Si tout semble normal, retirez la protection de l'adhésif et collez le pod sur le site choisi. Appuyez sur **Suivant**.

   ![L'étape Collez Pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Une boîte de dialogue vous demande de confirmer : *Quand vous appuyez sur OK, la canule sera insérée.* **Appuyez sur OK uniquement quand le pod est collé sur votre corps.**

   ![La confirmation avant l'insertion de la canule](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. À l'étape **Insérer canule**, **AAPS** définit votre programme basal et le pod insère la canule. Cela peut prendre 1 à 2 minutes. Quand la canule a été insérée, le bouton **Suivant** apparaît. Appuyez sur **Suivant**.

   ***REMARQUE :** Pincer la peau près du pod avant l'insertion de la canule aide la canule à entrer en douceur.*

   ![L'étape Insérer canule en cours](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![L'étape Insérer canule une fois terminée](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. L'étape **Pod activé** s'affiche. Vérifiez que la canule a été insérée correctement. Changez le pod si vous pensez que ce n'est pas le cas. Appuyez sur **Terminer**.

   ![L'étape Pod activé](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. L'écran de la pompe affiche maintenant votre pod actif, avec **État du Pod** *En cours d'exécution*. **Activer Pod** est remplacé par **Désactiver Pod** : vous devez désactiver le pod actif avant de pouvoir en activer un nouveau.

    ***REMARQUE :** Exportez vos paramètres après chaque activation de pod, et copiez le fichier dans un endroit sûr en dehors de votre téléphone (voir [Exporter les paramètres](../Maintenance/ExportImportSettings.md)).*

Si une activation s'est arrêtée après l'amorçage du pod, appuyer sur **Activer Pod** reprend à l'étape **Collez Pod**.

(omnipod5-daily-use)=
## Désactivation, alertes et historique du pod

Cela fonctionne de la même façon qu'avec le DASH :

- [Désactiver Pod](#omnipod-dash-deactivate-pod), et [Supprimer un pod](#omnipod-dash-discard-pod) quand le pod ne répond plus.
- [Reprendre l'injection d'insuline](#omnipod-dash-resuming-insulin-delivery) quand l'injection est restée suspendue après un **Changement de profil**.
- [Mettre en silence les alertes du Pod](#omnipod-dash-silencing-pod-alerts) pour les alertes d'expiration et de réservoir bas.
- [Voir l'historique du Pod](#omnipod-dash-view-pod-history), y compris les petits bolus *Correction du basal* que le pilote envoie de lui-même.

Un pod expire 72 heures après l'activation (**Pod expire le**). Il continue d'injecter de l'insuline pendant une période de grâce de 8 heures et s'arrête à **Fin matériel du Pod**, 80 heures après l'activation.

(omnipod5-settings)=
## Paramètres Omnipod 5

Ouvrez-les avec l'icône **Paramètres** (roue dentée) sur l'écran de la pompe Omnipod 5, ou avec **Paramètres** sur la carte **Omnipod 5** dans **Configuration** > **Pompe**.

Les paramètres sont les mêmes que les paramètres du DASH, en trois sections :

- [Bips de confirmation](#omnipod-dash-settings) : bips du pod pour le bolus, le basal, le **SMB** et le **DBT**.
- **Alertes** : le rappel d'expiration, l'alerte d'expiration et l'alerte de réservoir bas. Quand vous les modifiez pendant qu'un pod est actif, **AAPS** envoie les nouveaux réglages d'alerte au pod.
- **Notifications** : si **AAPS** joue un son quand il n'est pas sûr qu'un **DBT**, un **SMB** ou un bolus a été injecté, et quand l'injection est suspendue.

Il n'y a pas de section **Paramètres Avancés** : l'appairage Bluetooth n'est pas disponible pour l'Omnipod 5.

(omnipod5-troubleshooting)=
## Dépannage

La plupart des problèmes sont les mêmes qu'avec le DASH : voir [Dépannage](#omnipod-dash-troubleshooting) et [Dépannage Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Les problèmes suivants sont propres à l'Omnipod 5.

### Problèmes de certificat

- *Connexion impossible. Une connexion internet est nécessaire pour récupérer votre certificat Omnipod 5.* : connectez le téléphone à internet et appuyez sur **Essayer à nouveau**.
- La connexion GitHub est refusée : vérifiez que l'adresse e-mail de votre compte GitHub est vérifiée et que le compte a été créé il y a au moins 7 jours.
- *Erreur lors de l'importation du certificat* ou *Impossible d'importer le certificat. Veuillez réessayer.* : revenez à l'écran de la pompe et appuyez à nouveau sur **Activer Pod**.
- *La WebView de cet appareil ne prend pas en charge le pont de certificat.* : mettez à jour **Android System WebView** depuis le Google Play Store et réessayez.

### Commandes incertaines

Si le téléphone perd le contact avec le pod pendant l'envoi d'une commande, **AAPS** peut ne pas savoir si la commande a été exécutée. Il affiche alors une notification, par exemple *Impossible de vérifier si le bolus SMB (0,55 U) a été injecté. Actualisez l'état du pod pour confirmer ou refuser cette commande.*

Appuyez sur **Actualiser** sur l'écran de la pompe Omnipod 5 dès que le pod est à portée. Tant que la commande incertaine n'est pas confirmée ou refusée, **AAPS** n'envoie pas de nouveaux bolus ni de nouveaux **DBT** (*Une dose précédente n'a pas pu être confirmée avec le pod, une nouvelle dose n'a donc pas été envoyée.*).

### Pannes du pod

Quand un pod tombe en panne, il arrête d'injecter de l'insuline et bipe. **AAPS** affiche une notification avec le code de la panne. Le champ **Notification du PDM** de l'écran de la pompe vous indique ce qui s'est passé, comme le ferait l'application Omnipod 5, par exemple *Blocage détecté. L'injection d'insuline a été arrêtée. Changez le Pod maintenant. Vérifiez votre glycémie.*

Vérifiez votre glycémie, puis [désactivez le pod](#omnipod-dash-deactivate-pod) et activez-en un nouveau. Un pod en panne ne peut pas être réutilisé.

(omnipod5-help)=
## Où obtenir de l'aide

Le pilote Omnipod 5 est réalisé par des bénévoles. Lisez d'abord cette page et la [page Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Ensuite, posez votre question dans le canal *#AAPS* sur **Discord** ([lien d'invitation](https://discord.gg/4fQUWHZ4Mw)) ou consultez [Où trouver de l'aide](../GettingHelp/WhereCanIGetHelp.md). Signalez les bugs dans les [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) avec vos [fichiers log](../GettingHelp/AccessingLogFiles.md).
