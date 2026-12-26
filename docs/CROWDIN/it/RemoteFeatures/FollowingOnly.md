(following-aaps-no-interaction-with-the-aaps-system)=
# Solo monitoraggio (senza controllo remoto)

Oltre alle possibilità per controllare da remoto _e_ seguire **AAPS** descritte in [controllo remoto](../RemoteFeatures/RemoteControl.md), ci sono altre app e dispositivi sviluppati dalla comunità per seguire semplicemente i numeri (glicemia e altre informazioni), senza interagire con **AAPS**.

Una buona panoramica delle tante possibilità per seguire **AAPS** si trova nella pagina web [Nightscout follower](https://nightscout.github.io/nightscout/downloaders/#).

```{contents} Table of contents
:depth: 1
:local: true
```

Le strategie più comuni da usare insieme ad **AAPS** sono spiegate meglio qui sotto.

## App per smartphone

```{contents} These are some of the main “follower” apps used by **AAPS** users. All of these apps are “free”: 
:depth: 1
:local: true
```

### Dexcom Follow ([Android](https://play.google.com/store/apps/details?id=com.dexcom.follow.region2.mgdl) e [iOS](https://apps.apple.com/fr/app/dexcom-follow-mg-dl-dxcm2/id1032203080))

![immagine](../images/remote_control_and_following/following_dexcom_follow.png)

* Dexcom Follow è compatibile con moltissimi telefoni (sia Android sia iPhone). Dexcom Follow si può usare anche se non usi l'app Dexcom ufficiale per ricevere i dati del sensore.

* Molte persone che si prendono cura di qualcuno conoscono Dexcom Follow e ne preferiscono l'interfaccia chiara a qualcosa di più complicato.

* Dexcom Follow è molto adatta a insegnanti e nonni e a chi sa pochissimo di diabete e di livelli di glicemia. Ha avvisi personalizzabili (livello di glicemia, quale suono riprodurre ecc.). Gli allarmi si possono spegnere del tutto, se serve. È molto utile quando un sensore si sta ancora assestando e crea molte false ipoglicemie.

#### Configurare Dexcom Follow: guida passo passo

Se usi l'app Dexcom non ufficiale BYODA per ricevere i dati del sensore, forse puoi inviare gli inviti ai follower direttamente dall'app BYODA.

Non puoi più inviare email di invito ai follower Dexcom da app di terze parti. In xDrip la richiesta di invito darà solo il messaggio “invite not sent”.

Devi installare l'app Dexcom ufficiale, inviare l'invito e poi disinstallare l'app ufficiale.

I passaggi sono questi:

1)  Installa l'app “Dexcom” ufficiale su _uno qualsiasi_ degli smartphone (Android/iPhone). Può essere anche il telefono del follower, se è più comodo. 2)  Accedi con il tuo nome utente e la tua password Dexcom. Sono gli stessi dati di accesso che usi per Dexcom Clarity, se sei già un cliente Dexcom/Clarity. Se non hai un account Dexcom, a questo punto puoi crearne uno nuovo.   
3)  Scorri i menu di introduzione. 4)  Come codice del sensore inserisci “no code”. 5)  In Transmitter SN seleziona “enter manually” e inserisci un codice valido di trasmettitore (se ne conosci uno, usa quello di un trasmettitore scaduto, così non interferisce con il funzionamento del trasmettitore attuale. I codici seguono un formato preciso di numeri e lettere, “NLNNNL”, e usano solo certe combinazioni: è più facile usarne uno che sai già essere valido). 6)  Quando l'app cerca il trasmettitore e il sensore, puoi invitare i follower: seleziona i tre puntini in alto a sinistra nell'app e aggiungi un nuovo follower. Puoi usarlo anche se uno dei tuoi follower ha cambiato telefono e ha bisogno di un nuovo invito: qui puoi toglierlo dall'elenco dei follower e inviargli di nuovo l'email di invito da usare sul nuovo telefono. 7)  Sul telefono del follower installa Dexcom Follow scaricandola dall'App Store (iPhone) o da Play (Android). Configura l'app Dexcom Follow: ti verrà chiesto di aprire la tua email per trovare l'invito a diventare follower.    
8)  Ora puoi eliminare l'app ufficiale Dexcom G6.

Per Dexcom Follow, i dati del sensore vengono poi esportati dal telefono con **AAPS**, direttamente da BYODA o da xDrip, a seconda dell'app che usi.


### [Nightguard](https://apps.apple.com/fr/app/nightguard/id1116430352) (iOS)

![immagine](../images/remote_control_and_following/following_nightguard.png)

Pro (secondo gli utenti):

* Disponibile nell'[app store](https://apps.apple.com/us/app/nightguard/id1116430352), con un'interfaccia semplice e facile da usare.

* Scorri il pulsante o scuoti il telefono per posticipare gli allarmi con intervalli diversi, da 5 minuti a 24 ore

* Personalizza gli allarmi (avvisi di glicemia alta e bassa, letture mancanti quando non ci sono dati per 15-45 minuti).

