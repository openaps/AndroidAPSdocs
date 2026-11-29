# Creare AAPS

## Crea l'app tu stesso invece di scaricarla

**L'app AAPS (un file apk) non è disponibile per il download, a causa delle norme sui dispositivi medici. È legale creare l'app per uso personale, ma non devi dare una copia ad altri!**

Per i dettagli vedi la [pagina delle Domande frequenti (FAQ)](../UsefulLinks/FAQ.md).

---

Per creare l'app AAPS ci sono tre metodi:

### Build da browser (consigliata)

Puoi fare la build dell'app in un browser web con GitHub Actions. Da un telefono Android, la pagina di configurazione di [AAPS Builder](#aaps-builder) ti guida passo per passo e avvii tu ogni build. Da un computer o da un iPhone puoi anche fare la build con un fork e salvare l'app nel tuo Google Drive.

**[Segui queste istruzioni.](./BrowserBuild.md)**

----

### Build con Android Studio

Puoi creare l'app con il tuo computer usando Android Studio. Una volta era l'unica opzione di build. Oggi Android Studio è usato soprattutto dagli sviluppatori che pensano di modificare il codice.

**[Segui queste istruzioni.](./ComputerBuild.md)**

----

### Build da riga di comando

Questa opzione è per chi preferisce creare AAPS da riga di comando in locale, senza installare Android Studio.

**[Segui queste istruzioni.](./CLIBuild.md)**

----

(building-aaps-troubleshooting)=
## Se la build non riesce

Ogni metodo di build ha una sua sezione di risoluzione problemi:

* **AAPS Builder**: [Risoluzione problemi di AAPS Builder](#aaps-builder-troubleshooting)
* **Build da browser** da un computer o da un iPhone: [Build da browser: risoluzione problemi](#aaps-ci-troubleshooting)
* **Android Studio**: [Risoluzione problemi di Android Studio](../GettingHelp/TroubleshootingAndroidStudio.md)

Hai perso il keystore o la sua password? Vedi [Reinstallare AAPS con un nuovo keystore](#reinstall-aaps).

Se l'app è stata creata ma non si installa sul telefono, vedi [Trasferire e installare AAPS sul telefono](TransferringAndInstallingAaps.md).

Se il tuo problema non è nell'elenco, vedi [Dove posso trovare aiuto?](../GettingHelp/WhereCanIGetHelp.md).
