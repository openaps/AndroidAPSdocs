(scenes)=
# Escenes (configuracions per a cada situació)

Una **escena** és una configuració amb nom que aplica un **conjunt d'accions alhora**: per exemple una configuració *Dormir*, *Esport* o *Dia de malaltia* que canvia el perfil, posa un objectiu temporal, activa o desactiva SMB i afegeix una nota al portal de cures amb un sol toc, si voleu durant un temps fix.

```{contents} Table of contents
:depth: 2
:local: true
```

---

## Què és una escena

En lloc de canviar diverses coses a mà cada vegada que torna una situació habitual, les configureu una vegada com a escena i l'activeu amb un toc. Una escena pot agrupar qualsevol d'aquestes accions:

- **Canvi de perfil**: canvia el perfil i/o l'ajusta amb un percentatge (p. ex. 70%).
- **Objectiu temporal**: posa un objectiu temporal (p. ex. *Activitat*, *Menjar aviat* o un valor propi).
- **SMB on/off** — turn super-micro-boluses on or off while the scene is active. The scene does not change your **Enable SMB** setting: while it runs, the scene decides, and the setting applies again when the scene ends.
- **Mode de funcionament**: canvia el mode de funcionament (p. ex. a un mode més prudent).
- **Nota del portal de cures**: registra un esdeveniment (p. ex. *Esport*, *Malaltia*) perquè es vegi al gràfic i a Nightscout.

Una escena també té una **durada** (un temps fix en minuts/hores/dies, o *Indefinida (finalització manual)*) i una **acció final** que s'executa quan s'acaba: o bé un **avís**, o bé pot **encadenar** una altra escena (per exemple *Dia de malaltia → Esport*).

---

## Gestionar les escenes

Obriu **Gestionar → Escenes** per veure, crear, editar, activar/desactivar i reordenar les vostres escenes.

![La pantalla de gestió d'escenes](../images/v4/Scenes/scenes_list.png)

Cada targeta d'escena mostra:

- una **casella** per activar/desactivar l'escena,
- una **icona** i un **nom**,
- un resum, *«N accions, durada»*, i l'**→ escena encadenada** si encadena una altra escena,
- i tres botons: **▶ activar**, **✏️ editar**, **🗑️ eliminar**.

Toqueu el botó **+** per crear una escena nova.

---

## Crear o editar una escena

### Partir d'una plantilla

Per **crear** una escena, toqueu el botó **+** a la pantalla Escenes. El primer pas és **Partir d'una plantilla**: trieu una escena preparada per a una situació habitual (*Esport*, *Dia de malaltia*, *Dia de malaltia — Vòmits*, *Dormir*, *Nit després de l'esport*, *Abans de menjar*, *Alcohol*, *Conduir*, *Bany*, *Fase lútia*, *Temps calorós*, *Procediment mèdic*) o comenceu amb una escena *En blanc*. Cada plantilla **omple per endavant les accions recomanades**, i ho podeu ajustar tot als passos següents. Per exemple, la plantilla *Dormir* dura 8 hores i posa un objectiu temporal: selecciona el vostre objectiu temporal predefinit *Personalitzat* si en teniu un; si no, trieu un objectiu predefinit al pas *Objectiu temporal*.

