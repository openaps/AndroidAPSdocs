(aaps-ci-preparation)=

# Build da browser – Passo 2: Crea il tuo keystore di firma

```{note}
Questo è il **Passo 2** della [Build da browser](BrowserBuild.md). Prima completa il [Passo 1 – Crea il tuo fork GitHub](BrowserBuildFork.md).
```

AAPS deve essere firmato con chiavi private salvate in un **Java KeyStore (JKS)**. È la decisione più importante di tutta la procedura, perché stabilisce se potrai **aggiornare** AAPS più avanti senza reinstallarlo.

```{note}
Nei prossimi passi salverai informazioni private (il tuo keystore e, più avanti, l'accesso a Google Drive) dentro GitHub come **segreti**. Un segreto è un valore cifrato che solo la tua build può leggere: nessun altro, nemmeno chi guarda il tuo fork, può vederlo. È questo che rende la build solo tua.
```

## Scegli come gestire il keystore

Leggi entrambe le opzioni e scegli quella adatta al tuo caso.

### Opzione 1 – Genera un nuovo keystore (nuovi utenti)

Scegli questa opzione se vale **almeno una** di queste cose:

- È la **prima volta** che fai la build di AAPS.
- Non hai un keystore di una build precedente fatta con Android Studio (computer).
- Hai dimenticato la password o l'alias del tuo keystore.

```{warning}
Con l'**Opzione 1** si crea un keystore completamente nuovo, quindi **non potrai aggiornare l'AAPS già installato** sopra quello esistente. Per passare a questa nuova build devi esportare le impostazioni, disinstallare il vecchio AAPS, installare quello nuovo e importare di nuovo le impostazioni. Segui i passi di [Reinstallare AAPS con un nuovo keystore](#reinstall-aaps).
```

**→ [Continua con l'Opzione 1 – Genera un nuovo keystore](BrowserBuildO1.md)**

### Opzione 2 – Carica il tuo keystore esistente (utenti già esperti)

Scegli questa opzione se **hai già** il keystore `.jks` usato per una build precedente di AAPS fatta da un computer con Android Studio, **e** conosci la sua password e il suo alias (di solito `key0`).

Così la tua installazione attuale di AAPS resta aggiornabile: i prossimi aggiornamenti useranno lo stesso keystore.

**→ [Continua con l'Opzione 2 – Carica il tuo keystore esistente](BrowserBuildO2.md)**

----

```{note}
Nella pagina successiva sceglierai il tuo dispositivo (computer o iPhone). Ogni pagina per dispositivo ti guida a scaricare e aprire il file di preparazione nel modo giusto per quel dispositivo e a creare il tuo keystore. L'app AAPS creata verrà salvata nel tuo Google Drive.
```

**Avanti: scegli l'[Opzione 1](BrowserBuildO1.md) o l'[Opzione 2](BrowserBuildO2.md) qui sopra, poi segui la pagina per il tuo dispositivo.**

----

(ci-keystore-export)=

## Esporta il tuo keystore (facoltativo)

Se vuoi esportare il keystore salvato, usa questo metodo.

Questo script esporta le informazioni del keystore che hai già configurato (con l'Opzione 1 o l'Opzione 2) come file ZIP protetto da password nella cartella `/AAPS/KeyStore` del tuo Google Drive.

```{warning}
Prima di usare questo metodo di esportazione, assicurati di aver completato le impostazioni del keystore e di Google Drive.
```

### Passi:

1. **Aggiungi il segreto con la password dello ZIP:**
   - Vai in **Settings** → **Secrets and variables** → **Actions** del tuo repository
   - Clicca **New repository secret**
   - Nel campo **Name** scrivi: `ZIP_PASSWORD`
   - Nel campo **Secret** scrivi la password che vuoi usare per cifrare lo ZIP
   - Per la password usa solo lettere inglesi e numeri (niente simboli speciali)
   - Clicca **Add secret**

   ![aaps_ci_zip_password.png](../images/Building-the-App/CI/aaps_ci_zip_password.png)

2. **Avvia il workflow di esportazione:**
   - Vai alla scheda **Actions** del tuo repository
   - Seleziona **CI Keystore Export**
   - Clicca **Run workflow**
   - Il file ZIP con il keystore esportato verrà salvato nel tuo Google Drive

   ![aaps_ci_keystore_export.png](../images/Building-the-App/CI/aaps_ci_keystore_export.png)

   ![aaps_ci_keystore_export_run.png](../images/Building-the-App/CI/aaps_ci_keystore_export_run.png)

```{toctree}
:hidden:

Opzione 1 – Genera un nuovo keystore <BrowserBuildO1.md>
Opzione 2 – Carica il tuo keystore esistente <BrowserBuildO2.md>
```
