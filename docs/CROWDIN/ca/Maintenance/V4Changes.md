(v4-changes)=
# Què ha canviat a AAPS v4

Aquesta pàgina recull els **canvis de funcionament** més importants entre **AAPS** v3 i v4 (coses que funcionen d'una altra manera, que s'han mogut o que s'han eliminat), perquè els usuaris actuals sàpiguen què poden esperar quan actualitzin. Vegeu també les [Notes de la versió](ReleaseNotes.md) i la guia [Actualitzar a una nova versió o branca](UpdateToNewVersion.md).

```{contents} Table of contents
:depth: 2
:local: true
```

---

## S'ha eliminat NSClient v1

**AAPS** v3 incloïa **dos** plugins de sincronització amb Nightscout:

- **NSClient**: el client antic (l'antiga API REST / socket.io de Nightscout, també anomenada *«v1»*), i
- **NSClientV3**: el client per a la nova **API v3** de Nightscout.

A **AAPS** v4 s'ha **eliminat** el plugin antic **NSClient (v1)**. Per sincronitzar amb Nightscout només queda **NSClientV3**.

```{admonition} What you need to do
:class: important
Si vosaltres (o el vostre seguidor amb **AAPSClient**) encara sincronitzàveu amb l'antic plugin **NSClient (v1)**, canvieu a **NSClientV3** abans o després d'actualitzar:

- Obriu **[Configurador](../SettingUpAaps/ConfigBuilder.md) → Comunicació → NSClientV3**.
- Introduïu la vostra **URL de Nightscout** i un **token d'accés** (NSClientV3 fa servir un token d'accés, *no* l'antic API secret; vegeu [com crear un token](https://nightscout.github.io/nightscout/security/#create-a-token)).
- El vostre lloc de Nightscout ha de ser compatible amb l'**API v3** (Nightscout 15 o posterior). A partir d'**AAPS** 4.0.2 cal Nightscout **15.0.9** o posterior, vegeu [Els aliments es comparteixen a través de Nightscout](#v4changes-food-sync).
- Els websockets són **obligatoris** per al control remot des d'**AAPSClient**, als dos telèfons. A partir d'**AAPS** 4.0.2 no hi ha cap opció per configurar-los, vegeu [El telèfon principal només envia dades a Nightscout](#v4changes-nightscout-upload-only).
- Les dades que **NSClient (v1)** ha escrit a Nightscout no les agafa la **Sincronització completa**, vegeu [El telèfon principal només envia dades a Nightscout](#v4changes-nightscout-upload-only).
```

Això només afecta la manera com l'aplicació es comunica amb Nightscout; les vostres dades a Nightscout no canvien.

---

## La navegació inferior: Tractaments, Escenes i Gestionar

A **AAPS** v3 us movíeu per l'aplicació amb una fila de **pestanyes** (Resum, Accions, Tractaments, …), i diverses funcions eren **plugins** que activàveu al Config Builder (**Accions**, **Automatització**, **Aliments**, …).

A **AAPS** v4 les pestanyes ja no hi són, i tampoc la casella de l'ull del Config Builder que mostrava un plugin com a pestanya. La pantalla principal és el **Resum**, i una **barra de navegació inferior** us dona tres fulls. **Accions, Automatització i Aliments ja no són plugins**: no cal activar res al [Configurador](../SettingUpAaps/ConfigBuilder.md) (el Config Builder amb un nom nou); les seves funcions ara són en aquests fulls.

(v4changes-treatments)=
### Tractaments — introduir i lliurar

El full **Tractaments** és on registreu o lliureu un tractament: **Calculadora de bolus**, **Insulina** (bolus manual), **Carbs**, **Tractament** (insulina i carbohidrats junts), **Calibració**, **CGM** (obre l'aplicació del CGM, si n'hi ha una configurada) i els vostres **[Assistents ràpids](../DailyLifeWithAaps/QuickWizards.md)**.

![El full inferior Tractaments](../images/v4/BehavioralChanges/treatments_sheet.png)

En un **rellotge Wear OS**, els mateixos tractaments s'introdueixen des del **menú AAPS** del rellotge (Calculadora de bolus / Calculadora, e-carbs, Tractament, …):

![Les accions de tractament al menú AAPS del rellotge](../images/v4/BehavioralChanges/treatments_watch.png)

### Escenes

Les vostres configuracions per a cada situació; vegeu [Escenes (configuracions per a cada situació)](../DailyLifeWithAaps/Scenes.md).

(v4changes-manage)=
### Gestionar — gestionar i activar

El full **Gestionar** és on gestioneu i activeu tota la resta: **[Perfil](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)**, **Configuració d'insulina** (les vostres configuracions d'insulina), **[Objectiu temporal](../DailyLifeWithAaps/TempTargets.md)**, configuracions d'**[Assistent ràpid](../DailyLifeWithAaps/QuickWizards.md)**, **[Escenes](../DailyLifeWithAaps/Scenes.md)**, **Automatització**, **Aliments**, **Rotació de punts d'inserció**, **Bomba**, **[Clients autoritzats](../RemoteFeatures/ClientMasterControl.md)**; i també les accions de la bomba que abans eren a la pestanya *Accions* (**Bolus estès**, **Cancel·lar basal temporal**, **Encebar**, **Inserció del sensor**, **Canvi de pila de la bomba**).

![El full inferior Gestionar](../images/v4/BehavioralChanges/manage_sheet.png)

Es conserven totes les vostres regles d'automatització i els aliments que ja teníeu; només ha canviat la manera d'arribar a aquestes funcions.

(screens-action-tab)=
#### On és la pestanya Accions?

**AAPS** 3.x tenia una pestanya «Accions». A **AAPS** 4 les seves funcions són en altres llocs:

* **Canvi de perfil** i **Percentatge de perfil**: toqueu el [nom del perfil](#aaps-screens-profile--target) a la pantalla principal, o **Gestionar → Perfil**. Vegeu [Canviar el percentatge del perfil](#ProfileSwitch-change-percentage).
* **Objectiu temporal**: premeu l'[objectiu](#aaps-screens-profile--target) a la pantalla principal, o **Gestionar → Objectiu temporal**.
* **Encebar**, **Inserció del sensor**, **Control glucèmia** i les altres entrades del portal de cures: al [panell d'estat](#aaps-screens-careportal) desplegat, a **Gestionar** o com a botons d'[Accés ràpid](../DailyLifeWithAaps/QuickLaunch.md).
* **Historial**, **Estadístiques** (TDD): al **menú** (☰).

```{admonition} Profile switch and profile percentage
:class: note
A **AAPS** v3, una pulsació llarga sobre el nom del perfil obria el diàleg de canvi de perfil (percentatge, durada, objectiu temporal d'activitat). A **AAPS** v4, **toqueu** el nom del perfil (o **Gestionar → Perfil**) i després toqueu el botó rodó **▶** a baix a la dreta per obrir les mateixes opcions. Vegeu [Canviar el percentatge del perfil](#ProfileSwitch-change-percentage).
```

---

(v4changes-read-only-management)=
## La protecció de la configuració ara també bloqueja les pantalles de gestió

A **AAPS** v3, la [Protecció de la configuració](#Preferences-settings-protection) us demanava la contrasenya només quan obríeu la configuració. Sense contrasenya, encara podíeu afegir o editar perfils a la pestanya **Perfil local**.

A **AAPS** v4, la protecció de la configuració també cobreix l'edició a les pantalles de gestió: **Perfil**, **Configuració d'insulina**, **Objectiu temporal** i **Assistent ràpid**. Si la vostra configuració està bloquejada, aquestes pantalles s'obren **només de lectura**:

- Podeu veure les entrades, fer-les servir o prémer **▶ Activar**.
- Els botons **Afegir / Editar / Duplicar / Eliminar** estan **amagats**. Només el **✏️ llapis** de la barra superior mostra que podeu desbloquejar l'edició.

![La pantalla Perfil només de lectura: només Activar a baix, llapis a la barra superior](../images/v4/Profiles/profile_manage_readonly.png)

```{admonition} What you need to do
:class: important
Per afegir, editar, duplicar o eliminar una entrada, toqueu el **✏️ llapis** de la barra superior i introduïu la contrasenya de configuració (o feu servir la biometria). Apareixen els botons.

Si no necessiteu protegir la configuració, podeu desactivar la protecció de la configuració a **Configuració → Protecció**.
```

---

(v4changes-active-insulin)=
## La insulina en ús no es pot editar

A **AAPS** v3 podíeu canviar en qualsevol moment la DIA de la insulina que fèieu servir.

A **AAPS** v4, la insulina marcada com a **ACTIU** a **Gestionar → Configuració d'insulina** apareix en gris: no la podeu editar ni eliminar.

Quan actualitzeu, **AAPS** conserva la insulina i la DIA que ja tenien guardades els canvis de perfil de la v3. Si troba registres antics amb la insulina coneguda però sense DIA, per a aquests registres utilitza una DIA per defecte i mostra un missatge una sola vegada, per exemple *Els registres antics no tenien durada de la insulina, per això s'han utilitzat 9,0 hores per a Lyumjev. Comproveu la configuració d'insulina: els registres ja migrats no s'actualitzen després.* Quan vegeu aquest missatge, comproveu la configuració d'insulina.

Quan [importeu una configuració](#ExportImportSettings-import-from-aaps-3) exportada des d'**AAPS** 3.x, la insulina d'aquesta còpia de seguretat no s'importa. Després de la importació, comproveu la insulina marcada com a **ACTIU** a **Gestionar → Configuració d'insulina**.

```{admonition} What you need to do
:class: important
Per canviar la DIA o el pic, afegiu una insulina nova amb **+**, ajusteu-la, deseu-la i feu **▶ Activar**. Vegeu [Canviar la insulina en ús](#Config-Builder-insulin-change-active).
```

---

(v4changes-remote-control)=
## El control remot des d'AAPSClient necessita emparellament

A **AAPS** v3, **AAPSClient** controlava **AAPS** escrivint tractaments del portal de cures a Nightscout, i no podia lliurar bolus.

A **AAPS** v4, el client i el telèfon principal s'**emparellen** una vegada, i cada ordre va signada. El telèfon principal comprova i confirma cada ordre, i ara un client també pot lliurar un bolus.

- Cada client té un **[rol](#client-master-control-roles)** que limita el que pot fer.
- Els tractaments i els canvis escrits directament a Nightscout (el lloc web, altres aplicacions) ja no s'apliquen, vegeu [El telèfon principal només envia dades a Nightscout](#v4changes-nightscout-upload-only).
- Cada client rep un **[token de Nightscout propi](#client-master-control-own-token)** amb només els permisos que necessita.

```{admonition} What you need to do
:class: important
Al telèfon principal, activeu **Permetre el control des dels clients** (per defecte està desactivat). Emparelleu cada **AAPSClient** amb el telèfon principal: vegeu [Control principal ↔ client](#client-master-control). Amb un token d'administrador al telèfon principal, el telèfon principal mostra un codi QR que configura i empareja el client amb un sol escaneig. Si abans introduïeu tractaments al lloc web de Nightscout, ara introduïu-los en un client emparellat.
```

---

(v4changes-nightscout-upload-only)=
## El telèfon principal només envia dades a Nightscout

{bdg-info}`AAPS 4.0.2+`

Fins a **AAPS** 4.0.1 podíeu triar a la configuració de NSClient què envia **AAPS** a Nightscout i què n'agafa. Mentre el control des dels clients estava activat, el telèfon principal estava en *mode reforçat* i no agafava cap canvi de Nightscout.

A partir d'**AAPS** 4.0.2, aquesta és l'única manera com funciona el telèfon principal:

- El telèfon principal **envia** totes les seves dades a Nightscout, també la glucèmia. S'han eliminat les opcions «**Enviar dades a NS**», «**Enviar dades de glucèmia a NS**» (a l'origen de glucèmia), totes les opcions «**Rebre ... de NS**» i «**Utilitzar websockets**».
- De Nightscout només agafa la glucèmia (quan **Glucèmia NSClient** és el seu origen de glucèmia), la llista d'aliments i les dades d'una **Sincronització completa**. Els tractaments, els objectius temporals, els canvis de perfil, els canvis de mode de funcionament i les eliminacions fets al lloc web de Nightscout o en altres aplicacions no s'apliquen.
- **Permetre el control des dels clients** està **desactivat** per defecte, també en Mode simple. És a **Gestionar → Clients autoritzats** i a la configuració de NSClient, a **Control remot**. Un telèfon principal que ja té clients emparellats el manté activat.
- El telèfon principal només manté un websocket obert mentre **Permetre el control des dels clients** està activat o Nightscout és el seu origen de glucèmia. Si no, consulta Nightscout cada 5 minuts, i les alarmes i els avisos de Nightscout no es mostren.
- La **Sincronització completa** només agafa les dades que un dispositiu principal d'**AAPS** ha escrit a Nightscout. Les dades d'altres aplicacions, i les dades escrites amb l'antiga API v1 de Nightscout (per exemple per **NSClient (v1)** o per l'editor de perfils de Nightscout), no s'agafen. Per agafar-ho tot una vegada, poseu un fitxer buit anomenat `full_sync_all` a `AAPS/extra` abans d'iniciar la **Sincronització completa**. Vegeu [Què agafa el dispositiu principal de Nightscout](#client-master-control-hardened-mode).
- **AAPSClient** ho agafa tot de Nightscout, com abans.

Després de l'actualització, **AAPS** i **AAPSClient** mostren una vegada un avís que explica el canvi. Una instal·lació nova no el mostra.

```{admonition} What you need to do
:class: important
Si abans introduíeu tractaments, objectius temporals o canvis de perfil al lloc web de Nightscout o en altres aplicacions, feu servir un **AAPSClient** emparellat: activeu **Permetre el control des dels clients** al telèfon principal i emparelleu el client, vegeu [Control principal ↔ client](#client-master-control).
```

---

(v4changes-food-sync)=
## Els aliments es comparteixen a través de Nightscout

{bdg-info}`AAPS 4.0.2+`

Fins a **AAPS** 4.0.1, la llista d'aliments només arribava de Nightscout amb una **Sincronització completa**, i un canvi d'aliment fet a **AAPS** no anava a Nightscout.

A partir d'**AAPS** 4.0.2:

- Un aliment que s'afegeix o es canvia a Nightscout arriba a **AAPS** sense una **Sincronització completa**.
- El telèfon principal envia els seus canvis d'aliments a Nightscout. És l'únic telèfon que escriu aliments a Nightscout.
- Un **AAPSClient** emparellat amb el rol **Cuidador** o superior canvia els aliments a través del telèfon principal, tal com canvia els altres registres. Quan el client no està emparellat, no pot contactar amb el telèfon principal o té un rol inferior, la seva llista d'aliments és només de lectura.
- Un aliment que s'elimina a Nightscout (no a **AAPS**) pot quedar al telèfon principal. Elimineu els aliments a **AAPS**.
- **AAPS** necessita Nightscout **15.0.9** o posterior. Amb un Nightscout més antic, un canvi des d'**AAPS** pot fallar per a un aliment creat a l'editor d'aliments de Nightscout, i l'editor d'aliments encara mostra els aliments que **AAPS** ha eliminat. Llavors **AAPS** mostra l'avís *«Nightscout … no és compatible»*. La sincronització continua.

```{admonition} What you need to do
:class: important
Actualitzeu el vostre lloc Nightscout a la versió 15.0.9 o posterior abans d'actualitzar **AAPS**, vegeu [actualitzar el vostre lloc](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version).
```

---

## Les dades de glucèmia duplicades ara canvien el llaç a suspensió per glucèmia baixa

Quan **AAPS** rep la mateixa lectura de glucèmia dues vegades (una insígnia vermella d'avís a la drecera de l'origen de glucèmia de la barra inferior), no pot calcular la tendència de manera fiable, i per això deixa de donar insulina de correcció.

A **AAPS** v3 això passava en silenci: el llaç continuava mostrant-se com a **Llaç tancat**, tot i que ja no podia corregir.

A **AAPS** v4 el canvi és visible. Un llaç tancat canvia al mode **Suspensió per glucèmia baixa (LGS)**, i el diàleg del llaç us diu per què: *«Mode LGS per valors duplicats a l'origen de glucèmia»*. **AAPS** encara pot reduir o suspendre la basal per protegir-vos de les hipoglucèmies.

```{admonition} What you need to do
:class: important
Trobeu i elimineu les lectures duplicades; vegeu [Senyal d'avís de glucèmia](#aaps-screens-bg-warning-sign).

Quan ja no hi siguin, **AAPS** continua en **Suspensió per glucèmia baixa (LGS)**. No torna a **Llaç tancat** tot sol: toqueu el cercle de glucèmia a la pantalla principal i torneu a seleccionar **Llaç tancat**.
```

---

(v4changes-tidepool)=
## Tidepool: les dades ara apareixen amb el nom de dispositiu AAPS

A **AAPS** v3, les dades enviades a [Tidepool](../SettingUpAaps/Tidepool.md) es mostraven a Tidepool amb un altre nom de dispositiu.

A **AAPS** v4, les dades es mostren amb el nom de dispositiu **AAPS**. Després de l'actualització, **AAPS** comença un conjunt de dades nou a Tidepool. Les dades antigues es queden a Tidepool amb el nom de dispositiu antic.

```{admonition} What you need to do
:class: important
Normalment no cal fer res: les dades noves simplement apareixen amb el nom **AAPS**.

**No** executeu «**Sincronització completa**» mentre les dades antigues encara siguin a Tidepool: llavors les mateixes dades hi serien dues vegades. Si voleu totes les dades amb el nom nou, primer feu servir el botó «**Esborrar totes les dades**» de la [pantalla de Tidepool](#tidepool-menu) (també elimina les dades antigues enviades per **AAPS**), i després executeu «**Sincronització completa**». Només es poden tornar a enviar les dades que encara estan guardades a **AAPS** al vostre telèfon.
```

---


<!-- =====================================================================
     This page is a growing list of v4 behavioral changes.
     Add new changes as their own "## " section, newest grouping as agreed.
     Maintainers: relocate page + images and fix cross-links as needed.
     ===================================================================== -->
