(aaps-ci-google-drive-auth)=

# Build da browser – Passo 3: Autorizza Google Drive

```{note}
Questo è il **Passo 3** della [Build da browser](BrowserBuild.md). Prima completa il [Passo 2 – Crea il tuo keystore di firma](BrowserBuildKeystore.md).
```

```{warning}
Qualunque istruzione tu abbia seguito prima (Opzione 1 o Opzione 2), DEVI aggiungere l'autorizzazione di Google Drive per usare la build da browser.
```

Nota: se hai già fatto questa parte nel video, puoi passare direttamente al [Passo 4 – Crea l'APK](BrowserBuildAPK.md).

```{warning}
Se l'autorizzazione di Google non parte o la pagina di preparazione dà errore, chiudi la pagina di preparazione, riapri `aaps-ci-preparation.html` nello stesso modo del Passo 2 e ricomincia questo passo. Vedi [risoluzione problemi](#aaps-ci-preparation-web).
```

Torna alla scheda della pagina di preparazione.

Scorri in basso fino alla sezione Google Drive Auth e tocca Start Auth.

![](../images/Building-the-App/CI/BrowserBuildStep44.png)

Seleziona il tuo account Google.

![](../images/Building-the-App/CI/BrowserBuildGAUTH1.png)

Scorri in basso e accetta l'accesso. La pagina web ne ha bisogno per ottenere la chiave di autenticazione di Google Drive.

Tocca Continue.

![](../images/Building-the-App/CI/BrowserBuildGAUTH2.png)

Il campo `GDRIVE_OAUTH2` si compila da solo: tocca il primo pulsante Copy in alto.

![](../images/Building-the-App/CI/BrowserBuildGAUTH3.png)

Torna alla scheda di GitHub.

Scorri in basso fino a Repository secrets e tocca New repository secret.

Se hai seguito l'Opzione 1, dovresti vedere questo:

![](../images/Building-the-App/CI/BrowserBuildGAUTH4.png)

Se hai seguito l'Opzione 2, ci saranno più chiavi:

![](../images/Building-the-App/CI/BrowserBuildGAUTH4b.png)

Nel campo Name incolla il testo che hai appena copiato. Tieni premuto a lungo sulla casella di testo per far comparire il menu Incolla.

![](../images/Building-the-App/CI/BrowserBuildGAUTH5.png)

Passa alla scheda della pagina di preparazione.

Tocca il secondo pulsante Copy.

![](../images/Building-the-App/CI/BrowserBuildGAUTH6.png)

Torna alla scheda di GitHub.

1. Nel campo Secret incolla il testo che hai appena copiato. Tieni premuto a lungo sulla casella di testo per far comparire il menu Incolla.

2. Tocca Add secret.

![](../images/Building-the-App/CI/BrowserBuildGAUTH7.png)

Ora dovresti avere due segreti (Opzione 1) o cinque segreti (Opzione 2).

![](../images/Building-the-App/CI/BrowserBuildGAUTH8.png)

Da ora GitHub potrà salvare il file apk di AAPS nel tuo Google Drive, quando sarà creato.

----

**Avanti: [Passo 4 – Crea l'APK](BrowserBuildAPK.md) →**
