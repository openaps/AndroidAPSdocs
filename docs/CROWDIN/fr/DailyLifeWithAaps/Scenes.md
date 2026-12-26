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
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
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

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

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

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![Le panneau Scénarii pendant qu'un scénario est actif](../images/v4/Scenes/scenes_sheet_active.png)

Quand la durée se termine d'elle-même, les changements sont annulés tout de suite et la bannière devient **Scénario terminé** avec un bouton **Fermer**. Fermer enlève seulement la bannière de l'écran — le scénario lui-même est déjà terminé. Les règles d'automatisation et un scénario enchaîné continuent donc sans attendre.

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

## Lancer des scénarios depuis l'automatisation

Un scénario ne doit pas forcément être démarré à la main — l'**Automatisation** peut le lancer pour vous. Quand vous ajoutez une action à une règle d'automatisation (**Gestion → Automatisation**), le choix des actions contient une catégorie **Scénarii** :

- **Exécuter le scénario** — active un scénario quand les déclencheurs de la règle se déclenchent (par exemple à une heure fixée, quand vous arrivez quelque part, ou quand la glycémie passe un seuil).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Activer le scénario** / **Désactiver le scénario** — rend un scénario disponible (ou indisponible) sans l'activer.

![Les actions « Scénarii » dans le choix des actions de l'automatisation](../images/v4/Scenes/automation_scene_action.png)

L'automatisation peut aussi **réagir à** un scénario : la liste des déclencheurs contient un déclencheur **Scénario**. Une règle peut ainsi s'exécuter seulement pendant qu'un scénario précis est actif. Avec l'**action de fin** d'un scénario (annuler, notifier ou enchaîner un autre scénario), cela permet aux scénarios de démarrer, de s'enchaîner et de se terminer automatiquement.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Scénarios avec maître/client et une montre

Le **scénario actif est synchronisé** sur tous vos appareils associés — activez-le sur un téléphone et les autres l'affichent aussi.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Voir [Contrôle maître ↔ client](../RemoteFeatures/ClientMasterControl.md) pour savoir comment cela fonctionne.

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