* Salita o discesa rapida su 2-5 letture consecutive (scegli tu). Si può scegliere anche il delta tra due singole letture

* Posticipo intelligente: non avvisa se i valori si stanno muovendo nella direzione giusta

* C'è una scheda Care che sembra permettere di impostare un nuovo Target Temporaneo per una certa durata, di eliminarlo o di inserire carboidrati. **AAPS** non prende queste modifiche da Nightscout, quindi non cambiano quello che fa **AAPS**.

Contro (secondo gli utenti)

* Disponibile solo per iOS

* Il TT viene mostrato come 5 mmol, qualunque sia il livello di TT impostato

* Non mostra mai la velocità basale temporanea, anche se mostra TB

### [Nightwatch](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) (Android)

![immagine](../images/remote_control_and_following/following_nightwatch.png)


* Nightwatch si presenta come un client Nightscout e controlla la glicemia dell'utente su Nightscout, su un telefono o un tablet Android.

* L'app si può scaricare da [Google Play](https://play.google.com/store/apps/details?id=se.cornixit.nightwatch) e mostra i dati di glicemia in tempo reale.

* L'utente può essere avvisato da allarmi sonori personalizzati per glicemia bassa e alta.

* I dati di glicemia si possono vedere in mmol/L o in mg/dL.

* Richiede Android 5.0 o successivo.

* Ha un'interfaccia scura, con valori e pulsanti grandi, pensata per l'uso di notte.

### xDrip (Android)

Puoi usare xDrip come follower.

#### Con Nightscout

Imposta xDrip come follower di Nightscout. Riceverai glicemia e trattamenti, non la basale.

![immagine](../images/remote_control_and_following/xDrip+_Nightscout_Follower.png)

#### Senza Nightscout: xDrip come sorgente dei dati di glicemia

