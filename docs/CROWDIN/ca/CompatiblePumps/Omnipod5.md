(omnipod5)=
# Omnipod 5

Aquestes instruccions són per fer servir pods **Omnipod 5** amb **AAPS**.

```{admonition} In development
:class: warning
El controlador d'Omnipod 5 està en desenvolupament. Encara no forma part de cap versió publicada d'**AAPS** i només funciona en compilacions de prova. Les pantalles i els passos d'aquesta pàgina encara poden canviar abans de la publicació.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## Com fa servir AAPS l'Omnipod 5

El controlador d'Omnipod 5 funciona gairebé igual que el [controlador d'Omnipod DASH](../CompatiblePumps/OmnipodDASH.md):

- **AAPS** es connecta al pod pel Bluetooth del telèfon. No cal cap RileyLink ni cap altre dispositiu pont.
- **AAPS** només es connecta per enviar una ordre (per exemple un bolus o una **TBR**) o per llegir l'estat del pod, i es desconnecta just després.
- **AAPS** controla el pod com una bomba normal: estableix les taxes basals, les **TBR**, els bolus i els **SMB**. El mode automàtic propi del pod no es fa servir mai.
- Les dosis i els límits són els mateixos que amb el DASH: bolus en passos de 0,05 U, taxes basals en passos de 0,05 U/h (mínim 0,05 U/h), **TBR** de fins a 30 U/h durant fins a 12 hores.
- Els bolus estesos no són compatibles.

La diferència principal amb el DASH és el **certificat personal**. **AAPS** el necessita per emparellar-se amb un pod Omnipod 5. L'obteniu una sola vegada, abans d'activar el primer pod, iniciant la sessió amb el vostre compte de GitHub (vegeu [Obtenir el certificat d'Omnipod 5](#omnipod5-certificate)).

(omnipod5-requirements)=
## Requisits

- Pods Omnipod 5.
- Un telèfon Android compatible amb Bluetooth Low Energy (vegeu [Telèfons](../Getting-Started/Phones.md)).
- Una compilació d'**AAPS** que inclogui el controlador d'Omnipod 5.
- Un [compte de GitHub](#omnipod5-github-account) amb una adreça de correu electrònic verificada i que tingui com a mínim 7 dies.
- Connexió a internet al telèfon la primera vegada que activeu un pod.
- Un [monitor continu de glucosa (CGM)](../Getting-Started/CompatiblesCgms.md) compatible, connectat a **AAPS** com sempre.

### La seguretat primer

No connecteu **AAPS** a un pod per primera vegada sense tenir:

1. Pods de recanvi (3 o més).
2. Insulina de recanvi i material per a injeccions.
3. Un controlador o una app d'Omnipod 5 que funcioni, per si **AAPS** falla.

### El pod només parla amb AAPS

El dispositiu que activa un pod és l'únic dispositiu que el pot controlar. Quan **AAPS** ha activat un pod, no podeu fer servir el controlador o l'app d'Omnipod 5 amb aquest pod. Tot i així, guardeu el controlador o l'app com a reserva per al pod següent.

### El pod continua lliurant insulina sense AAPS

En l'activació, **AAPS** programa al pod les taxes basals del vostre [**Perfil**](../SettingUpAaps/YourAapsProfile.md) actiu. Les **TBR** que estableix **AAPS** duren un temps limitat. Si el telèfon perd el contacte amb el pod, el pod torna a aquestes taxes basals quan s'acaba la **TBR**.

### Límits del perfil

S'apliquen els mateixos límits que amb el DASH:

- Els perfils d'**AAPS** només admeten taxes basals que comencen a l'hora en punt. Una taxa que comença a les 09:30 s'ha de moure a les 09:00 o a les 10:00.
- Les taxes basals de 0 U/h no són compatibles en un **Perfil**. En lloc d'això, feu servir una **TBR** de zero, **Desconnectar bomba** o **Suspendre el llaç**.

(omnipod5-select)=
## Seleccionar Omnipod 5 a AAPS

1. Obriu el **menú** (☰) a la cantonada superior esquerra de la pantalla principal i seleccioneu **Configurador**.
2. Toqueu **Bomba** i seleccioneu **Omnipod 5** (*«Integració de la bomba per Omnipod 5.»*).
3. Ara la targeta **Omnipod 5** mostra dos botons:
   - **Configuració** obre la [configuració d'Omnipod 5](#omnipod5-settings).
   - **Obrir plugin** obre la [pantalla de la bomba Omnipod 5](#omnipod5-pump-screen).

![El plugin Omnipod 5 seleccionat a Configurador > Bomba](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## La pantalla de la bomba Omnipod 5

Obriu-la amb **Gestionar** > **Bomba**, o amb **Obrir plugin** a la targeta **Omnipod 5**. Aquí activeu i desactiveu els pods, actualitzeu l'estat del pod i consulteu l'historial del pod.

Sense cap pod actiu, el camp **Estat pod** mostra **Cap pod actiu** i es mostra el botó **Activar pod**:

![La pantalla de la bomba Omnipod 5 sense cap pod actiu](../images/v4/Pumps/omnipod5_pump_screen.png)

Amb un pod actiu, la pantalla mostra la informació del pod i el botó **Desactivar pod**:

![La pantalla de la bomba Omnipod 5 amb un pod actiu](../images/v4/Pumps/omnipod5_pump_screen_active.png)

Els camps i els botons són els mateixos que a la pantalla de la bomba DASH: vegeu [Camps](#omnipod-dash-tab) i la llista de botons que hi ha a sota. Algunes notes:

- **Estat del lliurament** només es mostra a les compilacions en mode enginyeria.
- **Reservori** mostra *Queden més de 50,00 U* fins que al pod li queden menys de 50 unitats. Després mostra la quantitat exacta.
- Després d'un error del pod, el camp **Avís del PDM** mostra l'error tal com l'hauria mostrat l'app d'Omnipod 5, per exemple *Bloqueig detectat*, *Pod sense insulina*, *Pod caducat*, *Pod apagat* o *Error del pod*.
- No hi ha cap botó per suspendre el pod. Per aturar el lliurament d'insulina durant una estona, establiu una **TBR** de zero.

La icona **Configuració** (engranatge) de la cantonada superior dreta obre la [configuració d'Omnipod 5](#omnipod5-settings).

(omnipod5-certificate)=
## Obtenir el certificat d'Omnipod 5

**AAPS** necessita un certificat personal per emparellar-se amb els pods Omnipod 5. L'obteniu una sola vegada, iniciant la sessió amb GitHub. Després d'això, podeu activar pods nous sense connexió a internet.

No cal que comenceu aquest pas vosaltres mateixos: quan premeu **Activar pod** i encara no hi ha cap certificat instal·lat, **AAPS** obre primer la pantalla **Importar certificat**.

(omnipod5-github-account)=
### El vostre compte de GitHub

Feu servir el compte de GitHub que feu servir per compilar **AAPS**. El compte ha de:

- tenir una **adreça de correu electrònic verificada**: heu d'haver fet clic a l'enllaç de confirmació que us ha enviat GitHub,
- tenir com a mínim **7 dies**.

Si encara no teniu cap compte de GitHub, vegeu [Compilar AAPS](../SettingUpAaps/BuildingAaps.md). Creeu-lo com a mínim una setmana abans de començar amb l'Omnipod 5.

### Passos

1. Assegureu-vos que el telèfon està connectat a internet. Obriu la pantalla de la bomba Omnipod 5 i premeu **Activar pod**.

   Si no hi ha connexió a internet, **AAPS** mostra *No es pot connectar. Cal una connexió a internet per obtenir el certificat d'Omnipod 5.* Connecteu el telèfon a internet i premeu **Tornar-ho a provar**.

   ![La pantalla Importar certificat sense connexió a internet](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. S'obre la pantalla **Importar certificat** i carrega la pàgina **Connect O5 to AAPS**. Llegiu-la i premeu **Sign in with GitHub**.

   El vostre inici de sessió de GitHub només es fa servir per a aquest pas. **AAPS** no el desa.

   ![La pàgina Connect O5 to AAPS](../images/v4/Pumps/omnipod5_certificate_github.png)

3. S'obre la pàgina d'inici de sessió de GitHub: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager és el servei que emet el vostre certificat. Introduïu el vostre nom d'usuari o adreça de correu electrònic de GitHub i la contrasenya, i premeu **Sign in**.

   ![La pàgina d'inici de sessió de GitHub](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. Si feu servir l'autenticació de dos factors a GitHub, confirmeu l'inici de sessió com ho feu normalment. Per exemple, obriu l'app GitHub Mobile i introduïu els dígits que es mostren al telèfon.

   ![La pàgina d'autenticació de dos factors de GitHub](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. Durant un moment es mostra *You are being redirected to the authorized application*. Espereu: no cal que toqueu l'enllaç.

   ![La pàgina de redirecció](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS** mostra *Certificat d'Omnipod 5 importat* i l'assistent d'activació s'obre al pas **Omplir pod**. Continueu amb [Activar pod](#omnipod5-activate-pod), pas 2.

GitHub us envia un correu electrònic que diu que una aplicació de tercers (*OSAID Keymanager*) amb l'abast *user:email* s'ha autoritzat per al vostre compte. És normal: el servei només llegeix la vostra adreça de correu electrònic per comprovar el compte.

![El correu electrònic de GitHub després d'iniciar la sessió](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
El certificat es desa xifrat al telèfon. No forma part de la configuració exportada. Després de reinstal·lar **AAPS** o en un telèfon nou, **AAPS** us demana que torneu a iniciar la sessió amb GitHub la propera vegada que premeu **Activar pod**. Assegureu-vos que en aquell moment el telèfon té connexió a internet.
```

