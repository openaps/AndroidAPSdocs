# Configurare il server di report

Al momento ci sono due server di report utilizzabili con **AAPS**:

- [Nightscout](https://nightscout.github.io/)
- [Tidepool](https://www.tidepool.org/)

![Server di report](../images/Building-the-App/ReportingServer.png)

Ti consigliamo di usare Nightscout.

(SettingUpTheReportingServer-nightscout)=
## Nightscout

Nightscout è un'applicazione web che può registrare e mostrare i tuoi dati CGM e i dati di **AAPS** e crea report. È una piattaforma potente, integrata in **AAPS** da molti anni. Permette agli utenti e a chi si prende cura di loro di seguire i dati del diabete del paziente quasi in tempo reale (tra la ricezione dei dati e la loro disponibilità possono passare solo pochi secondi, se tutti i componenti hanno una buona connessione Internet). Trasporta anche i comandi remoti che chi si prende cura di te invia ad **AAPS** da **AAPSClient** (vedi [Controllo Master ↔ Client](#client-master-control)).

Nightscout è un software open source. Chiunque può creare e gestire un server Nightscout, usando servizi gratuiti o a pagamento.

Trovi altre informazioni sul [sito del progetto Nightscout](http://nightscout.github.io/).

### Opzione 1 - Configurare da solo il tuo server Nightscout

Per creare il tuo server di report Nightscout possono servire una o più applicazioni web che richiedono manutenzione. Per avere un servizio del tutto gratuito, potresti dover spostare il tuo sito Nightscout e i tuoi dati se i fornitori tolgono l'offerta gratuita.

Una descrizione di come configurare Nightscout, con i vantaggi e gli svantaggi delle varie opzioni di gestione e una stima dei costi, si trova [qui](https://nightscout.github.io/nightscout/new_user/#free-diy).

### Opzione 2 - Pagare un servizio Nightscout in hosting

Ci sono anche fornitori che ospitano Nightscout per te, con un costo mensile. I costi sono contenuti, e il vantaggio di un servizio in hosting è che non ti servono competenze informatiche né un'infrastruttura da gestire.


Chi usa già Nightscout può ripensare ogni tanto a dove e come è ospitato il suo server Nightscout, e passare a un'altra opzione se diventa più adatta.

Alcuni servizi Nightscout in hosting sono elencati [qui](https://nightscout.github.io/nightscout/new_user/#vendors-comparison-table).

### Altre impostazioni di Nightscout

Quando il tuo Nightscout è attivo e funzionante, vedi la [pagina di configurazione di Nightscout](../SettingUpAaps/Nightscout.md) per altre considerazioni.

(SettingUpTheReportingServer-tidepool)=
## Tidepool

Tidepool è disponibile in **AAPS** dalla versione 3.2, uscita alla fine del 2023.

```{admonition} Tidepool with **AAPS** is only for reporting
:class: danger
Con **AAPS** c'è un ritardo di tre ore tra l'arrivo dei dati e il loro report, quindi Tidepool non è adatto per condividere informazioni in tempo reale con chi si prende cura del paziente.  
D'altra parte, Tidepool può essere un'ottima soluzione per condividere i report con il diabetologo del paziente, se Nightscout non è una soluzione accettata.  
```

Tidepool è un progetto [open source](https://github.com/tidepool-org). Offre un account gratuito sui server di Tidepool.

Altre informazioni su come configurare Tidepool con AAPS si trovano [qui](../SettingUpAaps/Tidepool.md).

```{admonition} **AAPS** has the uploader for Tidepool integrated
:class: note
**Non** devi usare l'app di caricamento di Tidepool: **AAPS** caricherà per te glicemia, terapie e basale. Ti serve solo un account personale su Tidepool. Non caricare i tuoi dati con lo strumento di caricamento Tidepool separato, perché si creerebbero valori duplicati.  
```

## Passo successivo

Quando hai configurato il server di report, puoi configurare **AAPS** sul telefono con la [Configurazione guidata](./SetupWizard.md), che collega anche **AAPS** al tuo server di report.