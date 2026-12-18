# Nightscout

(Nightscout-security-considerations)=

## Säkerhetsöverväganden

Nightscout är rapport- och övervakningsservern för **AAPS**: **AAPS** laddar upp dina data dit, och du eller dina anhöriga tittar på dem på Nightscout-webbplatsen eller i följarappar. Där finns dina medicinska data, profiler och behandlingar, så det är värt att tänka på hur du skyddar din Nightscout-webbplats.

I **AAPS** 4 går fjärrstyrning inte via Nightscout-webbplatsen. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). Fjärrkommandon kommer i stället från en parkopplad **AAPSClient** – se [Styrning huvudenhet ↔ klient](#client-master-control).

Var mycket försiktig om du använder Nightscout som BG-källa i AAPS.

### Inställningar för Nightscout

Du kan stänga av allmän åtkomst till din Nightscout-webbplats med [behörighetsroller](https://nightscout.github.io/nightscout/security): dela bara din URL med en token med rollen `readable`, aldrig med en token med rollen `admin`.

`API_SECRET` i Nightscout är huvudlösenordet för din webbplats: dela det inte öppet.

(Nightscout-aaps-settings)=

### Inställningar i AAPS

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### Fler säkerhetsinställningar

Håll din telefon uppdaterad så som det beskrivs i [Säkerheten först](#preparing-safety-first).

(Nightscout-manual-nightscout-setup)=

## Manuell inställning av Nightscout

Vi utgår från att du redan har en Nightscout-webbplats. Om inte, gå till sidan om [Nightscout](http://nightscout.github.io/nightscout/new_user/) för fullständiga instruktioner om hur du ställer in den. Instruktionerna nedan är inställningar som du också behöver lägga till på din Nightscout-webbplats. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

* [Ändra dina variabler](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* Lägg till eller ändra variablerna så här:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock`
  * Du kan ställa in olika larm för [övervakning av pumpen](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring). Vi rekommenderar särskilt larm för batteriets procent: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* Spara ändringarna. Din Nightscout-webbplats ska nu kunna visa ”pillren” (pills, små statusrutor). Du kan visa dem som standard genom att lägga till dem i `SHOW_PLUGINS`.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout-piller (pills)](../images/nightscout1.png)

## Nightscout som betald SaaS (Software as a Service, programvara som tjänst)

Använd leverantörens webbgränssnitt för att ställa in variablerna. Kontakta leverantörens support vid behov.