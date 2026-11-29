# Bomba d'insulina AP550

_Bomba d'insulina uAP 550S_

_Aquestes instruccions serveixen per configurar AAPS i la vostra bomba si feu servir la uAP 550S. El controlador es comunica amb la bomba per Bluetooth LE._

La bomba funciona amb **piles AAA** normals.

(AP550-Insulin-Pump-pairing-pump)=
## Emparellar la bomba

* A la pantalla principal d'AAPS, premeu el menú (tres ratlles) a la cantonada superior esquerra i aneu a **Configurador**.
* A la secció de la bomba, seleccioneu **AP550**. ![Configurador d'AAPS amb AP550](../images/AP550/configureBuilder.jpg)
* S'obre la pantalla de resum de l'AP550. Toqueu la targeta de connexió que diu **«Bomba d'insulina no vinculada»**. També podeu prémer el botó de baix **«Emparellar»**

  ![Resum de l'AP550 a AAPS, sense emparellar](../images/AP550/unbound.jpg)

* S'inicia l'assistent d'emparellament. Podeu trobar la bomba de dues maneres:

  1. **Cercar**: l'assistent cerca bombes properes durant 15 segons i les mostra amb el nom i el número de sèrie (el número de sèrie de la bomba és a l'etiqueta del darrere). Toqueu la vostra bomba a la llista.
  2. **Codi QR**: toqueu «Escanejar codi QR» i apunteu la càmera al codi QR del **darrere de la bomba**. El codi QR conté el model i el número de sèrie. Després AAPS cerca fins que troba la bomba amb aquest número de sèrie.

  ![Assistent d'emparellament de l'AP550, cerca](../images/AP550/pair.jpg)

* AAPS es connecta a la bomba («Connectant el Bluetooth...»).
* **Introduïu el codi d'emparellament de 6 xifres que mostra la bomba.** També heu de confirmar el codi a la bomba. Funciona com un emparellament Bluetooth normal, per exemple entre el telèfon i l'equip de so del cotxe. ![AP550, introduir el codi d'emparellament](../images/AP550/Enter_pairing_code.jpg)
* Si el codi és incorrecte, podeu provar-ho una altra vegada. Després d'un segon codi incorrecte, la connexió es talla i heu de tornar a començar des del pas de cerca.
* Quan l'emparellament funciona, veieu «Bomba emparellada correctament». Premeu OK per tornar al resum.

## Fer servir la bomba

La contrasenya per defecte per entrar al menú de la bomba és **211**.


### Desbloquejar la bomba

1. **Toqueu dues vegades el cercle de la pantalla** per activar la pantalla.
2. Toqueu el **botó de desbloqueig**.
3. **Llisqueu cap amunt** per desbloquejar. ![AP550, desbloquejar la bomba](../images/AP550/unlock_the_pump.jpg)

### Botons de la bomba

La taula següent mostra els botons habituals de la bomba AP550 i què fa cadascun. Una captura de pantalla pot mostrar diversos botons alhora; en aquest cas la imatge ocupa diverses files i cada botó té la seva pròpia fila de descripció.

<table>
  <tr>
    <th>Botó</th>
    <th>Descripció</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="botons"></td>
    <td>1: Stop pump Injection (aturar la infusió de la bomba)</td>
  </tr>
  <tr><td>2: bolus</td></tr>
  <tr><td>3: basal</td></tr>
  <tr><td>4: Change the infusion set (canviar el set d'infusió)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="botons"></td>
    <td>1: Settings (configuració)</td>
  </tr>
  <tr><td>2: History (historial)</td></tr>
  <tr><td>3: Device Info (informació del dispositiu)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="menú basal"></td>
    <td>1: Normal Basal Rate (taxa basal normal)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (taxa basal temporal)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="botons"></td>
    <td>1: Establir una taxa basal temporal en percentatge.</td>
  </tr>
  <tr><td>2: Establir una taxa basal temporal com a taxa (U/h)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="botons"></td>
    <td>1: Manual Bolus (bolus manual)</td>
  </tr>
  <tr><td>2: Preset Bolus (bolus predefinit)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="botons"></td>
    <td>1: Alarm (alarma)</td>
  </tr>
  <tr><td>2: Time (hora)</td></tr>
  <tr><td>3: Infusion (infusió)</td></tr>
  <tr><td>4: Wireless (connexió sense fil)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="botons"></td>
    <td>1: Bolus Settings (configuració del bolus)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (llindar de reservori baix)</td></tr>
  <tr><td>3: Max basal (basal màxima)</td></tr>
  <tr><td>4: Max bolus (bolus màxim)</td></tr>

</table>

### Canviar el reservori i el set d'infusió

El botó **Change the infusion set** del menú principal es fa servir sempre que s'ha d'obrir la línia de lliurament. Hi ha dues situacions:

* la insulina del reservori s'ha acabat i cal canviar el reservori per un de nou:

  ![AP550, canviar el reservori, passos 1 a 3](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550, canviar el reservori, passos 4 a 6](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550, canviar el reservori, passos 7 a 9](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550, canviar el reservori, passos 10 a 12](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550, canviar el reservori, passos 13 i 14](../images/AP550/rewind_change_reservoir_5.jpg)

* cal canviar el set d'infusió (tub i cànula):

  ![AP550, només encebar, passos 1 a 3](../images/AP550/prime_only_1.jpg)

  ![AP550, només encebar, passos 4 a 6](../images/AP550/prime_only_2.jpg)

  ![AP550, només encebar, passos 7 a 9](../images/AP550/prime_only_3.jpg)

  ![AP550, només encebar, passos 10 a 12](../images/AP550/prime_only_4.jpg)


### Alarmes de la bomba

La bomba mostra una pantalla d'alarma quan alguna cosa necessita la vostra atenció. La imatge següent mostra les alarmes tal com apareixen a la bomba, juntament amb els botons que podeu prémer. Cada alarma s'explica a la taula.


<table>
  <tr>
    <th>Alarma</th>
    <th>Significat / què cal fer</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="alarmes de la bomba"></td>
    <td><strong>H1 Pump battery empty</strong>: les piles AAA estan esgotades. Canvieu-les immediatament.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong>: la bomba ha detectat un error del motor. Deixeu de fer servir la bomba i contacteu amb el vostre proveïdor.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong>: la insulina s'ha acabat. No es pot completar el lliurament.</td></tr>
  <tr><td><strong>H4 Occlusion</strong>: el tub o la cànula estan obstruïts. Comproveu el set d'infusió i canvieu-lo si cal.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong>: no es detecta cap reservori.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong>: el tub s'ha desconnectat. Torneu a connectar o canvieu el set d'infusió.</td></tr>
  <tr><td><strong>L3 Low battery</strong>: les piles estan gairebé esgotades. Canvieu-les aviat.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong>: la insulina que queda és inferior al llindar d'alarma.</td></tr>
</table>

### Missatges de la bomba

A més de les alarmes, la bomba també mostra **missatges**: pantalles curtes que us demanen confirmar una acció o que us informen de l'estat de la bomba. La taula següent mostra cada pantalla de missatge i explica què vol dir.


<table>
  <tr>
    <th>Missatge</th><th>Significat</th>
    <th>Missatge</th><th>Significat</th>
    <th>Missatge</th><th>Significat</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="missatge 1"></td>
    <td>El dispositiu ha estat apagat massa temps. Torneu a ajustar l'hora.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="missatge 2"></td>
    <td>El valor supera el màxim. Torneu-lo a introduir.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="missatge 3"></td>
    <td>S'han infós ** U fa ** minuts.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="missatge 4"></td>
    <td>En aquest bolus es poden infondre com a màxim ** U.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="missatge 5"></td>
    <td>S'ha arribat al límit de bolus de 4 hores: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="missatge 6"></td>
    <td>S'ha arribat al límit diari de bolus: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="missatge 7"></td>
    <td>Bolus interromput. Comproveu el registre.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="missatge 8"></td>
    <td>La infusió no es pot reprendre amb l'alarma actual.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="missatge 9"></td>
    <td>Bolus en curs. No es pot canviar el set d'infusió.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="missatge 10"></td>
    <td>Basal temporal en curs. No es pot canviar el set d'infusió.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="missatge 11"></td>
    <td>Bolus en curs. No es pot editar.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="missatge 12"></td>
    <td>Basal temporal en curs. No es pot editar.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="missatge 13"></td>
    <td>La dosi és 0. No es pot establir.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="missatge 14"></td>
    <td>Infusió en pausa. Aneu a la pantalla d'inici per reprendre la infusió.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="missatge 15"></td>
    <td>Totes les infusions estan en pausa. No es pot editar.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="missatge 16"></td>
    <td>No és una pila nova.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="missatge 17"></td>
    <td>Canvieu la pila.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="missatge 18"></td>
    <td>Torneu a ajustar l'hora.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="missatge 19"></td>
    <td>Torneu a ajustar els paràmetres de la bomba d'insulina.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="missatge 20"></td>
    <td>Hi ha una operació sense acabar.</td>
  </tr>
</table>

## Pantalla de resum

La pantalla de resum de l'AP550 mostra l'estat de la bomba:

* Targeta de connexió a dalt: toqueu-la per **connectar** o **desconnectar**.
* Files d'informació: número de sèrie, bateria, última connexió, unitats diàries, reservori, taxa basal base, pas de basal, pas de bolus, firmware, bolus màxim, basal màxima.
* **Historial de la bomba**: bolus, basals temporals, alarmes, recàrregues i més. Aquest historial ve de la mateixa bomba i es queda al telèfon.
* **Aturar la injecció de la bomba / Reprendre la injecció de la bomba**: suspendre o reprendre la bomba. AAPS us demana que ho confirmeu primer.
* **Estat de connexió**: una llista de connexions i desconnexions anteriors.
* **Activar/desactivar el so de la bomba**: silenciar o activar el so de la bomba. AAPS us demana que ho confirmeu primer.

## Configuració

Obriu la configuració de la bomba des del Configurador (roda dentada al costat d'AP550):

* **Mostrar la basal com a percentatge**: la bomba fa servir basals temporals en percentatge (10% – 300%). Quan està activat, AAPS envia i mostra les basals temporals en percentatge en lloc d'U/h.
* **Alerta de risc d'hipoglucèmia**: la bomba avisa quan és probable una glucèmia baixa en un futur proper. AAPS comprova el risc un cop al dia i després de cada bolus.
* **Desemparellar**: oblida la bomba.

## Límits de bolus

La bomba i el controlador limiten quanta insulina es pot donar:

* Bolus únic màxim: es configura a la bomba.
* **Límit total de bolus en 4 hores**: 2× el bolus màxim de la bomba.
* **Límit total diari de bolus**: 4× el bolus màxim de la bomba.

AAPS bloqueja un bolus que superaria un d'aquests límits.

## Errors i alarmes

### Errors durant el lliurament d'insulina

Si es perd la connexió mentre s'està fent un bolus (per exemple, us allunyeu del telèfon), AAPS mostra un missatge que diu que ha perdut la comunicació amb la bomba i us demana que **comproveu a la bomba quant bolus s'ha lliurat realment**. La quantitat real es llegeix de la bomba a la connexió següent.

### Codis d'error de lliurament

Quan un lliurament falla, la bomba informa d'un codi. Els més importants:

| Codi | Significat                                                              |
| ---- | ----------------------------------------------------------------------- |
| 01   | Injecció aturada manualment                                             |
| 03   | Error del motor de la bomba                                             |
| 04   | Pila de la bomba esgotada                                               |
| 05   | S'ha arribat al límit de dosi diària                                    |
| 06   | Oclusió (tub de la bomba obstruït)                                      |
| 07   | Reservori buit                                                          |
| 08   | Tub desconnectat                                                        |
| 09   | Bolus superior al màxim de la bomba                                     |
| 10   | Pila baixa, o ja hi ha un bolus / una basal temporal en curs a la bomba |
| 12   | Error de comunicació, torneu a connectar la bomba                       |

### Problemes de connexió

Mentre AAPS intenta connectar amb la bomba, us ho recorda cada pocs minuts:

1. Comproveu que la bomba és dins de l'abast de cerca.
2. Comproveu que el Bluetooth de la bomba i del telèfon estan activats.

Si AAPS no rep dades de glucèmia durant més de 10 minuts, mostra un avís («AAPS ha perdut les dades de glucèmia») perquè pugueu comprovar la connexió.

### El perfil basal no coincideix

Si el perfil basal de la bomba no coincideix amb el perfil d'AAPS, la bomba informa de la seva pròpia taxa (per exemple «pump basal rate: 0.80 U/h, please reset profile», és a dir, taxa basal de la bomba 0,80 U/h, torneu a establir el perfil). Torneu a enviar el perfil des d'AAPS.

## Desemparellar i canviar de telèfon

* **Desemparellar**: a la configuració de la bomba premeu «Desemparellar» i confirmeu. El controlador oblida l'adreça i el número de sèrie de la bomba. La bomba continua emparellada a la configuració de Bluetooth d'Android; si voleu, també la podeu eliminar allà.
* **Emparellar una altra bomba**: només cal tornar a iniciar l'assistent d'emparellament. Emparellar una bomba nova substitueix el registre anterior, i l'historial de la bomba antiga no es combina.
* **Canviar de telèfon**: desemparelleu al telèfon antic (o simplement torneu a emparellar), després [exporteu la configuració](../Maintenance/ExportImportSettings.md) al telèfon antic, instal·leu AAPS al telèfon nou i [importeu la configuració](../Maintenance/ExportImportSettings.md). Si la connexió no torna, torneu a emparellar la bomba com s'explica [més amunt](#AP550-Insulin-Pump-pairing-pump).

## Viatjar entre fusos horaris amb l'AP550

L'AP550 no admet canvis d'hora de més de 24 hores. Si viatgeu entre fusos horaris, AAPS actualitza l'hora de la bomba a la connexió següent, després que l'hora del telèfon hagi canviat. Si la diferència és de més de 24 hores, AAPS us demana que comproveu primer l'hora del telèfon i de la bomba.

Tingueu en compte que els canvis d'hora a la bomba poden causar registres de basal incorrectes a l'historial de la bomba. Vegeu també [Viatjar entre fusos horaris amb bombes](#timezone-traveling-with-pumps).