# Nightscout

(Nightscout-security-considerations)=

## Aspectes de seguretat

Nightscout és el servidor d'informes i de monitoratge d'**AAPS**: **AAPS** hi envia les vostres dades, i vosaltres o els vostres cuidadors les mireu al lloc web de Nightscout o en aplicacions de seguiment. Conté les vostres dades mèdiques, els perfils i els tractaments, per això val la pena pensar com protegir el vostre lloc web de Nightscout.

A **AAPS** 4, el control remot no passa pel lloc web de Nightscout. Els tractaments o els objectius escrits directament a Nightscout **no els aplica** **AAPS** (vegeu [Què agafa el dispositiu principal de Nightscout](#client-master-control-hardened-mode)). Les ordres remotes arriben en canvi des d'un **AAPSClient** emparellat; vegeu [Control principal ↔ client (control remot signat)](#client-master-control).

Aneu amb molt de compte si feu servir Nightscout com a font de glucèmia d'AAPS.

### Configuració de Nightscout

Podeu bloquejar l'accés públic al vostre lloc Nightscout amb els [rols d'autenticació](https://nightscout.github.io/nightscout/security): compartiu el vostre URL només amb un token `readable`, mai amb un token `admin`.

L'`API_SECRET` de Nightscout és la contrasenya principal del vostre lloc: no la compartiu públicament.

(Nightscout-aaps-settings)=

### Configuració d'AAPS

A partir d'**AAPS** 4.0.2 no hi ha opcions per configurar què envia **AAPS** a Nightscout o què n'agafa:

* **AAPS** envia totes les seves dades a Nightscout, també la glucèmia. Si Nightscout és el vostre origen de glucèmia, la glucèmia no es torna a enviar.
* **AAPS** només agafa de Nightscout la glucèmia (quan Nightscout és el vostre origen de glucèmia), la llista d'aliments i les dades d'una **Sincronització completa** (només el que ha escrit un dispositiu principal d'**AAPS**). Els canvis de perfil, els tractaments i els objectius temporals introduïts a Nightscout no es fan servir.

Vegeu [Què agafa el dispositiu principal de Nightscout](#client-master-control-hardened-mode) per als detalls.

### Altres opcions de seguretat

Mantingueu el telèfon actualitzat com s'explica a [la seguretat, el primer](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Configuració manual de Nightscout

Se suposa que ja teniu un lloc Nightscout; si no, visiteu la pàgina de [Nightscout](http://nightscout.github.io/nightscout/new_user/) per a les instruccions completes de configuració. Les instruccions següents són la configuració que també heu d'afegir al vostre lloc Nightscout. El vostre lloc Nightscout ha de tenir com a mínim la versió 15.0.9 (per a **AAPS** 4.0.2 i posteriors); comproveu que feu servir la [darrera versió](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version), si no, rebreu un missatge d'error a l'aplicació AAPS.

* [Editeu les vostres variables](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Afegiu o editeu les variables així:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Podeu configurar diverses alarmes per [vigilar la bomba](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring); es recomana sobretot la del % de bateria: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Deseu els canvis. Ara el vostre lloc Nightscout hauria de poder mostrar les píndoles. Podeu fer que es mostrin per defecte si les afegiu a `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Píndoles de Nightscout](../images/nightscout1.png)

## Nightscout com a SaaS de pagament (programari com a servei)

Feu servir la interfície web del proveïdor per configurar les variables. Si cal, contacteu amb el servei d'assistència del proveïdor.