(omnipod5-activate-pod)=
## Activar pod

1. Obriu la pantalla de la bomba Omnipod 5 (**Gestionar** > **Bomba**) i premeu **Activar pod**.

   La primera vegada, **AAPS** primer us demana que [obtingueu el certificat](#omnipod5-certificate).

   Si mai no heu activat cap **perfil** a **AAPS**, l'assistent primer mostra el pas **Cal un perfil**: seleccioneu el perfil que s'aplicarà en l'activació i continueu.

2. Al pas **Omplir pod**, ompliu un pod nou amb prou insulina per a 3 dies, **com a mínim 80 unitats**. Escolteu els dos bips del pod: volen dir que s'ha omplert el mínim de 80 unitats. Buideu del tot la xeringa d'ompliment, encara que ja hàgiu sentit els dos bips. No traieu encara el tap de l'agulla del pod.

   ***NOTA:** L'encebament del pod fa servir unes 3–10 unitats. Tingueu-ho en compte quan calculeu la insulina que necessiteu per a 3 dies.*

   Mantingueu el pod nou a prop del telèfon i premeu **Següent**.

   ![El pas Omplir pod](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. Si feu servir més d'una insulina a **AAPS**, es mostra el pas **Seleccionar insulina**. **S'activarà** mostra la insulina que farà servir **AAPS**. Si heu omplert el pod amb una altra insulina, premeu **Canviar** i seleccioneu-la. **AAPS** aplica un **canvi de perfil** amb aquesta insulina quan acaba l'activació. Premeu **Següent**.

   ![El pas Seleccionar insulina](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. Al pas **Inicialitzar pod**, **AAPS** s'emparella amb el pod nou i l'enceba. Sentiu un clic i després una sèrie de tics mentre el pod s'enceba. Quan s'ha acabat, apareix el botó **Següent**. Premeu **Següent**.

   ![El pas Inicialitzar pod durant l'emparellament](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![El pas Inicialitzar pod quan s'ha acabat](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   Si es mostra un error com *Ha fallat l'escaneig* o *S'han trobat massa pods*, premeu **Reintentar**. Amb *S'han trobat massa pods*, primer allunyeu-vos d'altres pods que estiguin esperant per ser activats.

5. Si gestioneu la rotació del punt d'infusió de la bomba a **AAPS** (**Gestionar la rotació del punt d'infusió de la bomba** a la configuració de [Rotació de punts d'inserció](#Aapsscreens-site-rotation)), es mostra el pas **Punt d'inserció**. Toqueu al diagrama del cos el lloc on col·locareu el pod i premeu **Següent**, o premeu **Ometre**.

   ![El pas Punt d'inserció](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. Prepareu el punt d'infusió: renteu-vos les mans, netegeu la pell amb aigua i sabó o amb una tovalloleta d'alcohol, i deixeu-la assecar del tot.

   Al pas **Adherir pod**, traieu el tap de l'agulla del pod. Si la cànula o qualsevol altra cosa surt del pod, **ATUREU-VOS**: premeu **Cancel·lar** i torneu a començar amb un pod nou. Si tot sembla normal, traieu el paper protector de l'adhesiu i enganxeu el pod al punt que heu triat. Premeu **Següent**.

   ![El pas Adherir pod](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. Un diàleg us demana que ho confirmeu: *Quan premeu OK, s'inserirà la cànula.* **Premeu OK només quan el pod estigui enganxat al cos.**

   ![La confirmació abans d'inserir la cànula](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. Al pas **Inserir cànula**, **AAPS** estableix la vostra programació basal i el pod insereix la cànula. Això pot trigar 1–2 minuts. Quan s'ha inserit la cànula, apareix el botó **Següent**. Premeu **Següent**.

   ***NOTA:** Si pessigueu la pell a prop del pod abans d'inserir la cànula, la cànula entra més fàcilment.*

   ![El pas Inserir cànula en curs](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![El pas Inserir cànula quan s'ha acabat](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. Es mostra el pas **Pod activat**. Comproveu que la cànula s'ha inserit correctament. Canvieu el pod si creieu que no. Premeu **Finalitzar**.

   ![El pas Pod activat](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. Ara la pantalla de la bomba mostra el vostre pod actiu, amb **Estat pod** *Funcionant*. **Activar pod** es canvia per **Desactivar pod**: heu de desactivar el pod actiu abans de poder activar-ne un de nou.

    ***NOTA:** Exporteu la configuració després de cada activació del pod i copieu el fitxer a un lloc segur fora del telèfon (vegeu [Exportar configuració](../Maintenance/ExportImportSettings.md)).*

Si una activació s'ha aturat després de l'encebament del pod, en prémer **Activar pod** continua des del pas **Adherir pod**.

(omnipod5-daily-use)=
## Desactivació, alertes i historial del pod

Funcionen igual que amb el DASH:

- [Desactivar pod](#omnipod-dash-deactivate-pod), i [Descartar un pod](#omnipod-dash-discard-pod) quan el pod ja no respon.
- [Reprendre el lliurament d'insulina](#omnipod-dash-resuming-insulin-delivery) quan el lliurament s'ha quedat suspès després d'un **Canvi de perfil**.
- [Silenciar les alertes del pod](#omnipod-dash-silencing-pod-alerts) per a les alertes de caducitat i de reservori baix.
- [Veure l'historial del pod](#omnipod-dash-view-pod-history), inclosos els petits bolus de *Correcció de basal* que el controlador envia per si mateix.

Un pod caduca 72 hores després de l'activació (**El pod expira**). Continua lliurant insulina durant un període de gràcia de 8 hores i s'atura a **Fi definitiva del pod**, 80 hores després de l'activació.

(omnipod5-settings)=
## Configuració d'Omnipod 5

Obriu-la amb la icona **Configuració** (engranatge) de la pantalla de la bomba Omnipod 5, o amb **Configuració** a la targeta **Omnipod 5** a **Configurador** > **Bomba**.

La configuració és la mateixa que la del DASH, en tres seccions:

- [Bips de confirmació](#omnipod-dash-settings): bips del pod per al bolus, la basal, els **SMB** i les **TBR**.
- **Alertes**: el recordatori de caducitat, l'alerta de caducitat i l'alerta de reservori baix. Si les canvieu mentre hi ha un pod actiu, **AAPS** envia la nova configuració d'alertes al pod.
- **Notificacions**: si **AAPS** fa sonar un so quan no està segur que una **TBR**, un **SMB** o un bolus s'hagi lliurat, i quan el lliurament està suspès.

No hi ha cap secció **Configuració avançada**: la vinculació Bluetooth (bonding) no està disponible per a l'Omnipod 5.

(omnipod5-troubleshooting)=
## Resolució de problemes

La majoria de problemes són els mateixos que amb el DASH: vegeu [Resolució de problemes](#omnipod-dash-troubleshooting) i [Problemes relacionats amb el Bluetooth](../GettingHelp/BluetoothTroubleshooting.md). Els següents són propis de l'Omnipod 5.

### Problemes amb el certificat

- *No es pot connectar. Cal una connexió a internet per obtenir el certificat d'Omnipod 5.*: connecteu el telèfon a internet i premeu **Tornar-ho a provar**.
- GitHub rebutja l'inici de sessió: comproveu que l'adreça de correu electrònic del vostre compte de GitHub està verificada i que el compte té com a mínim 7 dies.
- *Error en importar el certificat* o *No s'ha pogut importar el certificat. Torneu-ho a provar.*: torneu a la pantalla de la bomba i premeu **Activar pod** una altra vegada.
- *El WebView d'aquest dispositiu no és compatible amb el pont del certificat.*: actualitzeu **Android System WebView** des de Google Play Store i torneu-ho a provar.

### Ordres dubtoses

Si el telèfon perd el contacte amb el pod mentre envia una ordre, **AAPS** pot no estar segur de si l'ordre s'ha executat. Aleshores mostra un avís, per exemple *No es pot verificar si l'SMB (0,55 U) s'ha lliurat correctament. Actualitzeu l'estat del pod per confirmar o descartar aquesta ordre.*

Premeu **Actualitzar** a la pantalla de la bomba Omnipod 5 quan el pod estigui a l'abast. Fins que l'ordre dubtosa no es confirma o es descarta, **AAPS** no envia bolus ni **TBR** nous (*No s'ha pogut confirmar amb el pod una dosi anterior, per això no se n'ha enviat cap de nova.*).

### Errors del pod

Quan un pod falla, deixa de lliurar insulina i fa bips. **AAPS** mostra un avís amb el codi d'error. El camp **Avís del PDM** de la pantalla de la bomba us diu què ha passat, com ho faria l'app d'Omnipod 5, per exemple *Bloqueig detectat. Lliurament d'insulina aturat. Canvieu el pod ara. Comproveu la glucèmia.*

Comproveu la glucèmia, després [desactiveu el pod](#omnipod-dash-deactivate-pod) i activeu-ne un de nou. Un pod que ha fallat no es pot tornar a fer servir.

(omnipod5-help)=
## On trobar ajuda

El controlador d'Omnipod 5 l'han fet voluntaris. Llegiu primer aquesta pàgina i la [pàgina d'Omnipod DASH](../CompatiblePumps/OmnipodDASH.md). Després pregunteu al canal *#AAPS* de **Discord** ([enllaç d'invitació](https://discord.gg/4fQUWHZ4Mw)) o vegeu [On puc trobar ajuda?](../GettingHelp/WhereCanIGetHelp.md). Informeu dels errors a [GitHub issues](https://github.com/nightscout/AndroidAPS/issues) amb els vostres [fitxers de registre](../GettingHelp/AccessingLogFiles.md).