Se la sorgente dati di **AAPS** è xDrip (o se xDrip può ricevere la glicemia anche da un'altra app come BYODA, Juggluco, ...) puoi usarlo dal telefono master per condividere i dati con i follower di xDrip, mostrando glicemia, trattamenti e velocità basali.

![immagine](../images/remote_control_and_following/xDrip+_Master_Sync.png)

#### Senza Nightscout: xDrip con app companion per la glicemia

Se la sorgente dati di **AAPS** non è xDrip ma puoi mostrare i dati di glicemia dalla sorgente App companion, puoi usarla dal telefono master per condividere i dati con i follower di xDrip, mostrando glicemia, trattamenti e velocità basali.

![immagine](../images/remote_control_and_following/xDrip+_Companion_Sync.png)

### xDrip4iOS (iOS)

![immagine](../images/remote_control_and_following/xdrip4ios.jpg)

xDripSwift è nato dal porting dell'app xDrip originale su iOS ed è diventato "xDrip for iOS", scritto **xDrip4iOS**.

```{admonition} Further detail about how to attempt to obtain the original **xDrip4iOS** app
:class: dropdown
Il [gruppo Facebook di xDrip4iOS](https://www.facebook.com/groups/853994615056838/announcements) è il principale supporto della comunità per xDrip4iOS e Shuggah. **xDrip4iOS** può collegarsi a molti sistemi CGM e trasmettitori diversi e mostrare valori di glicemia, grafici e statistiche, oltre a dare gli allarmi. Può anche caricare i dati su Nightscout o fare da [app follower per Nightscout](https://xdrip4ios.readthedocs.io/en/latest/connect/follower/). 

"Come posso avere **xDrip4iOS** sul mio iPhone?"
Ci sono due opzioni:

1. Se hai un Mac e un account Apple Developer (99 EUR/USD all'anno) puoi creare da solo la tua versione di xDrip4iOS [seguendo le istruzioni](https://xdrip4ios.readthedocs.io/en/latest/install/build/).

Se vuoi, puoi poi diventare un "releaser" e [condividere un Personal Testflight di xDrip4iOS](https://xdrip4ios.readthedocs.io/en/latest/install/personal_testflight/) con altre 100 persone al massimo, per aiutarle.

2. Entra nel [gruppo Facebook di xDrip4iOS](https://www.facebook.com/groups/853994615056838/announcements) e leggi i post fissati in alto per i metodi attuali per ottenere l'app. **Non devi chiedere un invito all'app** (leggi le regole del gruppo).
```



![immagine](../images/remote_control_and_following/following_xdrip4ios.png)

"Cos'è **Shuggah**?" Un gruppo di sviluppatori ucraini ha copiato il codice del progetto xDrip4iOS (condiviso pubblicamente su GitHub) e lo ha pubblicato sull'App Store con un account aziendale. La versione Shuggah non è gestita in alcun modo dagli sviluppatori di xDrip4iOS.

Il [gruppo Facebook di xDrip4iOS](https://www.facebook.com/groups/853994615056838/announcements) supporta xDrip4iOS e le relative app per Apple Watch.

### [Sugarmate](https://apps.apple.com/fr/app/sugarmate/id1111093108) (iOS)

![immagine](../images/remote_control_and_following/following_sugarmate.png)

![immagine](../images/remote_control_and_following/following_sugarmate_graph.png)


[Sugarmate](https://sugarmate.io/) si può scaricare sugli iPhone dall'App Store. Sugarmate è compatibile con:
* Apple iPhone (richiede la versione software 13.0 o successiva)
* Apple iPad (richiede la versione software 13.0 o successiva)
* Google Android (salva la web app nella schermata Home)

Gli utenti di Sugarmate riferiscono che negli Stati Uniti si può usare con Apple CarPlay per mostrare le letture della glicemia mentre guidi. Non è ancora chiaro se sia possibile nei paesi fuori dagli Stati Uniti. Se ne sai di più, aggiungi i dettagli qui nella documentazione con una [pull request](../SupportingAaps/HowToEditTheDocs.md): è rapido e facile.


### [Spike](https://spike-app.com/) (iOS)

![immagine](../images/remote_control_and_following/following_spike.png)

Spike si può usare come ricevitore principale o come app follower, e mostra glicemia, allarmi, IOB e altro.

Il sito web e l'app non sono più sviluppati. Puoi trovare supporto su [Facebook](https://www.facebook.com/groups/1973791946274873) e [Gitter](https://gitter.im/SpikeiOS/Lobby).

## Smartwatch per il **monitoraggio di AAPS** (dati completi del profilo o solo glicemia) quando **AAPS** gira su un telefono.

Vedi [qui](../Getting-Started/Watches.md).


## Dispositivi per seguire AAPS

```{contents} Devices include:
:depth: 1
:local: true
```

### M5Stack

![immagine](../images/remote_control_and_following/following_m5stack.png)

M5Stack è una piccola scatola che si può programmare per molti usi. Il progetto di Martin, [M5Stack NightscoutMon](https://github.com/mlukasek/M5_NightscoutMon/wiki), mostra i valori e i trend del sensore, IOB e CHO attivi. È in una scatola di plastica, con un display a colori, uno slot per schede micro SD, 3 pulsanti, un altoparlante e una batteria interna. È un ottimo monitor della glicemia ed è relativamente facile da configurare se hai un account Nightscout. Di solito gli utenti lo usano con il Wi-Fi di casa, ma alcuni dicono di usarlo come display quando vanno in moto, alimentandolo con l'hotspot Wi-Fi del telefono.

### SugarPixel

SugarPixel è un dispositivo per mostrare la glicemia come sistema secondario di avvisi per il monitoraggio continuo del glucosio. Si collega all'app Dexcom o all'app Nightscout sullo smartphone dell'utente. Il dispositivo mostra le letture della glicemia in tempo reale. Questo monitor CGM hardware ha avvisi sonori con toni generati a caso (incredibilmente forti), avvisi a vibrazione per chi non sente bene, opzioni di visualizzazione personalizzabili e supporto nativo per più utenti da seguire.

![immagine](../images/remote_control_and_following/following_sugarpixel.png)

![immagine](../images/remote_control_and_following/following_sugarpixel_led_display.png)

* SugarPixel ha diverse opzioni di visualizzazione in mg/dL e mmol/L per soddisfare le esigenze dell'utente, con valori di glicemia colorati.
* Il quadrante standard mostra glicemia, freccia di tendenza e delta. Il delta è la variazione, + o -, rispetto all'ultima lettura.
* SugarPixel si può personalizzare per l'uso con poca luce: il quadrante BG e Ora mostra la glicemia e l'ora attuale sul comodino dell'utente.
* Il quadrante a colori di SugarPixel usa tutto il display per mostrare un solo colore che rappresenta il valore di glicemia. Così l'utente può vedere la glicemia a distanza attraverso la finestra mentre gioca fuori, in giardino, sul patio o in piscina.
* Il quadrante Big BG è utile per chi lo tiene sul comodino e porta occhiali o lenti a contatto.

### Nightscout Clock su Ulanzi TC001

**Nightscout Clock** è un software open source che gira sul dispositivo **Ulanzi TC001**. Si connette ai server Dexcom o a Nightscout e mostra la glicemia in tempo reale.

![Seguire con Nightscout Clock](../images/remote_control_and_following/FollowingNightscoutClock.png)

* L'orologio supporta sia mmol/L sia mg/dL e ha allarmi sonori.
* Sono disponibili vari display: vedi [Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file#more-information-for-people-who-needs-it) per una panoramica.
* Configurare il dispositivo richiede pochi passaggi semplici. Una volta configurato, per funzionare servono solo l'alimentazione e il Wi-Fi.
* Il dispositivo Ulanzi TC001 costa molto meno del SugarPixel.
* Il software con le istruzioni di installazione si trova su [Github nightscout-clock](https://github.com/ktomy/nightscout-clock?tab=readme-ov-file).
* È sviluppato e mantenuto da Artiom Kenibasov, che offre supporto nel [gruppo Facebook AAPS Users](https://www.facebook.com/groups/cgminthecloud/posts/8776932509094594/).

### PC (TeamViewer)
Alcuni utenti trovano utile uno strumento di accesso remoto completo come [TeamViewer](https://www.teamviewer.com/) per la risoluzione di problemi avanzata a distanza.
