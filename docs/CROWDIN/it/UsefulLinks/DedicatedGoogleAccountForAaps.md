# Un account Google dedicato ad AAPS (facoltativo)

Alcuni utenti di **AAPS** preferiscono usare il loro account email principale anche per **AAPS**. Altri utenti di **AAPS** (o chi li assiste) creano invece un account email dedicato ad **AAPS**. È facoltativo: qui sotto trovi un esempio di come farlo.

Se non vuoi creare un account Gmail dedicato ad **AAPS**, passa direttamente alla sezione successiva, [Creare AAPS](../SettingUpAaps/BuildingAaps.md).

```{admonition} Advantages of a dedicated Google account for AAPS
:class: dropdown

- Con uno spazio Google Drive dedicato non rischi di riempire il limite del tuo Google Drive personale con **Esporta impostazioni**.
- Ogni versione di **AAPS** (e delle app di supporto come xDrip, BYODA, ecc.) sarà conservata in un unico posto, indipendente dal tuo computer. Se il PC o il telefono vengono rubati, persi o si rompono, avrai comunque accesso ai tuoi dati.
- Se la configurazione è uguale per tutti, il supporto online diventa più semplice per gli utenti con la stessa struttura di cartelle.
- A seconda della configurazione (vedi sotto), avrai un'identità separata, come un alias, con cui comunicare nella community. Questo può proteggere la tua privacy. 
- I bambini con T1D possono tenere il proprio account email "di tutti i giorni" da minorenni, usando comunque **AAPS** e le funzioni collegate che richiedono un account da adulto.
- Gmail permette di registrare fino a 4 account con lo stesso numero di telefono.
```

## Come creare un account Google dedicato ad AAPS

(⌛Circa 10 minuti)

![](../images/Building-the-App/building_0001.png)

Requisiti:

* Hai un PC Windows (Windows 10 o successivo) e un telefono Android (Android 12 o successivo) che ospiterà l'app **AAPS**. Entrambi hanno tutti gli ultimi aggiornamenti di sicurezza, accesso a Internet e privilegi di amministratore, perché alcuni passi richiedono di scaricare e installare programmi.
* Il telefono Android è già configurato con il tuo indirizzo email personale "di tutti i giorni", per esempio un account Gmail.

```{admonition} Things to consider when setting up your new account
:class: dropdown
- Per motivi di privacy puoi usare un nome diverso dal tuo, legato all'account (come t1dsuperstar). Così puoi usarlo nei forum pubblici di **AAPS** mantenendo privata la tua identità. Poiché Google richiede un'email e un numero di telefono di recupero, l'account resta comunque rintracciabile.
- Il nuovo account **AAPS** userà per la verifica lo stesso numero di telefono di quello "_di tutti i giorni_". Userà per la verifica l'indirizzo email "di tutti i giorni";
- Configureremo l'inoltro in modo che ogni email inviata al nuovo account dedicato ad AAPS venga inoltrata a quello principale (così non devi controllare due caselle diverse);
- Usa password diverse per il tuo account Gmail _di tutti i giorni_ e per l'account Gmail dedicato ad AAPS;
- Se usi la "verifica in due passaggi" (autenticazione a più fattori) di Google per un account Gmail, conviene usarla per entrambi.
- Se pensi di usare le "passkey" di Google, registra più dispositivi. Così non rischi di restare bloccato fuori. Fallo solo su dispositivi a cui nessun altro può accedere (_cioè_ non su un PC con un account condiviso che altre persone possono sbloccare).
```


```{admonition} Video Walkthrough!
:class: note
Clicca [qui](<https://drive.google.com/file/d/1dMZTIolO-kd2eB0soP7boEVtHeCDEQBF/view?usp=drive_link>) per un video che mostra come creare un account Google dedicato.
```

 Questi sono i passi mostrati nel video:

In questo esempio: 
- Il tuo account Google “_di tutti i giorni_” esistente è <donald.muck42@gmail.com>; ![](../images/Building-the-App/building_0002.png)
- Il tuo nuovo account Gmail "_AAPS_" sarà: <donald.muck42.aaps@gmail.com>; ![](../images/Building-the-App/building_0003.png)


### Vai su <https://myaccount.google.com> 

 Se hai già effettuato l'accesso a Google, verrai portato alla pagina **Il mio account** del tuo account "di tutti i giorni". (1) Fai clic in alto a destra nella pagina sulla tua immagine del profilo (in questo caso, un semplice ![](../images/Building-the-App/building_0002.png)) (2) seleziona “_add another account_” (aggiungi un altro account).

![](../images/Building-the-App/building_0005.png)


### Inserisci i dati del tuo NUOVO account dedicato: 

