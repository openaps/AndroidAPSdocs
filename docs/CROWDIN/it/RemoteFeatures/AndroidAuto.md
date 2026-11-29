# Android Auto

**AAPS** può inviarti le informazioni sul tuo stato attuale come messaggio, direttamente in Android Auto nella tua auto.

## Requisiti

**AAPS** usa una funzione di Android Auto che permette di inviare i messaggi delle app del telefono al display del sistema audio dell'auto.

Questo significa che:

* Android deve permettere ad **AAPS** di mostrare le notifiche e
* Poiché **AAPS** è un'app non ufficiale, permetti a Android Auto di usare le "origini sconosciute".

![Dati CGM di AAPS su Android Auto](../images/android_auto_01.png)

(androidauto-check-that-aaps-can-show-notifications)=

## Controlla che AAPS possa mostrare le notifiche

**AAPS** mostra sempre una notifica di stato con la tua glicemia attuale, IOB e CHO attivi. È la notifica che Android Auto mostra in auto. In **AAPS** non c'è nulla da attivare, ma Android deve permettere ad **AAPS** di mostrare le notifiche.

Sul telefono apri **Impostazioni** > **App** > **AAPS** > **Notifiche** e controlla che **Notifiche AAPS** sia attivo.

![Notifiche AAPS attivate](../images/android_auto_notifications_all.png)

Scorri verso il basso e controlla che **Stato in corso** sia attivo: è il canale della notifica di stato.

![Canale di notifica Stato in corso attivato](../images/android_auto_ongoing_channel.png)

Controlla ora di vedere la notifica di stato di **AAPS** sul telefono, prima di andare alla tua auto!

![Notifica di AAPS sul telefono](../images/android_auto_04.png)

(androidauto-allow-the-use-of-unknown-sources-with-android-auto)=

## Permetti a Android Auto di usare le "origini sconosciute".

Poiché **AAPS** non è un'app ufficiale di Android Auto, in Android Auto bisogna attivare le notifiche per le "origini sconosciute". Si fa con la modalità sviluppatore, che ti mostriamo qui.

Vai alla tua auto e collega il telefono al sistema audio dell'auto.

Ora dovresti vedere una schermata simile a questa.

![Attivare la modalità sviluppatore](../images/android_auto_05.png)

Premi l'icona delle **impostazioni** per iniziare la configurazione.

Scorri fino in fondo alla pagina e seleziona **vedi altro sul telefono**.

![Attivare la modalità sviluppatore](../images/android_auto_06.png)

Ora sul telefono attiviamo la modalità sviluppatore.

La prima schermata si presenta così. Scorri fino in fondo alla pagina.

![Attivare la modalità sviluppatore](../images/android_auto_07.png)

Lì vedi la versione di Android Auto. Tocca 10 volte (in lettere: dieci) la versione di Android Auto. Con questa combinazione nascosta hai attivato la modalità sviluppatore.

![Attivare la modalità sviluppatore](../images/android_auto_08.png)

Conferma di voler attivare la modalità sviluppatore nella finestra "Consentire le impostazioni di sviluppo?".

![Attivare la modalità sviluppatore](../images/android_auto_09.png)

Nelle **impostazioni sviluppatore** attiva "Origini sconosciute".

![Attivare la modalità sviluppatore](../images/android_auto_10.png)

Ora, se vuoi, puoi uscire dalla modalità sviluppatore. Per farlo, tocca il menu con i tre puntini in alto a destra.

## Mostrare le notifiche in auto

Tocca l'**icona con il numero** in basso a destra in Android Auto, nella tua auto.

![icona con il numero - Android Auto in auto](../images/android_auto_11.png)

I tuoi dati CGM verranno mostrati così:

![Dati CGM di AAPS su Android Auto](../images/android_auto_01.png)

(android-auto-troubleshooting)=

## Risoluzione problemi:

* Se non vedi la notifica, controlla di aver [permesso ad AAPS di mostrare le notifiche](#androidauto-check-that-aaps-can-show-notifications) in Android e che [Android Auto abbia i permessi di accesso alle notifiche](#androidauto-allow-the-use-of-unknown-sources-with-android-auto).