![«Partir d'una plantilla»: trieu un punt de partida](../images/v4/Scenes/templates_picker.png)

Quan trieu una plantilla, abans de continuar s'explica per a què serveix: *quan* i *per què* fer-la servir.

![L'explicació d'una plantilla](../images/v4/Scenes/template_explanation.png)

### Passar per les accions

La resta de l'editor és un assistent curt **pas a pas**. Cada pas és un tipus d'acció amb un interruptor *«Incloure … a l'escena»*: activeu-lo només per a les accions que voleu que faci aquesta escena, i deixeu les altres desactivades.

![L'editor d'escenes: el pas Canvi de perfil](../images/v4/Scenes/scene_editor.png)

Passeu pels passos amb **Següent**/**Enrere**: *Canvi de perfil*, *Objectiu temporal*, *SMB*, *Mode de funcionament*, *Nota del portal de cures*, després la **durada**, l'**acció final** (avisar o encadenar una altra escena) i, finalment, el **nom i la icona** de l'escena. Deseu quan hàgiu acabat. (Per **editar** una escena que ja existeix, toqueu el seu botó **✏️**: anireu directament a aquests passos.)

Cada pas comença amb una explicació curta del que fa l'acció. Els passos són així, aquí amb la plantilla *Esport*:

**Temporary target** — enter the target value. The **Load target from** buttons under it copy the target of one of your temp target presets. The scene keeps its own value: if you change the preset later, the scene does not change.

![El pas Objectiu temporal](../images/v4/Scenes/scene_editor_step3.png)

**SMB**: activeu o desactiveu SMB mentre l'escena està activa:

![El pas SMB](../images/v4/Scenes/scene_editor_step4.png)

**Mode de funcionament**: si voleu, canvieu el mode del llaç:

![El pas Mode de funcionament](../images/v4/Scenes/scene_editor_step5.png)

**Portal de cures**: el tipus d'esdeveniment i la nota que es registren:

![El pas Portal de cures](../images/v4/Scenes/scene_editor_step6.png)

**Durada**: quant de temps queda activa l'escena; 0 vol dir fins que la finalitzeu vosaltres:

![El pas Durada](../images/v4/Scenes/scene_editor_step7.png)

**Escena següent**: si voleu, l'escena que comença quan aquesta s'acaba:

![El pas Escena següent](../images/v4/Scenes/scene_editor_followup.png)

**Escena**: el nom i la icona. Premeu **Finalitzar** per desar:

![El pas del nom i la icona](../images/v4/Scenes/scene_editor_step9.png)

---

## Activar una escena

Activeu una escena des de la llista **Escenes** (el botó **▶**) o des de l'entrada **Escenes** de la navegació inferior. Al full **Escenes** de la navegació inferior, cada escena mostra el mateix resum que a la llista d'escenes, i el **llapis** a dalt del full obre **Gestionar → Escenes** per crear o editar les vostres escenes.

![El full Escenes de la navegació inferior](../images/v4/Scenes/scenes_sheet.png)

Si la [protecció del bolus](#Preferences-protection) està activada, **AAPS** la demana abans que una escena comenci o s'acabi. Per canviar una escena cal la [protecció de la configuració](#Preferences-settings-protection).

Abans d'aplicar res, rebeu una **confirmació** amb la llista exacta del que farà l'escena, perquè ho pugueu revisar:

![Confirmació d'activació de l'escena, amb la llista de les accions agrupades](../images/v4/Scenes/scene_confirmation.png)

Si l'escena encadena una altra escena, la confirmació acaba amb **→** i el nom de l'escena següent, igual que es mostra a la llista d'escenes.

Quan inicieu l'escena des de l'entrada **Escenes** de la navegació inferior, la confirmació és un diàleg més senzill amb la mateixa llista d'accions. Premeu **OK** per activar-la:

![Confirmació de l'escena quan s'inicia des de la navegació inferior](../images/v4/Scenes/scene_confirmation_from_sheet.png)

Quan confirmeu, s'apliquen les accions i l'**escena activa** es mostra a dalt del resum amb un botó **Finalitzar escena**. Si l'escena encadena una altra escena, la franja també mostra el nom de l'escena següent:

![La franja de l'escena activa al resum, amb el botó Finalitzar escena](../images/v4/Scenes/scene_active_banner.png)

Les accions de l'escena continuen actives fins que:

- s'acaba la seva **durada** (s'executa l'**acció final**: un avís, o encadena l'escena següent), o
- toqueu **Finalitzar escena** per acabar-la a mà. Si l'escena encadena una altra escena, teniu dues opcions: **Passar a** l'escena següent (l'escena activa s'acaba i la següent comença ara), o **Finalitzar escena** (l'escena activa s'acaba i la següent no comença).

Una escena sense escena següent només us demana que confirmeu:

![Diàleg Finalitzar escena](../images/v4/Scenes/scene_end_dialog.png)

Finalitzar una escena **desfà** els canvis que ha fet (per exemple el canvi de perfil i l'objectiu temporal que ha iniciat). El diàleg **Finalitzar escena** mostra el que es desfarà, per exemple *Cancel·lar objectiu temporal*, *Desfer el canvi de perfil*, *Tornar a activar SMB* o *Cancel·lar el canvi de mode de funcionament*. Les entrades del portal de cures fetes per l'escena es queden: llavors el diàleg diu *Les entrades del portal de cures no es desfaran*. La confirmació pregunta *Finalitzar l'escena "..." i desfer els canvis?* i mostra el que es desfarà, una línia per canvi: per exemple *Cancel·lar objectiu temporal*, *Desfer el canvi de perfil*, *Tornar a activar SMB* o *Cancel·lar el canvi de mode de funcionament*. Les notes del portal de cures es queden: llavors la llista acaba amb *Les entrades del portal de cures no es desfaran*. Obteniu la mateixa confirmació tant si finalitzeu l'escena des de la franja de la pantalla principal com des de la pantalla Escenes.

While a scene is active, the **Scenes** sheet of the bottom navigation stays available to start another scene:

![El full Escenes mentre una escena està activa](../images/v4/Scenes/scenes_sheet_active.png)

Quan la durada s'acaba sola, els canvis es desfan de seguida i la franja canvia a **Escena finalitzada** amb un botó **Ignorar**. Ignorar només treu la franja de la pantalla: l'escena ja s'ha acabat, per això les regles d'automatització i una escena encadenada continuen sense esperar.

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

## Activar escenes des de l'Automatització

No cal iniciar una escena a mà: l'**Automatització** la pot executar per vosaltres. Quan afegiu una acció a una regla d'automatització (**Gestionar → Automatització**), el selector d'accions té una categoria **Escenes**:

- **Executar escena**: activa una escena quan s'activen els activadors de la regla (per exemple a una hora fixada, quan arribeu a un lloc o quan la glucèmia passa un llindar).
- **Stop scene** — end a scene before its duration runs out, for example when you leave a place. It only ends the selected scene if that scene is the one running now, and it does not start the follow-up scene.
- **Activar escena** / **Desactivar escena**: fa que una escena estigui disponible (o no disponible) sense activar-la.

![Les accions «Escenes» al selector d'accions de l'Automatització](../images/v4/Scenes/automation_scene_action.png)

L'Automatització també pot **reaccionar a** una escena: la llista d'activadors inclou un activador **Escena**, perquè una regla només s'executi mentre una escena concreta està activa. Junt amb l'**acció final** d'una escena (desfer, avisar o encadenar una altra escena), això permet que les escenes comencin, continuïn i s'acabin automàticament.

While a scene runs, the Automation actions that start or stop a temp target, switch the profile or change the profile percentage do not run, because the scene owns these values. To let one rule switch from one scene to the next, or set a temp target after a scene, put **Stop scene** first in the rule's list of actions — see [the order of the actions](#Automations-order-of-actions).

---

## Escenes amb principal/client i un rellotge

L'**escena activa es sincronitza** entre tots els vostres dispositius emparellats: activeu-la en un telèfon i els altres també la mostren.

A paired **client** (**AAPSClient**) can also activate, change or end a scene, and start the Ongoing scene: the request is sent to the **master**, which authors the confirmation and applies it on its own state. This needs the *Caregiver* [role](#client-master-control-roles) or higher, and the same **AAPS** version on both phones. Vegeu [Control principal ↔ client (control remot signat)](../RemoteFeatures/ClientMasterControl.md) per saber com funciona.

(scenes-from-watch)=
### Des d'un rellotge Wear OS

Les escenes estan disponibles en un **rellotge Wear OS** com a **mosaic Escena**. Llisqueu fins al mosaic **Escena** al carrusel de mosaics del rellotge (si encara no hi és, primer afegiu-lo des de la llista de mosaics del carrusel) i toqueu l'escena que voleu iniciar:

![El mosaic Escena en un rellotge Wear OS](../images/v4/Scenes/scene_watch_tile.png)

El mosaic té quatre posicions. Per defecte, cada posició s'omple **automàticament** amb la següent de les vostres escenes activades, en l'ordre que tenen al telèfon. Per triar-les vosaltres, **manteniu premut el mosaic** i obriu-ne la configuració: per a cadascuna de les quatre posicions podeu deixar **Automàtic**, fixar una **escena concreta** o seleccionar **Cap** per deixar la posició buida. Una posició fixada a una escena que després s'ha eliminat o desactivat mostra **No disponible**: trieu-hi una altra escena.

Després el rellotge mostra una confirmació: toqueu **✓** per activar-la, o llisqueu enrere per cancel·lar:

![Confirmar una escena al rellotge](../images/v4/Scenes/scene_watch_confirm.png)

Igual que en un client, el **dispositiu principal crea la confirmació i executa l'escena**; el rellotge només transmet la petició (a través del telèfon client, si el rellotge està emparellat amb un client).

Mentre una escena està en marxa (o la seva franja **Escena finalitzada** encara es veu al telèfon), el mosaic mostra un botó **Finalitzar** amb el nom de l'escena a sota. Toqueu-lo per finalitzar l'escena activa, o per treure la franja que queda, des del canell.

Si l'escena en marxa encadena una altra escena, el mosaic també mostra un botó **Ometre** amb el nom de l'escena següent a sota. Són les mateixes dues opcions que al telèfon:

- **Finalitzar**: l'escena activa s'acaba. La confirmació us diu que l'escena següent no començarà.
- **Ometre**: l'escena activa s'acaba i l'escena següent comença ara. La confirmació mostra el nom de les dues escenes.

La [pantalla Estat del llaç](#WearOsSmartwatch-loop-status) del rellotge també mostra l'escena activa, el temps que li queda i l'escena següent.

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