- Inserisci il nuovo account: 
- Crea account
- per uso personale. 


### Inserisci i dati della persona:
 - Inserisci il nome
 - cognome
 - data di nascita (deve essere di una persona maggiorenne)

### Scegli il tuo NUOVO indirizzo email e la password

Questo esempio aggiunge ".AAPS" al nome già esistente di Donald Muck…\
Imposta una password

### Inserisci un numero di telefono che possa ricevere l'SMS di verifica

Ora Gmail ti invierà un codice unico da inserire per la verifica.

### Inserisci l'indirizzo email di recupero

In questo caso sarà la tua email "_di tutti i giorni_" già esistente…

### Completa la configurazione dell'account

Gmail mostrerà il nome dell'account. Ti chiederà di accettare i termini e le condizioni di Gmail e di confermare le impostazioni di personalizzazione.

### Personalizza la visualizzazione del nuovo profilo

A questo punto dovresti essere nella pagina Il mio account di Gmail, che mostra il tuo nuovo account email dedicato ad **AAPS**. Di default l'immagine del profilo sarà la prima lettera del tuo nome. Cambiala con qualcosa di unico per evitare confusione… in questo esempio, Donald.Muck.AAPS ha sostituito ![](../images/Building-the-App/building_0002.png) con ![](../images/Building-the-App/building_0003.png).

![](../images/Building-the-App/building_0007.png)\
![](../images/Building-the-App/building_0008.png)

### Apri il sito di Gmail in entrambe le finestre per configurare il nuovo account

Per non dover controllare un account email separato, inoltra tutte le email del nuovo account dedicato ad **AAPS** al tuo account di tutti i giorni\
Questa parte può creare un po' di confusione, perché dovrai passare avanti e indietro tra i due account. Per semplificare, apri 2 finestre del browser separate, una sopra l'altra:

1. Sposta il browser che hai già aperto nella parte alta dello schermo e ridimensionalo in modo che occupi solo circa metà della parte alta dello schermo…
2. Clic destro sull'icona del browser nella barra delle applicazioni
3. Dal menu scegli "Nuova finestra"... e regolala in modo che occupi solo la metà bassa dello schermo.

Apri <https://gmail.com> in ogni finestra del browser. Controlla che il tuo account personale sia in alto e il nuovo account dedicato ad **AAPS** in basso, e che si riconosca facilmente dall'immagine del profilo in alto a destra. Se serve, puoi sempre cambiare account facendo clic sull'immagine del profilo e scegliendo quello giusto.

![](../images/Building-the-App/building_0009.png)

La home di Gmail dovrebbe avere questo aspetto:\
![](../images/Building-the-App/building_0010.png)

 ### Nel nuovo account Gmail (finestra in basso), apri le impostazioni di Gmail…

- Clicca sull'ingranaggio a sinistra dell'immagine del profilo
- poi scegli "**Visualizza tutte le impostazioni**"

![](../images/Building-the-App/building_0011.png)

### Configura l'inoltro…

- Fai clic sulla scheda delle impostazioni “Inoltro e POP/IMAP”
- Fai clic su “Aggiungi un indirizzo di inoltro”
- Aggiungi il tuo indirizzo email “di tutti i giorni”
- Gmail invierà un codice di verifica al tuo indirizzo email "di tutti i giorni".
- Torna al tuo profilo di tutti i giorni e fai clic sul link per confermare che accetti l'inoltro (oppure prendi il codice dall'email di verifica di Gmail nella finestra Gmail “di tutti i giorni” e copialo e incollalo nella finestra Gmail del “nuovo account dedicato ad AAPS”).

Bisogna passare più volte da una finestra all'altra, ma così, quando controlli le email del tuo account “di tutti i giorni”, vedrai anche le email inoltrate dal tuo account dedicato ad AAPS, come gli avvisi di Gmail.

![](../images/Building-the-App/building_0012.png)

### Verifica l'indirizzo email di inoltro

- Nell'account Gmail "di tutti i giorni" (finestra in alto) riceverai l'email "Conferma inoltro Gmail".
- Aprila e “fai clic sul link per confermare la richiesta”

### Archivia le email inoltrate nel nuovo account Gmail dedicato (finestra in basso)

<!---->

1. Aggiorna la finestra in basso
2. Spunta “Inoltra una copia della posta in arrivo”
3. E “archivia la copia di Gmail” (per mantenere pulita la tua nuova casella dedicata)
4. Scorri fino in fondo per salvare le modifiche\
   ![](../images/Building-the-App/building_0013.png)

![](../images/Building-the-App/building_0014.png)

Congratulazioni! Ora hai creato un account Google dedicato ad AAPS. Il passo successivo è [creare l'app AAPS](../SettingUpAaps/BuildingAaps.md).