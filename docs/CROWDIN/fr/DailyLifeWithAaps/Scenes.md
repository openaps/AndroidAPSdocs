(scenes)=
# Scénarios (préréglages de situation)

Un **scénario** est un préréglage avec un nom qui applique un **ensemble d'actions en une seule fois**. Par exemple, un préréglage *Sommeil*, *Exercice* ou *Journée de maladie* change votre profil, définit une cible temporaire, active ou désactive les SMB et ajoute une note Careportal en un seul appui, si vous le voulez pour une durée fixée.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Qu'est-ce qu'un scénario

Au lieu de changer plusieurs réglages à la main chaque fois qu'une situation revient, vous les configurez une seule fois dans un scénario et vous l'activez en un seul appui. Un scénario peut regrouper n'importe laquelle de ces actions :

- **Changement de profil** — change de profil et/ou l'ajuste en pourcentage (par ex. 70 %).
- **Cible Temp** — définit une cible temporaire (par ex. *Activité*, *Repas imminent* ou une valeur personnalisée).
- **SMB activé/désactivé** — activer ou désactiver les super-micro-bolus pendant que le scénario est actif. Le scénario ne change pas votre paramètre **Activer SMB** : pendant qu'il est en cours, c'est le scénario qui décide, et le paramètre s'applique à nouveau quand le scénario se termine.
- **Mode de la boucle** — change le mode de fonctionnement (par ex. vers un mode plus prudent).
- **Note Careportal** — enregistre un événement (par ex. *Exercice*, *Maladie*) pour qu'il apparaisse sur le graphique et dans Nightscout.

Un scénario a aussi une **durée** — un temps fixe (minutes/heures/jours) ou *Indéfini (fin manuelle)* — et une **action de fin** qui s'exécute quand il se termine : soit une **notification**, soit un **enchaînement** vers un autre scénario (par exemple *Journée de maladie → Exercice*).

---

## Gérer les scénarios

Ouvrez **Gestion → Scénarii** pour voir, créer, modifier, activer/désactiver et réordonner vos scénarios.

