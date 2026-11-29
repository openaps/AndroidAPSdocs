(aaps-ci-option2)=

# Opzione 2 – Carica il tuo keystore esistente

```{note}
Questa pagina fa parte del [Passo 2 – Crea il tuo keystore di firma](BrowserBuildKeystore.md) della [Build da browser](BrowserBuild.md). Controlla di aver letto la [scelta tra Opzione 1 e Opzione 2](#aaps-ci-preparation).
```

L'Opzione 2 riusa il JKS che hai già creato per una build precedente di AAPS fatta da un computer con Android Studio. Va bene per chi ha già un JKS e conosce la sua password e il suo alias.

Per `KEYSTORE_PASSWORD`, `KEY_ALIAS` e `KEY_PASSWORD` inserisci in GitHub la tua password e il tuo alias reali, quelli di Android Studio: qui sotto vedi dove li hai usati.

```{warning}
**Password con caratteri speciali.** Inserisci le password esattamente come sono. Non aggiungere una barra rovesciata (backslash) né altri caratteri di escape: il workflow di build mantiene ogni carattere com'è, e una barra rovesciata aggiunta diventerebbe parte della password.

Se la build fallisce ancora nel passaggio di firma e la tua password contiene `$`, un apice inverso (backtick), `"` o `\`, il file del workflow nel tuo fork non è aggiornato. [Sincronizza il tuo fork](#Update-to-new-version-update-your-repo) con l'ultimo dev e ripeti la build. Vedi [Build da browser: risoluzione problemi](#aaps-ci-password-special-characters).
```

```{admonition} KEY + PASSWORDS
:class: dropdown

![Remember passwords](../images/Building-the-App/044_RememberPwd.png)
```

## Scegli il tuo dispositivo

```{tip}
Fai la build da un **telefono Android**? Usa invece [AAPS Builder](BrowserBuildAapsBuilder.md): non serve il file di preparazione.
```

Segui la pagina adatta al dispositivo da cui fai la build:

- **[Computer](BrowserBuildO2Computer.md)**: Windows, Mac o Linux.

```{tip}
Puoi cambiare dispositivo in qualsiasi momento: basta aprire la pagina giusta.
```

```{toctree}
:hidden:

Computer <BrowserBuildO2Computer.md>
```
