# Nightscout

(Nightscout-security-considerations)=

## Veiligheidsoverwegingen

Nightscout is de server van **AAPS** voor rapporten en volgen op afstand: **AAPS** uploadt je gegevens ernaar, en jij of je verzorgers bekijken ze op de Nightscout-website of in volg-apps. Er staan je medische gegevens, profielen en behandelingen op. Het is dus verstandig om je Nightscout-website goed te beveiligen.

In **AAPS** 4 gaat bediening op afstand niet via de Nightscout-website. Behandelingen of streefdoelen die rechtstreeks in Nightscout zijn ingevoerd, worden **niet toegepast** door **AAPS** (zie [Wat de master van Nightscout overneemt](#client-master-control-hardened-mode)). Commando's op afstand komen in plaats daarvan van een gekoppelde **AAPSClient** — zie [Master ↔ Client besturing](#client-master-control).

Wees uiterst voorzichtig als je Nightscout gebruikt als BG-bron voor AAPS.

### Nightscout-instellingen

Je kunt openbare toegang tot je Nightscout-site blokkeren met [authenticatierollen](https://nightscout.github.io/nightscout/security): deel je URL alleen met een `readable` token, nooit met een `admin` token.

De Nightscout `API_SECRET` is het hoofdwachtwoord van je site: deel het niet openbaar.

(Nightscout-aaps-settings)=

### AAPS-instellingen

Vanaf **AAPS** 4.0.2 zijn er geen instellingen meer voor wat **AAPS** naar Nightscout stuurt of daarvan overneemt:

* **AAPS** uploadt al zijn gegevens naar Nightscout, ook de BG. Als Nightscout je BG-bron is, wordt de BG niet opnieuw geüpload.
* **AAPS** neemt van Nightscout alleen de BG over (als Nightscout je BG-bron is), de lijst met voeding en de gegevens van een **Volledige synchronisatie** (alleen wat een **AAPS**-master heeft geschreven). Profielwijzigingen, behandelingen en tijdelijke streefdoelen die in Nightscout zijn ingevoerd, worden niet gebruikt.

Zie [Wat de master van Nightscout overneemt](#client-master-control-hardened-mode) voor de details.

### Aanvullende veiligheidsmaatregelen

Houd je telefoon up-to-date, zoals beschreven in [Veiligheid eerst](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Nightscout handmatig instellen

We gaan ervan uit dat je al een Nightscout-site hebt. Zo niet, ga dan naar de [Nightscout](http://nightscout.github.io/nightscout/new_user/)-pagina voor de volledige instructies om die op te zetten. De instructies hieronder zijn instellingen die je ook aan je Nightscout-site moet toevoegen. Je Nightscout-site moet minstens versie 15.0.9 zijn (voor **AAPS** 4.0.2 en nieuwer). Controleer dus of je de [nieuwste versie](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) gebruikt, anders krijg je een foutmelding in je AAPS-app.

* [Pas je variabelen aan](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Voeg onderstaande variabelen toe of verander ze naar:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Je kunt verschillende alarmen instellen voor [het bewaken van de pomp](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring). Vooral een alarm voor de batterij in % raden we aan: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Sla de wijzigingen op. Je Nightscout-site kan nu de pillen tonen. Je kunt ze standaard laten tonen door ze toe te voegen aan `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout-pillen](../images/nightscout1.png)

## Nightscout als betaalde SaaS-dienst (Software as a Service)

Stel de variabelen in via de webinterface van je aanbieder. Neem zo nodig contact op met de klantenservice van je aanbieder.