![L'écran de gestion des scénarios](../images/v4/Scenes/scenes_list.png)

Chaque carte de scénario affiche :

- une **case à cocher** pour activer/désactiver le scénario,
- une **icône** et un **nom**,
- un résumé — *« N actions, durée »*, et le **→ scénario enchaîné** s'il s'enchaîne avec un autre scénario,
- et trois boutons : **▶ activer**, **✏️ modifier**, **🗑️ supprimer**.

Appuyez sur le bouton **+** pour créer un nouveau scénario.

---

## Créer ou modifier un scénario

### Créer à partir d'un modèle

Pour **créer** un scénario, appuyez sur le bouton **+** de l'écran Scénarii. La première étape est **Créer à partir d'un modèle** : choisissez un scénario prêt à l'emploi pour une situation courante — *Exercice*, *Journée de maladie*, *Journée de maladie avec vomissements*, *Sommeil*, *Nuit après exercice*, *Pré-repas*, *Alcool*, *Conduite*, *Baignade*, *Phase lutéale*, *Météo chaude*, *Acte médical* — ou partez d'un scénario *Vide*. Chaque modèle **pré-remplit les actions recommandées** et vous pouvez tout ajuster dans les étapes suivantes. Par exemple, le modèle *Sommeil* dure 8 heures et définit une cible temporaire : il choisit votre préréglage de cible temporaire *Manuel* si vous en avez un, sinon vous choisissez un préréglage à l'étape *Cible Temp*.

![« Créer à partir d'un modèle » — choisir un point de départ](../images/v4/Scenes/templates_picker.png)

Après le choix d'un modèle, son but est expliqué — *quand* et *pourquoi* l'utiliser — avant que vous continuiez :

![L'explication d'un modèle](../images/v4/Scenes/template_explanation.png)

### Parcourir les actions étape par étape

Le reste de l'éditeur est un court assistant **étape par étape**. Chaque étape correspond à un type d'action avec un interrupteur *« Inclure … dans le scénario »*. Activez-le seulement pour les actions que ce scénario doit faire, et laissez les autres désactivées.

![L'éditeur de scénario — l'étape Changement de profil](../images/v4/Scenes/scene_editor.png)

Passez d'une étape à l'autre avec **Suivant**/**Précédent** : *Changement de profil*, *Cible Temp*, *SMB*, *Mode de la boucle*, *Note Careportal*, puis la **durée**, l'**action de fin** (notifier ou enchaîner un autre scénario), et enfin le **nom et l'icône** du scénario. Enregistrez quand vous avez fini. (Pour **modifier** un scénario existant, appuyez sur son bouton **✏️** — vous arrivez directement dans ces étapes.)

Chaque étape commence par une courte explication de ce que fait l'action. Les étapes ressemblent à ceci, ici avec le modèle *Exercice* :

**Cible Temp** — saisissez la valeur cible. Les boutons **Charger la cible depuis** en dessous copient la cible d'un de vos préréglages de cible temporaire. Le scénario garde sa propre valeur : si vous changez le préréglage plus tard, le scénario ne change pas.

![L'étape Cible Temp](../images/v4/Scenes/scene_editor_step3.png)

**SMB** — active ou désactive les SMB pendant que le scénario est actif :

![L'étape SMB](../images/v4/Scenes/scene_editor_step4.png)

**Mode** — change le mode de la boucle, si vous le voulez :

![L'étape Mode](../images/v4/Scenes/scene_editor_step5.png)

**Careportal** — le type d'événement et la note à enregistrer :

![L'étape Careportal](../images/v4/Scenes/scene_editor_step6.png)

**Durée** — combien de temps le scénario reste actif ; 0 veut dire jusqu'à ce que vous le terminiez vous-même :

![L'étape Durée](../images/v4/Scenes/scene_editor_step7.png)

**Scénario suivant** — si vous le voulez, le scénario qui démarre quand celui-ci se termine :

![L'étape Scénario suivant](../images/v4/Scenes/scene_editor_followup.png)

**Scénario** — le nom et l'icône. Appuyez sur **Terminer** pour enregistrer :

![L'étape nom et icône](../images/v4/Scenes/scene_editor_step9.png)

---

## Activer un scénario

Activez un scénario depuis la liste **Scénarii** (le bouton **▶**) ou depuis l'entrée **Scénarii** de la barre de navigation en bas. Dans le panneau **Scénarii** de la barre de navigation en bas, chaque scénario affiche le même résumé que dans la liste des scénarios, et le **crayon** en haut du panneau ouvre **Gestion → Scénarii** pour créer ou modifier vos scénarios.

![Le panneau Scénarii de la barre de navigation en bas](../images/v4/Scenes/scenes_sheet.png)

Si la [protection des bolus](#Preferences-protection) est activée, **AAPS** la demande avant de démarrer ou de terminer un scénario. Pour modifier un scénario, c'est la [protection des paramètres](#Preferences-settings-protection) qui est demandée.

Avant que quoi que ce soit soit appliqué, vous recevez une **confirmation** qui liste exactement ce que le scénario va faire. Vous pouvez ainsi la vérifier :

![Confirmation d'activation du scénario, avec la liste des actions regroupées](../images/v4/Scenes/scene_confirmation.png)

Si le scénario s'enchaîne avec un autre, la confirmation se termine par **→** et le nom de ce scénario suivant, comme dans la liste des scénarios.

Quand vous démarrez le scénario depuis l'entrée **Scénarii** de la barre de navigation en bas, la confirmation est une boîte de dialogue plus simple avec la même liste d'actions. Appuyez sur **OK** pour activer :

![Confirmation du scénario quand il est démarré depuis la barre de navigation en bas](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Après votre confirmation, les actions sont appliquées et le **scénario actif** est affiché en haut de l'écran principal avec un bouton **Terminer le scénario**. Si le scénario s'enchaîne avec un autre, la bannière indique aussi le nom de ce scénario suivant :

![La bannière du scénario actif sur l'écran principal, avec le bouton Terminer le scénario](../images/v4/Scenes/scene_active_banner.png)

Les actions du scénario restent actives jusqu'à ce que :

- sa **durée** se termine (l'**action de fin** s'exécute — une notification, ou l'enchaînement vers le scénario suivant), ou
- vous appuyiez sur **Terminer le scénario** pour le terminer à la main. Si le scénario s'enchaîne avec un autre, vous avez deux choix : **Aller à** (passer au scénario suivant : le scénario actif se termine et le suivant démarre tout de suite), ou **Terminer le scénario** (le scénario actif se termine et le suivant ne démarre pas).

Un scénario sans scénario suivant vous demande seulement de confirmer :

![Boîte de dialogue Terminer le scénario](../images/v4/Scenes/scene_end_dialog.png)

Terminer un scénario **annule** les changements qu'il a faits (par exemple le changement de profil et la cible temporaire qu'il a lancés). La boîte de dialogue **Terminer le scénario** liste ce qui sera annulé, par exemple *Annuler Cible Temporaire*, *Annuler le changement de profil*, *Réactiver SMB* ou *Annuler le remplacement du mode actif*. Les saisies Careportal faites par le scénario restent : la boîte de dialogue indique alors *Les entrées CarePortal ne seront pas annulées*. La confirmation demande *Mettre fin au scénario "..." et annuler les modifications ?* et liste ce qui sera annulé, une ligne par modification : par exemple *Annuler Cible Temporaire*, *Annuler le changement de profil*, *Réactiver SMB* ou *Annuler le remplacement du mode actif*. Les notes du careportal restent : la liste se termine alors par *Les entrées CarePortal ne seront pas annulées*. Vous obtenez la même confirmation, que vous terminiez le scénario depuis la bannière de l'écran principal ou depuis l'écran Scénarii.

Pendant qu'un scénario est actif, le panneau **Scénarii** de la barre de navigation en bas reste disponible pour démarrer un autre scénario :

![Le panneau Scénarii pendant qu'un scénario est actif](../images/v4/Scenes/scenes_sheet_active.png)

Quand la durée se termine d'elle-même, les changements sont annulés tout de suite et la bannière devient **Scénario terminé** avec un bouton **Fermer**. Fermer enlève seulement la bannière de l'écran — le scénario lui-même est déjà terminé. Les règles d'automatisation et un scénario enchaîné continuent donc sans attendre.

(scenes-change-running)=
### Modifier le scénario en cours

Vous n'avez pas besoin de terminer un scénario pour l'ajuster. Pendant qu'un scénario est en cours, une carte en haut du panneau **Scénarii** montre ce qu'il fait maintenant : le **pourcentage du profil**, la **cible**, les **SMB** et l'heure de **fin**. Pour ouvrir le panneau, appuyez sur **Scénarii** dans la barre de navigation en bas ou appuyez sur la bannière du scénario sur l'écran principal.

- Changez une valeur avec **−** et **+**. Le pourcentage du profil change par pas de 5. Une valeur modifiée est affichée dans la couleur d'accentuation.
- Appuyez sur **Appliquer**. Comme quand vous démarrez un scénario, vous obtenez une confirmation qui liste le changement avant que quoi que ce soit ne soit appliqué.
- **Fin** termine le scénario.

Une valeur que le scénario ne règle pas montre ce qui s'applique maintenant. Si vous la changez, elle devient une partie du scénario et se termine avec lui. Un scénario sans fin affiche *Jusqu'à ce que vous le terminiez* : sa fin ne peut pas être déplacée. Changer la fin n'envoie rien de nouveau à la pompe ; un scénario suivant se décale avec la nouvelle fin.

(scenes-ongoing)=
### Le scénario Temporaire

Quand aucun scénario n'est en cours, la carte en haut du panneau **Scénarii** s'appelle **Temporaire** (*Modifier le pourcentage du profil, la cible ou les SMB pendant un certain temps*). Appuyez dessus pour l'ouvrir, réglez les valeurs voulues et l'heure de fin, puis appuyez sur **Démarrer**. Cela démarre un scénario fait seulement de ces valeurs :

- Il n'est pas enregistré dans votre liste de scénarios.
- Il a toujours une fin. La carte propose une heure à partir de maintenant ; déplacez la fin selon vos besoins.
- Une fois en cours, il se comporte comme tout autre scénario : vous pouvez le modifier ou le terminer depuis la même carte.

Grâce au scénario Temporaire, le bouton **Scénarii** de la barre de navigation en bas est là même si vous n'avez créé aucun scénario.

(scenes-locks)=
### Ce que vous ne pouvez pas changer pendant qu'un scénario est en cours

Un scénario en cours gère la cible temporaire et le profil, pour que sa fin puisse annuler ce qu'il a réglé. Pendant qu'un scénario est en cours :

- Un **changement de profil** ou une **cible temporaire** à part est refusé, avec le message *Le scénario « … » est en cours. Modifiez cette valeur dans le scénario ou terminez d'abord le scénario.* C'est pareil depuis le téléphone, **AAPSClient**, les commandes SMS et la montre. Changez plutôt la valeur dans le scénario (voir ci-dessus), ou terminez le scénario.
- Sur l'écran principal, un appui sur le profil ou sur la cible ouvre le panneau **Scénarii** au lieu de l'écran Profil ou Cible Temp.
- Une cible temporaire **Hypo** est toujours autorisée, et la terminer aussi. Pendant qu'une cible temporaire Hypo est en cours, la cible sur l'écran principal ouvre l'écran Cible Temp comme d'habitude.
- Un bolus avec une cible temporaire *Repas imminent* est quand même injecté. Seule la cible temporaire n'est pas appliquée, et la confirmation indique *Cible temporaire non définie : le scénario « … » est en cours*.
- [Autotune](../AdvancedOptions/Autotune.md) garde son profil ajusté, mais attend la fin du scénario pour faire le changement de profil.
- Le **mode de fonctionnement** et le paramètre **Activer SMB** ne sont pas verrouillés. Sous **Activer SMB**, une note vous dit quand un scénario décide des SMB, par exemple *Le scénario Sport désactive les SMB. Ce paramètre s'applique à nouveau quand le scénario se termine.* Quand un scénario désactive les SMB, le résultat de la boucle indique *SMB désactivé par le scénario …*. Un scénario peut aussi activer les SMB, mais vos objectifs, votre pompe, le mode de fonctionnement et max IOB peuvent toujours interdire les SMB.

---

## Lancer des scénarios depuis l'automatisation

Un scénario ne doit pas forcément être démarré à la main — l'**Automatisation** peut le lancer pour vous. Quand vous ajoutez une action à une règle d'automatisation (**Gestion → Automatisation**), le choix des actions contient une catégorie **Scénarii** :

- **Exécuter le scénario** — active un scénario quand les déclencheurs de la règle se déclenchent (par exemple à une heure fixée, quand vous arrivez quelque part, ou quand la glycémie passe un seuil).
- **Arrêter le scénario** — terminer un scénario avant la fin de sa durée, par exemple quand vous quittez un lieu. Il termine le scénario choisi seulement si ce scénario est celui en cours maintenant, et il ne démarre pas le scénario suivant.
- **Activer le scénario** / **Désactiver le scénario** — rend un scénario disponible (ou indisponible) sans l'activer.

![Les actions « Scénarii » dans le choix des actions de l'automatisation](../images/v4/Scenes/automation_scene_action.png)

L'automatisation peut aussi **réagir à** un scénario : la liste des déclencheurs contient un déclencheur **Scénario**. Une règle peut ainsi s'exécuter seulement pendant qu'un scénario précis est actif. Avec l'**action de fin** d'un scénario (annuler, notifier ou enchaîner un autre scénario), cela permet aux scénarios de démarrer, de s'enchaîner et de se terminer automatiquement.

Pendant qu'un scénario est en cours, les actions d'Automatisation qui démarrent ou arrêtent une cible temporaire, changent de profil ou changent le pourcentage du profil ne s'exécutent pas, car c'est le scénario qui gère ces valeurs. Pour qu'une seule règle passe d'un scénario au suivant, ou règle une cible temporaire après un scénario, placez **Arrêter le scénario** en premier dans la liste des actions de la règle — voir [l'ordre des actions](#Automations-order-of-actions).

---

## Scénarios avec maître/client et une montre

Le **scénario actif est synchronisé** sur tous vos appareils associés — activez-le sur un téléphone et les autres l'affichent aussi.

Un **client** appairé (**AAPSClient**) peut aussi activer, modifier ou terminer un scénario, et démarrer le scénario Temporaire : la demande est envoyée au **maître**, qui rédige la confirmation et l'applique sur son propre état. Il faut pour cela le [rôle](#client-master-control-roles) *Aidant* ou supérieur, et la même version d'**AAPS** sur les deux téléphones. Voir [Contrôle maître ↔ client](../RemoteFeatures/ClientMasterControl.md) pour savoir comment cela fonctionne.

(scenes-from-watch)=
### Depuis une montre Wear OS

Les scénarios sont disponibles sur une **montre Wear OS** sous forme de **tuile Scénario**. Faites glisser jusqu'à la tuile **Scénario** dans le carrousel de tuiles de la montre (ajoutez-la d'abord depuis la liste des tuiles du carrousel si elle n'y est pas encore) et appuyez sur le scénario que vous voulez démarrer :

![La tuile Scénario sur une montre Wear OS](../images/v4/Scenes/scene_watch_tile.png)

La tuile a quatre emplacements. Par défaut, chaque emplacement se remplit **automatiquement** avec le suivant de vos scénarios activés, dans l'ordre qu'ils ont sur le téléphone. Pour choisir vous-même, **faites un appui long sur la tuile** et ouvrez ses réglages : pour chacun des quatre emplacements, vous pouvez garder **Automatique**, épingler un **scénario précis**, ou choisir **Aucun** pour laisser l'emplacement vide. Un emplacement épinglé à un scénario qui a été supprimé ou désactivé depuis affiche **Indisponible** — choisissez un autre scénario pour cet emplacement.

La montre affiche ensuite une confirmation — appuyez sur **✓** pour activer, ou faites glisser vers l'arrière pour annuler :

![Confirmer un scénario sur la montre](../images/v4/Scenes/scene_watch_confirm.png)

Comme sur un client, **c'est le maître qui crée la confirmation et exécute le scénario** ; la montre transmet seulement la demande (via le téléphone client, si la montre est associée à un client).

Pendant qu'un scénario est en cours — ou que sa bannière **Scénario terminé** est encore affichée sur le téléphone — la tuile affiche un bouton **Fin** avec le nom du scénario en dessous. Appuyez dessus pour terminer le scénario actif, ou pour effacer la bannière restante, depuis votre poignet.

Si le scénario en cours s'enchaîne avec un autre, la tuile affiche aussi un bouton **Ignorer** avec le nom du scénario suivant en dessous. Ce sont les deux mêmes choix que sur le téléphone :

- **Fin** — le scénario actif se termine. La confirmation vous indique que le scénario suivant ne démarrera pas.
- **Ignorer** — le scénario actif se termine et le scénario suivant démarre tout de suite. La confirmation indique le nom des deux scénarios.

L'[écran Statut de la boucle](#WearOsSmartwatch-loop-status) de la montre affiche aussi le scénario actif, le temps restant et son scénario suivant.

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
